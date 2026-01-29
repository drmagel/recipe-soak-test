# Recipe Soak Test

Automated 7-day recipe testing infrastructure with daily database synchronization and continuous recipe engine validation.

## Overview

This project implements an automated testing workflow for "Recipes" using GitHub Actions, Kubernetes CronJobs, and Neon database branching. When a PR with recipe changes is created, a dedicated test environment is provisioned with:

- A temporary Neon database branch (copy of production)
- Daily synchronization of the `raw_data` schema from master database
- Hourly recipe engine test runs
- Automatic cleanup after 7 days or PR closure

## Architecture

### Workflow

```mermaid
graph LR
    A[PR Created] --> B[Create Neon Branch]
    B --> C[Deploy Helm Chart]
    C --> D[Daily DB Sync CronJob]
    C --> E[Hourly Recipe Test CronJob]
    D --> E
    E --> F{7 Days or PR Closed}
    F -->|Yes| G[Cleanup Resources]
```

**Key Components:**

1. **Neon Database Branch**: Temporary copy of master database for isolated testing
2. **Database Sync CronJob**: Daily synchronization of `raw_data` schema at midnight UTC
3. **Recipe Test CronJob**: Hourly execution of recipe engine against test database
4. **Automatic Cleanup**: Resources destroyed after 7 days or when PR is merged/closed

## Project Structure

```
.
├── .github/
│   ├── actions/
│   │   └── cleanup-recipe-test/
│   │       └── action.yaml              # Reusable cleanup action
│   ├── config/
│   │   ├── helm-version.txt             # Required Helm version
│   │   └── kubernetes-version.txt       # Required Kubernetes version
│   └── workflows/
│       ├── recipe-soak-test-start.yaml  # PR test environment setup
│       ├── recipe-soak-test-cleanup.yaml # PR closure cleanup
│       └── weekly-cleanup.yaml          # Stale resource cleanup (7+ days)
├── recipes/
│   └── weekly-test/
│       ├── Chart.yaml                   # Helm chart metadata
│       ├── values.yaml                  # Configuration values
│       └── templates/
│           ├── daily-sync-db-cronjob.yaml       # DB sync CronJob
│           └── daily-recipe-test-cronjob.yaml   # Recipe test CronJob
├── DESIGN.md                            # Detailed design documentation
└── README.md                            # This file
```

## GitHub Actions Workflows

### 1. PR Recipe Weekly Test (`recipe-soak-test-start.yaml`)

**Trigger**: PR opened, synchronized, or reopened with changes to `recipes/**`

**Jobs**:
- Create Neon database branch (`preview-{PR_NUMBER}`)
- Deploy Helm chart to `weekly-tests` namespace
- Cleanup existing resources on PR sync/reopen
- Cleanup on deployment failure

**Usage**:
```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened]
    paths:
      - 'recipes/**'
```

### 2. Cleanup on PR Close (`recipe-soak-test-cleanup.yaml`)

**Trigger**: PR closed (merged or abandoned)

**Jobs**:
- Uninstall Helm release
- Delete Neon database branch
- Remove all test environment resources

### 3. Stale Preview Cleanup (`weekly-cleanup.yaml`)

**Trigger**: Daily at midnight UTC (also manual via `workflow_dispatch`)

**Jobs**:
- Delete Helm releases older than 7 days
- Delete Neon branches older than 7 days

**Manual Trigger**:
```bash
gh workflow run weekly-cleanup.yaml
```

### Reusable Cleanup Action

**Location**: `.github/actions/cleanup-recipe-test/action.yaml`

**Inputs**:
- `pr_number` (required): Pull request number
- `neon_project_id` (required): Neon project ID
- `neon_api_key` (required): Neon API key
- `namespace` (default: `weekly-tests`): Kubernetes namespace

**Features**:
- Idempotent (can run multiple times safely)
- No external dependencies
- Used across all cleanup workflows

**Example**:
```yaml
- uses: ./.github/actions/cleanup-recipe-test
  with:
    pr_number: ${{ github.event.pull_request.number }}
    neon_project_id: ${{ vars.NEON_PROJECT_ID }}
    neon_api_key: ${{ secrets.NEON_API_KEY }}
    namespace: weekly-tests
```

## Helm Chart: `recipes/weekly-test`

### Chart Information

- **Name**: `weekly-test`
- **Version**: `1.0.0`
- **Type**: Application
- **Description**: Helm chart for 7-day recipe soak test with daily data sync

### Configuration (`values.yaml`)

