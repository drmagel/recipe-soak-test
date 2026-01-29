# DevOps Challenge: The 7-Day Recipe Soak Test

## The Design

### The Workflow

Once a PR with a new "Recipe" is created, the following steps are triggered in GitHub Actions:

1. A temporary test Neon database is created as an identical copy of the master database.
2. The `recipe-test-${{ github.event.pull_request.number }}` deployment is created in the `dev` namespace.
3. `row-data` schema is updated daily at 12 am.

All created resources (the `recipe-test-${{ github.event.pull_request.number }}` Helm chart and the test database) should be destroyed either when the PR is merged to the trunk branch or after 7 days.

### GitHub Actions

#### Reusable Cleanup Action

To ensure consistency and maintainability, we created a reusable composite action for cleanup operations:

**Location**: `.github/actions/cleanup-recipe-test/action.yaml`

```yaml
name: Cleanup Recipe Test Environment
description: Cleanup Helm release and Neon database branch for a recipe test environment

inputs:
  pr_number: # Pull request number (required)
  neon_project_id: # Neon project ID (required)
  neon_api_key: # Neon API key (required)
  namespace: # Kubernetes namespace (default: weekly-tests)

runs:
  using: composite
  steps:
    - name: Uninstall Helm Release
      shell: bash
      run: |
        helm uninstall recipe-test-${{ inputs.pr_number }} --namespace ${{ inputs.namespace }} || true

    - name: Delete Neon Branch
      shell: bash
      run: |
        curl -X DELETE "https://console.neon.tech/api/v2/projects/${{ inputs.neon_project_id }}/branches/preview-${{ inputs.pr_number }}" \
          -H "Authorization: Bearer ${{ inputs.neon_api_key }}" || true
```

**Key Features:**
- **Idempotent**: Can be run multiple times safely using `|| true`
- **No dependencies**: Works without external actions
- **Reusable**: Used across multiple workflows

#### 1. PR Recipe Weekly Test (`.github/workflows/recipe-soak-test-start.yaml`)

Triggered when a PR is opened, synchronized, or reopened with changes to `recipes/**`.

```yaml
name: PR Recipe Weekly Test
on:
  pull_request:
    types: [opened, synchronize, reopened]
    paths:
      - 'recipes/**'

concurrency:
  group: recipe-test-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  setup-and-deploy:
    runs-on: arc-runner-arm64-tools
    outputs:
      branch_id: ${{ steps.create-branch.outputs.branch_id }}
      db_url: ${{ steps.create-branch.outputs.db_url }}
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      # 0. Cleanup existing resources if PR is being synchronized or reopened
      - name: Cleanup Existing Resources
        if: github.event.action == 'synchronize' || github.event.action == 'reopened'
        uses: ./.github/actions/cleanup-recipe-test
        with:
          pr_number: ${{ github.event.pull_request.number }}
          neon_project_id: ${{ vars.NEON_PROJECT_ID }}
          neon_api_key: ${{ secrets.NEON_API_KEY }}
          namespace: weekly-tests

      # 1. Create an identical copy of the master database
      - name: Create Neon Branch
        id: create-branch
        uses: neondatabase/create-branch-action@v5
        with:
          project_id: ${{ vars.NEON_PROJECT_ID }}
          parent_id: main
          branch_name: preview-${{ github.event.pull_request.number }}
          api_key: ${{ secrets.NEON_API_KEY }}

      # 2. Deploy to Kubernetes using Helm
      - name: Deploy to K8s
        run: |
          helm install recipe-test-${{ github.event.pull_request.number }} ./recipes/weekly-test \
            --set master.database_url=${{ secrets.MASTER_DB_URL }} \
            --set test.database_url=${{ steps.create-branch.outputs.db_url }} \
            --namespace weekly-tests \
            --create-namespace \
            --wait \
            --timeout 5m

  cleanup-on-failure:
    runs-on: arc-runner-arm64-tools
    if: failure()
    needs: setup-and-deploy
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Cleanup Failed Deployment
        uses: ./.github/actions/cleanup-recipe-test
        with:
          pr_number: ${{ github.event.pull_request.number }}
          neon_project_id: ${{ vars.NEON_PROJECT_ID }}
          neon_api_key: ${{ secrets.NEON_API_KEY }}
          namespace: weekly-tests
```

