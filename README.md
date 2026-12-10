# 🎨 ArtVault — Your Private Gallery

<p align="center">
  <a href="https://github.com/kaishavery1977">
    <img src="docs/social-preview.png" width="100%" alt="ArtVault — Your private gallery (Flutter web + Android, real-time sync). Click to view Kais Havery on GitHub.">
  </a>
</p>

<p align="center">
  <a href="https://github.com/kaishavery1977"><b>👤 View all my projects on GitHub (@kaishavery1977)</b></a>
  &nbsp;·&nbsp; <a href="https://github.com/kaishavery1977?tab=repositories">All repositories</a>
</p>

<p align="center"><b>A secure, offline-first Flutter app for managing art collections —<br>
one codebase for Web and Android, synced in real time.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-3.44%2B-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter 3.44+">
  <img src="https://img.shields.io/badge/Dart-3.12%2B-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart 3.12+">
  <img src="https://img.shields.io/badge/Firebase-Hosting%20%2B%20Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase">
  <img src="https://img.shields.io/badge/Supabase-Realtime-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/State-Riverpod-8B5CF6?style=for-the-badge" alt="Riverpod">
  <a href="https://github.com/kaishavery1977/artvault/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/kaishavery1977/artvault/ci.yml?style=for-the-badge" alt="CI status"></a>
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License">
</p>

<p align="center">
  <a href="https://artvault-d69d0.web.app/"><b>🌐 Open the live web app</b></a>
  &nbsp;·&nbsp; <a href="https://github.com/kaishavery1977/artvault/releases/tag/v0.1.0">⬇️ Android APK (v0.1.0)</a>
  &nbsp;·&nbsp; 🟢 <b>Live web:</b> <a href="https://artvault-d69d0.web.app/">artvault-d69d0.web.app</a>
</p>

> **One Flutter codebase. Two platforms. One vault.**
> Edit on the web, pick it up on Android — changes reflect across devices in
> **2–3 seconds** (Firestore/Supabase live streams, local Hive watchers).
> Everything works offline first, encrypted at rest.

---

## 📑 Table of Contents

