---
allowed-tools: Bash(git remote:*), Bash(gh run view:*)
argument-hint: [workflow run id] [prompt]
description: Analyze specific OCI workflow run
model: claude-sonnet-4-20250514
---

## Context

- GitHub Repository: !`git remote get-url origin | sed 's/^.*://;s/.git$//'`
- Workflow run details: !`gh run view $1 --json conclusion,status,databaseId,workflowDatabaseId,workflowName,headBranch,jobs`
- Complete log of Core OCI workflow step 'Launch OCI Instances (Parallel)': 
  !`gh run view $1 --log | grep 'Launch OCI Instances (Parallel)' |  awk '{ sub(/^.*Z/,""); print }'`
- Log of only failed jobs:
  !`gh run view $1 --log-failed | awk '{ sub(/^.*Z/,""); print }'`
- Workflow file: @.github/workflows/infrastructure-deployment.yml

## Your task

This workflow shouldn't have failed under ANY circumstances. Credentials are valid, and the workflow is configured correctly.
First, read project CLAUDE.md instructions.
Then, thinking deep analyze this workflow run.
Then, $2
