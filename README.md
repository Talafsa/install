# Talafsa Install Artifacts

Public release artifacts consumed by `talafsa init`.

## Release Assets

Each release should include:

- `talafsa-linux-amd64`
- `talafsa-node-linux-amd64`
- `talafsa-agent-linux-amd64`
- `talafsa-init-linux-amd64`
- `firecracker-linux-x86_64`
- `jailer-linux-x86_64`
- `checksums.txt`

`checksums.txt` contains SHA256 checksums for all assets.

## Source of Truth

Artifacts are published from:

- `Talafsa/talafsa`
- Workflow: `.github/workflows/publish-install-release.yml`

Do not manually edit release assets in this repository.
