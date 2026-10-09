---
name: full-doc-audit
description: Full 94-section, research-backed audit and update of docs/readme.md in the AI Models Matrix project. Use when asked to do a full documentation update, full audit, or "update everything" pass across the readme, as opposed to adding or fixing a single entry. Adds mandatory discovery sweeps for brand-new models/tools, a New Candidate Queue, and a Section Confirmation Log with a Completeness Assertion — not just refreshing existing rows.
---

You are updating the AI Models Matrix at `docs/readme.md` with the latest publicly available information.

Compute today's date (YYYY-MM-DD) and the current year before starting, and use them everywhere below instead of any placeholder.

## Mission

Perform a full, research-backed update of `docs/readme.md` using only official sources (see Verification Sources in `CLAUDE.md`).

Do not only refresh existing rows. For every category, actively look for newly released models, tools, services, SDKs, frameworks, pricing plans, and benchmark changes that belong in that section.

**Do NOT commit.** Edit files only.

---

## TOC → 92-Section Mapping (for reference)

| README TOC Section | Skill Sections | Description |
|-------------------|----------------|-------------|
| **Models 🧠** | | |
| Frontier Models 🚀 | 3 | Frontier Models table |
| Model Specifications 📋 | 4-10 | Output Tokens, Cached Pricing, Speed, Cutoffs, Multilingual, Structured Output, Regional |
| Open-Source Models 🆓 | 11 | Free-Source (Open-Source) Models table |
| Coding Models 💻 | 14-17 | SWE-bench, Commercial Coding, Open-Source Coding, CLI by Language |
| Reasoning Models 🧠 | 18-20 | AIME Leaderboard, Reasoning Details, Use Cases |
| Multimodal Models 🎨 | 21-24 | Leading Multimodal, Vision, Audio/Video, Image Generation |
| Hardware Requirements 🖥️ | 12-13 | Quick Reference, By Hardware Tier |
| **Development Tools 🛠️** | | |
| IDEs 💻 | 29-33 | Agentic IDEs, Native Editors, VS Code Forks, Cursor Alternatives, Web IDEs |
| CLI Tools 🖥️ | 34-36 | Autonomous Coding Agents, Assisted CLI, Terminal Enhancers (CLI by Language & Multi-Use merged into 17) |
| IDE Add-ons 🧩 | 37-39 | Universal, VS Code Specific, JetBrains Specific |
| API Providers 🔌 | 40-47 | Model Labs, Unified APIs, Model Routers, Budget Aggregators, GPU Clouds, Inference Clouds, Hosted Open Source, Free Tier |
| **Automation 🤖** | | |
| Browser Automation 🌐 | 48-50 | Standalone AI Browsers, Browser Extensions, Developer Libraries |
| Agent Platforms 🧩 | 51-55 | Cloud Automation, Cloud Sandbox, Local Machine, Browser-Only, Multi-Agent Platforms |
| Desktop Automation 🖥️ | 53 | Local Machine / Physical Computer Use |
| **Guides 📚** | | |
| Getting Started 🚀 | 74 | Getting Started / Model Recommendations |
| Model Selection Guide 🎯 | 74 | (same as Getting Started) |
| Self-Hosting Guide 🖥️ | 77 | Self-Hosting Guide |
| Cost Analysis 💰 | 78-81 | Subscription (Chat Apps), Subscription (Coding), Model Pricing Comparison, Self-Hosting vs API |
| Comprehensive Benchmark Reference 📈 | 25-28 | Full Benchmark Table, FrontierMath, Limited Availability Notes, Glossary |
| **AI Infrastructure 🏗️** | | |
| Embedding & Reranking 🧲 | 57-58 | Embedding Models, Reranking Models |
| Video Generation Models 🎬 | 59 | Video Generation Models |
| Speech & TTS Models 🔊 | 60-65 | Speech Arena, TTS Proprietary, TTS Open Source, STT, TTS Pricing, Use-Case Recs |
| AI Safety & Guardrails 🛡️ | 66 | AI Safety & Guardrails |
| RAG Frameworks 🗂️ | 67 | RAG Frameworks |
| Fine-tuning Platforms ⚙️ | 68 | Fine-tuning Platforms |
| Evaluation & Observability 📊 | 69 | Evaluation & Observability |
| MCP Ecosystem 🔌 | 70 | MCP Ecosystem / Popular MCP Servers |
| Agent Skills & Registries 🎯 | 71 | Agent Skills & Registries (skills.sh) |
| Model Routers & Load Balancers 🔀 | 72 | Model Routers & Load Balancers |
| Small Language Models (SLMs) 📱 | 73 | SLMs table |
| **Reference 📖** | | |
| Glossary 📖 | 82 | Glossary |
| Comparison Tables 📊 | 83-87 | Sort by Latest Update, Release Windows, Sort by Price, Sort by Performance, Sort by Context |
| Data Sources 📚 | 88-90 | Primary Sources, Benchmark Sources, Verification Methodology |
| Supplemental agent & CLI notes 📎 | 91 | Supplemental agent & CLI notes |
| License | 92 | License |

---

## Step 0 — Initialize section todo list

Before starting, create a todo list with EVERY section listed in Step 6 (sections 1 through 92). Mark all as `pending`. As you work through each section, change its status to `in_progress` then `completed`. Do NOT finish until every section is `completed`.

Add a second list named **New Candidate Queue** with these buckets:
- Models
- Development Tools
- API Providers
- Automation
- Guides
- AI Infrastructure
- Reference and Data Sources

When online research finds a candidate, add it to the matching bucket with its official source URL and target README section. Before editing, mark each candidate as one of:
- `ADDED` if it was inserted into docs/readme.md
- `UPDATED` if it changed an existing row or paragraph
- `REJECTED` if it was not eligible, with the reason such as duplicate, unofficial source, not public, announced only, no documented API, or wrong section

---

## Step 1 — Read current state

