# Contributing

Thanks for your interest in ArtVault. This is a Flutter app (Dart) with a
Firebase/Supabase backend and Cloud Functions. Please keep changes aligned
with the existing architecture — see the README source map and `SECURITY.md`.

## Setup

```bash
flutter pub get
flutter run -d chrome        # web
flutter run                  # connected Android device/emulator
```

Firebase client config lives in `lib/firebase_options.dart`,
`android/app/google-services.json`, and `ios/Runner/GoogleService-Info.plist`.
Payment secrets belong in Firebase Functions config — never in client code.

## Before opening a PR

```bash
flutter analyze --fatal-infos --fatal-warnings
dart format --set-exit-if-changed .
flutter test --coverage      # CI gate: >= 30% line coverage
```

CI also runs Gitleaks, `npm audit` for `functions/`, Firebase deploy/preview,
and Lighthouse. `main` is branch-protected: force pushes are disabled and
the CI check is required.

## Guidelines

1. Open an issue first for protocol, rules, payments, or sync changes.
2. Keep features behind the repository/provider layer; screens stay declarative.
3. Add tests for new logic (44 test files exist — follow their patterns in `test/`).
4. Never commit secrets, keystores, `android/key.properties`, or payment keys.
5. Update `CHANGELOG.md` and the README (features/source map) when behaviour changes.
