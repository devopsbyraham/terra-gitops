# 🚀 AWS OIDC Authentication with GitHub Actions & Terraform

## Secure AWS Authentication Without Access Keys

This project demonstrates how to configure **OpenID Connect (OIDC) authentication between GitHub Actions and AWS IAM** to securely deploy infrastructure using Terraform.

Instead of storing AWS Access Keys and Secret Keys in GitHub Secrets, GitHub Actions uses OIDC to obtain temporary AWS credentials by assuming an IAM Role.

---

## 📌 1. Project Overview

### Objective

Configure secure authentication between GitHub Actions and AWS using OIDC.

### Technologies Used

| Technology | Purpose |
|---|---|
| AWS IAM | Identity and access management |
| AWS STS | Temporary security credentials |
| GitHub Actions | CI/CD automation |
| GitHub OIDC | Identity federation |
| Terraform | Infrastructure as Code |
| YAML | GitHub Actions workflow |

### Key Benefits

- No AWS Access Keys or Secret Keys stored in GitHub.
- Temporary AWS credentials.
- Secure identity federation.
- IAM-based access control.
- Automated Terraform deployments.
- Restricted authentication to the `main` branch.

---

## 🏗️ 2. Architecture

```text
Developer
    |
    | Git Push
    v
GitHub Repository
devopsbyraham/terra-gitops
    |
    | Trigger on main branch
    v
GitHub Actions
    |
    | Request OIDC Token
    v
GitHub OIDC Provider
    |
    | JWT Token
    v
AWS STS
    |
    | Validate Identity & Trust Policy
    v
AWS IAM Role
GitHub-Terraform-Role
    |
    | Temporary AWS Credentials
    v
Terraform
    |
    | AWS API Calls
    v
AWS Infrastructure
```

### Authentication Flow Explained

1. Developer pushes Terraform code to GitHub.
2. GitHub Actions workflow starts.
3. GitHub requests an OIDC token.
4. GitHub sends the token to AWS STS.
5. AWS validates the token's issuer, audience, and subject.
6. AWS checks the IAM Role trust policy.
7. If validation succeeds, AWS provides temporary credentials.
8. Terraform uses those credentials to deploy infrastructure.

---

## ⚙️ 3. Prerequisites

Before starting, ensure you have:

- AWS Account.
- GitHub Account.
- GitHub repository: `devopsbyraham/terra-gitops`.
- AWS CLI installed.
- Terraform installed.
- GitHub CLI installed (for retrieving repository IDs).
- Appropriate AWS IAM permissions.

---

## 🔹 4. Step 1: Create AWS OIDC Identity Provider

Navigate to:

**AWS Console → IAM → Identity providers → Add provider**

Configure:

| Field | Value |
|---|---|
| Provider type | OpenID Connect |
| Provider URL | `https://token.actions.githubusercontent.com` |
| Audience | `sts.amazonaws.com` |

Click **Add provider**.

Expected Provider ARN:

```text
arn:aws:iam::344156899789:oidc-provider/token.actions.githubusercontent.com
```

Purpose:

This establishes trust between AWS and GitHub as an identity provider.

---

## 🔹 5. Step 2: Create AWS IAM Role

Navigate to:

**AWS Console → IAM → Roles → Create role**

Select:

- Trusted entity type: Web identity.
- Identity provider: `token.actions.githubusercontent.com`.
- Audience: `sts.amazonaws.com`.

Create the role:

```text
GitHub-Terraform-Role
```

For learning environments, you can temporarily use AdministratorAccess.

For production, create a custom least-privilege IAM policy containing only the permissions required by Terraform.

---

## 🔹 6. Step 3: Retrieve GitHub Repository IDs

GitHub introduced immutable subject claims for newly created repositories and repositories that opt into the newer format.

Retrieve your actual GitHub owner and repository IDs:

```bash
gh api repos/devopsbyraham/terra-gitops \
  --jq '"OWNER_ID=\(.owner.id)\nREPO_ID=\(.id)"'
```

Expected output format:

```text
OWNER_ID=<actual-owner-id>
REPO_ID=<actual-repository-id>
```

Do not use example IDs. Always retrieve the real values.

---

## 🔹 7. Step 4: Configure AWS IAM Trust Policy

Navigate to:

**AWS IAM → Roles → GitHub-Terraform-Role → Trust relationships → Edit trust policy**

Use the following policy after replacing the two ID placeholders:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::344156899789:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:devopsbyraham@OWNER_ID/terra-gitops@REPO_ID:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

### Understanding the Trust Policy

| Configuration | Explanation |
|---|---|
| Effect | Allows authentication |
| Principal | GitHub OIDC identity provider |
| Action | Allows web identity role assumption |
| aud | Ensures token audience is AWS STS |
| sub | Restricts access to the specific repository and main branch |

**Important:** The subject condition must match the actual `sub` claim issued by GitHub. If your repository uses a different subject format, adapt the trust policy accordingly.

---

## 🔹 8. Step 5: Configure IAM Permissions

Trust policy determines who can assume the role.

Permissions policy determines what the role can do.

For Terraform, permissions depend on the AWS resources being managed.

For example:

- EC2 permissions for EC2 resources.
- VPC permissions for networking.
- IAM permissions for IAM resources.
- S3 permissions for Terraform state.
- DynamoDB permissions if using a compatible state-locking configuration.

Follow least-privilege access principles.

---

## 🔹 9. Step 6: Configure GitHub Repository Secret

Navigate to:

**GitHub → Repository → Settings → Secrets and variables → Actions**

