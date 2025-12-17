# Summary of Steps to Connect Another GitHub Repo on Your GCE VM #

## Reuse or create SSH key

Either reuse your existing SSH key or generate a new one with ssh-keygen.

## Add public key to GitHub

Copy the .pub file and add it to your GitHub account under Settings → SSH and GPG keys.

## (Optional) Configure SSH for multiple keys

Edit ~/.ssh/config to define aliases if you’re using more than one key.

## Clone the new repo

Use git clone git@github.com:username/repo.git (or git@alias:username/repo.git if you set up an alias).

## Verify connection

Run ssh -T git@github.com (or ssh -T git@alias) to confirm access.