#### 2. Cleanup on PR Close (`.github/workflows/recipe-soak-test-cleanup.yaml`)

Triggered when a PR is closed (merged or abandoned).

```yaml
name: Cleanup on PR Close
on:
  pull_request:
    types: [closed]
    paths:
      - 'recipes/**'

concurrency:
  group: recipe-cleanup-${{ github.event.pull_request.number }}
  cancel-in-progress: false

jobs:
  cleanup-resources:
    runs-on: arc-runner-arm64-tools
    if: always()
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Cleanup Recipe Test Environment
        uses: ./.github/actions/cleanup-recipe-test
        with:
          pr_number: ${{ github.event.pull_request.number }}
          neon_project_id: ${{ vars.NEON_PROJECT_ID }}
          neon_api_key: ${{ secrets.NEON_API_KEY }}
          namespace: weekly-tests
```

#### 3. Stale Preview Cleanup (`.github/workflows/weekly-cleanup.yaml`)

Scheduled job that runs daily to clean up resources older than 7 days.

```yaml
name: Stale Preview Cleanup
on:
  schedule:
    - cron: '0 0 * * *'  # Runs every night at midnight UTC
  workflow_dispatch:  # Allow manual triggering

concurrency:
  group: weekly-cleanup
  cancel-in-progress: false

jobs:
  cleanup-stale-resources:
    runs-on: arc-runner-arm64-tools
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      # 1. Delete stale Helm releases older than 7 days
      - name: Delete Stale Helm Releases (Older than 7 Days)
        run: |
          SEVEN_DAYS_AGO=$(date -u -d '7 days ago' +%s)
          
          STALE_RELEASES=$(helm list --namespace weekly-tests --filter 'recipe-test-*' --output json | \
            jq -r '.[] | select(.updated | fromdateiso8601 < '$SEVEN_DAYS_AGO') | .name')
          
          if [ -z "$STALE_RELEASES" ]; then
            echo "✅ No stale Helm releases found"
          else
            echo "$STALE_RELEASES" | while read -r RELEASE; do
              helm uninstall "$RELEASE" --namespace weekly-tests
            done
          fi

      # 2. Delete stale Neon branches older than 7 days
      - name: Delete Neon Branches Older than 7 Days
        run: |
          SEVEN_DAYS_AGO=$(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%SZ)
          
          STALE_BRANCHES=$(curl -s -X GET "https://console.neon.tech/api/v2/projects/${{ vars.NEON_PROJECT_ID }}/branches" \
            -H "Authorization: Bearer ${{ secrets.NEON_API_KEY }}" | \
            jq -r '.branches[] | select(.name | startswith("preview-")) | select(.created_at < "'$SEVEN_DAYS_AGO'") | .id')
          
          for BRANCH_ID in $STALE_BRANCHES; do
            curl -X DELETE "https://console.neon.tech/api/v2/projects/${{ vars.NEON_PROJECT_ID }}/branches/$BRANCH_ID" \
              -H "Authorization: Bearer ${{ secrets.NEON_API_KEY }}"
          done
```

**Key Improvements:**
- Uses self-hosted runner `arc-runner-arm64-tools` with pre-configured kubectl and Helm
- Cleanup action is reusable and idempotent
- Automatic cleanup on PR sync/reopen ensures fresh environments
- Cleanup on deployment failure prevents orphaned resources
- Manual trigger option for weekly cleanup workflow

### The Helm Chart (`recipes/weekly-test`)

The Helm chart deploys two CronJobs to manage the 7-day recipe soak test environment.

#### Chart Metadata (`Chart.yaml`)

```yaml
apiVersion: v2
name: weekly-test
description: Helm chart for 7-day recipe soak test with daily data sync
type: application
version: 1.0.0
appVersion: "1.0.0"
```

#### Configuration Values (`values.yaml`)

