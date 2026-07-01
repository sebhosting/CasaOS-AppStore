# VaultPilot CasaOS Package Source

This directory contains the VaultPilot CasaOS/ZimaOS app package source.

## Runtime Defaults

- The package uses the public digest-pinned VaultPilot backend image.
- The `x-casaos` metadata uses CasaOS catalog locale casing (`en_US`) and
  public VaultPilot website URLs only.
- The container generates `/data/config/api-key` on first start and exports it
  as `VAULTPILOT_API_KEY`.
- `VAULTPILOT_OWNER_UI_ENABLED` is forced to `false`.
- The package creates a local age identity at `/data/age/vaultpilot.agekey` on
  first start.
- Backup archives are stored in `/data/backups`.
- The default backup source is `/data/sources/default`.
- Schedules are disabled by default so the first run remains operator-driven.

## Operator Login

After first start, read the local API key from:

```text
/DATA/AppData/vaultpilot/config/api-key
```

Use that value to unlock the VaultPilot dashboard.

Do not replace this with a hard-coded default password in the package.

## Local Validation

Run:

```bash
scripts/distribution/validate-casaos-package.sh
scripts/distribution/validate-app-store-public-assets.sh
DOCKER_CMD='sudo -n docker' scripts/distribution/smoke-casaos-container.sh
```

The smoke test verifies first-start API key generation, authenticated health,
backup-set discovery, owner UI gating, and age identity creation.
