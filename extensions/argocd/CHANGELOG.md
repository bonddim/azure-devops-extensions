# Argo CD CLI Extension Changelog

## 1.0.6

### Patch Changes

- 24b935b: chore(deps): update dependency tslib to ^2.9.1
- 17cb9b3: chore(deps): update dependency azure-pipelines-task-lib to ^5.283.3
- 19584ef: chore(deps): update dependency azure-pipelines-tool-lib to ^2.283.0

## 1.0.5

### Patch Changes

- beb331b: chore(deps): update dependency azure-pipelines-task-lib to v5.282.0
- d33e995: chore(deps): update dependency semver to v7.8.6
- 5e43636: fix: mark task entry point promise as explicitly ignored

## 1.0.4

### Patch Changes

- 6a87f37: chore(deps): update dependency azure-pipelines-task-lib to v5.280.3
- 892b319: chore(deps): update dependency azure-pipelines-tool-lib to v2.281.0
- 13cf7ee: chore(deps): lock file maintenance

## 1.0.3

### Patch Changes

- 93113f4: chore: update dependencies

## 1.0.2

### Patch Changes

- f17f8a1: fix: include libs default messages in lib.json
- f17f8a1: fix: revert setting `ARGOCD_AUTH_TOKEN` as secret

## 1.0.1

### Patch Changes

- dbd4121: fix: use previous task contributions ids

## 1.0.0

### Task Changes

- Removed hardcoded fallback version - version resolution failures now surface as explicit errors instead of silently installing a pinned release.
- Task fails early when `version` is set to `server` but no service connection is provided.
- Install Argo CD CLI directly from the connected server's download endpoint when `version` is set to `server`. Automatically falls back to the GitHub release if the server endpoint is not accessible.
- `ARGOCD_AUTH_TOKEN` pipeline variable is now set as a secret.

### Internal Changes

- Migrated to pnpm monorepo workspace.
- Switched build tooling from `tsc` to esbuild (bundled single-file output) and removing `node_modules` from the final vsix package.
- Replaced Jest with Vitest.
- Replaced ESLint+Prettier with Biome.