Before researching, read the docs/readme.md header to find:
- The current "Last Updated" badge date (search for `Last%20Updated`)
- The current "Document Version" field
- The current Highlights section

Only research changes since that date. Use today's date for new markers (any entry dated within 30 days of today).

---

## Step 2 — Research ALL sections below (run searches in parallel where possible)

Search for official announcements, release notes, and pricing pages published since the Last Updated date. A section is not complete until you have searched for both:
- updates to existing entries
- new eligible entries that are not currently in docs/readme.md

### Mandatory discovery sweeps

Run these broad sweeps before the section-by-section searches. They are meant to find new entries, not just changes to existing README rows.

- Search official release pages and docs for: OpenAI, Anthropic, Google DeepMind, Google AI for Developers, xAI, Mistral AI, Meta AI, Microsoft AI, Alibaba Qwen, DeepSeek, Moonshot AI, Zhipu AI, Cohere, MiniMax, Nvidia, IBM, Liquid AI, Stability AI, Black Forest Labs, Runway, Pika, Luma, Kling, ElevenLabs, Cartesia, Deepgram, Hume, Speechmatics.
- Search official changelogs and docs for: Cursor, Windsurf, Kiro, Zed, Replit, Bolt, Lovable, v0, Firebase Studio, GitHub Copilot, JetBrains Junie, Cline, Roo Code, Continue, Aider, OpenHands, Goose, Codex CLI, Gemini CLI.
- Search official provider docs for: OpenRouter, LiteLLM, Portkey, Together AI, Fireworks AI, Groq, Cerebras, DeepInfra, Predibase, Replicate, Hugging Face, Modal, RunPod, Lambda, Vast.ai, Baseten, Cloudflare Workers AI, NVIDIA NIM.
- Search official automation and agent docs for: Browserbase Stagehand, browser-use, Playwright MCP, Chrome DevTools MCP, Cloudflare Browser Run, Browserless, Airtop, E2B, Devin, Manus, OpenHands Cloud, AWS Bedrock AgentCore, OpenAI Agents SDK, Google ADK, LangGraph, AutoGen, CrewAI, Dify, n8n, **Grok Bot, OpenAI Workspace Agents, Vercel Sandbox, Perplexity Comet, Dia browser, Amazon Nova Act, Project Mariner, Convergence Proxy, Skyvern, OpenHands Agent Canvas, Agent TARS, UI-TARS Desktop, Simular, Open Interpreter, Khoj, Microsoft Agent Framework, Smolagents, C3 Code, AI SDK, Vercel eve, Mastra, Genkit**.
- Search official infrastructure docs for: Voyage AI, Cohere Embed/Rerank, Jina AI, BAAI, Qwen embeddings, IBM Granite embeddings, LlamaIndex, LangChain, RAGFlow, Dify, Unsloth, Axolotl, OpenPipe, Together fine-tuning, LangSmith, Langfuse, Braintrust, Helicone, Arize Phoenix, Ragas, OpenTelemetry AI, Model Context Protocol, official MCP registry, skills.sh.

For each sweep, add every plausible new candidate to the New Candidate Queue before deciding whether it belongs in README.

### Section 1: Header & Metadata
- Search: `"AI model releases <YEAR>"` for Highlights updates

### Section 2: Top Models by Category
- Search: `"best AI model coding reasoning open source <YEAR> leaderboard"`

### Section 3: Frontier Models table
- Search: `"new frontier AI model released <YEAR> site:openai.com OR site:anthropic.com OR site:deepmind.google"`
- Search: `"GPQA Diamond benchmark latest <YEAR>"`
- Search: `"SWE-bench Verified leaderboard latest <YEAR>"`
- Search: `"Chatbot Arena Elo latest <YEAR>"`

### Section 4: Output Token Limits
- Search: `"new AI model context window output tokens <YEAR>"`

### Section 5: Cached & Batch Pricing
- Search: `"API pricing cached tokens discount <YEAR> site:openai.com OR site:anthropic.com OR site:ai.google.dev"`

### Section 6: Speed & Latency
- Search: `"AI model inference speed latency benchmark tok/s <YEAR> artificialanalysis"`

### Section 7: Training Data Cutoffs
- Search: `"AI model knowledge cutoff <YEAR> site:openai.com OR site:anthropic.com"`

### Section 8: Multilingual Support
- Search: `"AI model multilingual languages support <YEAR>"`

### Section 9: Structured Output & Function Calling
- Search: `"AI model structured output function calling <YEAR>"`
- Monitor only: Static 2-row table; rarely changes unless new model capability announced

### Section 10: Regional Availability
- Search: `"AI model API availability region <YEAR>"`

### Section 11: Free-Source Models table
- Search: `"new open source LLM released <YEAR> site:huggingface.co"`
- Search: `"new open weights model released <YEAR>"`

### Section 12-13: Hardware Requirements
- Search: `"GPU VRAM requirements running LLM <YEAR>"`
- Search: `"new GPU consumer price <YEAR>"`
- Monitor only: GPU prices/notes updated when new consumer GPUs launch (e.g., RTX 5090 note added 2026)

### Section 14: SWE-bench Verified Leaderboard
- Search: `"SWE-bench Verified leaderboard latest results <YEAR>"`

### Section 15: Commercial Coding Models
- Search: `"new commercial coding AI model released <YEAR>"`

### Section 16: Open-Source Coding Models
- Search: `"new open source coding LLM released <YEAR>"`

### Section 17: CLI by Programming Language
- Search: `"AI coding tool language support <YEAR>"`

### Section 18: AIME 2025 Leaderboard
- Search: `"AIME 2025 benchmark leaderboard latest <YEAR>"`
- Search: `"AIME 2026 benchmark leaderboard <YEAR>"`

### Section 19: Reasoning Model Details
- Search: `"new reasoning model released <YEAR>"`

### Section 20: Use Cases
- Search: `"best AI model reasoning tasks <YEAR>"`
- Monitor only: Static 4-item list; update if new reasoning paradigms emerge

