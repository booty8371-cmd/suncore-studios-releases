# Suncore Studios

**A private AI notebook for Windows that runs entirely on your own PC.** Chat, talk out loud, let an agent work on your files and make pictures, all without an account, a subscription or your conversations leaving your computer.

### [⬇ Download the latest version](../../releases/latest/download/SuncoreStudiosSetup.exe)

Run `SuncoreStudiosSetup.exe` and it sets everything up for you. See [all releases](../../releases) for what changed in each version.

---

## What it can do

| | |
|---|---|
| **Chat** | Ask anything, write, brainstorm or code. Attach photos, PDFs, Word and text files and ask about them. Dictate instead of typing. |
| **Talk** | A hands-free voice conversation. Tap the circle and speak; it answers out loud in a natural voice (Bella or Michael). You can drop files into Talk and ask about them too. |
| **Web search** | When a question needs current facts, it searches the web, reads the top pages and answers from them. |
| **Agent** | Point it at a project folder and describe a task. It reads and edits files, runs commands and can search the web while it works. |
| **Pictures** | Say "draw a fox in the snow" or turn on **draw**. Pictures are made on your graphics card. |
| **Ask your folder** | Connect a folder of notes or documents and ask questions about them in Chat or Talk. |
| **Memory** | It remembers things you tell it, like your dog's name, across chats. You can see and delete everything it remembers. |
| **Projects** | Group chats into projects, each with its own instructions and reference files. |
| **Compare** | Ask two AI models the same question side by side. |
| **Reminders and timers** | "Remind me in 20 minutes to check the oven" or "set a timer for 10 minutes", typed or spoken. |
| **Quick launcher** | A keyboard shortcut (shown in instructions) opens a small window for a quick question from anywhere in Windows. |
| **Model menu** | Shows which AI models fit your graphics card, downloads new ones with one click and lets you delete ones you no longer need. |
| **Night ink theme** | A dark theme alongside the light paper one. |

## Requirements

- Windows 10 or 11, 64-bit
- An internet connection for setup and downloads
- Disk space: about 15 GB to start, plus 6.7 GB the first time you make a picture
- A graphics card is strongly recommended. NVIDIA, AMD and Intel cards all work. It runs without one, just slowly.

Setup picks an AI model that fits your graphics card:

| Graphics card memory | Starting model |
|---|---|
| Less than 8 GB | Gemma 4 E4B |
| 8 GB | Qwen 3.5 9B |
| 12 GB | Gemma 4 12B |
| 16 GB | gpt-oss 20B |
| 20 GB | Gemma 4 26B |
| 32 GB | Qwen 3.6 35B |
| 48 GB or more | Qwen3-Next 80B |

You can switch models any time from the model menu.

## Installing

1. Download `SuncoreStudiosSetup.exe` from the [latest release](../../releases/latest).
2. Run it. If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**. This appears because the installer isn't code-signed.
3. Setup installs [Ollama](https://ollama.com) (the engine that runs the AI models) if you don't have it, downloads a model for your graphics card and opens Suncore Studios. The first setup downloads several GB, so it can take a while.

Suncore Studios is installed for your Windows account only and appears in the Start menu.

## Updates

Suncore Studios checks this page when it opens. When a new version is out, a note appears with an **update now** button. Click it, and Suncore downloads the update, restarts and keeps all your chats and settings. You can also check yourself from **instructions → check for updates**.

Most updates are around 140 MB. The large voice, dictation and picture tools are downloaded again only when they change.

## Privacy

- Your chats, memories, projects and files stay on your PC. The AI models run locally.
- No account, sign-in or tracking.
- The internet is used only to download the app, models and updates, and for web searches. Search words go to DuckDuckGo, Bing or Wikipedia. You can turn automatic web search off in Chat.

## Questions

**Is it free?** Yes.

**Does it work offline?** Yes, once it's installed and has a model. Web search and downloads need the internet.

**Where are my chats saved?** On your PC, inside Suncore Studios. Use **save & restore** in the sidebar to back them up or move them to another PC.

**How do I uninstall it?** Close Suncore Studios, then delete the folders `%LOCALAPPDATA%\Programs\Suncore Studios` and `%LOCALAPPDATA%\Suncore Studios`, and its Start menu shortcut. Ollama and its models are uninstalled separately from Windows Settings → Apps.

---

Suncore Studios is built on open-source projects including [Ollama](https://ollama.com), [Cline](https://github.com/cline/cline), [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp), [whisper.cpp](https://github.com/ggml-org/whisper.cpp) and [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M). Their licenses are included in the app's `licenses` folder.