```yaml
master:
  database_url: "REPLACE"               # Master database URL (set via --set)
  image: postgres:17-alpine
  schedule: "0 0 * * *"                 # Daily at midnight UTC

test:
  database_url: "REPLACE"               # Test database URL (set via --set)
  image: huskeys/recipe-engine:latest
  schedule: "0 * * * *"                 # Every hour
```

### CronJobs

#### 1. Daily Database Sync (`daily-sync-db-cronjob.yaml`)

**Purpose**: Synchronize `raw_data` schema from master to test database

**Schedule**: Daily at midnight UTC (`0 0 * * *`)

**Process**:
1. Dump `raw_data` schema from master database using `pg_dump`
2. Drop existing `raw_data` schema in test database
3. Restore `raw_data` schema to test database
4. Cleanup temporary files

**Resources**:
- Requests: 256Mi memory, 100m CPU
- Limits: 512Mi memory, 500m CPU

**Important**: Only the `raw_data` schema is synchronized. The `platform.findings` table (in a different schema) is preserved across sync operations.

#### 2. Daily Recipe Test (`daily-recipe-test-cronjob.yaml`)

**Purpose**: Execute recipe engine against test database

**Schedule**: Hourly (`0 * * * *`)

**Process**:
1. Recipe engine starts with fresh data after sync
2. Processes recipes according to internal logic
3. Writes results to `platform.findings` table

**Resources**:
- Requests: 512Mi memory, 250m CPU
- Limits: 1Gi memory, 1000m CPU

### Deployment

The chart is deployed via GitHub Actions:

```bash
helm install recipe-test-123 ./recipes/weekly-test \
  --set master.database_url=$MASTER_DB_URL \
  --set test.database_url=$TEST_DB_URL \
  --namespace weekly-tests \
  --create-namespace \
  --wait \
  --timeout 5m
```

### Design Decisions

- **Two Separate CronJobs**: Decouples sync and test execution for better observability
- **Staggered Schedules**: 1-hour gap ensures sync completes before testing
- **Resource Limits**: Prevents resource exhaustion in shared cluster
- **History Limits**: Keeps last 3 successful and failed jobs for debugging
- **Standard Labels**: Kubernetes recommended labels for filtering and monitoring

## Prerequisites

### Required Tools

- **Kubernetes**: v1.28+ (see `.github/config/kubernetes-version.txt`)
- **Helm**: v3.12+ (see `.github/config/helm-version.txt`)
- **kubectl**: Configured for target cluster

### GitHub Configuration

**Secrets**:
- `NEON_API_KEY`: Neon database API key
- `MASTER_DB_URL`: Master database connection string

**Variables**:
- `NEON_PROJECT_ID`: Neon project identifier

**Runner**:
- `arc-runner-arm64-tools`: Self-hosted runner with kubectl and Helm pre-configured

### Kubernetes Namespace

```bash
kubectl create namespace weekly-tests
```

## Usage

### Creating a Recipe Test Environment

1. Create a new branch with recipe changes
2. Push changes to `recipes/**` directory
3. Open a pull request

**Automatic Steps**:
- Neon branch `preview-{PR_NUMBER}` created
- Helm release `recipe-test-{PR_NUMBER}` deployed
- CronJobs start executing on schedule

### Monitoring Test Environment

```bash
# View Helm releases
helm list --namespace weekly-tests

# Check CronJob status
kubectl get cronjobs --namespace weekly-tests

# View recent jobs
kubectl get jobs --namespace weekly-tests

# Check pod logs
kubectl logs -l app.kubernetes.io/component=data-sync --namespace weekly-tests
kubectl logs -l app.kubernetes.io/component=recipe-test --namespace weekly-tests
```

### Manual Cleanup

```bash
# Uninstall specific release
helm uninstall recipe-test-123 --namespace weekly-tests

# Delete Neon branch (via API)
curl -X DELETE "https://console.neon.tech/api/v2/projects/$NEON_PROJECT_ID/branches/preview-123" \
  -H "Authorization: Bearer $NEON_API_KEY"
```

### Trigger Manual Stale Cleanup

```bash
# Via GitHub CLI
gh workflow run weekly-cleanup.yaml

# Via GitHub UI
# Actions → Stale Preview Cleanup → Run workflow
```

## Resource Lifecycle

### Creation

**Trigger**: PR opened with recipe changes

**Resources Created**:
- Neon database branch: `preview-{PR_NUMBER}`
- Helm release: `recipe-test-{PR_NUMBER}`
- CronJobs: `{release-name}-daily-sync` and `{release-name}-daily-recipe-test`

