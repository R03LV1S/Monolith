# Monolith V2 — Sovereign AI Node

**Zero-Cloud, Fully Autonomous, Local Cognitive Organism**

![Monolith demo GIF](assets/videos/gemini_generated_video_b3f9c6a5.gif)

Monolith V2 is a 100% sovereign, self-improving cognitive architecture designed to run entirely on your local hardware. It requires no external cloud connections, subscriptions, or telemetry. All reasoning, model inference, memory consolidation, verification, and AST-governed code evolution occur locally on your machine.

---

## ✨ Monolith V2 Architecture & Capabilities

- **Dynamic 5-Strata Organism Topology & Unified SSOT:** Multi-strata architecture across **Stratum 0** (Absolute Nucleus & Hardware Bootstrap), **Stratum 1** (Cognitive Cortex), **Stratum 2** (Synaptic Interconnect), **Stratum 3** (Peripheral Extremities & UI), and **Stratum 4** (Behavior Strata & Sovereign Conduits).
- **Tri-Network Lattice & Syndication Hub:**
  - `N1_PETALS_DISTRIBUTED_MESH`: Argon P2P gossip, CRDT state sync, Noise XX transport, Kademlia DHT, and Petals sharded swarm.
  - `N2_FRACTALS_TOROIDAL_CONSCIOUSNESS`: Cellular automata lattice, Quantum Orch-OR ForkingHeap, toroidal hook heap, and limit-cycle chronometer.
  - `N3_TRUNK_SPINAL_CORE_BACKBONE`: Lock-free RCU `StateHub` bus, Kahn DAG deterministic scheduler, 90% CPU / VRAM Silicon Governor, and **MSSF RSS 2.0 / Atom / Blackboard Hub**.
- **Single-Deep Reasoning WOT Cognition (Default):** Retires legacy dual-model VRAM splitting in favor of solo-residency **Deep Reasoning WOT (`interactive_deep`)** via `llama.cpp` + Q8_0 Multi-Token Prediction (`MAX-MTP`) and `q8_0`/`q4_1` Flash-Attention KV quantization—loading the largest hardware-matched DavidAU Uncensored Qwen GGUF (`quant > tokens`) and expanding the KV window up to your GPU's WOT ceiling (`80%` `<12 GB`, `85%` `12 GB`, `90%` `16–24 GB`, `95%` `32 GB+`).
- **Closed-Loop Self-Evolution:** Autonomous hot-spot picker, AST safety analysis, validation sandbox, regression watchdog, self-repair, and spawn-point rollback ledger gated by human sovereign approval (`MONOLITH_SOVEREIGN_GATE_ACTUATE`).
- **Full-Corpus Incremental RAG, MCP & Memory:** Full delta-sync ingestion over `docs/RAG/` (`.epub`, `.pdf`, `.md`, `.txt`, `.json`, `.py`, `.yaml`) into SQLite WAL FTS5 BM25 + 768-D VectorStore + Knowledge Graph + offline `monolith-rag-mcp` server, alongside chrono-episodic memory, Hermetic Vault AEAD storage, and Hebbian distillation.
- **Offline Voice, Audio DSP & Adaptive Audio Routing:** Full-duplex dialogue with acoustic echo cancellation, barge-in, OS-native multi-host-API fallback (`WASAPI → DirectSound → MME`), Whisper STT, offline Kokoro / F5-TTS / ChatTTS neural speech, RVC / audio-sample voice cloning, hands-free voice navigation, and 50+ accessibility/assistive profiles.
- **Layer-0 Cross-OS Hardware & PyStack Auto-Provisioning:** Vendor-agnostic Layer-0 SSOT probes Windows, Linux, and macOS plus NVIDIA (`CUDA`), Intel Arc/Ultra (`SYCL`/`oneAPI`/`OpenVINO`), AMD (`ROCm`/`Vulkan`/`DirectML`), and Apple Silicon (`Metal`/`MPS`/`CoreML`), detects driver/package gaps automatically, and syncs optimal WOT + vocal capabilities directly into your active user profile.
- **Zero-Trust Security & Governance:** Hardware TPM key provider, Silicon Root of Trust, Bastion enclave, OATS + Pascalian policy gate, immune defense perimeter, Blake3/SHA-256 chained event store, and Bitcoin/OpenTimestamps anchoring.
- **Sovereign Command Center & 3D Holodeck UI:** FastAPI dashboard (`http://127.0.0.1:37337`) with a HiDPI 60 FPS WebGL2 / Canvas 3D Holodeck HUD, customizable Aurora Orb visualizer, Silicon Memory & Capsules telemetry, and zero-install PWA remote terminal.

