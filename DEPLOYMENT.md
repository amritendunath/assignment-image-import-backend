# AWS EC2 Deployment Guide

This guide details how to deploy your **Image Import System** to a public AWS EC2 instance.

## Prerequisites
*   An AWS Account.
*   The `.env` file from your local machine (with valid keys).

## Step 1: Launch an EC2 Instance
1.  Log in to the **AWS Console**.
2.  Go to **EC2 Dashboard** -> **Instances** -> **Launch Instances**.
3.  **Name**: `ImageImportServer`
4.  **AMI**: Select **Ubuntu Server 24.04 LTS** (Free Tier Eligible).
5.  **Instance Type**: `t2.micro` or `t3.micro` (Free Tier Eligible).
6.  **Key Pair**: Create new key pair (e.g., `deploy-key`), download the `.pem` file.
7.  **Network Settings**:
    *   Allow SSH from `Anywhere` (0.0.0.0/0).
    *   Allow HTTP from `Anywhere`.
    *   Allow HTTPS from `Anywhere`.
8.  Click **Launch Instance**.

## Step 2: Configure Security Group (Firewall)
1.  Go to your Instance in the console.
2.  Click the **Security** tab -> Click the **Security Group ID**.
3.  **Edit inbound rules** -> Add Rule:
    *   **Type**: Custom TCP
    *   **Port range**: `3000`
    *   **Source**: `Anywhere-IPv4`
    *   **Description**: Frontend Access
4.  Add another Rule:
    *   **Type**: Custom TCP
    *   **Port range**: `5000`
    *   **Source**: `Anywhere-IPv4`
    *   **Description**: API Access
5.  Click **Save rules**.

## Step 3: Connect to your Server
Open your local terminal (Windows PowerShell or Command Prompt):
```powershell
# Navigate to where you downloaded the key
cd Downloads

# Connect using the key (Replace IP with your Instance Public IPv4)
ssh -i "deploy-key.pem" ubuntu@YOUR.EC2.PUBLIC.IP
```
*If you see "Permission denied" on Windows, look up how to fix permissions for .pem files or use Git Bash.*

## Step 4: Install Docker & Docker Compose
Run these commands on the server (copy-paste block by block):

```bash
# Update system
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg

# Keep it simple: Install via convenience script
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Install Docker Compose Standalone
sudo curl -L "https://github.com/docker/compose/releases/download/v2.23.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Start Docker
sudo service docker start
sudo usermod -aG docker $USER
```
*(You may need to logout and log back in for the `usermod` to take effect: `exit` then `ssh` again)*.

## Step 5: Deploy Code
Since your code is currently on your Desktop, we will copy it to the server.

**(Option A: Git - Recommended)**
1.  Push your code to GitHub.
2.  On server: `git clone https://github.com/yourusername/your-repo.git`
3.  `cd your-repo`

**(Option B: SCP - Direct Copy)**
From your **Local PowerShell** (not the SSH session):
```powershell
scp -i "deploy-key.pem" -r c:\Users\user\Desktop\def ubuntu@YOUR.EC2.PUBLIC.IP:~/app
```

## Step 6: Configure Environment
1.  On the server, go to your app folder: `cd ~/app` (or `cd def`).
2.  Create the `.env` file:
    ```bash
    nano .env
    ```
3.  Paste the contents of your LOCAL `.env` file (Right-click in Nano to paste).
    *   **Important**: Change `DB_HOST=localhost` to `DB_HOST=postgres`.
    *   Change `REDIS_URL` to `redis://redis:6379/0`.
4.  Press `Ctrl+O`, `Enter`, `Ctrl+X` to save and exit.

## Step 7: Launch! 🚀
```bash
# Verify you are in the folder with docker-compose.yml
ls 

# Start everything
sudo docker-compose up -d --build
```

## Step 8: Verify
Open your browser and go to:
`http://YOUR.EC2.PUBLIC.IP:3000`

You should see your App!
