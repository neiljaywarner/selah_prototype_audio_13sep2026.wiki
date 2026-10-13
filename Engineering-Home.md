# ⚙️ Engineering & Architecture Home

Welcome to the **Engineering Hub** for Selah Scripture Audio Meditation. This space documents system architecture, deployment pipelines, telemetry, audio alignment, and development standards.

---

## 🏗️ Core Engineering Stack

- **Framework**: Flutter 3.24+ (Web, iOS, Android)
- **State Management**: Riverpod 3.0 (Feature-First architecture)
- **Audio Engine**: `just_audio`, `just_audio_background`, `flutter_tts` (Contemplative pacing `0.44`/`0.46`, Google Speech Services / Neural voice selector)
- **Backend & Cloud**: Firebase Hosting, Cloud Firestore, Firebase Remote Config (REST & Firestore mirror)
- **Telemetry & Feedback**: Aptabase privacy-preserving analytics, PostHog, Doorbell.io, private GitHub issue dispatch (`njwandroid/selahfeedback`)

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
Release history, SemVer tags (`v0.3.0`, `v0.3.1 (1) Build 42`), and soft-launch checklist.

---

## 🔒 Governance & Security Baseline
- **Zero Plaintext Secrets**: Under NO circumstances are API keys or secrets committed to git. All keys are loaded dynamically from Firebase Remote Config / Firestore, falling back to compile-time `--dart-define` where desired.
- **Master Branch Quarantine**: Pushing to `master` is **strictly isolated** to this Wiki git repository (`selah_prototype_audio_13sep2026.wiki.git`).
- **Ticket-Driven Commits**: Every change mapped to an issue `#<id>` and merged via pull request (`feat/#<id>-<slug>`).
- **100% Review Reply Guarantee**: All PR review comments (CodeRabbit and human) must receive an explicit threaded API reply (either documenting the resolution or providing a direct tracked GitHub issue link via `defer_comments_to_issues.py`).
