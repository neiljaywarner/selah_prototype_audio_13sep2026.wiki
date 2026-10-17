# 🚀 Onboarding & Contributor Guide

Welcome to the Selah community! Whether you are a developer, designer, tester, prayer partner, or Scripture enthusiast, this guide will help you get oriented, set up your local workspace, and start contributing quickly and joyfully.

---

## 🕊️ Our Heart & Mission

Selah is a contemplative mobile and web application dedicated to helping people rest in God's presence through **unhurried, looping Scripture audio meditation**. 

Every line of code and every design choice is guided by three principles:
1. **Preserving Peace & Stillness**: Minimizing visual clutter and cognitive load.
2. **Protecting Listener Privacy**: Never storing personal prayers on public bug trackers.
3. **Honoring Scripture & Creators**: Maintaining strict copyright attribution and acoustically calibrated timing.

---

## 💻 Technical Setup (For Developers)

### 1. Prerequisites
- **Flutter SDK**: 3.24+ (`flutter doctor` should be green).
- **Dart SDK**: 3.5+.
- **Android Studio / Xcode**: For mobile device drivers and simulators.
- **Maestro CLI**: Optional but recommended for mobile E2E flows (`curl -fsSL "https://get.maestro.mobile.dev" | bash`).

### 2. Getting the Code
```bash
git clone https://github.com/neiljaywarner/selah_prototype_audio_13sep2026.git
cd selah_prototype_audio_13sep2026
flutter pub get
```

### 3. Running Selah Locally
```bash
# Web
flutter run -d chrome

# Android Device (e.g. Google Pixel 9a)
flutter run -d <device_id>

# iOS Simulator
flutter run -d "iPhone 16 Pro"
```

---

## 🧪 Behavior-Driven Development (BDD) & Testing Architecture

We believe software tests should tell a clear story in human language before any code is written.

### Executable Gherkin Specifications
All core user journeys are documented in `test/features/*_feature.txt`:
* **`chapter_playback_feature.txt`**: Looping repetitions, 4s silence intervals, and audio session configuration.
* **`translation_switching_feature.txt`**: Switching between BSB, WEB, and NIV with narrator attributions.
* **`diagnostics_and_telemetry_feature.txt`**: Confidential prayer feedback and automated screenshot capture.
* **`book_browser_feature.txt`**: Fast Scripture searching and unaligned passage detection.

---

## 🏗️ Tri-Harness Automated Quality Strategy

Selah rejects brittle coordinate-based automation. We enforce three specialized testing harnesses:

### 1. Marionette (Flutter VM Service & Semantic Inspection)
- Communicates directly with the Flutter rendering tree over WebSockets.
- Discovers widgets by key, text, or accessibility label with `get_interactive_elements` and taps semantically with `tap(text="...")`.
- Captures high-res uncompressed PNG screenshots directly from the engine (`take_screenshots`).
- Standalone CLI runner:
  ```bash
  dart run scripts/marionette_smoke_suite.dart ws://127.0.0.1:<PORT>/<TOKEN>/ws
  ```

### 2. Maestro (Authentic Mobile User Flows)
- Declarative YAML test flows executing real gestures on physical devices and emulators:
  ```bash
  maestro test .maestro/smoke_test.yaml
  maestro test .maestro/feedback_streamlined_flow.yaml
  ```

### 3. Patrol (Native OS & Flutter Integration)
- Bridges Dart test code with native Android/iOS system dialogs, notification permissions, and lockscreen controls.
- Automatically records failure videos and captures error screenshots.
  ```bash
  patrol test -t integration_test/patrol_test.dart
  ```

---

## 🔒 Security Baseline & Conventional Commits

- **Zero Plaintext Secrets**: Under NO circumstances may API keys or tokens be committed to git. Load them dynamically or via secure environment variables.
- **Ticket-Driven Commits**: Every change must be tracked by a GitHub issue `#<id>` and committed using conventional commit syntax:
  `feat(#<id>): add peaceful audio cross-fading`
- **Protected Main**: Never push directly to `main`. Always open a Pull Request.
- **180-Second Review Buffer**: Observe the 180s automated review buffer before merging PRs.

---

## 💛 Ways to Volunteer (No Tech Skills Needed!)

You don't need to write code to make a huge impact on Selah!

1. **🎧 Be a Listening Tester**: Put on headphones, take a walk, meditate on a passage, and tap **Prayer & Feedback** to let us know how it felt.
2. **📝 Passage Curation**: Help us choose and organize upcoming passages (e.g. *Comfort in Grief*, *Morning Rest*, *Scriptures for Sleep*).
3. **📣 Share the Word**: Share `https://selahword.web.app` with friends, small groups, or family who could use a quiet breath of God's Word.
4. **🙏 Prayer Support**: Pray for our listeners and our team as we build this sanctuary together.

---
*Welcome to the team! Soli Deo Gloria.*
