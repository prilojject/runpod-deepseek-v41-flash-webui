# DeepSeek-V4.1-Flash-1214 Uncensored — llama.cpp + Open WebUI (RunPod Pod template)

**[▶ Deploy on RunPod](https://console.runpod.io/deploy?template=rcjmzpav7l)** · template `rcjmzpav7l` · public Pod template

Zero-config private chat with the uncensored DeepSeek-V4.1-Flash-1214: deploy the template, wait for the 7 model shards to download, open the chat. Nothing to configure, no Hugging Face token needed.

## What you get

- **A private chat in the browser.** Open WebUI is pre-wired to DeepSeek-V4.1-Flash-1214 Uncensored; sign up (the first account becomes admin) and start chatting.
- **An OpenAI-compatible API** on port 8000 (`/v1/chat/completions`).
- **32k context** per slot, all backbone layers on the GPUs (`-ngl 999`, split automatically across every GPU in the pod), KV cache `q8_0`, flash attention. The large Engram n-gram table (84.5 GB) is read from disk on demand (llama.cpp `--lazy-mode auto`), so it does not need to fit in VRAM.
- **Measured on 4x A40 48 GB (SECURE, 192 GB VRAM total, 2026-12-28):** first boot (image pull + 222.9 GB download + load) reached llama-server `/health` 200 about **9 min 30 s** after pod rental; Open WebUI answered HTTP 200 about 2 min 40 s after rental. Text generation **~38.8–39.5 tok/s** (777-token answer, default `reasoning_effort: low`). Answers were coherent and correct (capital of France; photosynthesis explanation plus a working Fibonacci function; "only two planets are closer to the Sun than Earth"). Open WebUI 0.14.0 listed `deepseek-v4.1-flash-1214-uncensored` and answered through its chat proxy.
- **Recommended GPU:** 4x 48 GB (A40, L40S, RTX A6000) or another combination with about **192 GB of total VRAM** (for example 2x 96 GB). The backbone is about 138 GB, so 2x 80 GB (160 GB) is tight and was not tested. A single 80 GB or 141 GB GPU cannot hold the backbone.

- **Model:** [AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF), build `IQ2_XXS-Engram-Q3_K`, 7 shards `DeepSeek-V4.1-Flash-1214-GSQ-RCO-IQ2_XXS-Engram-Q3_K-00001-of-00007.gguf` … `-00007-of-00007.gguf` (222.88 GB). Base model [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214), MIT. The uncensored edit is already merged into the weights; the standalone LoRA is not loaded.
- **Inference:** [llama.cpp](https://github.com/ggml-org/llama.cpp) `llama-server` b13728 (CUDA, supports architecture `deepseek41`), `--jinja` with the chat template embedded in the GGUF.
- **UI:** [Open WebUI](https://github.com/open-webui/open-webui) 0.14, pre-wired to the local model.
- **Image:** `ghcr.io/prilojject/runpod-deepseek-v41-flash-webui:latest` (built by GitHub Actions from this repo).

## Quick start on RunPod

**Deploy:** https://console.runpod.io/deploy?template=rcjmzpav7l

1. Deploy the template on **4x 48 GB GPUs** (keep the 270 GB volume at `/workspace`).
2. Open **Connect → HTTP 8080**. The chat UI loads within a few minutes; the model appears in the model list after the first-boot download (~223 GB) and load. Restarts reuse the files in `/workspace`.
3. The first account you create becomes the **admin**. Sign up right away — later sign-ups need admin approval.

OpenAI-compatible API: **HTTP 8000**, `https://<POD_ID>-8000.proxy.runpod.net/v1`, model name `deepseek-v4.1-flash-1214-uncensored`. Set `LLAMA_API_KEY` to protect it.

```bash
curl https://<POD_ID>-8000.proxy.runpod.net/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"deepseek-v4.1-flash-1214-uncensored","messages":[{"role":"user","content":"Hello!"}],"reasoning_effort":"low"}'
```

Progress and logs: `/workspace/logs/status.txt`, `download.log`, `llama-server.log`, `open-webui.log` (web terminal or SSH).

## Environment variables

| Variable | Default | Meaning |
|---|---|---|
| `MODEL_REPO` | `AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF` | Hugging Face GGUF repo |
| `MODEL_REVISION` | `main` | Branch / tag / commit |
| `MODEL_BUILD` | `IQ2_XXS-Engram-Q3_K` | Build to download (7 root shards). Others: `IQ1_M` (231.47 GB), `IQ2_XS-Engram-Q2_K` (246.09 GB), `IQ2_XXS` (248.99 GB), `IQ2_XS` (292.17 GB), `Q2_K-Fast` (303.70 GB). Larger builds need more VRAM and a larger volume |
| `MODEL_INCLUDE` | `DeepSeek-V4.1-Flash-1214-GSQ-RCO-<MODEL_BUILD>-*-of-*.gguf` | Glob of the shard files (root of the repo only) |
| `EXPECTED_SHARDS` | `7` | llama-server starts only when this many shards are present |
| `CTX_SIZE` | `32768` | Context per chat slot |
| `PARALLEL` | `1` | Concurrent requests (slots) |
| `GPU_LAYERS` | `999` | Layers offloaded to the GPUs (`-ngl`) |
| `CACHE_TYPE_K` / `CACHE_TYPE_V` | `q8_0` / `q8_0` | KV cache type |
| `LAZY_MODE` | `auto` | `auto`/`on`: read the Engram table from disk on demand; `off`: keep it in RAM |
| `REASONING_EFFORT` | `low` | `low`, `high` or `max` (template default is `high`, slower). `default` keeps the template default. Override per request with `reasoning_effort` |
| `SAMPLING_ARGS` | `--temp 1.0 --top-p 1.0` | Default sampling |
| `CHAT_TEMPLATE_FILE` | empty | Optional external chat template; empty = template embedded in the GGUF |
| `LLAMA_API_KEY` | empty | Bearer key for port 8000 (Open WebUI is wired automatically) |
| `LLAMA_EXTRA_ARGS` | empty | Extra `llama-server` flags |
| `HF_TOKEN` | empty | Only needed for gated/private repos |

## Notes

- Reasoning model: it thinks before answering; the reasoning is returned separately (`reasoning_content`). The default `low` keeps replies fast; use `high`/`max` for hard problems and raise `max_tokens`.
- Text only in this template. The optional vision projector (`mmproj`, 0.97 GB) is not downloaded.
- The `IQ2_XXS` builds store some expert tensors as `IQ1_M`. An open llama.cpp issue (#35712) reports non-finite logits on GPU for fully IQ1 builds; the tested `IQ2_XXS-Engram-Q3_K` build generated normally on A40.
- Storage: the pod volume at `/workspace` must hold ~223 GB (template default 270 GB).
- Build: `.github/workflows/build.yml` builds the image on GitHub Actions (no GPU needed).

License: MIT (this repo). Model and software keep their own licenses (model: MIT).

Source and issues: https://github.com/prilojject/runpod-deepseek-v41-flash-webui
