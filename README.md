# DIABLO 🔥
### A Hybrid AI Desktop Assistant (Online + Offline Mode)

![Status](https://img.shields.io/badge/status-stable-green)
![License](https://img.shields.io/badge/license-MIT-blue)
![Python](https://img.shields.io/badge/python-3.10+-blue)

DIABLO is a powerful, privacy-focused desktop assistant that combines **cloud intelligence** (Groq) with **local offline capabilities** (Ollama). It features native tool execution, vision analysis, and a sleek dark-themed UI.

---

## 🚀 Features

- ✅ **Hybrid Engine**: Seamlessly switches between Cloud (Groq) and Local (Ollama) models.
- ✅ **Offline Mode**: Works without internet using local LLMs.
- ✅ **Vision Support**: Analyze screenshots with `/see` command (Cloud).
- ✅ **Code Execution**: Safe Python sandbox with `>>` command.
- ✅ **System Control**: Execute shell commands with `>` command.
- ✅ **File Context**: Attach files for AI analysis.
- ✅ **Hotkeys**: Global hotkeys for instant access (`Alt+D`).
- ✅ **Dark UI**: Developer-focused interface with syntax highlighting.

---

## 🚀 Installation and Setup

### Requirements

Before installing DIABLO, make sure you have:

- Python 3.10 or newer.
- Git.
- Windows, macOS or Linux with a supported PyQt6 environment.
- An internet connection for Groq cloud functionality.
- Ollama installed if you want local model support.

The documented setup below uses Windows PowerShell.

### 1. Clone the repository

```powershell
git clone https://github.com/coder1397924/Diablo.git

cd Diablo
```

### 2. Create a virtual environment

```powershell
python -m venv diablo_env
```

Activate it:

```powershell
.\diablo_env\Scripts\Activate.ps1
```

If PowerShell blocks activation, use a process-scoped execution policy:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate the environment again.

### 3. Install dependencies

```powershell
python -m pip install --upgrade pip

pip install -r requirements.txt
```

### 4. Configure environment variables

Copy the example configuration:

```powershell
Copy-Item .env.example .env
```

Open `.env` and configure your API key and model IDs.

Example:

```env
# GROQ CLOUD
GROQ_API_KEY=your_groq_api_key_here
GROQ_FAST_MODEL=openai/gpt-oss-120b
GROQ_VISION_MODEL=qwen/qwen3.8-27b

# OLLAMA LOCAL ENGINE
OLLAMA_DEFAULT_MODEL=llama3.2:3b
OLLAMA_BASE_URL=http://localhost:11434/api/chat

# RUNTIME
FORCE_OFFLINE=false
REQUEST_TIMEOUT=60

# HOTKEYS
HOTKEY_REVEAL=alt+d
HOTKEY_TERMINATE=win+esc
```

Never upload your real `.env` file or API key to GitHub.

### 5. Run DIABLO

```powershell
python main.py
```

If the setup is successful, the DIABLO HUD should appear on your desktop.

---

## 🔑 Getting a Groq API Key

DIABLO uses Groq for cloud-based text and vision inference.

1. Visit the [Groq Console](https://console.groq.com/).
2. Create an account or sign in.
3. Open the API Keys section.
4. Create a new API key.
5. Copy the key and place it in your local `.env` file.

```env
GROQ_API_KEY=your_actual_api_key
```

Keep your key private. Never commit it to a public repository or share it in screenshots.

Official documentation:
- [Groq Quickstart](https://console.groq.com/docs/quickstart)
- [Groq API documentation](https://console.groq.com/docs/api-reference)

---

## 🤖 Model Configuration and Updates

DIABLO keeps text and vision model configurations separate.

| Variable | Purpose | Default |
|---|---|---|
| `GROQ_FAST_MODEL` | Normal online chat | `openai/gpt-oss-120b` |
| `GROQ_VISION_MODEL` | Screenshot/image analysis | `qwen/qwen3.8-27b` |
| `OLLAMA_DEFAULT_MODEL` | Local model | `llama3.2:3b` |

### How to check available Groq models

AI model availability changes over time. A model that works today may be deprecated or removed later.

Before changing a model ID:

1. Visit the [official Groq Supported Models page](https://console.groq.com/docs/models).
2. Check the exact model ID.
3. Check whether it is a production or preview model.
4. Check its supported modalities and capabilities.
5. Review the [Groq Model Deprecation page](https://console.groq.com/docs/deprecations).
6. Verify that your account can access the model.

You can also retrieve the models exposed to your API key programmatically.

With DIABLO's virtual environment activated, run:

```powershell
python -c "import os; from groq import Groq; c=Groq(api_key=os.environ['GROQ_API_KEY']); print('\n'.join(m.id for m in c.models.list().data))"
```

This lists the model IDs returned by Groq for your API key.

**Important:** A model appearing in the model list does not guarantee that it supports every feature. Check the model's modality requirements and test an actual request before switching DIABLO to it.

When changing a model, update the relevant variable in `.env` rather than hardcoding model IDs into the engine.

---

## 🏠 Local AI Setup with Ollama

DIABLO can use Ollama for local inference and fallback when cloud requests fail.

### 1. Install Ollama

Download it from:

https://ollama.com/

### 2. Download a local model

```powershell
ollama pull llama3.2:3b
```

### 3. Start Ollama

```powershell
ollama serve
```

### Usage Commands
```bash
Command	  Description	    Example
hello	  Standard chat	    hello
>	      Shell command	    >dir
>>	      Python code	    >>print(2+2)
/see	  Vision analysis	/see what's on my screen
attach	  File context	    Click 📎 button
'''
-Hotkeys
1. Alt + D: Show/Hide Diablo HUD
2. Win + Esc: Shutdown Diablo
3. Esc: Hide HUD (when focused)

### 🛠️ Building from Source

To create a standalone executable:
```bash
pip install pyinstaller
pyinstaller --clean --noconfirm --onefile --windowed --name Diablo --collect-all PyQt6 main.py
```
The executable will be in dist/Diablo.exe.

### 📁 Project Structure
```bash
diablo/
├── core/           # Engine, Memory, DMM, Config
├── interface/      # GUI, Styles
├── services/       # Tools, Vision, File Manager
├── main.py         # Entry Point
├── requirements.txt
└── README.md
```

### ⚠️ Important Notes
- API Keys: Never commit your .env file to GitHub.
- Ollama: Required for offline mode. Must be running locally.
- Permissions: Run as Administrator if hotkeys fail on Windows.

### Contributing
Contributions are welcome! Please open an issue or submit a pull request.

### Developed by Alok