# GitHub CLI Installation Guide (Ubuntu)

## 1. Overview

GitHub CLI (`gh`) is a command-line tool that allows you to interact with GitHub directly from your Linux terminal.

It is required by deployment scripts that execute GitHub operations, such as:
- Triggering GitHub Actions workflows.
- Checking workflow execution status.
- Managing GitHub releases.
- Interacting with repositories.

## 2. Installation on Ubuntu

### Step 1: Update the system

```bash
sudo apt update
```

### Step 2: Install required dependencies

```bash
sudo apt install -y curl wget
```

### Step 3: Add the official GitHub CLI GPG key

```bash
sudo mkdir -p -m 755 /etc/apt/keyrings

wget -qO- https://cli.github.com/packages/githubcli-archive-keyring.gpg \
  | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null

sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg
```

### Step 4: Add the GitHub CLI repository

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
  | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
```

### Step 5: Install GitHub CLI

```bash
sudo apt update
sudo apt install -y gh
```

## 3. Verify Installation

Check the installed version:

```bash
gh --version
```

Expected output:

```text
gh version X.X.X
```

The exact version depends on the installed release.

## 4. Authenticate with GitHub

Start the authentication process:

```bash
gh auth login
```

Select the following options:

1. GitHub.com
2. HTTPS
3. Login with a web browser

Follow the instructions displayed in the terminal to complete authentication.

### Verify Authentication

```bash
gh auth status
```

The command should confirm that you are authenticated with GitHub.

## 5. Verify Required Permissions

For deployment workflows, the required permissions may include:

```bash
gh auth refresh -h github.com -s repo,read:org,workflow
```

Follow the authentication instructions if additional authorization is requested.

Only grant the scopes required by your deployment script and repository access.

## 6. Run the Deployment Script

After installing and authenticating GitHub CLI:

Navigate to the Frappe Docker directory:

```bash
cd ~/frappe_docker
```

Run the deployment script:

```bash
bash ./caf-deploy-github-docker-image.sh
```

The script should now be able to find the `gh` command.

## 7. Troubleshooting

### Error: Required command not found: gh

Example:

```text
ERROR: Required command not found: gh
```

Solution:

```bash
sudo apt update
sudo apt install -y gh
```

### Error: You are not logged into any GitHub hosts

Solution:

```bash
gh auth login
```

### Check GitHub Authentication

```bash
gh auth status
```

---

## Official Documentation

- GitHub CLI: https://cli.github.com/
- Installation: https://github.com/cli/cli/blob/trunk/docs/install_linux.md
- Authentication: https://cli.github.com/manual/gh_auth_login