### Section 21: Leading Multimodal table
- Search: `"new multimodal AI model released <YEAR>"`

### Section 22: Vision Capabilities
- Search: `"MMMU MMMU-Pro benchmark latest <YEAR>"`
- Monitor only: Static 6-row table; update when new MMMU/Pro scores published

### Section 23: Audio & Video
- Search: `"AI model audio video capability <YEAR>"`
- Monitor only: Static 3-row table; update when new multimodal capabilities announced

### Section 24: Image Generation
- Search: `"new image generation model released <YEAR> site:openai.com OR site:blackforestlabs.ai OR site:stability.ai"`

### Section 25: Full Benchmark Table
- Search: `"AI model benchmark GPQA MMLU Arena latest <YEAR>"`

### Section 26: FrontierMath Scores
- Search: `"FrontierMath benchmark results <YEAR> site:epoch.ai"`

### Section 27: Notes on Limited Availability Models
- Search: `"AI model suspended restricted access <YEAR>"`

### Section 28: Benchmark Glossary
- Search: no updates needed unless new benchmarks exist
- Monitor only: Static definitions; update when new benchmarks added to benchmark table

### Section 29: Agentic IDEs
- Search: `"new AI IDE agentic coding tool released <YEAR>"`
- Search: `"Cursor Windsurf Kiro Firebase Studio update <YEAR>"`

### Section 30: Native AI Editors
- Search: `"Zed editor AI update <YEAR>"`
- Monitor only: Only 3 editors (Zed, Dyad, Memex); update if new native AI editors launch

### Section 31: VS Code Forks
- Search: `"Cursor Windsurf PearAI Kiro VS Code fork update <YEAR>"`

### Section 32: Cursor Alternatives
- Search: `"Cursor pricing update <YEAR>"`
- Search: `"Windsurf pricing update <YEAR>"`
- Search: `"Cline Continue Aider update <YEAR>"`

### Section 33: Web-Based IDEs
- Search: `"Replit Bolt Lovable v0 Google Stitch update <YEAR>"`

### Section 34: Autonomous Coding Agents
- Search: `"Claude Code Codex CLI Aider Goose OpenHands update <YEAR>"`
- Search: `"new AI coding agent CLI released <YEAR>"`

### Section 35: Assisted CLI Tools
- Search: `"Gemini CLI Antigravity CLI Google AI terminal <YEAR>"`

### Section 36: Terminal Enhancers
- Search: `"Warp terminal Microsoft Intelligent Terminal update <YEAR>"`

### Section 37: Universal IDE Add-ons
- Search: `"GitHub Copilot Supermaven Codeium update <YEAR>"`

### Section 38: VS Code Specific
- Search: `"new VS Code AI extension released <YEAR>"`
- Search: `"Cline RooCode Microsoft Foundry VS Code <YEAR>"`

### Section 39: JetBrains Specific
- Search: `"JetBrains AI Assistant Junie update <YEAR>"`

### Section 40: Model Labs (Direct)
- Search: `"new model API release <YEAR> site:openai.com OR site:anthropic.com OR site:ai.google.dev"`
- Search: `"Cohere Mistral AI xAI model update <YEAR>"`
- Search: `"official API models <YEAR> site:docs.mistral.ai OR site:docs.cohere.com OR site:docs.x.ai OR site:api-docs.deepseek.com"`
- Search: `"model pricing <YEAR> site:openai.com OR site:anthropic.com OR site:ai.google.dev OR site:docs.x.ai OR site:docs.mistral.ai"`
- Required check: direct model labs must have official API docs or official pricing pages. Add newly public labs only when the API is documented and generally usable.

### Section 41: Unified APIs & Aggregators
- Search: `"OpenRouter new models <YEAR>"`
- Search: `"LiteLLM Portkey update <YEAR>"`
- Search: `"unified LLM API aggregator <YEAR> official docs"`
- Search: `"AI gateway model catalog <YEAR> official docs"`
- Required check: inspect model catalog, routing/fallback support, pricing, rate limits, and whether the provider exposes OpenAI-compatible endpoints.

### Section 42: Model Router Services
- Search: `"Together AI Fireworks Groq Cerebras update <YEAR>"`
- Search: `"new AI inference API provider <YEAR>"`
- Search: `"LLM router load balancing fallback <YEAR> official"`
- Search: `"model router latency benchmark <YEAR> official docs"`
- Required check: compare routing behavior, fallback, model selection, prompt caching, provider health checks, and enterprise controls.
- Monitor only: Overlaps with Section 41 (Unified APIs); most router services also appear there

### Section 43: Budget Model Aggregators
- Search: `"DeepInfra TensorZero update <YEAR>"`
- Search: `"budget LLM API provider pricing <YEAR> official"`
- Search: `"cheap open source model inference API <YEAR> official docs"`
- Required check: update low-cost inference prices and free tiers from official pricing pages only.
- Monitor only: Static 5-row table; rarely adds new providers

### Section 46: GPU Clouds
- Search: `"GPU cloud pricing <YEAR> RunPod Vast Lambda"`
- Search: `"GPU rental price update <YEAR>"`
- Search: `"H100 H200 B200 GPU cloud pricing <YEAR> official"`
- Search: `"serverless GPU pricing <YEAR> official Modal Baseten Replicate RunPod"`
- Required check: verify hourly prices, serverless billing units, availability regions, and whether pricing is spot, reserved, or on-demand.

### Section 47: Inference Clouds
- Search: `"Together AI Fireworks Groq Cerebras speed benchmark <YEAR>"`
- Search: `"NVIDIA NIM inference API update <YEAR> official"`
- Search: `"Cloudflare Workers AI model catalog <YEAR> official"`
- Required check: update hosted models, speed claims, batch support, fine-tuning support, and pricing.
- Monitor only: Static 5-row table; same providers as Section 41/42

