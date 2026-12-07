# Voice Orb: Your OpenClaw Agent as a Desktop JARVIS

Talk to the OpenClaw agent you already use, out loud, from anywhere on your Windows PC. A small orb floats over your screen and shows when the agent is listening, thinking or speaking; the agent keeps its own memory, personality, skills and channels.

## Pain Point

Your OpenClaw agent knows you and can act on your PC, but you only reach it by typing in a chat app. Asking it to open an app, pause the music or look at an error on screen means switching windows, typing and switching back. Most voice assistants that fix this replace your agent with a new chatbot that knows nothing about you.

## What It Does

- **Wake word and voice**: say "Hey Jarvis" (or your agent's own name), talk, and cut it off mid-sentence with "stop". Speech-to-text and the voice run locally (faster-whisper + Kokoro); ElevenLabs is optional.
- **Uses your agent, not a copy**: it talks to the gateway's OpenAI-compatible endpoint, so answers come from your agent with its memory and tools. If your agent is called Friday, the orb shows an F and wakes up to "Hey Friday".
- **PC control by voice**: open/close apps, music and volume, find files, play YouTube, clipboard, dictation, PC health.
- **"Look at my screen"**: a screenshot goes to your agent only when you ask; the orb flashes every time.
- **Modes**: one phrase sets up the PC ("work mode" opens your editor, closes Discord, starts a playlist). The agent builds each mode with you by asking questions.
- **Speaks first**: warns you when RAM, a disk or the battery is in trouble, and welcomes you back after you've been away.
- **Panel**: a local web panel with chat, modes, and token usage, automations, sessions and logs read from the OpenClaw gateway.

## Prompts

Install it by sending your agent:

```text
Install For Real J.A.R.V.I.S. for me: https://github.com/Spadachino20/for-real-jarvis — follow AGENT_SETUP.md.
```

Then, out loud:

```text
Hey Jarvis, open Spotify and play something to focus.
Hey Jarvis, look at my screen: what does this error mean?
Hey Jarvis, create a work mode.
Hey Jarvis, remind me in 10 minutes to drink water.
Hey Jarvis, where were we?
```

## Skills Needed

The installer copies four skills into your agent's workspace:

- `jarvis-pc`: PC control (apps, music, files, screen, clipboard)
- `jarvis-modes`: creates and runs modes
- `jarvis-personalize`: interviews you and saves what it learns, only with your yes
- `jarvis-reminders`: reminders spoken by the orb and sent to your chat channel

Requirements: Windows 10/11, Python 3.12 (the installer offers it), a microphone, and the gateway's chat completions endpoint enabled (`gateway.http.endpoints.chatCompletions.enabled: true`).

## Related Links

- [For Real J.A.R.V.I.S. on GitHub](https://github.com/Spadachino20/for-real-jarvis)
- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
