# Privacy Policy

**Last updated:** December 28, 2026

Yukti AI is designed to be **single-user and local-first**. There are no user accounts, no cloud sync servers run by Yukti, no ads, and no telemetry.

## 1. What stays on your computer
All of your learning data is stored locally in an SQLite database (`mentor.db`) inside your OS user-data directory:
- **macOS:** `~/Library/Application Support/Yukti AI/`
- **Windows:** `%APPDATA%\Yukti AI\`

This includes problem titles, optional pasted statements, chat transcripts, deduplicated code snippets, attempt notes, mistake tags, and dashboard metrics.

## 2. How your API key is stored
If you connect a free BYOK API key (Groq, Google Gemini, OpenRouter, or custom OpenAI-compatible endpoint):
- It is saved locally in `.yukti_api.json` inside the same user-data directory with restricted owner-only permissions (`0600` on macOS/Linux).
- It is **never** sent back to the UI after saving, **never** included in JSON exports, and **never** transmitted to any developer server.

## 3. What leaves your device
The only external network requests Yukti makes are:
1. **Your chosen AI provider** — when you send a chat message, regenerate a reply, check model availability, or when background notes summarize a completed attempt. Review the privacy policy of whichever provider you configure (Groq, Google, OpenRouter, or your own remote GPU). If you use **Local Ollama**, zero chat data leaves your machine.
2. **External links you explicitly click** (such as provider key pages or these GitHub docs).

## 4. Export & deletion
- **Export:** Go to **Settings → Data → Export JSON** to download your study history anytime (keys are excluded).
- **Clear history:** Go to **Settings → Data → Clear history** to erase all threads, notes, and metrics while keeping your engine setup.
- **Full removal:** Delete the OS user-data folder listed above.
