# AI Engine Setup Guide (Free · ₹0 Forever)

Yukti AI connects through a **3-layer OpenAI-compatible engine**, so you can practice Data Structures & Algorithms completely free — in the cloud, offline on your laptop, or on your own Kaggle/Colab GPU.

| Engine Option | Speed | Setup Time | Works Offline? | Best For |
| :--- | :---: | :---: | :---: | :--- |
| **1. Free Cloud API** *(Groq / Gemini / OpenRouter)* | **~0.5–1.5s** | **20 sec** | No | **Daily practice (Recommended)** |
| **2. Local Ollama** | ~2–6s | 3 min | **Yes (100%)** | Travel, flights, zero-internet privacy |
| **3. Manual Kaggle / Colab GPU** | ~1–3s | ~10 min boot | No | Running large open `Qwen 2.5 32B` models yourself |

You can configure or switch engines anytime inside Yukti under **Settings → AI Engine**.

---

## Option 1 — Free Cloud API *(Recommended · 20 Seconds)*

No credit card, no subscriptions, zero laptop heat or fan noise.

### A. Groq *(Fastest · Default)*
1. Go to [**console.groq.com/keys**](https://console.groq.com/keys) and sign in with Google or GitHub.
2. Click **Create API Key**, name it `Yukti`, and copy the key (starts with `gsk_...`).
3. Open Yukti → **Onboarding Step 4** *(or **Settings → AI Engine**)*:
   - **Provider:** `Groq (Free · Ultra-Fast)`
   - **API Key:** paste your `gsk_...` key
   - **Model:** `openai/gpt-oss-120b` *(default — fast, sharp Socratic hints)*
4. Click **Save & continue** (or **Save engine settings**).

### B. Google Gemini *(Free Tier)*
1. Open [**aistudio.google.com/apikey**](https://aistudio.google.com/apikey).
2. Click **Create API key** and copy it.
3. In Yukti (**Settings → AI Engine**):
   - **Provider:** `Google Gemini (Free)`
   - **API Key:** paste your Gemini key
   - **Model:** `gemini-2.5-flash`
4. Save and click **Test connection**.

### C. OpenRouter *(Many `:free` Open Models)*
1. Open [**openrouter.ai/settings/keys**](https://openrouter.ai/settings/keys) and create a free API key.
2. In Yukti (**Settings → AI Engine**):
   - **Provider:** `OpenRouter (Free Models)`
   - **API Key:** paste your key
   - **Model:** `meta-llama/llama-3.3-70b-instruct:free`
   - Click **Refresh** next to **Model** anytime to browse live available `:free` models.
3. Save and test.

### D. Custom OpenAI-Compatible Endpoint
Select **Custom OpenAI-Compatible** and enter any `/v1` base URL, model ID, and API key (supports LM Studio, vLLM, Fireworks, Together, DeepSeek, etc.).

> **Security note:** Your API key is stored locally on your machine with strict user-only permissions (`chmod 0600` on macOS). It is never uploaded to us or echoed back in the UI.

---

## Option 2 — Offline Local Ollama *(100% Private · Zero Internet)*

Run an AI mentor entirely on your own CPU/GPU — works on flights, poor Wi-Fi, or as an automatic fallback when your API hits a rate limit.

### Step 1 — Install Ollama
Download and install Ollama from [**ollama.com/download**](https://ollama.com/download) (macOS or Windows).

### Step 2 — Pull a Model That Matches Your RAM
Open Terminal (macOS) or PowerShell (Windows) and run **one** command:

| Your Laptop RAM | Command | Size | Notes |
| :--- | :--- | :---: | :--- |
| **8 GB RAM** | `ollama pull qwen2.5-coder:3b` | ~2.0 GB | Fast & lightweight |
| **16 GB+ RAM** | `ollama pull qwen2.5:7b` | ~4.7 GB | Stronger Socratic reasoning *(avoid `-Coder` variants if you have 16 GB)* |

### Step 3 — Set Explicit Context Window *(Important!)*
By default, Ollama silently shrinks context windows to `2048–4096` tokens, which cuts off long code drafts and problem history. Always start Ollama with **`OLLAMA_CONTEXT_LENGTH=8192`**:

- **macOS / Linux:**
  ```bash
  OLLAMA_CONTEXT_LENGTH=8192 ollama serve
  ```
- **Windows (PowerShell):**
  ```powershell
  $env:OLLAMA_CONTEXT_LENGTH="8192"
  ollama serve
  ```
  *(Tip on Windows: add `OLLAMA_CONTEXT_LENGTH` = `8192` under System Environment Variables so it persists across reboots.)*

### Step 4 — Connect in Yukti
1. Open **Settings → AI Engine → 2. Local Ollama fallback**.
2. Keep base URL as `http://localhost:11434/v1`.
3. Click **Scan** → pick your installed model → **Save**.

---

## Option 3 — Free Kaggle / Colab GPU *(Optional · Manual Tunnel)*

Use this if you want to run a dedicated **`Qwen 2.5 32B Instruct AWQ`** model on Kaggle's free weekly GPU quota (`T4 × 2`, 32 GB total VRAM).

> **Honest note:** Kaggle cold boots take ~8–12 minutes per session (downloading model shards + starting vLLM), and you must keep the notebook running while studying. For everyday DSA practice, **Option 1 (Groq)** is much faster and easier.

### Step 1 — Get a Free ngrok Authtoken
1. Sign up free at [**dashboard.ngrok.com**](https://dashboard.ngrok.com) (no card required).
2. Copy your **Authtoken** from **Your Authtoken**.

### Step 2 — Configure Kaggle Notebook
1. Create a new notebook at [**kaggle.com/code**](https://www.kaggle.com/code).
2. In the right **Session Options** panel:
   - **Accelerator:** **`GPU T4 x2`** *(recommended — 32 GB VRAM for 32B)* or single `T4`
   - **Internet:** **`On`** *(requires phone verification on Kaggle once)*
3. Open **Add-ons → Secrets**:
   - Click **Add a new secret**
   - **Label:** `NGROK_AUTHTOKEN`
   - **Value:** paste your ngrok authtoken
   - **IMPORTANT:** Check the **notebook access toggle ON** next to `NGROK_AUTHTOKEN` (otherwise Kaggle blocks the cell from reading it!).

### Step 3 — Run the vLLM Worker Cell
Paste this into a single notebook cell and run it:

```python
import os, secrets, subprocess, sys, time, urllib.request

subprocess.check_call([sys.executable, "-m", "pip", "install", "-q", "--no-input", "vllm", "pyngrok"])

import torch
from pyngrok import ngrok

# Read NGROK_AUTHTOKEN from Kaggle Secrets, Colab Secrets, or env var
NGROK_AUTHTOKEN = os.environ.get("NGROK_AUTHTOKEN", "").strip()
if not NGROK_AUTHTOKEN:
    try:
        from kaggle_secrets import UserSecretsClient
        NGROK_AUTHTOKEN = UserSecretsClient().get_secret("NGROK_AUTHTOKEN").strip()
    except Exception:
        pass
if not NGROK_AUTHTOKEN:
    try:
        from google.colab import userdata
        NGROK_AUTHTOKEN = userdata.get("NGROK_AUTHTOKEN").strip()
    except Exception:
        pass
if not NGROK_AUTHTOKEN:
    raise RuntimeError("Attach NGROK_AUTHTOKEN in Add-ons -> Secrets and enable notebook access.")

gpu_count = torch.cuda.device_count()
vram_gb = torch.cuda.get_device_properties(0).total_memory / (1024**3) if gpu_count else 0
print(f"Detected {gpu_count} GPU(s), {vram_gb:.1f} GB VRAM/GPU")

if gpu_count >= 2:
    MODEL, MAX_LEN = "Qwen/Qwen2.5-32B-Instruct-AWQ", "8192"
    extra = ["--tensor-parallel-size", "2", "--quantization", "awq"]
elif vram_gb >= 22:
    MODEL, MAX_LEN = "Qwen/Qwen2.5-14B-Instruct-AWQ", "16384"
    extra = ["--quantization", "awq"]
else:
    MODEL, MAX_LEN = "Qwen/Qwen2.5-7B-Instruct-AWQ", "16384"
    extra = ["--quantization", "awq"]

PORT = 8000
TOKEN = secrets.token_urlsafe(24)

cmd = [
    sys.executable, "-m", "vllm.entrypoints.openai.api_server",
    "--model", MODEL, "--host", "127.0.0.1", "--port", str(PORT),
    "--max-model-len", MAX_LEN, "--gpu-memory-utilization", "0.90",
    "--dtype", "half", "--enforce-eager", "--api-key", TOKEN,
] + extra

proc = subprocess.Popen(cmd)
for _ in range(420):
    if proc.poll() is not None:
        raise RuntimeError(f"vLLM exited early (code {proc.returncode})")
    try:
        req = urllib.request.Request(f"http://127.0.0.1:{PORT}/v1/models", headers={"Authorization": f"Bearer {TOKEN}"})
        if urllib.request.urlopen(req, timeout=2).status == 200:
            break
    except Exception:
        time.sleep(2)
else:
    raise RuntimeError("vLLM startup timed out.")

ngrok.set_auth_token(NGROK_AUTHTOKEN)
tunnel = ngrok.connect(addr=PORT, proto="http")
print("\n=== PASTE INTO YUKTI -> SETTINGS -> MANUAL GPU ===")
print(f"Base URL : {tunnel.public_url}/v1")
print(f"API Key  : {TOKEN}")
print(f"Model    : {MODEL}")
print("===================================================\n")

try:
    proc.wait()
finally:
    ngrok.kill()
```

### Step 4 — Connect Inside Yukti
1. Wait until the cell prints `=== PASTE INTO YUKTI ===`.
2. Open **Yukti → Settings → AI Engine → 3. Manual Kaggle / Colab GPU → Configure**.
3. Paste the **Base URL** (must end with `/v1`), **API Key / Bearer Token**, and **Model**.
4. Click **Save** → **Test connection**.

> *(On Google Colab, the exact same cell works — just add `NGROK_AUTHTOKEN` in the key icon **Secrets** sidebar and select **T4 / L4 / A100** GPU.)*

---

## Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **"No AI engine reachable"** | Check your key has no leading/trailing spaces, verify internet access, or start Ollama on `http://localhost:11434`. |
| **HTTP 404 / "Model not found"** | Free providers occasionally retire older model IDs. Click **Refresh** next to **Model** in **Settings → AI Engine** and pick an active chat model. |
| **Rate limit / quota reached** | Switch temporarily to **Google Gemini**, **OpenRouter**, or offline **Local Ollama** — your threads and notes are untouched. |
| **Kaggle secret error (`UserSecretsClient`)** | In **Add-ons → Secrets**, make sure the checkbox/toggle beside `NGROK_AUTHTOKEN` is switched **ON** for the notebook. |
| **Local Ollama forgets earlier messages** | Quit any background Ollama app and relaunch with `OLLAMA_CONTEXT_LENGTH=8192 ollama serve`. |

Still stuck? Open an issue on [**GitHub Issues**](https://github.com/bytebymanas/yukti.ai/issues) *(never paste your API key into an issue!)*.
