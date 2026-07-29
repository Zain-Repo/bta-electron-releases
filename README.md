# BTA Electron Releases

Public release assets for BTA Electron desktop auto-updates.

## Approved release workflow

The public `Release private BTA source` workflow builds an exact commit from the
private `Zain-Repo/bta-electron` repository and publishes only verified updater
assets here.

1. Copy the full 40-character commit SHA from private `master`.
2. Run the workflow manually and choose `stable` or `beta`.
3. Review and approve the pending `production-release` deployment.
4. The workflow validates the commit, runs the repository quality gate, builds
   the unsigned Windows installer, uploads a draft release, verifies every
   GitHub SHA-256 digest, and only then publishes it.

The source credential belongs to a dedicated GitHub App with read-only access
to `bta-electron` only. Its private key and build configuration are stored as
protected `production-release` environment secrets.
