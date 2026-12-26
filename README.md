# DIABLO 2.0 🌌

### A Hybrid AI Desktop Assistant — Cloud Intelligence Meets Local Control

DIABLO is a Python-based desktop AI assistant built with PyQt6. It combines Groq-powered cloud intelligence with local Ollama models, screenshot-based vision, file context, command execution and a customizable floating HUD.

Designed as a developer-focused desktop companion, DIABLO brings AI assistance closer to your everyday workflow.

\<p align="center">
&#x20; \<img src="docs/images/main-interface.png" alt="DIABLO 2.0 main desktop interface" width="850">
\</p>

\<p align="center">
&#x20; \<strong>Online AI · Local AI · Vision · Developer Tools · Desktop HUD\</strong>
\</p>

---

## ✨ Features

- **Hybrid AI Engine:** Uses Groq for online conversations and Ollama for local model inference and fallback.
- **Vision Analysis:** Capture your desktop and ask DIABLO to explain visible code, applications, errors and other screen content.
- **Screenshot Previews:** View captured screenshots directly inside the conversation.
- **Python Execution:** Execute Python snippets using the `>>` command.
- **Shell Execution:** Run terminal commands using the `>` command.
- **File Context:** Attach supported files and ask questions about their contents.
- **Markdown Rendering:** Formatted headings, lists, tables and syntax-highlighted code blocks.
- **Floating HUD:** Draggable and resizable desktop interface.
- **Global Hotkeys:** Quickly reveal, hide or terminate the assistant.
- **Conversation Memory:** Retains a limited conversation history between sessions.

---

## 🖥️ Interface Showcase

### 1. Main Interface

\<p align="center">
&#x20; \<img src="docs/images/main-interface.png" alt="DIABLO main interface showing online Groq status and chat" width="850">
\</p>

The main HUD provides a compact desktop interface for interacting with DIABLO.

It displays:

- Current online/cloud status.
- Active Groq text model.
- Conversation area.
- Message input.
- Voice control interface element.
- Console-copy and Notepad controls.

The floating window can be moved and resized to fit your desktop workflow.

### 2. Vision Analysis

\<p align="center">
&#x20; \<img src="docs/images/vision-analysis.png" alt="DIABLO analyzing a desktop screenshot using vision" width="850">
\</p>

DIABLO can capture your primary desktop and send the screenshot to a Groq vision model.

Example:

```text
/see Explain this open file.
```

You can ask it to:

- Explain visible Python code.
- Identify folders and files in an editor.
- Interpret visible terminal output.
- Describe applications and other screen content.

Captured screenshots are displayed as previews in the conversation alongside the corresponding request.

**Note:** Vision analysis requires internet access, a valid Groq API key and a compatible vision model.

### 3. Response Formatting

\<p align="center">
&#x20; \<img src="docs/images/response-formatting.png" alt="DIABLO rendering a formatted Python versus MicroPython comparison table" width="850">
\</p>

DIABLO supports Markdown-based response formatting, including:

- Headings and paragraphs.
- Ordered and unordered lists.
- Markdown tables.
- Code blocks.
- Python and other language syntax highlighting.

The interface uses a dark theme with custom styling.

### 4. Command Execution

\<p align="center">
&#x20; \<img src="docs/images/command-execution.png" alt="DIABLO executing Python and terminal commands" width="850">
\</p>

DIABLO provides two command execution channels.

| Prefix | Purpose                 | Example              |
| ------ | ----------------------- | -------------------- |
| `>`    | Execute a shell command | `> python --version` |
| `>>`   | Execute Python code     | `>> print(2 + 2)`    |

Examples:

```text
> python --version
> ollama --version
>> print("Hello World")
>> print(sum([10, 20, 30]))
```

The output is displayed directly in the conversation.

**Security note:** These features execute commands and Python code on your local computer. The Python subprocess has a timeout, but it is not a security-isolated sandbox. Only execute code and commands you understand and trust.

### 5. File Context

\<p align="center">
&#x20; \<img src="docs/images/file-context.png" alt="DIABLO reading requirements.txt and explaining its contents" width="850">
\</p>

