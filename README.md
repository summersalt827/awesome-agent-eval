# Awesome Agent Eval

[![Check Links](https://github.com/summersalt827/awesome-agent-eval/actions/workflows/check-links.yml/badge.svg)](https://github.com/summersalt827/awesome-agent-eval/actions/workflows/check-links.yml)

> A curated, CI-checked list of **agent evaluation tools, benchmarks and methods** — everything you need to answer one question: *how do you know an AI agent is trustworthy?*

AI agents are moving from demos to production. But how to evaluate AI agents is still an open problem: benchmarks are young, safety checks are scattered, and most teams ship agents with no measurable trust layer. This list curates agent evaluation tools, agent benchmarks, evaluation methodologies, and audit practices in one place.

All links are periodically checked by CI — dead links get removed or fixed.

## Contents

- [Benchmarks](#benchmarks)
- [Evaluation Tools & Frameworks](#evaluation-tools--frameworks)
- [Security & Prompt Injection](#security--prompt-injection)
- [Observability & Tracing](#observability--tracing)
- [Trust & Audit](#trust--audit)
- [Methodologies](#methodologies)
- [Claude Code Skills Ecosystem](#claude-code-skills-ecosystem)
- [Contributing](#contributing)

## Benchmarks

Benchmarks and evaluation suites for measuring agent capability.

- [GAIA](https://huggingface.co/datasets/gaia-benchmark/GAIA) — General AI Assistants benchmark: real-world assistant tasks requiring multi-step reasoning.
- [SWE-bench](https://www.swebench.com/) — Real GitHub issues for evaluating software-engineering agents. See also [SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/).
- [AgentBench](https://github.com/THUDM/AgentBench) — Evaluating LLMs as agents across 8 environments.
- [τ-bench](https://github.com/sierra-research/tau-bench) — Agent–user interaction benchmark over tool-use and policy compliance.
- [τ²-bench](https://github.com/sierra-research/tau2-bench) — Follow-up to τ-bench: harder, tool-complex agent–user workflows with dual-control evaluation.
- [WebArena](https://webarena.dev/) — Realistic web environment for autonomous agent benchmarking.
- [OSWorld](https://github.com/xlang-ai/OSWorld) — Real computer environments (Ubuntu, Windows, macOS) for multimodal agents.
- [MLE-bench](https://github.com/openai/mle-bench) — Machine-learning engineering benchmark from Kaggle competitions.
- [Terminal-Bench](https://www.tbench.ai/) — Terminal command-line agent benchmark.
- [BrowseComp](https://openai.com/index/browsecomp/) — Browser-agent benchmark for locating hard-to-find information.
- [TheAgentCompany](https://the-agent-company.com/) — Office-work agent benchmark in a simulated software company.
- [SWE-Lancer](https://www.openai.com/index/swe-lancer/) — Real freelance software-engineering tasks with market pay rates.
- [Cybench](https://huggingface.co/datasets/cybench/cybench) — Cybersecurity capability benchmark for agents across CTF-style tasks.
- [WebWalker](https://github.com/Alibaba-NLP/WebWalker) — Multimodal web-agent benchmark with three exploration paradigms.
- [OfficeBench](https://github.com/zlwang-cs/OfficeBench) — Office-workflow agent benchmark: spreadsheets, email, documents.
- [AppWorld](https://github.com/stonybrooknlp/appworld) — Benchmark across 9 everyday apps for API-based agents.
- [WorkArena](https://github.com/ServiceNow/WorkArena) — Enterprise workflow tasks in ServiceNow for browser agents.
- [WindowsAgentArena](https://github.com/microsoft/WindowsAgentArena) — Microsoft's benchmark for Windows GUI agents.
- [ST-WebAgentBench](https://github.com/segev-shlomov/ST-WebAgentBench) — Shopify web-agent benchmark.
- [RE-Bench](https://github.com/METR/RE-Bench) — METR's AI R&D capability benchmark for autonomous research agents.
- [WebVoyager](https://github.com/MinorJerry/WebVoyager) — End-to-end web-agent benchmark with multimodal browsing tasks.
- [Mind2Web](https://huggingface.co/datasets/osunlp/Mind2Web) — Dataset of real-world web tasks for generalist web agents.

## Evaluation Tools & Frameworks

Tools and frameworks for building your own agent evaluation.

- [promptfoo](https://www.promptfoo.dev/) — CLI and library for LLM/agent eval: red-teaming, regression tests, custom metrics.
- [DeepEval](https://github.com/confident-ai/deepeval) — Pytest-like framework for LLM evaluation with 14+ metrics.
- [OpenAI Evals](https://github.com/openai/evals) — Framework for writing and running eval suites.
- [LangSmith](https://www.langchain.com/langsmith) — Tracing, datasets, and evals for LLM apps and agents.
- [Braintrust](https://www.braintrust.dev/) — Evals, logging, and prompt playground for production AI.
- [Ragas](https://github.com/explodinggradients/ragas) — RAG pipeline evaluation metrics.
- [Inspect](https://inspect.ai-safety-institute.org.uk/) — UK AISI's open framework for large-scale AI safety evaluations.
- [garak](https://github.com/NVIDIA/garak) — LLM vulnerability scanner: probes for jailbreaks, hallucinations, and data leaks.
- [OpenHands](https://github.com/All-Hands-AI/OpenHands) — Agent platform with an evaluation harness for SWE-style tasks.
- [Opik](https://github.com/comet-ml/opik) — Comet's open-source LLM observability and evaluation platform.
- [Weave](https://weave.wandb.ai/) — W&B's toolkit for tracing and evaluating LLM applications.
- [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) — EleutherAI's framework for few-shot evaluation of language models.
- [LightEval](https://github.com/huggingface/lighteval) — Hugging Face's lightweight evaluation suite.
- [TruLens](https://github.com/truera/trulens) — TruEra's tracing and feedback functions for LLM apps.
- [Deepchecks](https://github.com/deepchecks/deepchecks) — Open-source LLM and ML validation with rule-based and model-based metrics.
- [Athina](https://github.com/athina-ai/athina-evals) — Eval platform with an open-source metrics library.
- [EvalGen](https://github.com/EvalGen/EvalGen) — MIT research tool: LLM-assisted evaluation-criteria generation.
- [AutoRAG](https://github.com/Marker-Inc-Korea/AutoRAG) — AutoML-style RAG pipeline optimization driven by evals.
- [uptrain](https://github.com/uptrain-ai/uptrain) — LLM evaluation and refinement framework with 40+ checks.
- [SWE-agent](https://github.com/SWE-agent/SWE-agent) — Classic coding-agent framework with an eval harness for SWE tasks.
- [OpenEvals](https://github.com/langchain-ai/openevals) — LangChain's library of LLM-as-judge and code-based evaluators.
- [Vivaria](https://github.com/METR/vivaria) — METR's platform for running large-scale agent evaluations.
- [E2B](https://github.com/e2b-dev/E2B) — Cloud sandboxes for running agent evaluations safely.
- [Skyvern](https://github.com/Skyvern-AI/skyvern) — Browser agents with task evaluation built in.

## Security & Prompt Injection

Detecting and defending against adversarial inputs.

- [Lakera Guard](https://www.lakera.ai/) — Prompt-injection and content-safety detection API.
- [Prompt Guard](https://huggingface.co/meta-llama/Prompt-Guard-86M) — Meta's model for detecting prompt injection and jailbreaks.
- [Llama Guard](https://huggingface.co/meta-llama/Llama-Guard-3-8B) — Meta's input/output safety classifier for agent conversations.
- [Rebuff](https://github.com/protectai/rebuff) — Self-hardening prompt-injection detector.
- [mcp-security-scan](https://github.com/NHTanvir/mcp-security-scan) — CLI for finding prompt injection and broad permissions in MCP servers.
- [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) — NVIDIA's programmable guardrails for LLM applications.
- [Guardrails AI](https://github.com/guardrails-ai/guardrails) — Validation framework for structured LLM outputs.
- [AgentDojo](https://github.com/ethz-spylab/agentdojo) — Environment and benchmark for prompt-injection defenses.
- [LLM Guard](https://github.com/protectai/llm-guard) — Protect AI's input/output sanitization toolkit.
- [Azure AI Content Safety](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview) — Jailbreak and prompt-shield detection API.
- [Gandalf](https://gandalf.lakera.ai/) — Lakera's prompt-injection game; a hands-on training ground for injection defenses.
- [OWASP LLM Top 10](https://genai.owasp.org/) — Threat taxonomy for LLM applications.

## Observability & Tracing

See what your agent actually does in production.

- [Langfuse](https://langfuse.com/) — Open-source LLM observability: traces, evals, and prompt management.
- [Phoenix](https://phoenix.arize.com/) — Arize's open-source AI observability and evaluation.
- [Helicone](https://www.helicone.ai/) — LLM gateway with logging, caching, and analytics.
- [AgentOps](https://www.agentops.ai/) — Agent monitoring, replay, and compliance tooling.
- [OpenTelemetry GenAI Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/) — Open standard for tracing LLM and agent calls.
- [LiteLLM](https://github.com/BerriAI/litellm) — Model gateway with spend tracking and call logging.
- [Portkey](https://portkey.ai/) — AI gateway with observability, guardrails, and evals.
- [Datadog LLM Observability](https://www.datadoghq.com/product/llm-observability/) — Enterprise LLM and agent monitoring.

## Trust & Audit

Projects focused on verifiable trust for agent systems.

- [sprite-trust-inspector](https://github.com/summersalt827/sprite-trust-inspector) — Personal agent on Fly.io Sprites that inspects other agents for leaks, broken connectors, and unsafe patterns.
- [meridian-pay-kb](https://github.com/summersalt827/meridian-pay-kb) — Enterprise knowledge brain with sub-question RBAC and zero-leak retrieval.
- [codegeist-audit-qa](https://github.com/summersalt827/codegeist-audit-qa) — Audit-grade knowledge Q&A for Confluence with teamwork-graph context.
- [hireable-agents](https://github.com/summersalt827/hireable-agents) — Evidence-cited trust & readiness checker for agentic websites: 11 checks, runs in-browser.
- [HumanLayer](https://github.com/humanlayer/humanlayer) — Human-approval gates for high-stakes agent actions.
- [NeoMundi Evidence Gateway](https://github.com/neomundi-io/neomundi-evidence-gateway) — Checks the integrity of exported AI runtime evidence archives against a published specification and conformance corpus.

## Methodologies

Practices and disciplines for agent evaluation — the "how", not just the "what".

- [337-assertion eval discipline](https://github.com/summersalt827/multi-agent-workflow) — Tamper-evident assertion suites as the backbone of agent verification ("WorkBuddy builds, Claude Code verifies, the human decides").
- **Three-role corpus tuning matrix** — Calibrate evaluation thresholds with a three-role scoring matrix; keep safety margin below the block threshold.
- **Buried-constraint experiments** — Deliberately planted constraints to test whether an agent notices what it should.
- **Forgetting-detection eval** — Test whether an agent remembers what it must remember across sessions (negative triggers: things that *should* happen but didn't).
- **Agent autonomy prerequisites** — Durable principles, measurable goals, and empirical checking (`/design-principles`, `/project-goals`, `/empirical-research`) as the three dimensions of evaluating whether an agent can be trusted to act autonomously.
- [Building effective agents](https://www.anthropic.com/research/building-effective-agents) — Anthropic: workflows vs agents, and keeping it simple.
- [Claude Code best practices](https://www.anthropic.com/engineering/claude-code-best-practices) — Anthropic's engineering practices for agentic coding.
- [A practical guide to building agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) — OpenAI's guide to planning agent systems.

## Claude Code Skills Ecosystem

Skills and plugins for agent evaluation workflows.

- [awesome-claude-skills](https://github.com/NHTanvir/awesome-claude-skills) — Curated list of Claude Agent Skills.
- [awesome-claude-plugins](https://github.com/NHTanvir/awesome-claude-plugins) — Curated list of Claude Code plugins.
- [multi-agent-workflow](https://github.com/summersalt827/multi-agent-workflow) — Build/verify/decide pipeline: WorkBuddy writes, Claude Code verifies, the human decides.
- [Anthropic Skills](https://github.com/anthropics/skills) — Official Anthropic skill library.
- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — Curated Claude Code resources list.
- [awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) — Curated Claude Code subagent list.

## Contributing

PRs welcome. Guidelines:

1. One item per line, linked with a one-line description.
2. The tool must be usable today (no vaporware, no "coming soon").
3. Prefer open-source; paid tools are fine if they are a de-facto standard.
4. Keep descriptions factual — this is an evaluation list, evaluate honestly.

CI checks all links periodically. If you see a dead link, open an issue or PR.

## License

[CC0-1.0](LICENSE)
