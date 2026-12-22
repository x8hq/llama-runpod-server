# runpod-llama-server

Docker image for RunPod that serves Hugging Face GGUF models with llama.cpp. Minimal, with CUDA; the model is downloaded at startup, which suits disposable pods.

## Tags

Each tag has the settings for one model built in, from `models/<tag>.env`.

| Tag | Model | GPU |
|---|---|---|
| `qwen4` | Huihui Qwen4-35B-A3B abliterated, UD-Q5_K_XL, vision | 48 GB |

To add a model, create `models/<tag>.env` and add `<tag>` to the matrix in `.github/workflows/build.yml`. There is no `latest` tag. After a successful build on `main`, older images are deleted, with their commit tags.

## RunPod template

- Image: `ghcr.io/x8hq/runpod-llama-server:qwen4`
- GPU: A40 or RTX A6000 (48 GB)
- CUDA version filter: 12.8 and everything newer
- Container disk: 60 GB
- Volume disk: 0
- HTTP port: 8080

The image contains CUDA 12.8.1 and needs a host driver that supports CUDA 12.8 or newer, including 13.x. Keep the `server-cuda12` base: `server-cuda13` requires CUDA 13.5 or newer.

### Environment variables

```
LLAMA_API_KEY={{ RUNPOD_SECRET_LLAMA_KEY }}
HF_TOKEN={{ RUNPOD_SECRET_HF_TOKEN }}
```

Any variable from `models/<tag>.env` can be overridden in the template. When changing `MODEL_REPO`, also set `MODEL_DIR` and the `MMPROJ_*` variables to match; set `MMPROJ_REPO` to an empty value for text-only models. `MODEL_FILE` is optional; without it the first `.gguf` in `MODEL_DIR` is loaded and the other shards follow.

`LLAMA_API_KEY` is required; the container exits at startup without it. Fast Hugging Face downloads are on by default through `HF_XET_HIGH_PERFORMANCE=1`; set it to `0` if a pod runs short on CPU or memory while downloading.

`HF_TOKEN` is optional for public models and required for private or gated ones; a read token is enough.

### Start command

Leave it empty to use `START_ARGS` from `models/<tag>.env`. A start command set in the template replaces `START_ARGS` completely, so copy the whole line from that file before changing it.

| Context | How | What each slot gets |
|---|---|---|
| Split (built in) | `START_ARGS` as it is | a fixed 384K (393216 tokens) |
| Shared | `START_ARGS` with `--kv-unified` added after `-np 2` | up to the full 768K, both slots draw from the same pool |

For speed, prefer split context: the slots do not share a cache, so a long chat in one should not slow down the other. With a single request and an empty second slot, both should run at about the same speed. Use shared context only when one chat needs more than 384K. This follows from how llama.cpp handles the cache and has not been benchmarked; compare `predicted_per_second` and `prompt_per_second` in the `timings` field of a response to measure it.

Both use q8_0 KV for both the main and the MTP draft cache, vision projector loaded from `MMPROJ_REPO`. Fits a 48 GB A40 with UD-Q5_K_XL.

If the load runs out of VRAM, lower `-c` to `524288`. For the full `1048576` context, drop `--spec-type`, `--spec-draft-n-max` and the `--spec-draft-type-*` flags.

Without `--host` and `--port` in the start command the server listens on `0.0.0.0:8080`.

## Files

| Path | What it is |
|---|---|
| `Dockerfile` | llama.cpp server plus the Hugging Face downloader |
| `image/start.sh` | downloads the model, then runs the server |
| `image/log.awk` | makes the log lines short and even |
| `models/` | the settings of each tag |
| `.github/` | builds the image and deletes old ones |

## License

MIT, see [LICENSE](LICENSE). Models are downloaded at startup and keep their own licenses.