### Maintenance

- **Database Sync**: Runs daily at midnight UTC
- **Recipe Tests**: Run hourly
- **Logs**: Last 3 successful and 3 failed job logs retained

### Cleanup

**Automatic Cleanup Triggers**:
1. PR is closed (merged or abandoned)
2. Resources are older than 7 days
3. Deployment failure

**Cleanup Actions**:
- Helm release uninstalled
- Neon branch deleted
- All associated Kubernetes resources removed

## Troubleshooting

### CronJob Not Running

```bash
# Check CronJob configuration
kubectl describe cronjob recipe-test-123-daily-sync --namespace weekly-tests

# Verify schedule format
kubectl get cronjob recipe-test-123-daily-sync -o jsonpath='{.spec.schedule}' --namespace weekly-tests
```

### Database Sync Failure

```bash
# Check sync job logs
kubectl logs -l app.kubernetes.io/component=data-sync --namespace weekly-tests --tail=100

# Verify database credentials
kubectl get cronjob recipe-test-123-daily-sync -o yaml --namespace weekly-tests | grep -A5 env
```

### Recipe Test Failure

```bash
# Check test job logs
kubectl logs -l app.kubernetes.io/component=recipe-test --namespace weekly-tests --tail=100

# Check resource usage
kubectl top pods -l app.kubernetes.io/component=recipe-test --namespace weekly-tests
```

### Stale Resources Not Cleaned Up

```bash
# Manually trigger cleanup workflow
gh workflow run weekly-cleanup.yaml

# Check workflow run status
gh run list --workflow=weekly-cleanup.yaml

# View cleanup logs
gh run view <run-id> --log
```

## Development

### Local Testing

```bash
# Validate Helm chart
helm lint recipes/weekly-test

# Dry-run deployment
helm install recipe-test-local recipes/weekly-test \
  --set master.database_url="postgresql://user:pass@host/db" \
  --set test.database_url="postgresql://user:pass@host/test-db" \
  --namespace weekly-tests \
  --dry-run --debug

# Template rendering
helm template recipe-test-local recipes/weekly-test \
  --set master.database_url="postgresql://user:pass@host/db" \
  --set test.database_url="postgresql://user:pass@host/test-db"
```

### Modifying Schedules

Edit `recipes/weekly-test/values.yaml`:

```yaml
master:
  schedule: "0 0 * * *"  # Cron format (daily at midnight)

test:
  schedule: "30 * * * *"  # Cron format (every hour at 30 minutes past the hour)
```

**Cron Format**: `minute hour day-of-month month day-of-week`

### Updating Docker Images

```yaml
master:
  image: postgres:17-alpine  # Database sync image

test:
  image: huskeys/recipe-engine:latest  # Recipe engine image
```

## Labels and Tagging

All resources are tagged with standard Kubernetes labels:

```yaml
labels:
  app.kubernetes.io/name: weekly-test
  app.kubernetes.io/instance: recipe-test-123
  app.kubernetes.io/version: "1.0.0"
  app.kubernetes.io/managed-by: Helm
  app.kubernetes.io/part-of: recipe-testing
  app.kubernetes.io/component: data-sync|recipe-test
```

**Filtering Examples**:

```bash
# All recipe test resources
kubectl get all -l app.kubernetes.io/part-of=recipe-testing --namespace weekly-tests

# Only sync jobs
kubectl get jobs -l app.kubernetes.io/component=data-sync --namespace weekly-tests

# Specific test environment
kubectl get all -l app.kubernetes.io/instance=recipe-test-123 --namespace weekly-tests
```

## Security Considerations

- Database credentials are injected at deployment time (not stored in Git)
- Neon API key stored in GitHub Secrets
- Database URLs never logged or exposed in pod output
- CronJobs run with `OnFailure` restart policy to prevent credential leaks
- Cleanup actions are idempotent and safe to retry

## Contributing

When adding new recipes:

1. Place recipe files in `recipes/` directory
2. Create a PR with changes
3. Test environment automatically provisioned
4. Monitor CronJob execution and logs
5. Validate results in `platform.findings` table
6. Merge PR when tests pass (triggers automatic cleanup)

## License

This project is part of the DevOps infrastructure.

## Support

For issues or questions:

- Check workflow logs in GitHub Actions
- Review pod logs in Kubernetes
- Consult `DESIGN.md` for detailed design decisions
- Contact DevOps Team
