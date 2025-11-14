# Git and GitHub Setup Guide

## Prerequisites

**You need to install Git first!**

1. Download Git for Windows from: https://git-scm.com/download/win
2. Run the installer (use default settings)
3. Restart your terminal/PowerShell after installation
4. Verify installation by running: `git --version`

---

## Step-by-Step Instructions

### Step 1: Initialize Git Repository

**Command:**
```bash
cd C:\Users\Manager\Desktop\meme-dictionary
git init
```

**What it does:**
- `cd` = "change directory" - navigates to your project folder
- `git init` = "initialize" - creates a hidden `.git` folder that tracks all changes to your files
- This turns your regular folder into a Git repository (version control system)

---

### Step 2: Create GitHub Repository

**Option A: Using GitHub Website (Recommended for beginners)**
1. Go to https://github.com and sign in
2. Click the "+" icon in the top right → "New repository"
3. Repository name: `meme-dictionary`
4. Choose Public or Private
5. **DO NOT** check "Initialize with README" (we already have files)
6. Click "Create repository"

**Option B: Using GitHub CLI (if installed)**
```bash
gh repo create meme-dictionary --public --source=. --remote=origin --push
```
- This creates the repo, connects it, and pushes in one command

---

### Step 3: Connect Local Repository to GitHub

**Commands:**
```bash
git remote add origin https://github.com/YOUR_USERNAME/meme-dictionary.git
git branch -M main
```

**What they do:**
- `git remote add origin` = adds GitHub as a "remote" location named "origin"
  - Replace `YOUR_USERNAME` with your actual GitHub username
  - This tells Git where to push your code
- `git branch -M main` = renames your default branch to "main" (GitHub's standard)

---

### Step 4: Make Your First Commit

**Commands:**
```bash
git add .
git commit -m "Initial commit: React meme search website setup"
git push -u origin main
```

**What they do:**
- `git add .` = stages all files in the current directory
  - "Staging" means preparing files to be saved in a commit
  - The `.` means "all files in this folder"
- `git commit -m "message"` = creates a snapshot of your code with a message
  - Like saving a checkpoint in a game
  - The `-m` flag lets you add a message describing what changed
- `git push -u origin main` = uploads your code to GitHub
  - `push` = sends your commits to the remote repository
  - `-u origin main` = sets up tracking so future pushes are easier
  - After this, your code will be on GitHub!

---

## Complete Command Sequence

Once Git is installed, run these commands in order:

```bash
# Navigate to project
cd C:\Users\Manager\Desktop\meme-dictionary

# Initialize Git
git init

# Add all files
git add .

# Make first commit
git commit -m "Initial commit: React meme search website setup"

# Add GitHub remote (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/meme-dictionary.git

# Rename branch to main
git branch -M main

# Push to GitHub
git push -u origin main
```

---

## Troubleshooting

**If you get authentication errors:**
- GitHub now requires a Personal Access Token instead of passwords
- Go to: GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
- Generate a new token with "repo" permissions
- Use the token as your password when pushing

**If the repository already exists:**
- You can skip the `git remote add` command if you already connected it
- Just run `git push -u origin main`

