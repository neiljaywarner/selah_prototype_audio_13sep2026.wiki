# Personas: Mary Memorizer & Mike Meditator

> *"I have hidden your word in my heart, that I might not sin against you."* — Psalm 119:11
> *"Be still, and know that I am God."* — Psalm 46:10

**Repo:** `neiljaywarner/selah_prototype_audio_13sep2026` · **Module:** `lib/src/features/meditation` (the chapter player, settings sheet, and passage catalog)

> **Status:** These are **best guesses** based on early beta feedback, not validated research. One early tester told us she mainly wants Selah for **memorizing Scripture**, and that the current UX configuration isn't set up for that. Issue [#287](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/287) tracks asking more testers whether they came to meditate or memorize.

---

## 1. The Core Insight

Selah today is built around **Mike Meditator**: a calm chapter/passage player with curated passages, a "Loop N of M" repetition chip, and a quiet breath gap between repeats. That is a good home for dwelling on Scripture.

**Mary Memorizer** wants something different: to *retain the exact words*. In a meditation-first layout she has to:

- Start from a passage/chapter flow instead of "my verse to learn today".
- Hunt for loop, repeat, and gap controls that were tuned for reflection, not recall.
- Read the full text on screen, with no way to hide words and test herself.
- Pass through prompts and chrome that interrupt a short, focused drill.

At the same time, fixing this by adding drills, scores, streaks, and masking everywhere would **ruin Mike's calm**. Scores and progress counters turn rest into a task.

**The guess:** keep one app and one player, and add a single lightweight **Focus Mode** setting — **Memorize-first** or **Meditate-first** — that changes the *defaults* and the *entry point* for both audio and non-audio use. Nothing is removed for either persona; each one just lands where they want to be.

---

## 2. Persona Profiles

| | 🧠 **Mary Memorizer** | 🌿 **Mike Meditator** |
|---|---|---|
| **Goal** | Learn and retain exact wording of specific verses and short passages | Dwell on Scripture calmly; rest, pray, reflect |
| **Typical session** | 5–15 min, often daily, same verse(s) repeated many times | 5–30 min, one passage or chapter, few interactions |
| **Unit of work** | One verse or a small chunk (2–3 verses), then stack verses | A passage or whole chapter, played through |
| **Wants repetition?** | Yes — many loops, with a pause to recite from memory | Sometimes — gentle loops, with a pause to breathe and pray |
| **Wants the text visible?** | Sometimes hidden on purpose (masking, first letters) | Yes — clean, readable, uninterrupted |
| **Audio vs silent** | Both: listen-and-repeat, or silent visual recall (church, bedtime, commute) | Both: eyes-closed listening, or quiet reading |
| **Friction today** | Too many taps to reach a drill; chapter-flow defaults; no recall tools | Would be hurt by scores, streaks, prompts, and busy controls |
| **Success looks like** | "I can say this verse from memory without looking." | "I felt still and close to God; nothing distracted me." |

---

## 3. Audio UX

### Comparison

| Aspect | 🧠 Memorize-first audio | 🌿 Meditate-first audio |
|---|---|---|
| **Default scope** | Current verse (or selected chunk) | Whole passage / chapter |
| **Looping** | Verse/chunk loop, default e.g. 7x or ∞ | Play through once; optional gentle loop (1x/3x) |
| **Pause between repeats** | **Recall pause**: long enough to recite the verse aloud or silently (≈ length of the verse, adjustable 1.0x / 1.5x / 2.0x) | **Breath gap**: short, calm (≈ 3–7 s) |
| **Controls** | Big **Repeat**, **Previous verse**, **Next verse**, **Replay chunk** within thumb reach | Minimal: play/pause, next; controls fade when idle |
| **On-screen text** | Optional: show → partial → first letters, synced to loops | Full text, optional gentle karaoke highlight |
| **Progress cues** | Small repetition counter ("Loop 3 of 7") | No counters needed; subtle status only |
| **Voice** | **Narrator-first** | **Narrator-first** |
| **TTS** | **Never auto-starts.** TTS only if the user explicitly chooses it | **Never auto-starts.** TTS only if the user explicitly chooses it |

### Memorize-first audio flow (guess)

