Welcome to the RAG wiki!

\

This guide explains how to initialize the \`rag\_poc\` Git repository, set up the remote, create a working branch, and push your code to GitHub — step by step with actual terminal output.

\---

\## 🧰 Prerequisites

Before you begin:

\- Ensure Git is installed and configured.

\- You have SSH access to GitHub.

\- The remote GitHub repository exists at:

👉 \[\`https://github.com/bharaniKumar-0801/RAG\`\](https://github.com/bharaniKumar-0801/RAG)

\---

\## 🛠️ Step-by-Step Instructions

\### ✅ Step 1: Check Existing Remote

bharani@localhost:~/rag\_poc$ git remote -v

origin git@github.com:bharaniKumar-0801/RAG.git (fetch)

origin git@github.com:bharaniKumar-0801/RAG.git (push)

This shows the current remote repository URL for fetching and pushing. If this is outdated or incorrect, you can safely remove and re-add it in the next step.

bharani@localhost:~/rag\_poc$ git remote remove origin

bharani@localhost:~/rag\_poc$ git init

Reinitialized existing Git repository in /home/bharani/rag\_poc/.git/

This reinitializes the Git repository in the current folder, ensuring Git tracking is properly set up.

bharani@localhost:~/rag\_poc$ git remote add origin git@github.com:bharaniKumar-0801/RAG.git

This command links your local Git repository to the GitHub repository using the SSH URL.

bharani@localhost:~/rag\_poc$ git checkout -b rag\_poc\_branch

Switched to a new branch 'rag\_poc\_branch'

bharani@localhost:~/rag\_poc$ git add .

bharani@localhost:~/rag\_poc$ git commit -m "Add rag\_poc project"

\[rag\_poc\_branch be9070e\] Add rag\_poc project



bharani@localhost:~/rag\_poc$ git push -u origin rag\_poc\_branch



Explanation:

Pushes your local rag\_poc\_branch to GitHub and sets the upstream branch, so future git push/git pull commands work seamlessly.

✅ Final Result

Your branch rag\_poc\_branch is now available on GitHub.

You can create a pull request using the following link: