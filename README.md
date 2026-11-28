# Monolith V2 — Sovereign AI Node

**Zero-Cloud, Fully Autonomous, Local Cognitive Organism**

![Monolith demo GIF](assets/videos/gemini_generated_video_b3f9c6a5.gif)

Monolith V2 is a 100% sovereign, self-improving cognitive architecture designed to run entirely on your local hardware. It requires no external cloud connections, subscriptions, or telemetry. All reasoning, model inference, memory consolidation, verification, and AST-governed code evolution occur locally on your machine.

---

## ✨ Monolith V2 Architecture & Capabilities

- **Dynamic 5-Strata Organism Topology (263 Verified Nodes):** Supersedes earlier 189-node layouts with a live-audited 263-node topology across **Stratum 0** (Absolute Nucleus), **Stratum 1** (Cognitive Cortex), **Stratum 2** (Synaptic Interconnect), **Stratum 3** (Peripheral Extremities & UI), and **Stratum 4** (Behavior Strata & Sovereign Conduits).
- **Tri-Network Lattice:**
  - `N1_PETALS_DISTRIBUTED_MESH` (61 nodes): Argon P2P gossip, CRDT state sync, Noise XX transport, Kademlia DHT, and Petals sharded swarm.
  - `N2_FRACTALS_TOROIDAL_CONSCIOUSNESS` (24 nodes): Cellular automata lattice, Quantum Orch-OR ForkingHeap, toroidal hook heap, and limit-cycle chronometer.
  - `N3_TRUNK_SPINAL_CORE_BACKBONE` (178 nodes): Lock-free RCU `StateHub` bus, Kahn DAG deterministic scheduler, and 90% CPU / VRAM Silicon Governor.
- **Dual-System Local Cognition:** Reactive **System 1 (9B)** + deliberative **System 2 (27B)** inference via `llama.cpp` GGUF models, Shannon Entropy Engine, stochastic Intent Tree disambiguation, and tournament selection.
- **Closed-Loop Self-Evolution:** Autonomous hot-spot picker, AST safety analysis, validation sandbox, regression watchdog, self-repair, and spawn-point rollback ledger gated by human sovereign approval (`MONOLITH_SOVEREIGN_GATE_ACTUATE`).
- **Multi-Tier Memory Systems:** Chrono-episodic memory (hybrid FTS5 BM25 + TF-IDF search), rolling JSONL conversation stream, spreading-activation Knowledge Graph, Hermetic Vault AEAD storage, vector store, and Hebbian distillation.
- **Offline Voice, Audio DSP & Assistive I/O:** Full-duplex dialogue with acoustic echo cancellation and barge-in (`stop`, `pause`), Whisper STT, offline Kokoro / F5-TTS / ChatTTS neural speech, RVC voice pipeline, hands-free voice navigation, and 50 assistive device profiles.
- **Hardware Governor & Silicon Primacy:** Dynamic VRAM ceiling (`INV-KV-01`) with adaptive KV-cache governance, 90% CPU clamp, and automatic CPU / NVIDIA (CUDA) / AMD & Intel (Vulkan / DirectML) acceleration.
- **Zero-Trust Security & Governance:** Hardware TPM key provider, Silicon Root of Trust, Bastion enclave, OATS + Pascalian policy gate, immune defense perimeter, Blake3/SHA-256 chained event store, and Bitcoin/OpenTimestamps anchoring.
- **Sovereign Command Center & 3D Holodeck UI:** FastAPI dashboard (`http://127.0.0.1:37337`) with a 60 FPS WebGL2 / Canvas 3D Holodeck HUD, customizable Aurora Orb visualizer, and zero-install PWA remote terminal.

---

## 🚀 Quick Start (Windows)

Monolith V2 is completely portable and self-contained. It includes an embedded Python 3.11 runtime and a bootstrap local language model. You do not need to install Python, configure environment variables, or install build tools.

### 1-Click Launch (Recommended)
Simply double-click the Monolith shortcut icon (`Monolith.lnk`) or `\bin\Monolith.exe`.
```
Monolith
```

**What happens on launch:**
1. Monolith boots its private local engine instantly using the embedded runtime (`runtime/python.exe`).
2. The native dual-grammar acoustic speech recognition engine and background server initialize.
3. Your default web browser opens automatically to the sovereign dashboard:
   ```
   http://127.0.0.1:37337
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
   - **Local Models (Default):** Runs offline using GGUF models (`models/qwen2.5-1.5b-instruct-q4_k_m.gguf`) via `llama.cpp` with zero external data egress.
   - **Optional BYOK Cloud Inference:** Bring Your Own Key for cloud inference providers (OpenAI, Anthropic, DeepSeek, Groq, NVIDIA NIM).

---

## 💻 System Requirements

- **Operating System:** Windows 10 or Windows 11 (64-bit)
- **Memory (RAM):** 8 GB minimum (16 GB+ recommended)
- **Storage:** 5 GB free disk space
- **Graphics (GPU):** Optional. Monolith runs on CPU automatically, or accelerates inference using NVIDIA (CUDA), AMD/Intel (Vulkan/DirectML).

---

## 📦 Directory Structure

```
Monolith/
├── Monolith                   # Native Windows launcher & voice bridge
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
│   ├── cognition/             # LLM inference, router, entropy & evolution engines
│   ├── consciousness/         # StateHub, cellular lattice, quantum heap, ontology
│   ├── hardware/              # Hardware profiler, classifier & silicon governor
│   ├── memory/                # Episodic, vector, hermetic vault & knowledge graph
│   ├── network/               # P2P mesh transport, noise handshake, discovery
│   ├── security/              # TPM/root-of-trust, immune system & audit logging
│   └── web/                   # Sovereign FastAPI/FastHTML dashboard & 3D UI
└── tests/                     # Automated unit and integration verification suites
```

---

## 🔒 Sovereignty, Portability & Privacy

- **100% Offline by Default:** Zero analytics, zero phone-home pings, zero telemetry servers.
- **Offline Neural Speech by Default:** F5-TTS and ChatTTS model loaders refuse remote model sources unless `MONOLITH_ALLOW_MODEL_DOWNLOADS=1` is explicitly set. For a locally staged ChatTTS model, set `MONOLITH_CHATTTS_SOURCE` to its local source path.
- **True Portability:** Monolith is completely relocatable. Move this folder to any drive (e.g., `D:\` or an external USB drive) and run `Monolith` directly.
- **Clean Uninstallation:** To uninstall, simply delete the folder. Monolith never writes hidden background services, drivers, or registry hooks.
