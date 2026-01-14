## Overview

This project uses a two-environment deployment strategy with automated releases:
- **Staging Environment**: Auto-deploys from `develop` branch
- **Production Environment**: Auto-deploys from releases created on `main` branch

## Deployment Workflows

### 1. Staging Deployment (`develop` branch)

**Trigger**: Automatic on push to `develop` branch

**Workflow**: `.github/workflows/cd_stage.yml`

**Concurrency**: Only one staging deployment runs at a time (cancel-in-progress enabled)

---

### 2. Production Deployment (`main` branch)

**Triggers**:
- Automatic: When a GitHub release is published
- Manual: Via workflow dispatch (can specify version)

**Workflow**: `.github/workflows/cd_prod.yml`

**Concurrency**: Only one production deployment runs at a time (cancel-in-progress enabled)

**Version Selection**:
- Release trigger: Uses release tag name (e.g., `v1.2.3`)
- Manual trigger: Uses input version parameter or defaults to `main`

---

## Release Automation

### Automatic Release Creation

**Trigger**: Automatic on push to `main` branch

**Workflow**: `.github/workflows/auto_release.yml`

**Configuration**: `.releaserc.json`

> **⚠️ CRITICAL WARNING**: This project uses semantic-release for automatic versioning. **Every commit to `main` must follow [Conventional Commits](https://www.conventionalcommits.org/) format**. 
> Never merge commits to `main` without proper formatting.

---

## Complete Workflow

```
1. Push to develop
   ↓
2. Auto-deploys to staging ✅
   ↓
3. Test on staging
   ↓
4. Create PR: develop → main
   ↓
5. Merge PR to main
   ↓
6. auto_release.yml runs → Analyzes commits → Creates release ✅
   ↓
7. Release triggers cd_prod.yml → Deploys to production ✅
```

---

## Manual Production Deployment

To manually deploy a specific version to production:

1. Go to **Actions** → **Deploy to Production Server**
2. Click **Run workflow**
3. Enter version tag (e.g., `v1.2.3`) or leave empty for latest `main`
4. Click **Run workflow**

