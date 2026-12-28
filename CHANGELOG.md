# Changelog

## v1.0.0 — December 28, 2026

First desktop release of **Yukti AI** — a calm, local-first Socratic DSA mentor.

### Highlights
- **Two dedicated, locked thread modes:** Pick **Mentor** (Socratic guidance with pre-display anti-leak protection) or **Teach** (step-by-step walkthroughs, dry runs, code, and understanding checks) when starting each new thread.
- **Automatic invisible memory:** Every thread saves safely to local SQLite (`mentor.db`). Background reconciliation builds structured attempt snapshots, mistake fingerprints, and spaced-repetition schedules with zero manual session-closing prompts.
- **Personal Progress Dashboard:** Synthesized coach overview, 30d/90d practice heatmap, hint-dependency chart, topic mastery bars, mistake breakdown, due-for-review queue, unfinished check-ins shown immediately on Home & Dashboard, and editable problem directory.
- **Desktop app polish:**
  - Dynamic theme-aware app logo (browser favicon & live macOS Dock icon update automatically when switching themes or Dark/Light mode)
  - Refined warm orange accent (`#E88B32` primary, `#F0A34A` hover) and flush-right native scrollbars
  - Collapsible icon-rail sidebar with `⌘K` / `Ctrl+K` quick search
  - Smart problem-title guard (blocks accidental code pastes and auto-prefills the chat composer once named)
  - `Copy`, `Regenerate`, and `Edit & resend` message actions
  - Fixed-size 5-step onboarding walkthrough (zero resizing/jumping)
  - Auto-detected collapsible code cards for fenced and raw pasted code
- **Pure mentor prompts + local zero-credit guard:** Keeps both system prompts strictly focused on DSA while a fast, typo-tolerant local edge guard blocks off-topic chatter (emails, romance, recipes, essays, etc.) and answers identity questions locally as **bytebymanas** (`<0.5 ms`, `0` API credits).
- **Security hardening:** Host allowlist (anti-DNS-rebinding), Origin validation (anti-CSRF), CSP & security headers, URL validation, secret log redaction, and `0600` local credential permissions.
- **10 themes × Dark & Light modes:** Signature **Claude Obsidian** and **Lime · Graphite · Crème** palettes plus 8 classic accents, all tuned for calm readability and WCAG ≥ 4.5:1 contrast.
- **₹0-forever 3-layer AI Engine:** Free BYOK API (**Groq** default `openai/gpt-oss-120b`, **Google Gemini**, **OpenRouter**, or custom) → optional manual remote GPU → **Local Ollama** offline fallback.

### Release assets
- **macOS (Apple Silicon `arm64`):** `Yukti-AI-1.0.0-mac-arm64.dmg`
- **Checksums:** `SHA256SUMS.txt`
- **Windows (`x64`):** Build notes in [`DOWNLOAD.md`](DOWNLOAD.md)