Attach a supported file using the attachment button and ask DIABLO questions about it.

For example:

```text
Explain this file.
```

DIABLO can use the attached file's contents as additional context when generating its response.

The file manager enforces workspace boundaries and a 500 KB file-size limit for supported text files. Supported file types depend on the file-reading implementation.

---

## 🧠 Architecture

DIABLO uses a modular architecture that separates the desktop interface, AI engine, configuration, memory and system services.

### Project Structure

```text
Diablo/
│
├── core/
│   ├── config.py          # Environment and model configuration
│   ├── engine.py          # Hybrid AI engine and response generation
│   ├── dmm.py             # Decision-making and intent routing
│   ├── memory.py          # Conversation history management
│   ├── parser.py          # Markdown and syntax highlighting
│   └── sandbox.py         # Python and shell execution
│
├── interface/
│   ├── gui.py             # PyQt6 desktop HUD
│   └── styles.py          # UI styling and visual components
│
├── services/
│   ├── vision.py          # Desktop screenshot capture
│   ├── file_manager.py    # File reading and context handling
│   ├── live_tools.py      # Weather and web-search helpers
│   └── system_tools.py    # Application and media controls
│
├── docs/
│   └── images/            # README screenshots
│
├── main.py                # Application entry point
├── requirements.txt       # Python dependencies
├── .env.example           # Environment configuration template
├── .gitignore
└── README.md
```

### Important Modules

| Module                     | Responsibility                                                                  |
| -------------------------- | ------------------------------------------------------------------------------- |
| `main.py`                  | Loads environment configuration and starts the application.                     |
| `core/config.py`           | Stores model IDs, API configuration, hotkeys and runtime settings.              |
| `core/engine.py`           | Handles Groq requests, Ollama fallback, vision requests and response streaming. |
| `core/dmm.py`              | Routes supported intents such as chat, search, weather and system actions.      |
| `core/memory.py`           | Maintains conversation history using a local JSON file.                         |
| `core/parser.py`           | Converts Markdown into HTML and applies syntax highlighting using Pygments.     |
| `core/sandbox.py`          | Runs Python and shell commands in subprocesses.                                 |
| `interface/gui.py`         | Manages the PyQt6 HUD, conversation rendering and background workers.           |
| `interface/styles.py`      | Defines the application's visual theme.                                         |
| `services/vision.py`       | Captures and preprocesses desktop screenshots.                                  |
| `services/file_manager.py` | Reads supported local files within the workspace.                               |
| `services/live_tools.py`   | Provides weather lookup and browser-based web search.                           |
| `services/system_tools.py` | Handles supported application launching and media controls.                     |

---

## ⚙️ Technology Stack

| Technology          | Usage                       |
| ------------------- | --------------------------- |
| Python              | Main programming language   |
| PyQt6               | Desktop graphical interface |
| Groq API            | Cloud AI inference          |
| Ollama              | Local AI inference          |
| OpenAI GPT-OSS 120B | Default cloud text model    |
| Qwen 3.8 27B        | Default cloud vision model  |
| Mistune             | Markdown parsing            |
| Pygments            | Code syntax highlighting    |
| HTTPX               | Asynchronous HTTP requests  |
| Pillow              | Image processing support    |
| PyPDF               | PDF processing support      |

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

| Variable               | Purpose                   | Default               |
| ---------------------- | ------------------------- | --------------------- |
| `GROQ_FAST_MODEL`      | Normal online chat        | `openai/gpt-oss-120b` |
| `GROQ_VISION_MODEL`    | Screenshot/image analysis | `qwen/qwen3.8-27b`    |
| `OLLAMA_DEFAULT_MODEL` | Local model               | `llama3.2:3b`         |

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

