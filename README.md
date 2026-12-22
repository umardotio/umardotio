## Hi, I'm Umar

I build and operate production software with AI agents — and open-source the verification and reliability tooling I wish existed along the way.

Most of my work starts from a real operational bottleneck: an LLM draft that pulls an outdated fact, an agent that acts without checking live state, or a pipeline that looks great on demo inputs and breaks on real ones. I focus on the less glamorous layer that makes AI systems actually hold up in production — deterministic checks, evals, and human-in-the-loop guardrails.

### Lately, I've been working on

- **[`rag-audit`](https://github.com/umardotio/rag-audit)** — Open-source Python library & CLI that audits LLM and RAG outputs claim by claim against source spans and canonical verified facts, catching stale documents, contradictions, and unapproved commitments.
- **Multi-agent operational workflows** — Two-agent draft-and-verify loops where a second model independently pulls live numbers and red-teams recommendations before anything reaches a decision.
- **Grounded document & B2B AI pipelines** — Multi-stage extraction, hybrid retrieval, verified-facts currency, and held-out evaluation harnesses across messy real-world documents.
- **Evaluation & reliability harnesses** — Offline deterministic checks, held-out model comparisons, and CI gates so swapping models is a data-driven decision instead of guesswork.
- **Production consumer apps & internal systems** — End-to-end shipping, telemetry, release pipelines, and daily operations.

Everything I publish here is built to be cloned, run locally (including offline with zero API keys), pulled apart, and adapted across OpenAI, Anthropic, and Gemini.

### A bit about me

- **15+ years in enterprise software delivery** — taking complex systems from architecture and verification through release and production operations.
- Now an **Agentic Engineer & solo founder**, building production apps, B2B AI systems, and open-source reliability tooling.
- I write practical field notes and system breakdowns at **[umarraja.com](https://www.umarraja.com)** and share what I'm building on **[@umarraja](https://x.com/umarraja)**.

If you're working on applied AI, agent workflows, or LLM reliability — feel free to reach out or open an issue on [`rag-audit`](https://github.com/umardotio/rag-audit).
