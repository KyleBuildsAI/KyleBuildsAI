## AI agents and infrastructure

I built **[SandCastles](https://github.com/KyleBuildsAI/sandcastles-public)** to run teams of agents on local and cloud models. The orchestrator reviews the builder's work and can send it back for revision.

<p>
  <a href="https://kylebuildsai.github.io/sandcastles-public/#tour/multi-agents">
    <picture>
      <source media="(max-width: 640px)" srcset="assets/sandcastles-mobile.png">
      <img src="assets/sandcastles-agents.png" width="100%" alt="Open the SandCastles demo. An orchestrator, planner and builder complete a CSV export after one revision.">
    </picture>
  </a>
</p>

**[Follow the review](https://kylebuildsai.github.io/sandcastles-public/#tour/multi-agents)** in the read-only demo. The sample CSV contains only **25 of 48 matching rows**. [See the one-line fix](https://kylebuildsai.github.io/sandcastles-public/#tour/code).

[Agent loop](https://github.com/KyleBuildsAI/sandcastles-public/blob/61249fda3df5abd424f049d974785819b077828d/services/api/src/lib/multi-agents/executor.ts#L43-L136) / [Failure tests](https://github.com/KyleBuildsAI/sandcastles-public/blob/61249fda3df5abd424f049d974785819b077828d/services/api/src/__tests__/multi-agents-executor.test.ts#L425-L579) / [Model routing](https://github.com/KyleBuildsAI/sandcastles-public/blob/61249fda3df5abd424f049d974785819b077828d/services/api/src/lib/router.ts#L155-L198)

### Engineering decisions

**Agent reliability.** SandCastles once stopped a research agent for successfully fetching two different pages. I changed the [loop detector](https://github.com/KyleBuildsAI/sandcastles-public/blob/61249fda3df5abd424f049d974785819b077828d/services/api/src/lib/agents/loop-detector.ts#L97-L130) to flag repeated tool errors and added [regression tests](https://github.com/KyleBuildsAI/sandcastles-public/blob/61249fda3df5abd424f049d974785819b077828d/services/api/src/__tests__/loop-detector.test.ts#L131-L205) for both cases.

**Metering local inference.** A short question and a 30-page document each count as one request. In [Homelab AI Stack](https://github.com/KyleBuildsAI/homelab-ai-stack), my [Python gateway](https://github.com/KyleBuildsAI/homelab-ai-stack/blob/c548c84b204364c8c9ac18df626ae42f0fd9e878/gateway/router.py#L73-L145) tracks [requests and tokens separately](https://github.com/KyleBuildsAI/homelab-ai-stack/blob/c548c84b204364c8c9ac18df626ae42f0fd9e878/gateway/rate_limiter.py#L177-L256) per API key and logs latency and estimated cost.