[https://ollama.com/](https://ollama.com/)

### 2. Download a local model

```powershell
ollama pull llama3.2:3b
```

### 3. Start Ollama

```powershell
ollama serve
```

Ollama normally exposes its local API at:

```text
http://localhost:11434
```

### 4. Configure DIABLO

In `.env`:

```env
OLLAMA_DEFAULT_MODEL=llama3.2:3b
OLLAMA_BASE_URL=http://localhost:11434/api/chat
```

### 5. Select operating mode

Online/hybrid mode:

```env
FORCE_OFFLINE=false
```

Force local mode:

```env
FORCE_OFFLINE=true
```

**Note:** Local inference requires the Ollama server and configured model to be available on your computer. Vision analysis currently uses the Groq cloud route and requires internet access.

---

## 🎮 How to Use DIABLO

### Normal AI chat

Type your question directly into the input field.

```text
Hello Diablo
```

```text
Explain the difference between Python and MicroPython.
```

### Vision analysis

Use `/see` followed by your question.

```text
/see What is visible on my screen?
```

```text
/see Explain the Python function open in VS Code.
```

DIABLO captures the primary desktop and sends it to the configured vision model.

### Python execution

Use the double-arrow prefix:

```text
>> print("Hello World")
```

```text
>> print(sum([10, 20, 30]))
```

### Shell execution

Use the single-arrow prefix:

```text
> python --version
```

```text
> ollama --version
```

### File context

1. Click the attachment button.
2. Select a supported file.
3. Enter a question about the file.
4. DIABLO uses the file content as context for its response.

### Weather and web search

DIABLO's intent-routing system can recognize supported requests for weather and web search.

Examples:

```text
What is the weather in Delhi?
```

```text
Search for the latest Python release.
```

Weather lookup and web search require internet connectivity.

### Desktop hotkeys

| Shortcut    | Action                      |
| ----------- | --------------------------- |
| `Alt + D`   | Show or hide the DIABLO HUD |
| `Win + Esc` | Shut down DIABLO            |
| `Esc`       | Hide the HUD when focused   |

Hotkey behaviour can depend on operating-system permissions and other applications using the same shortcuts.

---

## 🔐 Security and Privacy

DIABLO interacts with local files, subprocesses and external AI services. Understand the following before using it:

- **API keys:** Keep your `.env` file private. Never commit credentials.
- **Cloud requests:** Text prompts and screenshots sent to Groq are transmitted to an external service.
- **Vision:** Desktop screenshots may contain sensitive information. Review your screen before using `/see`.
- **File access:** The file manager restricts reads to the configured workspace and enforces a 500 KB size ceiling for supported text files.
- **Python execution:** Python snippets execute locally in a subprocess with a timeout. This is not an OS-level security sandbox.
- **Shell execution:** Shell commands can change files and affect your computer. Run only commands you understand.
- **Local mode:** Ollama performs inference locally, but other services that require the internet will not become available offline automatically.

---

## 🛠️ Troubleshooting

### Groq API request fails

Check:

- Your API key is correct.
- Your internet connection is working.
- Your selected model ID is still available.
- Your account has access to the model.
- You have not exceeded the applicable rate limits.

Review the model catalogue and deprecation page before replacing a model.

### Vision returns a model-not-found error

Check the exact value of:

```env
GROQ_VISION_MODEL=qwen/qwen3.8-27b
```

Verify that the model is currently available and supports image input.

### DIABLO switches to Ollama unexpectedly

Check:

```env
FORCE_OFFLINE=false
```

Also confirm that the Groq API key is loaded and that the selected cloud model is accessible.

### Ollama connection fails

Make sure Ollama is installed, running and has the configured model downloaded.

```powershell
ollama list
```

### Application does not start

Activate the correct virtual environment and reinstall dependencies if necessary:

```powershell
pip install -r requirements.txt
```

---

## 🔮 Future Improvements

Potential areas for future development include:

- Improved conversational response formatting.
- Expanded vision capabilities.
- More robust model configuration and availability checks.
- Additional desktop automation tools.
- Further UI and performance improvements.
- Expanded file-format support.

---

## 👨‍💻 Author

**Alok Kumar**

GitHub: [@coder1397924](https://github.com/coder1397924)

---

## 📄 License

See the repository's `LICENSE` file for licensing terms.

---

\<p align="center">   \<strong>DIABLO 2.0 — Your desktop. Your assistant. Your workflow.\</strong> \</p>
