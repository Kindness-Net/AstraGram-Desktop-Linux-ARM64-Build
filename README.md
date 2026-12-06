# AstraGram Linux ARM64 builds

This repository hosts the dedicated Linux ARM64 build workflow and dependency cache for [AstraGram](https://github.com/Kindness-Net/AstraGram-Desktop), mirroring the Windows x64 / ARM64 split so each architecture gets a full 10 GB GitHub Actions cache quota.

## Cache & Dependency Architecture

- **Cold container image (`ayugram:centos_env` ARM64)**: Stored as prerelease assets under `deps-linux-arm64-v1-*` (unlimited public GitHub Releases, zero 7-day expiry, zero bytes used from the 10 GB Actions Cache).
- **Hot incremental build caches (full 10 GB quota)**:
  - `linux-ccache-v2-arm64-*` (`CCACHE_MAXSIZE=7.5G`, eliminating the 3G LRU thrashing)
  - `linux-twidget-rust-arm64-v1-*` (prebuilt `libtwidget_helper_ffi.a`)
  - `linux-submodules-arm64-v1-*` (pre-packed shallow submodule trees)

## Activation for Production Releases

Before switching `Kindness-Net/AstraGram-Desktop/.github/workflows/build-release.yml` to dispatch `linux-arm64` here:

1. Add the repository secret `UPDATE_SIGNING_KEY` in **Settings -> Secrets and variables -> Actions**.
2. Ensure `REMOTE_BUILD_TOKEN` in `AstraGram-Desktop` has `actions:write` access to this repository.
3. Point `build-release.yml` and `.github/scripts/artifact_provenance.py` (`linux-arm64`) to `Kindness-Net/AstraGram-Desktop-Linux-ARM64-Build`, then narrow `AstraGram-Desktop-Linux-Build` to `x64`-only (`CCACHE_MAXSIZE: 7.5G`).

Standalone validation builds (`build_only=true`) work immediately without `UPDATE_SIGNING_KEY`.
