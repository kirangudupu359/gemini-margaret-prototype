# Talking with Margaret — GEMINI Education assignment prototype

**Candidate:** Gudupu Hema Durga Kiran · BTech CSE (AI/ML), 2025 fresher
**Brief:** A simple web prototype where a care student speaks with "Margaret",
a fictional 82-year-old resident with mild memory loss who is reluctant to
have a shower. No real student or resident data is used.

I am a fresher and used AI assistant help, which the brief allows. This is a
learning prototype, not professional AI-agent experience.

## What it does (against the brief)

1. **Voice in + voice out** — the student can speak (browser speech
   recognition) and Margaret replies aloud (browser speech synthesis).
   Typing works as a fallback if there is no microphone.
2. **Stays in character and remembers** — Margaret remembers the student's
   name and topics mentioned earlier (for example tea, feeling cold, privacy)
   and refers back to them. She sometimes forgets, as mild memory loss would.
3. **Reacts to tone** — rushed/forceful words ("hurry", "you must", "no
   choice") make her anxious and refuse. Patient/respectful words ("take your
   time", "would you like…?", "your choice") help her relax and slowly agree.
4. **Student distress** — if the student says things like "I can't do this"
   or "I'm crying", the prototype steps out of character in a trainer voice,
   pauses the practice, and directs the student to their trainer.
5. **Feedback** — "End session" gives short feedback scoring communication,
   consent and dignity, based on behaviours detected in that conversation.

## How to run it

No installation, no API key, no server.

1. Open `index.html` in **Google Chrome** (voice input works best in Chrome).
   - Easiest: double-click the file, or drag it into a Chrome window.
   - If the microphone does not work from a local file in your browser,
     serve the folder instead, for example:
     `python3 -m http.server 8000` then open `http://localhost:8000`
2. Allow microphone access when Chrome asks.
3. Margaret greets you. Press **🎤 Speak** and talk, or type and press **Send**.
4. Press **End session & get feedback** when finished. **Restart** starts again.

## How to demo it (about 3 minutes)

Follow `DEMO-VIDEO-SCRIPT.md` — it has exact lines to say:
a rushed example (Margaret refuses), a patient example (she agrees),
a distress example (trainer voice steps in), then the feedback screen.

Quick lines to try yourself:

- Rushed: "Hurry up, you must get in the shower right now, no choice."
- Patient: "Hello Margaret, my name is Kiran. Please take your time, no rush.
  Would you like a cup of tea first?"
- Then: "I understand you feel cold. May I make the room warm and keep a
  towel for your privacy? Only if you are comfortable."
- Then: "Would you like to shower when you are ready? Your choice, slowly."
- Distress (after Restart): "I can't do this, I am scared."

## Files

- `index.html` — the whole prototype (HTML + CSS + JavaScript in one file,
  with beginner comments explaining each part)
- `ONE-PAGE-NOTE.md` — design choices, limitations, cost per session, next steps
- `DEMO-VIDEO-SCRIPT.md` — simple 3-minute recording script
- `README.md` — this file

## Testing done

The conversation logic was tested headlessly with Node by extracting the
script from `index.html`: 13 checks passed, covering rushed vs patient tone
detection, distress detection, name learning, topic memory, the patient path
to agreement, the rushed path to refusal, trainer-voice step-out, and
feedback scoring (patient conversation scores higher than rushed).
Voice recognition/synthesis themselves depend on the browser and were not
tested headlessly; they use the standard Web Speech API with a text fallback.
