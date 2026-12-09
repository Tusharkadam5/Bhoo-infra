# BhooMeter Private Self-Hosted AI Layout Inference (`infra/ai-inference/`)

Private, authenticated OpenAI-compatible inference deployment for **`AIL-022`**.

## Service Isolation (Keep SAM Separate)

BhooMeter runs three separate Python/AI runtimes on distinct ports and processes:

| Service | Directory | Port | Purpose |
| --- | --- | ---: | --- |
| **SAM Boundary Detection** | `ml-service/` | `8000` | Existing SAM satellite boundary segmentation (untouched) |
| **Deterministic Layout Engine** | `layout-engine/` | `8010` | Shapely / pyproj / OR-Tools CP-SAT / ezdxf geometry & CAD |
| **Self-Hosted Layout LLM** | `infra/ai-inference/` | `8020` | Private vLLM (`Qwen/Qwen3-32B` + XGrammar) for typed planning |

Never co-locate the self-hosted LLM inside `ml-service/` or share GPU memory budgets with SAM.

## Production Deployment (vLLM + XGrammar)

Recommended hardware from `AIL-005`:
- **FP8 (default):** `1× NVIDIA L40S 48 GB`, `Qwen/Qwen3-32B` (`Apache-2.0`), `--quantization fp8`, `--gpu-memory-utilization 0.90`.
- **BF16:** `1× NVIDIA A100/H100 80 GB`, `Qwen/Qwen3-32B`, `--quantization none`.

### 1. Prefetch Pinned Weights (Air-Gap Ready)

```bash
export VLLM_MODEL_REVISION="<pinned-huggingface-commit-sha>"
huggingface-cli download Qwen/Qwen3-32B \
  --revision "$VLLM_MODEL_REVISION" \
  --local-dir ./hf-cache/hub/models--Qwen--Qwen3-32B
```

### 2. Start Authenticated Private Container

```bash
export AI_LAYOUT_SELF_HOSTED_API_KEY="$(openssl rand -hex 32)"
export VLLM_MODEL_REVISION="<pinned-huggingface-commit-sha>"
export VLLM_QUANTIZATION="fp8"
export HF_HUB_OFFLINE="1"
docker compose -f infra/ai-inference/docker-compose.vllm.yml up -d
```

Kubernetes manifests with explicit `NetworkPolicy` (`egress: []`, ingress allowed only from `app: bhoometer-backend`) are provided in `infra/ai-inference/k8s-vllm-deployment.yaml`.

### 3. Verify Readiness, Auth & Schema Probe

```bash
# Unauthenticated /v1/models must fail with 401
curl -sS -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8020/v1/models

# Authenticated /v1/models confirms pinned model ID is served
curl -sS -H "Authorization: Bearer $AI_LAYOUT_SELF_HOSTED_API_KEY" \
  http://127.0.0.1:8020/v1/models

# Run BhooMeter AIL-005 / AIL-022 self-hosted benchmark
cd backend && npm run benchmark:ai-providers -- \
  --provider self-hosted \
  --model Qwen/Qwen3-32B
```

## Local Development Option (Ollama)

For local Apple Silicon / workstation smoke testing (`qwen3:14b` Q4_K_M — dev only, rejected for production accuracy/latency in `AIL-005`):
- Set `AI_LAYOUT_SELF_HOSTED_RUNTIME=ollama`, `AI_LAYOUT_SELF_HOSTED_BASE_URL=http://127.0.0.1:11434/v1`, `AI_LAYOUT_SELF_HOSTED_MODEL=qwen3:14b`.
- To test authenticated loopback inference against Ollama locally, front `127.0.0.1:11434` with `infra/ai-inference/nginx-ollama-auth-proxy.conf` on `127.0.0.1:8020`.
