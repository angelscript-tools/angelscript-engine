---
name: build-and-test
description: Use when preparing a patched AngelScript SDK and running the CMake smoke test in angelscript-engine.
---

# Build and Test

## Steps

1. Prepare and patch an official AngelScript release, capturing the last stdout line (for archives with an `sdk/` wrapper, `prepare-sdk.py` prints `/abs/path/to/build/sdk/<version>/sdk`; add `--tarball dist` to also emit `angelscript-sdk-<version>-patched.tar.gz`):
   ```sh
   sdk="$(python scripts/prepare-sdk.py 2.38.0 --out build/sdk | tail -n 1)"
   ```
2. Configure the smoke host against the quoted absolute path printed by `prepare-sdk.py` (passing `build/sdk/2.38.0` directly fails the header check in `cmake/AngelScriptEngine.cmake` when the archive extracts an inner `sdk/` directory):
   ```sh
   cmake -S tests/smoke -B build/smoke -G Ninja -DCMAKE_BUILD_TYPE=Release "-DANGELSCRIPT_SDK=$sdk"
   ```
   On Linux x86 (32-bit), install `g++-multilib` first (`sudo apt-get update && sudo apt-get install -y g++-multilib`, per `.github/workflows/ci.yml`) and pass a quoted absolute toolchain path from the repository root (`"-DCMAKE_TOOLCHAIN_FILE=$PWD/cmake/linux-x86.cmake"`), because CMake resolves relative toolchain paths against `build/smoke` and `tests/smoke`.
3. Build and run the smoke test:
   ```sh
   cmake --build build/smoke
   ctest --test-dir build/smoke --output-on-failure
   ```

## Expected result

- `prepare-sdk.py` verifies the download SHA-256 against `engines/versions.json` and prints the extracted SDK directory containing `angelscript/` and `add_on/`.
- `tests/smoke` builds the `angelscript` target cleanly and `ctest` passes.
- CI (`.github/workflows/ci.yml`) runs this smoke matrix for `2.38.0`, `2.37.0`, `2.36.1`, `2.35.1`, `2.33.0`, and `2.30.2` across Windows, Linux, and macOS (docs-only edits are skipped via `paths-ignore`).

## Rules

- Do not commit `build/` or `dist/`, and never include personal paths, emails, or usernames in any repository file.
- Only the user commits, pushes, or tags.
