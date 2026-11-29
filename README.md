# Real-World GitHub Actions Cache Benchmarks (`testing-faster-github-action-cache`)

This repository benchmarks standard GitHub Actions caching vs. **Strata** (`composefs` + `EROFS` + `OverlayFS` backed by Cloudflare R2) on real open-source CI workloads.

## Current Benchmark: `tauri-apps/tauri` (`test-core`, `--all-features`, `ubuntu-24.04`)

- **Pinned upstream commit:** `9379ff12ec0d87b969bb3e845acc5e34f19f5b31` (`dev`)
- **Baseline:** `Swatinem/rust-cache@v2` (`workspaces: "tauri -> target"`, `save-if: true`)
- **Strata:** `.github/actions/strata` (`backend-mode: composefs`)
- **Workflow:** [`.github/workflows/bench-tauri-linux.yml`](.github/workflows/bench-tauri-linux.yml)
- **Step-by-step comparison tool:** [`scripts/compare_runs.py`](scripts/compare_runs.py)
