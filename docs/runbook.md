---
# Runbook Metadata
# Mỗi runbook_id tương ứng với một section trong file này
runbooks:
  - id: retry-github-workflow
    title: Retry GitHub Actions Workflow
    severity: medium
    keywords: [retry, workflow, github-actions, failed, deployment, build, test]
    section: "### 1. Retry GitHub Actions Workflow"
  - id: rollback-github-deployment
    title: Rollback GitHub Deployment
    severity: high
    keywords: [rollback, deployment, version, revert, production, github]
    section: "### 2. Rollback GitHub Deployment"
---

# Runbook: local-application-ci-cd-11

## 📋 Overview

This runbook contains simple procedures for responding to incidents related to `local-application-ci-cd-11` service, specifically for GitHub Actions workflows and deployments.

**Repository:** `votuan2302-org/local-application-ci-cd-11`

**Runbook IDs:**
- `retry-github-workflow` - Retry GitHub Actions Workflow
- `rollback-github-deployment` - Rollback GitHub Deployment

---

## 🚨 Common Incidents

### 1. Retry GitHub Actions Workflow

**Runbook ID:** `retry-github-workflow`

**Symptoms:**
- GitHub Actions workflow failed
- Deployment stuck in pending state
- Build/test errors in workflow
- Transient errors (network, timeout)

**Severity:** Medium (may block deployment)

**When to use:**
- Workflow failed due to transient errors
- Network timeouts during build/test
- Intermittent test failures
- Need to retry without code changes

**Runbook Actions:**

#### Action: Retry Failed Workflow

**Description:** Retry a failed GitHub Actions workflow run. This will re-execute the workflow with the same commit and configuration.

**Manual Steps:**
```bash
# List recent failed workflow runs
gh run list --repo votuan2302-org/local-application-ci-cd-11 --status failure --limit 5

# Retry a specific workflow run
gh run rerun <run-id> --repo votuan2302-org/local-application-ci-cd-11

# Watch the retry progress
gh run watch <run-id> --repo votuan2302-org/local-application-ci-cd-11

# View workflow logs
gh run view <run-id> --repo votuan2302-org/local-application-ci-cd-11 --log
```

**Execute via API:**
```json
{
  "action": "retry_github_workflow",
  "parameters": {
    "repository": "votuan2302-org/local-application-ci-cd-11",
    "run_id": "<workflow-run-id>"
  }
}
```

**Expected Result:**
- Workflow restarted with new run ID
- Status changes to "in_progress"
- Workflow completes successfully
- Deployment proceeds if workflow succeeds

**Rollback:** N/A (retrying is safe, can retry multiple times)

**Verification:**
- Check workflow status: `gh run view <run-id> --repo votuan2302-org/local-application-ci-cd-11`
- Verify deployment status if workflow includes deployment steps
- Check application health after deployment

**Troubleshooting:**
- If retry fails again, check logs for persistent errors
- Consider checking code changes that might have introduced the issue
- Verify GitHub Actions runner availability
- Check for rate limiting or quota issues

---

### 2. Rollback GitHub Deployment

**Runbook ID:** `rollback-github-deployment`

**Symptoms:**
- Current deployment causing issues
- Service degraded after deployment
- Need to revert to previous working version
- Production errors after new deployment

**Severity:** High (affects production service)

**When to use:**
- New deployment introduced bugs
- Service performance degraded after deployment
- Critical errors in production
- Need to quickly revert to known good state

**Runbook Actions:**

#### Action: Rollback to Previous Deployment

**Description:** Create a new deployment using a previous working version (commit SHA). This will trigger a new deployment with the specified version.

**Manual Steps:**
```bash
# List recent deployments
gh api repos/votuan2302-org/local-application-ci-cd-11/deployments \
  --jq '.[] | {id, sha, environment, created_at, status}'

# Get the previous successful deployment SHA
PREVIOUS_SHA=$(gh api repos/votuan2302-org/local-application-ci-cd-11/deployments \
  --jq '.[] | select(.status == "success") | .sha' | head -n 1)

# Create a new deployment with previous SHA
gh api repos/votuan2302-org/local-application-ci-cd-11/deployments \
  -X POST \
  -f ref="$PREVIOUS_SHA" \
  -f environment="production" \
  -f description="Rollback to previous working version"

# Or manually specify a commit SHA
gh api repos/votuan2302-org/local-application-ci-cd-11/deployments \
  -X POST \
  -f ref="<previous-commit-sha>" \
  -f environment="production" \
  -f description="Rollback to commit <sha>"
```

**Execute via API:**
```json
{
  "action": "rollback_deployment",
  "parameters": {
    "repository": "votuan2302-org/local-application-ci-cd-11",
    "environment": "production",
    "ref": "<previous-commit-sha>",
    "description": "Rollback to previous working version"
  }
}
```

**Expected Result:**
- New deployment created with previous version
- Deployment status changes to "in_progress"
- Application reverts to previous working state
- Service returns to normal operation

**Rollback:** Can deploy forward again to newer version once issues are fixed

**Verification:**
- Check deployment status: `gh api repos/votuan2302-org/local-application-ci-cd-11/deployments/<deployment-id>`
- Verify application health endpoints
- Monitor error rates and performance metrics
- Check application logs for successful startup

**Troubleshooting:**
- If rollback fails, check if the previous version is still available
- Verify the commit SHA exists in the repository
- Check deployment environment configuration
- Ensure deployment permissions are correct

**Important Notes:**
- Always verify the commit SHA before rolling back
- Document the reason for rollback
- Investigate root cause after service is restored
- Consider creating a post-mortem for the failed deployment

---

## 🔧 Runbook Metadata

This runbook is linked to the component via catalog annotations:

```yaml
annotations:
  backstage.io/runbook-url: /docs/default/component/local-application-ci-cd-11/runbook
  github.com/project-slug: votuan2302-org/local-application-ci-cd-11
```

---

## 📝 Action Execution Format

All actions follow this format:

1. **Description** - What the action does
2. **Manual Steps** - Commands to run manually (using GitHub CLI)
3. **Execute via API** - JSON payload for API execution (via Backstage UI)
4. **Expected Result** - What should happen after execution
5. **Rollback** - How to undo if needed
6. **Verification** - How to verify the action succeeded
7. **Troubleshooting** - Common issues and solutions

---

## 🚀 Quick Reference

| Incident Type | Primary Action | API Action | Severity |
|--------------|----------------|------------|----------|
| GitHub Actions Workflow Failed | Retry Failed Workflow | `retry_github_workflow` | Medium |
| Deployment Issues | Rollback to Previous Version | `rollback_deployment` | High |

---

## 🔗 Related Resources

- **GitHub Repository:** https://github.com/votuan2302-org/local-application-ci-cd-11
- **CI/CD Pipeline:** https://github.com/votuan2302-org/local-application-ci-cd-11/actions
- **GitHub CLI Docs:** https://cli.github.com/manual/
- **GitHub API Docs:** https://docs.github.com/en/rest

---

## 📋 Prerequisites

Before executing runbook actions, ensure you have:

1. **GitHub CLI installed:** `gh --version`
2. **GitHub authentication:** `gh auth status`
3. **Repository access:** Permissions to view and manage workflows/deployments
4. **Backstage access:** Logged in with GitHub integration enabled

---

**Last Updated:** 2026-02-03  
**Maintainer:** Platform Team  
**Repository:** votuan2302-org/local-application-ci-cd-11

