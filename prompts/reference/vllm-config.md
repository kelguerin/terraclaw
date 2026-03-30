# vLLM & Inference Server Reference

## Why vLLM

- TGI (Text Generation Inference) entered **maintenance mode in December 2025**. HuggingFace recommends vLLM or SGLang for new deployments.
- vLLM provides an **OpenAI-compatible API** out of the box (`/v1/chat/completions`, `/v1/completions`, `/v1/models`), which means Open WebUI and any OpenAI SDK-compatible client works without modification.
- PagedAttention: 19-27% GPU memory reduction vs naive KV cache.
- Up to 24× higher throughput than TGI under high concurrency.

---

## Docker Configuration

### Single GPU (7-8B models)

```bash
docker run -d --gpus all --shm-size 16g \
  --restart unless-stopped \
  --name vllm \
  -p 8000:8000 \
  -v /opt/models:/root/.cache/huggingface \
  -e HUGGING_FACE_HUB_TOKEN=$HF_TOKEN \
  vllm/vllm-openai:latest \
  --model meta-llama/Llama-3.1-8B-Instruct \
  --dtype auto \
  --max-model-len 8192 \
  --gpu-memory-utilization 0.90 \
  --port 8000
```

### Multi-GPU (70B models, 8× GPU)

```bash
docker run -d --gpus all --shm-size 32g --ipc=host \
  --restart unless-stopped \
  --name vllm \
  -p 8000:8000 \
  -v /opt/models:/root/.cache/huggingface \
  -e HUGGING_FACE_HUB_TOKEN=$HF_TOKEN \
  vllm/vllm-openai:latest \
  --model meta-llama/Llama-3.1-70B-Instruct \
  --dtype bfloat16 \
  --max-model-len 16384 \
  --gpu-memory-utilization 0.90 \
  --tensor-parallel-size 8 \
  --port 8000
```

### With Quantization (AWQ)

```bash
docker run -d --gpus all --shm-size 16g \
  --restart unless-stopped \
  --name vllm \
  -p 8000:8000 \
  -v /opt/models:/root/.cache/huggingface \
  vllm/vllm-openai:latest \
  --model TheBloke/Llama-2-70B-Chat-AWQ \
  --dtype auto \
  --quantization awq \
  --max-model-len 4096 \
  --gpu-memory-utilization 0.90 \
  --tensor-parallel-size 8 \
  --port 8000
```

---

## Key vLLM Parameters

| Parameter | Default | Notes |
|-----------|---------|-------|
| `--model` | required | HuggingFace model ID or local path |
| `--dtype` | `auto` | `auto`, `float16`, `bfloat16`. Use `bfloat16` for A100/H100. |
| `--max-model-len` | model default | Max sequence length. Reduce to save GPU memory. |
| `--gpu-memory-utilization` | `0.9` | Fraction of GPU memory for KV cache. Lower if OOM. |
| `--tensor-parallel-size` | `1` | Must equal number of GPUs in the instance. |
| `--quantization` | none | `awq`, `gptq`, `fp8`, `bitsandbytes` |
| `--port` | `8000` | Serve port |
| `--max-num-seqs` | `256` | Max concurrent sequences. Reduce if OOM. |
| `--enforce-eager` | false | Disable CUDA graphs. Use if OOM during warmup. |

---

## EC2 User Data Script

This is the canonical user data script that should be generated in a `templatefile()` or inline `user_data` block:

