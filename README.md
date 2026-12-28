<div align="center">

<a href="https://yuktiai.bytebymanas.me">
  <img src="assets/hero-banner.svg" alt="Yukti AI — Stop memorizing solutions. Think clearly. Solve deliberately." width="100%" />
</a>

<br /><br />

[![Website](https://img.shields.io/badge/website-yuktiai.bytebymanas.me-E88B32?style=for-the-badge&logo=safari&logoColor=16130f)](https://yuktiai.bytebymanas.me)
[![Release](https://img.shields.io/github/v/release/bytebymanas/yukti.ai?style=for-the-badge&color=E88B32&labelColor=181816&label=release)](https://github.com/bytebymanas/yukti.ai/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/bytebymanas/yukti.ai/total?style=for-the-badge&color=1F1E1B&labelColor=181816&logo=github&logoColor=E88B32)](https://github.com/bytebymanas/yukti.ai/releases/latest)
[![Stars](https://img.shields.io/github/stars/bytebymanas/yukti.ai?style=for-the-badge&color=1F1E1B&labelColor=181816&logo=starship&logoColor=F0A34A)](https://github.com/bytebymanas/yukti.ai/stargazers)

[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20(21%20MB)-181816?style=flat-square&logo=apple&logoColor=F1EEE8)](https://github.com/bytebymanas/yukti.ai/releases/latest/download/Yukti-AI-1.0.0-mac-arm64.dmg)
[![Windows](https://img.shields.io/badge/Windows-64--bit%20(21%20MB)-181816?style=flat-square&logo=windows&logoColor=E88B32)](https://github.com/bytebymanas/yukti.ai/releases/latest/download/Yukti-AI-Setup-1.0.0-win64.exe)
[![Cost](https://img.shields.io/badge/Cost-%E2%82%B90%20Forever-181816?style=flat-square)](SETUP.md)
[![Last Updated](https://img.shields.io/github/last-commit/bytebymanas/yukti.ai?style=flat-square&color=E88B32&labelColor=181816&label=updated)](CHANGELOG.md)
[![License](https://img.shields.io/badge/License-Free%20End--User-181816?style=flat-square)](LICENSE)

<br />

<a href="https://github.com/bytebymanas/yukti.ai/releases/latest/download/Yukti-AI-1.0.0-mac-arm64.dmg"><img src="https://img.shields.io/badge/Download_for_macOS-21_MB-E88B32?style=for-the-badge&logo=apple&logoColor=16130F" alt="Download for macOS" /></a>&nbsp;&nbsp;<a href="https://github.com/bytebymanas/yukti.ai/releases/latest/download/Yukti-AI-Setup-1.0.0-win64.exe"><img src="https://img.shields.io/badge/Download_for_Windows-21_MB-E88B32?style=for-the-badge&logo=windows&logoColor=16130F" alt="Download for Windows" /></a>&nbsp;&nbsp;<a href="SETUP.md"><img src="https://img.shields.io/badge/3--Engine_Setup-Guide-1F1E1B?style=for-the-badge" alt="3-Engine Setup Guide" /></a>&nbsp;&nbsp;<a href="DOWNLOAD.md"><img src="https://img.shields.io/badge/Install_Help-Docs-1F1E1B?style=for-the-badge" alt="Install Help" /></a>&nbsp;&nbsp;<a href="PRIVACY.md"><img src="https://img.shields.io/badge/Privacy-Local--First-1F1E1B?style=for-the-badge" alt="Privacy" /></a>

<br />

<img src="assets/yukti-workspace.png" alt="Yukti AI — Claude Obsidian Dark Workspace" width="100%" />

</div>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

> **Official public hub** for **Yukti AI** — hosting documentation, setup guides, screenshots, and desktop release binaries. Source code is maintained privately by [**bytebymanas**](https://bytebymanas.me).

## Two Modes. Locked Per Thread.

Choose how you want to practice **before** opening any problem — so guidance never contradicts itself:

<p align="center">
  <img src="assets/modes-compare.svg" alt="Mentor Thread vs Teach Thread" width="100%" />
</p>

## Why Not a Regular AI Chat?

| Regular AI Chatbot | **Yukti AI** |
| :--- | :--- |
| Pastes the full working answer immediately | **Asks one sharp question** at a time — blocks code spoilers before they render |
| Mixes multiple problems into one messy chat | **One thread = one problem attempt** — zero context pollution |
| Forgets you the moment you close the tab | **Quietly remembers** your past attempts, mistake habits & review dates |
| Requires paid subscriptions or accounts | **₹0 forever, no sign-up** — Free API, Offline Ollama, or Kaggle GPU |
| Sends history to the cloud | **100% local-first** — your threads & progress stay on your own computer |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## Inside the App

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/yukti-launcher.png" alt="Yukti AI Problem Launcher — Paper Light" />
      <br /><sub><b>Paper Light · Problem Launcher</b> — Start any problem with Mentor or Teach locked in</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/app-light-home.png" alt="Yukti AI Paper Light Workspace" />
      <br /><sub><b>Paper Light · Workspace</b> — Calm cream editorial palette built for long sessions</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/app-appearance.png" alt="Yukti AI — 10 Themes in Dark and Light" />
      <br /><sub><b>10 Curated Themes</b> — Dark &amp; Light modes, matched live to your Dock &amp; tab icon</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/app-settings-engine.png" alt="Yukti AI — 3-Layer AI Engine Settings" />
      <br /><sub><b>Tucked-Away Setup</b> — All engine settings live quietly inside Settings, never in chat</sub>
    </td>
  </tr>
</table>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## How Yukti Runs (₹0 Forever)

<p align="center">
  <img src="assets/architecture-flow.svg" alt="3-Layer Free AI Inference Flow and Local Edge Guard" width="100%" />
</p>

| Layer | Options | Speed | Offline? | Guide |
| :--- | :--- | :---: | :---: | :--- |
| **1. Free Cloud API** *(Recommended)* | **Groq** (`openai/gpt-oss-120b`), **Google Gemini** (`gemini-2.5-flash`), **OpenRouter** (`:free`), Custom | ~0.5–1.5s | No | [**SETUP.md →**](SETUP.md#option-1--free-cloud-api-recommended--20-seconds) |
| **2. Local Ollama** | `qwen2.5-coder:3b` (8 GB RAM) · `qwen2.5:7b` (16 GB+ RAM) | ~2–6s | **Yes** | [**SETUP.md →**](SETUP.md#option-2--offline-local-ollama-100-private--zero-internet) |
| **3. Manual Kaggle / Colab GPU** | Self-hosted `Qwen 2.5 32B AWQ` via ngrok `/v1` tunnel | ~1–3s | No | [**SETUP.md →**](SETUP.md#option-3--free-kaggle--colab-gpu-optional--manual-tunnel) |

---

## Quick Start (Under 2 Minutes)

1. **Download Yukti AI** — grab `Yukti-AI-1.0.0-mac-arm64.dmg` from [**Releases**](https://github.com/bytebymanas/yukti.ai/releases/latest) or [**yuktiai.bytebymanas.me**](https://yuktiai.bytebymanas.me).
2. **Install** — open the `.dmg`, click **Agree** on the license prompt, and drag **Yukti AI** into **Applications** (see [**DOWNLOAD.md**](DOWNLOAD.md) for the one-time *Open Anyway* step).
3. **Connect a free AI engine** — follow [**SETUP.md**](SETUP.md) (Groq takes ~20 seconds, zero credit card).
4. **Open your first thread** — enter a problem (e.g., `LC 50` or `Two Sum`), pick **Mentor** or **Teach**, and start thinking.

---

## Guides & FAQ

| Document | What's inside |
| :--- | :--- |
| [**SETUP.md**](SETUP.md) | Complete step-by-step setup for **Free API**, **Offline Local Ollama**, and **Kaggle / Colab GPU** |
| [**DOWNLOAD.md**](DOWNLOAD.md) | Direct downloads, native installer steps, first-launch prompts, checksums & uninstall |
| [**PRIVACY.md**](PRIVACY.md) | Local-first data guarantee, zero telemetry, backup export & history reset |
| [**CHANGELOG.md**](CHANGELOG.md) | Release history and updates |
| [**LICENSE**](LICENSE) | Free end-user license terms |

<details>
<summary><b>Is Yukti AI really free? Do I need an account?</b></summary>
<br />
Yes — ₹0 forever, zero accounts, zero subscriptions. Connect a free Groq, Gemini, or OpenRouter key in 20 seconds, or run offline with Ollama.
</details>

<details>
<summary><b>Where is my practice history saved?</b></summary>
<br />
Strictly on your own computer (<code>~/Library/Application Support/Yukti AI/</code> on macOS, <code>%APPDATA%\Yukti AI\</code> on Windows). Updating the app never wipes your history.
</details>

<details>
<summary><b>Is the Windows installer available now?</b></summary>
<br />
Yes! Both <code>Yukti-AI-1.0.0-mac-arm64.dmg</code> (21 MB) and <code>Yukti-AI-Setup-1.0.0-win64.exe</code> (21 MB, native license wizard + Start Menu/Desktop shortcuts) are live side-by-side in <a href="https://github.com/bytebymanas/yukti.ai/releases/latest">Releases</a>.
</details>

---

<div align="center">

<sub>Found a bug or have an idea? Open a ticket on <a href="https://github.com/bytebymanas/yukti.ai/issues"><b>GitHub Issues</b></a> <i>(never paste an API key)</i>.</sub>
<br />
<sub>Built with care by <a href="https://bytebymanas.me"><b>bytebymanas</b></a> · <a href="https://yuktiai.bytebymanas.me">yuktiai.bytebymanas.me</a> · Think clearly. Solve deliberately.</sub>

</div>