```yaml
global:
  labels:
    app.kubernetes.io/name: weekly-test
    app.kubernetes.io/instance: "{{ .Release.Name }}"
    app.kubernetes.io/version: "{{ .Chart.AppVersion }}"
    app.kubernetes.io/managed-by: "{{ .Release.Service }}"
    app.kubernetes.io/part-of: recipe-testing

master:
  database_url: "REPLACE"  # Set via --set during deployment
  image: postgres:17-alpine
  image_pull_policy: IfNotPresent
  schedule: "0 0 * * *"  # Daily at midnight UTC

test:
  database_url: "REPLACE"  # Set via --set during deployment
  image: huskeys/recipe-engine:latest
  image_pull_policy: IfNotPresent
  schedule: "30 * * * *"  # Run every hour at 30 minutes past the hour
```

#### 1. Daily Database Sync CronJob (`templates/daily-sync-db-cronjob.yaml`)

Syncs the `raw_data` schema from master to test database daily at midnight.

**Key Features:**
- **Schedule**: Daily at midnight UTC
- **Concurrency**: `Forbid` - prevents overlapping sync jobs
- **Image**: `postgres:17-alpine` (includes pg_dump and psql)
- **Volumes**: EmptyDir for temporary storage of dump file
- **Resource Limits**: 256Mi-512Mi memory, 100m-500m CPU

**Sync Logic:**
```bash
# 1. Dump only the 'raw_data' schema from master database
pg_dump "$MASTER_DATABASE_URL" -n raw_data -f /tmp/raw_data.sql

# 2. Drop existing raw_data schema in test database
psql "$TEST_DATABASE_URL" -c "DROP SCHEMA IF EXISTS raw_data CASCADE;"

# 3. Restore the raw_data schema to test database
psql "$TEST_DATABASE_URL" < /tmp/raw_data.sql

# 4. Cleanup temporary file
rm -f /tmp/raw_data.sql
```

**Important Notes:**
- Only the `raw_data` schema is synchronized
- The `platform.findings` table (in a different schema) is preserved
- Timestamped logging for debugging
- Automatic cleanup of temporary files

#### 2. Daily Recipe Test CronJob (`templates/daily-recipe-test-cronjob.yaml`)

Runs the recipe engine daily at 1 AM UTC (after database sync completes).

**Key Features:**
- **Schedule**: Daily at 1 AM UTC (one hour after sync)
- **Concurrency**: `Forbid` - prevents overlapping test runs
- **Image**: `huskeys/recipe-engine:latest` (uses default entrypoint)
- **Resource Limits**: 512Mi-1Gi memory, 250m-1000m CPU (higher for processing)

**Environment Variables:**
```yaml
env:
  - name: DATABASE_URL
    value: {{ test.database_url }}  # Test database connection string
```

**Execution Flow:**
1. Database sync completes at ~12:00 AM UTC
2. Recipe engine starts at 1:00 AM UTC with fresh data
3. Engine processes recipes according to its internal logic
4. Results are written to `platform.findings` table

#### Helm Chart Structure

```
recipes/weekly-test/
├── Chart.yaml                           # Chart metadata
├── values.yaml                          # Default configuration
└── templates/
    ├── daily-sync-db-cronjob.yaml      # Database sync CronJob
    └── daily-recipe-test-cronjob.yaml  # Recipe engine CronJob
```

#### Deployment

The chart is deployed via GitHub Actions with database URLs injected at runtime:

```bash
helm install recipe-test-123 ./recipes/weekly-test \
  --set master.database_url=$MASTER_DB_URL \
  --set test.database_url=$TEST_DB_URL \
  --namespace weekly-tests \
  --create-namespace \
  --wait \
  --timeout 5m
```

**Key Design Decisions:**
- **Two separate CronJobs**: Decouples sync and test execution for better observability
- **Staggered schedules**: 1-hour gap ensures sync completes before testing
- **Resource limits**: Prevents resource exhaustion in shared cluster
- **History limits**: Keeps last 3 successful and failed jobs for debugging
- **Standard labels**: Kubernetes recommended labels for filtering and monitoring  

