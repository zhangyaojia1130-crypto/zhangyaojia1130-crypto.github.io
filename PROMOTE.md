# Promote this package to a separate GitHub repository

This folder is a self-contained optimized app (~22KB). Cursor's GitHub App token for this environment can only access `zhangyaojia1130-crypto.github.io` and cannot create new repositories.

## Create the remote repo (one-time, in GitHub UI)

1. Open https://github.com/new
2. Owner: `zhangyaojia1130-crypto`
3. Repository name: `derbysoft-ai-voice-roi-optimized`
4. Public, **do not** initialize with README
5. Create repository
6. (Optional for future Cursor agents) Grant the Cursor GitHub App access to the new repo

## Push from the standalone orphan branch

```bash
git fetch origin cursor/optimized-roi-simulator-standalone-10bf
git push -u https://github.com/zhangyaojia1130-crypto/derbysoft-ai-voice-roi-optimized.git \
  origin/cursor/optimized-roi-simulator-standalone-10bf:main
```

Or from this folder after copying into a fresh git repo:

```bash
cd optimized-repo
git init -b main
git add index.html README.md
git commit -m "Initial commit: optimized DerbySoft ROI simulator"
git remote add origin https://github.com/zhangyaojia1130-crypto/derbysoft-ai-voice-roi-optimized.git
git push -u origin main
```