Click **New repository secret**.

Create:

Secret name:

```text
AWS_OIDC_ROLE
```

Secret value:

```text
arn:aws:iam::344156899789:role/GitHub-Terraform-Role
```

Important:

Store the complete IAM Role ARN, not just the role name.

---

## 🔹 10. Step 7: Create GitHub Actions Workflow

Create this file:

```text
.github/workflows/terraform.yml
```

Add:

```yaml
name: Terraform OIDC Deployment

on:
  push:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read
  id-token: write

jobs:
  terraform:
    name: Terraform Deployment
    runs-on: ubuntu-latest

    defaults:
      run:
        shell: bash

    steps:

      # Checkout repository
      - name: Checkout
        uses: actions/checkout@v4

      # Install Terraform
      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3

      # AWS OIDC Authentication
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_OIDC_ROLE }}
          aws-region: us-west-2

      # Verify AWS Authentication
      - name: Verify AWS Identity
        run: aws sts get-caller-identity

      # Initialize Terraform
      - name: Terraform Init
        run: terraform init

      # Validate Terraform
      - name: Terraform Validate
        run: terraform validate

      # Check Terraform Formatting
      - name: Terraform Format
        run: terraform fmt -check -recursive

      # Generate Terraform Plan
      - name: Terraform Plan
        run: terraform plan -out=tfplan

      # Apply Terraform Changes
      - name: Terraform Apply
        run: terraform apply -auto-approve tfplan
```

**Production note:** This example automatically applies infrastructure changes after a push to `main`. Add approval gates, protected environments, and plan review before using it for production infrastructure.

---

## 🔹 11. Step 8: Push Changes to GitHub

Run:

```bash
git add .

git commit -m "Configure AWS OIDC authentication"

git push origin main
```

GitHub Actions automatically triggers the Terraform workflow.

---

## 🔹 12. Step 9: Verify AWS Authentication

In GitHub Actions, check the `Verify AWS Identity` step.

Command:

```bash
aws sts get-caller-identity
```

Expected output format:

```json
{
  "UserId": "AROAXXXXXXXXX:GitHubActions",
  "Account": "344156899789",
  "Arn": "arn:aws:sts::344156899789:assumed-role/GitHub-Terraform-Role/GitHubActions"
}
```

If the AWS account ID and assumed role ARN are correct, OIDC authentication is successful.

---

## 🔍 13. Troubleshooting Common Errors

### Error 1: Not authorized to perform sts:AssumeRoleWithWebIdentity

**Possible causes:**

- Incorrect IAM trust policy.
- Incorrect GitHub repository ID.
- Incorrect owner ID.
- Incorrect OIDC subject.
- Incorrect audience.
- Wrong IAM role ARN.

**Solution:** Verify the actual GitHub JWT `sub` and `aud` claims and compare them with the IAM trust policy.

### Error 2: AWS_OIDC_ROLE Secret Not Found

**Cause:** Incorrect GitHub secret configuration.

**Solution:** Verify:

```text
AWS_OIDC_ROLE
```

It must contain the complete role ARN.

### Error 3: Not authorized to perform AWS API actions

**Cause:** The role was assumed successfully, but its permissions policy does not allow the requested AWS operation.

**Solution:** Attach the necessary least-privilege permissions to the IAM role.

### Error 4: Incorrect AWS Account ID

**Cause:** The OIDC provider or role belongs to a different AWS account.

**Solution:** Verify the account ID in the IAM provider ARN and role ARN.

### Error 5: Terraform Init Failed

**Possible causes:**

- Incorrect S3 backend configuration.
- Missing S3 permissions.
- Missing access to the state-locking mechanism.
- Incorrect backend region or bucket.

**Solution:** Verify Terraform backend configuration and IAM permissions.

---

## 🔐 14. Security Best Practices

1. Never store AWS Access Keys in GitHub.
2. Use OIDC authentication.
3. Restrict role assumption to the required repository and branch.
4. Use least-privilege IAM policies.
5. Enable GitHub branch protection for `main`.
6. Use approval gates for production deployments.
7. Protect Terraform state files.
8. Avoid exposing JWT tokens in workflow logs.
9. Pin third-party GitHub Actions to verified commit SHAs in production.
10. Review CloudTrail logs for role assumption activity.

---

## 📚 15. Important Interview Questions

**Q1. What is OIDC?**

OpenID Connect is an identity layer built on OAuth 2.0 that allows applications to verify identities using tokens.

**Q2. Why use OIDC instead of AWS Access Keys?**

OIDC provides temporary credentials without storing long-lived AWS credentials in GitHub.

**Q3. What is AWS STS?**

AWS Security Token Service provides temporary security credentials.

**Q4. What is an IAM Trust Policy?**

It defines which identities or principals can assume an IAM role.

**Q5. What is the difference between Trust Policy and Permissions Policy?**

Trust policy controls who can assume a role; permissions policy controls what the assumed role can do.

**Q6. Why is `id-token: write` required?**

It allows GitHub Actions to request an OIDC token.

**Q7. What is the purpose of the audience claim?**

It identifies the intended recipient of the token. In this setup, the expected audience is `sts.amazonaws.com`.

**Q8. What is the purpose of the subject claim?**

It identifies the GitHub workflow context, allowing AWS to restrict which repository, branch, or environment can assume the role.

---

## 📖 16. Official Documentation

- [GitHub Actions OIDC Documentation](https://docs.github.com/en/actions/concepts/security/openid-connect)
- [GitHub OIDC
