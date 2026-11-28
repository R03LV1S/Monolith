# Monolith — Sovereign AI Node

**Zero-Cloud, Fully Autonomous, Local Cognitive System**

Monolith is a 100% sovereign, self-improving cognitive system designed to run entirely on your local hardware. It requires no external cloud connections, subscriptions, or telemetry. All reasoning, model inference, verification, and code evolution occur locally on your machine.

---

## 🚀 Quick Start (Windows)

Monolith is completely portable and self-contained. It includes an embedded Python 3.11 runtime and a bootstrap local language model. You do not need to install Python, configure environment variables, or install build tools.

### 1-Click Launch (Recommended)
Simply double-click Monolith shortcut icon ("Monolith.lnk") or \bin\Monolith.exe.
```
Monolith
```

**What happens on launch:**
1. Monolith boots its private local engine instantly using the embedded runtime (`runtime/python.exe`).
2. The native dual-grammar acoustic speech recognition engine and background server initialize.
3. Your default web browser opens automatically to the sovereign dashboard:
   ```
   http://127.0.0.1:8080
   ```
4. If this is your first time running Monolith, the **Node Calibration Setup** launches to configure your node.

### Alternative Launcher (Batch Script)
If you prefer running via a batch script:
```
run_monolith.bat
```

### Developer CLI Launch
From PowerShell or Command Prompt:
```powershell
.\runtime\python.exe -m monolith.cli start
```

---

## 🛠️ First-Run Node Calibration

On initial boot, Monolith presents an unhurried, accessible calibration setup wizard:

1. **Accessibility & Hands-Free Mode:**
   - Monolith supports full hands-free setup for visually impaired or paralyzed users.
   - Simply say **"Voice Setup"** or press `Ctrl + Space` to engage the natural conversational audio assistant.
2. **Operating Modes:**
   - **Interactive Mode:** Real-time conversational dialogue with your AI agent, active voice navigation, and direct pair-programming.
   - **Standard Mode:** Manual text-driven interaction and execution through the sovereign dashboard console.
3. **Agent Identity & Persona Customization:**
   - Configure **Agent Name**, **Your Name**, **Persona**, **Tone**, and **Style** with dedicated controls.
4. **Mission Archetypes:**
   - Select your agent's primary domain from curated archetypes:
     - **Artist:** Unconstrained ideation, artistic creation, worldbuilding, and narrative design.
     - **Casual:** Engaging conversational companion and everyday thought partner.
     - **Coach:** Habit enforcement, accountability, routine building, and personal discipline.
     - **Consultant:** Qualified, domain-specific guidance without conversational fluff.
     - **Engineer:** Full-stack software architecture, systems programming, and verification.
     - **Executive Assistant:** Schedules, emails, alarms, tasks, reminders, and daily organization.
     - **Polymath:** Broad cross-disciplinary synthesis and multi-domain problem solving.
     - **Tutor:** Socratic pedagogy, concept decomposition, and guided mastery.
5. **Inference Architecture (Local & BYOK):**
   - **Local Models (Default):** Runs offline using GGUF models (`models/qwen2.5-1.5b-instruct-q4_k_m.gguf`) via llama.cpp with zero external data egress.
   - **Optional BYOK Cloud Inference:** Bring Your Own Key for cloud inference providers (OpenAI, Anthropic, DeepSeek, Groq, NVIDIA NIM).

---

## 🌐 Dashboard Capabilities

Once calibrated, the dashboard provides a complete mission control center:
- **Interactive Voice & Chat:** Full duplex dialogue with acoustic echo cancellation and barge-in support ("stop", "pause").
- **Voice Navigation:** Control tabs and modes hands-free (e.g., *"Open console"*, *"Switch tabs from Home to Self-Evolution"*, *"Open P2P mesh tab"*).
- **Hardware Telemetry:** Real-time monitoring of CPU, RAM, GPU utilization, and VRAM bandwidth.
- **Model Manager:** Hot-swap local GGUF models or configure inference tiers.
- **Autonomous Evolution:** Observe the local introspection, code refactoring, AST safety analysis, and benchmark verification loop.
- **P2P Mesh Network:** Zero-inbound sovereign mesh discovery, cryptographic Ed25519 node identity, and distributed sync.

---

## 💻 System Requirements

- **Operating System:** Windows 10 or Windows 11 (64-bit)
- **Memory (RAM):** 8 GB minimum (16 GB+ recommended)
- **Storage:** 5 GB free disk space
- **Graphics (GPU):** Optional. Monolith runs on CPU automatically, or accelerates inference using NVIDIA (CUDA), AMD/Intel (Vulkan/DirectML).

---

## 📦 Directory Structure

```
Monolith_V1/
├── Monolith               # Native Windows launcher & voice bridge
├── run_monolith.bat           # Fallback Windows launcher script
├── monolith.ico               # Application icon
├── pyproject.toml             # Build and package configuration
├── requirements.txt           # Pinned Python dependencies
├── README.md                  # Canonical user guide
│
├── runtime/                   # Embedded zero-install Python 3.11 runtime
├── models/                    # Local GGUF language models
├── data/                      # Local runtime databases, keys, and evolution state
├── src/monolith/              # Monolith core cognitive architecture
│   ├── cognition/             # LLM inference, router, and prompt engines
│   ├── evolution/             # Self-evolution, validation sandbox, and pool
│   ├── hardware/              # Hardware profiler and classifier
│   ├── network/               # P2P mesh transport, noise handshake, discovery
│   ├── security/              # Immune system, policy gate, and audit logging
│   └── web/                   # Sovereign FastAPI dashboard & UI
└── tests/                     # Automated unit and integration verification suites
```

---

## 🔒 Sovereignty, Portability & Privacy

- **100% Offline by Default:** Zero analytics, zero phone-home pings, zero telemetry servers.
- **Offline Neural Speech by Default:** F5-TTS and ChatTTS model loaders refuse remote model sources unless `MONOLITH_ALLOW_MODEL_DOWNLOADS=1` is explicitly set. For a locally staged ChatTTS model, set `MONOLITH_CHATTTS_SOURCE` to its local source path.
- **True Portability:** Monolith is completely relocatable. Move this folder to any drive (e.g., `D:\` or an external USB drive) and run `Monolith` directly.
- **Clean Uninstallation:** To uninstall, simply delete the folder. Monolith never writes hidden background services, drivers, or registry hooks.

## Demo

![Monolith demo GIF](assets/videos/gemini_generated_video_b3f9c6a5.gif)

**Current Features**

- Closed-loop self-evolution & validation sandbox
- P2P swarm mesh with Ed25519 node identities
- Voice pipeline (Whisper STT, F5-TTS, RVC)
- Hardware governor & profiler (VRAM ceiling)
- Episodic, conversation, and knowledge-graph memory systems
- Security subsystem (root-of-trust, immune system, audit logging)
- 189-node organism architecture with stigmergy coordination
