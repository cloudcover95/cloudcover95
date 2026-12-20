<div align="center">

# Nicolas Regoli
**Founder @ JuniorCloud LLC**

*Sovereign edge systems • Math-first deterministic design*

Mechanical engineer building production-grade, air-gapped technology with deep focus on advanced mathematics and data systems. Applying first-principles physical engineering methodology to high-performance autonomous software and real-world sensing systems.

</div>

---

## ⚙️ Architecture & Methodology

Engineering and sciences methodology translated into sovereign software ecosystems. Strict adherence to mathematical structure, discrete boundaries, and deterministic behavior over brute-force scaling or cloud dependency.

- **Protocol:** `goldend-osai-omega/1` — rate 0.05, `mint/socket/model_pull` false by default, loopback / stdio only.
- **Compute core:** Winsor-P95 → trit `{-1,0,1}` → I2_S packing. Adjacent quantizers (per-channel, group-wise). Trit MCP kernel (C11/NEON/SWAR) for batch-1 GEMV.
- **Hub:** JuniorHome — six runtimes (`vault`, `media`, `notes`, `stock`, `cad`, `os`), Gaia-mesh receipts, pin-driven security defaults, dialect identity.
- **Model layers:** tiny / mini / short / long — phase-0 and small phase-1 local; larger work operator-gated.

### Hardware stack

| Tier | Hardware | Role |
|------|----------|------|
| Primary | Apple Silicon (M4 / M1), ~45 W | Hub, trit kernel, FieldCore, local trainers |
| Edge | Raspberry Pi 5 / Pi Zero 2 W, ESP32, ATmega32U4 | Sensor ingest, HMI (crispy-mouse), low-power nodes |
| Workstation | Windows + NVIDIA (optional) | Operator-gated larger phases only; not the default path |
| Sensors | LiDAR / TrueDepth, Tobii Eye Tracker 5 | Spatial (JuniorOmega) and assistive input |

All tiers stay local-first. No unsolicited model pull. Loopback / stdio between processes.

### Code layers

| Layer | What runs | Where |
|-------|-----------|-------|
| L0 — Protocol | Receipts, pin defaults, dialect identity, Flagstaff gates | Gaia mesh, `goldend` / `osai` |
| L1 — Kernel | Trit MCP (C11/NEON/SWAR), I2_S pack, air-gap filter | `kernel/trit_mcp` |
| L2 — Data | Tritvec store / index / compiler, Obsidian vault | `kernel/tritvec`, `~/.juniorhome/notes` |
| L3 — Runtimes | Six Home runtimes + engine adapters | `vault` `media` `notes` `stock` `cad` `os` |
| L4 — Models | Tiny/mini trainers, FieldCore ticks, local envelopes | `kernel/train`, `kernel/fieldcore` |
| L5 — Coordination | Short plans, long-horizon skeletons, kinship apps | `kernel/stack`, `kernel/kinship` |

Each layer emits or consumes Gaia receipts. Higher layers do not bypass lower-layer constraints.

## 🔭 Core Ecosystem

| System | Domain | Focus |
|--------|--------|-------|
| **JuniorHome** | Edge hub & orchestration | Six runtimes, Gaia receipts, pin defaults, tritvec vault, local tiny/mini trainers, FieldCore |
| **BitNet-mlx** | Edge AI & inference | MLX-native 1.58-bit ternary quantization; I2_S pack path |
| **JuniorLLM** | Local models & kinship | Skill-pin tree, kinship primitives, FieldCore consumer, layer-stack pointer |
| **JuniorStock** | Sovereign quant | Own-capital research signals, privilege-split gate, paper default |
| **JuniorQuant** | Quant research | Low-power ternary signal research; decoupled from live routing |
| **web3node** | Local math node | Ternary / dynamical stubs; decoupled from U.S. equity routing |
| **JuniorSOL** | On-chain research | Optional consumer of consensus vault; non-custodial, paper default |
| **crispy-mouse** | Deterministic input | Low-latency HMI; maps into `os` / `media` runtimes |
| **JuniorMemSys-Suite** | Memory infrastructure | Topological memory; vectors can land in tritvec |
| **JuniorOmega** | Spatial computing | LiDAR / TrueDepth → fabrication; maps into `cad` |
| **JuniorDrive** | Sim / robotics | Trit kinematic core (SVD rinsed); maps into `cad` |
| **JuniorFetch** | Local retrieval | Offline file search; maps into `notes` + tritvec |
| **JuniorPython-Suite** | Local tooling | Tool registry; maps into `os` |

## 🛠 Technicals

- **Trit MCP kernel** — C11, NEON unrolled GEMV, 64-bit SWAR fallback, stdio JSON-RPC, air-gap path filter.
- **Tritvec** — append-only I2_S vector store, in-memory index, Hamming search, compiler to local inference specs.
- **Gaia mesh** — append-only JSONL receipts, 16-hex SHA-256 closes, local consensus over recent closes.
- **Dialects** — `goldend`, `home`, `tritvec`, `trit`, `osai` with homogeneous `(dialect, op, sig)` identity.
- **FieldCore** — `n=32`, `cap=64`, `trit-energy` backend, tick → I2_S + receipt.
- **Trainers** — `tiny` (phase 0) and `mini` (phase 1) local SGD + ternarize; on-disk distillation into tritvec.
- **Pin defaults** — `binding/custodial/model_pull/mint/socket` false, `rate` 0.05, `paper` true.
- **Compiler** — IR → lower → trit-kernel op sequence + Gaia receipt.

<p align="left">
  <img src="https://img.shields.io/badge/Apple%20Silicon-000000?style=for-the-badge&logo=apple&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/C11-A8B9CC?style=for-the-badge&logo=c&logoColor=white" />
  <img src="https://img.shields.io/badge/I2__S-1.58--bit-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/local--first-air--gapped-green?style=for-the-badge" />
</p>

## 🚀 Current Direction

JuniorCloud LLC builds a local-first, edge-native stack centered on JuniorHome. Intensive inference stays on-device; cryptographic or on-chain paths stay decoupled from U.S. equity routing. Hardware spans Apple Silicon, Raspberry Pi, and microcontroller nodes inside a local-first envelope, with larger phases operator-gated.

End-user custom models are tiny/mini envelopes trained or distilled locally from the user’s own data or from checkpoints already on disk. No unsolicited model pull.

Roadmap: keep the protocol stable, extend the trit kernel and tritvec surfaces, and let the six Home runtimes consume the same receipt and pin defaults.
