# 💌 User Feedback & Private Prayer Triage

> **Target Audience**: Ministry Partners, Reviewers, Prayer Leads  
> **Related Engineering Guide**: [Feedback Technical Architecture](Feedback-Technical-Architecture)  
> **Private Triage Repository**: [njwandroid/selahfeedback](https://github.com/njwandroid/selahfeedback)  

Welcome to the community guide on how feedback, prayer requests, and user suggestions work in **Selah Scripture Audio Meditation**!

---

## 🕊️ Why Privacy Matters to Our Ministry

When people listen to Scripture, they often share deeply personal reflections, struggles, or prayer requests. 

We believe that **a user's personal prayer or reflection should never be posted to a public website or open-source bug tracker**.

To protect our users and make them feel safe:
1. **Confidential Inboxes**: All reflections, bug reports, and notes sent from within the app are delivered straight to a private, secure inbox managed directly by Neil and trusted prayer partners.
2. **Honoring Every Voice**: Whether someone is praising God for peace during a hard day or pointing out an audio glitch, every note is read with care and gratitude.

---

## 🎭 The 3-Face Experience: How It Works

When a user taps **Feedback & Reflection** in the app menu, they see three gentle faces:

```text
              "How do you like Selah?"
             /           |            \
       😊 Loving it!    😐 It is okay   😞 Needs work
      (Great Praise)   (Help us grow)   (Let us help)
```

### 1. 😊 Loving it!
- **When to choose**: The user feels blessed, peaceful, and encouraged by the app.
- **What happens**: We thank them and invite them to share a positive rating in the app store to help more people discover Selah.

### 2. 😐 It is okay
- **When to choose**: The app works, but the user has an idea to make it better (e.g. *"Could you add Psalm 91?"* or *"Can the voice be slightly louder?"*).
- **What happens**: The user is given a private note box to share their thought. It goes directly to our team so we can prioritize their passage request.

### 3. 😞 Needs work
- **When to choose**: Something felt frustrating, an audio stream stuttered, or a button was hard to tap.
- **What happens**: The user is offered an empathetic apology and invited to tell us what went wrong so we can fix it immediately.

---

## 🎨 Drawing on the Screen ("Draw on Screenshot & Send")

Sometimes it is hard to explain an issue with words. 

Users can tap **"Draw on Screenshot & Send"**:
1. The app captures the current screen.
2. The user can use their finger to draw an arrow, circle a button, or highlight a word.
3. They tap send, and the annotated picture is delivered securely to our private review hub with high-resolution screenshot attachments.

---

## 📋 What Collaborators & Reviewers Need to Know

If you are helping Neil review user submissions in [njwandroid/selahfeedback/issues](https://github.com/njwandroid/selahfeedback/issues):

| Label | Meaning | Action to Take |
| :--- | :--- | :--- |
| `prayer-request` 🙏 | Personal prayer request or meditation thought | Take a quiet moment to pray for them, then close or mark `prayed-for`. |
| `passage-request` 📖 | Request for a specific passage (e.g. Psalm 91, John 14) | Note the passage so Neil can prepare narrator audio timestamps. |
| `bug` 🐛 | Audio stutter, clipping, or visual glitch | Inspect device context and notify engineering. |
| `praise` 💛 | Heartfelt encouragement or praise | Share with the team for thanksgiving! |
| `automated_testing` ⚙️ | Automated test run | Internal QA run, safe to ignore or archive. |
| `archive` 🗄️ | Resolved or historical item | Archived for records. |

---

## 🔗 Related Guides
- [Soft Launch Readiness & Release Checklist](Soft-Launch-Readiness-and-Checklist)
- [Feedback Technical Architecture](Feedback-Technical-Architecture)
- [Review Guide for Tomorrow Night](Review-Guide-for-Tomorrow-Night)
- [Product & Ministry Home](Product-and-Ministry-Home)