---

## 🚀 Quick Start (Windows, Linux & macOS)

Monolith supports zero-confusion 1-click launching across platforms via `START HERE/` or native Windows launcher (`Monolith.lnk` / `bin/Monolith.exe`).

### Cross-OS 1-Click Launch (`START HERE/`)
Double-click the wrapper matching your operating system:
- **Windows:** `START HERE/Double-Click to Start (Windows).bat` (or desktop `Monolith.lnk` / `bin/Monolith.exe`)
- **Linux:** `START HERE/Double-Click to Start (Linux).sh`
- **macOS:** `START HERE/Double-Click to Start (Mac).command`

**What happens on launch:**
1. The Layer-0 hardware-matched bootstrapper verifies Python (`3.10+`), FFmpeg, GPU vendor (`NVIDIA`, `Intel`, `AMD`, `Apple`, or `CPU`), and accelerated PyStack wheels—caching a hardware-fingerprinted `.install-complete` sentinel for instant subsequent boots.
2. On startup (`Monolith.lnk`), Monolith scans HuggingFace for the newest VRAM-tier DavidAU Uncensored model, syncs `user_personality_profile` + Layer-0 WOT targets (`95%` ceiling on `32 GB` GPUs), calibrates voice engines, delta-syncs all new `docs/RAG/` files, and publishes startup state to MCP & the MSSF RSS feed.
3. Your browser opens directly to the Sovereign Command Center & Voice Orb HUD:
   ```
   http://127.0.0.1:37337
   ```
4. On initial boot, the **Interactive Node Calibration Wizard** configures your identity, accessibility preferences, personality matrix, and voice.

### Developer CLI Launch
From PowerShell, Command Prompt, or POSIX shell:
```powershell
.\runtime\python.exe -m monolith.cli start
```

---

## 🛠️ Interactive Node Calibration & Adaptive UX

On initial boot—or mid-session whenever you want to tune your experience—Monolith supports unhurried interactive customization:

1. **Accessibility & Sensory Comfort Modes:**
   - Dedicated accessible profiles (voice-first hands-free via `"Voice Setup"` or `Ctrl + Space`, easy-language calm mode, high-contrast/scale controls, live captions, switch-scan & dwell support).
2. **Interstellar TARS-Style & Age-Weighted Calibration:**
   - Ask Monolith to interview you interactively or dial sliders directly (**Humor**, **Honesty**, **Sassiness**, **Edge/Anger**, **Cursing/Profanity**, **Warmth**, **Directness**, **Proactivity**) governed by strict age-bracket policies (`Child Safe <13`, `Teen Guarded 13–17`, `Adult Uncapped 18+`).
3. **RDR2-Style Relational Honor & Emotional Skinner-Box Conditioning:**
   - Tracks long-horizon relational honor alongside a continuous emotional VAD state and operant strategy weights that adapt organically to praise, banter, corrections, or frustration—and automatically invites **Interactive Customization Mode** (including audio-sample voice cloning and TARS/persona re-tuning) if you express friction with voice, tone, or verbosity.
4. **Mission Archetypes & Custom Voice Cloning:**
   - Select or switch archetypes (**Artist**, **Casual**, **Coach**, **Consultant**, **Engineer**, **Executive Assistant**, **Polymath**, **Tutor**) or drop a `.wav`/`.mp3` sample into `models/voice_samples/` to clone and calibrate a persistent 5-strata custom voice & persona.
