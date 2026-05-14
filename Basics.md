# Git Basics

A comprehensive guide to essential Git commands for version control.

## Table of Contents

1. [Setup and Configuration](#setup-and-configuration)
2. [Creating and Cloning Repositories](#creating-and-cloning-repositories)
3. [Basic Workflow](#basic-workflow)
4. [Viewing Changes](#viewing-changes)
5. [Branching](#branching)
6. [Merging](#merging)
7. [Remote Repositories](#remote-repositories)
8. [Undoing Changes](#undoing-changes)
9. [Stashing](#stashing)
10. [Tags](#tags)
11. [Useful Tips](#useful-tips)

---

## Setup and Configuration

### Configure User Information
```bash
# Set your name for all repositories
git config --global user.name "Your Name"

# Set your email for all repositories
git config --global user.email "your.email@example.com"

# View configuration
git config --list

# View specific configuration
git config user.name
git config user.email
```

### Initialize Git in a Repository
```bash
# Initialize a new Git repository in the current directory
git init
```

---

## Creating and Cloning Repositories

### Clone an Existing Repository
```bash
# Clone a repository from a remote URL
git clone https://github.com/username/repository.git

# Clone into a specific directory
git clone https://github.com/username/repository.git my-folder

# Clone a specific branch
git clone -b branch-name https://github.com/username/repository.git
```

---

## Basic Workflow

### Check Status
```bash
# Show the status of files (modified, staged, untracked)
git status

# Short status format
git status -s
```

### Stage Files
```bash
# Add a specific file to staging
git add filename.txt

# Add all files in current directory
git add .

# Add all files including hidden ones
git add -A

# Add interactively
git add -i
```

### Commit Changes
```bash
# Commit staged changes with a message
git commit -m "Your commit message here"

# Commit with extended message
git commit -m "Title" -m "Detailed description"

# Amend the last commit
git commit --amend -m "New commit message"

# Commit all tracked files (skips staging)
git commit -a -m "Commit message"
```

---

## Viewing Changes

### View Commit History
```bash
# Show commit history
git log

# Show compact one-line history
git log --oneline

# Show history with graph
git log --oneline --graph --all

# Limit number of commits shown
git log -n 5

# Show commits by author
git log --author="Name"

# Show commits since a date
git log --since="2 weeks ago"
```

### View Differences
```bash
# Show changes between working directory and staging area
git diff

# Show changes between staging area and last commit
git diff --staged

# Show changes for a specific file
git diff filename.txt

# Show changes between two commits
git diff commit1 commit2
```

### View File Content
```bash
# Show file content at a specific commit
git show commit-hash:filename.txt

# Show details of a specific commit
git show commit-hash
```

---

## Branching

### Create and Switch Branches
```bash
# List all branches
git branch

# List all branches including remote
git branch -a

# Create a new branch
git branch branch-name

# Create and switch to a new branch
git checkout -b branch-name

# Modern way to create and switch
git switch -c branch-name

# Switch to an existing branch
git checkout branch-name

# Modern way to switch
git switch branch-name
```

### Delete Branches
```bash
# Delete a local branch (safe - prevents deleting unmerged branches)
git branch -d branch-name

# Force delete a local branch
git branch -D branch-name

# Delete a remote branch
git push origin --delete branch-name
```

---

## Merging

### Merge Branches
```bash
# Switch to the branch you want to merge into
git checkout main

# Merge another branch into current branch
git merge branch-name

# Merge with no fast-forward (creates merge commit)
git merge --no-ff branch-name
```

### Handle Merge Conflicts
```bash
# When conflicts occur, edit the files to resolve conflicts
# Then stage the resolved files
git add filename.txt

# Complete the merge
git commit
```

### Rebase
```bash
# Rebase current branch onto another
git rebase branch-name

# Interactive rebase
git rebase -i HEAD~n

# Abort a rebase
git rebase --abort

# Continue after resolving conflicts
git rebase --continue
```

---

## Remote Repositories

### Manage Remotes
```bash
# View remote repositories
git remote -v

# Add a remote repository
git remote add origin https://github.com/username/repository.git

# Remove a remote
git remote remove origin

# Rename a remote
git remote rename old-name new-name
```

### Fetch and Pull
```bash
# Download changes from remote (doesn't merge)
git fetch origin

# Fetch and merge changes
git pull origin branch-name

# Pull with rebase instead of merge
git pull --rebase origin branch-name
```

### Push Changes
```bash
# Push to remote branch
git push origin branch-name

# Push and set upstream
git push -u origin branch-name

# Push all branches
git push --all origin

# Force push (use with caution)
git push --force origin branch-name

# Push tags
git push --tags origin
```

---

## Undoing Changes

### Unstage Files
```bash
# Unstage a file but keep changes
git reset HEAD filename.txt

# Unstage all files
git reset HEAD
```

### Discard Changes
```bash
# Discard changes in working directory
git checkout -- filename.txt

# Modern way to discard changes
git restore filename.txt

# Discard all changes
git checkout -- .
```

### Reset Commits
```bash
# Soft reset (keeps changes staged)
git reset --soft commit-hash

# Mixed reset (keeps changes unstaged) - default
git reset commit-hash

# Hard reset (discards all changes)
git reset --hard commit-hash

# Reset to previous commit
git reset --hard HEAD~1
```

### Revert Commits
```bash
# Create a new commit that reverses changes
git revert commit-hash

# Revert without creating a commit
git revert -n commit-hash
```

---

## Stashing

### Save Work Temporarily
```bash
# Stash current changes
git stash

# Stash with a message
git stash save "message"

# List all stashes
git stash list

# Apply most recent stash
git stash apply

# Apply a specific stash
git stash apply stash@{n}

# Apply and remove from stash list
git stash pop

# Drop a stash
git stash drop stash@{n}

# Clear all stashes
git stash clear

# Create a branch from stash
git stash branch branch-name stash@{n}
```

---

## Tags

### Create and Manage Tags
```bash
# List all tags
git tag

# List tags matching pattern
git tag -l "v1.*"

# Create a lightweight tag
git tag v1.0.0

# Create an annotated tag
git tag -a v1.0.0 -m "Version 1.0.0 release"

# Show tag information
git show v1.0.0

# Delete a tag
git tag -d v1.0.0

# Delete remote tag
git push origin --delete v1.0.0
```

---

## Useful Tips

### Aliases
Add shortcuts for common commands in your git config:
```bash
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
```

### Ignore Files
Create a `.gitignore` file to exclude files from tracking:
```
# Comments start with #
*.log
node_modules/
.env
.DS_Store
build/
```

### Helpful Commands
```bash
# Show who changed each line in a file
git blame filename.txt

# Search commit messages
git log --grep="keyword"

# Find which commit introduced a bug
git bisect start

# Clean untracked files
git clean -n  # Dry run
git clean -f  # Force remove
```

---

## Quick Reference Card

| Action | Command |
|--------|---------|
| Start tracking | `git init` |
| Clone repo | `git clone <url>` |
| Check status | `git status` |
| Stage file | `git add <file>` |
| Commit | `git commit -m "msg"` |
| View log | `git log` |
| Create branch | `git branch <name>` |
| Switch branch | `git checkout <name>` |
| Merge branch | `git merge <name>` |
| Push changes | `git push origin <branch>` |
| Pull changes | `git pull origin <branch>` |
| Stash changes | `git stash` |
| Create tag | `git tag -a v1.0 -m "msg"` |

---

*This guide covers the essential Git commands for everyday use. For more advanced features, refer to the official Git documentation.*
