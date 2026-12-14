# Kyle | AI Engineer

I build AI systems in Python and TypeScript. My work focuses on multi-agent systems, computer vision, and the infrastructure behind model inference.

### [AI Factory Floor](https://github.com/KyleBuildsAI/ai-factory-floor) · Multi-agent orchestration

I built a visual workspace where you can follow a prompt from plan to final answer. A manager agent assigns subtasks to specialists and combines their outputs. Convex stores the task state, and a PixiJS interface shows each handoff as it happens.

[Task planning](https://github.com/KyleBuildsAI/ai-factory-floor/blob/main/convex/factory/agentOperations.ts#L155-L236) · [Result synthesis](https://github.com/KyleBuildsAI/ai-factory-floor/blob/main/convex/factory/agentOperations.ts#L365-L411)

### [Homelab AI Stack](https://github.com/KyleBuildsAI/homelab-ai-stack) · LLM infrastructure

I built a Python gateway for serving local models with LiteLLM and Ollama. A short chat and a long document can each count as one request, so the gateway tracks both requests and tokens per minute for each API key. It also logs latency and estimated cost.

[Request handling](https://github.com/KyleBuildsAI/homelab-ai-stack/blob/main/gateway/router.py#L74-L145) · [Redis rate limits](https://github.com/KyleBuildsAI/homelab-ai-stack/blob/main/gateway/rate_limiter.py#L177-L226)
