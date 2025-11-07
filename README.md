# Text agent

This repository contains the "Text agent" project.

Quick start — create a local repo and push to GitHub

1. Initialize local git, add files and commit:

```powershell
Set-Location 'E:\Anvita.AI\text agent'
git init
git add .
git commit -m "Initial commit"
```

2a. Create a GitHub repository using the GitHub CLI (if installed & authenticated):

```powershell
gh repo create <repo-name> --public --source=. --remote=origin --push --confirm
```

2b. Or create an empty repository on github.com (your account) and add the remote manually:

```powershell
git remote add origin https://github.com/<username>/<repo-name>.git
git branch -M main
git push -u origin main
```

Notes
- The `.gitignore` excludes virtual environments, cache files and local chroma DB files (`chroma_langchain_db/`, `chrome_langchain_db/`).
- If your repo contains large files, consider using Git LFS or removing them before pushing.
