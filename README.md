# TTS Player

A single-file, browser-based text-to-speech player built on the ElevenLabs API. Paste text, hit Play, and the audio streams in while each word highlights as it's spoken. Click any word to jump the audio to that point.

## Why this exists

I built this to complement Claude Code and other terminal and agent workflows. When an agent produces walls of output, long plans, and detailed explanations, reading all of it gets exhausting fast. This lets me paste that text in and listen to it while following along, with each word highlighting as it's spoken, so I can read and listen at the same time or just listen and skim. The "Clean line breaks" button exists for exactly this case: terminal output arrives hard-wrapped, and that button rejoins it into clean paragraphs first. It has been genuinely helpful for getting through long output without the eye strain.

## Quick start

1. Open `tts-player.html` in a browser.
2. Click the "API Key" button in the top right and paste your ElevenLabs key (see below).
3. Paste or type text into the box and click Play.

## Getting an ElevenLabs API key

1. Go to [elevenlabs.io](https://elevenlabs.io) and sign in (or create a free account).
2. Click your profile icon in the bottom left, then "API Keys" (also reachable at [elevenlabs.io/app/settings/api-keys](https://elevenlabs.io/app/settings/api-keys)).
3. Create a new key and copy it. It starts with `sk_`.
4. Paste it into the API Key panel in the player and click Save.

The key is stored in this browser's localStorage only and is sent only to `api.elevenlabs.io`. The free tier includes a monthly character allowance, which is enough to try it out.

## Features

- Progressive streaming so playback starts before the whole clip is generated.
- Word-level highlighting synced to the audio via ElevenLabs timestamps.
- Click any word to seek to it.
- Drag to select words and highlight them (persists per-text). Right-click a highlight to copy, adjust, or remove it.
- Voice, model, stability, similarity, and style controls. Voices load from your account once a key is saved.
- Speed control (client-side playback rate) with 1x to 1.75x presets.
- "Clean line breaks" button to rejoin terminal-wrapped text into clean paragraphs.
- Download the generated audio as an MP3.
- Keyboard shortcuts: Space to play/pause, arrow keys to skip 10 seconds, Command+arrow keys to adjust speed.
- Text and settings persist in localStorage between sessions.

## Notes

- Single request is capped around 5,000 characters (the player warns past ~4,500). Longer text may fail.
- Requires a browser with MediaSource Extensions and MP3 support (any modern desktop browser).
- No build step or server. It's one self-contained HTML file.
