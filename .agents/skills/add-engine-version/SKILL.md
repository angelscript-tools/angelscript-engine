---
name: add-engine-version
description: Use when pinning a new official AngelScript release and updating the matrix, report, and property metadata in angelscript-engine.
---

# Add Engine Version

## Steps

1. Set `version` to the new release and download, verify, and pin its SHA-256 in `engines/versions.json`:
   ```sh
   version=2.39.0
   python scripts/prepare-sdk.py "$version" --out build/sdk --pin
   ```
   If the compiler requires a minimal compatibility fix, add it to `SDK_FIXES` or `SDK_BORROW` in `scripts/sdk.py`.
2. Build and test `angelscript-cli` against the release (`--cli` points to an `angelscript-cli` checkout with submodules initialized):
   ```sh
   python scripts/engine-matrix.py --cli ../angelscript-cli --versions "$version" --work build/matrix
   ```
   The weekly `.github/workflows/matrix.yml` workflow runs `scripts/engine-matrix.py --from 2.20.0`, generates `engines/matrix.json` and `docs/ENGINE_VERSIONS.md` on the runner, and uploads them (with `build/matrix/logs/*.log`) as the `engine-matrix` workflow artifact. Applying a weekly run's results requires downloading the `engine-matrix` artifact and copying those files into the checkout.
3. Regenerate `docs/ENGINE_VERSIONS.md` locally from `engines/matrix.json`:
   ```sh
   python scripts/engine-report.py
   ```
4. Update `engines/properties.json` (`asEP_*` engine property introduction versions) only from a complete ZIP cache:
   - `scripts/engine-features.py` scans only the `angelscript_<ver>.zip` files present in `--cache` and rewrites `engines/properties.json` completely. Running it with a partial cache discards the historical releases already listed in `engines/properties.json` (`versions`, `2.20.0` onward) and shifts earlier `asEP_*` introduction versions (for example `asEP_ALLOW_UNSAFE_REFERENCES` from `2.20.0`) forward to the cached release.
   - Before running `engine-features.py`, ensure `build/matrix/cache` holds `angelscript_<ver>.zip` for every version currently listed in `engines/properties.json` plus `"$version"` (for example by running `engine-matrix.py --from 2.20.0` or `prepare-sdk.py` across those versions with `--cache build/matrix/cache`), then run:
   ```sh
   python scripts/engine-features.py --cache build/matrix/cache
   ```
5. If promoting the version to CI smoke builds and release SDK archives, update the version lists in `.github/workflows/ci.yml` and `.github/workflows/release.yml`.

## Expected result

- `engines/versions.json` records the SHA-256 pin, `engines/matrix.json` and `docs/ENGINE_VERSIONS.md` reflect the new version's test status, and `engines/properties.json` retains all prior releases while adding `"$version"`.

## Rules

- Never alter official archives in `--cache`; `prepare-sdk.py` patches extracted copies only.
- Keep `docs/USAGE.md` and `docs/*.es.md` in sync if user-facing guidance changes; never include personal paths, emails, or usernames in any repository file; only the user commits, pushes, or tags.
