# 🎧 Audio Architecture Platform Matrix: Website vs. WebAPK vs. Native APK

This document outlines the architectural differences, empirical behaviors, and design considerations for Selah's scripture audio meditation engine across three deployment targets:
1. **Website (Mobile Chrome / Safari Tab)**
2. **WebAPK (Installed PWA via Chrome / Add to Home Screen)**
3. **Regular APK (Native Android Build with `just_audio_background`)**

---

## 📊 Quick Comparison Matrix

| Feature / Behavior | Website (Chrome Tab) | WebAPK (Installed PWA) | Regular APK (Native Android) |
| :--- | :--- | :--- | :--- |
| **Pocket Mode (Screen Off)** | ⚠️ Pauses after brief delay or on Doze mode | ⚠️ Throttled when device enters Doze | ✅ **Continuous uninterrupted playback** |
| **Android Foreground Service** | ❌ None (`Service` not permitted) | ❌ None | ✅ `AudioService` (`FOREGROUND_SERVICE_MEDIA_PLAYBACK`) |
| **CPU WakeLock** | ❌ None (Screen off puts CPU to sleep) | ❌ None | ✅ `PARTIAL_WAKE_LOCK` keeps audio engine awake |
| **Low Memory Killer (LMK) Resilience** | ❌ Lowest (Killed under background memory pressure) | ⚠️ Low (Chrome renderer process evicted) | ✅ Highest (Foreground service priority) |
| **Hardware Bluetooth Earbud Controls** | ⚠️ Unreliable when screen locked | ⚠️ Intermittent | ✅ Full `MediaButtonReceiver` integration |
| **Notification Shade Controls** | Basic Chrome MediaSession notification | Basic standalone media notification | Sticky persistent native notification with seek/scrub |
| **Silence Gap & Loop Precision** | Throttled by JS timer sleep in background | Throttled by JS timer sleep in background | Native `AudioPlayer` state machine running in Dart isolate |
| **Installation Friction** | Zero friction (instant URL load) | 1-tap "Add to Home Screen" | Open Beta Signup / APK direct download |

---

## 🔍 Detailed Technical Analysis

### 1. Website (`https://selahword.web.app`)
- **Engine**: Flutter Web CanvasKit/HTML using standard HTML5 `<audio>` elements or Web Audio API.
- **Screen Dimming & Sleep**: Mobile browsers will dim the screen and transition the device to low-power sleep mode after the system display timeout (typically 30 seconds to 2 minutes).
- **Pocket Behavior**: When a meditator slips the phone into their pocket while walking, the proximity sensor and display manager immediately power off the screen (`mScreenState=OFF`). Without an active native `WAKE_LOCK`, the Android kernel puts the application CPU cores into deep C-states. While streaming an ongoing audio tag may continue temporarily, cross-verse looping, silence gap timers, and next-chapter pre-buffering frequently freeze or experience extreme latency until the screen is turned back on.
- **Memory Eviction**: If the user has other apps active (e.g., GPS fitness tracking, Camera, Maps while walking), the Android LMK classifies browser tabs as cached background processes and silently kills them.

### 2. WebAPK (Installed Progressive Web App)
- **Engine**: Generated via Google Play Services Chrome Minting server (`org.chromium.webapk.*`).
- **Display**: Runs in `display: standalone` without URL address bar, looking and feeling like an installed application.
- **Advantages over Browser Tab**: Retains its own dedicated task entry in the Android Recents app switcher, benefits from aggressive offline service-worker caching, and does not compete for active tab focus within Chrome.
- **Limitations in Pocket**: Despite being an installed Android package, a WebAPK is legally a browser shell wrapper. It does **not** declare Android system permissions such as `android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK` or `android.permission.WAKE_LOCK`. Consequently, Android Doze mode treats it identically to a background web page once the phone screen is turned off.

### 3. Regular APK (Native Android Installation)
- **Engine**: Flutter Native Engine running compiled ARM64 code with `just_audio` and `just_audio_background`.
- **Manifest Permissions**:
  ```xml
  <uses-permission android:name="android.permission.INTERNET" />
  <uses-permission android:name="android.permission.WAKE_LOCK" />
  <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
  <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />
  ```
- **Foreground Service Architecture**:
  - Automatically starts `com.ryanheise.audioservice.AudioService` as an active foreground service as soon as playback begins.
  - Binds to `android.media.browse.MediaBrowserService` and registers `MediaButtonReceiver`.
  - Holds a `PARTIAL_WAKE_LOCK`, ensuring that even when the screen is dark, locked, and in a pocket, the audio decoder, silence gap timer, and cross-verse looping engine continue executing with microsecond precision.
  - Exposes persistent playback controls on the lock screen and notification shade with passage title, narrator attribution, and verse scrubber.

---

## 📲 Open Beta & Tester Distribution

To give users the superior native experience without waiting for Google Play Store review:

1. **Firebase App Distribution Invite Link**:
   - Meditators open the public invite link in their mobile browser.
   - Accept the invitation with their Google account.
   - Instantly download and install updates via the Firebase App Tester app or direct APK download.
   - Active Release URL:
     `https://appdistribution.firebase.google.com/testerapps/1:228765786696:android:edf812ba8fc701fe382e7d`

2. **Direct APK Download**:
   - Users who do not want a Google sign-in can download `app-release.apk` directly and tap "Allow installation from this source" in Android Settings.
