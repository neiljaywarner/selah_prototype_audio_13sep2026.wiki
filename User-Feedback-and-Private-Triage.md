# User Feedback & Private Triage Hub

> **Private Repository**: [njwandroid/selahfeedback](https://github.com/njwandroid/selahfeedback)  
> **Target Audience**: Core Team, QA Testers, and Non-Technical Collaborators

---

## 🕊️ Overview & Privacy Baseline

Selah's feedback pipeline balances continuous user feedback with strict confidentiality:
1. **Confidential Prayer Requests**: When meditators share deep personal prayers or spiritual reflections, they are never exposed in public repositories.
2. **Pre-Triage Hub**: Feedback routes to the private triage repository at `https://github.com/njwandroid/selahfeedback/issues`.
3. **No Plaintext Tokens in Code**: GitHub access tokens are dynamically injected via **Firebase Remote Config** (`github_feedback_token`) or build-time `--dart-define`, guaranteeing zero secrets in git history.

---

## 🎭 3-Face Feedback Funnel

```text
               [ How do you like Selah? ]
               /           |            \
              /            |             \
        😊 Happy      😐 Neutral       😞 Sad
       (Promoter)      (Passive)     (Detractor)
           │               │              │
           ▼               ▼              ▼
     Rating 4–5 Stars  Private Funnel  Private Funnel
     Encourage Praise    "What could   "What went wrong
     & Public Sharing?   we improve?"   or felt broken?"
           │               │              │
           └───────┬───────┴──────────────┘
                   │
                   ▼
     [ Multi-Channel Submission ]
     ├── 1. Firebase Cloud Firestore (selahwordapp/user_feedback)
     ├── 2. Doorbell.io NPS (0–10 Score & Properties)
     └── 3. Private GitHub Hub (njwandroid/selahfeedback/issues)
```

---

## 🎨 BetterFeedback (Visual Bug Reports)

When users tap **"Draw on Screenshot & Send"**, `BetterFeedback` captures the current screen canvas, allowing users to draw arrows, highlight audio scrub controls, or note text clipping.

Upon submission:
- An issue is automatically created in `https://github.com/njwandroid/selahfeedback/issues`.
- The issue payload contains:
  - User sentiment face (`😊`, `😐`, `😞`) and rating (1–5 stars).
  - Calculated NPS score (0–10).
  - Operating system, device model (e.g. `Pixel 9a`), and app version.
  - Sanitized diagnostic logs and UTC timestamp.
  - Byte size and confirmation of annotated screenshot.

---

## 🔒 Firebase Remote Config Token Injection

To avoid hardcoding GitHub Personal Access Tokens (PATs) in the client app:
1. Store the token in Firebase Remote Config under parameter `github_feedback_token`.
2. App fetches configuration upon launch via `RemoteConfigService`.
3. The token is stored only in transient memory and SharedPreferences cache, keeping the public repo 100% clean of credentials.
