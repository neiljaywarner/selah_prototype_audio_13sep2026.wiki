# Firebase Analytics & Cross-Platform Telemetry

> **Firebase Project**: `selahwordapp`  
> **GA4 Web Measurement ID**: `G-7LFS54TTFM`  
> **Android Package**: `com.example.selah_prototype_audio_13sep2026`

---

## 📊 Telemetry Architecture

Selah implements real-time event tracking across Web and Mobile:
- **Web App**: Direct `dart:js_interop` bridge dispatching to Google Analytics (`gtag.js`).
- **Android**: Native Firebase Analytics SDK with real-time debug mode.
- **iOS**: Deferred to tracked GitHub Issue [#86](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/86).

---

## ⏱️ Real-Time vs DebugView Latency

| Environment | Inspection Tool | Latency | Configuration Required |
| :--- | :--- | :--- | :--- |
| **Web Realtime** | Google Analytics Realtime Dashboard | 15–30 seconds | None (`G-7LFS54TTFM` tag in `web/index.html`) |
| **Web DebugView** | Firebase Console > Analytics > DebugView | 1–3 seconds | Auto-injected in debug mode (`'debug_mode': true`) or Chrome GA Debugger extension |
| **Android ADB** | `adb logcat -s FA FA-SVC` | Instant (<500ms) | `adb shell setprop debug.firebase.analytics.app <package_name>` |

---

## 🛠️ Enabling Real-Time Debugging on Android

To enable Firebase DebugView on a physical device (e.g. Pixel 9a):

```bash
# Enable analytics debug mode
adb shell setprop debug.firebase.analytics.app com.example.selah_prototype_audio_13sep2026

# Monitor real-time event dispatch
adb logcat -v time -s FA FA-SVC
```

To turn off debug mode when finished:
```bash
adb shell setprop debug.firebase.analytics.app .none.
```