### Section 48: Hosted Open Source Models
- Search: `"HuggingFace Replicate Banana.dev update <YEAR>"`
- Search: `"hosted open source LLM API <YEAR> official docs"`
- Search: `"serverless open weight model hosting <YEAR> official"`
- Required check: add providers only if they host open-weight models as a primary product and document model catalogs or deployment templates.
- Monitor only: Static 5-row table; same providers as Section 41/42

### Section 49: Free Tier APIs
- Search: `"free AI API tier update <YEAR>"`
- Search: `"free LLM API credits <YEAR> official pricing"`
- Search: `"free inference API tier <YEAR> Groq Cerebras Cloudflare Together"`
- Required check: verify free tier limits, expiration, credit amount, rate limits, and whether a credit card is required.

### Section 50: Standalone AI Browsers
- Search: `"new AI browser released <YEAR>"`
- Search: `"Perplexity Comet Dia Arc browser AI <YEAR>"`
- Search: `"AI browser agent MCP <YEAR> official"`
- Search: `"agentic browser release notes <YEAR> official"`
- Search: `"Perplexity Comet global launch <YEAR> iOS Android Mac Windows"`
- Search: `"Dia browser AI update <YEAR> Arc Max SigmaOS"`
- Required check: add only standalone browsers or browser shells here. Browser automation libraries belong in Developer Libraries.

### Section 51: Browser Extensions
- Search: `"new AI browser extension <YEAR>"`
- Search: `"Chrome extension AI agent browser automation <YEAR> official"`
- Search: `"browser extension MCP AI assistant <YEAR> official"`
- Search: `"OpenDia NanoBrowser Neobrowser Open Operator update <YEAR>"`
- Required check: distinguish extensions from standalone AI browsers and from developer libraries.

### Section 52: Developer Libraries
- Search: `"Stagehand Browser-use Puppeteer Playwright MCP update <YEAR>"`
- Search: `"new browser automation library <YEAR>"`
- Search: `"AI browser automation SDK release <YEAR> official GitHub"`
- Search: `"computer use browser automation library <YEAR> official GitHub"`
- Search: `"Stagehand v4 <YEAR> extension self-healing iframe"`
- Search: `"Cloudflare Browser Run Kitesurf WASM <YEAR>"`
- Search: `"Vercel agent-browser Rust <YEAR>"`
- Search: `"Browser Harness Lightpanda Veilbrowser update <YEAR>"`
- Required check: inspect official GitHub releases or docs for versions, MCP support, Playwright/CDP support, and language support.

### Section 53: Cloud Automation
- Search: `"ChatGPT agent Claude Cowork Project Mariner update <YEAR>"`
- Search: `"Amazon Bedrock AgentCore update <YEAR>"`
- Search: `"cloud AI agent service generally available <YEAR> official"`
- Search: `"OpenAI Anthropic Google AWS Microsoft cloud agent automation <YEAR> official"`
- Search: `"Grok Bot xAI cloud agent beta <YEAR>"`
- Search: `"OpenAI Workspace Agents ChatGPT Business Enterprise <YEAR>"`
- Search: `"Vercel Sandbox FUSE AI SDK eve <YEAR>"`
- Search: `"Claude Science AI workbench Anthropic <YEAR>"`
- Search: `"Databricks Genie One Thoughtworks Agentworks <YEAR>"`
- Search: `"Kore.ai Artemis Huawei AgentArts Zensar ZenseAI <YEAR>"`
- Search: `"Sedai AI GMI Cloud AgentBox ClickHouse Google Data Agents <YEAR>"`
- Search: `"C1 Autonomous Worker Slack agent <YEAR>"`
- Required check: look for new always-on agents, cloud task runners, workspace agents, agent sandboxes, and enterprise agent services.

### Section 54: Cloud Sandbox Computer Use
- Search: `"Manus Devin OpenHands E2B Airtop update <YEAR>"`
- Search: `"new cloud AI agent platform <YEAR>"`
- Search: `"cloud computer use agent sandbox <YEAR> official"`
- Search: `"AI agent virtual machine browser desktop API <YEAR> official"`
- Search: `"OpenHands Agent Canvas cloud agent <YEAR>"`
- Search: `"Perplexity Computer Pro <YEAR>"`
- Search: `"OpenAI Computer Use API $15 $60 <YEAR>"`
- Search: `"Convergence Proxy Salesforce acquisition <YEAR>"`
- Search: `"Amazon Nova Act AWS autonomous web agent <YEAR>"`
- Search: `"Project Mariner Google AI Ultra <YEAR>"`
- Required check: verify whether the product provides a remote browser, VM, desktop, shell, or file system.

### Section 55: Local Machine / Physical Computer Use
- Search: `"Claude computer use UI-TARS OpenCUA update <YEAR>"`
- Search: `"new desktop AI agent <YEAR>"`
- Search: `"local computer use agent desktop automation <YEAR> official GitHub"`
- Search: `"GUI agent Windows macOS Linux <YEAR> official"`
- Search: `"Agent TARS ByteDance UI-TARS Desktop <YEAR>"`
- Search: `"Simular Agent S2 Aiden Open Interpreter <YEAR>"`
- Search: `"Open-Interface UFO Windows-Use Bytebot <YEAR>"`
- Search: `"Khoj Eigent CAMEL-AI local agent <YEAR>"`
- Search: `"Windows Agent Framework Microsoft Visual Studio 2026 <YEAR>"`
- Required check: include local desktop agents, GUI action models, and physical computer-use tools here. Do not place cloud-only agents here.

### Section 56: Browser-Only Agents
- Search: `"new browser AI agent <YEAR>"`
- Search: `"browser-only AI web agent official release <YEAR>"`
- Search: `"AI web agent browser tasks <YEAR> official docs"`
- Search: `"Browser-use CLI 3.0 cloud skills <YEAR>"`
- Search: `"Stagehand TypeScript extension browser automation <YEAR>"`
- Search: `"Skyvern CV automation Ollama <YEAR>"`
- Search: `"Airtop MultiOn Browser Operator NanoBrowser <YEAR>"`
- Search: `"Openator Open Operator web UI browser agent <YEAR>"`
- Required check: add browser-only agents that do not expose a general desktop or cloud VM.

