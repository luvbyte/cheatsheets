# 🌿 Git & GitHub Cheatsheet

Git is a distributed version control system that tracks changes in source code during software development. GitHub is a web-based hosting service for Git repositories.

---

## 🚀 Quick Start

Initialize a new repository and make your first commit:

```bash
# Initialize a new repository
git init

# Configure your identity
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Create a file and add it
echo "# My Project" > README.md
git add README.md

# Make your first commit
git commit -m "Initial commit: Add README"

# Connect to GitHub (optional)
git remote add origin https://github.com/username/repository.git
git push -u origin main
```

---

## 📋 Essential Commands

| Command | Description | Example |
|---------|-------------|---------|
| `git status` | Check repository status | `git status` |
| `git add <file>` | Stage changes for commit | `git add index.html` |
| `git add .` | Stage all changes | `git add .` |
| `git commit -m "message"` | Commit staged changes | `git commit -m "Fix navigation bug"` |
| `git log` | Show commit history | `git log --oneline` |
| `git push` | Push commits to remote | `git push origin main` |
| `git pull` | Pull changes from remote | `git pull origin main` |
| `git clone <url>` | Clone a repository | `git clone https://github.com/user/repo.git` |
| `git diff` | Show unstaged changes | `git diff` |
| `git diff --staged` | Show staged changes | `git diff --staged` |

---

## 🌳 Branching Strategy

| Command | Description | Example |
|---------|-------------|---------|
| `git branch` | List all branches | `git branch` |
| `git branch <name>` | Create new branch | `git branch feature-login` |
| `git checkout <branch>` | Switch to branch | `git checkout feature-login` |
| `git checkout -b <name>` | Create and switch branch | `git checkout -b hotfix-bug` |
| `git merge <branch>` | Merge branch into current | `git merge feature-login` |
| `git branch -d <branch>` | Delete branch | `git branch -d feature-login` |
| `git branch -D <branch>` | Force delete branch | `git branch -D feature-login` |

---

## 👥 Collaboration

| Command | Description | Example |
|---------|-------------|---------|
| `git remote -v` | List remote repositories | `git remote -v` |
| `git remote add <name> <url>` | Add remote repository | `git remote add origin https://github.com/user/repo.git` |
| `git fetch` | Fetch from remote | `git fetch origin` |
| `git pull` | Pull and merge changes | `git pull origin main` |
| `git push origin <branch>` | Push branch to remote | `git push origin feature-branch` |
| `git push -u origin <branch>` | Push and set upstream | `git push -u origin new-branch` |

---

## 🔧 Configuration

| Command | Description | Example |
|---------|-------------|---------|
| `git config --list` | Show all configuration | `git config --list` |
| `git config user.name` | Show current username | `git config user.name` |
| `git config user.email` | Show current email | `git config user.email` |
| `git config --global user.name "Name"` | Set global username | `git config --global user.name "John Doe"` |
| `git config --global user.email "email"` | Set global email | `git config --global user.email "john@example.com"` |

---

## 🛠️ Advanced Git

| Command | Description | Example |
|---------|-------------|---------|
| `git stash` | Stash current changes | `git stash` |
| `git stash pop` | Apply and remove stash | `git stash pop` |
| `git stash list` | Show all stashes | `git stash list` |
| `git reset --hard HEAD^` | Reset to previous commit | `git reset --hard HEAD^` |
| `git revert <commit>` | Revert a commit | `git revert abc123` |
| `git cherry-pick <commit>` | Apply commit to current branch | `git cherry-pick abc123` |
| `git rebase <branch>` | Rebase current branch | `git rebase main` |
| `git bisect start` | Start binary search for bugs | `git bisect start` |

---

## 🐙 GitHub Features

### Pull Requests (PRs)
```bash
# Create PR workflow
git checkout -b feature-branch
# Make changes...
git add .
git commit -m "Add new feature"
git push origin feature-branch
# Create PR on GitHub website
```

### Issues and Projects
- Use `#` in commits to reference issues: `git commit -m "Fix #123: Login bug"`
- Use keywords to automatically close issues: `git commit -m "Fix #123"`
- GitHub Projects for project management boards

### GitHub Actions (CI/CD)
```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run tests
        run: npm test
```

---

## 📚 Resources

| Resource | Description |
|----------|-------------|
| [Pro Git Book](https://git-scm.com/book) | Free, comprehensive Git book by Scott Chacon and Ben Straub |
| [GitHub Docs](https://docs.github.com) | Official GitHub documentation |
| [Git in 100 Seconds – Fireship](https://www.youtube.com/watch?v=hwPQW9b9qTI) | Quick Git introduction by Fireship |
| [Git & GitHub Crash Course – Traversy Media](https://www.youtube.com/watch?v=RGOj5yH7evk) | Beginner-friendly Git and GitHub course |
| [Oh My Git!](https://ohmygit.org/) | An open source game about learning Git |
| [GitHub Skills](https://skills.github.com/) | Interactive GitHub tutorials |
| [Learn Git Branching](https://learngitbranching.js.org/) | Interactive Git branching tutorial |
| [Git Cheatsheet – Atlassian](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet) | Comprehensive Git commands reference |

---