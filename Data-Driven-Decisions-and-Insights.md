# 📊 Data-Driven Ministry: How Analytics Helps Selah Serve People Better

Welcome to the **Product & Ministry Guide** on data, learning, and insights for Selah!

---

## 🕊️ Why Does a Scripture Meditation App Care About Data?

Our goal is not commercial advertising or tracking people. Rather, thoughtful, privacy-honoring analytics answers vital ministry questions:

1. **What Passages Are Meeting People in Their Need?**
   - Are listeners gravitating toward *Rest for the Weary* (Matthew 11:28) during late-night hours?
   - Is *Love* (1 Corinthians 13) or *The Lord is My Shepherd* (Psalm 23) shared more frequently?
   - Knowing this helps us decide which scripture passages to record next with our human narrators.

2. **Are People Actually Meditating or Just Skimming?**
   - Selah features repetition knobs (1x, 3x, 7x, endless) with contemplative silence gaps.
   - By looking at repeat cycle counts, we learn whether users find 3x loops peaceful or if they prefer longer sessions.

3. **Where Are People Experiencing Friction?**
   - If an audio stream takes too long to buffer, or if an audio playback fails, telemetry alerts us before users get frustrated.

---

## 🔒 Sacred Privacy: What We Track vs. What We NEVER Track

We treat our users' devotional time with complete reverence:

| ✅ What We Measure (Anonymous Aggregates) | ❌ What We NEVER Track |
| :--- | :--- |
| Which passage was tapped (e.g. Matthew 11:28) | Personal prayer text or private reflection contents |
| Repetition loop setting (1x, 3x, 7x) | User names, phone contacts, or personal identity |
| General device type (Web browser vs Android phone) | Exact GPS location or browsing history |
| Audio buffer duration and playback success | Any voice recording of the user praying |

---

## 🌐 Will Web Work Tomorrow as Well as Android?

**Yes, absolutely!** 

Both Web and Android are unified under the exact same analytics engine:
- **Android Phones**: Use the native Google Firebase Analytics service.
- **Web Browsers**: Use the Google Analytics 4 (`gtag.js`) web tag embedded in our web app.
- **Unified Real-Time Dashboard**: When someone listens to Selah on their laptop or iPhone browser tomorrow via our [Staging Preview Channel](https://selahword--preview-v0-3-1-a15pcecz.web.app), their session appears in the exact same real-time dashboard right next to someone using an Android device!

---

## 🔗 Live Dashboards & Links (For Team Reviewers)

Here are direct links to explore real-time telemetry and user feedback:

1. 📈 **[Firebase Analytics Realtime Dashboard](https://console.firebase.google.com/project/selahwordapp/analytics/realtime)**:
   - See how many people are listening right this minute, where they are geographically, and what screens they are viewing.
2. 📊 **[Firebase Analytics Overview](https://console.firebase.google.com/project/selahwordapp/analytics/overview)**:
   - 30-day trends on daily active listeners, average session duration, and retention.
3. 🌐 **[Google Analytics 4 Portal](https://analytics.google.com/)**:
   - Deep dive into Web vs Android traffic, browser versions, and referral sources.
4. 💌 **[Private Feedback Hub](https://github.com/njwandroid/selahfeedback/issues)**:
   - Read direct notes, drawn screenshots, and prayer reflections submitted by users.
5. 🚀 **[Firebase Hosting Dashboard](https://console.firebase.google.com/project/selahwordapp/hosting/sites/selahword)**:
   - Inspect active preview channels and live deployments.

---

## 🔗 Related Pages
- [Product & Ministry Home](Product-and-Ministry-Home)
- [User Feedback & Private Prayer Triage](User-Feedback-and-Private-Triage)
- [Review Guide for Tomorrow Night](Review-Guide-for-Tomorrow-Night)
- [Engineering Telemetry Architecture](Firebase-Analytics-and-Telemetry) (Technical details for developers)
