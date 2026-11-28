## Deployment Setup

### 1. GitHub Secrets Configuration

Configure the following repository secrets under:

**GitHub Repository → Settings → Secrets and variables → Actions → New repository secret**

| Secret Name | Description |
|---|---|
| `AWS_ACCESS_KEY_ID` | AWS access key |
| `AWS_SECRET_ACCESS_KEY` | AWS secret access key |
| `AWS_REGION` | `us-east-1` |
| `AWS_ECR_LOGIN_URI` | `788614365622.dkr.ecr.us-east-1.amazonaws.com/networkssecurity` |
| `ECR_REPOSITORY_NAME` | `networkssecurity` |

**Important:** Never commit AWS credentials or secret values to the repository.

### 2. Docker Setup on EC2

Connect to the EC2 Ubuntu instance and execute the following commands.

#### Optional: Update system packages

```bash
sudo apt-get update -y
sudo apt-get upgrade -y
```

#### Required: Install Docker

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

#### Configure Docker permissions

```bash
sudo usermod -aG docker ubuntu
newgrp docker
```

### 3. Deployment Status

Deployment configuration and setup instructions are documented. Actual deployment will be completed as part of the project deployment phase.