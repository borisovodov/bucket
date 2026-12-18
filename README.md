# Personal Scoop Bucket

[![Tests](https://github.com/borisovodov/bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/borisovodov/bucket/actions/workflows/ci.yml)

A personal [Scoop](https://scoop.sh) bucket for applications I distribute
through Scoop. Install the bucket, then any app from it:

```pwsh
scoop bucket add bucket https://github.com/borisovodov/bucket
scoop install <app>
```

## Apps

| App | Description | Homepage |
|---|---|---|
| [doru](bucket/doru.json) | Genealogy for the AI era | https://doru.family |

Dóru's manifest installs the portable zip from the Windows release (the
plain app directory, no installer). File associations are optional: the
manifest materializes `install-associations.reg` and
`uninstall-associations.reg` for this install's path, the install notes show
the `reg import` command for `.doru`, `.ged`, and `.gdz`, and uninstall
removes the associations again. Without importing them, open `.doru` files
from inside the app. The app's own data lives in `%APPDATA%\Doru`, outside
the scoop directory.

## Updating manifests

Every manifest carries `checkver`/`autoupdate` blocks that track the
upstream GitHub releases, and the `excavator.yml` workflow checks for new
releases every four hours and commits manifest updates (version, URLs, and
hashes) automatically.

```pwsh
.\bin\checkver.ps1 -u      # list outdated manifests and download new hashes
```

The `ci.yml` workflow runs the bucket's Pester test suite on every push and
validates all manifests (schema, URLs, hashes, checkver).

## Repository settings

The workflows use third-party actions and need **Read and write** workflow
permissions: repository Settings → Actions → General → *Allow all actions
and reusable workflows*, and *Workflow permissions* → **Read and write
permissions**.
