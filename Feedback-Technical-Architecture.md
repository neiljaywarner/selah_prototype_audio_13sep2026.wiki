# Feedback Technical Architecture & Pipelines

> **Target Audience**: Core Engineers & System Administrators  
> **Related Non-Technical Guide**: [User Feedback & Private Prayer Triage](User-Feedback-and-Private-Triage)

---

## 🛠️ Architecture & Data Flow

```mermaid
graph TD
    A[Client UI EmojiFeedbackDialog] -->|User Tap / BetterFeedback| B(FeedbackService Dart)
    B -->|Firestore REST POST| C[(Cloud Firestore user_feedback)]
    B -->|Doorbell.io REST POST| D[Doorbell.io Webhook / Email]
    B -->|GitHub REST API POST| E[Private GitHub Hub njwandroid/selahfeedback]
    F[Firebase Remote Config] -->|github_feedback_token| B
```

---

## 🔒 Security & Dynamic Token Management

1. **Zero Hardcoded Secrets**:
   - The GitHub Personal Access Token is stored in **Firebase Remote Config** under `github_feedback_token`.
   - On app startup, `RemoteConfigService` fetches and activates configuration dynamically.
   - The token resides in volatile memory and encrypted SharedPreferences cache — never in git history or publicly inspectable bundles.

2. **GitHub Issues Endpoint**:
   - **URL**: `POST https://api.github.com/repos/njwandroid/selahfeedback/issues`
   - **Headers**:
     - `Authorization: Bearer <github_feedback_token>`
     - `Accept: application/vnd.github.v3+json`
     - `User-Agent: Selah-Scripture-Audio-Meditation/0.3.1`

3. **Firestore Collections**:
   - Document collection: `projects/selahwordapp/databases/(default)/documents/user_feedback`
   - Fields: `rating`, `emoji`, `face`, `message`, `email`, `nps`, `platform`, `appVersion`, `deviceModel`, `createdAt`.

---

## 🧪 Unit & Integration Testing

The pipeline is verified by [test/unit/github_feedback_test.dart](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/blob/main/test/unit/github_feedback_test.dart) covering:
- Mock adapter request payload validation (`title`, `body`, `labels`).
- Authorization header assertion.
- BetterFeedback screenshot metadata attachment.
