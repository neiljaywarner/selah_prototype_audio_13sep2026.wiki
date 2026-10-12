# Welcome to the Selah Scripture Audio Meditation Wiki 🕊️

Welcome to the internal engineering, product, and collaborator wiki for **Selah Scripture Audio Meditation**!

Selah is a contemplative Scripture audio meditation application built with **Flutter**, **Riverpod 3.0**, **API.Bible**, and **Firebase**.

---

## 📚 Table of Contents & Guides

### 1. [Firebase Hosting Preview Channels](Firebase-Hosting-Preview-Channels)
Learn how to use ephemeral preview channels to test web builds and PWA updates on temporary URLs before promoting to live production users:
- Command: `firebase hosting:channel:deploy <name>`
- Production URL vs Preview URLs
- Promotion to live via `firebase hosting:clone`

### 2. [User Feedback & Private Pre-Triage Hub](User-Feedback-and-Private-Triage)
Learn how user ratings, prayer reflections, and bug reports are gathered and triaged securely:
- 3-Face Feedback Funnel (😊 Loving it, 😐 It is okay, 😞 Needs work)
- Visual bug reporting via `BetterFeedback` (drawing on screenshots)
- Private triage hub at [njwandroid/selahfeedback](https://github.com/njwandroid/selahfeedback)
- Secure token management via Firebase Remote Config

### 3. [Firebase Analytics & Telemetry](Firebase-Analytics-and-Telemetry)
Architecture and verification guide for cross-platform analytics:
- GA4 Measurement ID: `G-7LFS54TTFM`
- Web real-time events via modern `dart:js_interop`
- Android real-time debug mode via ADB logcat on Google Pixel 9a

### 4. [Releases & Version Roadmap](Releases-and-Version-Roadmap)
Comprehensive release history, SemVer milestones (`v0.3.0`, `v0.3.1`, `v0.4.0`), git commit hashes, and upcoming soft launch checklist.

### 5. [Acoustic Calibration User Guide](Acoustic-Calibration-User-Guide)
Step-by-step instructions for tuning audio timestamps, acoustic silence thresholds, and sentence-boundary clipping across translations.

### 6. [WhisperX Timestamp Alignment ADR](WhisperX-Timestamp-Alignment-ADR)
Architecture Decision Record outlining word- and verse-level alignment heuristics for Scripture meditation.

---

## 🌐 Quick Links
- **Live Production App**: [https://selahword.web.app](https://selahword.web.app)
- **Preview Channel (v0.3.1)**: [https://selahword--preview-v0-3-1-a15pcecz.web.app](https://selahword--preview-v0-3-1-a15pcecz.web.app)
- **Primary GitHub Repo**: [neiljaywarner/selah_prototype_audio_13sep2026](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026)
- **Private Feedback Hub**: [njwandroid/selahfeedback](https://github.com/njwandroid/selahfeedback)
