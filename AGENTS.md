# Reusable workflows

## Foundations

Every change follows these two documents. Read them before you plan or execute any work.

@CONTRIBUTING.md
@QUALITY.md

### Documentation

- Never create documentation on your own initiative. When lasting knowledge has no home, propose where it would live and what it would say, and create it only once the user agrees.
- AGENTS.md, QUALITY.md, and CONTRIBUTING.md set the direction for every change. Watch for prose in them that is stale or wrong, and propose the exact edit to the user, but never change these documents without the user's explicit approval.

## This project

- This repository holds GitHub Actions workflows that other repositories call with `workflow_call`, and the composite action they share. A merge to `main` publishes a release, and callers pinned to a major version, such as `@v1`, run it on their next workflow run.
- There is nothing to build locally. To try a workflow change before it merges, push a branch and call the workflow from a test repository by branch name.
