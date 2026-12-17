# Git & CI/CD Pipeline - Complete Interview Guide

## Table of Contents
1. [Git Fundamentals](#git-fundamentals)
2. [Git Basic Commands](#git-basic-commands)
3. [Git Branching & Merging](#git-branching--merging)
4. [Git Advanced Concepts](#git-advanced-concepts)
5. [Git Workflows](#git-workflows)
6. [CI/CD Pipeline Overview](#cicd-pipeline-overview)
7. [CI/CD Tools & Platforms](#cicd-tools--platforms)
8. [CI/CD Best Practices](#cicd-best-practices)
9. [Docker in CI/CD](#docker-in-cicd)
10. [Interview Questions & Answers](#interview-questions--answers)

---

## Git Fundamentals

### What is Git?
**Git** is a distributed version control system (VCS) that tracks changes in source code during software development. It allows multiple developers to work together on the same project without conflicts.

### Key Characteristics:
- **Distributed**: Every developer has a complete copy of the repository
- **Fast**: Most operations are local
- **Branching**: Lightweight and efficient branching
- **Data Integrity**: Uses SHA-1 hashing to ensure data integrity
- **Non-linear Development**: Supports multiple parallel development branches

### Git Architecture:

```
┌─────────────────────────────────────────────────────────┐
│                    Remote Repository                     │
│                   (GitHub/GitLab/Bitbucket)             │
└──────────────────────┬──────────────────────────────────┘
                       │
                       │ git push / git pull / git fetch
                       │
┌──────────────────────▼──────────────────────────────────┐
│                 Local Repository                         │
│                 (.git directory)                         │
└──────────────────────┬──────────────────────────────────┘
                       │
                       │ git commit
                       │
┌──────────────────────▼──────────────────────────────────┐
│                 Staging Area                             │
│                 (Index)                                  │
└──────────────────────┬──────────────────────────────────┘
                       │
                       │ git add
                       │
┌──────────────────────▼──────────────────────────────────┐
│                 Working Directory                        │
│                 (Your files)                             │
└─────────────────────────────────────────────────────────┘
```

### Three States of Git:
1. **Modified**: Changed files, not staged
2. **Staged**: Files marked to go into next commit
3. **Committed**: Files safely stored in local database

---

## Git Basic Commands

### 1. Configuration

**Set Your Identity:**
```bash
# Set global username
git config --global user.name "Your Name"

# Set global email
git config --global user.email "your.email@example.com"

# Set default branch name
git config --global init.defaultBranch main

# Set default editor
git config --global core.editor "code --wait"

# View all configuration
git config --list

# View specific config
git config user.name

# Set configuration for current repository only (no --global)
git config user.email "work@company.com"
```

**Configuration Levels:**
- `--system`: System-wide (all users)
- `--global`: User-specific (all repositories)
- `--local`: Repository-specific (default)

---

### 2. Creating/Cloning Repository

**Initialize New Repository:**
```bash
# Create new repository in current directory
git init

# Create new repository in specific directory
git init my-project

# Initialize with specific branch name
git init --initial-branch=main
```

**Clone Existing Repository:**
```bash
# Clone repository
git clone https://github.com/username/repo.git

# Clone into specific directory
git clone https://github.com/username/repo.git my-folder

# Clone specific branch
git clone -b develop https://github.com/username/repo.git

# Clone with shallow history (faster, less space)
git clone --depth 1 https://github.com/username/repo.git
```

---

### 3. Basic Workflow Commands

**Check Status:**
```bash
# Show working directory status
git status

# Short format status
git status -s

# Output:
# M  modified.txt      (Modified, staged)
#  M untracked.txt     (Modified, not staged)
# ?? new.txt          (Untracked)
# A  added.txt        (Added, staged)
# D  deleted.txt      (Deleted, staged)
```

**Add Files to Staging:**
```bash
# Add specific file
git add file.txt

# Add all files in directory
git add .

# Add all files in repository
git add -A

# Add all modified and deleted files (not new files)
git add -u

# Add files interactively
git add -i

# Add parts of file (patch mode)
git add -p file.txt
```

**Commit Changes:**
```bash
# Commit with message
git commit -m "Add user authentication feature"

# Commit with multi-line message
git commit -m "Add user authentication" -m "- Implement JWT tokens" -m "- Add login endpoint"

# Commit all modified/deleted files (skip staging)
git commit -am "Quick fix"

# Amend last commit (change message or add forgotten files)
git add forgotten-file.txt
git commit --amend -m "New commit message"

# Amend without changing message
git commit --amend --no-edit

# Empty commit (useful for triggering CI/CD)
git commit --allow-empty -m "Trigger build"
```

**View Commit History:**
```bash
# Show commit history
git log

# One line per commit
git log --oneline

# Show last 5 commits
git log -5

# Show with diff
git log -p

# Show statistics
git log --stat

# Show graph
git log --graph --oneline --all

# Show commits by author
git log --author="John"

# Show commits after date
git log --since="2024-01-01"

# Show commits with specific message
git log --grep="bug fix"

# Show commits affecting specific file
git log -- path/to/file.txt

# Beautiful graph
git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
```

**View Changes:**
```bash
# Show unstaged changes
git diff

# Show staged changes
git diff --staged
# or
git diff --cached

# Show changes between branches
git diff main..feature-branch

# Show changes between commits
git diff abc123..def456

# Show changes in specific file
git diff file.txt

# Show word-level diff
git diff --word-diff
```

---

### 4. Undoing Changes

**Discard Changes:**
```bash
# Discard changes in working directory (careful!)
git checkout -- file.txt

# Or using restore (Git 2.23+)
git restore file.txt

# Discard all changes
git restore .

# Unstage file (keep changes)
git reset HEAD file.txt

# Or using restore
git restore --staged file.txt
```

**Revert Commits:**
```bash
# Revert last commit (creates new commit)
git revert HEAD

# Revert specific commit
git revert abc123

# Revert without committing
git revert --no-commit HEAD
```

**Reset:**
```bash
# Soft reset - keep changes staged
git reset --soft HEAD~1

# Mixed reset - keep changes unstaged (default)
git reset HEAD~1
# or
git reset --mixed HEAD~1

# Hard reset - discard all changes (dangerous!)
git reset --hard HEAD~1

# Reset to specific commit
git reset --hard abc123

# Reset specific file to last commit
git checkout HEAD -- file.txt
```

**Clean Untracked Files:**
```bash
# Show what would be deleted
git clean -n

# Delete untracked files
git clean -f

# Delete untracked files and directories
git clean -fd

# Delete untracked and ignored files
git clean -fdx
```

---

## Git Branching & Merging

### Understanding Branches

A branch is a pointer to a commit. The default branch is usually `main` or `master`. Branches allow parallel development without affecting the main codebase.

**Branch Visualization:**
```
        C3---C4 (feature-branch)
       /
C1---C2---C5---C6 (main)
       \
        C7---C8 (bugfix-branch)
```

### Branch Commands

**Create & Switch Branches:**
```bash
# List all local branches
git branch

# List all branches (local + remote)
git branch -a

# List remote branches only
git branch -r

# Create new branch
git branch feature-login

# Switch to branch
git checkout feature-login

# Create and switch in one command
git checkout -b feature-login

# Or using switch (Git 2.23+)
git switch feature-login

# Create and switch
git switch -c feature-login

# Create branch from specific commit
git branch feature-login abc123

# Switch to previous branch
git checkout -
# or
git switch -
```

**Delete Branches:**
```bash
# Delete merged branch
git branch -d feature-login

# Force delete branch (even if unmerged)
git branch -D feature-login

# Delete remote branch
git push origin --delete feature-login

# Prune deleted remote branches
git fetch --prune
# or
git remote prune origin
```

**Rename Branch:**
```bash
# Rename current branch
git branch -m new-name

# Rename specific branch
git branch -m old-name new-name

# Rename and push to remote
git branch -m new-name
git push origin -u new-name
git push origin --delete old-name
```

---

### Merging Branches

**Fast-Forward Merge:**
When target branch has no new commits since branching point.

```bash
# Merge feature-branch into current branch
git merge feature-branch

# Fast-forward only (fail if not possible)
git merge --ff-only feature-branch

# No fast-forward (always create merge commit)
git merge --no-ff feature-branch
```

**Visual:**
```
Before:
main:    C1---C2
              \
feature:       C3---C4

After (fast-forward):
main:    C1---C2---C3---C4

After (no-ff):
main:    C1---C2-----------M
              \           /
feature:       C3---C4----
```

**Three-Way Merge:**
When both branches have diverged.

```bash
git checkout main
git merge feature-branch
```

**Merge Conflict Resolution:**
```bash
# When merge conflict occurs
git merge feature-branch
# Auto-merging file.txt
# CONFLICT (content): Merge conflict in file.txt

# View conflicted files
git status

# File will contain conflict markers:
<<<<<<< HEAD
Current branch content
=======
Feature branch content
>>>>>>> feature-branch

# Resolve manually, then:
git add file.txt
git commit -m "Resolve merge conflict"

# Abort merge
git merge --abort
```

---

### Rebasing

Rebase moves your branch commits on top of another branch, creating a linear history.

**Basic Rebase:**
```bash
# Rebase current branch onto main
git rebase main

# Interactive rebase (edit commits)
git rebase -i HEAD~3

# Continue after resolving conflicts
git rebase --continue

# Skip current commit
git rebase --skip

# Abort rebase
git rebase --abort
```

**Visual:**
```
Before:
main:    C1---C2---C5
              \
feature:       C3---C4

After rebase:
main:    C1---C2---C5
                   \
feature:            C3'---C4'
```

**Merge vs Rebase:**

| Merge | Rebase |
|-------|--------|
| Preserves complete history | Creates linear history |
| Creates merge commits | No merge commits |
| Non-destructive | Rewrites history |
| Use for public branches | Use for local/feature branches |

**Golden Rule:** Never rebase public/shared branches!

**Interactive Rebase Commands:**
```bash
git rebase -i HEAD~5

# Commands in editor:
# pick abc123 Commit message 1
# reword def456 Commit message 2    (change message)
# edit ghi789 Commit message 3      (edit commit)
# squash jkl012 Commit message 4    (combine with previous)
# fixup mno345 Commit message 5     (combine, discard message)
# drop pqr678 Commit message 6      (remove commit)
```

---

## Git Advanced Concepts

### 1. Stashing

Temporarily save changes without committing.

```bash
# Stash current changes
git stash

# Stash with message
git stash save "Work in progress on feature X"

# Stash including untracked files
git stash -u

# List all stashes
git stash list
# Output:
# stash@{0}: WIP on main: abc123 Last commit
# stash@{1}: On feature: def456 Some changes

# Apply most recent stash (keep in stash list)
git stash apply

# Apply specific stash
git stash apply stash@{1}

# Apply and remove from stash list
git stash pop

# Remove specific stash
git stash drop stash@{0}

# Clear all stashes
git stash clear

# Show stash contents
git stash show -p stash@{0}

# Create branch from stash
git stash branch new-branch-name stash@{0}
```

**Use Case:**
```bash
# Working on feature, need to switch to fix bug
git stash
git checkout main
git checkout -b hotfix
# Fix bug, commit
git checkout feature-branch
git stash pop
# Continue working
```

---

### 2. Cherry-Pick

Apply specific commit from one branch to another.

```bash
# Cherry-pick specific commit
git cherry-pick abc123

# Cherry-pick multiple commits
git cherry-pick abc123 def456

# Cherry-pick without committing
git cherry-pick --no-commit abc123

# Cherry-pick range
git cherry-pick main~3..main~1
```

**Use Case:**
```bash
# Hot fix committed on develop, need it on main
git checkout main
git cherry-pick abc123  # commit hash from develop
```

---

### 3. Tags

Mark specific points in history (usually releases).

```bash
# Create lightweight tag
git tag v1.0.0

# Create annotated tag (recommended)
git tag -a v1.0.0 -m "Release version 1.0.0"

# Tag specific commit
git tag -a v0.9.0 abc123 -m "Beta release"

# List tags
git tag

# List tags with pattern
git tag -l "v1.*"

# Show tag details
git show v1.0.0

# Push tag to remote
git push origin v1.0.0

# Push all tags
git push origin --tags

# Delete local tag
git tag -d v1.0.0

# Delete remote tag
git push origin --delete v1.0.0

# Checkout tag (detached HEAD)
git checkout v1.0.0

# Create branch from tag
git checkout -b hotfix-1.0.1 v1.0.0
```

---

### 4. Remote Repositories

**Managing Remotes:**
```bash
# Show remote repositories
git remote

# Show remote URLs
git remote -v

# Add remote
git remote add origin https://github.com/user/repo.git

# Change remote URL
git remote set-url origin https://github.com/user/new-repo.git

# Remove remote
git remote remove origin

# Rename remote
git remote rename origin upstream

# Show remote details
git remote show origin
```

**Fetch vs Pull:**
```bash
# Fetch - download changes without merging
git fetch origin

# Fetch all remotes
git fetch --all

# Pull - fetch + merge
git pull origin main

# Pull with rebase instead of merge
git pull --rebase origin main

# Pull specific branch
git pull origin feature-branch
```

**Push:**
```bash
# Push to remote branch
git push origin main

# Push and set upstream
git push -u origin main

# Push all branches
git push --all origin

# Push tags
git push --tags

# Force push (dangerous!)
git push --force origin main

# Safer force push (checks remote hasn't changed)
git push --force-with-lease origin main

# Delete remote branch
git push origin --delete feature-branch
```

---

### 5. Git Submodules

Include other Git repositories inside your repository.

```bash
# Add submodule
git submodule add https://github.com/user/library.git libs/library

# Clone repository with submodules
git clone --recurse-submodules https://github.com/user/repo.git

# Initialize submodules after cloning
git submodule init
git submodule update

# Or in one command
git submodule update --init --recursive

# Update submodules to latest
git submodule update --remote

# Remove submodule
git submodule deinit libs/library
git rm libs/library
rm -rf .git/modules/libs/library
```

---

### 6. Git Reflog

Reference log - tracks all changes to HEAD (undo almost anything).

```bash
# Show reflog
git reflog

# Output:
# abc123 HEAD@{0}: commit: Add feature
# def456 HEAD@{1}: checkout: moving from main to feature
# ghi789 HEAD@{2}: commit: Fix bug

# Recover lost commit
git checkout HEAD@{1}

# Or
git reset --hard HEAD@{1}

# Recover deleted branch
git checkout -b recovered-branch HEAD@{2}
```

---

### 7. Git Bisect

Binary search to find which commit introduced a bug.

```bash
# Start bisect
git bisect start

# Mark current commit as bad
git bisect bad

# Mark known good commit
git bisect good abc123

# Git checks out middle commit, test it
# If bad:
git bisect bad
# If good:
git bisect good

# Continue until bug is found
# Git will tell you: "xyz789 is the first bad commit"

# End bisect
git bisect reset

# Automate bisect with script
git bisect start HEAD abc123
git bisect run ./test-script.sh
```

---

### 8. Git Hooks

Scripts that run automatically on Git events.

**Hook Locations:** `.git/hooks/`

**Common Hooks:**
```bash
# pre-commit - runs before commit
.git/hooks/pre-commit

# commit-msg - validate commit message
.git/hooks/commit-msg

# pre-push - runs before push
.git/hooks/pre-push

# post-merge - runs after merge
.git/hooks/post-merge
```

**Example pre-commit hook:**
```bash
#!/bin/sh
# .git/hooks/pre-commit

# Run linter
npm run lint
if [ $? -ne 0 ]; then
  echo "Linting failed. Commit rejected."
  exit 1
fi

# Run tests
npm test
if [ $? -ne 0 ]; then
  echo "Tests failed. Commit rejected."
  exit 1
fi

exit 0
```

**Make executable:**
```bash
chmod +x .git/hooks/pre-commit
```

**Using Husky (popular tool for Git hooks):**
```bash
npm install husky --save-dev
npx husky init

# Add pre-commit hook
echo "npm test" > .husky/pre-commit
```

---

## Git Workflows

### 1. Centralized Workflow
Everyone works on `main` branch (simple, small teams).

```bash
git pull origin main
# Make changes
git commit -am "Update feature"
git push origin main
```

---

### 2. Feature Branch Workflow

Each feature gets its own branch.

```bash
# Create feature branch
git checkout -b feature/user-auth

# Work on feature
git add .
git commit -m "Implement user authentication"

# Push feature branch
git push -u origin feature/user-auth

# Create pull request on GitHub/GitLab
# After review, merge to main

# Delete feature branch
git checkout main
git pull origin main
git branch -d feature/user-auth
git push origin --delete feature/user-auth
```

---

### 3. Gitflow Workflow

Structured workflow with specific branch types.

**Branch Types:**
- `main`: Production-ready code
- `develop`: Integration branch
- `feature/*`: New features
- `release/*`: Release preparation
- `hotfix/*`: Emergency fixes

**Flow:**
```bash
# Start feature
git checkout develop
git checkout -b feature/shopping-cart

# Work on feature
git commit -am "Add shopping cart"

# Finish feature
git checkout develop
git merge --no-ff feature/shopping-cart
git branch -d feature/shopping-cart

# Start release
git checkout -b release/1.0.0 develop
# Bump version, fix bugs
git commit -am "Bump version to 1.0.0"

# Finish release
git checkout main
git merge --no-ff release/1.0.0
git tag -a v1.0.0 -m "Version 1.0.0"
git checkout develop
git merge --no-ff release/1.0.0
git branch -d release/1.0.0

# Hotfix
git checkout -b hotfix/1.0.1 main
# Fix critical bug
git commit -am "Fix critical bug"
git checkout main
git merge --no-ff hotfix/1.0.1
git tag -a v1.0.1 -m "Hotfix 1.0.1"
git checkout develop
git merge --no-ff hotfix/1.0.1
git branch -d hotfix/1.0.1
```

---

### 4. Forking Workflow

Used in open-source projects.

```bash
# Fork repository on GitHub

# Clone your fork
git clone https://github.com/your-username/repo.git

# Add upstream remote
git remote add upstream https://github.com/original-owner/repo.git

# Create feature branch
git checkout -b feature/new-feature

# Work and commit
git commit -am "Add new feature"

# Push to your fork
git push origin feature/new-feature

# Create pull request to upstream

# Keep fork updated
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

---

## CI/CD Pipeline Overview

### What is CI/CD?

**CI (Continuous Integration):**
- Developers merge code to shared repository frequently
- Automated build and tests run on each commit
- Catch bugs early
- Reduce integration problems

**CD (Continuous Delivery/Deployment):**
- **Continuous Delivery**: Code is always in deployable state
- **Continuous Deployment**: Every change that passes tests is automatically deployed to production

### CI/CD Pipeline Stages

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Commit    │───▶│    Build    │───▶│    Test     │───▶│   Deploy    │───▶│   Monitor   │
│   & Push    │    │  (Compile)  │    │  (Automated)│    │  (Staging)  │    │             │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
                                                                 │
                                                                 ▼
                                                          ┌─────────────┐
                                                          │   Deploy    │
                                                          │ (Production)│
                                                          └─────────────┘
```

**Detailed Pipeline:**
```
1. Code Commit
   ├── Developer pushes code to Git
   └── Webhook triggers CI/CD pipeline

2. Source Stage
   ├── Checkout code from repository
   └── Validate branch/PR

3. Build Stage
   ├── Install dependencies
   ├── Compile code
   └── Create artifacts (JAR, Docker image, etc.)

4. Test Stage
   ├── Unit tests
   ├── Integration tests
   ├── Code coverage
   └── Linting/Static analysis

5. Security Stage
   ├── Vulnerability scanning
   ├── Dependency check
   └── SAST (Static Application Security Testing)

6. Package Stage
   ├── Create Docker image
   ├── Push to registry
   └── Version tagging

7. Deploy to Staging
   ├── Deploy to staging environment
   ├── Run smoke tests
   └── Run E2E tests

8. Manual Approval (Optional)
   └── QA/Manager approval

9. Deploy to Production
   ├── Blue-green deployment / Canary
   ├── Database migrations
   └── Health checks

10. Post-Deployment
    ├── Monitoring
    ├── Logging
    └── Alerts
```

---

## CI/CD Tools & Platforms

### 1. GitHub Actions

**Workflow File:** `.github/workflows/ci.yml`

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        node-version: [14, 16, 18]
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run linter
      run: npm run lint
    
    - name: Run tests
      run: npm test
    
    - name: Build
      run: npm run build
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage/coverage.xml

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Deploy to production
      run: |
        echo "Deploying to production"
        # Deployment commands here
      env:
        API_KEY: ${{ secrets.API_KEY }}
```

**Key Concepts:**
- **Triggers**: `push`, `pull_request`, `schedule`, `workflow_dispatch`
- **Jobs**: Independent units of work
- **Steps**: Individual tasks within a job
- **Actions**: Reusable components
- **Secrets**: Encrypted environment variables

---

### 2. GitLab CI/CD

**Pipeline File:** `.gitlab-ci.yml`

```yaml
stages:
  - build
  - test
  - deploy

variables:
  NODE_VERSION: "18"

before_script:
  - node --version
  - npm --version

build:
  stage: build
  image: node:$NODE_VERSION
  script:
    - npm ci
    - npm run build
  artifacts:
    paths:
      - dist/
    expire_in: 1 week
  cache:
    paths:
      - node_modules/

test:unit:
  stage: test
  image: node:$NODE_VERSION
  script:
    - npm ci
    - npm run test:unit
  coverage: '/Lines\s*:\s*(\d+\.\d+)%/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml

test:lint:
  stage: test
  image: node:$NODE_VERSION
  script:
    - npm ci
    - npm run lint

deploy:staging:
  stage: deploy
  image: alpine:latest
  script:
    - echo "Deploying to staging"
    - apk add --no-cache curl
    - curl -X POST $STAGING_WEBHOOK
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - develop

deploy:production:
  stage: deploy
  image: alpine:latest
  script:
    - echo "Deploying to production"
    - curl -X POST $PRODUCTION_WEBHOOK
  environment:
    name: production
    url: https://example.com
  only:
    - main
  when: manual  # Requires manual approval
```

---

### 3. Jenkins

**Jenkinsfile (Declarative Pipeline):**

```groovy
pipeline {
    agent any
    
    environment {
        NODE_VERSION = '18'
        DOCKER_IMAGE = 'myapp'
    }
    
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/username/repo.git',
                    credentialsId: 'github-credentials'
            }
        }
        
        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }
        
        stage('Lint') {
            steps {
                sh 'npm run lint'
            }
        }
        
        stage('Test') {
            steps {
                sh 'npm test'
            }
            post {
                always {
                    junit 'test-results/*.xml'
                    publishHTML([
                        reportDir: 'coverage',
                        reportFiles: 'index.html',
                        reportName: 'Coverage Report'
                    ])
                }
            }
        }
        
        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }
        
        stage('Docker Build') {
            steps {
                script {
                    docker.build("${DOCKER_IMAGE}:${BUILD_NUMBER}")
                    docker.build("${DOCKER_IMAGE}:latest")
                }
            }
        }
        
        stage('Deploy to Staging') {
            when {
                branch 'develop'
            }
            steps {
                sh 'kubectl apply -f k8s/staging/'
            }
        }
        
        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            steps {
                input message: 'Deploy to production?', ok: 'Deploy'
                sh 'kubectl apply -f k8s/production/'
            }
        }
    }
    
    post {
        success {
            slackSend color: 'good', message: "Build succeeded: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
        }
        failure {
            slackSend color: 'danger', message: "Build failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
        }
        always {
            cleanWs()
        }
    }
}
```

---

### 4. CircleCI

**Config File:** `.circleci/config.yml`

```yaml
version: 2.1

orbs:
  node: circleci/node@5.0.0

jobs:
  build_and_test:
    docker:
      - image: cimg/node:18.0
    steps:
      - checkout
      - node/install-packages:
          pkg-manager: npm
      - run:
          name: Run linter
          command: npm run lint
      - run:
          name: Run tests
          command: npm test
      - run:
          name: Build application
          command: npm run build
      - store_artifacts:
          path: dist
      - store_test_results:
          path: test-results

  deploy:
    docker:
      - image: cimg/base:stable
    steps:
      - checkout
      - run:
          name: Deploy to production
          command: |
            echo "Deploying to production"
            # Deployment script

workflows:
  version: 2
  build_test_deploy:
    jobs:
      - build_and_test
      - deploy:
          requires:
            - build_and_test
          filters:
            branches:
              only: main
```

---

### 5. Azure DevOps

**Pipeline File:** `azure-pipelines.yml`

```yaml
trigger:
  branches:
    include:
      - main
      - develop

pool:
  vmImage: 'ubuntu-latest'

variables:
  nodeVersion: '18.x'

stages:
- stage: Build
  jobs:
  - job: BuildJob
    steps:
    - task: NodeTool@0
      inputs:
        versionSpec: $(nodeVersion)
      displayName: 'Install Node.js'
    
    - script: npm ci
      displayName: 'Install dependencies'
    
    - script: npm run lint
      displayName: 'Run linter'
    
    - script: npm test
      displayName: 'Run tests'
    
    - script: npm run build
      displayName: 'Build application'
    
    - task: PublishTestResults@2
      inputs:
        testResultsFormat: 'JUnit'
        testResultsFiles: '**/test-results.xml'
    
    - task: PublishBuildArtifacts@1
      inputs:
        pathToPublish: 'dist'
        artifactName: 'dist'

- stage: Deploy
  dependsOn: Build
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - deployment: DeployWeb
    environment: 'production'
    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo "Deploying to production"
            displayName: 'Deploy'
```

---

## CI/CD Best Practices

### 1. Keep Builds Fast

```yaml
# Bad - slow build
- npm install  # Installs everything
- npm test     # Runs all tests sequentially

# Good - fast build
- npm ci       # Faster than npm install
- npm test -- --parallel  # Run tests in parallel
- uses: actions/cache@v3  # Cache dependencies
  with:
    path: node_modules
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```

### 2. Fail Fast

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - run: npm run lint  # Runs first, fails quickly

  test:
    needs: lint  # Only runs if lint passes
    runs-on: ubuntu-latest
    steps:
      - run: npm test

  deploy:
    needs: test  # Only runs if tests pass
    runs-on: ubuntu-latest
    steps:
      - run: deploy.sh
```

### 3. Secure Secrets

```yaml
# Good - use secrets
- name: Deploy
  env:
    API_KEY: ${{ secrets.API_KEY }}
    DATABASE_URL: ${{ secrets.DATABASE_URL }}
  run: |
    echo "Deploying with secure credentials"

# Bad - hardcoded secrets
- run: |
    export API_KEY="hardcoded-key-123"  # Never do this!
```

### 4. Use Matrix Builds

Test multiple versions/environments simultaneously.

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest, macos-latest]
    node: [14, 16, 18]
    
runs-on: ${{ matrix.os }}
steps:
  - uses: actions/setup-node@v3
    with:
      node-version: ${{ matrix.node }}
```

### 5. Implement Proper Logging

```yaml
- name: Build application
  run: |
    echo "Starting build at $(date)"
    npm run build
    echo "Build completed at $(date)"
    ls -lah dist/
```

### 6. Use Artifacts

```yaml
- name: Build
  run: npm run build

- name: Upload build artifacts
  uses: actions/upload-artifact@v3
  with:
    name: dist
    path: dist/
    retention-days: 7

# Later job
- name: Download build artifacts
  uses: actions/download-artifact@v3
  with:
    name: dist
```

### 7. Environment-Specific Deployments

```yaml
environments:
  staging:
    url: https://staging.example.com
    branch: develop
    
  production:
    url: https://example.com
    branch: main
    requires_approval: true
```

### 8. Implement Health Checks

```bash
# In deployment script
deploy_app

# Wait for app to be ready
for i in {1..30}; do
  if curl -f http://localhost:3000/health; then
    echo "App is healthy"
    exit 0
  fi
  echo "Waiting for app to be ready..."
  sleep 2
done

echo "Health check failed"
exit 1
```

### 9. Rollback Strategy

```yaml
- name: Deploy
  run: deploy.sh
  
- name: Verify deployment
  run: |
    if ! curl -f https://example.com/health; then
      echo "Deployment verification failed, rolling back"
      rollback.sh
      exit 1
    fi
```

### 10. Notifications

```yaml
- name: Slack notification
  if: failure()
  uses: 8398a7/action-slack@v3
  with:
    status: ${{ job.status }}
    text: 'Build failed!'
    webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

---

## Docker in CI/CD

### Dockerfile Example

```dockerfile
# Multi-stage build
FROM node:18-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy source code
COPY . .

# Build application
RUN npm run build

# Production image
FROM node:18-alpine

WORKDIR /app

# Copy only necessary files from builder
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

USER nodejs

EXPOSE 3000

CMD ["node", "dist/index.js"]
```

### Build and Push in CI/CD

**GitHub Actions:**
```yaml
- name: Build Docker image
  run: docker build -t myapp:${{ github.sha }} .

- name: Log in to Docker Hub
  uses: docker/login-action@v2
  with:
    username: ${{ secrets.DOCKER_USERNAME }}
    password: ${{ secrets.DOCKER_PASSWORD }}

- name: Push Docker image
  run: |
    docker tag myapp:${{ github.sha }} username/myapp:latest
    docker push username/myapp:latest
    docker push username/myapp:${{ github.sha }}
```

**Docker Compose for Testing:**
```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=test
      - DATABASE_URL=postgresql://postgres:password@db:5432/testdb
    depends_on:
      - db

  db:
    image: postgres:14
    environment:
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=testdb
```

**CI Pipeline with Docker Compose:**
```yaml
- name: Run tests with Docker Compose
  run: |
    docker-compose up -d
    docker-compose exec -T app npm test
    docker-compose down
```

---

## Interview Questions & Answers

### **Q1: What is Git and why is it used?**

**Answer:**
Git is a distributed version control system (VCS) used to track changes in source code during software development. It allows multiple developers to work on the same project simultaneously without overwriting each other's changes.

**Key Benefits:**
- **Version Control**: Track every change with who, what, when, and why
- **Collaboration**: Multiple developers work on same codebase without conflicts
- **Branching**: Work on features independently without affecting main code
- **Backup**: Complete history stored locally and remotely
- **Rollback**: Easily revert to previous versions if something breaks

**Example:**
```bash
# Multiple developers working on same project
Developer A:
git checkout -b feature/login
# Works on login feature

Developer B:
git checkout -b feature/payment
# Works on payment feature

# Both merge to main without conflict
git checkout main
git merge feature/login
git merge feature/payment
```

---

### **Q2: What is the difference between `git pull` and `git fetch`?**

**Answer:**

**`git fetch`:**
- Downloads commits, files, and refs from remote repository
- Does NOT merge changes into your current branch
- Safe operation - only updates remote-tracking branches
- Lets you review changes before merging

**`git pull`:**
- `git fetch` + `git merge` combined
- Downloads AND merges changes into current branch
- Can cause merge conflicts
- Less safe but more convenient

**Visual:**
```bash
# Initial state
Local:  C1---C2 (main)
Remote: C1---C2---C3---C4 (origin/main)

# After git fetch
Local:  C1---C2 (main)
Remote: C1---C2---C3---C4 (origin/main) ← updated locally

# After git pull
Local:  C1---C2---C3---C4 (main) ← merged automatically
Remote: C1---C2---C3---C4 (origin/main)
```

**Example:**
```bash
# Fetch - review changes first
git fetch origin
git log origin/main  # Review what's new
git diff main origin/main  # See differences
git merge origin/main  # Merge when ready

# Pull - immediate merge
git pull origin main  # Fetch + merge in one command
```

**Best Practice:**
Use `git fetch` when you want to see what's changed before merging. Use `git pull` for quick updates when you trust the changes.

---

### **Q3: What is the difference between `git merge` and `git rebase`?**

**Answer:**

**`git merge`:**
- Combines two branches by creating a new merge commit
- Preserves complete history
- Non-destructive operation
- Shows when branches were merged

**`git rebase`:**
- Moves your branch commits on top of another branch
- Creates linear history
- Rewrites commit history (changes commit hashes)
- Cleaner, more readable history

**Visual:**
```bash
# Initial state
main:    C1---C2---C5---C6
              \
feature:       C3---C4

# After git merge feature
main:    C1---C2---C5---C6---M
              \           /
feature:       C3---C4----

# After git rebase main (from feature branch)
main:    C1---C2---C5---C6
                        \
feature:                 C3'---C4'
```

**Example:**
```bash
# Merge approach
git checkout main
git merge feature-branch
# Creates merge commit

# Rebase approach
git checkout feature-branch
git rebase main
git checkout main
git merge feature-branch  # Fast-forward merge
```

**When to Use:**
- **Merge**: For public branches, preserving history, collaborative work
- **Rebase**: For cleaning up local commits before pushing, keeping linear history

**Golden Rule:** Never rebase commits that have been pushed to a public/shared repository!

**Why?**
```bash
# Your local commits
C1---C2---C3 (feature)

# After rebase
C1---C2'---C3' (feature) ← Different commit hashes!

# If other developers pulled C2, C3, now they have wrong commits
# Causes major conflicts and confusion
```

---

### **Q4: What is a merge conflict and how do you resolve it?**

**Answer:**

A merge conflict occurs when Git cannot automatically merge changes because two branches modified the same part of a file differently.

**When Conflicts Occur:**
- Two branches changed same line
- One branch modified file, another deleted it
- Both branches added different content at same location

**Example Scenario:**
```bash
# main branch
function calculateTotal(price) {
  return price * 1.1;  // 10% tax
}

# feature branch
function calculateTotal(price) {
  return price * 1.15;  // 15% tax
}

# Attempting merge
git checkout main
git merge feature
# CONFLICT (content): Merge conflict in calculator.js
```

**Conflict Markers:**
```javascript
function calculateTotal(price) {
<<<<<<< HEAD
  return price * 1.1;  // 10% tax (main branch)
=======
  return price * 1.15;  // 15% tax (feature branch)
>>>>>>> feature
}
```

**Resolution Steps:**
```bash
# 1. Identify conflicted files
git status
# Unmerged paths:
#   both modified:   calculator.js

# 2. Open file and manually resolve
# Remove conflict markers and choose correct version
function calculateTotal(price) {
  return price * 1.15;  // 15% tax - final decision
}

# 3. Stage resolved file
git add calculator.js

# 4. Complete merge
git commit -m "Resolve merge conflict in calculator.js"

# To abort merge
git merge --abort
```

**Using Merge Tools:**
```bash
# Configure merge tool
git config --global merge.tool vimdiff

# Use merge tool
git mergetool
```

**Best Practices to Avoid Conflicts:**
- Pull latest changes before starting work
- Commit and push frequently
- Keep feature branches short-lived
- Communicate with team about which files you're modifying
- Use feature toggles instead of long-running branches

---

### **Q5: What is `git stash` and when would you use it?**

**Answer:**

`git stash` temporarily saves uncommitted changes (staged and unstaged) so you can switch branches without committing incomplete work.

**Use Cases:**

**1. Need to switch branches urgently:**
```bash
# Working on feature, urgent bug reported
git stash
git checkout main
git checkout -b hotfix
# Fix bug, commit
git checkout feature-branch
git stash pop  # Resume work
```

**2. Pull latest changes without conflicts:**
```bash
# Local changes conflict with incoming changes
git stash
git pull origin main
git stash pop  # Apply changes on top of updated code
```

**3. Try different approach:**
```bash
# Not sure about current approach
git stash
# Try different solution
# If new approach is better, discard stash
# If old approach is better:
git stash pop
```

**Commands:**
```bash
# Stash current changes
git stash

# Stash with descriptive message
git stash save "WIP: implementing user authentication"

# List all stashes
git stash list
# stash@{0}: WIP: implementing user authentication
# stash@{1}: On main: refactoring database queries

# Apply most recent stash (keeps in list)
git stash apply

# Apply specific stash
git stash apply stash@{1}

# Apply and remove from list
git stash pop

# View stash contents
git stash show -p stash@{0}

# Delete specific stash
git stash drop stash@{0}

# Delete all stashes
git stash clear

# Stash including untracked files
git stash -u

# Create branch from stash
git stash branch new-feature-branch stash@{0}
```

**Example:**
```bash
# Working on feature
# Modified: app.js, utils.js
# New file: config.js

git stash -u  # Stash everything including config.js

# Working directory is now clean
git checkout main
git pull origin main

# Back to feature
git checkout feature-branch
git stash pop

# If conflict, resolve and drop stash manually
git stash drop
```

---

### **Q6: Explain the difference between `git reset`, `git revert`, and `git checkout`.**

**Answer:**

**`git reset`** - Moves branch pointer, optionally modifies staging and working directory:

```bash
# Soft reset - keep changes staged
git reset --soft HEAD~1
# Branch pointer moved back
# Changes still staged
# Use case: Redo last commit

# Mixed reset (default) - keep changes unstaged
git reset HEAD~1
# Branch pointer moved back
# Changes unstaged
# Use case: Unstage files

# Hard reset - discard all changes
git reset --hard HEAD~1
# Branch pointer moved back
# Changes discarded
# Use case: Completely undo commits (dangerous!)
```

**`git revert`** - Creates new commit that undoes previous commit:

```bash
# Revert specific commit
git revert abc123
# Creates new commit that undoes abc123
# Preserves history
# Safe for public branches

# Revert without auto-commit
git revert --no-commit HEAD
# Make additional changes
git commit -m "Revert: reason for reverting"
```

**`git checkout`** - Switches branches or restores files:

```bash
# Switch branch
git checkout main

# Create and switch to new branch
git checkout -b feature

# Restore file to last commit
git checkout -- file.txt

# Restore file from specific commit
git checkout abc123 -- file.txt
```

**Comparison:**

| Command | Changes History | Use Case | Safe for Public Branches |
|---------|----------------|----------|-------------------------|
| `git reset` | Yes (rewrites) | Undo local commits | ❌ No |
| `git revert` | No (adds commit) | Undo public commits | ✅ Yes |
| `git checkout` | No | Switch branches, restore files | ✅ Yes |

**Example Scenario:**
```bash
# Scenario: Accidentally committed wrong code

# If NOT pushed (local only) - use reset
git reset --hard HEAD~1  # Completely remove commit

# If ALREADY pushed (public) - use revert
git revert HEAD  # Create new commit that undoes it
git push origin main  # Safe for collaborators

# To restore specific file - use checkout
git checkout HEAD~1 -- accidentally-modified.txt
```

---

### **Q7: What is a Git branch and how do you create and delete branches?**

**Answer:**

A **Git branch** is a lightweight movable pointer to a commit. It allows you to work on different features or fixes independently without affecting the main codebase.

**Why Use Branches:**
- Isolate feature development
- Experiment without breaking main code
- Multiple developers work in parallel
- Organize work (feature/, bugfix/, hotfix/)

**Creating Branches:**
```bash
# List all branches
git branch
# * main
#   feature-login
#   bugfix-auth

# List all branches including remote
git branch -a

# Create new branch
git branch feature-payment

# Create and switch to new branch
git checkout -b feature-payment

# Or using git switch (Git 2.23+)
git switch -c feature-payment

# Create branch from specific commit
git branch feature-payment abc123

# Create branch from remote branch
git checkout -b feature origin/feature
```

**Switching Branches:**
```bash
# Switch to existing branch
git checkout feature-payment

# Or using git switch
git switch feature-payment

# Switch to previous branch
git checkout -
# or
git switch -
```

**Deleting Branches:**
```bash
# Delete merged branch (safe)
git branch -d feature-payment

# Force delete branch (even if unmerged)
git branch -D feature-payment

# Delete remote branch
git push origin --delete feature-payment

# Remove local references to deleted remote branches
git fetch --prune
# or
git remote prune origin
```

**Renaming Branches:**
```bash
# Rename current branch
git branch -m new-name

# Rename specific branch
git branch -m old-name new-name

# Rename and update remote
git branch -m new-name
git push origin -u new-name
git push origin --delete old-name
```

**Example Workflow:**
```bash
# Start new feature
git checkout main
git pull origin main
git checkout -b feature/user-profile

# Work on feature
git add .
git commit -m "Add user profile page"
git push -u origin feature/user-profile

# After PR is merged
git checkout main
git pull origin main
git branch -d feature/user-profile
git push origin --delete feature/user-profile
```

---

### **Q8: What is CI/CD and why is it important?**

**Answer:**

**CI/CD** stands for **Continuous Integration and Continuous Delivery/Deployment**, a software development practice that automates building, testing, and deploying code.

**Continuous Integration (CI):**
Developers frequently merge code into a shared repository, triggering automated builds and tests.

**Benefits:**
- Catch bugs early
- Reduce integration problems
- Faster feedback
- Improve code quality

**Example:**
```
Developer commits code → CI pipeline triggers →
Install dependencies → Run linter → Run tests →
Build application → Report results
```

**Continuous Delivery (CD):**
Code is always in a deployable state, ready to be released to production at any time (requires manual approval).

**Continuous Deployment:**
Every change that passes tests is automatically deployed to production (no manual approval).

**Why CI/CD is Important:**

**1. Faster Release Cycles:**
```
Traditional: Monthly releases
CI/CD: Multiple releases per day
```

**2. Reduced Risk:**
- Small, frequent changes easier to fix
- Automated tests catch bugs early
- Rollback is simpler

**3. Better Quality:**
- Every commit is tested
- Code review before merge
- Consistent build process

**4. Developer Productivity:**
- Less manual work
- Fast feedback on changes
- Focus on coding, not deployment

**5. Reliability:**
- Automated processes reduce human error
- Consistent deployment across environments
- Infrastructure as code

**Example CI/CD Flow:**
```yaml
# .github/workflows/ci-cd.yml
name: CI/CD

on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm install
      - run: npm test

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - run: deploy-to-production.sh
```

**CI/CD Pipeline Stages:**
```
1. Source: Code commit
2. Build: Compile code
3. Test: Run automated tests
4. Package: Create artifacts (Docker image, JAR, etc.)
5. Deploy: Deploy to staging
6. Test: Run E2E tests
7. Deploy: Deploy to production
8. Monitor: Track performance and errors
```

---

### **Q9: What are the different Git workflows you know?**

**Answer:**

**1. Centralized Workflow:**
Everyone works on `main` branch (like SVN).

```bash
git pull origin main
# Make changes
git commit -am "Update feature"
git push origin main
```

**Pros:** Simple, easy for small teams  
**Cons:** No isolation, conflicts frequent

---

**2. Feature Branch Workflow:**
Each feature gets its own branch.

```bash
git checkout -b feature/shopping-cart
# Work on feature
git commit -am "Implement shopping cart"
git push origin feature/shopping-cart
# Create pull request → code review → merge to main
```

**Pros:** Isolated development, code review before merge  
**Cons:** Can get messy with many branches

---

**3. Gitflow Workflow:**
Structured workflow with specific branch types.

**Branches:**
- `main`: Production code
- `develop`: Integration branch
- `feature/*`: New features (branch from develop)
- `release/*`: Release preparation (branch from develop)
- `hotfix/*`: Emergency fixes (branch from main)

```bash
# Start feature
git checkout develop
git checkout -b feature/user-auth
git commit -am "Add authentication"
git checkout develop
git merge feature/user-auth

# Release
git checkout -b release/1.0.0 develop
# Bug fixes, version bump
git checkout main
git merge release/1.0.0
git tag v1.0.0
git checkout develop
git merge release/1.0.0

# Hotfix
git checkout -b hotfix/1.0.1 main
git commit -am "Fix critical bug"
git checkout main
git merge hotfix/1.0.1
git tag v1.0.1
git checkout develop
git merge hotfix/1.0.1
```

**Pros:** Clear structure, good for releases  
**Cons:** Complex, overhead for small projects

---

**4. Forking Workflow:**
Used in open-source projects. Each developer has their own server-side repository.

```bash
# Fork repository on GitHub
# Clone your fork
git clone https://github.com/your-username/repo.git

# Add upstream
git remote add upstream https://github.com/original/repo.git

# Create feature branch
git checkout -b feature/new-feature

# Push to your fork
git push origin feature/new-feature

# Create pull request to upstream

# Keep fork updated
git fetch upstream
git merge upstream/main
```

**Pros:** No write access needed to main repo, clean contribution process  
**Cons:** More steps for contributors

---

**5. Trunk-Based Development:**
Developers work in short-lived branches (< 1 day) or directly on main.

```bash
git checkout main
git pull origin main
# Make small change
git commit -am "Small incremental change"
git push origin main
```

**Pros:** Simple, fast integration, suits CI/CD  
**Cons:** Requires discipline, feature flags for incomplete features

---

**Comparison:**

| Workflow | Complexity | Team Size | Use Case |
|----------|-----------|-----------|----------|
| Centralized | Low | Small | Simple projects |
| Feature Branch | Medium | Medium | Most projects |
| Gitflow | High | Large | Scheduled releases |
| Forking | Medium | Any | Open source |
| Trunk-Based | Low | Any | High-velocity teams |

---

### **Q10: How do you undo the last commit?**

**Answer:**

Depends on whether you've pushed the commit and what you want to keep.

**Scenario 1: Undo commit, keep changes staged**
```bash
git reset --soft HEAD~1

# Changes are still staged
# Useful when you want to modify the commit message or add more files
```

**Scenario 2: Undo commit, keep changes unstaged**
```bash
git reset HEAD~1
# or
git reset --mixed HEAD~1

# Changes are kept but unstaged
# Useful when you want to reorganize what goes into the commit
```

**Scenario 3: Undo commit, discard all changes**
```bash
git reset --hard HEAD~1

# Everything is gone
# Useful when commit was completely wrong
```

**Scenario 4: Undo commit that's already pushed (public)**
```bash
# DON'T use reset for pushed commits!
# Use revert instead (creates new commit)
git revert HEAD
git push origin main

# This is safe for collaborators
```

**Scenario 5: Change last commit message**
```bash
git commit --amend -m "New commit message"

# If already pushed
git push --force-with-lease origin main
# (Only if you're sure no one else pulled it)
```

**Scenario 6: Add forgotten files to last commit**
```bash
git add forgotten-file.txt
git commit --amend --no-edit

# Keeps same commit message
```

**Multiple Commits:**
```bash
# Undo last 3 commits, keep changes
git reset HEAD~3

# Undo last 3 commits, discard changes
git reset --hard HEAD~3

# Interactive rebase to edit/squash/reorder
git rebase -i HEAD~3
```

**Visual:**
```bash
# Before
C1---C2---C3---C4 (HEAD)

# After git reset --soft HEAD~1
C1---C2---C3 (HEAD)
# C4 changes are staged

# After git reset HEAD~1
C1---C2---C3 (HEAD)
# C4 changes are in working directory

# After git reset --hard HEAD~1
C1---C2---C3 (HEAD)
# C4 changes are gone

# After git revert HEAD
C1---C2---C3---C4---C5 (HEAD)
# C5 undoes C4, history preserved
```

**Recovery (if you messed up):**
```bash
# Find lost commit
git reflog
# abc123 HEAD@{0}: reset: moving to HEAD~1
# def456 HEAD@{1}: commit: Lost commit message

# Recover it
git checkout def456
# or
git reset --hard def456
```

---

### **Q11: What is the purpose of `.gitignore` file?**

**Answer:**

`.gitignore` file specifies intentionally untracked files that Git should ignore. These files won't be staged, committed, or pushed to the repository.

**Why Use .gitignore:**
- Prevent sensitive data (passwords, API keys) from being committed
- Exclude build artifacts and dependencies
- Reduce repository size
- Keep repository clean and focused on source code

**Common Entries:**

```gitignore
# Dependencies
node_modules/
vendor/
*.pyc

# Build outputs
dist/
build/
*.exe
*.dll
*.jar

# Environment files
.env
.env.local
.env.production

# IDE files
.vscode/
.idea/
*.swp
*.swo
.DS_Store

# Logs
logs/
*.log
npm-debug.log*

# OS files
Thumbs.db
.DS_Store

# Temporary files
*.tmp
*.temp
~*

# Test coverage
coverage/
.nyc_output/

# Cache
.cache/
.parcel-cache/

# Sensitive files
config/secrets.yml
*.pem
*.key
```

**Patterns:**

```gitignore
# Ignore all .txt files
*.txt

# Except this one
!important.txt

# Ignore directory
logs/

# Ignore files in root only
/TODO

# Ignore files in any directory named temp
**/temp

# Ignore all .log files in logs directory and subdirectories
logs/**/*.log
```

**How to Use:**

```bash
# Create .gitignore
touch .gitignore

# Add patterns
echo "node_modules/" >> .gitignore
echo ".env" >> .gitignore

# Commit .gitignore
git add .gitignore
git commit -m "Add .gitignore"
```

**Already Committed Files:**

If you accidentally committed files that should be ignored:

```bash
# Remove from Git but keep locally
git rm --cached filename.txt

# Remove directory
git rm -r --cached node_modules/

# Commit removal
git commit -m "Remove ignored files"
```

**Global .gitignore:**

For patterns that apply to all your repositories:

```bash
# Create global .gitignore
touch ~/.gitignore_global

# Add patterns
echo ".DS_Store" >> ~/.gitignore_global
echo ".vscode/" >> ~/.gitignore_global

# Configure Git to use it
git config --global core.excludesfile ~/.gitignore_global
```

**Check if File is Ignored:**

```bash
# Check specific file
git check-ignore -v filename.txt
# Output: .gitignore:2:*.txt    filename.txt

# Check all ignored files
git status --ignored
```

**Templates:**

Use gitignore.io or GitHub's templates:
```bash
# Generate .gitignore for Node.js
curl -L https://www.toptal.com/developers/gitignore/api/node > .gitignore
```

**Example for Node.js Project:**

```gitignore
# Logs
logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Runtime data
pids
*.pid
*.seed
*.pid.lock

# Directory for instrumented libs
lib-cov

# Coverage directory
coverage
.nyc_output

# Dependency directories
node_modules/
jspm_packages/

# Optional npm cache
.npm

# Optional eslint cache
.eslintcache

# Production build
dist/
build/

# Environment variables
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# Editor directories and files
.idea
.vscode
*.suo
*.ntvs*
*.njsproj
*.sln
*.sw?
```

---

### **Q12: Explain Git tags and their types.**

**Answer:**

**Git tags** are references to specific points in Git history, typically used to mark release versions (v1.0, v2.0, etc.).

**Types of Tags:**

**1. Lightweight Tags:**
Simple pointer to a commit, like a branch that doesn't change.

```bash
# Create lightweight tag
git tag v1.0.0

# Tag specific commit
git tag v0.9.0 abc123
```

**2. Annotated Tags (Recommended):**
Full objects stored in Git database with tagger name, email, date, and message.

```bash
# Create annotated tag
git tag -a v1.0.0 -m "Release version 1.0.0"

# Tag with detailed message
git tag -a v2.0.0 -m "Major release v2.0.0

New Features:
- User authentication
- Payment integration
- Admin dashboard"

# Tag specific commit
git tag -a v1.5.0 abc123 -m "Hotfix release"
```

**Common Tag Operations:**

```bash
# List all tags
git tag

# List tags with pattern
git tag -l "v1.*"
# Output: v1.0.0, v1.0.1, v1.1.0

# Show tag details
git show v1.0.0

# Push tag to remote
git push origin v1.0.0

# Push all tags
git push origin --tags

# Delete local tag
git tag -d v1.0.0

# Delete remote tag
git push origin --delete v1.0.0
# or
git push origin :refs/tags/v1.0.0

# Checkout tag (detached HEAD)
git checkout v1.0.0

# Create branch from tag
git checkout -b hotfix-1.0.1 v1.0.0
```

**Semantic Versioning:**

Tags typically follow semantic versioning (SemVer): `MAJOR.MINOR.PATCH`

```
v1.0.0 → Initial release
v1.0.1 → Bug fixes (patch)
v1.1.0 → New features (minor)
v2.0.0 → Breaking changes (major)
```

**Example Release Workflow:**

```bash
# Finish feature development
git checkout main
git merge develop

# Create release tag
git tag -a v1.2.0 -m "Release v1.2.0

New Features:
- Dark mode support
- Export functionality
- Improved performance

Bug Fixes:
- Fixed login issue
- Resolved memory leak"

# Push to remote
git push origin main
git push origin v1.2.0

# GitHub/GitLab will show this as a release
```

**List Tags with Commit Info:**

```bash
git log --oneline --decorate
# Output:
# abc123 (tag: v2.0.0, main) Release v2.0.0
# def456 (tag: v1.5.0) Hotfix v1.5.0
# ghi789 (tag: v1.0.0) Initial release
```

**Compare Tags:**

```bash
# See differences between versions
git diff v1.0.0 v2.0.0

# See commits between tags
git log v1.0.0..v2.0.0
```

**Use in CI/CD:**

```yaml
# GitHub Actions - trigger on tags
on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - name: Create Release
        run: echo "Releasing ${{ github.ref_name }}"
```

---

### **Q13: What is `git cherry-pick` and when would you use it?**

**Answer:**

`git cherry-pick` applies changes from specific commit(s) from one branch to another, without merging the entire branch.

**Use Cases:**

**1. Apply hotfix to multiple branches:**
```bash
# Bug fixed on develop branch (commit abc123)
# Need same fix on main and release-1.0

git checkout main
git cherry-pick abc123

git checkout release-1.0
git cherry-pick abc123
```

**2. Move commit to different branch:**
```bash
# Accidentally committed to wrong branch
git checkout correct-branch
git cherry-pick abc123

# Remove from wrong branch
git checkout wrong-branch
git reset --hard HEAD~1
```

**3. Apply specific features:**
```bash
# Want only feature X from feature branch, not all commits
git checkout main
git cherry-pick def456  # Commit that implements feature X
```

**Commands:**

```bash
# Cherry-pick single commit
git cherry-pick abc123

# Cherry-pick multiple commits
git cherry-pick abc123 def456 ghi789

# Cherry-pick range (not including start)
git cherry-pick start-commit..end-commit

# Cherry-pick without auto-commit
git cherry-pick --no-commit abc123
# Make additional changes
git commit -m "Cherry-picked and modified"

# Continue after resolving conflicts
git cherry-pick --continue

# Abort cherry-pick
git cherry-pick --abort
```

**Example Scenario:**

```bash
# Situation: Critical bug fix in develop, need in production

# develop branch
git log --oneline
# abc123 Fix critical security vulnerability
# def456 Add new feature
# ghi789 Update dependencies

# Apply only the security fix to main
git checkout main
git cherry-pick abc123

# Commit abc123 is now on main
# Other commits (def456, ghi789) are not affected
```

**Handling Conflicts:**

```bash
git cherry-pick abc123
# CONFLICT (content): Merge conflict in file.txt

# Resolve conflict manually
# Edit file.txt

git add file.txt
git cherry-pick --continue
```

**Visual:**

```
Before:
main:    C1---C2---C5
develop: C1---C2---C3---C4

After cherry-picking C3:
main:    C1---C2---C5---C3'
develop: C1---C2---C3---C4

(C3' is a new commit with same changes as C3)
```

**Best Practices:**

- Use for small, isolated commits
- Avoid cherry-picking large features (use merge/rebase instead)
- Document why you cherry-picked
- Note that cherry-pick creates duplicate commits (different hashes)

---

### **Q14: What are the main stages in a typical CI/CD pipeline?**

**Answer:**

A typical CI/CD pipeline has multiple stages that automate the software delivery process from code commit to production.

**Complete Pipeline Stages:**

**1. Source Stage:**
```
- Developer commits code
- Version control webhook triggers pipeline
- Code is checked out from repository
```

**2. Build Stage:**
```
- Install dependencies (npm install, pip install, etc.)
- Compile code (Java → JAR, TypeScript → JavaScript)
- Bundle assets
- Create build artifacts
```

```yaml
# Example
- run: npm ci
- run: npm run build
```

**3. Test Stage:**
```
- Unit tests
- Integration tests
- Code coverage analysis
- Linting and code quality checks
```

```yaml
- run: npm run lint
- run: npm test
- run: npm run coverage
```

**4. Security Stage:**
```
- Dependency vulnerability scanning
- SAST (Static Application Security Testing)
- Secrets scanning
- License compliance check
```

```yaml
- run: npm audit
- run: snyk test
- run: trivy scan
```

**5. Package Stage:**
```
- Create Docker image
- Build deployment package
- Version tagging
- Push to artifact registry
```

```yaml
- run: docker build -t myapp:$VERSION .
- run: docker push myapp:$VERSION
```

**6. Deploy to Staging:**
```
- Deploy to staging environment
- Run smoke tests
- Run E2E tests
- Performance tests
```

```yaml
- run: kubectl apply -f k8s/staging/
- run: npm run test:e2e
```

**7. Manual Approval (Optional):**
```
- QA approval
- Product owner approval
- Compliance check
```

**8. Deploy to Production:**
```
- Database migrations
- Deploy application
- Blue-green deployment or canary release
- Health checks
```

```yaml
- run: npm run migrate
- run: kubectl apply -f k8s/production/
- run: curl https://api.example.com/health
```

**9. Post-Deployment:**
```
- Monitoring setup
- Alert configuration
- Log aggregation
- Performance tracking
```

**10. Rollback (if needed):**
```
- Automated rollback on health check failure
- Manual rollback option
```

**Visual Flow:**

```
┌────────┐   ┌────────┐   ┌────────┐   ┌─────────┐   ┌────────┐
│ Commit │──▶│ Build  │──▶│  Test  │──▶│Security │──▶│Package │
└────────┘   └────────┘   └────────┘   └─────────┘   └────────┘
                                                           │
                                                           ▼
                                                     ┌──────────┐
                                                     │  Deploy  │
                                                     │  Staging │
                                                     └────┬─────┘
                                                          │
                                                          ▼
                                                     ┌──────────┐
                                                     │ Approval │
                                                     └────┬─────┘
                                                          │
                                                          ▼
                                                     ┌──────────┐
                                                     │  Deploy  │
                                                     │Production│
                                                     └────┬─────┘
                                                          │
                                                          ▼
                                                     ┌──────────┐
                                                     │ Monitor  │
                                                     └──────────┘
```

**Complete Example (GitHub Actions):**

```yaml
name: Complete CI/CD Pipeline

on:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v3
        with:
          name: dist
          path: dist/

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run coverage

  security:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm audit
      - run: trivy fs .

  deploy-staging:
    needs: security
    runs-on: ubuntu-latest
    steps:
      - run: deploy-to-staging.sh
      - run: npm run test:e2e

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production
    steps:
      - run: deploy-to-production.sh
      - run: health-check.sh
```

**Key Principles:**

1. **Fail Fast**: Stop pipeline early if critical test fails
2. **Parallel Execution**: Run independent stages simultaneously
3. **Idempotency**: Pipeline should produce same result every time
4. **Visibility**: Clear logs and notifications
5. **Rollback Capability**: Easy to revert to previous version

---

### **Q15: What is Docker and how is it used in CI/CD?**

**Answer:**

**Docker** is a containerization platform that packages applications and dependencies into isolated containers that can run consistently across different environments.

**Why Docker in CI/CD:**

**1. Consistency:**
```
"Works on my machine" problem solved
Development === Staging === Production
```

**2. Isolation:**
```
Each service has its own container
No dependency conflicts
```

**3. Portability:**
```
Build once, run anywhere
Easy to move between cloud providers
```

**4. Speed:**
```
Faster than VMs
Quick startup and shutdown
```

**Core Concepts:**

**1. Dockerfile:**
Blueprint for building Docker image.

```dockerfile
# Multi-stage build
FROM node:18-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy source code
COPY . .

# Build application
RUN npm run build

# Production image
FROM node:18-alpine

WORKDIR /app

# Copy only necessary files
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./

# Security: Run as non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001
USER nodejs

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node healthcheck.js || exit 1

# Start application
CMD ["node", "dist/index.js"]
```

**2. Docker Image:**
Read-only template used to create containers.

```bash
# Build image
docker build -t myapp:1.0.0 .

# List images
docker images

# Remove image
docker rmi myapp:1.0.0
```

**3. Docker Container:**
Running instance of an image.

```bash
# Run container
docker run -d -p 3000:3000 --name myapp myapp:1.0.0

# List running containers
docker ps

# Stop container
docker stop myapp

# Remove container
docker rm myapp

# View logs
docker logs myapp

# Execute command in container
docker exec -it myapp sh
```

**Docker in CI/CD Pipeline:**

**GitHub Actions Example:**

```yaml
name: Docker CI/CD

on:
  push:
    branches: [ main ]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v2
    
    - name: Log in to Docker Hub
      uses: docker/login-action@v2
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_PASSWORD }}
    
    - name: Extract metadata
      id: meta
      uses: docker/metadata-action@v4
      with:
        images: username/myapp
        tags: |
          type=ref,event=branch
          type=sha,prefix={{branch}}-
          type=semver,pattern={{version}}
    
    - name: Build and push Docker image
      uses: docker/build-push-action@v4
      with:
        context: .
        push: true
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=registry,ref=username/myapp:buildcache
        cache-to: type=registry,ref=username/myapp:buildcache,mode=max
    
  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    
    steps:
    - name: Deploy to production
      run: |
        ssh user@server "docker pull username/myapp:main && \
        docker stop myapp || true && \
        docker rm myapp || true && \
        docker run -d -p 80:3000 --name myapp username/myapp:main"
```

**Docker Compose for Testing:**

```yaml
# docker-compose.test.yml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile.test
    environment:
      - NODE_ENV=test
      - DATABASE_URL=postgresql://postgres:password@db:5432/testdb
    depends_on:
      - db
      - redis
    command: npm test

  db:
    image: postgres:14-alpine
    environment:
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=testdb

  redis:
    image: redis:7-alpine
```

**CI Pipeline with Docker Compose:**

```yaml
- name: Run tests with Docker Compose
  run: |
    docker-compose -f docker-compose.test.yml up --build --abort-on-container-exit
    docker-compose -f docker-compose.test.yml down
```

**Best Practices:**

**1. Multi-stage builds:**
```dockerfile
# Reduces final image size
FROM node:18 AS builder
# Build stage

FROM node:18-alpine
# Production stage - much smaller
```

**2. .dockerignore:**
```
node_modules
.git
.env
*.log
coverage
```

**3. Layer caching:**
```dockerfile
# Copy package files first
COPY package*.json ./
RUN npm ci

# Then copy source (changes more frequently)
COPY . .
```

**4. Security:**
```dockerfile
# Use official images
FROM node:18-alpine

# Run as non-root
USER nodejs

# Scan for vulnerabilities
RUN apk update && apk upgrade
```

**5. Health checks:**
```dockerfile
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:3000/health || exit 1
```

**Container Registry Options:**
- Docker Hub
- GitHub Container Registry (ghcr.io)
- AWS ECR
- Google Container Registry (GCR)
- Azure Container Registry (ACR)

---

### **Q16: How do you handle secrets in CI/CD pipelines?**

**Answer:**

Secrets (API keys, passwords, tokens) must NEVER be committed to version control. CI/CD platforms provide secure ways to manage secrets.

**1. GitHub Actions Secrets:**

```yaml
# Add secrets in: Repository → Settings → Secrets and variables → Actions

name: Deploy

on: [push]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to production
        env:
          API_KEY: ${{ secrets.API_KEY }}
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          AWS_ACCESS_KEY: ${{ secrets.AWS_ACCESS_KEY }}
        run: |
          echo "Deploying with secure credentials"
          deploy.sh
```

**Secret Types:**
- **Repository secrets**: Available to specific repository
- **Environment secrets**: Environment-specific (staging, production)
- **Organization secrets**: Shared across org repositories

**2. GitLab CI/CD Variables:**

```yaml
# Settings → CI/CD → Variables

deploy:
  script:
    - echo "Database: $DATABASE_URL"
    - echo "API Key: $API_KEY"
  only:
    - main
```

**Variable Types:**
- **Protected**: Only available on protected branches
- **Masked**: Hidden in job logs
- **Environment-specific**: Different values per environment

**3. AWS Secrets Manager:**

```yaml
- name: Get secrets from AWS
  run: |
    SECRET=$(aws secretsmanager get-secret-value \
      --secret-id prod/app/secrets \
      --query SecretString \
      --output text)
    
    export DATABASE_URL=$(echo $SECRET | jq -r '.DATABASE_URL')
    export API_KEY=$(echo $SECRET | jq -r '.API_KEY')
```

**4. HashiCorp Vault:**

```yaml
- name: Import secrets from Vault
  uses: hashicorp/vault-action@v2
  with:
    url: https://vault.example.com
    token: ${{ secrets.VAULT_TOKEN }}
    secrets: |
      secret/data/production database_url | DATABASE_URL ;
      secret/data/production api_key | API_KEY
```

**5. Environment Files:**

```yaml
# .env.example (committed to repo)
DATABASE_URL=
API_KEY=
JWT_SECRET=

# .env (NOT committed, in .gitignore)
DATABASE_URL=postgresql://...
API_KEY=abc123...
JWT_SECRET=secret123...
```

**CI/CD Pipeline:**
```yaml
- name: Create .env file
  run: |
    echo "DATABASE_URL=${{ secrets.DATABASE_URL }}" >> .env
    echo "API_KEY=${{ secrets.API_KEY }}" >> .env
    echo "JWT_SECRET=${{ secrets.JWT_SECRET }}" >> .env

- name: Deploy with secrets
  run: docker-compose up -d
```

**Best Practices:**

**1. Never hardcode secrets:**
```yaml
# ❌ BAD
- run: |
    export API_KEY="hardcoded-secret-123"
    deploy.sh

# ✅ GOOD
- run: |
    export API_KEY="${{ secrets.API_KEY }}"
    deploy.sh
```

**2. Use environment-specific secrets:**
```yaml
deploy_staging:
  environment: staging
  steps:
    - run: deploy.sh
      env:
        API_KEY: ${{ secrets.STAGING_API_KEY }}

deploy_production:
  environment: production
  steps:
    - run: deploy.sh
      env:
        API_KEY: ${{ secrets.PRODUCTION_API_KEY }}
```

**3. Rotate secrets regularly:**
```bash
# Automated secret rotation
- name: Rotate API key
  if: github.event.schedule == '0 0 1 * *'  # Monthly
  run: rotate-api-key.sh
```

**4. Scan for exposed secrets:**
```yaml
- name: Scan for secrets
  uses: trufflesecurity/trufflehog@main
  with:
    path: ./
    base: ${{ github.event.repository.default_branch }}
```

**5. Use secret detection in pre-commit:**
```bash
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/Yelp/detect-secrets
    rev: v1.4.0
    hooks:
      - id: detect-secrets
```

**6. Minimal exposure:**
```yaml
# Only expose secrets to jobs that need them
jobs:
  build:
    # No secrets needed
    steps:
      - run: npm run build
  
  deploy:
    # Secrets only here
    env:
      API_KEY: ${{ secrets.API_KEY }}
    steps:
      - run: deploy.sh
```

**7. Audit secret usage:**
```yaml
- name: Log secret access (without exposing value)
  run: |
    echo "API_KEY accessed at $(date)" >> audit.log
    echo "API_KEY length: ${#API_KEY}" >> audit.log
```

**Secret Management Services:**
- AWS Secrets Manager
- Azure Key Vault
- Google Secret Manager
- HashiCorp Vault
- Doppler
- 1Password Secrets Automation

**Example with Multiple Secret Sources:**

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Get secrets from AWS Secrets Manager
        run: |
          aws secretsmanager get-secret-value \
            --secret-id prod/app/config \
            --query SecretString \
            --output text > secrets.json
      
      - name: Deploy with secrets
        run: |
          export DATABASE_URL=$(jq -r '.DATABASE_URL' secrets.json)
          export API_KEY=$(jq -r '.API_KEY' secrets.json)
          deploy.sh
      
      - name: Clean up
        if: always()
        run: rm -f secrets.json
```

---

### **Q17: What is the difference between Continuous Delivery and Continuous Deployment?**

**Answer:**

Both are part of CI/CD, but differ in the final deployment step.

**Continuous Delivery (CD):**
- Code is automatically built, tested, and prepared for release
- **Requires manual approval** before deploying to production
- Release can happen at any time with one click
- Production deployment is a business decision

**Continuous Deployment:**
- Everything in Continuous Delivery, plus:
- **Automatic deployment to production** without manual intervention
- Every change that passes tests goes to production automatically
- Truly continuous - no human gatekeeping

**Visual Comparison:**

```
CONTINUOUS DELIVERY:
Commit → Build → Test → Stage → [MANUAL APPROVAL] → Production

CONTINUOUS DEPLOYMENT:
Commit → Build → Test → Stage → Production (automatic)
```

**Continuous Delivery Example:**

```yaml
# GitHub Actions
jobs:
  deploy_staging:
    runs-on: ubuntu-latest
    steps:
      - run: deploy-to-staging.sh
  
  deploy_production:
    needs: deploy_staging
    runs-on: ubuntu-latest
    environment:
      name: production  # Requires approval
    steps:
      - run: deploy-to-production.sh
```

**Continuous Deployment Example:**

```yaml
# Fully automated - no approval
jobs:
  deploy:
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    steps:
      - run: npm run build
      - run: npm test
      - run: deploy-to-production.sh
```

**When to Use:**

**Continuous Delivery:**
- Regulated industries (finance, healthcare)
- B2B products with scheduled releases
- When business wants control over release timing
- Large, infrequent updates

**Continuous Deployment:**
- SaaS products
- Consumer apps
- Fast-moving startups
- When you have strong automated testing
- Small, frequent updates

**Requirements for Continuous Deployment:**

```
✅ Comprehensive automated tests
✅ Feature flags for incomplete features
✅ Robust monitoring and alerting
✅ Fast rollback capability
✅ Culture of automation and trust
```

**Example with Feature Flags:**

```javascript
// Deploy code with feature hidden behind flag
function checkoutPage() {
  if (featureFlags.newCheckout) {
    return <NewCheckout />;  // Deployed but not active
  }
  return <OldCheckout />;
}

// Later, enable feature without deploying
featureFlags.newCheckout = true;
```

**Comparison Table:**

| Aspect | Continuous Delivery | Continuous Deployment |
|--------|-------------------|---------------------|
| **Deployment to prod** | Manual | Automatic |
| **Release frequency** | On-demand | Every commit |
| **Human approval** | Required | Not required |
| **Business control** | High | Low |
| **Risk** | Lower (controlled) | Higher (automated) |
| **Speed** | Fast | Fastest |
| **Best for** | Scheduled releases | Continuous updates |

**Hybrid Approach:**

```yaml
# Auto-deploy to production, but with safeguards
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - run: npm test
      
      - name: Deploy to production
        run: deploy-to-production.sh
      
      - name: Canary deployment
        run: deploy-to-10-percent.sh
      
      - name: Monitor metrics
        run: sleep 300 && check-error-rate.sh
      
      - name: Full rollout or rollback
        run: |
          if [ $ERROR_RATE -lt 1 ]; then
            deploy-to-100-percent.sh
          else
            rollback.sh
            exit 1
          fi
```

---

### **Q18: What is blue-green deployment?**

**Answer:**

**Blue-green deployment** is a release strategy that reduces downtime and risk by running two identical production environments (Blue and Green) and switching traffic between them.

**How It Works:**

**Setup:**
```
Blue environment  → Currently serving traffic (v1.0)
Green environment → Idle (ready for new version)
```

**Deployment Process:**

```
1. Blue is live with v1.0
   Load Balancer → Blue (v1.0) ✅
                   Green (idle)

2. Deploy v2.0 to Green
   Load Balancer → Blue (v1.0) ✅
                   Green (v2.0 deployed)

3. Test Green environment
   - Smoke tests
   - Health checks
   - Validation

4. Switch traffic to Green
   Load Balancer → Blue (v1.0)
                   Green (v2.0) ✅

5. Blue becomes standby
   - Quick rollback available
   - Can be used for next deployment
```

**Benefits:**

**1. Zero Downtime:**
```
Traffic switches instantly
No service interruption
```

**2. Easy Rollback:**
```
If problems occur, switch back to Blue immediately
No need to redeploy
```

**3. Testing in Production:**
```
Test Green with production data before switch
Verify everything works
```

**Implementation Example:**

**Using Kubernetes:**

```yaml
# blue-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: blue
  template:
    metadata:
      labels:
        app: myapp
        version: blue
    spec:
      containers:
      - name: myapp
        image: myapp:1.0.0
---
# green-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: green
  template:
    metadata:
      labels:
        app: myapp
        version: green
    spec:
      containers:
      - name: myapp
        image: myapp:2.0.0
---
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  selector:
    app: myapp
    version: blue  # Switch to 'green' to change traffic
  ports:
  - port: 80
    targetPort: 3000
```

**Switching Traffic:**

```bash
# Currently on blue
kubectl patch service myapp-service -p '{"spec":{"selector":{"version":"green"}}}'

# Rollback if needed
kubectl patch service myapp-service -p '{"spec":{"selector":{"version":"blue"}}}'
```

**Using AWS with Load Balancer:**

```bash
# Deploy new version to green instances
aws deploy create-deployment \
  --application-name myapp \
  --deployment-group-name green \
  --s3-location bucket=mybucket,key=app-v2.zip

# Update load balancer to point to green
aws elbv2 modify-target-group \
  --target-group-arn arn:aws:elasticloadbalancing:...:green \
  --targets Id=i-green-1 Id=i-green-2
```

**CI/CD Pipeline with Blue-Green:**

```yaml
# GitHub Actions
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Determine inactive environment
        id: env
        run: |
          ACTIVE=$(kubectl get service myapp -o jsonpath='{.spec.selector.version}')
          if [ "$ACTIVE" == "blue" ]; then
            echo "inactive=green" >> $GITHUB_OUTPUT
          else
            echo "inactive=blue" >> $GITHUB_OUTPUT
          fi
      
      - name: Deploy to inactive environment
        run: |
          kubectl set image deployment/app-${{ steps.env.outputs.inactive }} \
            myapp=myapp:${{ github.sha }}
      
      - name: Wait for rollout
        run: |
          kubectl rollout status deployment/app-${{ steps.env.outputs.inactive }}
      
      - name: Run smoke tests
        run: |
          kubectl port-forward deployment/app-${{ steps.env.outputs.inactive }} 8080:3000 &
          sleep 5
          curl -f http://localhost:8080/health || exit 1
      
      - name: Switch traffic
        run: |
          kubectl patch service myapp-service \
            -p '{"spec":{"selector":{"version":"${{ steps.env.outputs.inactive }}"}}}'
      
      - name: Monitor for 5 minutes
        run: |
          sleep 300
          ERROR_RATE=$(check-error-rate.sh)
          if [ $ERROR_RATE -gt 1 ]; then
            echo "High error rate, rolling back"
            kubectl patch service myapp-service \
              -p '{"spec":{"selector":{"version":"${{ steps.env.outputs.active }}"}}}'
            exit 1
          fi
```

**Comparison with Other Strategies:**

| Strategy | Downtime | Rollback | Resource Usage | Complexity |
|----------|----------|----------|----------------|-----------|
| **Blue-Green** | Zero | Instant | 2x (temporary) | Medium |
| **Rolling** | Zero | Slow | 1x | Low |
| **Canary** | Zero | Gradual | 1x + small % | High |
| **Recreate** | Yes | Slow | 1x | Low |

**Challenges:**

**1. Database Migrations:**
```
Problem: Blue and Green may have different schemas
Solution: 
- Backward-compatible migrations
- Separate database per environment
- Or use same database with compatible schemas
```

**2. Cost:**
```
Need double resources during deployment
Solution: Use auto-scaling, temporary extra instances
```

**3. Stateful Applications:**
```
Problem: User sessions on Blue lost when switching
Solution: 
- Shared session store (Redis)
- Sticky sessions
- Or drain connections before switch
```

**Example with Session Handling:**

```bash
# 1. Stop new traffic to Blue
aws elbv2 modify-target-group --deregister-targets

# 2. Wait for existing connections to drain
sleep 300

# 3. Switch all traffic to Green
aws elbv2 modify-target-group --register-green-targets

# 4. Keep Blue running for quick rollback
# Terminate Blue after confidence period (e.g., 24 hours)
```

---

### **Q19: How do you rollback a failed deployment?**

**Answer:**

Rollback strategies vary based on deployment method and infrastructure. Here are the most common approaches:

**1. Git Revert + Redeploy:**

```bash
# Identify bad commit
git log --oneline
# abc123 Bad deployment
# def456 Last good deployment

# Option A: Revert commit (creates new commit)
git revert abc123
git push origin main
# CI/CD automatically deploys

# Option B: Reset to previous commit (rewrites history)
git reset --hard def456
git push --force origin main
# (Only if commit not public)
```

**2. Kubernetes Rollback:**

```bash
# Check deployment history
kubectl rollout history deployment/myapp

# Rollback to previous version
kubectl rollout undo deployment/myapp

# Rollback to specific revision
kubectl rollout undo deployment/myapp --to-revision=3

# Check rollback status
kubectl rollout status deployment/myapp

# View details
kubectl describe deployment myapp
```

**CI/CD Automated Rollback:**

```yaml
# GitHub Actions with automatic rollback
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy new version
        id: deploy
        run: kubectl set image deployment/myapp myapp=myapp:${{ github.sha }}
      
      - name: Wait for rollout
        run: kubectl rollout status deployment/myapp --timeout=5m
      
      - name: Health check
        id: health
        run: |
          sleep 30
          HEALTH=$(curl -s -o /dev/null -w "%{http_code}" https://api.example.com/health)
          if [ $HEALTH -ne 200 ]; then
            echo "Health check failed"
            exit 1
          fi
      
      - name: Rollback on failure
        if: failure()
        run: |
          echo "Deployment failed, rolling back"
          kubectl rollout undo deployment/myapp
          
      - name: Notify team
        if: failure()
        uses: 8398a7/action-slack@v3
        with:
          status: failure
          text: 'Deployment failed and rolled back'
```

**3. Blue-Green Rollback:**

```bash
# Simply switch back to previous environment
kubectl patch service myapp-service \
  -p '{"spec":{"selector":{"version":"blue"}}}'

# Instant rollback, no redeployment needed
```

**4. Docker Container Rollback:**

```bash
# Check running containers
docker ps

# Stop current version
docker stop myapp
docker rm myapp

# Run previous version
docker run -d --name myapp -p 80:3000 myapp:previous-tag

# Or with Docker Compose
docker-compose down
git checkout previous-commit
docker-compose up -d
```

**5. AWS ECS/Fargate Rollback:**

```bash
# List task definitions
aws ecs list-task-definitions --family-prefix myapp

# Update service to previous task definition
aws ecs update-service \
  --cluster production \
  --service myapp \
  --task-definition myapp:12  # Previous revision
```

**6. Automated Rollback Based on Metrics:**

```yaml
# GitLab CI with metric-based rollback
deploy:
  script:
    - deploy.sh
    - |
      echo "Monitoring metrics for 5 minutes"
      sleep 300
      
      ERROR_RATE=$(curl -s https://monitoring.example.com/api/error_rate)
      RESPONSE_TIME=$(curl -s https://monitoring.example.com/api/response_time)
      
      if [ $ERROR_RATE -gt 5 ] || [ $RESPONSE_TIME -gt 1000 ]; then
        echo "Metrics threshold exceeded, rolling back"
        kubectl rollout undo deployment/myapp
        exit 1
      fi
```

**7. Database Migration Rollback:**

```bash
# Sequelize (Node.js)
npx sequelize-cli db:migrate:undo

# Rails
rails db:rollback

# Flyway (Java)
flyway undo

# Custom script
psql -d mydb -f rollback-migration-v2.sql
```

**Best Practices:**

**1. Keep Previous Versions Available:**
```yaml
# Kubernetes
spec:
  revisionHistoryLimit: 10  # Keep last 10 versions
```

**2. Test Rollback Process:**
```bash
# Regularly test rollback in staging
deploy-new-version.sh
rollback.sh
verify-old-version.sh
```

**3. Database Backward Compatibility:**
```sql
-- Bad: Breaking change
ALTER TABLE users DROP COLUMN old_field;

-- Good: Gradual migration
-- Step 1: Add new field, keep old
ALTER TABLE users ADD COLUMN new_field VARCHAR(255);

-- Step 2: Migrate data
UPDATE users SET new_field = old_field;

-- Step 3: Deploy code using new_field (but tolerates old_field)

-- Step 4: Remove old field (later deployment)
ALTER TABLE users DROP COLUMN old_field;
```

**4. Feature Flags for Instant Rollback:**
```javascript
// No deployment needed to disable feature
if (featureFlags.newCheckout && !featureFlags.checkoutRollback) {
  return <NewCheckout />;
}
return <OldCheckout />;

// Just flip flag in admin panel
featureFlags.checkoutRollback = true;  // Instant rollback
```

**5. Canary Rollback:**
```bash
# Roll out to 10% of users
deploy-canary.sh --percentage 10

# Monitor for issues
monitor.sh

# If problems, rollback canary only
rollback-canary.sh

# If good, increase gradually
deploy-canary.sh --percentage 50
deploy-canary.sh --percentage 100
```

**6. Automated Rollback Decision Tree:**

```python
def should_rollback():
    metrics = get_metrics()
    
    if metrics['error_rate'] > 5:
        log("Error rate threshold exceeded")
        return True
    
    if metrics['response_time_p95'] > 2000:
        log("Response time too high")
        return True
    
    if metrics['cpu_usage'] > 80:
        log("CPU usage too high")
        return True
    
    if metrics['failed_requests'] > 100:
        log("Too many failed requests")
        return True
    
    return False

if should_rollback():
    execute_rollback()
    notify_team("Automatic rollback triggered")
```

**7. Rollback SLA:**
```
Define target:
- Detection time: < 2 minutes
- Decision time: < 3 minutes  
- Rollback execution: < 5 minutes
- Total time to recover: < 10 minutes
```

**Complete Rollback Example:**

```yaml
# .github/workflows/deploy-with-rollback.yml
name: Deploy with Smart Rollback

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Save current version
        id: current
        run: |
          CURRENT=$(kubectl get deployment myapp -o jsonpath='{.spec.template.spec.containers[0].image}')
          echo "version=$CURRENT" >> $GITHUB_OUTPUT
      
      - name: Deploy new version
        run: kubectl set image deployment/myapp myapp=myapp:${{ github.sha }}
      
      - name: Wait for rollout
        timeout-minutes: 5
        run: kubectl rollout status deployment/myapp
      
      - name: Smoke tests
        id: smoke
        run: |
          curl -f https://api.example.com/health || exit 1
          curl -f https://api.example.com/api/test || exit 1
      
      - name: Monitor metrics
        id: monitor
        run: |
          sleep 180  # 3 minutes
          
          ERROR_RATE=$(curl -s https://grafana.example.com/api/error_rate)
          if [ $ERROR_RATE -gt 5 ]; then
            echo "error=true" >> $GITHUB_OUTPUT
            exit 1
          fi
      
      - name: Rollback on failure
        if: failure()
        run: |
          echo "Rolling back to ${{ steps.current.outputs.version }}"
          kubectl set image deployment/myapp myapp=${{ steps.current.outputs.version }}
          kubectl rollout status deployment/myapp
          
          # Verify rollback
          curl -f https://api.example.com/health || exit 1
      
      - name: Notify team
        if: always()
        run: |
          if [ "${{ job.status }}" == "failure" ]; then
            curl -X POST $SLACK_WEBHOOK \
              -d '{"text":"🚨 Deployment failed and rolled back"}'
          else
            curl -X POST $SLACK_WEBHOOK \
              -d '{"text":"✅ Deployment successful"}'
          fi
```

---

### **Q20: What is GitOps?**

**Answer:**

**GitOps** is a paradigm where Git is the single source of truth for declarative infrastructure and applications. The desired state is stored in Git, and automated processes ensure the actual state matches it.

**Core Principles:**

**1. Declarative:**
System state described declaratively (YAML, JSON).

```yaml
# kubernetes/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: myapp
        image: myapp:v1.2.0
```

**2. Versioned and Immutable:**
State stored in Git, fully versioned and immutable.

```bash
# Every change is a Git commit
git log
# abc123 Increase replicas to 5
# def456 Deploy version 1.2.0
# ghi789 Add health check probe
```

**3. Pulled Automatically:**
Agents automatically pull changes from Git and apply them.

**4. Continuously Reconciled:**
Agents continuously ensure actual state matches desired state.

**How It Works:**

```
┌──────────┐         ┌──────────┐         ┌──────────────┐
│Developer │──push──▶│   Git    │◀──pull──│GitOps Agent  │
└──────────┘         │Repository│         │(Flux/ArgoCD) │
                     └──────────┘         └──────┬───────┘
                                                  │
                                                  │apply
                                                  ▼
                                          ┌──────────────┐
                                          │  Kubernetes  │
                                          │   Cluster    │
                                          └──────────────┘
```

**Traditional CI/CD vs GitOps:**

**Traditional:**
```
Developer → Push Code → CI builds → CI deploys to K8s
                                  (Push-based)
```

**GitOps:**
```
Developer → Push Code → CI builds image → Update Git manifest
                                              ▼
                        Git ◀── Pull ── GitOps Agent → Apply to K8s
                                              (Pull-based)
```

**Popular GitOps Tools:**

**1. Flux CD:**

```bash
# Install Flux
flux install --components-extra=image-reflector-controller,image-automation-controller

# Bootstrap repository
flux bootstrap github \
  --owner=myorg \
  --repository=myapp-gitops \
  --branch=main \
  --path=clusters/production

# Flux watches this repository and auto-applies changes
```

**Repository Structure:**
```
myapp-gitops/
├── clusters/
│   ├── production/
│   │   ├── flux-system/
│   │   ├── apps/
│   │   │   └── myapp.yaml
│   │   └── infrastructure/
│   │       └── ingress.yaml
│   └── staging/
│       └── ...
```

**2. ArgoCD:**

```bash
# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Access UI
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Create application
argocd app create myapp \
  --repo https://github.com/myorg/myapp-gitops \
  --path kubernetes \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace production
```

**ArgoCD Application Manifest:**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/myapp-gitops
    targetRevision: HEAD
    path: kubernetes
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true      # Delete resources not in Git
      selfHeal: true   # Auto-sync when drift detected
```

**GitOps Workflow:**

**1. Update Application:**
```bash
# Developer updates deployment
git clone https://github.com/myorg/myapp-gitops
cd myapp-gitops

# Edit manifest
vim kubernetes/deployment.yaml
# Change image: myapp:v1.2.0 → myapp:v1.3.0

# Commit and push
git add .
git commit -m "Deploy version 1.3.0"
git push origin main
```

**2. Automatic Deployment:**
```
GitOps Agent (Flux/ArgoCD):
- Detects Git change
- Pulls new manifest
- Applies to Kubernetes
- Reports status
```

**3. Drift Detection:**
```bash
# Someone manually changes replicas
kubectl scale deployment myapp --replicas=10

# GitOps agent detects drift
# Automatically reverts to Git state (replicas=3)
```

**Benefits:**

**1. Git as Single Source of Truth:**
```
Everything in Git: deployments, configs, infrastructure
Easy to see who changed what and when
```

**2. Easy Rollback:**
```bash
# Just revert Git commit
git revert HEAD
git push

# GitOps agent automatically rolls back deployment
```

**3. Disaster Recovery:**
```bash
# Cluster destroyed?
# Just point new cluster to Git repository
flux bootstrap github --owner=myorg --repository=myapp-gitops

# Entire infrastructure and apps restored
```

**4. Audit Trail:**
```bash
# Complete history of all changes
git log --pretty=format:"%h - %an, %ar : %s"
```

**5. Pull Request Workflow:**
```bash
# Changes reviewed before deployment
git checkout -b increase-replicas
# Edit manifests
git push origin increase-replicas
# Create PR → Review → Merge → Auto-deploy
```

**CI/CD with GitOps:**

```yaml
# .github/workflows/ci.yml
name: CI

on: [push]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Docker image
        run: docker build -t myapp:${{ github.sha }} .
      
      - name: Push to registry
        run: docker push myapp:${{ github.sha }}
      
      - name: Update GitOps repository
        run: |
          git clone https://github.com/myorg/myapp-gitops
          cd myapp-gitops
          
          # Update image tag
          sed -i "s|image: myapp:.*|image: myapp:${{ github.sha }}|" kubernetes/deployment.yaml
          
          git config user.name "GitHub Actions"
          git config user.email "actions@github.com"
          git add .
          git commit -m "Update image to ${{ github.sha }}"
          git push
```

**Comparison with Traditional CI/CD:**

| Aspect | Traditional CI/CD | GitOps |
|--------|------------------|--------|
| **Deployment** | Push (CI pushes to cluster) | Pull (Agent pulls from Git) |
| **Credentials** | CI needs cluster access | No external access needed |
| **State** | Imperative commands | Declarative manifests |
| **Drift** | Manual detection | Automatic detection & fix |
| **Rollback** | Re-run pipeline | Git revert |
| **Audit** | CI logs | Git history |

**Best Practices:**

**1. Separate App and Config Repos:**
```
myapp/ (application code)
myapp-gitops/ (Kubernetes manifests)
```

**2. Environment-Specific Branches:**
```
main → production
staging → staging environment
develop → development environment
```

**3. Kustomize for Environment Variations:**
```yaml
# base/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 1

# overlays/production/kustomization.yaml
resources:
  - ../../base
patches:
  - path: replicas.yaml  # replicas: 5
```

**4. Sealed Secrets for Sensitive Data:**
```bash
# Create sealed secret (encrypted, safe for Git)
kubeseal < secret.yaml > sealed-secret.yaml
git add sealed-secret.yaml
git commit -m "Add database password"

# Sealed Secrets controller decrypts in cluster
```

---

## Summary

This comprehensive guide covers Git commands, workflows, and CI/CD pipelines from fundamentals to advanced concepts. Key takeaways:

**Git Essentials:**
- Master basic commands (add, commit, push, pull)
- Understand branching and merging strategies
- Use appropriate workflow for your team size
- Practice safe operations (never force push to main!)

**CI/CD Best Practices:**
- Automate everything
- Fail fast with quick feedback
- Secure secrets properly
- Implement proper testing at each stage
- Have rollback strategies ready
- Monitor deployments continuously

**Deployment Strategies:**
- Blue-green for zero-downtime deployments
- Canary for gradual rollouts
- GitOps for declarative infrastructure

Good luck with your interview preparation!
