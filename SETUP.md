# Free AI Setup Guide (₹0 Forever)

Yukti AI uses a **3-layer OpenAI-compatible engine** so you never have to pay for a subscription:

1. **Free API Key (Primary · Recommended)** — Instant replies (~0.3–1s), zero laptop heat.
2. **Local Ollama (Offline Fallback)** — 100% private & offline on your laptop.
3. **Manual Remote GPU (Optional)** — Connect your own running Kaggle/Colab vLLM tunnel.

You can switch anytime in **Settings → AI Engine**.

---

## Option 1 — Groq (Recommended · Free & Ultra-Fast)

1. Go to [**console.groq.com/keys**](https://console.groq.com/keys) and sign in (no credit card required).
2. Click **Create API Key**, name it `Yukti`, and copy the key (`gsk_...`).
3. In Yukti (**Onboarding Step 4** or **Settings → AI Engine**):
   - Provider: **Groq (Free · Ultra-Fast)**
   - Paste your API key
   - Default model: **`openai/gpt-oss-120b`** (free, fast, crisp Socratic mentoring)
4. Click **Save & continue** (or **Save engine settings**).

---

## Option 2 — Google Gemini (Free Tier)

1. Open [**aistudio.google.com/apikey**](https://aistudio.google.com/apikey).
2. Click **Create API key** and copy it.
3. In Yukti:
   - Provider: **Google Gemini (Free)**
   - Paste your API key
   - Default model: **`gemini-2.5-flash`**
4. Save and check status.

---

## Option 3 — OpenRouter (Many `:free` Open Models)

1. Open [**openrouter.ai/settings/keys**](https://openrouter.ai/settings/keys) and create a key.
2. In Yukti:
   - Provider: **OpenRouter (Free Models)**
   - Paste your API key
   - Default model: **`meta-llama/llama-3.3-70b-instruct:free`**
   - Click **Refresh** next to Model anytime to browse live available models.

---

## Option 4 — Local Ollama (100% Offline)

1. Install Ollama from [**ollama.com/download**](https://ollama.com/download).
2. Pull a model suited to your laptop's RAM:
   - **8 GB RAM:** `ollama pull qwen2.5-coder:3b`
   - **16 GB+ RAM:** `ollama pull qwen2.5:7b`
3. **Important — prevent silent prompt truncation:**
   Start Ollama with an explicit context window before using Yukti:

   - **macOS / Linux:**
     ```bash
     OLLAMA_CONTEXT_LENGTH=8192 ollama serve
     ```
   - **Windows (PowerShell):**
     ```powershell
     $env:OLLAMA_CONTEXT_LENGTH="8192"
     ollama serve
     ```
4. In Yukti (**Settings → AI Engine → 2. Local Ollama fallback**):
   - Click **Scan** to pick your installed model and save.

---

## Option 5 — Optional Manual Kaggle / Colab GPU

If you run your own OpenAI-compatible vLLM server on Kaggle or Colab, open **Settings → AI Engine → 3. Manual Kaggle / Colab GPU → Configure**, paste your tunnel URL (ending in `/v1`), bearer token, and model name, then save.

---

## Troubleshooting

- **"No AI engine reachable":** Double-check your API key has no leading/trailing spaces, or confirm Ollama is running on `http://localhost:11434`.
- **Model retired / HTTP 404:** Providers occasionally retire old model names. Open **Settings → AI Engine**, click **Refresh** next to Model, and select an active chat model.
- **API quota / rate limit:** Switch temporarily to Gemini, OpenRouter, or your offline Local Ollama fallback — your threads and notes are unaffected.