- [⭐ Why this project stands out](#-why-this-project-stands-out)
- [🎥 Demo](#-demo)
- [🖼️ Screenshots](#️-screenshots)
- [📱 Platforms — Web + Android, one repo](#-platforms--web--android-one-repo)
- [✨ Features](#-features)
- [🚀 Run It](#-run-it)
- [🔄 Sync & Offline Model](#-sync--offline-model)
- [🧠 Tricky Code (the interesting bits)](#-tricky-code-the-interesting-bits)
- [🗂️ Source Map — what every folder does](#️-source-map--what-every-folder-does)
- [🛠️ Build, Test & CI](#️-build-test--ci)
- [🔐 Security](#-security)
- [📌 Honest Limitations](#-honest-limitations)
- [📄 License](#-license)
- [👨‍💻 Author](#-author)

---

## ⭐ Why this project stands out

- **True cross-platform product** — one Flutter/Dart codebase ships to **Web (Firebase Hosting) and Android**, with iOS/Windows targets scaffolded.
- **Real-time cross-device sync** — Supabase Realtime streams + Firestore watchers propagate edits in ~2–3 s; local Hive watchers keep the UI instant offline.
- **Security-engineered** — AES-256 encrypted Hive boxes with keys in OS secure storage, PBKDF2 passcode hashing with exponential lockout, biometric + on-device face unlock, Firebase App Check, owner-scoped Firestore rules with field limits, rate-limited server-side payment verification.
- **Production hygiene** — 44 test files (~248 tests), analyzer/format gates, Gitleaks secret scanning, coverage gate, Firebase deploy + PR previews, Lighthouse CI with accessibility assertions.
- **Monetization included** — Free/Pro tiers enforced server-side (Razorpay + Google Play verification in Cloud Functions); the client can never grant itself Pro.

---

## 🎥 Demo

<p align="center">
  <img src="docs/demo.gif" width="300" alt="Animated tour: splash, onboarding, and web sign-in">
</p>

<p align="center"><i>Screenshot tour of the live web build: animated splash → onboarding (“Curate Your Collection”) → web sign-in with Google/Apple.</i></p>

## 🖼️ Screenshots

| Splash | Onboarding |
| :---: | :---: |
| <img src="docs/images/splash.png" width="260" alt="ArtVault animated splash"> | <img src="docs/images/onboarding.png" width="260" alt="ArtVault onboarding — Curate Your Collection"> |

| Web sign-in | Live web app |
| :---: | :---: |
| <img src="docs/images/login-web.png" width="260" alt="ArtVault web sign-in"> | 🌐 **[artvault-d69d0.web.app](https://artvault-d69d0.web.app/)** — open it, create an account, and sync with Android |

---

## 📱 Platforms — Web + Android, one repo

|  | 🌐 Web app | 🤖 Android app |
|---|---|---|
| **Live / install** | [artvault-d69d0.web.app](https://artvault-d69d0.web.app/) | ⬇️ APK in [Releases](https://github.com/kaishavery1977/artvault/releases/tag/v0.1.0) |
| **Build** | `flutter build web --release` → Firebase Hosting (automatic on push to `main`) | `flutter build apk --release` (see Run It) |
| **Package** | PWA (`web/manifest.json`, standalone display) | `com.artvault.artvault` |
| **Shared code** | Same `lib/` — Riverpod providers, repositories, Hive local DB, cloud backends | Same `lib/` + Android `MainActivity` (biometrics MethodChannel, PaintingWidget) |
| **Sync** | Firestore/Supabase live streams → UI in ~2–3 s | Same streams + persistent offline retry queue |

> Both builds talk to the same Firebase/Supabase backend, so a painting
> added on web appears on Android within seconds — and vice versa — even
> after fully offline sessions (queued retries flush on reconnect).

---

## ✨ Features

**Collection management**
- 🖼️ **Paintings** — cover + up to 12 images, dimensions, medium, style, price, availability
- 🎨 **Artists** — bios, photos, linked works
- 📄 **Documents** — certificates, invoices, insurance, appraisals, restoration reports
- 🩺 **Condition reports** — timestamped inspections with photos

**Smart features**
- 📊 **AI insights** — dashboard analytics (common medium, top artist, trends)
- 👤 **Face recognition** — on-device MobileFaceNet embeddings + liveness anti-spoofing
- 🔳 **QR codes & gallery links** — per-painting QR + expiring public links
- 🔍 **Duplicate detection + full-text search** with filters

**Security & cloud**
- 🔐 AES-256 Hive encryption, PBKDF2 passcode + exponential lockout, biometric unlock, App Check, RBAC (Admin/Curator/Viewer) in client *and* Firestore rules
- ☁️ Offline-first, Firestore/Supabase sync with persistent backoff queue, cloud restore + JSON vault backups in Storage

**Export & Pro**
- 📄 PDF reports/insurance schedules · 📊 Excel/CSV export · multi-currency value totals
- ⭐ Pro tiers (free: 25 paintings / 5 artists / 5 docs / 100 MB) via Razorpay & Google Play, verified server-side

---

## 🚀 Run It

### Prerequisites
- Flutter **3.44+** (`flutter --version`), Dart **3.12+**
- A Firebase project (Auth, Firestore, Storage, Hosting) — see `firebase.json`

### Web (live in ~1 minute)
```bash
git clone https://github.com/kaishavery1977/artvault.git
cd artvault
flutter pub get
flutter run -d chrome        # dev
flutter build web --release  # production build -> build/web
```
🌐 The deployed app lives at **[artvault-d69d0.web.app](https://artvault-d69d0.web.app/)** and auto-deploys on every push to `main` (`.github/workflows/deploy.yml`).

### Android
```bash
flutter build apk --release          # -> build/app/outputs/flutter-apk/app-release.apk
adb install -r build/app/outputs/flutter-apk/app-release.apk
```
Signing: release credentials live in git-ignored `android/key.properties`; without it,
release builds fall back to the debug key so a fresh clone still builds (see `android/app/build.gradle.kts`).

### Firebase setup (first time)
```bash
firebase deploy --only firestore:rules,storage:rules,firestore:indexes
cd functions && npm install && firebase deploy --only functions
```
Client config: `lib/firebase_options.dart` (FlutterFire CLI), `android/app/google-services.json`, `ios/Runner/GoogleService-Info.plist`. Payment secrets are configured as **Firebase Functions config**, never in the client (see `functions/index.js` header).

---

## 🔄 Sync & Offline Model

```
  Web (Flutter Web) ──┐                          ┌── Android (Flutter)
                      │   same account/vault     │
  Hive (AES-256) ◀────┴── repositories ──▶ Firestore / Supabase (live streams)
        ▲                      │                        │
        └──── watchers ◀───────┴── 2–3 s propagation ────┘
              offline queue (persistent, exponential backoff)
```

- **Local-first writes:** every edit lands in encrypted Hive instantly; UI rebuilds from Hive watchers (`watchPaintings()`, `watchArtists()`, …).
- **Cloud push/pull:** repositories stream from Firestore (`snapshots()`) and Supabase Realtime (`.stream()`); the other device reflects changes in ~2–3 s.
- **Offline queue:** failed ops persist in Hive with backoff (5s → 25s → 125s → 10m cap) and flush on reconnect/restart (`sync_service.dart`).
- **Conflict safety:** owner-scoped rules + tombstoned trash/restore prevent cross-user overwrites.

---

## 🧠 Tricky Code (the interesting bits)

### 1. Encrypted-at-rest vault with zero committed secrets
`lib/data/local/local_database.dart` — a random 256-bit Hive AES key is generated once, stored in OS secure storage, and reused forever; boxes open encrypted, with a safe migration path for pre-encryption installs.

### 2. Persistent sync queue that survives restarts
`lib/core/services/sync_service.dart` — operations are timestamped, retry-counted rows in Hive; a 30s periodic processor retries with exponential backoff, so flaky networks never lose writes.

### 3. Face unlock that doesn’t accept any face
`lib/core/services/face_recognizer.dart` + native `MainActivity` MethodChannel — MobileFaceNet 192-d embeddings with cosine similarity, quality gates, position-jitter liveness, and an adaptive threshold that tightens after consecutive failures.

### 4. Payments the client can’t fake
`functions/index.js` — Razorpay order signature and Google Play purchase-token verification happen server-side in Cloud Functions (plus per-user rate limiting); Pro is granted only after verification.

### 5. Rules as a second wall
`firestore.rules` / `storage.rules` — owner-scoped reads/writes, admin role lookup, field-size caps against resource exhaustion, public-gallery tokens with expiry, deny-by-default elsewhere.

### 6. One UI, every form factor
`lib/core/widgets/a11y.dart`, `adaptive_layout.dart`, web shell (`app_shell_web.dart`) — semantic labels, focus management, reduced-motion support, and responsive layout asserted by Lighthouse CI (WCAG AA contrast).

---

## 🗂️ Source Map — what every folder does

| Path | Role |
|---|---|
| `lib/main.dart` | Offline-first boot: Hive → platform services → Firebase (best-effort) → sync start |
| `lib/core/` | Config, constants, Riverpod providers (by domain), GoRouter + RBAC guards, ~30 services (sync, biometrics, payments, export, QR, notifications…), Material 3 theme, shared widgets |
| `lib/data/` | Models, repository pattern (local + cloud), Hive `LocalDatabase`, remote `CloudBackend` (Firestore/Supabase/Drive) |
| `lib/features/` | Screens by domain: home, gallery, painting, artists, documents, reports (incl. valuation chart), auth, settings, admin, pro, qr, notifications, onboarding, splash/lock |
| `lib/utils/` | Platform shims (web/native IO, images, HTTP overrides) |
| `functions/` | Cloud Functions: Razorpay + Play purchase verification, rate limiting |
| `supabase/` | Postgres schema, RLS/storage SQL, realtime migration |
| `android/` | App `com.artvault.artvault`, MainActivity biometrics channel, home widget, release signing fallback |
| `web/` | PWA shell, manifest, service workers, privacy/terms pages |
| `ios/` / `windows/` | Platform runners (signed targets scaffolded) |
| `test/` | 44 test files — auth, RBAC, sync, offline vault, CRUD, QR, upgrades, a11y, performance |
| `.planning/` | Roadmap, phases and state notes |

---

## 🛠️ Build, Test & CI

```bash
flutter analyze --fatal-infos --fatal-warnings
dart format --set-exit-if-changed .
flutter test --coverage
```

GitHub Actions on every push/PR:

- 🔎 **Gitleaks** secret scanning
- 🔍 **Analyzer + format** gates; **coverage gate ≥30%** (measured baseline; tracked to rise toward 40%)
- 🧪 **Flutter tests** (44 files)
- 📦 **Functions audit** (`npm audit --audit-level=high`)
- 🚀 **Firebase deploy** on `main` + **PR preview channels**
- 💡 **Lighthouse CI** — performance/a11y/SEO assertions incl. WCAG AA contrast

Local baseline (verified in CI): **158 Dart files · ~50,700 lines · 44 test files (~248 tests)**.

---

## 🔐 Security

See [`SECURITY.md`](SECURITY.md) for reporting and the full control list:
AES-256 local encryption · PBKDF2-HMAC-SHA256 passcodes · exponential lockout ·
blink-liveness + embedding face match · Firebase App Check · owner-scoped
Firestore/Storage rules · rate-limited payment functions · Gitleaks in CI.
**Never commit** `google-services.json` secrets beyond client config, payment
secrets, or `android/key.properties` — they are git-ignored by design.

---

## 📌 Honest Limitations

- Coverage gate is currently **30%** (measured baseline) — tracked to rise; not yet 40%.
- Release signing falls back to the debug key when `key.properties` is absent — set proper release credentials for store builds.
- Supabase RLS lint in CI is best-effort (skipped when the CLI isn’t linked).
- iOS/Windows runners are scaffolded; primary tested targets are **Web + Android**.

## 📄 License

MIT — see [`LICENSE`](LICENSE). © 2026 Kais Havery.

## 👨‍💻 Author

**Crafted by Kais Havery** · BSc Computer Science (SY), Smt. Chandibai Himathmal Mansukhani College

*A secure, offline-first art vault for Web and Android — one Flutter codebase, real-time sync, and production-grade CI/security hygiene.*