### Section 57: Multi-Agent Platforms
- Search: `"CrewAI LangGraph AutoGen Dify n8n update <YEAR>"`
- Search: `"new multi-agent framework <YEAR>"`
- Search: `"OpenAI Agents SDK Google ADK LangGraph Swarm CrewAI AutoGen <YEAR> official"`
- Search: `"multi-agent orchestration framework production <YEAR> official docs"`
- Search: `"OpenHands OWL Manus AI multi-agent <YEAR>"`
- Search: `"Smolagents HuggingFace C3 Code enterprise <YEAR>"`
- Search: `"Microsoft Agent Framework AutoGen Semantic Kernel v1.0 <YEAR>"`
- Search: `"AI SDK 7 Vercel eve Mastra Genkit ADK Go <YEAR>"`
- Required check: capture parallel execution, tool orchestration, human approval, memory, tracing, and deployment status.

### Section 58: Multi-Agent Execution Summary
- Search: no updates needed unless parallel support info changed
- Required check: update this summary whenever Sections 53-57 add or remove a platform, or when a platform gains parallelism, local execution, browser execution, MCP support, or enterprise controls.
- Monitor only: Static summary table; auto-derived from Sections 53-57

### Section 59: Embedding Models
- Search: `"new embedding model released <YEAR>"`
- Search: `"Cohere Voyage Jina embedding update <YEAR>"`
- Search: `"MTEB leaderboard embedding model <YEAR> official"`
- Search: `"Qwen Gemini Voyage Cohere Jina IBM embedding model <YEAR> official"`
- Required check: include multimodal embeddings, long-context embeddings, multilingual embeddings, and edge embeddings when officially released.

### Section 60: Reranking Models
- Search: `"new reranking model released <YEAR>"`
- Search: `"Cohere Rerank Jina reranker Voyage rerank <YEAR> official"`
- Search: `"open source reranker model <YEAR> official Hugging Face"`
- Required check: verify context length, language coverage, pricing, and whether the model is cross-encoder, late-interaction, or API-only.

### Section 61: Video Generation Models
- Search: `"new video generation model released <YEAR>"`
- Search: `"Runway Kling Pika Luma MiniMax Hailuo update <YEAR>"`
- Search: `"OpenAI Google Runway Luma Pika Kling MiniMax video model <YEAR> official"`
- Search: `"text to video image to video model pricing <YEAR> official"`
- Required check: update resolution, duration, camera control, audio support, API availability, and pricing or credit units.

### Section 62: Speech Arena table
- Search: `"Artificial Analysis Speech Arena latest <YEAR>"`
- Search: `"speech model benchmark leaderboard <YEAR> official"`
- Required check: use benchmark provider pages for Elo or rankings. Do not infer rankings from marketing copy.

### Section 63: TTS Proprietary table
- Search: `"new TTS model released <YEAR>"`
- Search: `"ElevenLabs Cartesia Deepgram Hume <YEAR> TTS"`
- Search: `"OpenAI ElevenLabs Cartesia MiniMax Deepgram Hume xAI TTS <YEAR> official"`
- Search: `"realtime voice model text to speech pricing <YEAR> official"`
- Required check: update languages, latency, voice cloning, realtime support, emotional control, pronunciation controls, and per-character or per-minute pricing.

### Section 64: TTS Open Source table
- Search: `"new open source TTS model <YEAR>"`
- Search: `"open weights text to speech model <YEAR> official GitHub Hugging Face"`
- Search: `"voice cloning open source TTS <YEAR> official"`
- Required check: include only models with public weights or source code and clear license information.

### Section 65: Speech-to-Text table
- Search: `"new ASR STT model released <YEAR>"`
- Search: `"speech to text API pricing <YEAR> official"`
- Search: `"Whisper Deepgram AssemblyAI Speechmatics ElevenLabs STT <YEAR> official"`
- Required check: update accuracy claims only from benchmark pages or official evals, and verify language coverage and realtime support.

### Section 66: TTS Pricing Comparison
- Search: `"TTS pricing update <YEAR>"`
- Search: `"text to speech pricing per 1M characters <YEAR> official"`
- Search: `"voice AI pricing characters minutes <YEAR> official"`
- Required check: normalize prices to per 1M characters or clearly mark when a provider bills by minute or credit.

### Section 67: Use-Case Recommendations
- Search: `"best TTS voice agent <YEAR>"`
- Search: `"lowest latency TTS voice agent <YEAR> official docs"`
- Search: `"best multilingual TTS model <YEAR> official"`
- Required check: update recommendations whenever benchmark, pricing, latency, or language support changes in Sections 62-66.
- Monitor only: Static 8-row table; derived from Sections 62-66 data

### Section 68: AI Safety & Guardrails
- Search: `"new AI safety guardrails tool <YEAR>"`
- Search: `"Lakera Guard NeMo Guardrails update <YEAR>"`
- Search: `"prompt injection guardrail tool <YEAR> official"`
- Search: `"LLM safety classifier jailbreak defense <YEAR> official GitHub"`
- Required check: look for tool-use guards, MCP guards, prompt-injection scanners, policy engines, jailbreak classifiers, and runtime moderation APIs.

### Section 69: RAG Frameworks
- Search: `"new RAG framework released <YEAR>"`
- Search: `"LlamaIndex LangChain Dify update <YEAR>"`
- Search: `"agentic RAG framework <YEAR> official"`
- Search: `"graph RAG framework production <YEAR> official GitHub"`
- Required check: include notable new frameworks, major version changes, managed cloud launches, MCP support, and graph/multimodal RAG support.

