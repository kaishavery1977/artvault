# Changelog

All notable changes to ArtVault are documented here.

## [Unreleased]

### Added
- Showcase README with live web link, screenshots, demo tour, sync model,
  and source map (`docs/images/`, `docs/demo.gif`, `docs/social-preview.png`)
- Community pack: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, issue/PR templates
- Dependabot (GitHub Actions, pub, npm) and CodeQL workflows
- MIT license

### Fixed
- README clone URL (was a placeholder) and coverage wording (CI gate is 30%)

## [0.1.0] — first public release

Production-ready MVP: cross-platform Flutter art-collection manager for
Web and Android (iOS/Windows scaffolded), offline-first AES-256 Hive vault,
real-time Firestore/Supabase sync, RBAC, biometrics + MobileFaceNet face
unlock, QR gallery links, PDF/Excel/CSV export, and Firebase-Functions-
verified Razorpay/Google Play Pro purchases. 158 Dart files (~50,700 lines),
44 test files, analyzer/format/coverage + Gitleaks + Lighthouse CI gates.
