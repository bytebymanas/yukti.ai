<div align="center">

<br />

<img src="assets/yukti-mark.svg" alt="Yukti AI Logo" width="76" height="76" />

# Yukti AI

### **Stop memorizing solutions. Think clearly. Solve deliberately.**

*A calm, local-first Socratic DSA mentor for macOS & Windows that refuses to spoil the answer and remembers how you learn.*

<br />

[![Website](https://img.shields.io/badge/website-yuktiai.bytebymanas.me-E88B32?style=flat-square&logo=safari&logoColor=white)](https://yuktiai.bytebymanas.me)
[![Latest Release](https://img.shields.io/github/v/release/bytebymanas/yukti.ai?style=flat-square&color=E88B32&label=release)](https://github.com/bytebymanas/yukti.ai/releases/latest)
[![Platform](https://img.shields.io/badge/platform-macOS%20(arm64)%20%7C%20Windows%20(x64)-181816?style=flat-square)](DOWNLOAD.md)
[![Price](https://img.shields.io/badge/price-%E2%82%B90%20Forever-181816?style=flat-square)](SETUP.md)
[![License](https://img.shields.io/badge/license-Free%20End--User-181816?style=flat-square)](LICENSE)

<br />

[**🌐 Official Website**](https://yuktiai.bytebymanas.me) &nbsp;·&nbsp; [**⬇ Download macOS (.dmg)**](https://github.com/bytebymanas/yukti.ai/releases/latest/download/Yukti-AI-1.0.0-mac-arm64.dmg) &nbsp;·&nbsp; [**🪟 Windows (Coming Soon)**](DOWNLOAD.md#windows-64-bit--windows-10--11) &nbsp;·&nbsp; [**⚡ 3-Engine Setup**](SETUP.md) &nbsp;·&nbsp; [**📖 Install Guide**](DOWNLOAD.md)

<br />

<img src="assets/yukti-workspace.png" alt="Yukti AI — Claude Obsidian Dark Workspace" width="100%" />

</div>

---

> **About this repository:** This is the official public hub for **Yukti AI** — hosting documentation, setup guides, installation instructions, and official desktop releases. Source code is maintained privately by **bytebymanas**.

## Why Yukti AI?

Regular AI chatbots happily dump the full solution the moment you paste your code — killing the struggle that actually builds intuition. **Yukti AI** is designed like a sharp, calm personal mentor for coding interviews and Data Structures & Algorithms:

| Regular AI Chatbot | **Yukti AI** |
| :--- | :--- |
| Pastes the full working answer immediately | **Asks one sharp question** at a time — blocks code spoilers before they render |
| Mixes multiple problems into one messy chat | **One thread = one problem attempt** — zero context pollution |
| Forgets you the moment you close the tab | **Quietly remembers** your past attempts, mistake habits & review dates |
| Requires paid subscriptions or accounts | **₹0 forever, no sign-up** — Free API, Offline Ollama, or Kaggle GPU |
| Sends history to the cloud | **100% local-first** — your threads & progress stay on your own computer |

---

## Inside the App

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/yukti-launcher.png" alt="Yukti AI Problem Launcher — Paper Light" />
      <br /><sub><b>Paper Light · Problem Launcher</b> — Start any problem with Mentor or Teach locked in</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/app-light-home.png" alt="Yukti AI Paper Light Home" />
      <br /><sub><b>Paper Light · Workspace</b> — Calm cream editorial palette built for long sessions</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/app-appearance.png" alt="Yukti AI — 10 Themes in Dark and Light" />
      <br /><sub><b>10 Curated Themes</b> — Dark & Light modes, matched live to your app logo & Dock icon</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/app-settings-engine.png" alt="Yukti AI — 3-Layer AI Engine Settings" />
      <br /><sub><b>Tucked-Away Setup</b> — All engine settings live quietly inside Settings, never in your chat</sub>
    </td>
  </tr>
</table>

---

## Key Features

- **Two Dedicated, Locked Thread Modes** — choose before every problem:
  - **Mentor *(default)*:** You do the solving. Short 2–4 sentence nudges, single biggest bug called out, failing tiny inputs to trace, and hard spoiler blocking.
  - **Teach:** Clear step-by-step walkthroughs, dry runs with real values, clean code in your language, complexity analysis, and understanding checks.
- **Invisible Long-Term Memory** — close the laptop anytime. Yukti tracks attempts, recurring mistake patterns (`off_by_one`, `overflow`, `base_case`, etc.), topic mastery, and spaced-repetition revision dates automatically.
- **Personal Progress Dashboard** — coach overview memo, 30d/90d practice heatmap, hint-dependency chart, topic mastery bars, mistake breakdown, unfinished threads, and searchable problem directory.
- **Smart Local Guard** — keeps chats focused on DSA and responds locally with zero wasted tokens on unrelated chatter or identity prompts.
- **Desktop Craft** — collapsible icon-rail sidebar, `⌘K` / `Ctrl+K` quick search, dynamic theme-aware Dock & tab icon, native macOS `.dmg` installer with license prompt & drag-to-Applications UI, and copy/regenerate/edit message actions.

---

## 3-Layer AI Engine (₹0 Forever)

Connect any layer in [**SETUP.md**](SETUP.md) and switch anytime inside **Settings → AI Engine**:

| Layer | Options | Speed | Offline? |
| :--- | :--- | :---: | :---: |
| **1. Free Cloud API** *(Recommended)* | **Groq** (`openai/gpt-oss-120b`), **Google Gemini** (`gemini-2.5-flash`), **OpenRouter** (`:free`), Custom | ~0.5–1.5s | No |
| **2. Local Ollama** | `qwen2.5-coder:3b` (8 GB RAM) · `qwen2.5:7b` (16 GB+ RAM) | ~2–6s | **Yes** |
| **3. Manual Kaggle / Colab GPU** | Self-hosted `Qwen 2.5 32B AWQ` via ngrok `/v1` tunnel | ~1–3s | No |

---

## Quick Start (Under 2 Minutes)

1. **Download Yukti AI** — grab the latest installer from [**Releases**](https://github.com/bytebymanas/yukti.ai/releases/latest) (or visit [**yuktiai.bytebymanas.me**](https://yuktiai.bytebymanas.me)).
2. **Install** — open the `.dmg`, click **Agree**, and drag **Yukti AI** into **Applications**. See [**DOWNLOAD.md**](DOWNLOAD.md) for the one-time *Open Anyway* / Windows *Run anyway* steps.
3. **Connect a free AI engine** — follow [**SETUP.md**](SETUP.md) (Groq takes ~20 seconds, zero credit card).
4. **Open your first thread** — enter a problem (e.g., `LC 50` or `Two Sum`), pick **Mentor** or **Teach**, and start thinking.

---

## Documentation

| Guide | What you'll find |
| :--- | :--- |
| [**SETUP.md**](SETUP.md) | Complete step-by-step setup for **Free API** (Groq, Gemini, OpenRouter), **Local Ollama**, and **Kaggle / Colab GPU** |
| [**DOWNLOAD.md**](DOWNLOAD.md) | Direct downloads, native installer steps, Gatekeeper / SmartScreen notes, checksums & uninstall |
| [**PRIVACY.md**](PRIVACY.md) | Local-first data guarantee, zero telemetry, backup export & history reset |
| [**CHANGELOG.md**](CHANGELOG.md) | Release history and what's new in each version |
| [**LICENSE**](LICENSE) | Free end-user license terms |

---

## Frequently Asked Questions

<details>
<summary><b>Is Yukti AI really free? Do I need to create an account?</b></summary>
<br />
Yes — ₹0 forever, with zero accounts or subscriptions. Bring a free API key from Groq, Google Gemini, or OpenRouter (takes ~20 seconds), or run offline with Ollama.
</details>

<details>
<summary><b>Where is my practice history saved?</b></summary>
<br />
Strictly on your own computer (`~/Library/Application Support/Yukti AI/` on macOS, `%APPDATA%\Yukti AI\` on Windows). Updating the app never wipes your history.
</details>

<details>
<summary><b>When is the Windows installer coming?</b></summary>
<br />
The Windows `x64` Inno Setup installer (with native license wizard and Start Menu/Desktop shortcuts) is being packaged next and will land right beside the macOS `.dmg` in <a href="https://github.com/bytebymanas/yukti.ai/releases/latest">Releases</a>.
</details>

---

## Feedback & Support

Found a bug or have a feature idea? Open an issue on [**GitHub Issues**](https://github.com/bytebymanas/yukti.ai/issues) with your OS, app version, and a short screenshot *(never paste an API key into an issue)*.

<div align="center">

<br />

<sub>Built with care by <a href="https://bytebymanas.me"><b>bytebymanas</b></a> · <a href="https://yuktiai.bytebymanas.me">yuktiai.bytebymanas.me</a> · Think clearly. Solve deliberately.</sub>

</div>
