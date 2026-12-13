# Apple app verification

`verify` is an executable `scripts/verify`. The tools are XcodeGen, SwiftLint and `swift format`; when one is missing, stop and tell the user to `brew install` it.

Scaffold the app with XcodeGen: SwiftUI, the chosen platforms, the chosen bundle identifier prefix.

- **Project:** `project.yml` is the source of truth, and `xcodegen generate` builds the `.xcodeproj` at the start of `verify`.
- **Logic** lives in a local Swift package, `Packages/<Name>Core`, with its own tests, so `swift test` covers it without a simulator.
- **Checks in order:** `xcodegen generate`, `swift format lint --strict --recursive`, `swiftlint --strict`, `swift test` in the package, then `xcodebuild test` for the iPhone app on the newest available iPhone simulator (`xcrun simctl list devices available`).
- **Mac app:** `xcodebuild build`. A hosted macOS test launches the app on screen and XCUITest on macOS drives the real desktop, so Mac behaviour is tested through the package.
- **Simulator:** boot with `xcrun simctl boot`, shut down with `xcrun simctl shutdown` when the run ends. Simulator.app stays closed, so no window appears.
- **UI tests** run on the iPhone simulator.

Commit linting uses a plain git hook: `.githooks/commit-msg` runs `npx --yes -p @commitlint/cli -p @commitlint/config-angular commitlint --config commitlint.config.js --edit "$1"`, enabled with `git config core.hooksPath .githooks`.