```bash
#!/bin/bash
set -euo pipefail

# Log everything for debugging
exec > >(tee /var/log/user-data.log) 2>&1

# --- Fetch config from SSM Parameter Store ---
REGION=$(curl -s http://169.254.169.254/latest/meta-data/placement/region)
CONFIG=$(aws ssm get-parameter \
  --name "${ssm_parameter_name}" \
  --region "$REGION" \
  --query 'Parameter.Value' \
  --output text)

MODEL_ID=$(echo "$CONFIG" | jq -r '.model_id')
DTYPE=$(echo "$CONFIG" | jq -r '.dtype // "auto"')
MAX_MODEL_LEN=$(echo "$CONFIG" | jq -r '.max_model_len // "8192"')
GPU_MEM_UTIL=$(echo "$CONFIG" | jq -r '.gpu_memory_utilization // "0.90"')
TP_SIZE=$(echo "$CONFIG" | jq -r '.tensor_parallel_size // "1"')
QUANTIZATION=$(echo "$CONFIG" | jq -r '.quantization // ""')

# --- Fetch HF token from Secrets Manager (if configured) ---
HF_TOKEN_FLAG=""
%{ if hf_secret_arn != "" }
HF_TOKEN=$(aws secretsmanager get-secret-value \
  --secret-id "${hf_secret_arn}" \
  --region "$REGION" \
  --query 'SecretString' \
  --output text)
HF_TOKEN_FLAG="-e HUGGING_FACE_HUB_TOKEN=$HF_TOKEN"
%{ endif }

# --- Mount model cache volume ---
# The second EBS volume (model cache) appears as nvme1n1 on Nitro instances
if [ -b /dev/nvme1n1 ]; then
  mkfs -t xfs /dev/nvme1n1 2>/dev/null || true
  mkdir -p /opt/models
  mount /dev/nvme1n1 /opt/models
fi

# --- Install NVIDIA container toolkit ---
curl -fsSL https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo | \
  tee /etc/yum.repos.d/nvidia-container-toolkit.repo
yum install -y nvidia-container-toolkit
nvidia-ctk runtime configure --runtime=docker
systemctl restart docker

# --- Build vLLM command ---
VLLM_ARGS="--model $MODEL_ID --dtype $DTYPE --max-model-len $MAX_MODEL_LEN"
VLLM_ARGS="$VLLM_ARGS --gpu-memory-utilization $GPU_MEM_UTIL"
VLLM_ARGS="$VLLM_ARGS --tensor-parallel-size $TP_SIZE"
VLLM_ARGS="$VLLM_ARGS --port 8000"

if [ -n "$QUANTIZATION" ]; then
  VLLM_ARGS="$VLLM_ARGS --quantization $QUANTIZATION"
fi

# --- Start vLLM ---
docker run -d --gpus all --shm-size 16g \
  --restart unless-stopped \
  --name vllm \
  -p ${inference_port}:8000 \
  -v /opt/models:/root/.cache/huggingface \
  $HF_TOKEN_FLAG \
  vllm/vllm-openai:latest \
  $VLLM_ARGS

echo "vLLM starting with model: $MODEL_ID"
```

### SSM Parameter Format

Store vLLM config as JSON in SSM Parameter Store:

```json
{
  "model_id": "meta-llama/Llama-3.1-8B-Instruct",
  "dtype": "auto",
  "max_model_len": 8192,
  "gpu_memory_utilization": "0.90",
  "tensor_parallel_size": 1,
  "quantization": ""
}
```

This lets you change model config without redeploying infrastructure — just update the SSM parameter and cycle the instance.

---

## Health Checks

vLLM exposes a health endpoint at `/health` (returns 200 when ready). Use this for:
- **NLB target group health check**: HTTP, path `/health`, port 8000
- **ASG health check**: rely on the NLB target group health (set `health_check_type = "ELB"` on the ASG when using target groups)

**Important**: First health check won't pass until the model is loaded. For 7B models this takes 5-10 minutes; for 70B, 20-40 minutes. Set `health_check_grace_period = 900` (15 min) for 7B, `1800` (30 min) for 70B.

---

## Monitoring Metrics

vLLM exposes Prometheus metrics at `/metrics`. Key metrics:

| Metric | What it tells you |
|--------|------------------|
| `vllm:gpu_cache_usage_perc` | KV cache utilization — if consistently > 95%, increase GPU memory or reduce `max-model-len` |
| `vllm:num_requests_waiting` | Queue depth — if growing, you need more instances |
| `vllm:num_requests_running` | Active requests — baseline for capacity planning |
| `vllm:time_to_first_token_seconds` | TTFT latency — user-perceived "thinking" time |
| `vllm:e2e_request_latency_seconds` | End-to-end latency |
| `vllm:avg_generation_throughput_toks_per_s` | Tokens/sec throughput |

For CloudWatch integration, use the CloudWatch agent with Prometheus scraping:
- Install CW agent on the GPU instance
- Configure it to scrape `http://localhost:8000/metrics`
- Publish to a custom namespace like `Terraclaw/Inference`

---

## Open WebUI Configuration

Open WebUI connects to vLLM's OpenAI-compatible API. Key environment variables:

```
OPENAI_API_BASE_URL=http://{internal-nlb-dns}:8000/v1
OPENAI_API_KEY=not-needed          # vLLM doesn't require a key by default
WEBUI_AUTH=false                    # Auth handled by ALB+Cognito, not Open WebUI
ENABLE_SIGNUP=false                 # No self-registration
```

For multiple models, use comma-separated base URLs:
```
OPENAI_API_BASE_URLS=http://nlb-model-a:8000/v1,http://nlb-model-b:8000/v1
```

Open WebUI auto-discovers available models by calling `/v1/models` on each endpoint.
