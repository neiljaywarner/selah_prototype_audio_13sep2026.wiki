# ⚙️ Engineering & Architecture Home

Welcome to the **Engineering Hub** for Selah Scripture Audio Meditation. This space documents system architecture, deployment pipelines, telemetry, audio alignment, and development standards.

---

## 🏗️ Core Engineering Stack

- **Framework**: Flutter 3.24+ (Web, iOS, Android)
- **State Management**: Riverpod 3.0 (Feature-First architecture)
- **Audio Engine**: `just_audio`, `just_audio_background`, `flutter_tts`
- **Backend & Cloud**: Firebase Hosting, Cloud Firestore, Firebase Remote Config
- **Telemetry**: Google Analytics 4 (`gtag.js` via `dart:js_interop`), native Android Firebase SDK

---

## 📚 Technical Documentation & Runbooks

### 1. [Firebase Hosting Preview Channels](Firebase-Hosting-Preview-Channels)
Ephemeral web preview channels (`firebase hosting:channel:deploy <name>`) for testing builds before touching production.

### 2. [Feedback Technical Architecture](Feedback-Technical-Architecture)
Cloud Firestore, Doorbell.io, and private GitHub issue dispatch pipelines with secure token injection.

### 3. [Firebase Analytics & Telemetry](Firebase-Analytics-and-Telemetry)
Real-time GA4 Web (`G-7LFS54TTFM`), DebugView, ADB logcat, and custom user properties (`k_debug_mode`, `marionette_driving`).

### 4. [Acoustic Calibration User Guide](Acoustic-Calibration-User-Guide)
Python acoustic calibration engine and boundary tuning for Scripture verses.

### 5. [WhisperX Timestamp Alignment ADR](WhisperX-Timestamp-Alignment-ADR)
Architecture Decision Record for AI verse alignment and acoustic silence profiling.

### 6. [Releases & Version Roadmap](Releases-and-Version-Roadmap)
Release history, SemVer tags (`v0.3.0`, `v0.3.1`), and soft-launch checklist.

---

## 🔒 Governance & Security Baseline
- **Zero Plaintext Secrets**: All keys passed at compile-time via `--dart-define` or dynamically from Firebase Remote Config.
- **Master Branch Quarantine**: Pushing to `master` is **strictly isolated** to this Wiki git repository (`selah_prototype_audio_13sep2026.wiki.git`).
- **Ticket-Driven Commits**: Every change mapped to an issue `#<id>` and merged via pull request.