1. Open Selah → lands on **Memorize** with the last verse being learned (or "My verses").
2. Tap the verse → narrator reads **that verse**; it loops.
3. After each reading, a **recall pause** gives Mary time to say it from memory; a soft cue marks the pause.
4. **Repeat** replays immediately; **Next verse** moves on; **Stack** plays verses 1..N together (cumulative review).
5. Optional: hide some words on screen while listening, so listening becomes recall.

### Meditate-first audio flow (guess)

1. Open Selah → lands on the current calm passage player (today's experience).
2. Tap play → narrator reads the passage/chapter straight through, unhurried.
3. Optional breath gap between repeats; controls fade away.
4. No scores, no recall prompts, no masking.

---

## 4. Non-Audio (Visual / Text) UX

### Comparison

| Aspect | 🧠 Memorize-first non-audio | 🌿 Meditate-first non-audio |
|---|---|---|
| **Entry** | Direct **Memorize** entry: opens the verse in recall view, no audio required | Opens the passage in clean reading view |
| **Text display** | Full text → **progressive word masking** → **first-letter prompts** → reference only | Full text, always visible |
| **Interaction** | **Tap-to-reveal** a hidden word; "I got it" / "Try again" to step difficulty | Scroll / swipe to next passage; optional tap for verse numbers |
| **Review** | Small **review queue** ("My verses"): new, learning, known | Saved passages ("My passages") for revisiting |
| **Typography** | Large, clear, verse-by-verse; reference always shown | Calm typography, generous line height, minimal chrome |
| **Reflection** | Optional short note | Optional reflection / prayer note |
| **Sound** | Silent by default; audio is opt-in | Silent by default; audio is opt-in |

### Memorize-first non-audio flow (guess)

1. Tap **Memorize** → today's verse, full text, reference on top.
2. Tap **Practice** → some words fade (e.g. ~30%). Recite, then **tap to reveal** any word.
3. Next round → more words hidden → **first letters only** → **reference only**.
4. Mark **Known** or **Keep practicing**; the verse goes into the review queue for tomorrow.

### Meditate-first non-audio flow (guess)

1. Open a passage → clean reading view, no controls over the text.
2. Read slowly; swipe to the next passage if desired.
3. Optional: jot a reflection. Nothing asks Mike to test himself.

---

## 5. Simple MVP: "Memorize-first" vs "Meditate-first" Focus Mode

**One persisted setting + one quick switcher.** No second app, no new navigation overhaul.

### The setting

- `FocusMode { meditateFirst, memorizeFirst }`, stored with `shared_preferences` (already a dependency).
- **Default: Meditate-first**, so current users and Mike see no change.
- Shown in the Settings sheet ("Meditation Settings") as a two-option choice: **🌿 Meditate first** / **🧠 Memorize first**.
- **Quick switcher:** a small pill in the player header (e.g. "🌿 Meditate ▾" / "🧠 Memorize ▾") to flip modes in one tap.

### What the mode changes (MVP scope)

| | Meditate-first (default) | Memorize-first |
|---|---|---|
| Landing | Current passage player | Verse-level view of the current/last verse |
| Audio loop scope | Passage / chapter | Current verse |
| Default repeats | 1x (play through) | 7x |
| Gap between repeats | Breath gap (current default) | Recall pause (longer, ≈ verse length) |
| Text | Full text | Starts full; **Practice** steps masking → first letters |
| Counters / prompts | Hidden | Small loop counter, Repeat / Next verse |
| Voice | Narrator-first, no auto-TTS | Narrator-first, no auto-TTS |

### Out of scope for the MVP

- Speech verification / AI recitation checks (see [#81](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/81)).
- Spaced-repetition scheduling beyond a simple "My verses" list.
- Streaks, scores, leaderboards.
- Prayer Mode (see the Mode Triad epic [#190](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/190)).

### How we'll know the guesses were right

- Ask testers the [#287](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/287) question: meditate or memorize, audio or silent.
- Watch whether Memorize-first users switch modes, use masking, and return to the same verse.
- Ask Mary-type testers: "Could you practice a verse within two taps of opening Selah?"

---

## Related issues

- [#287 — Ask early users whether they came to Meditate or Memorize](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/287)
- [#190 — Mode Triad epic (Prayer, Meditation, Memorization)](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/190)
- [#81 — Audio memorization mode with recitation pauses](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/81)
- [#82 — Dedicated scripture meditation module](https://github.com/neiljaywarner/selah_prototype_audio_13sep2026/issues/82)
