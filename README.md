# AWS CI/CD Pipeline — Step 1

**Automated deployment pipeline using GitHub, AWS CodePipeline and AWS CodeDeploy**

---

## Project Overview

This project builds a fully automated CI/CD pipeline on AWS. Code is written locally in VS Code, pushed to GitHub, which automatically triggers AWS CodePipeline. CodePipeline passes the code to AWS CodeDeploy, which deploys the files to an EC2 instance running Apache — with zero manual deployment steps.

**Any git push = automatic live deployment within seconds.**

---

## Architecture

```
Developer          GitHub            AWS Cloud
──────────    ──────────────    ─────────────────────────────────
VS Code   →   git-project1  →  CodePipeline  →  CodeDeploy  →  EC2
git push      (main branch)     (Source stage)  (Deploy stage)  Apache
```

### Services Used

| Service | Role |
|---|---|
| **GitHub** | Source code repository, triggers pipeline on push |
| **AWS CodePipeline** | Orchestrates the pipeline — Source → Deploy |
| **AWS CodeDeploy** | Deploys application files to EC2 |
| **Amazon EC2** | Target server (deploy-test, t2.micro, Amazon Linux 2023) |
| **IAM** | Roles for CodeDeploy and EC2 to access AWS services |
| **appspec.yml** | Deployment instructions for CodeDeploy |

---

## Pipeline Stages

| Stage | Provider | Action |
|---|---|---|
| **Source** | GitHub (via GitHub App) | Pulls latest code from main branch |
| **Deploy** | AWS CodeDeploy | Deploys files to EC2 via appspec.yml |

---

## Project Files

```
git-project1/
├── appspec.yml              # CodeDeploy deployment instructions
├── scripts/
│   └── empty_dir.sh         # BeforeInstall hook — clears /var/www/html
├── index.html               # Main web page
├── second.html              # Second page
├── third.html               # Third page
├── .gitignore               # Excludes confidential.txt
└── confidential.txt         # NOT committed — excluded by .gitignore
```

---

## Key Configuration Files

### appspec.yml

```yaml
version: 0.0
os: linux
files:
  - source: /
    destination: /var/www/html
hooks:
  BeforeInstall:
    - location: scripts/empty_dir.sh
      timeout: 300
      runas: root
```

### scripts/empty_dir.sh

```bash
#!/bin/bash
rm -r /var/www/html/*
```

---

## IAM Roles

| Role | Policy | Purpose |
|---|---|---|
| `AWS-Codedeploy-Role` | AWSCodeDeployRole | Allows CodeDeploy to manage deployments |
| `AWS-EC2-Codedeploy-Role` | AmazonEC2RoleforAWSCodeDeploy | Allows EC2 to download artifacts from S3 |

---

## Git Commands Used

```bash
# Initial setup
git init
git config --global user.name "David"
git config user.email "davidakoduah@gmail.com"
git config --global init.defaultBranch main

# Daily workflow
git status                          # Check what's changed
git add .                           # Stage all changes
git add index.html                  # Stage single file
git commit -m "Your message"        # Commit snapshot
git push                            # Push to GitHub → triggers pipeline

# Useful commands
git diff                            # See what changed
git log -p                          # Full commit history with diffs
git restore second.html             # Recover deleted file
git rm --cached index.html          # Unstage a file
```

---

## CodeDeploy Lifecycle Events

All 7 lifecycle phases completed successfully:

| Event | Duration | Status |
|---|---|---|
| ApplicationStop | < 1 second | ✅ Succeeded |
| DownloadBundle | < 1 second | ✅ Succeeded |
| BeforeInstall | < 1 second | ✅ Succeeded |
| Install | < 1 second | ✅ Succeeded |
| AfterInstall | < 1 second | ✅ Succeeded |
| ApplicationStart | < 1 second | ✅ Succeeded |
| ValidateService | < 1 second | ✅ Succeeded |

---

## Test Results

| Test | Result |
|---|---|
| Git init and first commit | ✅ 4 files committed |
| Git restore deleted file | ✅ File recovered instantly |
| Push to GitHub | ✅ 9 objects pushed |
| CodePipeline auto-trigger on push | ✅ Pipeline fired automatically |
| CodeDeploy all lifecycle events | ✅ All 7 phases succeeded |
| Live website at EC2 public IP | ✅ Hello World page loaded |

---

## Business Case

**Problem:** Manual deployments are slow, error-prone and hard to track.

**Solution:** Automate the entire pipeline — every git push automatically deploys to the server.

**Benefits:**
- Faster releases — code live in seconds, not hours
- Fewer errors — no manual steps, no human mistakes  
- Full audit trail — every deployment logged in CodePipeline
- Consistent deployments — identical process every time
- Scales to any team size

---

## Author

**David Koduah** — Cloud Engineer  
AWS Projects Portfolio — April 2026  
github.com/stanpedlar25
