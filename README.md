# Claude Code with AWS Bedrock Setup Guide

This guide explains how to configure Claude Code in VS Code to use AWS Bedrock as the AI provider instead of the default Anthropic cloud service. This is useful when your organization requires all AI traffic to go through AWS infrastructure for security, compliance, or cost management reasons.

---

## Prerequisites

- An AWS account with permissions to access Amazon Bedrock
- VS Code installed
- Claude Code extension installed (or follow Step 2)

---

## Step 1 - Enable Claude Models on AWS Bedrock

Go to the AWS Console, navigate to Amazon Bedrock, and open the "Model access" section. Request access to the following models:

- Claude Sonnet 4.6
- Claude Haiku 4.5

> AWS Bedrock does not grant access to third-party models by default. You must explicitly request access before your account can invoke them. Without this step, any API call to these models will be rejected with an access denied error.

Approval is usually instant. Once the status shows "Access granted", you can proceed.

---

## Step 2 - Install the Claude Code VS Code Extension

Open VS Code, go to the Extensions panel (Ctrl+Shift+X), search for "Claude Code", and install the extension published by Anthropic.

> The Claude Code extension adds the Claude Code panel and command palette entries to VS Code. It also reads workspace-level settings from `.vscode/settings.json`, which is how we configure the Bedrock connection without modifying each developer's global settings.

---

## Step 3 - Disable the Login Prompt in VS Code

Open `.vscode/settings.json` in this project (already included in this repository) and confirm it contains:

```json
{
    "claudeCode.disableLoginPrompt": true
}
```

> By default, Claude Code prompts every user to log in with an Anthropic account when they open VS Code. When using AWS Bedrock as the provider, authentication is handled through AWS credentials instead. The login prompt is unnecessary and confusing in this setup, so disabling it prevents the prompt from appearing and makes the Bedrock-based workflow the only path.

This file is committed to the repository so that everyone on the team gets this setting automatically without manual configuration.

---

## Step 4 - Create the Local Settings File with AWS Credentials

Create the file `.claude/settings.local.json` in the project root with the following content:

```json
{
  "env": {
    "CLAUDE_CODE_USE_BEDROCK": "1",
    "AWS_REGION": "us-east-1",
    "AWS_BEARER_TOKEN_BEDROCK": "your-actual-bedrock-api-key"
  }
}
```

Replace `us-east-1` with your actual AWS region (for example `ap-southeast-1` for Singapore).
Replace `your-actual-bedrock-api-key` with your real AWS Bedrock API key or bearer token.

> Claude Code needs to know three things to connect to Bedrock instead of the Anthropic cloud:
>
> - `CLAUDE_CODE_USE_BEDROCK=1` tells Claude Code to switch its backend from the Anthropic API to AWS Bedrock.
> - `AWS_REGION` tells it which AWS region your Bedrock endpoint is in. Bedrock is a regional service, so using the wrong region will result in connection errors.
> - `AWS_BEARER_TOKEN_BEDROCK` provides the credential used to authenticate your requests to AWS.

This file is named `settings.local.json` (not `settings.json`) to signal that it is machine-specific. It is excluded from version control (see Step 5) because it contains a secret credential that must not be shared.

---

## Step 5 - Keep Credentials Out of Git

The `.gitignore` file in this project already contains the following entry:

```text
.claude/settings.local.json
```

> The `settings.local.json` file contains your AWS API key. If this file were committed and pushed to a shared repository, anyone with access to the repository could read your key and use it to make AWS API calls at your expense. Excluding it from git ensures that credentials stay only on the machine where they were entered and are never accidentally exposed.

Each developer must create their own `settings.local.json` with their own credentials on their local machine.

---

## Step 6 - Open the Project in VS Code

Open VS Code in this project directory:

```text
code .
```

Or use File > Open Folder and select this directory.

> VS Code must be opened at the project root so that it picks up `.vscode/settings.json`. If you open a subfolder or a parent folder, the workspace settings may not be loaded and the `claudeCode.disableLoginPrompt` setting will not apply.

---

## Step 7 - Verify the Connection

In the Claude Code panel inside VS Code, run:

```text
/status
```

The output should show "Amazon Bedrock" as the provider. If it shows the Anthropic cloud instead, double-check that `CLAUDE_CODE_USE_BEDROCK=1` is set correctly in your `.claude/settings.local.json` and that the file is saved in the project root.

---

## File Structure Reference

```text
project-root/
  .claude/
    settings.local.json   <- Your local AWS credentials (not committed to git)
  .vscode/
    settings.json         <- Workspace settings committed to git
  .gitignore              <- Excludes settings.local.json from git
```