### Section 70: Fine-tuning Platforms
- Search: `"Unsloth Axolotl new fine-tuning <YEAR>"`
- Search: `"new fine-tuning platform <YEAR>"`
- Search: `"LLM fine tuning API pricing <YEAR> official"`
- Search: `"LoRA QLoRA RLHF DPO RFT platform <YEAR> official"`
- Required check: update supported model families, training methods, managed vs self-hosted status, GPU requirements, and pricing.

### Section 71: Evaluation & Observability
- Search: `"LangSmith Langfuse Braintrust Helicone update <YEAR>"`
- Search: `"new AI evaluation tool <YEAR>"`
- Search: `"LLM observability tracing evals <YEAR> official"`
- Search: `"OpenTelemetry GenAI observability <YEAR> official"`
- Required check: capture tracing, eval suites, prompt/version management, datasets, guardrails, RAG metrics, and hosted vs OSS pricing.

### Section 72: MCP Ecosystem
- Search: `"MCP server new release <YEAR>"`
- Search: `"MCP model context protocol spec update <YEAR>"`
- Search: `"official MCP registry <YEAR>"`
- Search: `"Model Context Protocol SDK release <YEAR> official GitHub"`
- Search: `"MCP server Microsoft Google AWS Cloudflare Docker GitHub <YEAR> official"`
- Required check: update protocol version, transport changes, official registry counts, popular official servers, SDKs, client support, and deprecations.

### Section 73: Agent Skills & Registries
- Search: `"skills.sh new skills <YEAR>"`
- Search: `"Anthropic skills registry update <YEAR>"`
- Search: `"agent skills registry SKILL.md <YEAR> official"`
- Search: `"Claude Code skills Cursor skills Windsurf skills <YEAR> official"`
- Required check: update registry counts, install counts, top categories, compatible agents, and notable publisher ecosystems.

### Section 74: Model Routers & Load Balancers
- Search: `"LiteLLM Portkey Semantic Router update <YEAR>"`
- Search: `"new model router service <YEAR>"`
- Search: `"LLM gateway fallback load balancing <YEAR> official"`
- Search: `"AI model router cost latency routing <YEAR> official docs"`
- Required check: evaluate router libraries and managed services separately from API provider aggregators. Update fallback, semantic routing, budget controls, observability, and policy controls.

### Section 75: SLMs table
- Search: `"new small language model released <YEAR>"`
- Search: `"Apple AFM foundation model on-device <YEAR>"`
- Search: `"Microsoft Aion SLM Windows <YEAR>"`
- Search: `"on-device small language model <YEAR> official"`
- Search: `"edge AI language model NPU mobile <YEAR> official"`
- Required check: include public on-device, edge, mobile, laptop, and NPU-targeted SLMs with license, parameter count, context window, and hardware notes.

### Section 76: Getting Started
- Search: `"best AI model for coding writing reasoning vision <YEAR> official benchmark"`
- Search: `"LLM model selection guide <YEAR> official docs"`
- Required check: update task recommendations when frontier, coding, multimodal, cost, or local model leaders change. Guides must not stay stale when upstream sections changed.

### Section 77: Free AI APIs for Coding
- Search: `"free AI coding API update <YEAR>"`
- Search: `"Groq Cerebras free tier <YEAR>"`
- Search: `"free OpenAI compatible API coding model <YEAR> official"`
- Search: `"free tier coding LLM API <YEAR> official pricing"`
- Required check: verify free tier caps, model availability, credit expiration, and whether BYOK or credit card is required.

### Section 78: Free Vibe Coding IDEs
- Search: `"free AI coding IDE platform <YEAR>"`
- Search: `"free AI IDE coding agent <YEAR> official"`
- Search: `"open source AI coding IDE MCP <YEAR> official GitHub"`
- Required check: update recommended free tools when Development Tools sections add or remove entries.
- Monitor only: Static 6-row table; same tools as Section 34/40/41

### Section 79: Self-Hosting Guide
- Search: `"Ollama LM Studio update <YEAR>"`
- Search: `"llama.cpp vLLM SGLang TensorRT-LLM update <YEAR> official"`
- Search: `"local LLM hardware guide VRAM <YEAR> official"`
- Required check: refresh Ollama, LM Studio, llama.cpp, vLLM, SGLang, exllamav2, quantization, GPU/VRAM guidance, and recommended local models.
- Monitor only: No new deployment tools/models since last audit; refresh only when Hardware Requirements or Free-Source sections change

### Section 80: Cost Analysis Pricing Tiers
- Search: `"AI model pricing tier update <YEAR>"`
- Search: `"LLM API pricing update <YEAR> official pricing"`
- Required check: update tiers after any provider, model, coding assistant, speech, video, or self-hosting price change.

### Section 81: Subscription Pricing (AI chat apps)
- Search: `"ChatGPT Claude Gemini subscription pricing update <YEAR>"`
- Search: `"Perplexity Grok Microsoft Copilot subscription pricing <YEAR> official"`
- Required check: verify monthly prices, annual plans, regional availability, and included model tiers.

### Section 82: Subscription Pricing (Coding assistants)
- Search: `"Cursor GitHub Copilot Claude Code pricing update <YEAR>"`
- Search: `"Windsurf Kiro JetBrains Junie Replit Bolt Lovable pricing <YEAR> official"`
- Required check: update quotas, agent limits, seat prices, annual discounts, and enterprise notes.

### Section 83: Model Pricing Comparison table
- Search: `"AI model API pricing comparison <YEAR>"`
- Search: `"OpenAI Anthropic Google xAI Mistral DeepSeek Qwen MiniMax pricing <YEAR> official"`
- Required check: update every row affected by model or provider pricing changes. Do not rely on aggregator pricing unless the row is specifically for that aggregator.

### Section 84: Self-Hosting vs API table
- Search: `"GPU cloud cost local LLM vs API <YEAR> official"`
- Search: `"consumer GPU price AI inference <YEAR> official"`
- Required check: update hardware, electricity, cloud GPU, and break-even guidance when GPU prices or model efficiency changed.
- Monitor only: Static 4-row comparison; update when GPU cloud pricing or model efficiency changes significantly

