# TaeHub

Magnetar plugin distribution catalog for Taeleus's Space Engineers server. This repository contains manifests only; Magnetar downloads and builds each plugin from its own source repository at the exact pinned commit.

## Add to Quasar

1. TaeHub and all three source repositories are public, so no GitHub token is required for ordinary downloads. If access changes, configure a read-only token in **Updates**; do not store credentials in this repo.
2. In **Plugin hubs**, enter repository `Taeleus/TaeHub`, branch `main`, and hub name `TaeHub`. Click **Add GitHub hub**.
3. Confirm the catalog contains all three plugins. Record/export any existing plugin settings before migrating.
4. Remove any matching local dev-folder registrations so they no longer override the matching hub IDs. Enable the hub plugins in the active server profile, recheck the settings, and save.
5. Restart during a maintenance window. Check compilation and startup logs and run the admin diagnostics.

MagnetarHub remains registered. TaeHub is an additional catalog, not a replacement.

## Catalog

| Plugin | Source | Pinned commit | Status |
|---|---|---|---|
| Grid Split Name Keeper (Magnetar) | [GridSplitNameKeeper](https://github.com/Taeleus/GridSplitNameKeeper) | `7034685ceb07d44d5cf99506cc1f8c535f39dcd4` | Safety update: detached-only cleanup and control/attachment protections; new build live testing pending |
| Aggressive Streaming (Magnetar) | [AggressiveStreaming](https://github.com/Taeleus/AggressiveStreaming) | `f3ded0d5cd07e0dda0e95935f619f02c0b857985` | Operator reports streaming fix and restart persistence working; broader performance qualification pending |
| AutoPromote (Magnetar) | [AutoPromote](https://github.com/Taeleus/AutoPromote) | `ba1f85d5c865b79a249b07a23e697ac17793fcfd` | Development candidate; universal promotion off by default; live verification pending |

These are explicitly pinned development snapshots, not stable releases. The local dev plugin GUIDs are preserved so the hub and development copies represent the same plugin. Source directories are relative to each source repository root; GridSplitNameKeeper uses `Magnetar/ServerPlugin` to exclude its original Torch source.

## Updates and rollback

Commit source changes to the appropriate plugin repository, validate them, then change that plugin's `<Commit>` in `Plugins/*.xml` to the full tested SHA. Refresh the hub in Quasar, review the selected profile and restart when ready. No automatic deployment from moving dev branches. For rollback, restore the previous manifest pin and restart with that version. Back up configuration/world data before changing versions.

Configuration persistence update: the plugins save SDK configuration edits to their existing local XML files on regular servers, with explicit diagnostics and retry on orderly disposal. Canonical managed deployments retain ownership of storage. Re-enter any lost settings after upgrading, check for `Configuration saved to ...`, restart and confirm retention. The operator confirmed restart persistence for GridSplitNameKeeper and Aggressive Streaming. AutoPromote's live promotion and persistence still need verification. Aggressive Streaming still snapshots its policy at startup.

Original authors: N1Ran (GridSplitNameKeeper), Alioth Merak (streaming patch, published with his permission). Respect original authors' redistribution permissions. No credentials belong in manifests or commits.

GridSplitNameKeeper safety rollback: the prior source commit is `e400bb7855fc668e248a853c21d82fcf79479811` (branch `rollback-gsnk-pre-safety` in the source repository). Restore only its manifest pin if rollback is needed; leave cleanup disabled or dry-run enabled on the old build. A matching pre-update hub snapshot is retained on the `rollback-gsnk-pre-safety` branch. Rollback does not recover deleted grids.
