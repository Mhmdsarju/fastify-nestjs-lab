# Git and GitHub

## Overview

Git is a distributed version control system.

GitHub is a platform for hosting Git repositories,
collaboration, code reviews, and CI/CD workflows.

## Git Architecture

Git maintains several important areas:

1. Working directory
2. Staging area
3. Local repository
4. Remote repository

## Repository Initialization

    git init
    git branch -M main

## Remote Configuration

    git remote add origin https://github.com/Mhmdsarju/fastify-nestjs-lab.git

    git remote -v

## Remote References

    git ls-remote origin

This command displays references available in the remote
repository.

HEAD represents the remote's default reference.

refs/heads/main represents the remote main branch.

## Fetching

    git fetch origin

Fetch downloads remote objects and updates remote-tracking
references without integrating them into the working branch.

## Inspecting Remote History

    git log origin/main --oneline
    git ls-tree -r --name-only origin/main

## Synchronizing an Unborn Local Branch

During project initialization, the remote repository
already contained README commits while the local branch
had no commits.

The remote history was fetched and integrated into the
local branch.

    git merge origin/main

## Upstream Configuration

    git branch --set-upstream-to=origin/main main

An upstream branch establishes a tracking relationship
between a local branch and a remote-tracking branch.

## Common Commands

| Command        | Responsibility              |
| -------------- | --------------------------- |
| git status     | Inspect repository state    |
| git add        | Stage changes               |
| git commit     | Record staged changes       |
| git fetch      | Download remote history     |
| git merge      | Integrate histories         |
| git pull       | Fetch and integrate changes |
| git push       | Upload local commits        |
| git log        | Inspect commit history      |
| git diff       | Inspect changes             |
| git branch -vv | Inspect branch tracking     |

## Gitignore

The .gitignore file defines patterns for untracked files
that Git should normally ignore.

Examples:

- node_modules/
- dist/
- coverage/
- .env
- *.log
- .DS_Store

Already tracked files are not automatically untracked
when added to .gitignore.

## Security

- Never commit credentials.
- Maintain an environment variable template.
- Rotate exposed secrets immediately.
- Avoid force-pushing shared branches.
- Review staged changes before committing.

## Commit Convention

Use meaningful conventional commit messages.

Examples:

    chore: initialize workspace
    feat: implement task creation endpoint
    fix: handle invalid request payload
    docs: explain request lifecycle
    test: add task service tests
    refactor: simplify repository implementation
