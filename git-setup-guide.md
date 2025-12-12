
**First-Time Git Setup & Push to GitHub from a VM**

This guide walks you through installing Git, configuring your identity, connecting your VM to GitHub, and pushing your code for the first time.

**🚀 1. Install Git on the VM**sudo apt update

sudo apt install git -y


Verify installation:

git --version

**👤 2. Configure Git (one-time)**

These values appear in your commit history.

git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --global init.defaultBranch main

**📁 3. Initialize a Git repository in your project**

Go to your project folder:

cd /path/to/your/project


Initialize Git:

git init


Add all files:

git add .


Commit:

git commit -m "Initial commit"

**🌐 4. Create a GitHub repository**

Log in to GitHub

Click New repository

Name your repo (example: kruv-ai)

Choose Public or Private

Click Create repository

Copy the HTTPS clone URL, e.g.

https://github.com/USERNAME/REPO-NAME.git

**🔗 5. Add GitHub as the remote**

In your VM terminal:

git remote add origin https://github.com/USERNAME/REPO-NAME.git


Confirm:

git remote -v

**🔑 6. Create a GitHub Personal Access Token (PAT)**

GitHub does not accept passwords for Git pushes.

Create a token:

Go to
GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)

Click Generate new token (classic)

Name it (e.g., vm-access)

Set Expiration

Under Scopes, select:

repo

Click Generate token

Copy the token (e.g., ghp_XXXXXXXXXXXXXX) — you will not see it again.

**📤 7. Push your code to GitHub for the first time**

git branch -M main
git push -u origin main


Git will prompt:

Username: your GitHub username

Password: paste your PAT (not your GitHub password)

**💾 8. (Optional) Save GitHub credentials on VM**

To avoid entering the PAT each time:

git config --global credential.helper store


Then push again one final time:

git push


Git will store your credentials in ~/.git-credentials.

**🔄 9. Future workflow**

Whenever you make changes:

git status
git add .
git commit -m "Describe your change"
git push