### Section 85: Glossary
- Search: `"new AI terminology MCP agent skills context engineering <YEAR> official"`
- Required check: add glossary terms introduced elsewhere in this update, such as new protocol names, benchmark names, agent terms, or pricing terms.

### Section 86: Sort by Latest Update
- Search: `"new AI model release <YEAR>"`

### Section 87: Release Windows
- Search: `"AI model release date <YEAR>"`

### Section 88: Sort by Price
- Search: no structural updates needed

### Section 89: Sort by Performance (Coding)
- Search: `"SWE-bench latest <YEAR>"`

### Section 90: Sort by Context Window
- Search: `"AI model context window size <YEAR>"`

### Section 91: Data Sources (Primary)
- Search: add new official sources used

### Section 92: Data Sources (Benchmark)
- Search: add new benchmark sources used
- Monitor only: Static 13-row table; update only when new benchmarks added to benchmark table

### Section 93: Verification Methodology
- Search: no updates needed
- Monitor only: Static 4-step list; rarely changes

### Section 94: Supplemental agent & CLI notes
- Search: `"<YEAR> AI conference announcements official"`
- Search: `"MCP spec update <YEAR>"`
- Search: `"Anthropic OpenAI Google AI announcements <YEAR>"`

---

## Step 3 — Apply updates to EVERY section of docs/readme.md

Follow ALL rules in CLAUDE.md exactly. Key formatting rules:

- Each model/tool appears in exactly ONE primary categorization section — never duplicate across Frontier vs Free-Source vs Coding etc.
- Dates format: `YYYY-MM-DD HH:MM UTC`
- Pricing format: `$X.XX / $X.XX` (input/output per 1M tokens)
- Benchmarks: use verified scores only, `~XX%` for estimates, `—` if unavailable
- Links: use emoji-only table links and add `rel="nofollow"` to every URL, for example `<a href="https://example.com" rel="nofollow">🔗</a>`
- Add markers to dates within the last 30 days of today (⭐)
- Do NOT add changelog entries to readme.md — only to docs/CHANGELOG.md

### Mandatory rule: No silent skips

You MUST physically visit and confirm every section listed below. If a section has no changes, you must still verify that fact and record it in the Section Confirmation Log (see Step 6). A section is only "skipped" if you have physically opened it, confirmed no updates are needed, and logged that confirmation. Automatically assuming "no changes" without reading the section is a failure.

For Sections 42-83, an unchanged section requires stronger proof because these areas change frequently. If no README change is made in any of these sections, the final audit line for that section must include:
- at least two official sources checked
- the best candidate considered
- the reason it was not added or changed

Do not finish with API Providers, Automation, Guides, or AI Infrastructure untouched unless the New Candidate Queue shows that new candidates were researched and either added, updated, or rejected with reasons.

### Section update order

Work through sections numerically from 1 to 94. For each section:
1. Mark the section as `in_progress` in the todo list
2. Read the current content of that section in docs/readme.md
3. Search online for any new information (using the search queries above)
4. Apply any needed changes
5. Mark the section as `completed` in the todo list
6. Move to the next section

---

## Step 4 — Update docs/CHANGELOG.md

Add a new entry at the **top** of docs/CHANGELOG.md:

```
## [<TODAY>] - Version X.XX - <short description of this update>

### Added
- **ModelName** (section): description. Source: URL

### Updated
- **ModelName/Tool** (section): what changed. Source: URL

### Removed / Deprecated
- **ToolName** (section): reason.
```

Do NOT add a changelog section to readme.md.

---

## Step 5 — Quality check

- [ ] No model or tool appears in more than one primary categorization section
- [ ] All new links verified reachable
- [ ] All dates follow `YYYY-MM-DD HH:MM UTC` format
- [ ] Markers only on entries <= 30 days old from today
- [ ] "Last Updated" badge shows `<TODAY> HH:MM UTC`
- [ ] No `Co-Authored-By`, `Generated by`, or any AI attribution anywhere
- [ ] Every new or edited URL uses `rel="nofollow"`
- [ ] Document Version incremented
- [ ] CHANGELOG.md updated at the top with source URLs
- [ ] New Candidate Queue is included in the final response with ADDED, UPDATED, and REJECTED decisions
- [ ] Configured markdownlint passes, using the repository config if present
- [ ] `git diff --check -- docs/readme.md docs/CHANGELOG.md` passes

---

## Step 6 — Final Section Audit (MANDATORY)

This is the critical enforcement step. After Step 5, produce a full Section Confirmation Log below. You MUST list every single section number from 1 to 94 and mark its status. Do NOT batch or summarize sections. Skipping this log means the update is incomplete.

### Section Confirmation Log

For each section, write the number, name, and one of these statuses:
- **UPDATED** — changes were applied
- **CONFIRMED** — section was read and no README change was needed after reviewing the current text
- **VERIFIED** — section was checked against official sources and no public eligible change was found

For any section marked CONFIRMED or VERIFIED, include a short reason after the status. For Sections 42-83, include the official source names or URLs checked and one candidate decision from the New Candidate Queue. Example:

`42. API Providers — Model Labs (Direct) table — VERIFIED; checked OpenAI pricing and Anthropic models docs; rejected ExampleAPI because it has no public pricing page.`

