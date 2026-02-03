# Azure Container Registry - Automatic Image Retention Setup Guide

## Overview
This guide will help you set up an automated image retention policy for Azure Container Registry (ACR) that keeps only the 5 most recent images in a repository and automatically deletes older ones.

---

## Prerequisites

### 1. Required Tools
- Azure CLI installed (version 2.0.80 or later)
- Access to Azure subscription with appropriate permissions
- ACR Premium SKU (required for ACR Tasks)

### 2. Verify Azure CLI Installation
```bash
# Check Azure CLI version
az --version

# If not installed, install from: https://docs.microsoft.com/en-us/cli/azure/install-azure-cli
```

### 3. Login to Azure
```bash
# Login to your Azure account
az login

# Set the correct subscription (if you have multiple)
az account list --output table
az account set --subscription "<subscription-id-or-name>"
```

---

## Step 1: Verify Your Container Registry Details

### Get Registry Information
```bash
# Get your registry details
az acr show --name <Container_Registry> --output table

# Get resource group name
az acr show --name <Container_Registry> --query resourceGroup -o tsv

# Store in variables for easier use
REGISTRY_NAME="<Container_Registry>"
RESOURCE_GROUP=$(az acr show --name $REGISTRY_NAME --query resourceGroup -o tsv)

echo "Registry: $REGISTRY_NAME"
echo "Resource Group: $RESOURCE_GROUP"
```

### Check Current SKU
```bash
# Check if your registry is Premium SKU (required for ACR Tasks)
az acr show --name $REGISTRY_NAME --query sku.name -o tsv
```

**Note**: If the output is not "Premium", you'll need to upgrade (see Step 2).

---

## Step 2: Upgrade to Premium SKU (If Required)

### Why Premium SKU?
ACR Tasks (including automated purge) require Premium SKU. Benefits include:
- ACR Tasks and scheduled tasks
- Geo-replication
- Higher storage and throughput limits
- Content trust

### Upgrade Command
```bash
# Upgrade to Premium SKU
az acr update \
  --name $REGISTRY_NAME \
  --resource-group $RESOURCE_GROUP \
  --sku Premium

# Verify upgrade
az acr show --name $REGISTRY_NAME --query sku.name -o tsv
```

**Cost Consideration**: Premium SKU costs more than Basic/Standard. Review Azure pricing before upgrading.

---

## Step 3: List Current Repositories and Images

### View All Repositories
```bash
# List all repositories
az acr repository list --name $REGISTRY_NAME --output table
```

### View Tags in dev/frontend Repository
```bash
# List all tags in dev/frontend repository
az acr repository show-tags \
  --name $REGISTRY_NAME \
  --repository dev/frontend \
  --orderby time_desc \
  --output table

# Count total tags
az acr repository show-tags \
  --name $REGISTRY_NAME \
  --repository dev/frontend \
  --output tsv | wc -l
```

---

## Step 4: Create Automated Cleanup Task

### Option A: Keep 5 Most Recent Images (Including 'latest')
This will keep the 5 most recent images, which may include the 'latest' tag.

```bash
az acr task create \
  --registry $REGISTRY_NAME \
  --resource-group $RESOURCE_GROUP \
  --name cleanup-dev-frontend \
  --cmd "acr purge --filter 'dev/frontend:.*' --keep 5 --ago 0d" \
  --schedule "0 1 * * *" \
  --context /dev/null \
  --commit-trigger-enabled false \
  --platform linux
```

### Option B: Keep 'latest' + 4 Other Recent Images
This ensures 'latest' is always preserved, plus 4 other most recent images.

```bash
az acr task create \
  --registry $REGISTRY_NAME \
  --resource-group $RESOURCE_GROUP \
  --name cleanup-dev-frontend \
  --cmd "acr purge --filter 'dev/frontend:^(?!latest$).*' --keep 4 --ago 0d" \
  --schedule "0 1 * * *" \
  --context /dev/null \
  --commit-trigger-enabled false \
  --platform linux
```

### Command Parameters Explained:
- `--name`: Name of the task
- `--cmd`: The purge command to execute
  - `acr purge`: ACR built-in purge command
  - `--filter 'dev/frontend:.*'`: Target all tags in dev/frontend repository
  - `--keep 5`: Keep the 5 most recent images
  - `--ago 0d`: No age restriction (delete regardless of age)
- `--schedule "0 1 * * *"`: Cron expression (daily at 1:00 AM UTC)
- `--context /dev/null`: No build context needed
- `--commit-trigger-enabled false`: Disable git commit triggers
- `--platform linux`: Use Linux platform

