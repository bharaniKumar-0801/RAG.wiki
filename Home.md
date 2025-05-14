#  Git Setup for `rag_poc` Project

##  Overview
This guide documents the complete process of initializing the `rag_poc` Git repository, configuring the remote, creating a working branch, and pushing code to GitHub.

##  Prerequisites
- Git installed and configured
- SSH access to GitHub
- Existing GitHub repository at:  
  [`https://github.com/bharaniKumar-0801/RAG`](https://github.com/bharaniKumar-0801/RAG)

##  Step-by-Step Process

### 1. Verify Existing Remote Configuration
```bash
bharani@localhost:~/rag_poc$ git remote -v
```
### Output:

- origin  git@github.com:bharaniKumar-0801/RAG.git (fetch)
- origin  git@github.com:bharaniKumar-0801/RAG.git (push)

Action: Remove existing remote configuration


```bash 
bharani@localhost:~/rag_poc$ git remote remove origin
```
### 2. Initialize Git Repository

```bash
bharani@localhost:~/rag_poc$ git init
```
## Output:

Reinitialized existing Git repository in /home/bharani/rag_poc/.git/

### 3. Add New Remote Origin
bash ```
bharani@localhost:~/rag_poc$ git remote add origin git@github.com:bharaniKumar-0801/RAG.git
```

### 4. Create and Switch to New Branch
bash```
bharani@localhost:~/rag_poc$ git checkout -b rag_poc_branch
```

## Output:

Switched to a new branch 'rag_poc_branch'

### 5. Stage Changes
bash```
bharani@localhost:~/rag_poc$ git add .
```

### 6. Commit Changes

bash```
bharani@localhost:~/rag_poc$ git commit -m "Add rag_poc project"
```

## Output:

[rag_poc_branch be9070e] Add rag_poc project
 2 files changed, 0 insertions(+), 0 deletions(-)
 delete mode 100644 intuitiveobjects-rag-api.zip
 delete mode 100644 intuitiveobjects-rag-ui.zip

### 7. Push to Remote Repository
```bash
bharani@localhost:~/rag_poc$ git push -u origin rag_poc_branch
```
## Output:

- Enumerating objects: 3, done.
- Counting objects: 100% (3/3), done.
- Delta compression using up to 6 threads
- Compressing objects: 100% (2/2), done.
- Writing objects: 100% (2/2), 246 bytes | 246.00 KiB/s, done.
- Total 2 (delta 1), reused 0 (delta 0), pack-reused 0
- remote: Resolving deltas: 100% (1/1), completed with 1 local object.

remote: Create a pull request for 'rag_poc_branch' on GitHub by visiting:
remote:      https://github.com/bharaniKumar-0801/RAG/pull/new/rag_poc_branch


To github.com:bharaniKumar-0801/RAG.git
 * [new branch]      rag_poc_branch -> rag_poc_branch
branch 'rag_poc_branch' set up to track 'origin/rag_poc_branch'.

Completion
The branch rag_poc_branch is now successfully pushed to GitHub.

