# Day 3 – Git & GitHub Workflow

## 1. First-Time Git Setup

Check Git version and configure your identity:

```bash
git --version
git config --global user.name "Vishal Kumar"
git config --global user.email "YOUR_GITHUB_EMAIL"
git config --global init.defaultBranch main
git config --list --global
```

## 2. Daily Git Workflow

Check the repository status:

```bash
git status
git diff
```

Stage and review changes:

```bash
git add README.md
# Or stage selected changes
git add -p

git diff --staged
```

Commit and push:

```bash
git commit -m "Add Ubuntu vs RHEL SSH service notes"
git push
```

**Good commit message:** Explain why the change was made, not just what was updated.

Avoid vague messages such as `updated files` or `fix`.

## 3. Creating a New Local Repository

```bash
git init
git add README.md 02-networking/
git status
git commit -m "Add Day 2 networking lab notes and README links"
```

Connect the remote repository:

```bash
git remote add origin https://github.com/Vishalv2kumar/Cloud-Security-DevSecOps-Portfolio.git
git branch -M main
git push -u origin main
```

If the remote repository already contains a README:

```bash
git pull origin main --rebase
git push -u origin main
```

Resolve any conflicts before pushing.

## 4. Cloning an Existing Repository

```bash
git clone https://github.com/Vishalv2kumar/Cloud-Security-DevSecOps-Portfolio.git
cd Cloud-Security-DevSecOps-Portfolio
git status
```

## 5. Git Branching

A branch allows us to work on a feature or fix without directly changing the main branch.

Create a new branch:

```bash
git switch main
git pull
git switch -c feature/day3-git-notes
```

Make changes and commit them:

```bash
git add .
git commit -m "Add Day 3 Git workflow notes"
git push -u origin feature/day3-git-notes
```

Merge locally for small projects:

```bash
git switch main
git pull
git merge feature/day3-git-notes
git push
```

## 6. Pull Request (PR) Workflow

In production environments, teams generally use Pull Requests.

1. Create a feature branch.
2. Make changes and push the branch.
3. Open a Pull Request on GitHub.
4. Add a title and description explaining what, why and how it was tested.
5. Review the changes.
6. Merge the Pull Request.

Common merge options:

- **Merge commit:** Preserves the complete branch history.
- **Squash merge:** Combines changes into one commit.
- **Rebase:** Creates a linear commit history.

Azure DevOps follows a similar workflow: Branch → Pull Request → Pipeline → Merge.

## 7. Handling Merge Conflicts

A merge conflict occurs when Git cannot automatically combine changes made to the same lines of a file.

Example:

```text
<<<<<<< HEAD
Your changes
=======
Their changes
>>>>>>> main
```

Resolve the conflict manually:

1. Open the conflicted file.
2. Choose or combine the required changes.
3. Remove all conflict markers.
4. Save the file.

Then run:

```bash
git add README.md
git commit -m "Resolve merge conflict in README"
git push
```

To abort an ongoing merge:

```bash
git merge --abort
```

**Interview point:** A merge conflict occurs when Git cannot automatically decide which changes to keep. A developer must resolve it manually.

Never commit a file containing unresolved conflict markers.

## 8. Useful Git Commands

```bash
git log --oneline -10
git log --graph --oneline --all -15
git show <commit-hash>
git blame file.md

git restore file.md
git restore --staged file.md

git stash
git stash pop

git fetch origin
git pull --rebase origin main
```

### Merge vs Rebase

- **Merge:** Combines branches and may create a merge commit. Branch history remains visible.
- **Rebase:** Replays commits on top of another branch, creating a linear history.

Always follow the team's Git workflow and rebase policy.

## 9. Git Security – DevSecOps Practices

### Never Commit Secrets

Do not commit the following files or information:

- `.env` files
- API keys and tokens
- Azure client secrets
- SSH private keys
- `terraform.tfvars` containing secrets

If a secret is accidentally pushed, rotate or revoke it immediately. Deleting the file or commit alone is not enough because the secret may remain in Git history.

### Recommended `.gitignore`

```gitignore
# Secrets and local configuration
.env
*.pem
*.key
id_rsa*
terraform.tfvars
*.auto.tfvars

# OS and editor files
.DS_Store
Thumbs.db
.idea/
.vscode/

# Terraform
.terraform/
*.tfstate
*.tfstate.*
crash.log

# Python
__pycache__/
.venv/
```

### Security Tools and Controls

- **Gitleaks / TruffleHog:** Detect secrets in repositories.
- **Pre-commit hooks:** Scan files before committing.
- **Branch protection:** Restrict direct pushes to the main branch and require Pull Request reviews.
- **Signed commits:** `git commit -S` signs commits to verify commit identity.

### Interview Answer

To prevent secrets from entering Git repositories, I use `.gitignore`, secret-scanning tools, pre-commit hooks, branch protection and secure secret storage such as Azure Key Vault. If a secret is exposed, I immediately rotate or revoke it.

## 10. Practical Assignment

### Task 1 – Create a `.gitignore`

Create a `.gitignore` file in the repository root.

Add the recommended rules from the Git Security section.

```bash
git add .gitignore
git commit -m "Add gitignore for secrets, Terraform state, and local env files"
```

### Task 2 – Create a Feature Branch

```bash
git switch -c docs/day3-git-workflow
```

Create `docs/git-workflow.md` and document your daily Git workflow.

```bash
git add docs/git-workflow.md
git commit -m "Document personal Git workflow"
git push -u origin docs/day3-git-workflow
```

### Task 3 – Create a Pull Request

1. Open your GitHub repository.
2. Select Compare & Pull Request.
3. Create a PR from `docs/day3-git-workflow` to `main`.
4. Use the description: `Day 3 Git practice – workflow notes`.
5. Review and merge the PR.

### Task 4 – Optional Repository Improvements

Improve your existing Terraform repositories:

- Add a clear repository description.
- Add relevant topics: `terraform`, `azure`, `iac`.
- Add a short README explaining the repository's purpose.

## 11. Portfolio Repository Structure

```text
Cloud-Security-DevSecOps-Portfolio/
├── README.md
├── .gitignore
├── Network_lab-notes.md
├── docs/
│   └── git-workflow.md
└── future-learning-modules/
```

**GitHub:** https://github.com/Vishalv2kumar/Cloud-Security-DevSecOps-Portfolio

**Learning Platform:** KodeKloud

---

**Day 3 Learning Outcome**

By completing this module, I should be able to:

- Configure Git and manage repositories.
- Perform daily Git add, commit and push operations.
- Create and manage branches.
- Understand Pull Requests and merging.
- Resolve merge conflicts.
- Use Git security practices to prevent secret exposure.
- Maintain a professional GitHub portfolio.