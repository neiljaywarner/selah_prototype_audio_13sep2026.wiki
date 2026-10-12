# 📋 Executive & Product Review Guide (Tomorrow Night)

> **Triad Cross-Links**:  
> - 🎟️ **GitHub Tracking Issue**: [Issue #92](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/92)  
> - 📄 **Repository Review Document**: [REVIEW_GUIDE_12OCT2026.md](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/blob/main/REVIEW_GUIDE_12OCT2026.md)  
> - 🌐 **Staging Web Preview**: [https://selahword--preview-v0-3-1-a15pcecz.web.app](https://selahword--preview-v0-3-1-a15pcecz.web.app)  

---

## 🕊️ Overall Status Summary

Tonight's session hardened Selah into a stable soft-launch candidate:
- **Web Staging Preview Is Live**: Test links serve on an isolated, search-engine-safe preview channel without risk to live production meditators.
- **NIV Web Notice Fixed**: Connected web browsers now display a friendly explanation of Biblica terms instead of a jarring "Airplane Mode" error.
- **Confidential Feedback Hub Ready**: Users can draw on screen captures, with all prayers and bug notes routing to our private inbox.
- **Zero Plaintext Credentials in Git**: Automated pre-flight scans and Remote Config token injection keep our open repository clean.

---

## 💛 Non-Technical & Ministry Review Checklist
*For friends, family, and ministry partners reviewing Selah tomorrow night:*

1. **Listen to Scripture Meditation**:
   - Open the [Staging Preview](https://selahword--preview-v0-3-1-a15pcecz.web.app).
   - Tap **1 Cor 13:4–7** or **Matthew 11:28–30**.
   - Notice the unhurried pacing of the narrator voice.
2. **Test Scripture Looping**:
   - Tap the repetition indicator to cycle between **1x, 3x, 7x, and ∞**.
   - Confirm the 4-second contemplative silence gap gives you room to breathe and pray.
3. **Try Screen Drawing Feedback**:
   - Tap menu (three dots) -> **Feedback & Reflection** -> **Draw on Screenshot & Send**.
   - Draw an arrow or circle a button with your finger or mouse.
4. **Verify the NIV Experience**:
   - Switch to **NIV**. Notice the clean explanation of API.Bible audio availability without any error warnings.

---

## 🛠️ Technical Engineering Review Checklist
*For Neil and core developers:*

1. **Quality Metrics**: **85/85 tests pass green** (`flutter test`), 0 issues on `flutter analyze`.
2. **Pre-Flight Scanner**: `python3 scripts/preview_channel_precheck.py` passes all secret, lint, test, and web asset checks.
3. **Hotfix v0.3.1**: Merged via PR #90 (`51678d2`), resolving Issue #89.
4. **Real-Time Telemetry**: GA4 tag `G-7LFS54TTFM` active with custom properties `k_debug_mode` and `marionette_driving`.
5. **Urgent Line Length Issue**: Tracked in [Issue #91](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/91).
