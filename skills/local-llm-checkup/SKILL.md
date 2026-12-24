---
name: local-llm-checkup
description: Diagnose whether the current machine can run a local LLM. Use when the user asks if their PC or server can run Ollama, vLLM, DeepSeek, Qwen or another local model, which model size fits their GPU, or why a local model is slow or out of memory. Runs read-only hardware and environment checks, then reports a capability tier and a concrete deployment plan.
---

# Local LLM Checkup

Run read-only checks only. Never install, download, or change anything
without asking the user first.

## 1. Collect the baseline

Detect the OS first, then run the matching column. If a command is
missing, record that fact instead of failing the whole checkup.

| Check | Windows (PowerShell) | Linux (bash) |
|---|---|---|
| GPU + VRAM | `nvidia-smi --query-gpu=name,memory.total,memory.free,driver_version --format=csv` | same |
| GPU fallback | `Get-CimInstance Win32_VideoController` | `lspci \| grep -i -E 'vga\|3d'` |
| RAM | `Get-CimInstance Win32_OperatingSystem \| Select TotalVisibleMemorySize,FreePhysicalMemory` | `free -h` |
| Disk free | `Get-PSDrive -PSProvider FileSystem` | `df -h` |
| Docker | `docker version` and `docker info` | `docker version` and `docker info` |
| GPU in Docker | `docker run --rm --gpus all nvidia/cuda:12.4.0-base-ubuntu22.04 nvidia-smi` (only with user OK, it pulls an image) | same |
| Ports | `Get-NetTCPConnection -LocalPort 11434,8000,8080 -ErrorAction SilentlyContinue` | `ss -tlnp \| grep -E '11434\|8000\|8080'` |
| Existing runtimes | `ollama --version`, `python --version`, `pip show vllm` | `ollama --version`, `python3 --version`, `pip show vllm` |

On Windows, if `nvidia-smi` is not on PATH, retry with the absolute
path `C:\Windows\System32\nvidia-smi.exe` before concluding there is
no NVIDIA GPU. AMD and Intel GPUs will not answer `nvidia-smi` at
all: report them from the fallback row and say ROCm/oneAPI support
must be checked separately.

Apple Silicon: unified memory is the budget. Use total RAM as the
VRAM figure and recommend MLX or Ollama, never vLLM.

## 2. Judge the capability tier

Weights are only part of the bill. Budget model weights plus
20-30% headroom for KV cache and runtime overhead. A model that
"fits" with zero headroom will OOM or crawl at long context.

Rough weight sizes at Q4_K_M: 7-8B about 4.7GB, 14B about 9GB,
32B about 19-20GB, 70B about 40GB. Q8 is roughly double Q4.
FP16 is roughly 2 bytes per parameter.

| VRAM | Comfortable | Stretch (short context) | Engine |
|---|---|---|---|
| 6GB | 3-4B Q4 | 7-8B Q4 with CPU offload | Ollama |
| 8GB | 7-8B Q4 | 14B Q4 with heavy offload | Ollama |
| 12GB | 14B Q4, 7-8B Q8 | 32B Q4 with offload | Ollama, light vLLM |
| 16GB | 14B Q8, 32B Q3 | 32B Q4 does not fit fully | Ollama or vLLM |
| 24GB | 32B Q4/Q5 | 70B Q2/Q3, or 70B Q4 with offload | vLLM for serving |
| 48GB+ | 70B Q4 | 70B Q8 | vLLM |

No GPU: judge by RAM. 16GB RAM runs 7-8B Q4 on CPU at reading
speed; 32GB RAM runs 14B Q4 slowly. Say so plainly.

Engine rule of thumb: Ollama for one person chatting or coding,
vLLM when the user wants an OpenAI-compatible API, concurrency,
or throughput. vLLM needs Linux or Docker with GPU passthrough;
on native Windows it is not a first-class citizen.

## 3. Report

Use this structure, in the user's language:

1. **Baseline** - GPU and VRAM (total and free), RAM, disk free,
   Docker status, port status, existing runtimes.
2. **Capability tier** - one line naming the tier and the largest
   model class that runs comfortably.
3. **Plan A (simple)** - Ollama model tag and the exact run command.
4. **Plan B (serving)** - only if the machine and OS suit vLLM:
   model id, quantization, and a minimal command or compose snippet.
5. **Warnings** - only real ones found in the checks: port taken,
   no GPU passthrough into Docker, driver too old, disk too small
   for the model, VRAM already mostly used by other processes.

End by asking before installing or downloading anything.

## Pitfalls

- Free VRAM matters, not just total. A desktop with a browser and
  a game open may have half its VRAM gone.
- Docker without the NVIDIA container toolkit sees no GPU. Check
  `docker info` runtimes before promising a Docker deployment.
- Context length is a VRAM cost. A 32K context can add several GB
  of KV cache on larger models; state the assumed context.
- MoE models save compute, not memory. All experts' weights must
  still fit or be offloaded.
- Integrated GPUs sharing system RAM are not discrete VRAM. Do not
  apply the tier table to them.
