[![Rocko LoRA Studio](https://raw.githubusercontent.com/aivrar/rocko-lora-studio/main/docs/assets/hero.png)](https://agentrocko.com/)

# Rocko LoRA Studio Wiki

**Rocko LoRA Studio** is a community **Rocko App** (`agent-rocko-app`) wrapping [`ostris/ai-toolkit`](https://github.com/ostris/ai-toolkit) (MIT) for **Flux**, **Wan 2.1**, and **SDXL** LoRA training inside an isolated GPU runtime.

---

## Install in Agent Rocko
1. Open **Apps** in Agent Rocko (or **Rocko App Manager**).
2. Search GitHub for `rocko-lora-studio` or paste `https://github.com/aivrar/rocko-lora-studio`.
3. Review permissions (`data.read`, `data.write`, `gpu.use`) and click **Install**.

The base app installs immediately with zero large downloads. Heavy ML dependencies and weights stay 100% opt-in.

---

## Setting Up the Optional `ostris/ai-toolkit` GPU Runtime
Nothing auto-downloads at runtime. When you are ready to train on GPU (recommended 16+ GB VRAM for Flux/Wan 2.1):
1. Clone `https://github.com/ostris/ai-toolkit` into `<app_dir>/data/runtime/ai-toolkit/` (kept on your portable drive).
2. Create an isolated Python 3.12 venv at `<app_dir>/data/runtime/venv/` and install PyTorch + `ai-toolkit` requirements.
3. Place local base model weights under `<app_dir>/data/models/` (training runs strictly offline with `HF_HUB_OFFLINE=1`).
4. Click **Runtime Setup** in the app header to verify `runtime_status` flips to **Ready**.

---

## Workflow
1. **Datasets & Captions:** Create a dataset, set your trigger word, point to a subfolder under `data/datasets/`, and edit `filename.png | caption` lines.
2. **Training Plans:** Create a plan targeting `flux`, `wan21`, or `sdxl` with rank, steps, learning rate, and resolution (`512` / `768` / `1024`).
3. **Preflight:** Click **Run Preflight** to catch missing images, duplicate filename stems, or missing runtime pieces before reserving a GPU.
4. **Train & Hand Off:** Run `train_lora` as a GPU-leased background job. Completed `.safetensors` LoRA files are saved with SHA-256 verification under `data/outputs/` for ComfyUI or VME workflows.

---

## Tool Reference
`dataset_list`, `dataset_get`, `dataset_save`, `plan_list`, `plan_save`, `preflight`, `train_lora`, `run_list`, `runtime_status`.

---

## Agent Rocko Ecosystem

- **Core Workspace:** [Agent Rocko](https://github.com/aivrar/AgentRocko) · [agentrocko.com](https://agentrocko.com/) · [User Manual](https://agentrocko.com/manual/) · [Windows `.exe` Releases](https://github.com/aivrar/AgentRocko/releases/latest)
- **All 11 Official MIT Rocko Apps:** [Rocko App Manager](https://github.com/aivrar/rocko-app-manager) · [Rocko DAW](https://github.com/aivrar/rocko-daw) · [Rocko 3D Studio](https://github.com/aivrar/rocko-3d-studio) · [Rocko Game Studio](https://github.com/aivrar/rocko-game-studio) · [Rocko CAD Studio](https://github.com/aivrar/rocko-cad-studio) · [Rocko Motion Studio](https://github.com/aivrar/rocko-motion-studio) · [Rocko Code IDE](https://github.com/aivrar/rocko-code-ide) · [Rocko LoRA Studio](https://github.com/aivrar/rocko-lora-studio) · [Rocko Talking Studio](https://github.com/aivrar/rocko-talking-studio) · [Rocko Torrent](https://github.com/aivrar/rocko-torrent) · [Rocko Train Studio](https://github.com/aivrar/rocko-train-studio)
- **5 Official Curated MIT Skill Packs ([`topic:agent-rocko-skill`](https://github.com/topics/agent-rocko-skill)):** [Rocko GameDev Skills](https://github.com/aivrar/rocko-gamedev-skills) · [Rocko 3D Blender Skills](https://github.com/aivrar/rocko-3d-blender-skills) · [Rocko Motion Video Skills](https://github.com/aivrar/rocko-motion-video-skills) · [Rocko UI Craft Skills](https://github.com/aivrar/rocko-ui-craft-skills) · [Rocko Gemini Dev Skills](https://github.com/aivrar/rocko-gemini-dev-skills)
