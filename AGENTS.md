# angelscript-engine

Legacy AngelScript SDK fetcher, SHA-256 verifier, patcher, and CMake builder for official releases (`2.1.0c`–`2.39.0`).

## Layout

- `cmake/`: `AngelScriptEngine.cmake` (`angelscript` target) and `linux-x86.cmake` toolchain.
- `compat/`: `LegacyStd.h` compatibility header for older releases.
- `engines/`: `versions.json` (SHA-256 pins), `matrix.json` (CLI matrix results), `properties.json` (`asEP_*` introduction versions).
- `scripts/`: `prepare-sdk.py`, `sdk.py`, `engine-matrix.py`, `engine-report.py`, `engine-features.py`.
- `tests/smoke/`: CMake smoke host (`CMakeLists.txt`, `main.cpp`).
- `docs/`: `USAGE.md`, `ENGINE_VERSIONS.md`, and Spanish mirrors (`docs/*.es.md`).

## Build and test

```sh
sdk="$(python scripts/prepare-sdk.py 2.38.0 --out build/sdk | tail -n 1)"
cmake -S tests/smoke -B build/smoke -G Ninja -DCMAKE_BUILD_TYPE=Release "-DANGELSCRIPT_SDK=$sdk"
cmake --build build/smoke
ctest --test-dir build/smoke --output-on-failure
```

## Rules

- Follow `.editorconfig` (LF, UTF-8, 4 spaces, 2 spaces for JSON/YAML).
- Never include personal paths, emails, or usernames in any repository file; keep `docs/*.es.md` in sync with English docs.
- Only the user commits, pushes, or tags.

## Skills

- [add-engine-version](.agents/skills/add-engine-version/SKILL.md): pin a new AngelScript release and refresh matrix, report, and property tables.
- [build-and-test](.agents/skills/build-and-test/SKILL.md): prepare a patched SDK and run the CMake smoke test.