### Cron Schedule Options:
```bash
# Daily at 1 AM UTC
--schedule "0 1 * * *"

# Every 12 hours
--schedule "0 */12 * * *"

# Weekly on Sunday at 2 AM UTC
--schedule "0 2 * * 0"

# Every 6 hours
--schedule "0 */6 * * *"
```

---

## Step 5: Verify Task Creation

### List All Tasks
```bash
# View all tasks
az acr task list \
  --registry $REGISTRY_NAME \
  --output table
```

### View Task Details
```bash
# Get detailed information about the task
az acr task show \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend \
  --output json
```

### View Task Configuration
```bash
# View task in YAML format
az acr task show \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend \
  --output yaml
```

---

## Step 6: Test the Task Manually

### Run the Task Immediately
```bash
# Manually trigger the cleanup task
az acr task run \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend
```

### View Run Output
```bash
# The above command will stream logs in real-time
# You'll see which images are being deleted
```

### Expected Output Example:
```
Queued a run with ID: cf1
Waiting for an agent...
2024/02/03 12:00:00 Launching container with name: acr_purge_cmd
2024/02/03 12:00:01 Purging images from repository: dev/frontend
2024/02/03 12:00:02 Deleted: dev/frontend:59d6d1ab147237f0f14d3f9dfd98b178bb8dfabf
2024/02/03 12:00:02 Deleted: dev/frontend:e5d4450f8be26f09821...
2024/02/03 12:00:03 Keeping 5 most recent images
2024/02/03 12:00:03 Purge complete
```

---

## Step 7: Monitor Task Execution

### List All Task Runs
```bash
# View execution history
az acr task list-runs \
  --registry $REGISTRY_NAME \
  --output table

# Filter runs for specific task
az acr task list-runs \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend \
  --output table
```

### View Logs of a Specific Run
```bash
# Get the run ID from the list-runs command above
az acr task logs \
  --registry $REGISTRY_NAME \
  --run-id <run-id>

# Example:
az acr task logs \
  --registry $REGISTRY_NAME \
  --run-id cf1
```

### View Recent Run Logs
```bash
# View logs of the most recent run
LATEST_RUN=$(az acr task list-runs \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend \
  --query "[0].runId" -o tsv)

az acr task logs \
  --registry $REGISTRY_NAME \
  --run-id $LATEST_RUN
```

---

## Step 8: Verify Images After Cleanup

### Check Remaining Images
```bash
# List remaining tags after cleanup
az acr repository show-tags \
  --name $REGISTRY_NAME \
  --repository dev/frontend \
  --orderby time_desc \
  --output table

# Count remaining images
az acr repository show-tags \
  --name $REGISTRY_NAME \
  --repository dev/frontend \
  --output tsv | wc -l
```

### Expected Result:
You should see only 5 images remaining (or 5 total including 'latest' if using Option B).

---

## Step 9: Manage the Task

### Update Task Schedule
```bash
# Change schedule to run every 6 hours
az acr task update \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend \
  --schedule "0 */6 * * *"
```

### Update Retention Count
```bash
# Change to keep 10 images instead of 5
az acr task update \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend \
  --cmd "acr purge --filter 'dev/frontend:.*' --keep 10 --ago 0d"
```

### Disable Task
```bash
# Disable the task (stops automatic execution)
az acr task update \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend \
  --status Disabled
```

### Enable Task
```bash
# Re-enable the task
az acr task update \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend \
  --status Enabled
```

### Delete Task
```bash
# Delete the task completely
az acr task delete \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend \
  --yes
```

---

## Step 10: Set Up for Multiple Repositories

### Create Task for All dev/* Repositories
```bash
az acr task create \
  --registry $REGISTRY_NAME \
  --resource-group $RESOURCE_GROUP \
  --name cleanup-all-dev-repos \
  --cmd "acr purge --filter 'dev/.*:.*' --keep 5 --ago 0d" \
  --schedule "0 2 * * *" \
  --context /dev/null \
  --commit-trigger-enabled false \
  --platform linux
```

### Create Task for Specific Repositories
```bash
# Create cleanup for dev/backend
az acr task create \
  --registry $REGISTRY_NAME \
  --resource-group $RESOURCE_GROUP \
  --name cleanup-dev-backend \
  --cmd "acr purge --filter 'dev/backend:.*' --keep 5 --ago 0d" \
  --schedule "0 1 * * *" \
  --context /dev/null \
  --commit-trigger-enabled false \
  --platform linux

# Create cleanup for stage/frontend
az acr task create \
  --registry $REGISTRY_NAME \
  --resource-group $RESOURCE_GROUP \
  --name cleanup-stage-frontend \
  --cmd "acr purge --filter 'stage/frontend:.*' --keep 3 --ago 0d" \
  --schedule "0 3 * * *" \
  --context /dev/null \
  --commit-trigger-enabled false \
  --platform linux
```

