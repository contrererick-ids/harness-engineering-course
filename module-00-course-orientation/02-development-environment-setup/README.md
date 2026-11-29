# Development Environment Setup

## Learning Objectives

- Install a professional AI development toolchain on Windows 11.
- Configure WSL2 for Linux-native AI tooling.
- Manage Python environments and secrets correctly.
- Create the free accounts used throughout the course.

## Theory

### Why WSL2?

Most AI tooling (PyTorch builds, `llama.cpp`, vector databases, agent frameworks) is developed and tested on Linux first. **WSL2** (Windows Subsystem for Linux 2) runs a real Linux kernel in a lightweight VM and supports **GPU passthrough** for NVIDIA cards via CUDA on WSL. The setup in this course is:

- **Windows (native):** GUI apps like Ollama, LM Studio, VS Code, browsers.
- **WSL2 (Ubuntu):** Python projects, CLIs, Docker, agentic coding tools.

### Python Environment Management

Never install project packages into the system Python. Use isolated environments:

| Tool | Notes |
|---|---|
| `venv` | Built in, simple |
| **`uv`** | Very fast, manages Python versions and lockfiles. **Recommended** |
| `conda` / `mamba` | Useful for complex scientific/CUDA stacks |

### Secrets Management

API keys are credentials. Treat them like passwords:

- Store them in environment variables or a `.env` file.
- Load them with `python-dotenv` (Python) or `dotenv` (Node).
- Never commit them. This repository's `.gitignore` already excludes `.env`.
- Rotate a key immediately if it leaks. GitHub secret scanning will often detect leaked keys, but by then it is already too late.

## Practice

### 🧪 Lab 1: Install the Base Toolchain (Windows)

Open PowerShell as Administrator:

```powershell
winget install --id Git.Git -e
winget install --id Microsoft.VisualStudioCode -e
winget install --id Python.Python.3.12 -e
winget install --id OpenJS.NodeJS.LTS -e
winget install --id GoLang.Go -e
wsl --install -d Ubuntu-24.04
```

Restart when prompted, then create your Linux user.

### 🧪 Lab 2: Configure WSL2 (Ubuntu)

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential git curl wget unzip jq python3-dev
# uv: fast Python package and project manager
curl -LsSf https://astral.sh/uv/install.sh | sh
# Node via nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc && nvm install --lts
```

Install the **WSL** and **Python** extensions in VS Code, then open your repo from WSL with `code .`.

### 🧪 Lab 3: Create the Course Python Environment

```bash
cd ~/harness-engineering-course
uv venv --python 3.12
source .venv/bin/activate
uv pip install numpy pandas matplotlib scikit-learn jupyter python-dotenv requests
```

PyTorch is installed in Module 3 after you know your GPU (subtopic 03).

### 🧪 Lab 4: Create Free Accounts

| Service | Used in | Free tier |
|---|---|---|
| GitHub | Whole course | Free (apply for the [Student Developer Pack](https://education.github.com/pack) for Copilot and other benefits) |
| Claude (you have Pro) | Modules 6–9, 15 | Pro plan |
| ChatGPT | Modules 6–9 | Free tier |
| Google Gemini + **Google AI Studio** | Modules 6–10 | Free tier + free API key with rate limits |
| Hugging Face | Modules 4, 17, 18 | Free |
| Google Colab / Kaggle | Modules 3–5, 17, 19 | Free GPU hours |
| Groq / OpenRouter | Module 10 | Free API tiers (verify current limits) |

Store each API key in `~/.env-course` and **never** paste it into a chat or a commit.

### 🧪 Lab 5: Verification Script

Save as `scripts/verify_env.py` in your submission folder and run it:

```python
import platform, shutil, subprocess, sys

def version(cmd):
    try:
        return subprocess.run(cmd, capture_output=True, text=True).stdout.strip().splitlines()[0]
    except Exception:
        return "NOT FOUND"

print(f"OS:      {platform.platform()}")
print(f"Python:  {sys.version.split()[0]}")
for tool, cmd in {"git": ["git", "--version"], "node": ["node", "--version"],
                  "go": ["go", "version"], "uv": ["uv", "--version"],
                  "nvidia-smi": ["nvidia-smi", "--query-gpu=name,memory.total", "--format=csv,noheader"]}.items():
    print(f"{tool:<8} {version(cmd) if shutil.which(cmd[0]) else 'NOT FOUND'}")
for pkg in ["numpy", "pandas", "sklearn", "dotenv"]:
    try:
        mod = __import__(pkg); print(f"{pkg:<8} {getattr(mod, '__version__', 'ok')}")
    except ImportError:
        print(f"{pkg:<8} NOT INSTALLED")
```

## Key Takeaways

- Use Windows for GUI tools and WSL2 for Linux-first development.
- Isolate every project in its own environment (`uv` recommended).
- Secrets belong in `.env` files, never in code or commits.

## References

- [Install WSL — Microsoft Learn](https://learn.microsoft.com/windows/wsl/install)
- [CUDA on WSL — NVIDIA](https://docs.nvidia.com/cuda/wsl-user-guide/)
- [uv documentation](https://docs.astral.sh/uv/)
