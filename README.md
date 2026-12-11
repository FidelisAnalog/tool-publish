# tool-publish

A reusable GitHub Actions workflow. A tool repo calls it to build itself and open one pull request in a site repo, containing only the files the tool declares.

## What a run does

1. Checks out the tool repo and runs its build command.
2. Gets a short-lived token from a GitHub App installed on the target repo.
3. Copies the declared files into a checkout of the target repo.
4. If the target already matches, stops (and closes a stale pull request, if one is open).
5. Otherwise force-updates the branch `tool/<tool>` and opens or updates one pull request from it.
6. With `merge: auto`, turns on auto-merge for that pull request.

The build runs before the token is created, so build scripts never see a credential for the target repo.

## Calling it

```yaml
name: Publish

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  publish:
    uses: OWNER/tool-publish/.github/workflows/publish.yml@v1
    with:
      tool: my-tool
      target_repo: OWNER/site
      app_client_id: ${{ vars.PUBLISH_APP_CLIENT_ID }}
      runtime: node
      build: |
        npm ci
        npm run build
      files: |
        dist/ => tools/my-tool/
        docs/page.md => tools/my-tool.md
    secrets:
      app_private_key: ${{ secrets.PUBLISH_APP_PRIVATE_KEY }}
```

## Inputs

| Input | Required | Default | Meaning |
|---|---|---|---|
| `tool` | yes | | Short name: lowercase letters, digits, hyphens. The PR branch is `tool/<tool>`. |
| `target_repo` | yes | | Repo that receives the pull request, as `owner/name`. |
| `app_client_id` | yes | | Client ID of the GitHub App installed on the target repo. |
| `files` | yes | | What to publish. See below. |
| `target_branch` | no | `main` | Branch the pull request is opened against. |
| `source_ref` | no | triggering commit | Branch, tag or commit of the tool repo to build. |
| `runtime` | no | `none` | `none`, `node` or `python`. |
| `runtime_version` | no | current LTS / latest 3.x | Version of the runtime. |
| `working_directory` | no | `.` | Folder the build command runs in. |
| `build` | no | empty | Shell command(s) that build the tool. Empty means no build. |
| `merge` | no | `manual` | `manual` or `auto`. |
| `merge_method` | no | `squash` | `squash`, `merge` or `rebase`. Used with `merge: auto`. |

Secret: `app_private_key`, the GitHub App's private key.

## The `files` mapping

One mapping per line, written `source => destination`. Source paths are relative to the tool repo, destination paths to the target repo. Lines are applied in order.

- **Folder:** end both sides with `/`. The destination folder is deleted and replaced with the source folder's contents, so files the tool no longer produces disappear from the target.
- **File:** no trailing `/`. The one file is copied.

The destination cannot be the root of the target repo, or anything under `.git` or `.github`. If the target's `.gitignore` excludes a published file, the run fails and names the file.

## The GitHub App

Create a GitHub App with repository permissions **Contents: read and write** and **Pull requests: read and write**, no webhook. Install it on the target repo only. In each tool repo, store the app's client ID as the variable `PUBLISH_APP_CLIENT_ID` and its private key as the secret `PUBLISH_APP_PRIVATE_KEY`.

Pull requests are authored by the app's bot user.

## Auto-merge

`merge: auto` needs two things in the target repo: "Allow auto-merge" turned on, and at least one required check on the target branch. Without a required check there is nothing for auto-merge to wait for.

## Versions

Callers pin a major tag (`@v1`). Breaking changes get a new major tag, so each tool repo moves when it chooses to.
