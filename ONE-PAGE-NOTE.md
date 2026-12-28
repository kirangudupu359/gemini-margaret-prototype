# Talking with Margaret — one-page note

**Gudupu Hema Durga Kiran · BTech CSE (AI/ML), 2025 fresher · GEMINI Education assignment**

## What I built

A single web page (`index.html`, no server, no API key) where a care student
speaks with Margaret, a fictional 82-year-old resident with mild memory loss
who does not want a shower. The student can talk using the microphone or
type; Margaret answers aloud and in text. She remembers the student's name
and topics mentioned earlier, reacts differently to rushed versus patient
language, steps out of character if the student sounds genuinely distressed,
and gives feedback on communication, consent and dignity at the end.

## Design choices

- **Browser speech APIs** (Web Speech API) for voice in and out, with typing
  as a fallback. This keeps the prototype free, private and easy to run —
  important for a classroom tool. No real student or resident data is used
  or stored; everything stays in the page.
- **Simple, explainable rules instead of a black-box model.** Word lists
  detect rushed/forceful phrases ("hurry", "you must", "no choice") and
  patient/respectful phrases ("take your time", "would you like…?", "your
  choice"). A trainer can read the code and see exactly why Margaret reacted
  as she did — useful when teaching.
- **Memory as a small notebook:** the student's name and topics (tea, cold,
  privacy) are saved and mentioned back, while Margaret also forgets and
  repeats herself a little, to feel like mild memory loss without mocking it.
- **Trust that moves both ways:** patience raises trust until Margaret agrees
  (warm room, towel for privacy, her choice of timing); rushing lowers it and
  she refuses. Consent is never forced — not agreeing is a valid outcome.
- **Safety first:** distress phrases trigger a trainer voice that pauses the
  exercise and directs the student to their trainer, with no judgement.
- **Feedback from behaviour, not opinion:** scores count introductions,
  permission-asking, choice-offering and dignity words, minus rushed moments.

## Limitations (honest)

- Rule-based replies can sound repetitive and can miss sarcasm, accents,
  quiet speech, or feelings expressed in unusual words. It is a practice
  aid, not a real person and not an assessment of record.
- Voice input works best in Chrome and needs microphone permission and
  usually an internet connection for recognition; quality varies by accent.
- Margaret's voice is a generic browser voice, not an elderly person's voice.
- Distress detection only catches phrases it knows; a trainer must still
  supervise. Feedback scores are simple counts, so they can be "gamed" by
  repeating polite phrases.
- I am a fresher; I used AI assistant help as the brief allows, and I have no
  professional AI-agent experience yet.

## Cost per session

**₹0 per session.** Speech recognition and synthesis are the browser's own
free features; there is no paid API, server or licence. The only cost is the
student's device and internet connection. (If a paid voice/avatar service
were added later, cost would be per minute of speech and would need checking
against learning benefit before spending.)

## Next steps

1. Test with trainers and a few students; tune Margaret's words and the
   rushed/patient lists from real (consented, anonymised) practice sessions.
2. Add more scenarios (meals, medication, going for a walk) using the same
   engine, and a trainer dashboard showing feedback trends.
3. Improve naturalness with a proper language model behind guardrails, while
   keeping the distress step-out and consent rules hard-coded for safety.
4. Add accessibility: larger text, captions always on, keyboard-only use,
   and more languages/accents.