---

## Advanced Configurations

### Keep Images Based on Age
```bash
# Keep images from last 30 days only
az acr task create \
  --registry $REGISTRY_NAME \
  --resource-group $RESOURCE_GROUP \
  --name cleanup-dev-frontend-age \
  --cmd "acr purge --filter 'dev/frontend:.*' --ago 30d --untagged" \
  --schedule "0 1 * * *" \
  --context /dev/null \
  --commit-trigger-enabled false \
  --platform linux
```

### Combine Count and Age
```bash
# Keep minimum 5 images, but delete any older than 90 days
az acr task create \
  --registry $REGISTRY_NAME \
  --resource-group $RESOURCE_GROUP \
  --name cleanup-dev-frontend-hybrid \
  --cmd "acr purge --filter 'dev/frontend:.*' --keep 5 --ago 90d" \
  --schedule "0 1 * * *" \
  --context /dev/null \
  --commit-trigger-enabled false \
  --platform linux
```

### Exclude Specific Tags
```bash
# Keep all images tagged with 'prod-', 'release-', or 'latest'
# Only clean up other tags
az acr task create \
  --registry $REGISTRY_NAME \
  --resource-group $RESOURCE_GROUP \
  --name cleanup-dev-frontend-exclude \
  --cmd "acr purge --filter 'dev/frontend:^(?!latest$|prod-|release-).*' --keep 5 --ago 0d" \
  --schedule "0 1 * * *" \
  --context /dev/null \
  --commit-trigger-enabled false \
  --platform linux
```

### Delete Untagged Manifests
```bash
# Also clean up untagged manifests (dangling images)
az acr task create \
  --registry $REGISTRY_NAME \
  --resource-group $RESOURCE_GROUP \
  --name cleanup-untagged \
  --cmd "acr purge --filter 'dev/frontend:.*' --keep 5 --ago 0d --untagged" \
  --schedule "0 4 * * *" \
  --context /dev/null \
  --commit-trigger-enabled false \
  --platform linux
```

---

## Monitoring and Alerts

### Set Up Azure Monitor Alert
```bash
# Create an action group for notifications (replace with your email)
az monitor action-group create \
  --resource-group $RESOURCE_GROUP \
  --name acr-task-alerts \
  --short-name acr-alert \
  --email-receiver name=admin email=your-email@example.com

# Create alert rule for failed task runs
az monitor metrics alert create \
  --resource-group $RESOURCE_GROUP \
  --name acr-task-failure-alert \
  --scopes $(az acr show --name $REGISTRY_NAME --query id -o tsv) \
  --condition "count TaskRunEvent where ResultType == 'Failed' > 0" \
  --window-size 5m \
  --evaluation-frequency 5m \
  --action acr-task-alerts
```

### View Task Metrics
```bash
# Get task run statistics
az acr task list-runs \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend \
  --output table \
  --query "[].{RunId:runId, Status:status, Started:startTime, Duration:duration}"
```

---

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: "Premium SKU Required"
**Error**: `ACR Tasks requires Premium SKU`

**Solution**:
```bash
az acr update --name $REGISTRY_NAME --sku Premium
```

#### Issue 2: Task Fails with Permission Error
**Error**: `Insufficient permissions to purge images`

**Solution**: Ensure the ACR Task has proper permissions
```bash
# Grant ACR Tasks managed identity permissions
az acr task show \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend \
  --query identity.principalId -o tsv

# The task should already have permissions, but verify with:
az role assignment list \
  --assignee <principal-id> \
  --scope $(az acr show --name $REGISTRY_NAME --query id -o tsv)
```

#### Issue 3: No Images Being Deleted
**Check**:
1. Verify filter pattern matches your repository name
2. Check if you have more than 5 images
3. Review task logs for errors

```bash
# Test filter pattern
az acr repository show-tags \
  --name $REGISTRY_NAME \
  --repository dev/frontend \
  --output table

# Manually run and check logs
az acr task run --registry $REGISTRY_NAME --name cleanup-dev-frontend
```

#### Issue 4: Task Not Running on Schedule
**Check**:
```bash
# Verify task status is Enabled
az acr task show \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend \
  --query status -o tsv

# Check next scheduled run
az acr task show \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend \
  --query trigger.timerTriggers
```

### Enable Debug Logging
```bash
# Run task with verbose output
az acr task run \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend \
  --debug
```

---

## Best Practices

