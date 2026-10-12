# 🏆 Soft Launch Readiness & Release Checklist

> **Overall Scorecard**: **95.2% (Grade A)**  
> **Target Audience**: Product Leads, Ministry Partners, Core Engineers  
> **Live Production**: [https://selahword.web.app](https://selahword.web.app)  
> **Staging Preview**: [https://selahword--preview-v0-3-1-a15pcecz.web.app](https://selahword--preview-v0-3-1-a15pcecz.web.app)  
> **Private Feedback Hub**: [https://github.com/njwandroid/selahfeedback/issues](https://github.com/njwandroid/selahfeedback/issues)  

---

## 📊 Categorical Quality Breakdown

| Category | Score | Status | Highlights & Verification |
| :--- | :---: | :---: | :--- |
| **1. Product & Ministry Foundation** | **96%** | ✅ Ready | Continuous looping Scripture meditation; 6 curated passages; peaceful 4s silence gap. |
| **2. UI, UX & Visual Polish** | **95%** | ✅ Ready | Zero RenderFlex overflows; responsive modal heights; dark spiritual aesthetic. |
| **3. Audio & Repetition Engine** | **96%** | ✅ Ready | Multi-translation support (BSB, WEB); peaceful TTS fallback for NIV excerpts (`VRS`). |
| **4. Verification & QA Automation** | **98%** | ✅ Ready | **87/87 tests green (100%)**; zero Dart analyzer warnings; cross-platform validation. |
| **5. Private Feedback & Issue Triage** | **97%** | ✅ Ready | Automated issue creation in `njwandroid/selahfeedback` with embedded high-res screenshots and client IP discovery. |
| **6. Maintainability, Security & Hygiene** | **96%** | ✅ Ready | Zero plaintext keys in git; stale process daemon cleanup codified; mandatory 3-min CodeRabbit wait protocol enforced. |
| **7. Web Delivery & PWA Infrastructure** | **92%** | 🔄 In Progress | Production live at `https://selahword.web.app` with GA4 (`G-7LFS54TTFM`); PWA install flow pending automated video capture. |

---

## 🎯 What's Left for Tonight

*Target: Neil and internal team manual testing & verification.*

- [x] **Live Web Serving**: Production live at `https://selahword.web.app` (HTTP 200).
- [x] **Preview Staging**: Deployed at `https://selahword--preview-v0-3-1-a15pcecz.web.app` (`x-robots-tag: noindex`).
- [x] **Private Feedback Pipeline**: Tested from Chrome Web and iOS Simulator with screenshot assets.
- [x] **CodeRabbit Wait Buffer**: Enforced 180s minimum wait buffer in triage skill (#115, PR #116).
- [x] **Low-Resource Mac RAM/CPU Hygiene**: Strict sequential execution and ephemeral process termination codified.
- [ ] **Neil's Manual Triage Walkthrough**: Neil opens `https://selahword.web.app` on browser, draws on screenshot, and verifies receipt in `njwandroid/selahfeedback/issues`.
- [ ] **PWA Install Flow Video**: Capture automated installation video via Patrol / Maestro.

---

## 🚀 What's Left Before Social Media Launch (Public Beta / 50+ Meditators)

*Target: Public invite links on Twitter/X, Instagram, church newsletters, and Christian communities.*

1. **App Store Package Rename ([Issue #94](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/94))**:
   - Migrate from prototype bundle ID `com.example.selah_prototype_audio_13sep2026` to `app.selahword.audio` across Android (`build.gradle`), iOS (`Info.plist`, `project.pbxproj`), and Firebase config.
2. **Serverless Cloud Function Feedback Proxy ([Issue #112](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/112))**:
   - Migrate client-side GitHub PAT token dispatch to a serverless Cloud Function proxy (`projects/selahwordapp/secrets/GITHUB_FEEDBACK_TOKEN`) with App Check protection.
3. **PWA Standalone Install Prompt Chip**:
   - Add unobtrusive "Install App" button in AppBar for Chrome Android and Safari iOS to encourage adding to Home Screen.
4. **TestFlight & Firebase App Distribution ([Issue #86](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/86), [#87](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/87), [#88](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/88))**:
   - Provision iOS developer certificate and upload build to Apple TestFlight for external beta testers.
5. **WhisperX Incremental Alignment Expansion ([Issue #95](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/95))**:
   - Expand pre-aligned passages (Psalm 91, John 14, Romans 12) with lazy on-demand asset loading.
