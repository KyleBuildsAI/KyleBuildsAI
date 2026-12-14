# Kyle | AI Engineer

I build AI systems in Python and TypeScript. My work focuses on multi-agent systems, computer vision, and the infrastructure behind model inference.

### [AI Factory Floor](https://github.com/KyleBuildsAI/ai-factory-floor) · Multi-agent orchestration

I built a visual workspace where you can follow a prompt from plan to final answer. A manager agent assigns subtasks to specialists and combines their outputs. Convex stores the task state, and a PixiJS interface shows each handoff as it happens.

[Task planning](https://github.com/KyleBuildsAI/ai-factory-floor/blob/main/convex/factory/agentOperations.ts#L155-L236) · [Result synthesis](https://github.com/KyleBuildsAI/ai-factory-floor/blob/main/convex/factory/agentOperations.ts#L365-L411)

### [Depth Stream](https://github.com/KyleBuildsAI/depth-stream) · Computer vision

I built a FastAPI service that turns a single image into a relative depth map using Depth Anything V2. It caches models by size and supports half-precision inference on CUDA. To compare latency across model sizes, the benchmark runs three warmups and times 20 predictions per model.

[PyTorch inference](https://github.com/KyleBuildsAI/depth-stream/blob/main/depth_stream/estimator.py#L16-L64) · [Model cache](https://github.com/KyleBuildsAI/depth-stream/blob/main/depth_stream/models.py#L19-L50) · [Latency benchmark](https://github.com/KyleBuildsAI/depth-stream/blob/main/scripts/benchmark.py#L24-L58)

### [Homelab AI Stack](https://github.com/KyleBuildsAI/homelab-ai-stack) · LLM infrastructure

I built a Python gateway for serving local models with LiteLLM and Ollama. A short chat and a long document can each count as one request, so the gateway tracks both requests and tokens per minute for each API key. It also logs latency and estimated cost.

[Request handling](https://github.com/KyleBuildsAI/homelab-ai-stack/blob/main/gateway/router.py#L74-L145) · [Redis rate limits](https://github.com/KyleBuildsAI/homelab-ai-stack/blob/main/gateway/rate_limiter.py#L177-L226)
