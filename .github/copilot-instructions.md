<!-- Repository-specific Copilot instructions for Flutter application -->
# Copilot instructions — flutter_application_1

This file contains concise, actionable guidance for AI coding agents (Copilot-like) to be immediately productive in this repository.

**Project Summary:**
- **Type:** Flutter application (multi-platform: Android, iOS, web, desktop)
- **Entry point:** `lib/main.dart`
- **Build system:** Flutter / Dart; Android uses Gradle Kotlin DSL (`android/*.kts`)

**Quick dev commands** (PowerShell examples):
```
flutter pub get
flutter run            # starts the app on a default device
flutter run -d windows # run on Windows desktop (if configured)
flutter build apk      # build Android APK
flutter build web      # build for web
flutter test           # run tests in `test/`
flutter analyze        # static analysis (uses `analysis_options.yaml`)
```

Use hot reload (saved changes or `r` in terminal) and hot restart (`R`) during development.

**What to know about this codebase (big-picture / architecture):**
- This is the default Flutter starter app: `lib/main.dart` contains a `MaterialApp` with a single stateful `MyHomePage` widget.
- Platform integration points are present under `android/`, `ios/`, `linux/`, `macos/`, `windows/` and use the standard Flutter-generated plugin registrant files (e.g. `generated_plugin_registrant.*`). Avoid editing generated plugin registrants directly.
- Build artifacts and generated assets appear under `build/flutter_assets/` — do not commit generated content.

**Project-specific conventions & patterns**
- Linting: `analysis_options.yaml` is present and the `pubspec.yaml` includes `flutter_lints`. Respect the project's lint rules when modifying code.
- Null-safety: SDK constraint in `pubspec.yaml` (`sdk: ^3.10.4`) indicates null-safety and modern Dart language features — prefer non-nullable types.
- Gradle Kotlin DSL: Android build files use `.kts` (e.g. `android/build.gradle.kts`, `android/app/build.gradle.kts`). When suggesting Gradle edits, use Kotlin DSL syntax.
- Tests: a widget test exists at `test/widget_test.dart`. Use `flutter test` to run.

**Files to read first when navigating the repo**
- `lib/main.dart` — application entry point and highest-value changes for UI features.
- `pubspec.yaml` — dependencies, SDK constraint, platform targets.
- `analysis_options.yaml` — linting rules to follow.
- `android/` and `ios/` directories — native packaging and plugin integration details.
- `test/` — test examples and how tests are structured.

**When changing code — practical rules for an AI code-assistant**
- Prefer minimal, focused edits. Run `flutter analyze` and `flutter test` locally (or prompt user to run) after edits.
- Do not change generated files under `build/` or platform `generated_plugin_registrant.*` unless instructed.
- If adding dependencies, update `pubspec.yaml` and run `flutter pub get`; prefer adding only necessary packages and pin versions consistent with repository constraints.
- Follow existing widget/state patterns visible in `lib/main.dart` (MaterialApp → Scaffold → Widgets) unless a larger refactor is requested.

**Debugging / dev tips tied to this repo**
- Use hot reload to iterate quickly on UI changes defined in `lib/`.
- For Android packaging issues, inspect `android/app/build.gradle.kts` and `local.properties` for SDK paths.
- For platform-specific failures, check the generated platform registrant files in each `*/flutter/` folder under the platform directory.

**Integration & external dependencies**
- This project currently uses only core Flutter and `cupertino_icons` (see `pubspec.yaml`). Any plugin additions will add native integration points under platform folders.

**If you are asked to produce tests or change formatting**
- Add unit/widget tests under `test/` using existing `widget_test.dart` as example. Run `flutter test` to validate.
- Format code with `dart format .` before committing.

**Notes for merging with an existing `.github/copilot-instructions.md`**
- If an existing file is present, preserve any custom step-by-step workflows and merge in the sections above, keeping platform-specific build commands and local developer notes.

If anything is unclear or you want this expanded (examples of common edits, CI steps, or a checklist for PRs), tell me which areas to expand.
