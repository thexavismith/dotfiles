# Apple app verification

`verify` is an executable `scripts/verify`. The tools are XcodeGen, SwiftLint and `swift format`; when one is missing, stop and tell the user to `brew install` it.

Scaffold the app with XcodeGen: SwiftUI, the chosen platforms, the chosen bundle identifier prefix.

- **Project:** `project.yml` is the source of truth, and `xcodegen generate` builds the `.xcodeproj` at the start of `verify`.
- **Signing:** `Config/Signing.xcconfig` is committed and wired in through `configFiles` in `project.yml`. It sets the bundle identifier prefix and leaves the team empty. A gitignored `Config/Local.xcconfig` overrides it, with a committed `Config/Local.xcconfig.example`. Targets never set `DEVELOPMENT_TEAM` themselves, or the override can't reach them. `verify` must pass with no team set.
- **Coverage:** `project.yml` sets `ENABLE_CODE_COVERAGE: NO` and `CLANG_COVERAGE_MAPPING: NO` for every target. With coverage on, binaries write a stray `default.profraw` into their working directory.
- **Logic** lives in a local Swift package, `Packages/<Name>Core`, with its own tests, so `swift test` covers it without a simulator.
- **Checks in order:** `xcodegen generate`, `swift format lint --strict --recursive`, `swiftlint --strict`, `swift test` in the package, then `xcodebuild test` for the iPhone app on the newest available iPhone simulator (`xcrun simctl list devices available`).
- **Lint config:** `.swiftlint.yml` disables `trailing_comma` and excludes `build` and `.build`. `swift format` adds trailing commas and SwiftLint's default rule rejects them, so without this `verify` fails on the first scaffold.
- **Mac app:** `xcodebuild build`. A hosted macOS test launches the app on screen and XCUITest on macOS drives the real desktop, so Mac behaviour is tested through the package.
- **Simulator:** boot with `xcrun simctl boot`, shut down with `xcrun simctl shutdown` when the run ends. Simulator.app stays closed, so no window appears.
- **UI tests** run on the iPhone simulator.
- **Output:** every `xcodebuild` call uses `-derivedDataPath build`, writes its full log to `build/last-<step>.log`, and prints only lines matching `error:`, `warning:` in app sources, and `BUILD`/`TEST (SUCCEEDED|FAILED)`. `verify` keeps `xcodebuild`'s exit status, so a failure still stops the run while the agent reads a few lines, not thousands. Tests pass `COMPILER_INDEX_STORE_ENABLE=NO`.
- **Test isolation:** if the app stores data, tests point it at a folder under `build/` (for example with `TEST_RUNNER_<APP>_SUPPORT_DIR`), so a run never touches the real Application Support folder.

Commit linting uses a plain git hook: `.githooks/commit-msg` runs `npx --yes -p @commitlint/cli -p @commitlint/config-angular commitlint --config commitlint.config.js --edit "$1"`, enabled with `git config core.hooksPath .githooks`.