### 1. Test Before Production
Always test the cleanup task on a non-production repository first:
```bash
# Create a test task with dry-run (shows what would be deleted)
az acr task run \
  --registry $REGISTRY_NAME \
  --cmd "acr purge --filter 'dev/frontend:.*' --keep 5 --ago 0d --dry-run" \
  --context /dev/null
```

### 2. Monitor First Execution
After creating the task, manually trigger it and monitor the logs carefully:
```bash
az acr task run --registry $REGISTRY_NAME --name cleanup-dev-frontend
```

### 3. Set Up Notifications
Configure Azure Monitor alerts for task failures to ensure you're notified of any issues.

### 4. Document Your Retention Policy
Keep a record of:
- Which repositories have cleanup tasks
- Retention counts for each repository
- Schedule for each task
- Reason for specific retention policies

### 5. Regular Reviews
Review your retention policies quarterly to ensure they still meet your needs.

### 6. Backup Important Images
Before implementing automated cleanup, ensure important images are:
- Tagged appropriately (e.g., 'release-*', 'prod-*')
- Excluded from cleanup filters
- Or backed up to another registry

---

## Quick Reference Commands

### Essential Commands Cheat Sheet
```bash
# Variables
REGISTRY_NAME="<Container_Registry>"
RESOURCE_GROUP=$(az acr show --name $REGISTRY_NAME --query resourceGroup -o tsv)

# Create basic cleanup task (keep 5 images)
az acr task create \
  --registry $REGISTRY_NAME \
  --name cleanup-dev-frontend \
  --cmd "acr purge --filter 'dev/frontend:.*' --keep 5 --ago 0d" \
  --schedule "0 1 * * *" \
  --context /dev/null

# List all tasks
az acr task list --registry $REGISTRY_NAME --output table

# Run task manually
az acr task run --registry $REGISTRY_NAME --name cleanup-dev-frontend

# View task runs
az acr task list-runs --registry $REGISTRY_NAME --output table

# View task logs
az acr task logs --registry $REGISTRY_NAME --run-id <run-id>

# Update task
az acr task update --registry $REGISTRY_NAME --name cleanup-dev-frontend --status Disabled

# Delete task
az acr task delete --registry $REGISTRY_NAME --name cleanup-dev-frontend --yes

# Check remaining images
az acr repository show-tags --name $REGISTRY_NAME --repository dev/frontend --orderby time_desc --output table
```

---

## Cost Considerations

### ACR Premium SKU Pricing
- Premium SKU has higher costs than Basic/Standard
- Includes: 500 GB storage, unlimited webhooks, geo-replication, ACR Tasks
- Check current pricing: https://azure.microsoft.com/en-us/pricing/details/container-registry/

### Task Execution Costs
- ACR Tasks are billed per second of execution
- Cleanup tasks typically run in under 1 minute
- Daily execution costs are minimal

### Storage Savings
- Automated cleanup reduces storage costs by removing unused images
- Storage costs scale with data volume

---

## Security Considerations

### 1. Managed Identity
ACR Tasks use managed identity by default, which is secure and doesn't require credential management.

### 2. Audit Logging
All task executions are logged in Azure Activity Log for compliance and auditing.

### 3. RBAC
Ensure only authorized users can create/modify tasks:
```bash
# View current role assignments
az role assignment list --scope $(az acr show --name $REGISTRY_NAME --query id -o tsv)
```

### 4. Review Deleted Images
Always review task logs to ensure only intended images are deleted.

---

## Additional Resources

### Documentation
- [ACR Tasks Overview](https://docs.microsoft.com/azure/container-registry/container-registry-tasks-overview)
- [Auto-purge images](https://docs.microsoft.com/azure/container-registry/container-registry-auto-purge)
- [ACR Best Practices](https://docs.microsoft.com/azure/container-registry/container-registry-best-practices)

### Support
- Azure Support: https://azure.microsoft.com/support/
- ACR GitHub: https://github.com/Azure/acr
- Azure CLI Issues: https://github.com/Azure/azure-cli

---

## Summary

You've now configured automated image retention for your Azure Container Registry. The task will:
- ✅ Run automatically on the defined schedule
- ✅ Keep only the 5 most recent images in `dev/frontend`
- ✅ Delete older images to save storage costs
- ✅ Log all activities for auditing
- ✅ Can be managed via Azure CLI or Azure Portal

**Next Steps:**
1. Monitor the first few automated runs
2. Adjust retention count if needed
3. Apply similar policies to other repositories
4. Set up alerts for task failures

---

## Document Information
- **Retention Policy**: Keep 5 most recent images
- **Schedule**: Daily at 1:00 AM UTC

---

**End of Document**