```
1. Header & Metadata
2. Top Models by Category table
3. Frontier Models table
4. Model Specifications — Output Token Limits
5. Model Specifications — Cached & Batch Pricing
6. Model Specifications — Speed & Latency
7. Model Specifications — Training Data Cutoffs
8. Model Specifications — Multilingual Support
9. Model Specifications — Structured Output & Function Calling
10. Model Specifications — Regional Availability
11. Free-Source (Open-Source) Models table
12. Hardware Requirements — Quick Reference by Model Size
13. Hardware Requirements — By Hardware Tier
14. Coding Models — SWE-bench Verified Leaderboard
15. Coding Models — Commercial Coding Models table
16. Coding Models — Open-Source Coding Models
17. Coding Models — CLI by Programming Language table
18. Reasoning Models — AIME 2025 Leaderboard
19. Reasoning Models — Reasoning Model Details table
20. Reasoning Models — Use Cases
21. Multimodal Models — Leading Multimodal table
22. Multimodal Models — Vision Capabilities table
23. Multimodal Models — Audio & Video table
24. Multimodal Models — Image Generation table
25. Comprehensive Benchmark Reference — Full Benchmark Table
26. Comprehensive Benchmark Reference — FrontierMath Scores
27. Comprehensive Benchmark Reference — Notes on Limited Availability Models
28. Comprehensive Benchmark Reference — Benchmark Glossary
29. IDEs — Agentic IDEs table
30. IDEs — Native AI Editors table
31. IDEs — VS Code Forks table
32. IDEs — Cursor Alternatives pricing table
33. IDEs — Web-Based IDEs table
34. CLI Tools — Autonomous Coding Agents table
35. CLI Tools — Assisted CLI Tools table
36. CLI Tools — Terminal Enhancers table
37. CLI Tools — CLI by Programming Language table
38. CLI Tools — CLI for Programming Languages & Multiple Use table
39. IDE Add-ons — Universal (Cross-Platform) table
40. IDE Add-ons — VS Code Specific table
41. IDE Add-ons — JetBrains Specific table
42. API Providers — Model Labs (Direct) table
43. API Providers — Unified APIs & Aggregators table
44. API Providers — Model Router Services table
45. API Providers — Budget Model Aggregators table
46. API Providers — GPU Clouds table
47. API Providers — Inference Clouds table
48. API Providers — Hosted Open Source Models table
49. API Providers — Free Tier APIs table
50. Browser Automation — Standalone AI Browsers table
51. Browser Automation — Browser Extensions table
52. Browser Automation — Developer Libraries table
53. Cloud Automation table
54. Autonomous Agents — Cloud Sandbox Computer Use table
55. Autonomous Agents — Local Machine / Physical Computer Use table
56. Autonomous Agents — Browser-Only Agents table
57. Multi-Agent / Parallel Agent Platforms table
58. Multi-Agent & Parallel Execution Summary table
59. AI Infrastructure — Embedding Models table
60. AI Infrastructure — Reranking Models table
61. AI Infrastructure — Video Generation Models table
62. AI Infrastructure — Speech & TTS — Speech Arena table
63. AI Infrastructure — Speech & TTS — TTS Proprietary table
64. AI Infrastructure — Speech & TTS — Speech-to-Text table
65. AI Infrastructure — Speech & TTS — TTS Pricing Comparison table
66. AI Infrastructure — Speech & TTS — Use-Case Recommendations
67. AI Infrastructure — AI Safety & Guardrails table
68. AI Infrastructure — RAG Frameworks table
69. AI Infrastructure — Fine-tuning Platforms table
70. AI Infrastructure — Evaluation & Observability table
71. AI Infrastructure — MCP Ecosystem — Popular MCP Servers table
72. AI Infrastructure — Agent Skills & Registries (skills.sh)
73. AI Infrastructure — Model Routers & Load Balancers table
74. AI Infrastructure — Small Language Models (SLMs) table
75. Guides — Getting Started / Model Recommendations by Task
76. Guides — Free AI APIs for Coding table
77. Guides — Free Vibe Coding IDEs & Platforms table
78. Guides — Self-Hosting Guide
79. Guides — Cost Analysis — Pricing Tiers
80. Guides — Cost Analysis — Subscription Pricing (AI chat apps)
81. Guides — Cost Analysis — Subscription Pricing (Coding assistants)
82. Guides — Cost Analysis — Model Pricing Comparison table
83. Guides — Cost Analysis — Self-Hosting vs API table
84. Reference — Glossary
85. Reference — Comparison Tables — Sort by Latest Update
86. Reference — Comparison Tables — Release Windows
87. Reference — Comparison Tables — Sort by Price
88. Reference — Comparison Tables — Sort by Performance (Coding)
89. Reference — Comparison Tables — Sort by Context Window
90. Reference — Data Sources — Primary Sources
91. Reference — Data Sources — Benchmark Sources
92. Reference — Data Sources — Verification Methodology
93. Reference — Supplemental agent & CLI notes
94. License
```

After completing the log, count all 94 entries. If any are missing, go back and check that section before completing.

---

## Step 7 — Final completeness assertion (MANDATORY)

After the Section Confirmation Log, write the following assertion verbatim, filled in:

```
COMPLETENESS ASSERTION:
- Total sections listed in audit: []
- Sections marked UPDATED: []
- Sections marked CONFIRMED: []
- Sections marked VERIFIED: []
- Total = [] (must equal 94)

I confirm that every section of docs/readme.md has been physically opened, checked, and no content has been silently skipped.
```

If the total does not equal 94, STOP and re-check the missing sections.

Then print the New Candidate Queue summary:

```
NEW CANDIDATE QUEUE SUMMARY:
- Candidates added to docs/readme.md: []
- Existing entries updated: []
- Candidates rejected with reasons: []
- API Providers candidates checked: []
- Automation candidates checked: []
- Guides candidates checked: []
- AI Infrastructure candidates checked: []
```

---

## What NOT to do

- Do not add unreleased / announced-only models (must be publicly accessible)
- Do not guess or estimate pricing — use only official sources
- Do not duplicate any entry across primary sections
- Do not add changelog content to readme.md
- Do not commit — only edit the files
- Do not add benchmarks without a verified public source
- Do not assume a section has "no changes" without physically opening it
- Do not mark API Providers, Automation, Guides, or AI Infrastructure complete without checking for new entries, not just existing-row updates
- Do not batch sections — each section must be checked individually
- Do not skip Step 6 or Step 7