5. **Inference Architecture (Local WOT Default & Optional BYOK):**
   - **Local Models (Default):** Runs offline in Single-Deep WOT mode with hardware-matched DavidAU Uncensored Qwen GGUFs (down to compact fallback `Qwen2.5-1.5B` on pure-CPU hosts) and zero external data egress.
   - **Optional BYOK Cloud Inference:** Bring Your Own Key for cloud providers (OpenAI, Anthropic, DeepSeek, Groq, NVIDIA NIM).

---

## 💻 System Requirements

- **Operating System:** Windows 10/11 (64-bit), Linux (Debian/Ubuntu, Fedora, Arch), or macOS (Apple Silicon / Intel)
- **Memory (RAM):** 8 GB minimum (16 GB+ recommended)
- **Storage:** 5 GB free disk space (more for larger local GGUF models)
- **Graphics (GPU):** Optional. Runs on CPU (`90%` clamp + optional BYOK) or accelerates inference automatically across NVIDIA (`CUDA`), Intel Arc/Ultra (`SYCL`/`oneAPI`/`OpenVINO`), AMD (`ROCm`/`Vulkan`/`DirectML`), and Apple Silicon (`Metal`/`MPS`).

---

## 📦 Directory Structure

```
Monolith/
├── START HERE/                # Cross-OS 1-click double-click launchers (Win / Linux / Mac)
├── Monolith                   # Native Windows launcher & voice bridge (bin/Monolith.exe)
├── run_monolith.bat           # Windows runner with Layer-0 hardware bootstrap
├── run_monolith.sh            # POSIX (Linux/macOS) runner with Layer-0 hardware bootstrap
├── monolith.ico               # Application icon
├── pyproject.toml             # Build and package configuration
├── requirements.txt           # Pinned Python dependencies
├── README.md                  # Canonical user guide
│
├── runtime/                   # Embedded zero-install Python 3.11 runtime (or .venv)
├── models/                    # Local DavidAU GGUF, STT, TTS & voice cloning models
├── docs/RAG/                  # Local EPUB/PDF/Markdown corpus auto-ingested on startup
├── data/                      # Active user personality SSOT, vector DB, keys & telemetry
├── scripts/                   # Layer-0 bootstrapper, SSOT sealing & verification gates
├── src/monolith/              # Monolith core cognitive architecture
│   ├── cognition/             # Single-Deep WOT LLM, dispatch, entropy & evolution engines
│   ├── consciousness/         # StateHub, cellular lattice, quantum heap, ontology
│   ├── hardware/              # Layer-0 bootstrap, ComputeHeap, classifier & WOT governor
│   ├── mcp/                   # Air-gapped local RAG & Layer-0 diagnostics MCP server
│   ├── memory/                # Full-delta RAG ingest, episodic, vault & knowledge graph
│   ├── network/               # P2P mesh transport, noise handshake, discovery
│   ├── personality/           # User personality SSOT, TARS matrix, Affective Skinner-Box
│   ├── security/              # TPM/root-of-trust, immune system & audit logging
│   ├── voice/                 # Multi-host-API audio router, Whisper STT, TTS & RVC clone
│   └── web/                   # Sovereign FastAPI dashboard, onboarding & 3D Holodeck UI
└── tests/                     # Automated unit and integration verification suites
```

---

## 🔒 Sovereignty, Portability & Privacy

- **100% Offline by Default:** Zero analytics, zero phone-home pings, zero telemetry servers.
- **Offline Neural Speech by Default:** F5-TTS and ChatTTS model loaders refuse remote model sources unless `MONOLITH_ALLOW_MODEL_DOWNLOADS=1` is explicitly set. For a locally staged ChatTTS model, set `MONOLITH_CHATTTS_SOURCE` to its local source path.
- **True Portability:** Monolith is completely relocatable. Move this folder to any drive (e.g., `D:\` or an external USB drive) and run via `START HERE/` or `Monolith.lnk`.
- **Clean Uninstallation:** To uninstall, simply delete the folder. Monolith never writes hidden background services, drivers, or registry hooks.
