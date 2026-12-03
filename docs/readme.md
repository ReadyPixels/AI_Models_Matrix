<p align="center">
  <img src="../assets/logo.png" alt="AI Models Matrix Logo" width="200">
</p>

# Awesome AI Models Matrix 🧠

<a href="https://awesome.re" rel="nofollow"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
<a href="https://creativecommons.org/licenses/by/4.0/" rel="nofollow"><img src="https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg" alt="License: CC BY 4.0"></a>
<a href="https://github.com/ReadyPixels/AI_Models_Matrix" rel="nofollow"><img src="https://img.shields.io/badge/Last%20Updated-2026--12--03%2007%3A05%20UTC-green.svg" alt="Last Updated"></a>
<a href="https://github.com/ReadyPixels/AI_Models_Matrix" rel="nofollow"><img src="https://img.shields.io/github/stars/ReadyPixels/AI_Models_Matrix?style=social" alt="Star History"></a>
<a href="https://github.com/ReadyPixels/AI_Models_Matrix" rel="nofollow"><img src="https://img.shields.io/github/forks/ReadyPixels/AI_Models_Matrix?style=social" alt="Forks"></a>
<a href="https://github.com/ReadyPixels/AI_Models_Matrix/issues" rel="nofollow"><img src="https://img.shields.io/github/issues/ReadyPixels/AI_Models_Matrix" alt="Issues"></a>
<a href="https://github.com/ReadyPixels/AI_Models_Matrix/pulls" rel="nofollow"><img src="https://img.shields.io/github/issues-pr/ReadyPixels/AI_Models_Matrix" alt="Pull Requests"></a>
<a href="https://github.com/ReadyPixels/AI_Models_Matrix/contributors" rel="nofollow"><img src="https://img.shields.io/github/contributors/ReadyPixels/AI_Models_Matrix" alt="Contributors"></a>

> Research-based list of AI models, development tools, and automation resources. Use it to compare releases, pricing, benchmarks, and deployment options from official sources.

## 🚀 Quick Start

If you just want a name to try, the **<a href="#top-models-by-category" rel="nofollow">Top Models by Category</a>** table below is the quick answer. The rest of this file is the long answer: frontier models, open-weight alternatives, the tools people build with, and what all of it costs. It's updated in passes, so every table says when it was last checked.

### 🔥 Highlights

- **Current public API models:** GPT-6 Sol and Luna, Gemini 4 Neon, Hydrogen, and Live, Claude Fable 5.2, Gemini 4 Carbon, GPT-6.1 Terra, GPT-5.4 mini/nano, Claude Opus/Sonnet/Haiku 5.5, Meta Muse Wonder and Muse Ember, Grok 4.7, and Qwen4-Max-Preview.
- **Open-weight & multimodal releases:** Amazon Ergo, Qwen3.8-Flash-Next and Qwen3.8-27B, Mistral Large 4, Kimi K3.1 Pro, MiniMax M3.1 Flash, DeepSeek-V4.1-Flash-1017, GPT Image 2.6, MiniMax H3-Image, Cohere Rerank 5, ElevenLabs Scribe v3, Mistral Voxtral 3, and Liquid AI LFM3.
- **Developer tools:** Claude Code 2.1.311, Codex CLI 0.167.1, OpenCode 2.2.7, Goose 1.58.0, Crush 0.100.0, Zed 1.27.0, Kiro 1.6.32 / CLI 3.0, Cursor Voice Chat & Agent SDK, Mistral Managed Agents, and Claude Managed Agents on Bedrock.
- **Access changes:** Claude Sonnet 4.5 API endpoints retired 2026-11-30; Gemini 2.5 Pro/Flash deprecated 2026-11-02; `grok-imagine-image-quality` retired 2026-11-02. Check each provider's platform-specific migration date.
- **Costs:** input/output rates, cache charges, long-prompt thresholds, and temporary discounts are kept separate.
- **Review date:** 2026-12-03 07:05 UTC ⭐. Individual historical rows retain their earlier verification dates. A document review is not a new release date or a guarantee that a provider will preserve its prices.

Sources: <a href="https://developers.openai.com/api/docs/changelog" rel="nofollow">OpenAI</a> · <a href="https://platform.claude.com/docs/en/models/overview" rel="nofollow">Claude</a> · <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">Gemini</a> · <a href="https://docs.x.ai/developers/release-notes" rel="nofollow">xAI</a> · <a href="https://docs.mistral.ai/models/mistral-large-4-0" rel="nofollow">Mistral</a>.

<span id="top-models-by-category"></span>

## 📊 Top Models by Category

These are starting points by task, not a universal ranking. Benchmark harnesses, request budgets, and deployment requirements affect the choice.

| Category | Options to evaluate | Decision criterion |
|----------|---------------------|--------------------|
| Coding and agents | Amazon Ergo, GPT-5.2, Claude Fable 5.2, Gemini 4 Carbon, GPT-6.1 Sol | Test repository tasks, tool use, and total session cost |
| Low-cost API | GPT-6 Luna, Muse Ember, Claude Haiku 5.5, MiniMax M3.1 Flash | Compare output costs and long-prompt or peak pricing |
| Open weights | Kimi K3.1 Pro, Mistral Large 4, GLM-5.3, DeepSeek-V4.1-Flash-1017 | Check the exact license and total memory requirement |
| Multimodal | Gemini 4 Live, Gemini 4 Carbon, GPT-5.2, GPT-6.1 Sol / Terra, Grok 4.7 | Verify supported input modalities and endpoint |
| Free experimentation | Gemini 3.5 Flash-Lite, Groq Free, Mistral Free mode | Account eligibility and current model-specific limits |
| Long context | Llama 4 Scout, GPT-6.1 Sol / Terra, Claude 5.5 / Fable 5.2, Gemini 4 Carbon | Maximum context is not a guarantee of retrieval accuracy |
| Voice | Gemini 4 Live, Eleven v4 Turbo, Sonic 3.6, Mistral Voxtral 3 | Measure first-audio latency, language quality, and billing unit |

See the primary catalogs and source links below for availability and pricing.

## 📚 Documentation

- **<a href="#models-" rel="nofollow">Models 🧠</a>** - Comprehensive model comparisons and specifications
- **<a href="#development-tools-️" rel="nofollow">Development Tools 🛠️</a>** - IDEs, CLI tools, and API providers
- **<a href="#automation-" rel="nofollow">Automation 🤖</a>** - Browser automation and agent platforms
- **<a href="#guides-" rel="nofollow">Guides 📚</a>** - Getting started and selection guides
- **<a href="#ai-infrastructure-️" rel="nofollow">AI Infrastructure 🏗️</a>** - Models, frameworks, and deployment options

---

## 📋 At a Glance

- **Document Version**: 3.67
- **Last Updated**: 2026-12-03 00:00 UTC ⭐
- **Repository**: <a href="https://github.com/ReadyPixels/AI_Models_Matrix" rel="nofollow">github.com/ReadyPixels/AI_Models_Matrix</a>
- **License**: <a href="https://creativecommons.org/licenses/by/4.0/" rel="nofollow">CC BY 4.0</a>

## 🔍 Search & Navigation

- **Ctrl+F** - Use your browser's search to find specific models or topics
- **Jump to sections** using the table of contents above
- **Model search** - Use your browser's search to find specific models (e.g., "GPT", "Claude", "Gemini")

---

## Contents
- <a href="#models-" rel="nofollow">Models 🧠</a>
  - <a href="#frontier-models-" rel="nofollow">Frontier Models 🚀</a>
  - <a href="#model-specifications-" rel="nofollow">Model Specifications 📋</a>
  - <a href="#free-source-models-" rel="nofollow">Open-Source Models 🆓</a>
  - <a href="#coding-models-" rel="nofollow">Coding Models 💻</a>
  - <a href="#reasoning-models-" rel="nofollow">Reasoning Models 🧠</a>
  - <a href="#multimodal-models-" rel="nofollow">Multimodal Models 🎨</a>
  - <a href="#hardware-requirements-️" rel="nofollow">Hardware Requirements 🖥️</a>
- <a href="#development-tools-️" rel="nofollow">Development Tools 🛠️</a>
  - <a href="#ides-" rel="nofollow">IDEs 💻</a>
  - <a href="#cli-tools-️" rel="nofollow">CLI Tools 🖥️</a>
  - <a href="#ide-add-ons-" rel="nofollow">IDE Add-ons 🧩</a>
  - <a href="#api-providers-" rel="nofollow">API Providers 🔌</a>
- <a href="#automation-" rel="nofollow">Automation 🤖</a>
  - <a href="#browser-automation-" rel="nofollow">Browser Automation 🌐</a>
  - <a href="#agent-platforms-" rel="nofollow">Agent Platforms 🧩</a>
  - <a href="#desktop-automation-️" rel="nofollow">Desktop Automation 🖥️</a>
- <a href="#guides-" rel="nofollow">Guides 📚</a>
  - <a href="#getting-started-" rel="nofollow">Getting Started 🚀</a>
  - <a href="#model-selection-guide-" rel="nofollow">Model Selection Guide 🎯</a>
  - <a href="#self-hosting-guide-️" rel="nofollow">Self-Hosting Guide 🖥️</a>
  - <a href="#cost-analysis-" rel="nofollow">Cost Analysis 💰</a>
  - <a href="#comprehensive-benchmark-reference-" rel="nofollow">Comprehensive Benchmark Reference 📈</a>
- <a href="#ai-infrastructure-️" rel="nofollow">AI Infrastructure 🏗️</a>
  - <a href="#embedding--reranking-models-" rel="nofollow">Embedding & Reranking Models 🧲</a>
  - <a href="#video-generation-models-" rel="nofollow">Video Generation Models 🎬</a>
  - <a href="#speech--tts-models-" rel="nofollow">Speech & TTS Models 🔊</a>
  - <a href="#ai-safety--guardrails-️" rel="nofollow">AI Safety & Guardrails 🛡️</a>
  - <a href="#rag-frameworks-️" rel="nofollow">RAG Frameworks 🗂️</a>
  - <a href="#fine-tuning-platforms-️" rel="nofollow">Fine-tuning Platforms ⚙️</a>
  - <a href="#evaluation--observability-" rel="nofollow">Evaluation & Observability 📊</a>
  - <a href="#mcp-ecosystem-" rel="nofollow">MCP Ecosystem 🔌</a>
  - <a href="#agent-skills--registries-" rel="nofollow">Agent Skills & Registries 🎯</a>
  - <a href="#model-routers--load-balancers-" rel="nofollow">Model Routers & Load Balancers 🔀</a>
  - <a href="#small-language-models-slms-" rel="nofollow">Small Language Models (SLMs) 📱</a>
- <a href="#reference-" rel="nofollow">Reference 📖</a>
  - <a href="#glossary-" rel="nofollow">Glossary 📖</a>
  - <a href="#comparison-tables-" rel="nofollow">Comparison Tables 📊</a>
  - <a href="#data-sources-" rel="nofollow">Data Sources 📚</a>
  - <a href="#supplemental-agent--cli-notes-" rel="nofollow">Supplemental agent & CLI notes 📎</a>
- <a href="#license" rel="nofollow">License</a>

## Models 🧠

Comprehensive documentation of Large Language Models (LLMs), Small Language Models (SLMs), and specialized AI models available today.

### Frontier Models 🚀

Public proprietary API models, including labeled usable previews. Open weights and coding-specialized checkpoints have separate primary catalogs.

| Model | Company | Context | GPQA Diamond | Arena Elo | SWE-bench Verified | AIME 2025 | Pricing | Verified |
|-------|---------|---------|--------------|-----------|--------------------|-----------|---------|----------|
| **GPT-6 Sol** | OpenAI | 1.05M | - | - | 68.8% DeepSWE | - | $2.00 / $10.00; 90% cached-input discount; <a href="https://openai.com/index/introducing-gpt-6-sol-and-luna" rel="nofollow">🔗</a> | 2026-12-02 00:00 UTC ⭐ |
| **GPT-6 Luna** | OpenAI | 1.05M | - | - | 66.6% DeepSWE | - | $0.10 / $0.50; 90% cached-input discount; <a href="https://openai.com/index/introducing-gpt-6-sol-and-luna" rel="nofollow">🔗</a> | 2026-12-02 00:00 UTC ⭐ |
| **GPT-5.2** | OpenAI | 400K | 92.4% | - | 80.0% | 100.0% | $1.75 / $14.00; cached input $0.175; <a href="https://openai.com/index/introducing-gpt-5-2" rel="nofollow">🔗</a> | 2026-12-02 00:00 UTC ⭐ |
| **GLM-5.4** | Zhipu AI | See Mistral Cloud limits | - | - | - | - | See Mistral Cloud rate card; image input and agentic coding; <a href="https://mistral.ai/news/glm-5-4" rel="nofollow">🔗</a> | 2026-12-02 00:00 UTC ⭐ |
| **Amazon Ergo** | Amazon | 1M | - | - | 74.2% DeepSWE | - | $1.00 / $3.00 on Bedrock; cached input $0.03; <a href="https://aws.amazon.com/ergo" rel="nofollow">🔗</a> | 2026-12-01 00:00 UTC ⭐ |
| **Qwen4-Max-Preview** | Alibaba | 1M | - | - | - | - | Preview terms ended 2026-11-25; confirm current Model Studio availability and pricing before use; <a href="https://www.alibabacloud.com/help/en/model-studio/models" rel="nofollow">🔗</a> | 2026-12-03 07:05 UTC ⭐ |
| **Gemini 4 Neon** | Google | 1M | - | - | - | - | $3.00 / $15.00; cached input $0.15; <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon?hl=en" rel="nofollow">🔗</a> | 2026-11-18 00:00 UTC ⭐ |
| **Gemini 4 Hydrogen** | Google | 1M | - | - | - | - | $1.50 / $7.50; flat rate across the context window; <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen" rel="nofollow">🔗</a> | 2026-11-12 00:00 UTC ⭐ |
| **Gemini 4 Carbon** | Google | 1M | - | - | - | - | $4.00 / $20.00 standard after the November intro; <a href="https://blog.google/technology/google-deepmind/gemini-4-carbon-available/" rel="nofollow">🔗</a> | 2026-11-10 00:00 UTC ⭐ |
| **Claude Fable 5.2** | Anthropic | 1M | 93.9% | - | - | - | $8.00 / $40.00 (cache reads $0.20); <a href="https://www.anthropic.com/news/claude-fable-5-2-and-claude-mythos-5-2" rel="nofollow">🔗</a> | 2026-11-09 00:00 UTC ⭐ |
| **Meta Muse Ember** | Meta | 1M | - | - | - | - | $0.10 / $0.50 (<=200K prompt); $0.30 / $1.50 (>200K); <a href="https://research.meta.ai/" rel="nofollow">🔗</a> | 2026-11-09 00:00 UTC ⭐ |
| **Meta Muse Wonder** | Meta | 1M | - | - | - | - | $4.00 / $20.00 (cache reads $0.20); <a href="https://research.meta.ai/" rel="nofollow">🔗</a> | 2026-10-20 00:00 UTC ⭐ |
| **GPT-6.1 Terra** | OpenAI | 1.05M | - | - | - | - | $1.00 / $5.00; <a href="https://developers.openai.com/api/docs/models/gpt-6.1-terra" rel="nofollow">🔗</a> | 2026-10-26 00:00 UTC ⭐ |
| **Step 5 Preview** | StepFun | 1M | - | - | - | - | $1.00 / $2.70 via Vercel AI Gateway; <a href="https://vercel.com/ai-gateway/models/step-5-preview" rel="nofollow">🔗</a> | 2026-10-09 06:27 UTC |
| **GPT-6.1 Sol** | OpenAI | 1.05M | - | - | - | - | $2.00 / $10.00; <a href="https://developers.openai.com/api/docs/models/gpt-6.1-sol" rel="nofollow">🔗</a> | 2026-10-09 06:27 UTC |
| **GPT-6 Luna** | OpenAI | 1.05M | - | - | - | - | $0.10 / $0.50; <a href="https://developers.openai.com/api/docs/models/gpt-6-luna" rel="nofollow">🔗</a> | 2026-10-09 06:27 UTC |
| **Claude Opus 5.5** | Anthropic | 1M | - | - | - | - | $4.00 / $20.00; <a href="https://platform.claude.com/docs/en/models/overview" rel="nofollow">🔗</a> | 2026-10-09 06:27 UTC |
| **Claude Sonnet 5.5** | Anthropic | 1M | - | - | - | - | $2.00 / $10.00; <a href="https://platform.claude.com/docs/en/models/overview" rel="nofollow">🔗</a> | 2026-10-09 06:27 UTC |
| **Claude Haiku 5.5** | Anthropic | 1M | - | - | - | - | $0.10 / $0.50 (up to 100K prompt); $0.50 / $2.50 (over 100K); <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a> | 2026-10-09 06:27 UTC |
| **Grok 4.7** | xAI | 500K | - | - | - | - | $2.00 / $6.00 (up to 200K prompt); $4.00 / $12.00 (over 200K); <a href="https://docs.x.ai/developers/models/grok-4.7" rel="nofollow">🔗</a> | 2026-10-09 06:27 UTC |
| **Claude Opus 4.8** | Anthropic | 1M | 93.6% | 1506 | 88.6% | - | $5.00 / $25.00 | 2026-05-28 00:00 UTC |
| **Claude Sonnet 5** | Anthropic | 1M | - | - | 92.4% | - | $2.00 / $10.00 | 2026-06-30 00:00 UTC |
| **Claude Opus 5** | Anthropic | 1M | - | - | 96.0% | - | $5.00 / $25.00; <a href="https://www.anthropic.com/news/claude-opus-5" rel="nofollow">🔗</a> | 2026-07-24 00:00 UTC |
| **Sakana Fugu Ultra v2.0** | Sakana AI | 1M | - | - | - | - | $5.00 / $30.00 (2x/1.5x above 272K ctx) | 2026-09-11 00:00 UTC |
| **Sakana Fugu Max v1.0** | Sakana AI | 1M | - | - | - | - | $2.00 / - | 2026-09-11 00:00 UTC |
| **Claude Opus 4.7** | Anthropic | 1M | 94.2% | 1505 | 87.6% | ~95% | $5.00 / $25.00 | 2026-04-26 00:00 UTC |
| **GPT-5.5** | OpenAI | 1M | 93.6% | 1506 | 88.5% | 99.9% | $5.00 / $30.00 | 2026-04-26 00:00 UTC |
| **GPT-5.5 Instant** | OpenAI | 1M | 91.0% | - | 88.7% | - | $0.20 / $1.00 | 2026-05-05 00:00 UTC |
| **GPT-5.5 Pro** | OpenAI | 1.05M | 94.2% | 1551 | 92.3% | 100% | $30.00 / $180.00 | 2026-05-08 00:00 UTC |
| **Gemini 3.1 Pro** | Google | 1M | 94.3% | 1505 | 80.6% | 100% | $2.00 / $12.00 | 2026-04-26 00:00 UTC |
| **Gemini 3.7 Flash** | Google | 1M | - | - | - | - | $0.75 / $3.75 (intro) | 2026-08-13 00:00 UTC |
| **Gemini 3.8 Flash** | Google | 1M | - | - | - | - | $0.75 / $3.75 (intro through 2026-12-31); <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/" rel="nofollow">🔗</a> | 2026-09-02 00:00 UTC |
| **Gemini 3.6 Flash** | Google | 1M | - | - | - | - | $0.75 / $3.75 (intro) | 2026-07-21 00:00 UTC |
| **Claude Fable 5** ⚠️ | Anthropic | 1M | 94.5% | 1510 | 95.0% | - | $10.00 / $50.00 | 2026-06-09 00:00 UTC |
| **Claude Fable 5.1** | Anthropic | 1M | - | - | - | - | $10.00 / $50.00 (cache reads $0.25) | 2026-09-01 00:00 UTC |
| **GPT-6 Astra** | OpenAI | 1.05M | 96.0% | - | - | - | $10.00 / $50.00; <a href="https://openai.com/index/gpt-6-astra/" rel="nofollow">🔗</a> | 2026-09-03 00:00 UTC |
| **Meta Muse Spark 1.3** | Meta | 1M | - | - | - | - | $1.25 / $4.25; <a href="https://research.meta.ai/blog/introducing-muse-spark-1-3" rel="nofollow">🔗</a> | 2026-09-02 00:00 UTC |
| **Mercury 2.5 Preview** | Inception Labs | 260K | - | - | - | - | $0.04 / $0.15; <a href="https://openrouter.ai/inception/mercury-2.5-preview" rel="nofollow">🔗</a> | 2026-08-31 00:00 UTC |
| **Meta Muse Spark 1.2** | Meta | 1M | - | - | - | - | $1.25 / $4.25 | 2026-08-05 00:00 UTC |
| **Qwen3.8-Max** | Alibaba | 1M | - | - | - | - | $2.00 / $6.00 | 2026-08-03 00:00 UTC |
| **Qwen3.7-Plus** | Alibaba | 1M | - | - | - | - | $0.40 / $2.40 | 2026-06-03 00:00 UTC |
| **Step 3.7 Flash** | StepFun | 1M | - | - | - | - | Free (limited) | 2026-05-28 00:00 UTC |
| **GPT-5.6 Sol** | OpenAI | 1.05M | - | - | - | - | $4.00 / $20.00 (promo to 2026-11-21) | 2026-07-30 00:00 UTC |
| **GPT-5.6 Terra** | OpenAI | 1.05M | - | - | - | - | $2.00 / $12.00 | 2026-07-30 00:00 UTC |
| **GPT-5.6 Luna** | OpenAI | 1.05M | - | - | - | - | $0.20 / $1.20 | 2026-07-30 00:00 UTC |
| **Grok-4.5** | xAI | 500K | - | - | - | - | $2.00 / $6.00; <a href="https://docs.x.ai/developers/models/grok-4.5" rel="nofollow">🔗</a> | 2026-07-08 00:00 UTC |
| **Grok 4.6** | xAI | 500K | - | - | - | - | $2.00 / $6.00 (<200K ctx); $4.00 / $12.00 above; <a href="https://docs.x.ai/developers/models/grok-4.6" rel="nofollow">🔗</a> | 2026-08-12 00:00 UTC |

**Pricing scope:** text input/output USD per 1M tokens, unless a row says otherwise. Mistral Large 4 released open weights on 2026-10-29 00:00 UTC ⭐ and moved to the Free-Source Models catalog. Current rows use review timestamps; older dates identify historical checks. Arena values in older rows are historical snapshots, not current standings. Sources: <a href="https://docs.mistral.ai/models/mistral-large-4-0" rel="nofollow">🔗</a> <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a> <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a>.

### Model Specifications 📋

Detailed technical specifications, pricing, and capabilities for frontier models and notable API models. Rechecked during the 2026-12-03 07:05 UTC ⭐ audit.

#### Output Token Limits

Maximum output tokens per single API request.

| Model | Max Output | Context Window | Notes |
|-------|-----------|----------------|-------|
| **Qwen4-Max-Preview** | ~393K | 1M | Flagship proprietary multimodal reasoning preview; released 2026-11-11 00:00 UTC ⭐; <a href="https://www.alibabacloud.com/help/en/model-studio/models" rel="nofollow">🔗</a> |
| **Gemini 4 Carbon** | 64K-128K (up to 1M via continuation) | 1M | Frontier reasoning and agentic model; GA 2026-11-10 00:00 UTC ⭐; <a href="https://deepmind.google/technologies/gemini/gemini-4-carbon-model-card/" rel="nofollow">🔗</a> |
| **Gemini 4 Neon** | Not separately published | 1M | Frontier model; $3.00 / $15.00 API pricing and 95% cached-input discount; released 2026-11-18 00:00 UTC ⭐; <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon?hl=en" rel="nofollow">🔗</a> |
| **Gemini 4 Hydrogen** | Not separately published | 1M | Faster, lower-cost Gemini 4 tier; $1.50 / $7.50 flat pricing; released 2026-11-12 00:00 UTC ⭐; <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen" rel="nofollow">🔗</a> |
| **Claude Fable 5.2** | 128K | 1M | Current public Mythos-class frontier model; released 2026-11-09 00:00 UTC ⭐; <a href="https://www.anthropic.com/news/claude-fable-5-2-and-claude-mythos-5-2" rel="nofollow">🔗</a> |
| **Claude Mythos 5.2** | 128K | 1M | Restricted to Glasswing, CVP, and LSVP partners; released 2026-11-09 00:00 UTC ⭐; <a href="https://www.anthropic.com/news/claude-fable-5-2-and-claude-mythos-5-2" rel="nofollow">🔗</a> |
| **Meta Muse Ember** | 512K | 1M | High-speed ultra-low-cost multimodal reasoning model; released 2026-11-09 00:00 UTC ⭐; <a href="https://research.meta.ai/" rel="nofollow">🔗</a> |
| **Meta Muse Wonder** | 128K | 1M | Flagship multimodal reasoning model on Meta Model API; released 2026-10 00:00 UTC; <a href="https://research.meta.ai/" rel="nofollow">🔗</a> |
| **Kimi K3.1 Pro** | 128K | 1M | 2.8T/104B MoE; open weights and API released 2026-11-04 00:00 UTC ⭐; <a href="https://platform.moonshot.ai/" rel="nofollow">🔗</a> |
| **GPT-6.1 Terra** | 128K | 1.05M | Mid-tier frontier coding and reasoning model; released 2026-10-26 00:00 UTC ⭐; <a href="https://developers.openai.com/api/docs/models/gpt-6.1-terra" rel="nofollow">🔗</a> |
| **MiniMax M3.1 Flash** | 512K | 1M | Open-weight multimodal MoE with MiniMax Sparse Attention; released 2026-10-19 00:00 UTC ⭐; <a href="https://www.minimax.io/news" rel="nofollow">🔗</a> |
| **GPT-6.1 Sol** | 128K | 1.05M | Current public model; released 2026-09-29 00:00 UTC; <a href="https://developers.openai.com/api/docs/models/gpt-6.1-sol" rel="nofollow">🔗</a> |
| **GPT-6 Luna** | 128K | 1.05M | Current public model; released 2026-09-22 00:00 UTC; <a href="https://developers.openai.com/api/docs/models/gpt-6-luna" rel="nofollow">🔗</a> |
| **Claude Opus 5.5** | 128K | 1M | Current public model; released 2026-09-22 00:00 UTC; <a href="https://platform.claude.com/docs/en/models/overview" rel="nofollow">🔗</a> |
| **Claude Sonnet 5.5** | 128K | 1M | Current public model; released 2026-09-28 00:00 UTC; <a href="https://platform.claude.com/docs/en/models/overview" rel="nofollow">🔗</a> |
| **Claude Haiku 5.5** | 128K | 1M | Current public model; released 2026-10-07 00:00 UTC; <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a> |
| **Grok 4.7** | No separately specified text output cap | 500K | Input plus output must fit the request context; <a href="https://docs.x.ai/developers/release-notes" rel="nofollow">🔗</a> |
| **Mistral Large 4** | See endpoint limits | 1M | 1.05T / 52B active MoE; open weights (`Mistral-Large-4-1T-A52B`) released 2026-10-29 00:00 UTC ⭐; <a href="https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B" rel="nofollow">🔗</a> |
| **Claude Opus 4.6** | 128K (300K batch beta) | 1M | 300K output on Batch API via `output-300k-2026-03-24` beta header |
| **Claude Opus 4.7** | 128K (300K batch beta) | 1M | 300K output on Batch API via `output-300k-2026-03-24` beta header |
| **Claude Opus 4.8** | 128K (300K batch beta) | 1M | 300K output on Batch API via `output-300k-2026-03-24` beta header |
| **Claude Opus 5** | 128K (300K batch beta) | 1M | Released 2026-07-24 00:00 UTC; adaptive thinking; $5.00 / $25.00; 300K output on Batch API via `output-300k-2026-03-24` beta header |
| **Claude Sonnet 4.6** | 128K (300K batch beta) | 1M | Max output now 128K; 300K on Batch API via `output-300k-2026-03-24` beta header |
| **Claude Sonnet 5** | 128K (300K via beta) | 1M | Released 2026-06-30 00:00 UTC; adaptive thinking on by default; batch API supports 300K with `output-300k-2026-03-24` beta header |
| **Claude Sonnet 4.5** | 64K | 200K | - |
| **GPT-5.4** | 128K | 1.05M | - |
| **GPT-5.4 mini** | 128K | 400K | - |
| **GPT-5.4 nano** | 128K | 400K | - |
| **GPT-5.2** | 128K | 400K | Released 2026-12-02 00:00 UTC ⭐; API model IDs `gpt-5.2`, `gpt-5.2-chat-latest`, and `gpt-5.2-pro`; <a href="https://openai.com/index/introducing-gpt-5-2" rel="nofollow">🔗</a> |
| **Amazon Ergo** | 128K | 1M | 1.1T total / 55B active MoE; 400+ output tokens/sec on Bedrock; <a href="https://aws.amazon.com/ergo" rel="nofollow">🔗</a> |
| **GPT-5.3-Codex** | 128K | 400K | - |
| **GPT-5.5 Instant** | 128K | 1M | Default ChatGPT model since 2026-05-05 |
| **Gemini 3.1 Pro** | 64K | 1M | - |
| **Gemini 3.5 Flash** | 64K | 1M | Released 2026-05-19 at Google I/O 2026; 4x faster than 3.1 Pro |
| **Gemini 3.7 Flash** | 64K | 1M | Released 2026-08-13 00:00 UTC; most capable Flash model for coding and agents; intro pricing $0.75 / $3.75 through 2026-12-31 |
| **Gemini 3.6 Flash** | - | 1M | Released 2026-07-21 00:00 UTC; improved token efficiency vs 3.5 Flash; intro pricing $0.75 / $3.75 through 2026-12-31 |
| **Gemini 3 Pro** | 64K | 1M | - |
| **Gemini 3 Flash** | 64K | 1M | - |
| **Gemini 3.1 Flash-Lite** | 32K | 1M | - |
| **DeepSeek-V4.1-Flash** | 384K | 1M | API model ID `deepseek-flash`; 552B MoE, Causal Encoder-Decoder architecture (8B active input / 16B active output); updated `DeepSeek-V4.1-Flash-1017` checkpoint with compressed KV cache released 2026-10-17 00:00 UTC ⭐ |
| **DeepSeek-V4-Pro** | 384K | 1M | API model ID `deepseek-v4-pro`; open weights (V4-Pro-0813, MIT) released 2026-08-13; peak/off-peak API pricing; current endpoint serves DeepSeek V4-Pro-0813; image input is not supported |
| **DeepSeek-V3.2** | 8K / 64K (reasoner) | 128K | Reasoner mode unlocks 64K output |
| **Qwen3.5-Max** | 65K | 1M | - |
| **Qwen3.7-Max** | 65K | 1M | Extended thinking by default; proprietary, API-only |
| **GLM-5** | 128K | 200K | - |
| **GLM-5.1** | 131K | 200K | - |
| **MiniMax M3** | 512K | 1M (guaranteed 512K min) | Native multimodal (text/image/video); open weights on Hugging Face (MiniMax Community license) |
| **MiniMax M2.7** | 262K | 205K | Self-evolution capabilities; Agent Teams native; SWE-Pro 56.22% |
| **MiniMax-M2.5** | 131K | 1M | - |
| **Kimi K2.6** | 262K | 262K | Max output = 262,144 tokens (MIT open-weight) |
| **Kimi K2.7 Code** | 262K | 262K | Coding-focused variant of K2.6; 30% fewer thinking tokens; Modified MIT |
| **Kimi K3** | 128K | 1M | 2.8T MoE (16 of 896 experts active); open weights released 2026-07-27 00:00 UTC on Hugging Face (Kimi K3 License); $3.00 / $15.00 |
| **Meta Muse Spark 1.1** | - | 1M | Closed-weights frontier multimodal reasoning model; agentic tool and computer use; API-only (Meta Model API) |
| **Meta Muse Spark 1.2** | - | 1M | Coding-optimized; global public preview via Meta Model API; released 2026-08-05 00:00 UTC |
| **Inkling** | - | 1M | 975B/41B active MoE; Apache 2.0; multimodal (text/image/audio); released 2026-07-15 |
| **Qwen 3.8** | - | 1M | 2.4T MoE (~95B active); GA on Alibaba Cloud Model Studio 2026-08-03 00:00 UTC; $2.00 / $6.00; open checkpoint Qwen3.8-2.4T-A95B on Hugging Face |
| **Step-3.5-Flash** | 66K | 256K | - |
| **Grok 4** | - | 256K | Not publicly specified |
| **Grok 4 Fast** | 30K | 128K | Now aliased to Grok 4.3; $0.20 / $0.50 |
| **Grok 4.20** | 30K | 2M | All variants: $1.25 / $2.50 |
| **Grok 4.3** | 30K | 1M | Always-on reasoning; released 2026-05-01 |
| **Grok-4.5** | - | 500K | Multimodal (text+image); function calling, structured outputs, reasoning; $2.00 / $6.00; released 2026-07-08 |
| **Grok 4.6** | - | 500K | Released 2026-08-12 00:00 UTC; long-running agent focus; $2.00 / $6.00 (<200K ctx), $4.00 / $12.00 (≥200K); fast variant 2x price |
| **Mistral Small 4** | 8K | 256K | 119B MoE; multimodal (text+image); $0.15 / $0.60 |
| **Mistral Medium 3.5** | 8K | 256K | Released 2026-04-29; 128B dense; $1.50/$7.50 |
| **Mistral Large 3** | 8K | 256K | - |
| **Llama 4 Scout** | 16K | 10M | - |
| **Llama 4 Maverick** | 16K | 1M | - |
| **Claude Fable 5** | 128K | 1M | Mythos-class; $10.00 / $50.00; released 2026-06-09 |
| **Claude Mythos 5** | 128K | 1M | Mythos-class (restricted); $10.00 / $50.00; released 2026-06-09 |
| **Claude Fable 5.1** | 128K | 1M | Mythos-class update; same $10.00 / $50.00; cache reads cut 75% to $0.25; knowledge cutoff June 2026; released 2026-09-01 00:00 UTC |
| **Claude Mythos 5.1** | 128K | 1M | Restricted to Glasswing, CVP, LSVP partners; same $10.00 / $50.00; released 2026-09-01 00:00 UTC |
| **Mercury 2.5 Preview** | 65,536 | 260K | Diffusion reasoning LLM; OpenAI-compatible; ~1,107 tok/s; $0.04/$0.15 per 1M; released 2026-08-31 00:00 UTC |
| **Tencent Hy4 preview** | 64K | 1M | 770B/49B MoE; Gated DeepSeek Sparse Attention; Apache 2.0 open weights; released 2026-08-28 00:00 UTC |
| **GPT-4.1** | 128K | 1M | Knowledge cutoff June 2024; $2.00 / $8.00; retired from ChatGPT Feb 13, 2026; API still available; released 2025-04-14 00:00 UTC |
| **GPT-4.1 mini** | 128K | 1M | Knowledge cutoff June 2024; $0.40 / $1.60; retired from ChatGPT Feb 13, 2026; API still available; released 2025-04-14 00:00 UTC |
| **GPT-4.1 nano** | 128K | 1M | Knowledge cutoff June 2024; $0.10 / $0.40; retired from ChatGPT Feb 13, 2026; API still available; released 2025-04-14 00:00 UTC |
| **GPT-5.6 Sol** | 128K | 1.05M | GA; knowledge cutoff 2026-02-16; promo pricing $4.00 / $20.00 at least through 2026-11-21; released 2026-07-09 |
| **GPT-5.6 Terra** | 128K | 1.05M | GA; knowledge cutoff 2026-02-16; price cut 2026-07-30 to $2.00 / $12.00; released 2026-07-09 |
| **GPT-5.6 Luna** | 128K | 1.05M | GA; knowledge cutoff 2026-02-16; price cut 2026-07-30 to $0.20 / $1.20; released 2026-07-09 |
| **GPT-6 Astra** | 128K | 1.05M | Successor to GPT-5.6 Sol; knowledge cutoff 2026-04-30; $10.00 / $50.00; requests over 272K input tokens billed at 2x input/cache, 1.5x output; released 2026-09-03 00:00 UTC |
| **GLM-5.3** | 128K | 1M | Open weights released 2026-08-28 (custom GLM-5.3 license); `reasoning_effort` low/high/max |
| **GLM-5.3-Flash** | 128K | 1M | 320B/18B natively multimodal MoE; MIT weights; $0.15 / $0.50; released 2026-08-26 |
| **Sakana Fugu Ultra v2.0** | - (not published) | 1M | Routes across a pool of models; 2x input / 1.5x output pricing above 272K; released 2026-09-11 |
| **Meta Muse Spark 1.3** | - | 1M | Agentic coding update to 1.2; ~20% fewer tool calls, ~25% fewer tokens; same $1.25 / $4.25; released 2026-09-02 00:00 UTC |
| **Gemini 3.1 Flash Image** | - | 131K | Image + text + audio understanding; generation; $0.50/1M text+image input tokens; output images priced by resolution ($0.045/512px, $0.067/1Kpx, $0.101/2Kpx); GA June 2026 |

#### Cached & Batch Pricing

Discounted pricing tiers for high-volume usage. All prices in USD per million tokens.

| Model | Standard Input | Cached Input | Batch Discount | Notes |
|-------|---------------|-------------|----------------|-------|
| **Gemini 4 Carbon** | $2.00 intro / $4.00 list | $0.10 read | 50% off | Intro $2.00 / $10.00 through 2026-11-30, then $4.00 / $20.00; GA 2026-11-10 00:00 UTC ⭐; <a href="https://ai.google.dev/gemini-api/docs/pricing" rel="nofollow">🔗</a> |
| **Claude Fable 5.2** | $8.00 | $0.20 read / $10.00 (5m) or $16.00 (1h) write | 50% off | 20% price cut vs Fable 5.1; fast mode $16.00 / $80.00 (up to 2.5x faster); released 2026-11-09 00:00 UTC ⭐; <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a> |
| **Claude Mythos 5.2** | $8.00 | $0.20 read / $10.00 (5m) or $16.00 (1h) write | 50% off | Restricted to Glasswing, CVP, and LSVP partners; same pricing as Fable 5.2; released 2026-11-09 00:00 UTC ⭐; <a href="https://www.anthropic.com/news/claude-fable-5-2-and-claude-mythos-5-2" rel="nofollow">🔗</a> |
| **Meta Muse Ember** | $0.10 (<=200K) / $0.30 (>200K) | $0.004 (<=200K) / $0.012 (>200K) read | - | Output $0.50 / $1.50 by context tier; released 2026-11-09 00:00 UTC ⭐; <a href="https://research.meta.ai/" rel="nofollow">🔗</a> |
| **Meta Muse Wonder** | $4.00 | $0.20 read | - | Output $20.00; 1M context on Meta Model API; released 2026-10 00:00 UTC; <a href="https://research.meta.ai/" rel="nofollow">🔗</a> |
| **Kimi K3.1 Pro** | $2.00 | $0.20 read (90% off) | - | Output $10.00; 2.8T MoE; released 2026-11-04 00:00 UTC ⭐; <a href="https://platform.moonshot.ai/" rel="nofollow">🔗</a> |
| **GPT-6.1 Terra** | $1.00 | $0.05 read (95% off) / $1.25 write | 50% off Batch/Flex | Output $5.00; 50% cheaper than GPT-5.6 Terra; >272K prompt input/cache 2x and output 1.5x; released 2026-10-26 00:00 UTC ⭐; <a href="https://developers.openai.com/api/docs/models/gpt-6.1-terra" rel="nofollow">🔗</a> |
| **MiniMax M3.1 Flash** | $0.15 | $0.015 read (90% off) | - | Output $0.60; 1M context with MiniMax Sparse Attention; released 2026-10-19 00:00 UTC ⭐; <a href="https://www.minimax.io/news" rel="nofollow">🔗</a> |
| **GPT-6.1 Sol** | $2.00 | $0.10 read / $2.50 write | 50% off Batch/Flex | Fast 2x; Ultrafast 6x; >272K prompt input/cache 2x and output 1.5x; <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a> |
| **GPT-6 Luna** | $0.10 | $0.01 read / $0.125 write | 50% off Batch/Flex | Fast 2x; >272K same multipliers; <a href="https://developers.openai.com/api/docs/models/gpt-6-luna" rel="nofollow">🔗</a> |
| **Claude Opus 5.5** | $4.00 | $0.20 read / $5.00 (5m) or $8.00 (1h) write | 50% off | Fast research preview $8.00 / $40.00; <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a> |
| **Claude Sonnet 5.5** | $2.00 | $0.10 read / $2.50 (5m) or $4.00 (1h) write | 50% off | Full 1M standard-rate context; <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a> |
| **Claude Haiku 5.5** | $0.10 / $0.50 | $0.01 / $0.05 read | 50% off | Rates depend on prompt <=100K / >100K, including cached tokens; <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a> |
| **Grok 4.7** | $2.00 / $4.00 | $0.50 / $1.00 read | Not supported | Higher tier above 200K prompt; <a href="https://docs.x.ai/developers/models/grok-4.7" rel="nofollow">🔗</a> |
| **Mistral Large 4** | $0.68 sale / $1.36 list | $0.07 sale / $0.14 list | See rate card | Open weights released 2026-10-29 00:00 UTC ⭐; hosted API discount continues; <a href="https://docs.mistral.ai/models/mistral-large-4-0" rel="nofollow">🔗</a> |
| **Claude Opus 5** | $5.00 | $0.50 (hit) / $6.25 (5m write) | 50% off | Batch: $2.50 in / $12.50 out; fast mode $10/$50 (research preview); released 2026-07-24 |
| **Claude Opus 4.7** | $5.00 | $0.50 (hit) / $6.25 (5m write) | 50% off | Batch: $2.50 in / $12.50 out |
| **Claude Opus 4.8** | $5.00 | $0.50 (hit) / $6.25 (5m write) | 50% off | Same pricing as 4.7; fast mode $10/$50 |
| **Claude Opus 4.6** | $5.00 | $0.50 (hit) / $6.25 (5m write) | 50% off | Batch: $2.50 in / $12.50 out |
| **Claude Sonnet 4.6** | $3.00 | $0.30 (hit) / $3.75 (5m write) | 50% off | Batch: $1.50 in / $7.50 out |
| **Claude Sonnet 5** | $2.00 | $0.20 (hit) / $2.50 (5m write) | 50% off | $2.00 / $10.00 now the standard price; scheduled 2026-09-01 increase to $3.00 / $15.00 cancelled; Batch: $1.00 in / $5.00 out |
| **Claude Sonnet 4.5** | $3.00 | $0.30 (hit) / $3.75 (5m write) | 50% off | Batch: $1.50 in / $7.50 out |
| **GPT-5.4** | $2.50 | $0.25 | 50% off | Data residency +10% |
| **GPT-5.2** | $1.75 | $0.175 | 50% off | Output $14.00 / 1M; API released 2026-12-02 00:00 UTC ⭐; <a href="https://openai.com/index/introducing-gpt-5-2" rel="nofollow">🔗</a> |
| **GPT-5.4 mini** | $0.75 | $0.075 | 50% off | Official output rate is $4.50 / 1M; 400K context; released 2026-12-02 01:05 UTC ⭐; <a href="https://openai.com/index/introducing-gpt-5-4-mini-and-nano/" rel="nofollow">🔗</a> |
| **GPT-5.4 nano** | $0.20 | $0.02 | 50% off | Official output rate is $1.25 / 1M; API-only; <a href="https://openai.com/index/introducing-gpt-5-4-mini-and-nano/" rel="nofollow">🔗</a> |
| **GPT-5.3-Codex** | $1.75 | $0.175 | 50% off | - |
| **GPT-5.5 Instant** | $0.20 | $0.02 | 50% off | Free-tier ChatGPT default since 2026-05-05; API pricing $0.20/$1.00 |
| **Gemini 3.1 Pro** | $2.00 | $0.20–$0.40 + $4.50/hr storage | 50% off | Tiered by input length |
| **Gemini 3.5 Flash** | $1.50 | $0.15 | 50% off | Released 2026-05-19; 4x faster than 3.1 Pro |
| **Gemini 3.7 Flash** | $0.75 (intro) | $0.075 | 50% off | Intro $0.75 / $3.75 through 2026-12-31, then $1.50 / $7.50; released 2026-08-13 00:00 UTC |
| **Gemini 3.8 Flash** | $0.75 (intro) | $0.075 | 50% off | Intro $0.75 / $3.75 through 2026-12-31, then $1.50 / $7.50; 1M context; released 2026-09-02 00:00 UTC |
| **Gemini 3.6 Flash** | $0.75 (intro) | - | 50% off | Intro $0.75 / $3.75 through 2026-12-31, then $1.50 / $7.50; released 2026-07-21 00:00 UTC |
| **Gemini 3.5 Flash-Lite** | $0.30 | - | 50% off | $0.30 / $2.50; most cost-efficient GA Gemini model; released 2026-07-21 00:00 UTC |
| **Gemini 3 Flash** | $0.50 | $0.05 + $1.00/hr storage | 50% off | - |
| **Gemini 3.1 Flash-Lite** | $0.25 | $0.025 + $0.25/hr storage | 50% off | Cached input $0.025/1M (Vertex standard tier, ≤200K ctx) |
| **DeepSeek-V4.1-Flash** | $0.15 off-peak / $0.30 peak | $0.003–$0.006 (hit) | - | Peak/off-peak pricing (off-peak = 50% of peak; peak 01:00–04:00 & 06:00–10:00 UTC Mon–Fri); output $0.60–$1.20; updated `V4.1-Flash-1017` checkpoint released 2026-10-17 00:00 UTC ⭐ |
| **DeepSeek-V4-Pro** | $0.66 off-peak / $1.32 peak | $0.022–$0.044 (hit) | - | Peak/off-peak pricing (off-peak = 50% of peak); output $1.98–$3.96 |
| **DeepSeek-V4-Flash-Vision-Exp** | $0.22 off-peak / $0.44 peak | $0.007–$0.014 (hit) | - | Images billed at up to 384 tokens each at V4-Flash rates; Files API free; released 2026-08-21 00:00 UTC |
| **DeepSeek-V3.2** | $0.28 | $0.028 | - | No longer listed on the DeepSeek API pricing page as of 2026-08 |
| **Qwen3.5-Max** | $0.40 | Available | 50% off | - |
| **Qwen3.7-Max** | $2.50 | $0.25 | - | 90% cached discount; proprietary API-only |
| **GLM-5 / GLM-5.1** | $1.00 | $0.20 | - | - |
| **Grok 4** | $3.00 | $0.75 | - | - |
| **Grok 4 Fast** | $0.20 | $0.05 | - | Aliased to Grok 4.3; output $0.50/1M |
| **Grok 4.20** | $1.25 | $0.20 | - | All variants: reasoning, non-reasoning, multi-agent |
| **Grok 4.3** | $1.25 | $0.20 | - | ~38% cheaper input than 4.20; released 2026-05-01 |
| **Grok-4.5** | $2.00 (<200K) / $4.00 (≥200K) | $0.30 (hit) | - | Tiered by context; output $6.00 / $12.00; multimodal text+image; released 2026-07-08 |
| **Grok 4.6** | $2.00 (<200K) / $4.00 (≥200K) | $0.50 (hit) | - | Output $6.00 / $12.00 by context tier; fast variant 2x price; released 2026-08-12 00:00 UTC |
| **Mistral Small 4** | $0.15 | $0.015 (estimated) | - | 119B MoE; multimodal; released 2026-03-16 |
| **Command A+** | $0.40 | - | - | 25B active (218B total MoE); faster than GPT-5.4 nano, Claude Haiku, Grok 4.3; released 2026-05 |
| **Mistral Large 3** | $0.50 | $0.05 (cached) | - | Cached input $0.05/1M; 256K context |
| **Step-3.5-Flash** | $0.10 | - | - | - |
| **Claude Fable 5** | $10.00 | $1.00 (hit) / $12.50 (5m write) | 50% off | Batch: $5.00 in / $25.00 out; fast mode $20/$100 |
| **Claude Mythos 5** | $10.00 | $1.00 (hit) / $12.50 (5m write) | 50% off | Same pricing as Fable 5; restricted access via Project Glasswing |
| **Claude Fable 5.1** | $10.00 | $0.25 (hit, 75% cut) / $12.50 (5m) / $20.00 (1h) | 50% off | Batch: $5.00 in / $25.00 out; cache reads cut from $1.00 to $0.25; knowledge cutoff June 2026; released 2026-09-01 00:00 UTC |
| **Claude Mythos 5.1** | $10.00 | $0.25 (hit, 75% cut) / $12.50 (5m) / $20.00 (1h) | 50% off | Same pricing as Fable 5.1; restricted access via Glasswing, CVP, LSVP; released 2026-09-01 00:00 UTC |
| **Mercury 2.5 Preview** | $0.04 | $0.004 (hit) | - | OpenAI-compatible; 260K context; ~1,107 tok/s output; released 2026-08-31 00:00 UTC |
| **Tencent Hy4 preview** | TBD (open weights Apache 2.0) | - | - | 770B/49B MoE; 1M context; available on Tencent Cloud TokenHub and OpenRouter; released 2026-08-28 00:00 UTC |
| **MiniMax M2.7** | $0.30 | - | - | Self-evolution capabilities; Agent Teams native; SWE-Pro 56.22%; 205K context; released 2026-03-18 |
| **MiniMax M3** (≤512K) | $0.30 | $0.06 (hit) | - | Extended context (>512K): $0.60/$2.40; released 2026-06-01 |
| **Kimi K3** | $3.00 | $0.30 (hit, 90% cached) | - | 2.8T MoE; 1M context; open weights released 2026-07-27 00:00 UTC on Hugging Face (Kimi K3 License) |
| **Meta Muse Spark 1.1** | API-only | - | - | Closed-weights; 1M context; agentic tool and computer use; released 2026-07-09 |
| **Meta Muse Spark 1.2** | $1.25 | $0.15 (hit) | - | Meta Model API standard tier $1.25 / $4.25; coding-optimized; global public preview; released 2026-08-05 00:00 UTC |
| **Inkling** | $1.87 | - | - | 975B/41B active MoE; 1M context; Apache 2.0; multimodal; released 2026-07-15 |
| **Qwen 3.8** | $2.00 | - | - | GA 2026-08-03 00:00 UTC on Alibaba Cloud Model Studio; $2.00 / $6.00; 1M context; 2.4T MoE |
| **Qwen3.7-Plus** | $0.40 | - | - | Released 2026-06-03; 1M context |
| **Step 3.7 Flash** | Free | - | - | Free tier available; 1M context; released 2026-05-28 |
| **NVIDIA Nemotron 3 Ultra** | Free | - | - | Free via NVIDIA NIM; 1M context (NVFP4 Blackwell) |
| **GPT-4.1** | $2.00 | $0.20 | - | 1M context; knowledge cutoff June 2024; retired from ChatGPT Feb 13, 2026; API still available |
| **GPT-4.1 mini** | $0.40 | $0.04 | - | 1M context; retired from ChatGPT Feb 13, 2026; API still available |
| **GPT-4.1 nano** | $0.10 | $0.01 | - | 1M context; retired from ChatGPT Feb 13, 2026; API still available; OpenAI's cheapest model |
| **GPT-5.6 Sol** | $4.00 (promo) | $0.40 (hit) / $5.00 (cache write) | 50% off | Promo $4.00 / $20.00 at least through 2026-11-21; cache write 1.25x input; cached read 90% discount |
| **GPT-5.6 Terra** | $2.00 | $0.20 (hit) / $2.50 (cache write) | 50% off | Price cut 2026-07-30 to $2.00 / $12.00; cache write 1.25x input; cached read 90% discount |
| **GPT-5.6 Luna** | $0.20 | $0.02 (hit) / $0.25 (cache write) | 50% off | Price cut 2026-07-30 to $0.20 / $1.20; cache write 1.25x input; cached read 90% discount |
| **GPT-5.6 Cyber** | $12.50 | $1.25 (hit) / $15.625 (cache write) | - | $12.50 / $75.00; restricted access via Daybreak Red partner program; released 2026-08-10 00:00 UTC |
| **GPT-6 Astra** | $10.00 | $1.00 (hit) / $12.50 (cache write) | 50% off | 1.05M context; requests over 272K input tokens billed at 2x input/cache, 1.5x output; released 2026-09-03 00:00 UTC |
| **Meta Muse Spark 1.3** | $1.25 | $0.15 (hit) | - | Meta Model API standard tier $1.25 / $4.25, same as 1.2; released 2026-09-02 00:00 UTC |

#### Speed & Latency

Output throughput and time-to-first-token from <a href="https://artificialanalysis.ai" rel="nofollow">Artificial Analysis</a> and provider benchmarks.

| Model | Output Speed (tok/s) | TTFT | Notes |
|-------|---------------------|------|-------|
| **Celeris-1** | ~1,573 | - | Diffusion LLM by Celeris; fastest model on Artificial Analysis; released 2026-07-27 00:00 UTC |
| **Mercury 2.5 Preview** | ~1,107 | - | Diffusion reasoning LLM by Inception Labs; 260K context; OpenAI-compatible; released 2026-08-31 00:00 UTC |
| **Mercury 2** | ~927 | - | Inception Labs diffusion LLM |
| **Ling 3.0 Flash** | ~399 | - | Among fastest models on Artificial Analysis |
| **Gemini 3.1 Flash-Lite** | ~250 | ~2.1s | Fastest budget Google model |
| **Step-3.5-Flash** | 85–350 | - | Variable by provider; peak ~350 tok/s |
| **Gemini 3 Flash** | ~193 | ~4.16s | - |
| **MiniMax-M2.5 Lightning** | ~100 | - | Faster tier |
| **GPT-5.3-Codex** | ~86 | ~77.86s | High TTFT due to extended reasoning |
| **Grok 4** | ~56 | ~8.96s | - |
| **MiniMax-M2.5 Standard** | ~50 | - | - |

> Historical throughput measurements below are workload-specific snapshots, not current provider-wide speed guarantees.
> Fast mode (research preview) is available on Claude Fable 5.2 at $16.00 / $80.00 per 1M tokens (up to 2.5x faster), Claude Opus 5.5 at $8.00 / $40.00, and Claude Opus 5 / 4.8 at $10.00 / $50.00; it is not available on Claude Opus 4.7 or earlier. Source: <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a>

**Latency measurement:** compare the same model, reasoning effort, prompt length, output length, service tier, and region. Output tokens/second does not include time to first token or reasoning time. OpenAI Ultrafast is a separately priced tier for Astra and Sol, not a throughput guarantee; GPT-6.1 Terra delivers ~3x faster end-to-end agent completion than GPT-6.1 Sol and GPT-6 Astra at standard tier. <a href="https://developers.openai.com/api/docs/models/gpt-6.1-terra" rel="nofollow">🔗</a>.

#### Training Data Cutoffs

Published training cutoffs are approximate knowledge boundaries, not a guarantee that every earlier fact is known or every later fact is absent. Browsing and retrieval can supply newer information.

| Model | Training Cutoff | Notes |
|-------|----------------|-------|
| **GPT-6.1 Terra** | 2026-06-01 00:00 UTC | Official model card; released 2026-10-26 00:00 UTC ⭐ |
| **Claude Fable 5.2 / Mythos 5.2** | June 2026 | Released 2026-11-09 00:00 UTC ⭐; Anthropic model card |
| **Gemini 4 Carbon** | March 2026 | GA 2026-11-10 00:00 UTC ⭐; DeepMind model card |
| **GPT-6.1 Sol** | 2026-04-30 00:00 UTC | Current model card |
| **GPT-6 Luna** | 2026-05-18 00:00 UTC | Current model card |
| **Claude Opus / Sonnet / Haiku 5.5** | 2026-06 | Current model overview; cutoff differs from release date |
| **Claude Opus 5** | May 2026 | Released 2026-07-24 |
| **Claude Fable 5.1** | June 2026 | Released 2026-09-01 00:00 UTC; Anthropic watermarks post-2026-08-02 text outputs |
| **Claude Mythos 5.1** | June 2026 | Released 2026-09-01 00:00 UTC; same model as Fable 5.1 |
| **Claude Sonnet 4.6** | Jan 2026 | Reliable knowledge: Aug 2025 |
| **Claude Sonnet 5** | Jan 2026 | Reliable knowledge cutoff Jan 2026; released 2026-06-30 00:00 UTC |
| **Claude Opus 4.7 / 4.8** | Jan 2026 | Reliable knowledge: Jan 2026 |
| **Claude Opus 4.6** | Aug 2025 | Reliable knowledge: May 2025 |
| **GPT-5.4 / mini / nano** | Aug 31, 2025 | - |
| **GPT-5.3-Codex** | Aug 31, 2025 | - |
| **GPT-5.6 (Sol / Terra / Luna)** | Feb 16, 2026 | Official OpenAI models page |
| **GPT-6 Astra** | Apr 30, 2026 | Released 2026-09-03 00:00 UTC |
| **Grok 4 Fast** | Jul 2025 | - |
| **Grok 4.20 / 4.3** | Jul 2025 | Approximate; not publicly disclosed |
| **Grok-4.5** | ~Nov 2024 | Same cutoff family as Grok 4; approximate; not separately disclosed |
| **Grok 4.6** | Feb 1, 2026 | Official; released 2026-08-12 00:00 UTC |
| **DeepSeek-V4 (Flash/Pro)** | May 2025 | - |
| **Gemini 3.1 Flash-Lite** | Jan 2025 | - |
| **Gemini 3.1 Pro / 3 Pro / 3 Flash** | Jan 2025 | - |
| **Grok 4** | ~Nov–Dec 2024 | Approximate |
| **DeepSeek-V3.2** | Jul 2024 | - |
| **Llama 4 Scout / Maverick** | Aug 2024 | - |
| **DeepSeek-R1** | ~Oct 2023 | Based on base model |
| **GPT-4.1 / mini / nano** | June 2024 | Retired from ChatGPT Feb 13, 2026; API still available |
| **GPT-4.5** | June 2024 | Retired from API July 2025; retiring from ChatGPT 2026-06-27 |
| **Kimi K3 / K3.1 Pro** | ~Jul 2025 | Approximate; not separately disclosed; K3.1 Pro released 2026-11-04 00:00 UTC ⭐ |
| **Meta Muse Spark 1.1 / Wonder / Ember** | ~Jan 2026 | Approximate; not separately disclosed; Muse Ember released 2026-11-09 00:00 UTC ⭐ |
| **Inkling** | ~Jan 2026 | Approximate; not separately disclosed; released 2026-07-15 |
| **Qwen 3.8** | ~Jan 2026 | Approximate; not separately disclosed; released 2026-07-19 |

> Models not listed (Qwen, GLM, MiniMax, Kimi, Step, Mistral): training cutoff not publicly disclosed.

#### Multilingual Support

| Model | Languages | Details |
|-------|----------|---------|
| **Qwen3.5-Max** | 201 | Largest language coverage |
| **Llama 4 Scout** | 200 | Pre-training languages |
| **Qwen3-Max-Thinking** | 119 | Qwen3 series |
| **Gemini 4 Carbon** | 100+ | Unified multimodal reasoning across 100+ languages; GA 2026-11-10 00:00 UTC ⭐ |
| **Gemini 3 Flash** | 100 | 91.8% MMMLU score across 100 languages |
| **Gemini 3.1 Pro / 3 Pro** | 100+ | - |
| **Gemini 3.7 Flash** | 100 | HLE-Verified 53.6% (released 2026-08-13) |
| **Gemini 3.8 Flash** | 100 | Same effort levels as 3.7 Flash; released 2026-09-02 00:00 UTC |
| **Gemini 3.1 Flash-Lite** | 100 | 91.3% MMMLU score |
| **Llama 4 Maverick** | 12 | Output languages |
| **Claude (all)** | Many | English-optimized; broad multilingual; Fable 5.2 and 5.5 family support multilingual reasoning and vision |
| **GPT-6.1 (Sol / Terra) / GPT-5.4** | Many | Broad multilingual coverage |
| **Mistral Large 4** | Many | Multilingual open-weight 1.05T MoE; released 2026-10-29 00:00 UTC ⭐ |
| **Kimi K3.1 Pro** | Many | Multilingual text/image/video understanding; released 2026-11-04 00:00 UTC ⭐ |
| **DeepSeek (all)** | Many | Chinese + English focused |
| **Grok (all)** | Many | - |
| **GLM-5 / GLM-5.1** | Many | 28.5T token training data |
| **Inkling** | Many | Multimodal (text/image/audio); released 2026-07-15 |
| **Qwen 3.8 / Qwen4-Max-Preview** | Many | Multilingual support; Qwen4-Max-Preview released 2026-11-11 00:00 UTC ⭐ |

Language coverage is task-specific. A count of supported languages is not a translation-quality ranking; evaluate the target language, script, code-switching, and domain vocabulary. Gemini 3.8 TTS and Embed 5 coverage are documented in their specialized catalogs below.

#### Structured Output & Function Calling

Support depends on both model and API endpoint. JSON mode is not the same as schema-constrained output; tool calling does not automatically enable every hosted tool.

| Model | Structured output | Tool calling | Endpoint condition | Source |
|-------|-------------------|--------------|--------------------|--------|
| GPT-6.1 Terra | Supported | Supported | Tool calling on Responses API; Chat Completions tools require effort `none` | <a href="https://developers.openai.com/api/docs/models/gpt-6.1-terra" rel="nofollow">🔗</a> |
| GPT-6.1 Sol | Supported | Supported | Tool calling on Responses; not Chat Completions | <a href="https://developers.openai.com/api/docs/models/gpt-6.1-sol" rel="nofollow">🔗</a> |
| GPT-6 Luna | Supported | Supported | Chat Completions tools require effort none; Responses supports tools | <a href="https://developers.openai.com/api/docs/models/gpt-6-luna" rel="nofollow">🔗</a> |
| Claude Fable 5.2 / 5.5 family | See schema support | Supported | Always-on adaptive thinking with `effort` parameter on Fable 5.2 | <a href="https://platform.claude.com/docs/en/models/overview" rel="nofollow">🔗</a> |
| Gemini 4 Carbon | Supported | Supported | Native tool use, code execution, and 1M continuation via Gemini API / Vertex AI | <a href="https://deepmind.google/technologies/gemini/gemini-4-carbon-model-card/" rel="nofollow">🔗</a> |
| Grok 4.7 | Supported | Supported | No Batch API support; check current endpoint parameters | <a href="https://docs.x.ai/developers/models/grok-4.7" rel="nofollow">🔗</a> |

#### Regional Availability

| Provider | API Availability | Cloud Partners | Notes |
|----------|-----------------|----------------|-------|
| **Anthropic** | Global | AWS Bedrock, GCP Vertex AI, Microsoft Foundry | US-only inference at 1.1x via `inference_geo`; Claude Fable 5.2 GA 2026-11-09 00:00 UTC ⭐ across Claude API, Bedrock, Vertex AI, and Foundry; Mythos 5.2 restricted to CVP, LSVP, and Glasswing partners |
| **OpenAI** | Global | Azure OpenAI, AWS | GPT-5.2 API launched 2026-12-02 00:00 UTC ⭐; data residency endpoints +10% (post-3/5/26); GPT-6.1 Terra GA 2026-10-26 00:00 UTC ⭐; GPT-6-Cyber restricted to Daybreak partners; ChatGPT Enterprise and Edu available via AWS Marketplace |
| **Sakana AI** | Global except EU/EEA | - | Fugu Ultra v2.0 / Max v1.0 are not sold in the EU or EEA at launch (released 2026-09-11) |
| **Google** | Global | Google AI Studio, Vertex AI | Gemini 4 Carbon GA 2026-11-10 00:00 UTC ⭐ ($2.00/$10.00 intro through 2026-11-30); Gemini 2.5 Pro and 2.5 Flash marked deprecated 2026-11-02 00:00 UTC ⭐ (auto-routing to 3.8 Flash and 3.5 Flash-Lite starting 2026-12-01) |
| **DeepSeek** | Global | Azure (R1 only, select regions) | China-based servers; `DeepSeek-V4.1-Flash-1017` checkpoint released 2026-10-17 00:00 UTC ⭐ |
| **Alibaba (Qwen)** | Global | Alibaba Cloud Model Studio | China-based; globally accessible; `qwen4-max-preview` launched 2026-11-11 00:00 UTC ⭐ |
| **Zhipu AI (GLM)** | Global | Z.AI API, Vercel AI Gateway, DigitalOcean, OpenRouter | GLM-5.2 MIT weights enable self-hosting; GLM-5.3 weights (custom license) published 2026-08-28; GLM-5.3-Flash MIT weights 2026-08-26 |
| **MiniMax** | Global | MiniMax API, Hugging Face | MiniMax M3.1 Flash open weights and API released 2026-10-19 00:00 UTC ⭐; H3-Image released 2026-11-10 00:00 UTC ⭐ |
| **Moonshot AI (Kimi)** | Global | platform.kimi.ai, Amazon Bedrock, Hugging Face | K2.x MIT open-weight; Kimi K3.1 Pro weights and API released 2026-11-04 00:00 UTC ⭐ under the Kimi License |
| **xAI / SpaceXAI (Grok 4.3 / 4.5 / 4.6 / 4.7)** | US-focused | Oracle OCI (East/Midwest/West), Amazon Bedrock, OpenRouter, Vercel, Cloudflare | Grok 4.7 served on US regional endpoint; Grok Voice 3.0 ($0.08/min) released 2026-10-14 00:00 UTC ⭐; Grok Bot 1.0 GA 2026-11-02 00:00 UTC ⭐ |
| **Mistral** | Global | Azure AI Foundry, AWS, GCP, Hugging Face | Mistral Large 4 open weights (`Mistral-Large-4-1T-A52B`) released 2026-10-29 00:00 UTC ⭐; Managed Agents preview launched 2026-11-05 00:00 UTC ⭐ |
| **Meta (Llama)** | Global (self-host) | All major cloud providers | Llama 4 Community License |
| **Meta (Muse Spark / Wonder / Ember)** | Global | Meta Model API, GCP Vertex AI Model Garden | Muse Wonder ($4.00/$20.00, Oct 2026) and Muse Ember ($0.10/$0.50, 2026-11-09 00:00 UTC ⭐) available on Meta Model API and Vertex AI Model Garden |
| **Thinking Machines Lab (Inkling)** | US-focused | Inkling API | Open-weight model (Apache 2.0); 975B/41B active MoE; 1M context; released 2026-07-15 |
| **Alibaba (Qwen 3.8)** | Global (GA) | Alibaba Cloud Model Studio (Beijing, Hong Kong, Singapore, Tokyo, Frankfurt, Virginia) | GA 2026-08-03 00:00 UTC; $2.00 / $6.00; OpenAI-, Anthropic-, and DashScope-compatible endpoints; open checkpoint on Hugging Face |
| **StepFun** | Global | HuggingFace | Apache 2.0 open-source |

**Endpoint scope:** OpenAI lists US/EU residency charges separately from base token prices. Grok 4.7 is also served on the US regional endpoint. Eligibility for a hosted service does not establish eligibility for a restricted security model. Confirm the provider-supported country and deployment region before choosing an endpoint. <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a> <a href="https://docs.x.ai/developers/release-notes" rel="nofollow">🔗</a>.

### Free-Source Models 🆓

Self-hostable models with permissive licenses or open weights for privacy, cost control, and customization.

| Model | Company | Params | Context | License |
|-------|---------|--------|---------|---------|
| **Qwen3.8-Flash-Next** | Alibaba / Qwen | 180B | 1.15M | Apache 2.0 / official open-weight release; <a href="https://huggingface.co/Qwen/Qwen3.8-Flash-Next" rel="nofollow">🔗</a> |
| **Kimi K3.1 Pro** | Moonshot AI | 2.8T / 104B active (MoE, 896 experts) | 1M | Kimi License (open weights released 2026-11-04 00:00 UTC ⭐); <a href="https://huggingface.co/moonshotai" rel="nofollow">🔗</a> |
| **Mistral Large 4** | Mistral AI | 1.05T / 52B active (MoE + 1.6B vision) | 1M | Mistral Ecosystem Open-Weight License (released 2026-10-29 00:00 UTC ⭐); <a href="https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B" rel="nofollow">🔗</a> |
| **MiniMax M3.1 Flash** | MiniMax | MoE (MiniMax Sparse Attention) | 1M | MiniMax Community (released 2026-10-19 00:00 UTC ⭐); <a href="https://huggingface.co/MiniMaxAI" rel="nofollow">🔗</a> |
| **DeepSeek-V4.1-Flash** | DeepSeek | 552B (MoE, 8B/16B active) | 1M | MIT (`DeepSeek-V4.1-Flash-1017` checkpoint released 2026-10-17 00:00 UTC ⭐) |
| **GLM-5.3-Flash** | Zhipu AI (Z.ai) | 320B / 18B active (MoE) | 1M | MIT |
| **GLM-5.3** | Zhipu AI (Z.ai) | 753B / 40B active (MoE) | 1M | GLM-5.3 License (custom) |
| **Qwen3.5-Max** | Alibaba | 397B / 17B active (MoE) | 262K | Apache 2.0 |
| **Qwen3.6-27B** | Alibaba | 27B dense | 262K | Apache 2.0 |
| **Qwen3.5-122B** | Alibaba | 397B / 17B active (MoE) | 262K | Apache 2.0 |
| **Qwen3.5-27B** | Alibaba | 27B dense | 262K | Apache 2.0 |
| **Mistral Small 4** | Mistral AI | 119B / 6B active (MoE, 128 experts) | 256K | Apache 2.0 |
| **Mistral Large 3** | Mistral AI | 675B / 41B active (MoE) | 256K | Apache 2.0 |
| **Command A+** | Cohere | 25B active (218B total MoE) | 128K | Apache 2.0 |
| **Llama 4 Scout** | Meta | 109B | 10M | Community |
| **Llama 4 Maverick** | Meta | 400B | 128K | Community |
| **GPT-OSS-120B** | OpenAI | 117B | 128K | Apache 2.0 |
| **GLM-5.1** | Zhipu AI | 754B / 40B active (MoE) | 200K | MIT |
| **GLM-4.7** | Zhipu AI | 400B+ MoE | 205K | Open Weight |
| **Gemma 4 31B** | Google | 31B dense | 256K | Apache 2.0 |
| **Gemma 4 26B-A4B** | Google | 26B MoE (4B active) | 256K | Apache 2.0 |
| **Qwen 2.5 Coder 32B** | Alibaba | 32B dense | 128K | Apache 2.0 |
| **Step-3.5-flash** | StepFun | 196B / 11B active (MoE) | 256K | Open Weight |
| **Yi-Coder** | 01.AI | 9B/1.5B | 128K | Apache 2.0 |
| **Lizzy-7B** | Flower Labs | 7B | - | MIT |
| **MiMo-V2.5** | Xiaomi | 309B / 15B active | 1M | MIT |
| **MiMo-V2.5-Pro** | Xiaomi | 1.02T / 42B active | 1M | MIT |
| **NVIDIA Nemotron 3 Ultra** | NVIDIA | 550B / 55B active (MoE) | 262K (BF16) / 1M (NVFP4 Blackwell) | Open Weight (NVIDIA) |
| **MiniMax M3** | MiniMax | ~428B / ~23B active (MoE) | 1M | MiniMax Community |
| **MiniMax M2** | MiniMax | 230B / 10B active (MoE) | 1M | Modified MIT |
| **Amazon Ergo** | Amazon | 1.1T / 55B active (MoE) | 1M | Open weights; <a href="https://huggingface.co/Amazon-FMR/Ergo-mxfp8" rel="nofollow">🔗</a> |
| **MiniMax M2.1** | MiniMax | 229B / 10B active (MoE) | 1M | Apache 2.0 |
| **GLM-5.2** | Zhipu AI | 753B / 40B active (MoE) | 1M | MIT |
| **MiniMax M2.7** | MiniMax | ~400B+ (MoE) | 205K | MiniMax Community |
| **Kimi K2.6** | Moonshot AI | 1T / 32B active (MoE) | 262K | Modified MIT |
| **Kimi K3** | Moonshot AI | 2.8T / 104B active (MoE) | 1M | Kimi K3 License |
| **Hy3** | Tencent | 295B / 21B active (MoE) | 256K | Apache 2.0 |
| **Hy4 preview** | Tencent Hunyuan | 770B / 49B active (MoE) | 1M | Apache 2.0 |
| **DeepSeek-V4-Pro** | DeepSeek | 1.7T (MoE) | 1M | MIT |
| **Qwen3.8-27B** | Alibaba | 27B dense | 262K | Apache 2.0 |
| **Qwen3.8-2.4T-A95B** | Alibaba | 2.4T / 95B active (MoE) | 262K | Qwen3.8-Max License |
| **Muse Glimmer 30B** | Meta | 30B dense | 128K | Apache 2.0 |
| **Nemotron 3.5 Lightning** | NVIDIA | 30B / 3B active (MoE) | 1M | OpenMDW-1.1 |
| **GPT-OSS-20B** | OpenAI | 21B | 128K | Apache 2.0 |

#### Deployment Options

**Local Inference Tools:**
- **Ollama** - Easy local deployment
- **LM Studio** - User-friendly GUI
- **llama.cpp** - Efficient CPU inference
- **vLLM** - High-throughput serving
- **SGLang** - Structured generation

**Cloud Deployment:**
- **Hugging Face Inference** - Managed deployment
- **AWS SageMaker** - Full control
- **Google Cloud Vertex** - Integrated
- **RunPod** - GPU rental

**Open weights and open source:** downloading weights does not remove license obligations or compute costs. Check the exact checkpoint license, especially custom Kimi, GLM, and Mistral Ecosystem Open-Weight licenses (Mistral Large 4 weights published 2026-10-29 00:00 UTC ⭐ permit free self-hosting and internal commercial use, requiring a separate commercial agreement only for third-party MaaS redistribution). <a href="https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B" rel="nofollow">🔗</a>.

### Coding Models 💻

Specialized AI models optimized for software development tasks.

#### SWE-bench Verified Leaderboard

Historical selected results; row order reflects the previous snapshot and does not rank current model releases.

| Rank | Model | Company | SWE-bench Verified |
|------|-------|---------|-------------------|
| 🥇 #1 | **Claude Opus 5** | Anthropic | 96.0% |
| 🥈 #2 | **Claude Mythos 5.1** ⚠️ | Anthropic | - (no comparable published result established here) |
| 🥉 #3 | **Claude Fable 5.1** | Anthropic | - (no comparable published result established here) |
| #3a | **Claude Mythos 5** ⚠️ | Anthropic | 95.5% |
| #4 | **Claude Mythos Preview** | Anthropic | 93.9% |
| #5 | **Claude Sonnet 5** | Anthropic | 92.4% |
| #6 | **GPT-5.5 Pro** | OpenAI | 92.3% |
| #7 | **GPT-5.5** | OpenAI | 88.5% |
| #8 | **Claude Opus 4.8** | Anthropic | 88.6% |
| #9 | **Claude Opus 4.7** | Anthropic | 87.6% |
| #10 | **GPT-5.3-Codex** | OpenAI | - (no comparable published result established here) |
| #11 | **Ornith-1.0-397B** | DeepReinforce | 82.4% |
| #12 | **Claude Opus 4.5** | Anthropic | 80.9% |
| #13 | **Claude Opus 4.6** | Anthropic | 80.8% |
| #14 | **DeepSeek-V4-Pro (Max)** | DeepSeek | 80.6% |
| #14 | **Gemini 3.1 Pro** | Google | 80.6% |
| #15 | **MiniMax M3** | MiniMax | 80.5% |
| #15 | **Qwen3.7-Max** | Alibaba | 80.4% |
| #16 | **Kimi K2.6** | Moonshot AI | 80.2% |
| #17 | **MiniMax-M2.5** | MiniMax | 80.2% |
| #18 | **GPT-5.2** | OpenAI | 80.0% |
| #19 | **Claude Sonnet 4.6** | Anthropic | 79.6% |
| #20 | **DeepSeek-V4-Flash (Max)** *(retired)* | DeepSeek | 79.0% (score predates 2026-09-10 retirement; superseded by V4.1-Flash, not yet independently benchmarked) |
| #21 | **Qwen3.6 Plus** | Alibaba | 78.8% |
| #22 | **Kimi K2.7 Code** | Moonshot AI | 78.2% |
| #23 | **Gemini 3 Flash** | Google | 78.0% |
| #23 | **MiMo-V2-Pro** | Xiaomi | 78.0% |
| #25 | **GLM-5** | Zhipu AI | 77.8% |
| #26 | **Mistral Medium 3.5** | Mistral AI | 77.6% |
| #27 | **Claude Sonnet 4.5** | Anthropic | 77.2% |

**Reading scores:** SWE-bench Verified, SWE-bench Pro, DeepSWE, LiveCodeBench, and Terminal-Bench are different tests. Results require the named model snapshot, agent harness, tools, reasoning budget, and evaluation date. Missing comparable results are shown as `-`; a new version does not inherit its predecessor's score.

#### Commercial Coding Models

| Model | Developer | Pricing | Best For |
|-------|-----------|---------|----------|
| **GPT-5.3-Codex** | OpenAI | $1.75 / $14.00 per 1M | Agentic coding, 7+ hour autonomy |
| **Codestral** | Mistral AI | $0.30 / $0.90 | Real-time completion |
| **MAI-Code-1-Flash** | Microsoft | $0.75 / $4.50 per 1M | GitHub Copilot integration, fast everyday coding |
| **GLM-5-Code** | Zhipu AI | $1.20 / $5.00 per 1M | Code generation, refactoring |
| **GLM-5.4** | Zhipu AI | See Mistral Cloud rate card | Flagship coding and agentic model with image input; available on Mistral Cloud from 2026-12-02 00:00 UTC ⭐; <a href="https://mistral.ai/news/glm-5-4" rel="nofollow">🔗</a> |
| **Amazon Ergo** | Amazon | $1.00 / $3.00 per 1M on Bedrock | Long-running software engineering and agentic workflows; 1.1T MoE / 55B active, 1M context; <a href="https://aws.amazon.com/ergo" rel="nofollow">🔗</a> |
| **GPT-5.2** | OpenAI | $1.75 / $14.00 per 1M | General professional coding, reasoning, vision, and tool use; <a href="https://openai.com/index/introducing-gpt-5-2" rel="nofollow">🔗</a> |
| **GPT-5.4 mini** | OpenAI | $0.75 / $4.50 per 1M | Fast coding, tool use, and subagents; 54.4% SWE-bench Pro and 60.0% Terminal-Bench 2.0 at xhigh; <a href="https://openai.com/index/introducing-gpt-5-4-mini-and-nano/" rel="nofollow">🔗</a> |
| **GPT-5.4 nano** | OpenAI | $0.20 / $1.25 per 1M | Low-cost classification, extraction, ranking, and simpler coding subagents; 46.3% Terminal-Bench 2.0 at xhigh; <a href="https://openai.com/index/introducing-gpt-5-4-mini-and-nano/" rel="nofollow">🔗</a> |

**Reading scores:** SWE-bench Verified, SWE-bench Pro, DeepSWE, LiveCodeBench, and Terminal-Bench are different tests. Results require the named model snapshot, agent harness, tools, reasoning budget, and evaluation date. Missing comparable results are shown as `-`; a new version does not inherit its predecessor's score.

For general-purpose coding backends, evaluate Claude Fable 5.2, Gemini 4 Carbon, GPT-6.1 Sol, GPT-6.1 Terra, and Claude 5.5 from the <a href="#frontier-models-" rel="nofollow">Frontier Models catalog</a>, or Kimi K3.1 Pro, Mistral Large 4, and MiniMax M3.1 Flash from the <a href="#free-source-models-" rel="nofollow">Free-Source Models catalog</a>. Kimi Code serves K2.8 Preview through its coding product; the product model ID remains `kimi-for-coding`, with 1M context and low/high/max effort. This does not establish a separately priced general Kimi API model. <a href="https://www.kimi.com/code/docs/en/kimi-code/whats-new.html" rel="nofollow">🔗</a>.

#### Open-Source Coding Models

| Model | Developer | License | Hardware |
|-------|-----------|---------|----------|
| **North Mini Code** | Cohere | Apache 2.0; 30B total / 3B active | Check exact checkpoint and runtime requirements; <a href="https://cohere.com/blog" rel="nofollow">🔗</a> |
| **Kimi K2.7 Code** | Moonshot AI | Modified MIT | See checkpoint/runtime memory requirements; new users blocked and retirement planned for late December 2026; <a href="https://platform.moonshot.ai/docs/models" rel="nofollow">🔗</a> |
| **LongCat-2.0** | Meituan | MIT | See checkpoint/runtime memory requirements |
| **Ornith-1.0** | DeepReinforce | MIT | See checkpoint/runtime memory requirements |
| **Qwen3-Coder** | Alibaba | Apache 2.0 | See checkpoint/runtime memory requirements |
| **Qwen3-Coder-Next** | Alibaba | Apache 2.0 | See checkpoint/runtime memory requirements |
| **DeepSeek-Coder-V2** | DeepSeek | MIT | See checkpoint/runtime memory requirements |
| **Qwen3-Coder 7B** | Alibaba | Apache 2.0 | See checkpoint/runtime memory requirements |

A coding checkpoint and its CLI harness are separate products. Confirm that the weights exist in the publisher's repository, then test repository tasks through the intended harness; a CLI package alone is not an open model release.

### Reasoning Models 🧠

Models optimized for step-by-step reasoning, mathematical problem-solving, and complex logical inference.

#### AIME 2025 Leaderboard

| Rank | Model | AIME 2025 | ARC-AGI-2 | Notes |
|------|-------|-----------|-----------|-------|
| 🥇 #1 | **Step-3.5-Flash** | 97.3% | - | StepFun; best efficiency ratio |
| 🥈 #2 | **MAI-Thinking-1** | 97% | - | Microsoft's first in-house reasoning model; private preview |
| 🥉 #3 | **Kimi K2.6** | 96.4% | - | Strong multimodal reasoning |
| #4 | **Kimi K2.5 (Reasoning)** | 96.1% | - | Moonshot AI reasoning variant |
| #4 | **Kimi K2.5** | 96.1% | - | Open-weight reasoning |
| #6 | **GLM-4.7** | 95.7% | - | Zhipu AI open-weight |
| #7 | **Claude Sonnet 4.6** | ~95%–95.6% | 58.3% | Near-Opus performance |
| #8 | **MiMo-V2-Flash** | 94.1% | - | Xiaomi open-weight |
| #9 | **GLM-5** | 92.7% | - | Thinking mode |
| #9 | **o4-mini** | 92.7% | - | Efficient OpenAI reasoning |
| #11 | **Claude Sonnet 4.5** | 87% | - | - |
| #12 | **Exaone 4.0 32B** | 85.3% | - | LG AI Research |
| #13 | **Nemotron 3 Nano Omni 30B** | 82.1% | - | NVIDIA |
| #14 | **LFM2.5-8B-A1B** | 42.5% | - | LiquidAI |
| #15 | **MiniCPM5-1B** | 40.4% | - | OpenBMB |
| - | **GLM-5.2** | 99.2% (AIME 2026) | - | Zhipu AI open-weight; leads the separate AIME 2026 leaderboard, so it isn't ranked against the AIME 2025 rows above |

Frontier models released after mid-2026 (GPT-6 Astra, GPT-6.1 Sol/Terra, Claude Opus 5/5.5, Claude Fable 5.1/5.2, Gemini 4 Carbon, Gemini 3.1 Pro) haven't published AIME 2025 numbers in their official model cards, so they're left off this table rather than guessed.

This is a selection of previously reported results, not an exhaustive ranking. AIME 2025 and AIME 2026 are different test sets. Perfect scores on a saturated test do not establish superiority on research mathematics.

#### Reasoning Model Details

| Model | Type | Context | Pricing |
|-------|------|---------|---------|
| **Gemini Decision 1** | Multimodal Calibrated Decision / Rubric Evaluation | 1M | Input-token-only pricing (zero output tokens); released 2026-11-11 00:00 UTC ⭐; <a href="https://blog.google/technology/developers/gemini-decisions-api/" rel="nofollow">🔗</a> |
| **Qwen3-Max-Thinking** | Reasoning/Coding | 128K | $1.20 / $6.00 |
| **o3 / o1-Pro** | Reasoning | 128K | $2-150 / $8-600 |
| **DeepSeek-R1** | Reasoning | 128K | $0.50 / $2.15 |
| **GPT-Rosalind** | Life Sciences Reasoning | 128K | Pay-per-token (Research Preview) |

**Current effort controls and structured decisions:** GPT-6.1 Sol supports low, medium, high, xhigh, and max; GPT-6.1 Terra and GPT-6 Luna also support `none`. Claude Fable 5.2 and Claude 5.5 use adaptive thinking with the `effort` parameter. Gemini 4 Carbon supports thinking levels `low`, `medium`, and `high`. For calibrated zero-output-token scoring and routing, Google's `gemini-decision-1` (released 2026-11-11 00:00 UTC ⭐) and OpenAI's Decisions API (released 2026-10-22 00:00 UTC ⭐) return calibrated probabilities across binary, categorical, and rubric criteria. <a href="https://developers.openai.com/api/docs/models/gpt-6.1-terra" rel="nofollow">🔗</a> <a href="https://blog.google/technology/developers/gemini-decisions-api/" rel="nofollow">🔗</a>.

#### Use Cases

| Task | Evaluation approach |
|------|---------------------|
| Mathematical proof | Test complete proofs and independently check each step |
| Scientific analysis | Evaluate domain accuracy and verify cited evidence |
| Strategic planning | Test constraints, uncertainty handling, and plan revisions |
| Code debugging | Run the repository's real tests through the selected agent harness |

Evaluate current general-purpose models from the primary catalogs with the required reasoning effort and tool budget. Scores from one benchmark do not establish task-wide superiority.

### Multimodal Models 🎨

Models capable of processing and generating multiple types of content: text, images, audio, and video.

#### Leading Multimodal Models

| Model | Developer | Context | Key Features |
|-------|-----------|---------|--------------|
| **Gemini 4 Live / Live Translate** | Google | See Live API session limits | Audio and proactive video input, audio output, and live translation across 70+ languages; released 2026-12-02 00:00 UTC ⭐; <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate" rel="nofollow">🔗</a> |
| **NVIDIA Nemotron 3.5 Super VL 120B** | NVIDIA | Up to 1M | 120B total / 12B active MoE vision-language model (`Nemotron-3.5-Super-VL-120B-A12B`); `OpenMDW-1.1` open weights; released 2026-10 00:00 UTC; <a href="https://huggingface.co/nvidia" rel="nofollow">🔗</a> |
| **Gemini 3.8 Live / Live Extended Thinking** | Google | See Live API session limits | Audio/video/text input and audio/text output; Real-time Live API; GA 2026-09-15 00:00 UTC; <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> |
| **Meta Muse Glimmer 30B** | Meta | 128K | Open-weights (Apache 2.0) dense 30B multimodal agent model; interleaved text+image input via 1.8B perception encoder; runs on one consumer GPU; released 2026-08-10 |
| **Gemini Omni Flash** | Google | - | Native multimodal (text+image+audio+video input, video generation), any-to-any creation |
| **Nemotron 3 Nano Omni** | NVIDIA | 30B (3B active) | Vision, audio, language unified, 9x throughput |

#### Vision Capabilities

| Model | MMMU / MMMU-Pro | MathVista | DocVQA |
|-------|----------------|-----------|--------|
| **Gemini 4 Carbon** | ~89% (MMMU-Pro; DeepMind model card, 2026-11-10 00:00 UTC ⭐) | - | - |
| **GPT-6 Astra** | 87% (MMMU-Pro, max effort; #1 on Artificial Analysis 2026-09-09) | - | - |
| **GPT-5.4** | 81.2% (MMMU-Pro, no tools, xhigh; OpenAI) | - | - |
| **Gemini 3 Pro** | 81.0% (MMMU-Pro; DeepMind model card) | - | - |
| **Gemini 3.1 Pro** | 80.5% (MMMU-Pro; DeepMind model card, avg of Standard + Vision) | - | - |
| **Gemini 3 Flash** | 80% (MMMU-Pro) | - | - |
| **Claude Sonnet 4.5** | 77.8% (MMMU) | - | - |
| **Llama 4 Maverick** | 73.4% (MMMU) | - | - |

**Current API inputs:** GPT-6.1 Sol, GPT-6.1 Terra, GPT-6 Luna, Claude Fable 5.2, and Grok 4.7 support text/image input and text output; Gemini 4 Carbon, Kimi K3.1 Pro, and Qwen4-Max-Preview support native text, image, and video input (plus audio/PDF on Gemini 4 Carbon). DeepSeek V4.1 Flash supports images; the V4 Pro endpoint is text-only. Do not infer vision support across a family. <a href="https://developers.openai.com/api/docs/models/gpt-6.1-terra" rel="nofollow">🔗</a> <a href="https://deepmind.google/technologies/gemini/gemini-4-carbon-model-card/" rel="nofollow">🔗</a>.

#### Audio & Video

| Model/API | Speech input | Speech output | Video input | Notes |
|-----------|--------------|---------------|-------------|-------|
| Gemini 4 Carbon | Yes | No (text out) | Yes | Unified 1M context across text, image, audio, video, and PDF; GA 2026-11-10 00:00 UTC ⭐; <a href="https://deepmind.google/technologies/gemini/gemini-4-carbon-model-card/" rel="nofollow">🔗</a> |
| Gemini 3.8 Live family | Yes | Yes | Supported Live API path | Real-time sessions; <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> |
| Whisper large-v3 | Yes | No | No | Extract audio before transcription |
| GPT-6.1 Sol / Terra / GPT-6 Luna | No | No | No | Text/image input, text output; see model cards |

Lyria 3.5 generates full songs from text/image input with 44.1 kHz stereo output. It is music generation, not speech transcription. <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a>.

#### Image Generation

| Model | Developer | License | Best For | Link |
|-------|-----------|---------|----------|------|
| **MiniMax H3-Image** | MiniMax | Open Weight (MiniMax Community) / Hosted API | Native 4K generation and editing up to 20MP in 6 steps, 1-16 reference images, $1.50 / $3.80 per 1M tokens; released 2026-11-10 00:00 UTC ⭐ | <a href="https://www.minimax.io/news" rel="nofollow">🔗</a> |
| **GPT Image 2.6 (Flare / Sunburst)** | OpenAI | Proprietary | Faster generation and improved character/outfit consistency across edits (`gpt-image-2.6-flare`, `gpt-image-2.6-sunburst`); released 2026-11-04 00:00 UTC ⭐ | <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a> |
| **FLUX 3 Image** | Black Forest Labs | Hosted API; see terms | Text generation/editing, up to 10 reference images, resolution tiers to 4K; available 2026-10-05 00:00 UTC; pricing varies by resolution | <a href="https://vercel.com/changelog/flux-3-image-now-available-on-ai-gateway" rel="nofollow">🔗</a> |
| **Gemini Nano Banana 2.1** | Google | Proprietary | Image generation and conversational editing; GA 2026-10-06 00:00 UTC; model ID `gemini-nano-banana-2.1` | <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> |
| **Gemini 3.1 Flash-Lite Image** | Google | Proprietary | Gemini image model card updated 2026-06-30 00:00 UTC; image + text + audio understanding and generation; output images priced by resolution | <a href="https://deepmind.google/models/model-cards/gemini-3-1-flash-lite-image/" rel="nofollow">🔗</a> |
| **GPT Image 2** | OpenAI | Proprietary | ChatGPT Images 2.0; improved text rendering, multilingual support, advanced visual reasoning; released 2026-04-21; API pricing varies by quality/resolution | <a href="https://openai.com/index/introducing-chatgpt-images-2-0/" rel="nofollow">🔗</a> |
| **GPT Image 2.5 (Flare / Sunburst)** | OpenAI | Proprietary | ChatGPT Images 2.5; API model IDs `gpt-image-2.5-flare` and `gpt-image-2.5-sunburst`; improved photorealism, natural light and richer textures over GPT Image 2; output-token-based pricing (see OpenAI pricing page); released 2026-09-08 00:00 UTC | <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a> |
| **Grok Imagine Image 2.0** | xAI | Proprietary | GA 2026-08-07 as Quality Mode on grok.com/imagine and via API ($0.04/image); `grok-imagine-image-quality` alias retired 2026-11-02 00:00 UTC ⭐ and routed here; magic-wand region edits, segmentation, background removal, up to 5 reference images | <a href="https://x.ai/news/grok-imagine-image-2" rel="nofollow">🔗</a> |
| **MAI-Image-2.6** | Microsoft | Proprietary | Released 2026-08-10; #2 Arena text-to-image (+79 Elo over MAI-Image-2.5), improved text rendering, portraits, 3D; available in MAI Playground, Microsoft Foundry preview | <a href="https://microsoft.ai/news/mai-image-2-6-launches-at-no-2-on-arena-ahead-of-google-meta-and-xai/" rel="nofollow">🔗</a> |
| **Flux 2** | Black Forest Labs | Variant-specific: dev non-commercial; klein 4B Apache 2.0; hosted variants proprietary | Released Nov 2025; exceptional photorealism + natural language; FLUX.2 max/pro/flex/dev/klein variants; <a href="https://docs.bfl.ai/flux_2/flux2_overview" rel="nofollow">🔗</a> | - |
| **Flux.1** | Black Forest Labs | Apache 2.0 | High-fidelity art (original Flux family) | - |
| **Stable Diffusion 3.5** | Stability AI | Community License | Fine-tuning; MMDiT architecture, 2.5B params | - |
| **GLM-Image** | Zhipu AI (Z.ai) | API | Fast image generation | - |
| **CogView-4** | Zhipu AI (Z.ai) | API | Creative image generation | - |
| **Firefly AI Assistant** | Adobe | Public Beta (2026-04-27) | Creative agent, 60+ tools, Photoshop/Premiere integration | <a href="https://blog.adobe.com/en/publish/2026/04/27/firefly-ai-assistant-public-beta" rel="nofollow">🔗</a> |
| **Nano Banana 2 Lite** | Google | Proprietary | Fastest Gemini Image model; 4s generation; GA 2026-06-30; $0.034 per 1K images; rolling out to Gemini app, Search, NotebookLM, Photos, Stitch, Flow, Ads | <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-omni-flash-nano-banana-2-lite/" rel="nofollow">🔗</a> |

Gemini 2.5 Flash Image shut down on 2026-10-02 00:00 UTC. xAI retired `grok-imagine-image-quality` on 2026-11-02 00:00 UTC ⭐ (requests route to `grok-imagine-image-2.0`). <a href="https://ai.google.dev/gemini-api/docs/pricing" rel="nofollow">🔗</a> <a href="https://docs.x.ai/developers/release-notes" rel="nofollow">🔗</a>.

### Hardware Requirements 🖥️

Comprehensive hardware specifications for self-hosting AI models.

#### Quick Reference by Model Size

The estimates below are **weight payloads only**, calculated as total parameters × bits per parameter. They exclude quantization metadata, KV cache, activations, runtime buffers, and replication. MoE active parameters describe compute, not the full weight storage requirement.

| Total parameters | Ideal 4-bit payload (decimal GB) | Deployment implication |
|------------------|---------------------------------|------------------------|
| 8B | ~4 GB | Leave additional memory for context and runtime |
| 14B | ~7 GB | Quantized files can be larger than this estimate |
| 32B | ~16 GB | Measure peak memory at the intended context |
| 70B | ~35 GB | Offloading trades speed for available memory |
| 120B | ~60 GB | Multi-GPU or high-memory deployments may be needed |
| 552B | ~276 GB | Large MoE requires storage for all experts |
| 2.8T | ~1,400 GB | Datacenter-scale weight storage, before runtime overhead |

Runtime guidance: <a href="https://docs.vllm.ai/en/latest/" rel="nofollow">vLLM</a> <a href="https://github.com/ggml-org/llama.cpp" rel="nofollow">llama.cpp</a>.

#### By Hardware Tier

| Hardware tier | Starting point | What to measure |
|---------------|----------------|-----------------|
| CPU or integrated GPU | Small quantized models with modest context | RAM bandwidth, token latency, and available memory |
| 24-32 GB GPU | 7B-32B quantized models, depending on format/context | Weight files plus KV cache and runtime overhead |
| 48-80 GB GPU | Larger quantized models or longer context | Concurrency and measured peak memory |
| Multiple GPUs | Models exceeding one GPU's memory | Interconnect bandwidth, sharding support, expert placement |
| Large MoE cluster | Hundreds of billions to trillions of total parameters | Total expert weights, serving throughput, and cost |

These are planning ranges, not fit guarantees. Use the runtime's model-specific deployment instructions and benchmark the actual checkpoint; hardware street prices and cloud capacity vary.

#### Quantization Explained

| Level | Bits | Size vs FP16 | Quality | Use Case |
|-------|------|--------------|---------|----------|
| **FP16/BF16** | 16 | 100% | Best | Training |
| **Q8_0** | 8 | ~50% | Excellent | High-quality inference |
| **Q4_K_M** | 4 | ~25% | Good | Recommended for deployment |
| **Q3_K_M** | 3 | ~19% | Fair | Limited resources |

---

### Comprehensive Benchmark Reference 📈

Detailed benchmark scores across all major evaluations. Scores are percentages (%) unless noted. Arena Elo scores are integers. `-` = not publicly reported. Rechecked during the 2026-12-03 07:05 UTC ⭐ audit.

#### Full Benchmark Table

| Model | GPQA Diamond | MMLU-Pro | Arena Elo (Text) | HLE | SWE-bench Verified | SWE-bench Pro | LiveCodeBench | AIME 2025 | ARC-AGI-2 | MMMU-Pro | IFEval | FrontierMath |
|-------|-------------|----------|------------------|-----|--------------------|--------------|--------------|-----------|-----------|---------|---------|----|
| **Claude Fable 5.2** | 93.9% | - | - | 74.2% tools | - | 93.0% | - | - | - | - | - | - |
| **Claude Mythos 5.2** ⚠️ | 93.9% | - | - | 74.2% tools | - | 93.0% | - | - | - | - | - | - |
| **Gemini 4 Carbon** | - | - | - | - | - | - | - | - | - | ~89% | - | - |
| **GPT-6.1 Terra** | - | - | - | - | - | - | - | - | - | - | - | - |
| **Kimi K3.1 Pro** | - | - | - | - | - | - | - | - | - | - | - | - |
| **MiniMax M3.1 Flash** | - | - | - | - | - | - | - | - | - | - | - | - |
| **Claude Opus 4.6** | 91.3% | - | 1500 | 40.0–53.0% | 80.8% | - | - | 99.8% | 68.8% | - | - | - |
| **Claude Opus 4.8** | 93.6% | - | - | - | 88.6% | 69.2% | - | - | - | - | - | - |
| **Claude Opus 5** | - | - | - | 56.3% no tools / 64.7% tools | 96.0% | - | - | - | 90.4% | - | - | - |
| **Claude Mythos Preview** | 94.5% | - | - | - | 93.9% | - | - | - | - | - | - | - |
| **GPT-5.5** | 93.6% | - | 1495 | 42.1–55.0% | 88.5% | - | - | 99.9% | 71.2% | - | - | 52% |
| **GPT-5.5 Instant** | 91.0% | - | - | - | 88.7% | - | - | - | - | - | - | - |
| **NVIDIA Nemotron 3 Ultra** | - | - | - | - | - | - | - | - | - | - | - | - |
| **Ornith-1.0-397B** | - | - | - | - | 82.4% | - | - | - | - | - | - | - |
| **GPT-5.5 Pro** | 95.1% | 96% | 1520 | 48.5–62.0% | 92.3% | - | - | 100% | 78.5% | - | 97% | 58% |
| **Claude Sonnet 4.6** | 89.9% | - | ~1438 | 33.2–49.0% | 79.6% | - | - | ~95% | 58.3% | - | - | - |
| **Claude Sonnet 5** | - | - | - | 43.2% no tools / 57.4% tools | 92.4% | 63.2% | - | - | - | - | - | - |
| **Claude Sonnet 4.5** | 83.4% | 88.0% | - | - | 77.2% | - | - | 87–100% | - | - | - | - |
| **Claude Fable 5** | 94.5% | - | - | - | 95.0% | 80.3% | - | - | - | - | - | - |
| **Claude Fable 5.1** | - | - | - | - | - | - | - | - | - | - | - | - |
| **Claude Mythos 5** | ~94.1% | - | - | - | 95.5% | - | - | - | - | - | - | - |
| **Claude Mythos 5.1** | - | - | - | - | - | - | - | - | - | - | - | - |
| **Mistral Small 4** | ~71.2% | - | - | - | - | - | - | - | - | - | - | - |
| **Mistral Medium 3.5** | - | - | - | - | 77.6% | - | - | 86.3% | - | - | - | - |
| **GPT-5.4** | 92.0% | 94% | 1484 | 36.6–41.6% | ~80% | 57.7% | 84–88% | 88% | 73.3% | 81.2% | - | 50% (Pro) |
| **GPT-5.4 mini** | 87.5% | - | - | - | - | 54.4% | - | - | - | - | - | - |
| **GPT-5.3-Codex** | 91.5% | - | - | - | - | 56.8% | 85% | - | - | - | - | - |
| **GPT-5.2** | 92.4% | - | 1479 | 35.2% | 80.0% | 55.6% | - | 100% | 52.9% | - | 95.6% | ~40.3% |
| **Gemini 3.1 Pro** | 94.3% | 92% | 1494 | 44.4–51.4% | 80.6% | 54.2–72% | 71% | 100% | 77.1% | 80.5% | 95% | - |
| **DeepSeek-V4-Pro (Max)** | 90.1% | - | - | - | 80.6% | 55.4% | - | - | - | - | - | - |
| **Gemini 3.5 Flash** | ~90.4% | - | - | - | 55.1% | - | - | 72.1% | 83.6% | 84.2% | 40.2% | - |
| **Gemini 3.7 Flash** | - | - | - | 53.6% (HLE-Verified) | - | - | - | - | - | - | - | - |
| **Gemini 3.8 Flash** | - | - | - | - | - | - | - | - | - | - | - | - |
| **Gemini 3 Pro** | 91.9–93.8% | 83% | 1486 | 37.5% | 76.2% | 43.3% | 49% | 98–100% | 31.1–45.1% | 81% | 88% | 38% |
| **Gemini 3 Flash** | 90.4% | 72% | 1474 | 33.7% | 78.0% | 44% | - | - | - | 80% | 85% | - |
| **Gemini 3 Deep Think** | ~97% | 81% | - | 48.4% | ~58% | 63% | 58% | - | 84.6% | - | - | - |
| **DeepSeek-V3.2** | 87.1% | 85.0% | - | 25.1% | 67.8% | - | - | 89.3% | - | - | - | - |
| **DeepSeek-V4-Flash (Max)** ⚠️ | 88.1% | - | - | - | 79.0% | 52.6% | - | - | - | - | - | - |
| **DeepSeek-R1** | 71.5% | 84.0% | - | 8.5% | 49.2% | - | 63.5% | 70.0% | - | - | - | - |
| **Qwen3.5-Max** | 89.3% | - | - | - | 76.4% | - | - | 91.3% | - | 79% | - | - |
| **Qwen3.7-Max** | 92.4% | - | - | 41.4% | 80.4% | - | - | - | - | - | - | - |
| **Qwen3.8-Max** | 92.6% | - | - | - | - | 67.7% | - | - | - | - | - | - |
| **Qwen3.6 Plus** | 90.4% | - | - | - | 78.8% | - | - | - | - | - | - | - |
| **Qwen3-Max-Thinking** | 86.1% | - | - | 26.2% | - | - | - | - | - | - | - | - |
| **GLM-5** | 82.0% | - | ~1451 | 10.4% | 77.8% | - | - | 92.7% | - | - | - | - |
| **MiMo-V2-Pro** | 87.0% | - | - | - | 78.0% | - | - | - | - | - | - | - |
| **GLM-5.1** | - | - | - | - | ~80.4% (est.) | - | - | - | - | - | - | - |
| **Kimi K2.6** | 90.5% | 87.1% | - | 31.5–50.2% | 80.2% | - | 85.0% | 96.4% | - | 78.5% | - | - |
| **Kimi K3** | 93.5% | - | - | - | - | - | - | - | - | - | - | - |
| **Meta Muse Spark 1.1** | - | - | - | - | 61.5% | - | - | - | - | - | - | - |
| **GLM-5.2** | ~91.2% | - | - | - | - | 62.1% | - | 99.2% | - | - | - | - |
| **MiniMax M3** | ~92.9% | - | - | - | - | - | - | - | - | - | - | - |
| **MiniMax-M2.5** | 85.2% | - | - | - | 80.2% | 55.4% | - | 86.3% | - | - | - | - |
| **Step-3.5-Flash** | 83.1% | - | - | - | 74.4% | - | 86.4% | 97.3% | - | - | - | - |
| **Grok 4** | ~91.5% | 91.5% | ~1493 | 50.7% | - | - | - | 100% | - | - | - | - |
| **Grok 4.20** | - | - | - | - | - | - | - | - | - | - | - | - |
| **Grok 4.3** | - | - | - | - | - | - | - | - | - | - | - | - |
| **Grok-4.5** | - | - | - | - | - | - | - | - | - | - | - | - |
| **Llama 4 Maverick** | 69.8% | 80.5% | - | - | - | - | 43.4% | - | - | - | - | - |
| **Llama 4 Scout** | 57.2% | 74.3% | - | - | - | - | 32.8% | - | - | - | - | - |
| **GPT-6 Astra** | 96.0% | - | - | - | - (not published) | - | - | - | - | - | - | 97.6% |
| **DeepSeek-V4.1-Flash** | 90.9% | 74.1% | - | - | - | - | - | - | - | - | - | - |
| **Meta Muse Spark 1.3** | - | - | - | - | - | - | - | - | - | - | - | - |
| **Sakana Fugu Ultra v2.0** | - | - | - | - | - | - | - | - | - | - | - | - |
| **Sakana Fugu Max v1.0** | - | - | - | - | - | - | - | - | - | - | - | - |

**Reading scores:** SWE-bench Verified, SWE-bench Pro, DeepSWE, LiveCodeBench, and Terminal-Bench are different tests. Results require the named model snapshot, agent harness, tools, reasoning budget, and evaluation date. Missing comparable results are shown as `-`; a new version does not inherit its predecessor's score.

**SWE-bench Pro V2** was released on 2026-09-22 00:00 UTC with a revised public split and network-locked evaluation. It must not be compared as if it were the original Pro dataset. On Terminal-Bench 4.0 and newer suites, Kimi K3.1 Pro reports 65.7% Terminal-Bench 4.0, Gemini 4 Carbon reports 65.2% Terminal-Bench 4.0 and 61.2% FrontierSWE 2, GPT-6.1 Terra reports 50.3% Terminal-Bench 4.0, Claude Fable 5.2 reports 89.3% OSWorld 2.1 and 49.1% FrontierCode 2.0, and MiniMax M3.1 Flash reports 73.7% DeepSWE v1.1. Check the exact harness and cost/turn cap in the current benchmark publisher's table. <a href="https://labs.scale.com/leaderboard/swe_bench_pro_public_v2?tab=full" rel="nofollow">🔗</a>.

#### FrontierMath Scores

<a href="https://epoch.ai/frontiermath/tiers-1-4/about" rel="nofollow">FrontierMath</a> is a benchmark of 350 original, exceptionally challenging mathematics problems created by expert mathematicians (Epoch AI). Problems span number theory, analysis, algebraic geometry, and category theory. Tier 4 problems can take research mathematicians multiple days. FrontierMath v2 (released 2026-06-12) corrected 123 Tier 1-3 problems and 12 Tier 4 problems; the dataset now totals 338 problems (295 in Tiers 1-3, 43 in Tier 4).

| Model | Tiers 1–3 | Tier 4 | Source |
|-------|-----------|--------|--------|
| **GPT-6 Astra** | - | 97.6% (Tier 4 v2) | <a href="https://x.com/EpochAIResearch/status/2098103831502708864" rel="nofollow">Epoch AI</a> |
| **GPT-5.6 Sol** | - | 83.0% (Tier 4 v2) | <a href="https://epoch.ai/benchmarks/frontiermath-tier-4-v2" rel="nofollow">Epoch AI</a> |
| **GPT-5.4 Pro** | 50% | ~36–38% | <a href="https://epoch.ai/benchmarks/frontiermath-tier-4" rel="nofollow">Epoch AI</a> |
| **GPT-5.2 Pro** | ~40.3% | 31% | <a href="https://epochai.substack.com/p/new-record-on-frontiermath-tier-4" rel="nofollow">Epoch AI</a> |
| **Gemini 3 Pro** | 38% | 19% | <a href="https://epoch.ai/benchmarks/frontiermath-tier-4" rel="nofollow">Epoch AI</a> |
| **GPT-5.1 Thinking** | ~25% | - | <a href="https://llm-stats.com/benchmarks/frontiermath" rel="nofollow">llm-stats</a> |

Report tier and dataset version with every result. Tier 4 v2, original Tier 4, and aggregate FrontierMath scores are not interchangeable; a saturated tier provides limited separation between models.

#### Notes on Limited Availability Models

**Claude Mythos 5.2** (released 2026-11-09 00:00 UTC ⭐, $8.00 / $40.00) is the same underlying model as Claude Fable 5.2 with dual-use safeguards retuned for vetted cybersecurity, life-sciences, and national-security partners in Anthropic's CVP, LSVP, and Project Glasswing programs. It is not available for self-serve purchase. <a href="https://www.anthropic.com/news/claude-fable-5-2-and-claude-mythos-5-2" rel="nofollow">🔗</a>

**GPT-6-Cyber** (released 2026-11-05 00:00 UTC ⭐) is OpenAI's specialized frontier vulnerability-discovery and defensive security model (`gpt-6-cyber`), restricted to vetted organizations in the Daybreak partner program and excluded from standard API keys. <a href="https://developers.openai.com/api/docs/changelog" rel="nofollow">🔗</a>

**Claude Mythos Preview** is not publicly available and is only accessible through Project Glasswing, an invitation-only partner program for cybersecurity applications. Benchmarks for this model are not publicly disclosed as of May 2026.

**GPT-5.6 Cyber** (released 2026-08-10 00:00 UTC, $12.50 / $75.00) is not generally available: OpenAI restricts access to vetted partner organizations in its Daybreak Red program for cybersecurity applications. It is not accessible via standard API keys, and no public benchmark scores have been disclosed.

**Claude Mythos 5.1** (released 2026-09-01 00:00 UTC) is the same underlying model as Fable 5.1, with safeguards retuned for vetted cybersecurity, life-sciences, and Project Glasswing, CVP, and LSVP partners. It is not available for self-serve purchase.

**Gemini 3.8 Flash Cyber** (released 2026-09-02 00:00 UTC) is Google’s frontier-level cybersecurity model, available only to trusted defenders through the **Fairwind Program**. Public benchmark scores have not been disclosed.

**Gemini 4 Argon:** restricted Fairwind access, not a general public API entry. **GPT-6-Cyber**, **Gemini 3.8 Flash Cyber**, **Claude Mythos 5.2**, and **Claude Mythos 5.1** likewise remain restricted and are excluded from public primary catalogs. **Mistral Large 4** released open weights (`Mistral-Large-4-1T-A52B`) on 2026-10-29 00:00 UTC ⭐ and is now listed in the Free-Source Models catalog. <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/" rel="nofollow">🔗</a> <a href="https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B" rel="nofollow">🔗</a>.

#### Benchmark Glossary

| Benchmark | Description | Source |
|-----------|-------------|--------|
| **GPQA Diamond** | Graduate-level science questions (PhD difficulty) | Rein et al.; <a href="https://arxiv.org/abs/2311.12022" rel="nofollow">🔗</a> |
| **MMLU-Pro** | Extended multi-task language understanding (harder than MMLU) | TIGER-Lab |
| **Arena Elo** | Crowdsourced human preference ranking | <a href="https://lmarena.ai/leaderboard" rel="nofollow">lmarena.ai</a> |
| **HLE** | Humanity's Last Exam; expert-level questions | <a href="https://lastexam.ai" rel="nofollow">Scale AI</a> |
| **SWE-bench Verified** | Real GitHub issue resolution (human-verified subset) | <a href="https://www.swebench.com" rel="nofollow">SWE-bench</a> |
| **SWE-bench Pro** | Separate long-horizon software-engineering benchmark | Scale AI; <a href="https://scale.com/blog/swe-bench-pro" rel="nofollow">🔗</a> |
| **LiveCodeBench** | Live competitive programming problems (not in training data) | <a href="https://livecodebench.github.io" rel="nofollow">LiveCodeBench</a> |
| **AIME 2025** | American Invitational Mathematics Examination | MAA |
| **ARC-AGI-2** | Abstract reasoning challenge (fluid intelligence) | <a href="https://arcprize.org" rel="nofollow">ARC Prize</a> |
| **MMMU / MMMU-Pro** | Multi-discipline multimodal understanding | <a href="https://mmmu-benchmark.github.io" rel="nofollow">MMMU</a> |
| **IFEval** | Instruction-following evaluation | Google Research |
| **FrontierMath** | Expert-level research mathematics (Epoch AI) | <a href="https://epoch.ai/frontiermath/tiers-1-4/about" rel="nofollow">Epoch AI</a> |

Arena preference, coding execution tests, and science question accuracy measure different outcomes. A composite rank requires an explicit weighting scheme and the same evaluation period.

## Development Tools 🛠️

AI-powered tools for software development, from IDEs and CLI tools to API providers and IDE extensions.

### IDEs 💻

Integrated Development Environments with built-in AI capabilities.

#### Agentic IDEs

| IDE | Platform | Version | Release Date | Pricing | Key Features | GitHub |
|-----|----------|---------|---------------|---------|--------------|--------|
| **Kimi Code Desktop** | Windows, macOS (Intel/Apple silicon) | Public desktop release | 2026-09-17 00:00 UTC | Kimi Code membership | Goal mode, planning, browser tools, approval modes; <a href="https://www.kimi.com/code/docs/en/kimi-code/whats-new.html" rel="nofollow">🔗</a> | - |
| **Firebase Studio** | Web | - | - | Free (3 workspaces, up to 30 with Google Developer Program) | Cloud-based, Gemini, MCP | <a href="https://github.com/firebase-studio" rel="nofollow">🔗</a> |
| **<a href="https://lingma.aliyun.com/download" rel="nofollow">Lingma IDE (通义灵码)</a>** | Windows, macOS | - | - | Free (download) | Built-in agent, MCP tool use, terminal command execution | ❌ |
| **Tonkotsu** | Windows, macOS | - | - | Free (during early access) | Team of agents, workflow | <a href="https://github.com/tonkotsu-ai" rel="nofollow">🔗</a> |
| **Codex app** | Windows | - | 2026-03-04 00:00 UTC | Included with Codex plans | Multiple agents, isolated worktrees, reviewable diffs, CLI and IDE interop | <a href="https://github.com/openai/codex" rel="nofollow">🔗</a> |
| **Visual Studio** | Windows, macOS | 18.9.1 | 2026-08-18 00:00 UTC | Free / $250/yr | August 2026 update: adjustable Copilot thinking effort (Low/Medium/High), Git agent code review with inline comments, org-level custom agents, model pinning and cost management | ❌ |
| **IntelliJ IDEA** | Windows, macOS, Linux | 2025.3.2 | 2026-01 | Free / $149/yr | Java 24 support, Kotlin K2 mode, performance and memory improvements | ❌ |
| **IBM Bob** | Cross-platform; self-hosted Red Hat OpenShift | GA | 2026-10-01 00:00 UTC | Trial / paid plans | Self-hosted deployment, background processes, updated MCP client and admin controls | <a href="https://bob.ibm.com/blog/" rel="nofollow">🔗</a> |
| **Superset** | Windows, macOS, Linux | - | 2026-05-22 00:00 UTC | Free (OSS, YC P26) | Agentic IDE for running coding agents in parallel, git worktree management, remote workspaces, task tracking | <a href="https://github.com/superset-sh/superset" rel="nofollow">🔗</a> |
| **Creor** | Windows, macOS, Linux | - | 2026 | Free / Paid | AI-native IDE with specialized agents (Build, Plan, Explore), agent auto-routing, MCP support | <a href="https://creor.ai/" rel="nofollow">🔗</a> |
| **Sinew** | Windows, macOS, Linux | - | 2026-05-13 00:00 UTC | Free (MIT) | Desktop AI coding harness, Tauri 2, multi-provider, agent swarm (2-8 agents), MCP, skills | <a href="https://github.com/Paseru/sinew" rel="nofollow">🔗</a> |
| **JAT** | Windows, macOS, Linux | - | 2026-04-14 00:00 UTC | Free (MIT) | Self-contained agentic IDE, 20+ parallel agents, task management, unified environment | <a href="https://medevel.com/jat-app/" rel="nofollow">🔗</a> |
| **Qoder 1.0** | Windows, macOS, Linux | 1.0 | 2026-06-16 00:00 UTC | Free / API | Alibaba Cloud Autonomous Development Desktop; Quest window for agent command; editor + agent parallel workspaces; Qoder Security (2026-07-21); Qoder Mobile on Android/iOS/HarmonyOS (2026-07-25) | <a href="https://www.alibabacloud.com/blog/introducing-qoder-1-0-from-ai-ide-to-autonomous-development-desktop_603260" rel="nofollow">🔗</a> |
| **PolyAI ADK** | PolyAI | GA (April 22, 2026) | 2026-04-22 | Enterprise CX | AI-native dev, Cursor/Claude Code integration | <a href="https://www.prnewswire.com/news-releases/polyai-launches-agent-development-kit-to-bring-ai-native-development-to-enterprise-cx-302749465.html" rel="nofollow">🔗</a> |

#### Native AI Editors

| Editor | Platform | Version | Release Date | Pricing | Key Features | GitHub |
|--------|----------|---------|---------------|---------|--------------|--------|
| **Zed** | macOS, Windows, Linux | 1.27.0 | 2026-11-04 00:00 UTC ⭐ | Free editor; AI plans/BYOK | Built-in project dependency viewer, workspace agent rules, git cherry-pick/merge/rebase UI, updated Claude Fable 5.2 and GPT-6.1 Terra support; <a href="https://zed.dev/releases/stable" rel="nofollow">🔗</a> | <a href="https://github.com/zed-industries/zed" rel="nofollow">🔗</a> |
| **Dyad** | Windows, macOS, Linux | - | - | Free (OSS) | Local generation, BYO keys | <a href="https://github.com/dyad-sh/dyad" rel="nofollow">🔗</a> |
| **Memex** | macOS, Windows | - | - | Freemium (Free + $10/mo) | Agentic, browser↔desktop | <a href="https://github.com/memextech" rel="nofollow">🔗</a> |

#### VS Code Forks

| IDE | Platform | Version | Release Date | Pricing | Autonomous | MCP | GitHub |
|----------|---------|---------|---------------|---------|------------|-----|--------|
| **Cursor** | Windows, macOS, Linux | Nov 2026 | 2026-11-05 00:00 UTC ⭐ | Hobby Free / Pro $20 / Pro+ $60 / Ultra $200 monthly; Voice Chat with Agents (2026-11-05 00:00 UTC ⭐), Live Apps interactive widgets (2026-11-04 00:00 UTC ⭐), Agent SDK and Claude Code Harness in Cursor (2026-10-20 00:00 UTC ⭐); <a href="https://cursor.com/changelog" rel="nofollow">🔗</a> | ✅ | ✅ | - |
| **Devin Desktop (formerly Windsurf)** | Windows, macOS, Linux | 3.12.43 | 2026-11-09 00:00 UTC ⭐ | Free / Pro $20/mo / Max $200/mo / Teams from $40 flex seat or $80 full user per month; v3.12.43 (2026-11-09 00:00 UTC ⭐) adds Claude Fable 5.2, Gemini 4 Carbon, GPT-6.1 Terra, improved Agent Command Center and Spaces; <a href="https://devin.ai/desktop" rel="nofollow">🔗</a> | ✅ | ✅ | ❌ |
| **Trae** | macOS, Windows | - | - | Free | ❌ | ❌ | <a href="https://github.com/Trae-AI/TRAE" rel="nofollow">🔗</a> |
| **PearAI** | Windows, macOS, Linux | - | - | Free (OSS) | ✅ | ❌ | <a href="https://github.com/trypear/pearai-app" rel="nofollow">🔗</a> |
| **Void** | Windows, macOS, Linux | - | - | Free (OSS) | ✅ | ✅ | <a href="https://github.com/voideditor/void" rel="nofollow">🔗</a> |
| **Kiro** | Windows, macOS, Linux | 1.6.32 | 2026-12-02 00:00 UTC ⭐ | Free and paid plans; reviewer preview, MCP install-link hardening, Claude Fable 5.2, GPT-6.1 Terra, Kimi K3.1 Pro, `/btw` side-question command, custom steering workflows; <a href="https://kiro.dev/changelog/" rel="nofollow">🔗</a> | ✅ | ✅ | <a href="https://github.com/kirodotdev/Kiro" rel="nofollow">🔗</a> |
| **VS Code Agents** | Windows, macOS, Linux | Insiders | 2026-04-21 00:00 UTC | Free | ✅ | ✅ | <a href="https://code.visualstudio.com/updates/v1_115#_visual-studio-code-agents-preview" rel="nofollow">🔗</a> |

> **Cursor vs. Devin Desktop Pricing (August 2026):** Cursor Pro is $20/month, Pro+ is $60/month, and Ultra is $200/month. Devin Desktop Pro is $20/month and Max is $200/month, with Teams offering $40 flex seats or $80 full users per month. Cursor's current differentiator is broader cloud-agent and customization surface, while Devin Desktop's (formerly Windsurf) post-March 2026 quota plans simplify spend predictability. For a full alternatives analysis, see <a href="#cursor-alternatives--better-value-" rel="nofollow">Cursor Alternatives & Better Value ↓</a>.

#### Cursor Alternatives & Better Value 🎯

Compare the same task workload and billing basis. A free client can still incur model charges; subscriptions can have quotas or overage charges. A model's SWE-bench score is not an editor score.

| Option | Cost basis | When to evaluate it | Source |
|--------|------------|---------------------|--------|
| Cursor | Monthly subscription and usage allowance | Integrated editor, cloud agents, local Remote Control | <a href="https://cursor.com/pricing" rel="nofollow">🔗</a> |
| Claude Code | Eligible Claude subscription or metered API | Terminal workflows and Claude tooling | <a href="https://claude.com/pricing" rel="nofollow">🔗</a> |
| GitHub Copilot | Pro $10 / Pro+ $39 monthly, included AI Credits | Existing IDE integration and organization policies | <a href="https://github.com/features/copilot/plans" rel="nofollow">🔗</a> |
| Cline / Continue | Free client; BYOK or local compute | Control over model provider and local deployment | <a href="https://github.com/cline/cline" rel="nofollow">🔗</a> <a href="https://github.com/continuedev/continue" rel="nofollow">🔗</a> |
| Aider / OpenCode | Free client; model usage charged separately | Terminal and repository workflows | <a href="https://aider.chat/" rel="nofollow">🔗</a> <a href="https://opencode.ai/" rel="nofollow">🔗</a> |
| Void | Free editor; model API or local compute | Open editor with provider choice | <a href="https://voideditor.com/" rel="nofollow">🔗</a> |

Copilot's bundled credits are included in the subscription price, not an extra subscription fee. No fixed monthly BYOK cost or universal value ranking is assumed.

#### Web-Based IDEs

| IDE | Platform | Version | Release Date | Pricing | Self-Hostable | Best For | GitHub |
|----------|----------|---------|---------------|---------|---------------|----------|--------|
| **Replit 3** | Web | - | - | Free Starter, Core **$20/mo**, Pro $100/mo | ❌ | Learning/Prototyping; Cloud hosting price cuts effective 2026-08-01 | ❌ |
| **Bolt.new** | Web | - | - | Free, Pro $20-25/mo, Teams **$30/user/mo** | ❌ | Quick apps | ❌ |
| **Bolt.diy** | Self-hosted | - | - | Free (MIT), bring your own API | ✅ | Self-hosted | <a href="https://github.com/stackblitz-labs/bolt.diy" rel="nofollow">🔗</a> |
| **Lovable** | Web | - | - | Free (5 credits/day), Pro $25/mo, Business $50/mo | ❌ | UI/Full-stack | ❌ |
| **v0** | Web | - | - | Free ($5 credits/mo), Premium $20/mo, Teams $30/user | ❌ | React components; v0 Platform API GA 2026-08 for headless app building | ❌ |
| **Gitpod** | Web | - | - | Free + Paid | ❌ | Cloud dev environments | ❌ |
| **Rork** | Web | - | - | Free & Paid (credits) | ❌ | Mobile apps (iOS/Android) | ❌ |
| **Google Stitch** | Web | - | 2026-03 | Free (Google account, 550 gen/mo) | ❌ | UI design, Figma/React export | ❌ |
| **Google Antigravity 2.0** | Windows, macOS, Linux (CLI), Web (IDE) | 2.0 | 2026-05-19 00:00 UTC | Google AI Pro $19.99/mo / Ultra $99.99/mo (5×) or $200/mo (20×) | ❌ | Agent-first platform: desktop app + CLI (`agy`) + SDK + Managed Agents API; multi-agent orchestration, parallel tasks, voice control | <a href="https://blog.google/innovation-and-ai/technology/developers-tools/google-io-2026-developer-highlights/" rel="nofollow">🔗</a> |
| **Jules** | Web | - | 2025-05-20 00:00 UTC | Free beta, higher limits on Google AI Pro / Ultra | ❌ | Async repo agent, reviewable diffs, GitHub integration | ❌ |

Treat free editor access, generation credits, deployment hosting, and workspace quotas as separate allowances. Export/self-host support does not imply that the hosted product itself is self-hostable.

### CLI Tools 🖥️

Command-line AI tools for autonomous coding and terminal enhancement.

#### Autonomous Coding Agents

| Tool | Platform | Pricing | Key Features | GitHub |
|------|----------|---------|--------------|--------|
| **OpenCode** | Windows, macOS, Linux | Free client; BYOK/hosted model usage | v2.2.7 (2026-11-10 00:00 UTC ⭐); OpenCode Desktop beta, Effect-based concurrency architecture, native Git panel with inline diff reviews, GPT-6.1 Terra and Claude Fable 5.2 support | <a href="https://github.com/anomalyco/opencode/releases" rel="nofollow">🔗</a> |
| **Aider** | Windows, macOS, Linux | Free | Gold standard, Architect mode, thinking tokens | <a href="https://github.com/Aider-AI/aider" rel="nofollow">🔗</a> |
| **Claude Code** | macOS, Linux, Windows | Free client; subscription/API costs depend on provider | v2.1.311 (2026-11 00:00 UTC ⭐); Claude Fable 5.2 default model, `/fable-5-2-migration` command, TaskOutput tool deprecation, Bedrock IAM auth fixes; <a href="https://github.com/anthropics/claude-code/releases" rel="nofollow">🔗</a> | <a href="https://github.com/anthropics/claude-code" rel="nofollow">🔗</a> |
| **Codex CLI** | Windows, macOS, Linux | Free client; subscription/API costs depend on provider | v0.167.1 (2026-11-10 00:00 UTC ⭐); GPT-6.1 Terra support, multi-provider/local LLM config via `model_providers`, improved sandbox and worktree management; <a href="https://developers.openai.com/codex/changelog" rel="nofollow">🔗</a> | <a href="https://github.com/openai/codex" rel="nofollow">🔗</a> |
| **Junie CLI** | Windows, macOS, Linux | Free (BYOK) | LLM-agnostic, JetBrains IDE integration (ACP), GA 2026-06-17, agentic debugging, PR review, local model support (LiteLLM/LMStudio/Ollama) | <a href="https://www.jetbrains.com/junie" rel="nofollow">🔗</a> |
| **Goose** | Windows, macOS, Linux | Free client; subscription/API costs depend on provider | v1.58.0 (2026-11-09 00:00 UTC ⭐); Built-in code execution and dynamic tool discovery, custom slash commands, subagent delegation, Gemini 4 Carbon and Claude Fable 5.2 support; <a href="https://github.com/aaif-goose/goose/releases" rel="nofollow">🔗</a> | <a href="https://github.com/block/goose" rel="nofollow">🔗</a> |
| **Grok Build** | Windows, macOS, Linux | $300/mo (SuperGrok/X Premium Plus) | v1.0.77 (2026-11-05 00:00 UTC ⭐); Plan mode, Arena mode, remote agent sessions, multi-file editing, WebSocket streaming | ❌ |
| **GPT-Pilot** | Windows, macOS, Linux | Free | Full dev team simulation | <a href="https://github.com/Pythagora-io/gpt-pilot" rel="nofollow">🔗</a> |
| **OpenHands** | Windows, macOS, Linux | Free client; subscription/API costs depend on provider | v1.26.0 OSS / Enterprise v0.90.1 (2026-11 00:00 UTC ⭐); V1 Sandbox Service, Conversation Forking, Parallel Tool Execution, OpenTelemetry tracing, Claude Fable 5.2 and GPT-6.1 Terra support; <a href="https://github.com/OpenHands/OpenHands/releases" rel="nofollow">🔗</a> | <a href="https://github.com/All-Hands-AI/OpenHands" rel="nofollow">🔗</a> |
| **Kilo for GitHub** | GitHub (Cloud) | Free (Kilo credits) | @kilocode-bot coding agent in GitHub issues/PRs; Cloud Agent backend; reads full thread context; released 2026-06-18 | <a href="https://blog.kilo.ai/p/introducing-kilo-for-github" rel="nofollow">🔗</a> |
| **Hermes Agent v0.17.0** | Windows, macOS, Linux | Free (OSS) | Major desktop app update; live subagent watch-windows; VS Code theme support; 199K GitHub stars; released 2026-06-19 | <a href="https://github.com/NousResearch/hermes-agent" rel="nofollow">🔗</a> |
| **Kimi Code CLI** | Windows, macOS, Linux | Free client; subscription/API costs depend on provider | v2.1.0 (2026-09-23 00:00 UTC); Experimental full-screen terminal UI; startup and workspace-boundary improvements; <a href="https://www.kimi.com/code/docs/en/kimi-code/whats-new.html" rel="nofollow">🔗</a> | <a href="https://github.com/MoonshotAI/kimi-code" rel="nofollow">🔗</a> |
| **MiMo Code** | Windows, macOS, Linux | Free (MIT) | Xiaomi open-source terminal coding agent; 62% SWE-bench Pro; integrated with Claude Code, OpenClaw, Hermes; released 2026-06-11 | <a href="https://github.com/XiaomiMiMo/MiMo-Code" rel="nofollow">🔗</a> |
| **Muse Code (beta)** | macOS, Linux | $1.25 / $4.25 per 1M (Muse Spark 1.3); Contributor tier $0.10 / $0.20 | Meta terminal coding agent powered by Muse Spark 1.3; persistent async background subagents; append-only event log for crash-safe replay; bundled /plan, /grill, /goal skills; released 2026-08-05; updated to Spark 1.3 2026-09-02 | <a href="https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2" rel="nofollow">🔗</a> |
| **Crush** | Windows, macOS, Linux | Free client; subscription/API costs depend on provider | v0.100.0 (2026-11 00:00 UTC ⭐); Subagent creation tools, Docker Compose sandbox, Anthropic Bedrock provider, Tailscale mode; <a href="https://github.com/charmbracelet/crush/releases" rel="nofollow">🔗</a> | <a href="https://github.com/charmbracelet/crush" rel="nofollow">🔗</a> |
| **Vibe** (Mistral) | Windows, macOS, Linux | Free (Le Chat) / API | Agentic coding + work agent, multi-model Mistral harness, VS Code extension, Code Mode web surface, parallel sessions | <a href="https://mistral.ai/news/vibe-agent/" rel="nofollow">🔗</a> |
| **Google Agents CLI** | Windows, macOS, Linux | Free | Unified ADLC for Google Cloud Agent Platform; scaffold/run/evaluate/deploy agents; released 2026-04-22 | <a href="https://developers.googleblog.com/agents-cli-in-agent-platform-create-to-production-in-one-cli/" rel="nofollow">🔗</a> |
| **Peri** | Windows, macOS, Linux | Free (Apache-2.0) | Rust terminal coding agent; Claude Code compatible; multi-LLM; MCP & ACP support; 95%+ prompt cache; released 2026-03-20 | <a href="https://github.com/KonghaYao/peri" rel="nofollow">🔗</a> |
| **AI Dev Kit** | Cross-platform | Free (OSS) | 59 skills, 33 agents, TDD, security audit, CI/CD | <a href="https://github.com/noah-sheldon/ai-dev-kit" rel="nofollow">🔗</a> |

#### Assisted CLI Tools

| Tool | Developer | Pricing | Best For | GitHub |
|------|-----------|---------|----------|--------|
| **SERA CLI** | Linux, macOS | Free client; verify endpoint entitlement | Repository agent CLI; distinct from SERA training/data-generation repository | <a href="https://github.com/allenai/sera-cli" rel="nofollow">🔗</a> |
| **Gemini CLI** ⚠️ | Google | Free (now shut down) | Google ecosystem & Gemini models in-terminal; **stopped serving requests June 18, 2026** for AI Pro/Ultra/free users; migrate to Antigravity CLI | <a href="https://github.com/google-gemini/gemini-cli" rel="nofollow">🔗</a> |
| **Antigravity CLI (`agy`)** | Google | Free (~20 req/day) / Pro/Ultra higher limits | Agentic coding, multi-agent orchestration, Go-based replacement for Gemini CLI; v2.9.1 (2026-08-20) Remote Control to drive local agent sessions from any browser; GEMINI_API_KEY auth without sign-in; `--output-format` text/json/stream-json in print mode | <a href="https://antigravity.google/changelog" rel="nofollow">🔗</a> |
| **Google Colab CLI** | Google | Free (Colab account) | Run Python on remote Colab GPUs/TPUs from local terminal; AI agent compatible; released 2026-06-06 | <a href="https://github.com/googlecolab/colab-cli" rel="nofollow">🔗</a> |

| **Cursor CLI** | Cursor | Free tier | Terminal + IDE bridge | <a href="https://github.com/getcursor/cursor" rel="nofollow">🔗</a> |
| **Qwen Code** | Alibaba | Free | Qwen optimization; v0.21.11 (2026-08-13): phone session takeover via Local Control QR, Agent Plugins v1; Qwen Code Desktop v0.1.0 (2026-08-06) with macOS/Windows/Linux installers | <a href="https://github.com/QwenLM/qwen-code" rel="nofollow">🔗</a> |
| **Qodo CLI** | Qodo | Free tier | Testing, review & agent workflows | <a href="https://github.com/qodo-ai/command" rel="nofollow">🔗</a> |

> **⚠️ Anthropic June 15 Billing Split:** As of 2026-06-15, Anthropic moved Claude Agent SDK, `claude -p`, and Claude Code GitHub Actions to separate metered credits billed at full API rates. Pro subscribers get $20/mo credit; Max 20x gets $200/mo. Interactive Claude Code and Claude.ai remain on standard subscription. Fable 5 was included on Pro/Max/Team/Enterprise subscription plans at no extra cost through June 22; after that date, usage credits are required.

> **Gemini CLI (deprecation & security notes):** As of **June 18, 2026**, Gemini CLI and the Gemini Code Assist IDE extensions have **stopped serving requests** for Google AI Pro, Ultra, and free Gemini Code Assist for individuals, per Google's official announcement. Google ecosystem users should migrate agentic workflows to <a href="https://blog.google/innovation-and-ai/technology/developers-tools/google-io-2026-developer-highlights/" rel="nofollow">Antigravity CLI (`agy`)</a>. Enterprise Code Assist Standard/Enterprise licensees retain access. Current CLI generations add offline search, bundled ripgrep, optional color-accessible themes, interactive shell tool invocation, and an <a href="https://github.com/google/A2A" rel="nofollow">A2A</a>-style agent registry surface in the tool (latest OSS stable **v0.55.1**, 2026-08-11; see <a href="https://geminicli.com/docs/changelogs/" rel="nofollow">Gemini CLI changelogs</a>). Treat upgrades through **v0.39.1+** as mandatory maintenance: public advisories described a critical remote-code path affecting earlier builds (widely reported as CVSS 10.0); confirm your installed build against the release notes for your package channel. Source: <a href="https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/" rel="nofollow">Google Developers Blog</a>

For shell tasks, distinguish explanation-only clients from agents that execute commands. Kiro CLI 3.0.0 (2026-11 00:00 UTC ⭐) completes the CLI 3.0 migration and adds Claude Fable 5.2, GPT-6.1 Terra, Kimi K3.1 Pro, and `/btw` side-question support; features and billing remain separate from the Kiro IDE. <a href="https://kiro.dev/changelog/" rel="nofollow">🔗</a>.

#### CLI Tools by Programming Language

AI coding CLI tools categorized by their primary language support. All tools below accept plain English prompts.

| Tool | Primary Languages | Multi-Language | Local LLM | Cloud API | Pricing | GitHub |
|------|------------------|:--------------:|:---------:|:---------:|---------|--------|
| **Aider** | Python, JS, TS, Go, Rust, Ruby, Java, C/C++ | ✅ (100+ langs) | ✅ (Ollama, LM Studio) | ✅ | Free (OSS) | <a href="https://github.com/Aider-AI/aider" rel="nofollow">🔗</a> |
| **Claude Code** | All (polyglot) | ✅ | ❌ | Claude API ($3–$15/M) | Free tool / API cost | ❌ |
| **Codex CLI** | Python, JS, TS, Bash | ✅ | ❌ | OpenAI API | Free OSS / API cost | <a href="https://github.com/openai/codex" rel="nofollow">🔗</a> |
| **OpenHands** | Python, JS, TS, Go, Rust, Java | ✅ | ✅ | ✅ | Free (OSS) | <a href="https://github.com/All-Hands-AI/OpenHands" rel="nofollow">🔗</a> |
| **Goose** (Block) | Polyglot (25+ providers) | ✅ | ✅ (Ollama, LM Studio) | ✅ | Free (OSS) | <a href="https://github.com/block/goose" rel="nofollow">🔗</a> |
| **Continue** | Polyglot (VS Code, JetBrains) | ✅ | ✅ (Ollama, LM Studio) | ✅ | Free (OSS) | <a href="https://github.com/continuedev/continue" rel="nofollow">🔗</a> |
| **Qwen Code** | Python, JS, TS, Go, Java | ✅ | ✅ (Qwen models) | ✅ | Free (OSS) | <a href="https://github.com/QwenLM/qwen-code" rel="nofollow">🔗</a> |
| **Devstral CLI** | Python, JS, TS, Go, Rust | ✅ | ✅ | Mistral API | Free OSS model / API cost | ❌ |
| **OpenCode** | Polyglot | ✅ | ✅ | ✅ | Free (OSS) | <a href="https://github.com/anomalyco/opencode" rel="nofollow">🔗</a> |
| **Mentat** | Python, JS, TS, Go | ✅ | ❌ | OpenAI API | Free (OSS) | <a href="https://github.com/AbanteAI/mentat" rel="nofollow">🔗</a> |
| **Amp** (Sourcegraph) | All | ✅ | ❌ | ✅ | Free / Enterprise | ❌ |

Language support usually comes from the selected model, language server, compiler, and test tools. Choose a maintained CLI with the required toolchain; avoid treating a client as inherently Python-only or assuming every model supports tool execution.

#### CLI for Programming Languages & Multiple Use

Purpose-built CLI tools for coding across specific languages or polyglot multi-stack workflows.

| Tool | Language Focus | Platform | Pricing | Key Features | GitHub |
|------|---------------|----------|---------|--------------|--------|
| **Aider** | Polyglot (Python, JS, TS, Go, Rust, any) | All | Free (BYOK) | Git-native multi-file edits, Architect mode, repo maps, thinking tokens | <a href="https://github.com/Aider-AI/aider" rel="nofollow">🔗</a> |
| **Claude Code** | Polyglot | All | Free + API | Computer use, sub-agents, CLAUDE.md skills, Claude Fable 5.2 default (2026-11-09 00:00 UTC ⭐), multi-session | <a href="https://github.com/anthropics/claude-code" rel="nofollow">🔗</a> |
| **Codex CLI** | Python, JS, TS | All | Free (OpenAI account) | Sandbox execution, approval modes, OpenAI models | <a href="https://github.com/openai/codex" rel="nofollow">🔗</a> |
| **OpenHands** | Python, JS, TS, Go, Rust | All | Free (OSS) | Full SDLC agent, MCP, local LLM via Ollama | <a href="https://github.com/All-Hands-AI/OpenHands" rel="nofollow">🔗</a> |
| **Goose** | Polyglot | All | Free (Apache-2.0) | 25+ providers, MCP, extensible extensions, desktop app | <a href="https://github.com/block/goose" rel="nofollow">🔗</a> |
| **Continue** | Polyglot | All | Free (OSS) | VS Code + JetBrains, custom models via Ollama/LM Studio | <a href="https://github.com/continuedev/continue" rel="nofollow">🔗</a> |
| **Qwen Code** | Python, JS, TS, Go | All | Free | Optimized for Qwen3-Coder 480B, Apache 2.0 | ❌ |
| **Mentat** | Polyglot | All | Free | Multi-file coordination, context-aware diffs | <a href="https://github.com/AbanteAI/mentat" rel="nofollow">🔗</a> |
| **AI Dev Kit** | Polyglot | All | Free | 59 skills, 33 agents, TDD, security audit, CI/CD pipeline | <a href="https://github.com/noah-sheldon/ai-dev-kit" rel="nofollow">🔗</a> |
| **Devstral CLI** | Python, JS, TS, Go | All | Free (Mistral free tier) | Mistral's open coding model, OpenRouter free access | ❌ |
| **Junie CLI** | Polyglot | All | Free (BYOK) | LLM-agnostic, JetBrains IDE integration, MCP | <a href="https://www.jetbrains.com/junie" rel="nofollow">🔗</a> |
| **SERA** | Python, JS, TS | Linux, macOS | Free (Apache 2.0) | Open-source coding agent, 200K synthetic trajectories | <a href="https://github.com/allenai/SERA" rel="nofollow">🔗</a> |

Language support usually comes from the selected model, language server, compiler, and test tools. Choose a maintained CLI with the required toolchain; avoid treating a client as inherently Python-only or assuming every model supports tool execution.

#### Terminal Enhancers

| Tool | Platform | Pricing | Key Features | GitHub |
|------|----------|---------|--------------|--------|
| **Warp Terminal** | macOS, Linux, Windows | Free | AI Agents, workflow sharing, Warp Drive automation; Warp Factories Early Access + built-in Factory MCP server (2026-08-19); native oh-my-pi CLI agent integration (2026-07-23) | <a href="https://github.com/warpdotdev/Warp" rel="nofollow">🔗</a> |
| **Microsoft Intelligent Terminal** | Windows | Free (MIT) | AI agent pane (Agent Client Protocol), automatic error detection, GitHub Copilot CLI default, Windows Terminal fork; released 2026-06-02 | <a href="https://github.com/microsoft/terminal" rel="nofollow">🔗</a> |
| **Starship** | Cross-platform | Free (OSS) | Fast cross-shell prompt; rich plugins & AI-adjacent ecosystem | <a href="https://github.com/starship/starship" rel="nofollow">🔗</a> |
| **Fig** | macOS, Linux | Free | Autocomplete, AI suggestions | ❌ |

Language support usually comes from the selected model, language server, compiler, and test tools. Choose a maintained CLI with the required toolchain; avoid treating a client as inherently Python-only or assuming every model supports tool execution.

### IDE Add-ons 🧩

Extensions and plugins that add AI capabilities to existing IDEs.

#### Universal (Cross-Platform)

| Add-on | Platform | Pricing | Context | Best For | GitHub |
|--------|----------|---------|---------|----------|--------|
| **GitHub Copilot** | VS Code, JetBrains, Vim | Usage-based AI Credits since June 1, 2026 | Large | General coding; Claude Fable 5.2, Gemini 4 Carbon, and GPT-6.1 Terra rollouts; Oct 19, 2026 model retirements completed; Claude Opus 4.8, Opus 5, and GPT-5.6 Terra scheduled for retirement 2026-11-16 00:00 UTC ⭐ | <a href="https://github.blog/changelog/label/copilot/" rel="nofollow">🔗</a> |
| **Supermaven** | VS Code, JetBrains, Neovim | Free / $10/mo | 1M | Large codebases | ❌ |
| **Codeium** | VS Code, JetBrains, Vim | Free / $15/mo / $60/mo | Medium | Free alternative | ❌ |
| **Continue** | VS Code, JetBrains | Free (OSS) | Custom | Self-hosted | <a href="https://github.com/continuedev/continue" rel="nofollow">🔗</a> |
| **Cody** | VS Code, JetBrains, Web | Free (discontinued) / Enterprise Starter $19/mo / Enterprise $59/mo | Enterprise | Code search | <a href="https://github.com/sourcegraph/cody-vs" rel="nofollow">🔗</a> |
| **Tabnine** | VS Code, JetBrains, VS, Eclipse | Free / $39/mo | Local | Privacy | ❌ |
| **Tabby** | VS Code, JetBrains, Vim, Neovim | Free (OSS) | Self-hosted | Self-hosted code completion | <a href="https://github.com/TabbyML/tabby" rel="nofollow">🔗</a> |

**Compatibility check:** extension capabilities, model availability, workspace permissions, and organization policies vary by editor. Copilot completed its October 19, 2026 model retirements and scheduled the retirement of Claude Opus 4.8, Claude Opus 5, and GPT-5.6 Terra for 2026-11-16 00:00 UTC ⭐. <a href="https://github.blog/changelog/label/copilot/" rel="nofollow">🔗</a>.

#### VS Code Specific

| Add-on | Pricing | Autonomous | MCP | Best For | GitHub |
|--------|---------|------------|-----|----------|--------|
| **Codex** | Free (with ChatGPT Plus $20/mo or Pro $100/$200/mo) | ✅ | ✅ | OpenAI's official coding agent | <a href="https://github.com/openai/codex" rel="nofollow">🔗</a> |
| **Cline** | Free | ✅ | ✅ | Full agent; v4.1.26 (2026-11 00:00 UTC ⭐) adds Cline Cloud Sessions across IDE/CLI/web, Claude Sonnet 5.5 default, and Claude Fable 5.2 / GPT-6.1 Terra support | <a href="https://github.com/cline/cline" rel="nofollow">🔗</a> |
| **RooCode** ⚠️ | Free (OSS; Cloud shut down) | ⚠️ | ❌ | Complex tasks; Roo Code Cloud shut down 2026-08-31 (OSS VS Code extension remains available on GitHub) | <a href="https://github.com/RooCodeInc/Roo-Code" rel="nofollow">🔗</a> |
| **ReSharper for VS Code** | Included with JetBrains subscription | ❌ | ❌ | C# code analysis + refactoring inside VS Code/Cursor; released 2026-03-05 | ❌ |
| **Keploy** | OSS/Enterprise | ❌ | ❌ | Testing | ❌ |
| **Microsoft Foundry Toolkit for VS Code** | Free (Azure account) | ✅ | ✅ | End-to-end Hosted Agent lifecycle; GA 2026-04-16; consolidated AI Toolkit + Foundry extension; LangGraph samples; released 2026-06-02 | <a href="https://github.com/microsoft/vscode-ai-toolkit" rel="nofollow">🔗</a> |
| **VS Code ACP Client** | Free (MIT) | ✅ | ✅ | Agent Client Protocol client; connects 11+ AI agents (Claude Code, Codex, Cursor, etc.) to VS Code; released 2026-06-10 | <a href="https://marketplace.visualstudio.com/items?itemName=formulahendry.acp-client" rel="nofollow">🔗</a> |
| **Prompt Foundry** | Free | ❌ | ✅ | VS Code/Cursor extension; modular prompt blocks with Liquid syntax; MCP server for context updates; released 2026-06-18 | <a href="https://github.com/simondevries/prompt-foundry" rel="nofollow">🔗</a> |
| **GrackerAI** | Free | ❌ | ❌ | Validates llms.txt, robots.txt, AI visibility signals in VS Code; released 2026-06-16 | ❌ |
| **A11yResolver** | Free (beta) | ❌ | ❌ | VS Code extension for accessibility remediation; AI agent flags WCAG issues; released 2026-06-18 | ❌ |

> **Claude Tag** (Anthropic, June 2026): Not an IDE extension but worth noting here. Claude Tag brings an always-on AI teammate to Slack. Each channel gets an isolated Claude identity with persistent memory. Available on Team and Enterprise plans. Source: <a href="https://www.anthropic.com/news/introducing-claude-tag" rel="nofollow">🔗</a>

**Compatibility check:** extension capabilities, model availability, workspace permissions, and organization policies vary by editor. Copilot completed its October 19, 2026 model retirements and scheduled the retirement of Claude Opus 4.8, Claude Opus 5, and GPT-5.6 Terra for 2026-11-16 00:00 UTC ⭐. <a href="https://github.blog/changelog/label/copilot/" rel="nofollow">🔗</a>.

#### JetBrains Specific

| Add-on | Pricing | Claude Agent | Junie (GA) | Best For |
|--------|---------|--------------|------------|----------|
| **JetBrains AI Assistant** | $10/mo (Pro), $249/yr (Ultimate) | ✅ | ✅ | Deep IDE integration; Junie GA 2026-06-17 |
| **JetBrains Claude Agent** | Included in subscription | ✅ | - | Native agent |
| **JetBrains Junie** | Included in subscription | - | ✅ | GA 2026-06-17; ACP-based IDE integration; agentic debugging; BYOK; local model support; IntelliJ/WebStorm/PyCharm/GoLand/CLion |

> **JetBrains Marketplace Security (June 2026):** 15 malicious AI plugins removed from JetBrains Marketplace; 7 publisher accounts terminated; remote kill-switch triggered. If you installed any affected plugins before June 17, 2026, revoke exposed API keys immediately.

**Compatibility check:** extension capabilities, model availability, workspace permissions, and organization policies vary by editor. Copilot completed its October 19, 2026 model retirements and scheduled the retirement of Claude Opus 4.8, Claude Opus 5, and GPT-5.6 Terra for 2026-11-16 00:00 UTC ⭐. <a href="https://github.blog/changelog/label/copilot/" rel="nofollow">🔗</a>.

### API Providers 🔌

Services for accessing AI models via API. This pass prioritizes the cheapest verified public text APIs and the free or trial access that is explicitly documented by each provider.

#### Model Labs (Direct)

| Provider | Cheapest verified public text model | Direct price | Free or trial access | Notes | Source |
|----------|--------------------------------------|--------------|----------------------|-------|--------|
| **Google Gemini** | Gemini 3.5 Flash-Lite | $0.30 / $2.50 | Eligible free-tier usage, model-specific limits | Gemini 4 Neon/Hydrogen added in November; Gemini API now supports file slicing and tool retrieval for large files and tool libraries; Gemini 2.5 Pro/Flash deprecation took effect 2026-12-01 | <a href="https://ai.google.dev/gemini-api/docs/pricing" rel="nofollow">🔗</a> <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> |
| **DeepSeek** | DeepSeek-V4.1-Flash | $0.15 input / $0.60 output (off-peak); $0.30 / $1.20 (peak) | No standing free tier listed on pricing page | Updated `DeepSeek-V4.1-Flash-1017` checkpoint released 2026-10-17 00:00 UTC ⭐; off-peak is 50% of peak (peak 01:00-04:00 and 06:00-10:00 UTC Mon-Fri); cache-hit input $0.003 / $0.006 | <a href="https://api-docs.deepseek.com/quick_start/pricing" rel="nofollow">🔗</a> |
| **Mistral AI** | Mistral Small 4 | $0.15 input / $0.60 output | Free mode enabled by default, no credit card required | Mistral Large 4 open weights released 2026-10-29 00:00 UTC ⭐ ($0.68/$2.04 hosted API sale); Voxtral 3 speech/TTS released 2026-10-20 00:00 UTC ⭐ | <a href="https://docs.mistral.ai/models/model-cards/mistral-small-4-0-26-03" rel="nofollow">🔗</a>, <a href="https://docs.mistral.ai/getting-started/quickstarts/studio/activate-and-generate-api-key" rel="nofollow">🔗</a> |
| **Cohere** | Command R | $0.15 input / $0.60 output | Trial API keys are free but limited; Command A+ is free until rate limits are reached | Rerank 5 Pro ($0.05/1M) and Fast ($0.02/1M) released 2026-10-21 00:00 UTC ⭐ | <a href="https://docs.cohere.com/docs/command-r" rel="nofollow">🔗</a>, <a href="https://docs.cohere.com/docs/how-does-cohere-pricing-work" rel="nofollow">🔗</a>, <a href="https://docs.cohere.com/docs/command-a-plus" rel="nofollow">🔗</a> |
| **OpenAI** | GPT-6 Luna | $0.10 / $0.50 | One free test request; not a standing free tier | GPT-6.1 Terra ($1.00/$5.00, 95% cache discount) released 2026-10-26 00:00 UTC ⭐; standard text rates; long-prompt surcharge above 272K | <a href="https://developers.openai.com/api/docs/models/gpt-6-luna" rel="nofollow">🔗</a> |
| **Anthropic** | Claude Haiku 5.5 | $0.10 / $0.50 (<=100K); $0.50 / $2.50 (>100K) | Introductory credits, not a standing free tier | Claude Fable 5.2 ($8.00/$40.00, 20% price cut vs 5.1) released 2026-11-09 00:00 UTC ⭐; Haiku 5.5 threshold includes cached prompt tokens | <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a> |
| **xAI** | Grok 4.3 | $1.25 input / $0.20 cached / $2.50 output (under 200K tokens) | No public free tier listed on pricing page | Grok 4.7 is the current flagship: $2.00 / $6.00 under 200K tokens, 500K context; Grok Voice 3.0 ($0.08/min) released 2026-10-14 00:00 UTC ⭐ | <a href="https://docs.x.ai/developers/models" rel="nofollow">🔗</a> |
| **Meta** | Meta Muse Ember | $0.10 / $0.50 (<=200K); $0.30 / $1.50 (>200K) | Meta Model API globally available | Muse Ember released 2026-11-09 00:00 UTC ⭐ (1M context, 512K max output); Muse Wonder ($4.00/$20.00) released 2026-10; Muse Spark 1.3 ($1.25/$4.25) and Muse Voice Transcribe ($0.18/audio hour) also available | <a href="https://research.meta.ai/" rel="nofollow">🔗</a> |
| **Inception Labs** | Mercury 2.5 Preview | $0.04 input / $0.15 output | OpenRouter preview, OpenAI-compatible endpoint | Diffusion reasoning LLM; 260K context; ~1,107 tok/s; reasoning, tool use, structured output; released 2026-08-31 00:00 UTC | <a href="https://openrouter.ai/inception/mercury-2.5-preview" rel="nofollow">🔗</a> |

Prices are provider-specific standard text rates, not a search across every regional or promotional offer. Inference specialists such as Groq are classified below; hosted catalogs can expose a lab's model without becoming its publisher.

#### Unified APIs & Aggregators

| Provider | Models | Key Features | Source |
|----------|--------|--------------|--------|
| **OpenRouter** | 500+ (80+ providers) | Unified API, crypto/fiat, model rankings, fallback routing, Speech & Transcription APIs, Model Fusion, dedicated Image API, team Analytics + Analytics API; **agreed to be acquired by Stripe** announced 2026-08-19 (~$7.5B); recent additions include Gemini 4 Carbon, Claude Fable 5.2, GPT-6.1 Terra, Kimi K3.1 Pro, and Meta Muse Ember (2026-11 00:00 UTC ⭐), plus Quantization and MCP State of AI studies | <a href="https://openrouter.ai/models" rel="nofollow">🔗</a> |
| **Hugging Face** | Thousands | Serverless inference, free tier; NVIDIA acquisition announced 2026-09-03 (platform to remain open) | <a href="https://blogs.nvidia.com/blog/nvidia-to-acquire-hugging-face/" rel="nofollow">🔗</a> |
| **Cloudflare AI Gateway** | 40+ providers | Unified AI control plane with Workers AI (2026-08-07): same AI binding/REST API for hosted and third-party models; Identity-Aware Gateway with per-user/team spend limits and User Insights (2026-08-05); caching, logging, billing controls | <a href="https://developers.cloudflare.com/ai-gateway/" rel="nofollow">🔗</a> |

Catalog counts and token volumes are dynamic. Check the live model list for the exact slug, provider route, context, and supported parameters; an aggregator listing does not guarantee identical behavior across backends. <a href="https://openrouter.ai/models" rel="nofollow">🔗</a> <a href="https://huggingface.co/docs/inference-providers/index" rel="nofollow">🔗</a>.

#### Model Router Services 🔀

Services that aggregate multiple models through a unified API, often with load balancing, caching, and cost optimization features.

| Provider | Models | Pricing | Key Features |
|----------|--------|---------|--------------|
| **Vercel AI Gateway** | Live catalog | $5 monthly free allowance for eligible models; provider list pricing | Added Gemini 4 Carbon, Claude Fable 5.2, GPT-6.1 Terra, Kimi K3.1 Pro, and Meta Muse Ember in Oct-Nov 2026 ⭐; <a href="https://vercel.com/changelog" rel="nofollow">🔗</a> |
| **Infron** | 100+ | Up to 35% off direct pricing | Enterprise-grade unified API; provisioned throughput plan; broad model selection; released 2026-06-10 |
| **Aethir Mesh** | 10+ open-source | Pay-per-use | Decentralized GPU infrastructure; single API for open-source models (DeepSeek V4, Kimi K2.6, GLM-5.1, etc.); released 2026-06-12 |
| **Anyscale** | 100+ | $0.20-$2.00/1M | OpenAI-compatible, HIPAA/SOC 2/EU data residency, enterprise contracts |
| **OctoAI** | 20+ | $0.25-$2.00/1M | High-performance inference |
| **Predibase** | 12+ | $0.30-$2.50/1M | Fine-tuning + multi-LoRA serving |
| **RunPod Serverless** | 10+ | $0.20-$2.00/1M | GPU serverless, flexible pricing |

#### Budget Model Aggregators

| Provider | Models | Pricing | Best For |
|----------|--------|---------|----------|
| **DeepInfra** | 50+ | Free tier + $0.10-1.00/1M | Free tier, diverse models |
| **Novita AI** | 200+ | Free to start + from $0.02/$0.05/1M (Llama 3.1 8B) | Cheapest serverless open-source inference (Llama, Qwen, DeepSeek, GLM) |
| **Scale AI** | 25+ | Custom pricing | Enterprise, managed services |
| **AssemblyAI** | 15+ | Free tier + pay-per-use | Speech + text models |

Compare the model-specific input, output, caching, and request charges in the live catalog. A starting price for one small model is not the price of every model; trials are not permanent free production access.

#### GPU Clouds

GPU rental is billed by instance time or usage, not by LLM tokens. Quotes depend on GPU memory, region, tenancy, availability, interconnect, and minimum billing duration.

| Provider | Deployment type | Pricing basis | Official pricing |
|----------|-----------------|---------------|------------------|
| RunPod | Pods and serverless | GPU time; community/secure capacity differs | <a href="https://www.runpod.io/pricing" rel="nofollow">🔗</a> |
| Lambda | On-demand and clusters | Instance-hour; GPU count and topology matter | <a href="https://lambda.ai/service/gpu-cloud" rel="nofollow">🔗</a> |
| Vast.ai | Marketplace | Host-set offer and storage/network charges | <a href="https://vast.ai/pricing" rel="nofollow">🔗</a> |
| Modal | Serverless GPU | Active compute plus memory and storage | <a href="https://modal.com/pricing" rel="nofollow">🔗</a> |
| DigitalOcean | GPU Droplets | Hourly/monthly instance pricing | <a href="https://www.digitalocean.com/pricing/gpu-droplets" rel="nofollow">🔗</a> |
| CoreWeave | GPU cloud | Configuration and contract-specific quote | <a href="https://www.coreweave.com/pricing" rel="nofollow">🔗</a> |
| Replicate | Managed model execution | Hardware seconds or model-specific output unit | <a href="https://replicate.com/pricing" rel="nofollow">🔗</a> |
| **Lambda Labs** | Cloud GPU | Historical listing (as of 2026-09-13), A100/H100/H200/B200 per GPU-hour: $1.99–$2.79 / $3.29–$3.99 / $4.09–$4.29 / $6.69–$6.99; Reliable on-demand, academic discounts, 1-Click Clusters; B200 SXM6 $6.69/hr (8x), $6.79/hr (4x), $6.89/hr (2x), $6.99/hr (1x) | — |
| **Vultr** | Global Cloud | Historical listing (as of 2026-09-13), A100/H100/H200/B200 per GPU-hour: $1.29–$2.80 / $1.99–$2.99 / — / —; Hourly GPU instances, global regions | — |
| **Hyperbolic** | Decentralized | Historical listing (as of 2026-09-13), A100/H100/H200/B200 per GPU-hour: ~$1.50 / ~$3.50 / ~$3.99 / ~$5.99; Crypto/Fiat payments | — |
| **Cerebrium** | Serverless GPU | Historical listing (as of 2026-09-13), A100/H100/H200/B200 per GPU-hour: ~$2.10 / ~$3.40 / ~$4.54 / ~$6.25; Python-native ML inference & fine-tuning | — |
| **Modal Labs** | Serverless GPU | Historical listing (as of 2026-09-13), A100/H100/H200/B200 per GPU-hour: ~$2.50–$3.40 / ~$3.95 / ~$4.54 / ~$6.25; Fine-tuning with LoRA, distributed training; per-second billing; production 3.75x base | — |
| **Databricks Mosaic AI** | Integrated ML Platform | Historical listing (as of 2026-09-13), A100/H100/H200/B200 per GPU-hour: — / — / — / —; Enterprise fine-tuning, governed serving, RAG | — |
| **NVIDIA DGX Cloud** | Managed AI Training | Historical listing (as of 2026-09-13), A100/H100/H200/B200 per GPU-hour: Custom / Custom / Custom / Custom; Co-engineered clusters, maximum ROI for training | — |

No fixed GPU-hour rate is treated as a current universal quote. Obtain a quote for the intended instance and include storage, egress, idle time, and replicas.

#### Inference Clouds

| Provider | Deployment focus | What to verify | Source |
|----------|------------------|----------------|--------|
| Groq | LPU-hosted inference | Exact model, rate limits, output speed, standard token rate | <a href="https://groq.com/pricing" rel="nofollow">🔗</a> |
| Cerebras | Wafer-scale inference | Public model catalog, paid/free limits, prompt and output size | <a href="https://www.cerebras.ai/inference" rel="nofollow">🔗</a> |
| Together AI | Hosted open models and dedicated endpoints | Serverless vs dedicated rates and model license | <a href="https://www.together.ai/pricing" rel="nofollow">🔗</a> |
| Fireworks AI | Inference and model customization | Model-specific token rates versus dedicated GPU charges | <a href="https://fireworks.ai/pricing" rel="nofollow">🔗</a> |
| NVIDIA NIM | Packaged inference services | Trial vs production entitlement and deployment hardware | <a href="https://build.nvidia.com/" rel="nofollow">🔗</a> |

Published speed tests describe a model and workload. They do not establish a fixed speed for all requests or a vendor-wide performance multiplier.

#### Hosted Open Source Models 🆓

Hosted open weights simplify deployment, but hosting is generally metered. Use the <a href="#inference-clouds" rel="nofollow">inference-cloud catalog</a> and <a href="#gpu-clouds" rel="nofollow">GPU-cloud catalog</a> for primary provider entries.

| Service path | Cost and license checks |
|--------------|-------------------------|
| Shared serverless endpoint | Input/output or execution charges, free-credit eligibility, rate limits |
| Dedicated model endpoint | Active/idle instance time, replicas, scaling, storage, egress |
| Download and self-host | Checkpoint license, weight memory, KV cache, runtime compatibility |
| Marketplace model wrapper | Publisher identity, exact checkpoint, wrapper behavior, and billing unit |
| **Hugging Face Inference** (historical listing, 2026-09-13) | Models: 1000+; pricing: Free tier + $0.10-1.00/1M; Largest selection, easy deployment; NVIDIA agreed to acquire Hugging Face for $12.93B on 2026-09-03 (close expected H1 2027), with a written pledge that the hub stays open to every model builder, cloud and accelerator |
| **Anyscale** (historical listing, 2026-09-13) | Models: 100+; pricing: $0.20-2.00/1M; Distributed inference, scaling |
| **OctoAI** (historical listing, 2026-09-13) | Models: 20+; pricing: $0.25-2.00/1M; High-performance GPU inference |
| **Predibase** (historical listing, 2026-09-13) | Models: 12+; pricing: $0.30-2.50/1M; Fine-tuning + inference |
| **RunPod Serverless** (historical listing, 2026-09-13) | Models: 10+; pricing: $0.20-2.00/1M; GPU serverless, flexible pricing |

Official deployment references: <a href="https://huggingface.co/docs/inference-endpoints/index" rel="nofollow">Hugging Face Endpoints</a> <a href="https://docs.vllm.ai/en/latest/" rel="nofollow">vLLM</a>.

#### Free Tier APIs

| Provider | Official free access | What happens after free or trial | Best For | Source |
|----------|----------------------|---------------------------------|----------|--------|
| **Google Gemini** | Gemini Developer API free tier is free of charge | Gemini 3.5 Flash-Lite $0.30 / $2.50; Gemini 2.5 Pro/Flash marked deprecated 2026-11-02 00:00 UTC ⭐ (auto-routing to 3.8 Flash / 3.5 Flash-Lite starting 2026-12-01) | Best official always-on free multimodal API | <a href="https://ai.google.dev/gemini-api/docs/pricing" rel="nofollow">🔗</a> |
| **Groq** | GroqCloud Free plan is $0 for build and test use | Developer plan is pay-per-token; Llama 3.1 8B Instant starts at $0.05 / $0.08 | Fast low-cost iteration | <a href="https://groq.com/groqcloud" rel="nofollow">🔗</a>, <a href="https://groq.com/pricing" rel="nofollow">🔗</a> |
| **Cohere** | Trial API keys are free but limited; Command A+ is free until rate limits are reached | Command R starts at $0.15 / $0.60 | RAG, tool use, multilingual testing | <a href="https://docs.cohere.com/docs/how-does-cohere-pricing-work" rel="nofollow">🔗</a>, <a href="https://docs.cohere.com/docs/command-a-plus" rel="nofollow">🔗</a>, <a href="https://docs.cohere.com/docs/command-r" rel="nofollow">🔗</a> |
| **Mistral AI** | Free mode is enabled by default with no credit card required | Mistral Small 4 starts at $0.15 / $0.60 on Scale | Cheap coding and multimodal experiments | <a href="https://docs.mistral.ai/getting-started/quickstarts/studio/activate-and-generate-api-key" rel="nofollow">🔗</a>, <a href="https://docs.mistral.ai/models/model-cards/mistral-small-4-0-26-03" rel="nofollow">🔗</a> |
| **Anthropic** | New users receive a small amount of free credits | Haiku 5.5 $0.10 / $0.50 up to 100K prompt; higher tier above | Testing Claude API behavior | <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a>, <a href="https://claude.com/pricing" rel="nofollow">🔗</a> |
| **Cloudflare Workers AI** | 10,000 Neurons per day free on both Free and Paid Workers plans (resets 00:00 UTC) | Free plan requests fail past the limit; Workers Paid charges $0.011 per 1,000 Neurons | Edge inference on open models (LLMs, embeddings, image, audio) | <a href="https://developers.cloudflare.com/workers-ai/platform/pricing/" rel="nofollow">🔗</a> |
| **Vercel AI Gateway** | $5/month included on the free tier for eligible models | Paid credits use provider list rates with zero markup | Multi-provider testing behind one endpoint | <a href="https://vercel.com/docs/ai-gateway/pricing" rel="nofollow">🔗</a> |
| **OpenAI** | Developer quickstart includes one free test API request | Standard API pricing starts with GPT-6 Luna at $0.10 / $0.50 | SDK evaluation and first-request testing | <a href="https://developers.openai.com/api/docs/quickstart" rel="nofollow">🔗</a>, <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a> |

> Standing free tiers, trial credits, and one free test request are distinct. Free quotas are model-, account-, and region-specific; consult the linked rate limits instead of relying on a fixed provider-wide count.

## Automation 🤖

AI-powered tools for automating browser and desktop tasks.

### Browser Automation 🌐

Tools and frameworks for AI-powered browser automation. *Rechecked 2026-12-03.*

#### Standalone AI Browsers

Full-featured AI-native browsers with built-in agents. *Rechecked 2026-12-03.*

| Browser | Platform | Pricing | Open Source | Local AI | Agent/Computer Use | API Access | Multi-Agent | Parallel Sessions | Best For | GitHub |
|---------|----------|---------|-------------|----------|--------------------|-----------|:----------:|:--------------:|----------|--------|
| **Norton Neo** | Windows, macOS, iOS, Android | Free | ❌ | ❌ | ⚠️ | ❌ | ❌ | ❌ | AI-native browser, Magic Box, Peek & Summarize, Smart Tab Groups | ❌ |
| **Deta Surf** | macOS, Linux | Free (alpha) | ✅ | ✅ | ⚠️ | ❌ | ✅ | ✅ | Browser + file manager + AI notebook, Surf Memory | ❌ |
| **Firefox (AI Controls)** | Windows, macOS, Linux, iOS, Android | Free | ✅ | ❌ | ⚠️ | ❌ | ❌ | ❌ | AI Controls dashboard (v148+), ChatGPT/Claude/Mistral sidebars | ❌ |
| **Perplexity Comet** | Windows, macOS, iOS, Android | Free / Pro $20/mo | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | Research + background tasks, voice mode, Computer Max agent | ❌ |
| **Dia** | macOS (M1+ / macOS 14+) | Free / Pro $20/mo | ❌ | ❌ | ⚠️ | ❌ | ❌ | ❌ | Tab intelligence, Skills, browsing history AI context | ❌ |
| **Google Chrome (Auto Browse 2)** | Windows, macOS, Linux, ChromeOS | Free / Gemini Pro $19.99/mo | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | Gemini 3 built-in, auto browse 2 agentic tasks, Chrome Skills saveable workflows, Universal Commerce Protocol, WebMCP support | ❌ |
| **Microsoft Edge (Copilot Agent)** | Windows, macOS, iOS, Android | Free / Copilot Pro $20/mo | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | Cross-tab context, voice commands, form automation, bookings | ❌ |
| **Genspark** | Windows, macOS, Web, iOS, Android | Free / Plus $25/mo / Pro $249/mo | ❌ | ✅ (169 local models) | ✅ | ❌ | ✅ | ✅ | Super Agent, AI slides, AI websites, deep research, Call For Me, Genspark Claw desktop app | ❌ |
| **Brave Leo (AI Browser)** | Windows, macOS, Linux, iOS, Android | Free / Premium $14.99/mo | ✅ (Chromium) | ✅ (Leo local) | ⚠️ | ❌ | ❌ | ❌ | Privacy-first, zero-log AI, Skills, Memories, local models | ❌ |
| **SigmaOS (Airis)** | macOS | Free / Pro (subscription) | ❌ | ❌ | ⚠️ | ❌ | ❌ | ❌ | NL commands: "Book Airbnb in Iceland", cross-tab AI, YC-backed | ❌ |
| **Opera Neon** | Windows, macOS | $19.90/mo | ❌ | ❌ | ✅ | ✅ MCP Connector (Mar 2026) | ❌ | ❌ | Agentic browsing, Aria assistant, MCP API for Claude/ChatGPT/n8n integration | ❌ |
| **Opera One (Aria)** | Windows, macOS, Linux, iOS, Android | Free | ❌ | ❌ | ⚠️ | ❌ | ❌ | ❌ | Built-in Aria AI assistant, sidebar AI tools | ❌ |
| **BrowserOS** | Linux, macOS | Free | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | Privacy-focused, built-in MCP, agentic | <a href="https://github.com/browseros-ai/BrowserOS" rel="nofollow">🔗</a> |
| **Sigma AI Browser** | Windows, macOS, Linux | Free / Pro $29/mo | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | Built-in local AI agent, offline, no tracking | <a href="https://github.com/faasm/faasm" rel="nofollow">🔗</a> |
| **Fellou** | Windows, macOS | Free 4 tasks/day / Pro $20/mo | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | Complex multi-step automation, agentic tasks | <a href="https://github.com/FellouAI/eko" rel="nofollow">🔗</a> |
| **Arc Max** | macOS, Windows | Free | ❌ | ❌ | ⚠️ | ❌ | ❌ | ❌ | AI-enhanced browsing, pinch-to-summarize, Ask on Page | ❌ |
| **Maxthon** | Windows, macOS, iOS, Android | Free / Premium | ❌ | ❌ | ⚠️ | ❌ | ❌ | ❌ | MaxAsk AI answers, built-in VPN, ad-blocker, resource sniffer | ❌ |
| **ChatGPT Atlas** | macOS | Discontinued | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | Retired 2026-08-09; browser-based agentic work folded into ChatGPT and Codex (multi-tab browsing, logins, downloads) | <a href="https://help.openai.com/en/articles/20001371-evolving-atlas-into-chatgpt-for-browser-based-agentic-work" rel="nofollow">🔗</a> |
| **BrowserGPT** | iOS, Android | Free / Premium | ❌ | ❌ | ⚠️ | ❌ | ❌ | ❌ | Mobile-first AI browser | ❌ |
| **Sidekick Browser** | Windows, macOS, Linux | Free / Pro $10/mo | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | AI assistant, natural language tab management, summarize, automate tasks | ❌ |
| **Browser Operator** | Windows, macOS | Free (OSS) | ✅ | ✅ (Ollama, 100+ models) | ✅ | ❌ | ✅ | ✅ | Multi-agent automation, privacy-first local processing, persistent memory | <a href="https://github.com/BrowserOperator/browser-operator-core" rel="nofollow">🔗</a> |
| **Dendrite** | Windows, macOS, Linux | Free (OSS) | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | Developer AI browser client for agents | ❌ |
| **ChatGPT Agent Mode** | Web, iOS, Android | Plus $20/mo, Pro $200/mo | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | Full computer use: browse, code, fill forms, book travel | ❌ |
| **AnythingLLM** | Windows, macOS, Linux | Free (OSS) | ✅ | ✅ | ⚠️ | ✅ (local API) | ❌ | ❌ | All-in-one desktop AI, document chat, local + API | <a href="https://github.com/Mintplex-Labs/anything-llm" rel="nofollow">🔗</a> |
| **Browserless Agent** | Cloud (MCP) | Free tier / paid | ❌ | ❌ | ✅ | ✅ (MCP-native) | ❌ | ❌ | Fastest MCP browser agent; stateful sessions; command batching; released 2026-06-12 | <a href="https://www.browserless.io/blog/introducing-browserless-agent" rel="nofollow">🔗</a> |
| **Kane CLI** | Windows, macOS, Linux | Free | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | Browser automation testing for AI agents; deterministic pass/fail; released 2026-05-24 | <a href="https://www.testmuai.com/blog/introducing-kane-cli/" rel="nofollow">🔗</a> |
| **Browsewright** | Python | Free (MIT) | ✅ | ✅ | ✅ | ✅ (MCP) | ❌ | ❌ | Open-source browser agent; LLM-driven form filling; structured JSON output; released 2026-06-16 | <a href="https://github.com/krishnashakula/browsewright" rel="nofollow">🔗</a> |
| **Lightpanda Agent** | Windows, macOS, Linux | Free (OSS) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | Native headless browser agent; PandaScript reproducible scripts; LLM at build-time not runtime; released 2026-06-17 | <a href="https://lightpanda.io/blog/posts/introducing-lightpanda-agent-and-pandascript" rel="nofollow">🔗</a> |
| **Veilbrowser** | TypeScript | Free (MIT) | ✅ | ✅ | ✅ | ✅ (MCP) | ❌ | ❌ | Stealth browser for AI agents; real Chrome over raw CDP; passes sannysoft 57/57; released 2026-06-09 | <a href="https://github.com/acunningham-ship-it/veilbrowser" rel="nofollow">🔗</a> |
| **Dev Browser** | Claude Code plugin | Free | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | Browser automation plugin for Claude Code; stateful Playwright wrapper; released 2026-06-19 | <a href="https://github.com/sawyerhood/dev-browser" rel="nofollow">🔗</a> |
| **Intuned** | Python/Cloud | Free tier / paid | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | YC-backed browser automation as code; AI agent generates Playwright code; auto-healing; released 2026-06-08 | ❌ |
| **Webwright** (Microsoft) | Python | Free (MIT) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | SOTA on long-horizon web tasks; terminal-based; Codex/Claude Code plugins; released 2026-04-08 | <a href="https://github.com/microsoft/Webwright" rel="nofollow">🔗</a> |
| **SimuLang** | Python/TypeScript | Free (OSS) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | Playwright for the entire desktop; browser + native apps + OS workflows; released 2026-05-19 | <a href="https://www.simular.ai/articles/introducing-simulang-playwright-for-the-entire-desktop" rel="nofollow">🔗</a> |

Browser AI sidebars, tab summarization, and an agent that can click/type are different capabilities. Check platform availability and whether each action runs in the local browser or a hosted session.

#### Browser Extensions

AI browser extensions for automation, scraping, and agent control. *Rechecked 2026-12-03.*

| Extension | Pricing | Free | Multi-Agent | Best For | GitHub |
|-----------|---------|------|-------------|----------|--------|
| **OpenDia** | Free (OSS) | ✅ | ❌ | Open alternative to Dia/Comet; anti-detection for X/LinkedIn/Facebook; works with Chrome/Firefox/Edge/Brave | <a href="https://github.com/aaronjmars/opendia" rel="nofollow">🔗</a> |
| **Monica.im** | Freemium (Free + ~$9/mo) | ❌ | ✅ | Chrome extension, no browser switch | ❌ |
| **Harpa AI** | Free | ✅ | ❌ | Automation recipes | <a href="https://github.com/wvkv/harpa" rel="nofollow">🔗</a> |
| **MultiOn** | Free/Paid | ⚠️ | ✅ | Complex tasks | <a href="https://github.com/tmc/multion-api" rel="nofollow">🔗</a> |
| **NanoBrowser** | Free | ✅ | ✅ | Local control, Ollama | <a href="https://github.com/nanobrowser/nanobrowser" rel="nofollow">🔗</a> |
| **Neobrowser** | Free (OSS) | ✅ | ❌ | Local LLMs via Ollama, privacy-first, Chrome/Edge | ❌ |

An extension is installed into a browser profile. API keys, host permissions, supported browsers, and the ability to control logged-in tabs vary; confirm the maintained extension listing before adopting it.

#### Developer Libraries

Consumer-focused AI browsers (for example **Perplexity Comet**) typically bundle chat with browsing but enforce **vendor-side quotas** on usage tiers. The stacks below target **developers**: scale via **your LLM keys** (BYOK where offered), **metered cloud APIs**, or **self-hosted / OSS** runtimes so automation limits follow **your** infrastructure and providers, not the caps set for end-user browser apps. *Rechecked 2026-12-03.*

| Library | Language | Pricing | Best For | API Access | Multi-Agent | Parallel Sessions | GitHub |
|---------|----------|---------|----------|-----------|:----------:|:--------------:|--------|
| **Chrome DevTools MCP** | TypeScript | Free (OSS) | AI web debugging, 29 DevTools | ❌ | ❌ | ❌ | <a href="https://github.com/ChromeDevTools/chrome-devtools-mcp" rel="nofollow">🔗</a> |
| **Cloudflare Browser Run** | Cloud API | Free Workers / paid browser hours | CDP + MCP, WebMCP, Live View, Human-in-the-Loop, session recordings, `/script` endpoint for Playwright/Puppeteer/CDP automation, and Kitesurf agent-first WASM browser; November 2026 updates add script and snapshot formats | ✅ | ❌ | ✅ | <a href="https://developers.cloudflare.com/changelog/product/browser-run" rel="nofollow">🔗</a> |
| **Browser-use** | Python / Cloud API | Free OSS / Cloud free tier: 3 concurrent sessions and 10 agent tasks/mo; paid cloud from $40/mo or PAYG credits | Browser Use CLI 3.0 powered by Browser Harness; `browser-use skill` installs agent skills for Claude Code, Codex, Cursor, Gemini, OpenCode, and related skill directories; managed cloud adds stealth browsers, CAPTCHA solving, scheduling, persistent memory, skills, and integrations | ✅ | ✅ | ✅ | <a href="https://github.com/browser-use/browser-use/releases" rel="nofollow">🔗</a> |
| **Browser Harness** | Python / CDP | Free (OSS) | Thin self-healing CDP harness for direct LLM control of real Chrome; packaged skill for coding agents; pinned by Browser Use CLI 3.0 | ✅ | ❌ | ✅ | <a href="https://github.com/browser-use/browser-harness" rel="nofollow">🔗</a> |
| **Vercel agent-browser** | Rust / Node CLI | Free (OSS) | Browser automation CLI for AI agents; compact text snapshots, ref-based actions, Chrome and Lightpanda engines, packaged agent skill | ✅ | ❌ | ✅ | <a href="https://agent-browser.dev/" rel="nofollow">🔗</a> |
| **Stagehand v4** | TypeScript/Python | Free (OSS) | v4 (2026-08-10): Stagehand runs in the browser as an extension for local and remote browsers; self-healing actions, iframe support, improved context management; 2x faster than Playwright, ~80% more token efficient | ✅ | ❌ | ✅ | <a href="https://github.com/browserbase/stagehand" rel="nofollow">🔗</a> |
| **LaVague** | Python | Free (OSS) | NL to code | ❌ | ❌ | ✅ | <a href="https://github.com/lavague-ai/LaVague" rel="nofollow">🔗</a> |
| **Skyvern** | Python | Free tier / $29–$149/mo | CV-based automation, Ollama support | ✅ | ✅ | ✅ | <a href="https://github.com/Skyvern-AI/skyvern" rel="nofollow">🔗</a> |
| **Notte** | Python/Cloud | Free tier / $29/mo+ | Deterministic replay, demo→script | ✅ | ❌ | ✅ | <a href="https://docs.notte.cc" rel="nofollow">🔗</a> |
| **Firecrawl** | Python / CLI | Free tier / $49/mo+ | LLM-powered crawling & scraping | ✅ | ❌ | ✅ | <a href="https://github.com/mendableai/firecrawl" rel="nofollow">🔗</a> |
| **Playwright MCP** | TypeScript | Free (OSS) | Cross-browser automation, VS Code | ✅ | ❌ | ✅ | <a href="https://github.com/microsoft/playwright-mcp" rel="nofollow">🔗</a> |
| **AgentQL** | TypeScript/Python | Free (1K req/mo) / $49/mo / $149/mo | Natural language web querying/automation | ✅ | ✅ | ✅ | <a href="https://github.com/agentql/agentql" rel="nofollow">🔗</a> |
| **ScrapeGraphAI** | Python | Free OSS / Cloud $29/mo | Natural language web scraping | ✅ | ✅ | ✅ | <a href="https://github.com/ScrapeGraphAI/Scrapegraph-ai" rel="nofollow">🔗</a> |
| **WebVoyager** | Python | Free (OSS) | Autonomous web browsing research | ❌ | ❌ | ✅ | <a href="https://github.com/hewv/WebVoyager" rel="nofollow">🔗</a> |
| **Anchor Browser** | TypeScript, Python, REST | Free credits tier / usage-based plans | Managed browser fleets + AI steps for computer-use-style web tasks; see docs.anchorbrowser.io | ✅ | ✅ | ✅ | <a href="https://github.com/anchorbrowser" rel="nofollow">🔗</a> |
| **Hyperbrowser** | TypeScript, Python, REST | Free credits + pay-as-you-go (see hyperbrowser.ai/pricing) | Hosted agents: Browser-Use, Claude/OpenAI/Gemini computer use, Stagehand, HyperAgent; optional BYOK for LLM | ✅ | ✅ | ✅ | <a href="https://github.com/hyperbrowserai/hyperagent" rel="nofollow">🔗</a> |
| **Steel** | Python, Node.js, REST | Hobby credits + paid tiers; OSS self-host via Docker (steel.dev, docs.steel.dev) | Sessions API for Playwright/Puppeteer/Selenium; self-hosted steel-browser avoids vendor browser caps; agent cookbooks | ✅ | ⚠️ | ✅ | <a href="https://github.com/steel-dev/steel-browser" rel="nofollow">🔗</a> |
| **Langflow** | Python | Free (OSS) / Cloud $29/mo | Visual multi-agent & RAG workflows | ✅ | ✅ | ✅ | <a href="https://github.com/langflow-ai/langflow" rel="nofollow">🔗</a> |

**Current releases:** Playwright 1.64.0 adds experimental WebMCP tool testing. Browser Use 0.13.11 contains a Claude toolset integration, but its release notes state that the required Anthropic SDK API is not yet in the public SDK; do not treat that integration as publicly usable end-to-end. <a href="https://github.com/microsoft/playwright/releases/tag/v1.64.0" rel="nofollow">🔗</a> <a href="https://github.com/browser-use/browser-use/releases/tag/0.13.11" rel="nofollow">🔗</a>.

#### Cloud Automation

Cloud-hosted agent services that run always-on browser, desktop, or sandbox tasks. *Rechecked 2026-12-03.*

| Service | Platform | Pricing | Best For | GitHub |
|---------|----------|---------|----------|--------|
| **Mistral Managed Agents** | Mistral Cloud / Self-hosted (`mistralai-agents`) | Public preview (2026-11-05 00:00 UTC ⭐); API token + runtime rates | Build and run Python autonomous agents locally, self-hosted (`agents serve`), or on Mistral-managed infrastructure (`agents deploy`) with durable background execution and long-running state | <a href="https://mistral.ai/news" rel="nofollow">🔗</a> |
| **OpenAI Agents API + hosted sandbox** | OpenAI API (public beta) | No API fee; model tokens at list rates, hosted sandboxes at container rates | Runs the Codex harness as a managed cloud agent: long-running sessions, automatic context compaction, configurable concurrent subagents (quickstart uses 4), HTTP MCP servers, code execution and artifacts in an OpenAI-hosted sandbox; `OpenAI-Beta: agents=v1` header; launched 2026-09-10 00:00 UTC | <a href="https://developers.openai.com/api/docs/guides/agents-api/overview" rel="nofollow">🔗</a> |
| **Gemini Spark** | Google AI Pro / Ultra | Included with Google AI Pro ($19.99/mo) and Ultra ($99.99/mo); 160+ countries since 2026-07-30 | 24/7 always-on personal AI agent; runs on Google Cloud VMs while device is off; Chrome auto browse handles web errands with logged-in accounts, payments need confirmation (US first, 2026-07-30); MCP connections to Canva, OpenTable, Instacart and more | ❌ |
| **Claude Cowork** | Anthropic (desktop, web, mobile) | Included with Claude paid plans (GA 2026-04-09) | Agent that works in local files & apps, multi-step task completion, Dispatch (assign by text/voice), runs while user is away; web and mobile for all paid plans 2026-08-18 with remote sessions synced to the Claude account; also runs in the Claude Chrome extension side panel | ❌ |
| **Grok Bot** | xAI (desktop incl. Linux, iOS, web) | GA v1.0 (2026-11-02 00:00 UTC ⭐) / v1.0.1 (2026-11-11 00:00 UTC ⭐); included with SuperGrok Plus/Heavy, Cursor Pro+/Ultra, and Cursor Teams plans | Always-on AI teammates, each with its own persistent cloud computer (browser, filesystem, terminal); v1.0 GA adds shared Team Bots and live Google Meet, Zoom, and Microsoft Teams meeting integration | <a href="https://x.ai/news" rel="nofollow">🔗</a> |
| **Project Mariner** | Google AI Ultra | Included with Google AI Ultra ($99.99/mo) | Multi-step browser tasks, shopping, and reservations | ❌ |
| **Skyvern Cloud** | Cloud API | Free 1K credits / Hobby $29/mo / Pro $149/mo | Resilient CV-based automation, Ollama support | <a href="https://github.com/Skyvern-AI/skyvern" rel="nofollow">🔗</a> |
| **Browserbase** | Cloud API | Free credits / paid tiers | Stealth mode, session recording, CDP access | ❌ |
| **Amazon Nova Act** | API (AWS) | Pay-per-use | Autonomous web agent, multi-step browser workflows | ❌ |
| **Amazon Bedrock AgentCore** | AWS | Pay-per-use | Platform for building, connecting, securing, tracing, and operating production agents with any model or framework; includes Runtime, Gateway, Memory, Browser tool, Code Interpreter, Identity, and Observability; runtime instances on customer EC2 now GA, temporal policies and rate limiting added August 2026 | <a href="https://aws.amazon.com/bedrock/agentcore/" rel="nofollow">🔗</a> |
| **Vercel Sandbox** | Vercel | Usage-based Vercel platform | Agent/runtime sandbox for code execution; FUSE mounts, session-lifecycle webhooks, and browser-accessible desktop streaming; pairs with AI SDK and eve workflows | <a href="https://vercel.com/changelog/vercel-sandbox-adds-session-lifecycle-webhooks" rel="nofollow">🔗</a> |
| **Cloudflare Sandboxes (Cursor Cloud Agents)** | Cloudflare | Usage-based Cloudflare platform | Announced 2026-09-02; runs Cursor Cloud Agents in customer-controlled Cloudflare Sandboxes - Cursor handles planning/orchestration while terminal, filesystem, browser, repos, build caches, and secrets stay in the customer's environment; joins existing Devin Outposts and Claude Managed Agents support | <a href="https://www.cloudflare.com/press/press-releases/2026/cloudflare-expands-support-for-ai-coding-agents-with-cursor-cloud-agents-on-cloudflare-sandboxes/" rel="nofollow">🔗</a> |
| **OpenAI Workspace & Business Agents** | ChatGPT Business, Enterprise, Edu, Teachers | Credit-based after preview | Workplace and Business Agents in ChatGPT and Slack channels (expanded 2026-11-10 00:00 UTC ⭐); role-based admin controls and enterprise connector governance | <a href="https://openai.com/index/introducing-workspace-agents-in-chatgpt/" rel="nofollow">🔗</a> |
| **Claude Managed Agents** | Amazon Bedrock | AWS usage-based billing | Beta managed agents operated and billed by AWS, with IAM-controlled access; launched 2026-12-01 00:00 UTC ⭐ | <a href="https://platform.claude.com/docs/en/release-notes/overview" rel="nofollow">🔗</a> |
| **Claude Science** | Anthropic | Applications through 2026-07-15 00:00 UTC | AI workbench for scientists; auditable artifacts, package/tool integration, flexible compute access, up to $30K Claude credits for selected projects | <a href="https://www.anthropic.com/news/claude-science-ai-workbench" rel="nofollow">🔗</a> |
| **Databricks Genie One** | Databricks | Free $10/user/mo | GA 2026-06-16; data-smart agentic coworker; iOS/Android/web; 50+ app integrations; Genie Ontology context layer | ❌ |
| **Thoughtworks Agent/works** | Multi-cloud | Enterprise | GA 2026-06-16; governed runtime for enterprise agents; single control plane; any cloud deployment | ❌ |
| **Kore.ai Artemis** | Azure (initial) | Enterprise | GA 2026-05-21; AI-native agent platform; governance + observability; 40+ channels; Microsoft Foundry integration | ❌ |
| **Huawei Cloud AgentArts** | Huawei Cloud | Enterprise | GA 2026-06-08; enterprise-grade agent platform; open-source edition (openJiuwen); AgentArts Orchard portal | ❌ |
| **Zensar ZenseAI.AgentMesh** | Multi-cloud | Enterprise | GA 2026-06-19; 80+ pre-built agents; governed orchestration; EU AI Act alignment | ❌ |
| **Sedai AI Agent Optimization** | Multi-cloud | Early access | GA planned late 2026; smart model routing; governance + observability; supports OpenAI/Bedrock/Vertex/Azure | ❌ |
| **GMI Cloud AgentBox** | GMI Cloud | Usage-based | GA 2026-06-08; marketplace for AI agents; 100+ models via single key; MaaS inference | ❌ |
| **ClickHouse Agents** | ClickHouse | Free (public beta) | GA 2026-06-09; Claude-powered agentic analytics; no-code agent builder; MCP-compatible | ❌ |
| **Google Data Agents** | Google Cloud | Free (preview) | GA 2026-06-16; Data Science Agent, Database Agent, Looker Dashboard Agent, Data Insights Agent, Deep Research Agent; Universal Gemini Agent rolled out across Google Workspace in Oct 2026 | ❌ |
| **C1 Autonomous Worker** | C1 | Enterprise | GA 2026-06-15; agent that runs work loops, carries state, executes code; available via Slack | ❌ |

---

**Cloud workflow discovery:** Cohere North 2 is an enterprise agent platform update, while Mistral Vibe Chat/Workmerge adds workplace workflows and Mistral Managed Agents (2026-11-05 00:00 UTC ⭐) provides hosted Python agent runtimes. Public access and organization rollout vary; these are not free browser libraries. <a href="https://cohere.com/blog" rel="nofollow">🔗</a> <a href="https://docs.mistral.ai/resources/release-notes" rel="nofollow">🔗</a>.

<span id="agent-platforms-"></span>

### Autonomous Agents - Plain English Prompts 🤖

Control a computer or cloud sandbox with plain English. You don't write code, you describe the task, and the agent does the clicking, typing, navigating, code running and multi-step follow-through.

> **Legend:** 🖥️ = runs on your physical computer | ☁️ = cloud/sandbox computer | 🌐 = controls a browser | 🔁 = multi-agent/parallel | 💬 = simple English prompt | 🔓 = free/open-source | 💰 = paid

---

#### ☁️ Cloud Sandbox Computer Use (English Prompts)

These services run in a cloud sandbox (virtual Linux/Windows desktop), control the computer for you, and are driven purely by natural language instructions. *Rechecked 2026-12-03.*

| Agent | Interface | Pricing | Multi-Agent | Parallel Sessions | Local LLM | English Prompt | GitHub |
|-------|-----------|---------|:-----------:|:--------------:|:---------:|:--------------:|--------|
| **Suna (Kortix)** | Web dashboard | Free (OSS self-host); Cloud from $20/mo; Pro $29/mo; Team $199/mo | ✅ | ✅ | ❌ | ✅ | <a href="https://github.com/kortix-ai/suna" rel="nofollow">🔗</a> |
| **OpenManus** | Web dashboard | Free OSS | ✅ | ✅ | ❌ | ✅ | <a href="https://github.com/FoundationAgents/OpenManus" rel="nofollow">🔗</a> |
| **Manus AI** | Web dashboard | Free (300 credits/day) / Plus $20/mo / Pro $200/mo | ✅ | ✅ | ❌ | ✅ | ❌ |
| **ChatGPT Agent** | ChatGPT Web/App | Plus $20/mo / Pro $200/mo | ❌ | ❌ | ❌ | ✅ | ❌ |
| **Gemini Computer Use** | API / AI Studio | Gemini Pro $19.99/mo / API metered | ❌ | ❌ | ❌ | ✅ | ❌ |
| **Gemini Enterprise Agent Platform (Computer Use)** | Google Cloud (Preview) | Google Cloud pay-per-use | ❌ | ❌ | ❌ | ✅ | ❌ |
| **Devin** | Web dashboard | Core $20/mo ($2.25/ACU) / Team $500/seat/mo | ❌ | ❌ | ❌ | ✅ | ❌ |
| **E2B Desktop Sandbox** | API / SDK | Hobby free / Pro $150/mo | ❌ | ✅ (via code) | ✅ | ✅ | <a href="https://github.com/e2b-dev/desktop" rel="nofollow">🔗</a> |
| **Cua (trycua)** | CLI / Python SDK | Free (OSS) | ❌ | ✅ | ✅ | ✅ | <a href="https://github.com/trycua/cua" rel="nofollow">🔗</a> |
| **Airtop** | Web dashboard / API | Starter $26/mo (3 sessions) / Pro $80/mo (30 sessions) | ❌ | ✅ | ❌ | ✅ | ❌ |
| **Convergence Proxy** | Web / API | Free tier / Pro $20/mo (acquired by Salesforce) | ❌ | ❌ | ❌ | ✅ | ❌ |
| **Perplexity Computer** | Web dashboard | Perplexity Pro $20/mo | ❌ | ❌ | ❌ | ✅ | ❌ |
| **OpenAI Computer Use (API)** | API / ChatGPT | $15/M input, $60/M output | ✅ | ✅ | ❌ | ✅ | ❌ |
| **OpenHands Agent Canvas** | Web / Self-hosted | Free (OSS) | ✅ | ✅ | ✅ (any API) | ✅ | Workspace for creating automations integrating Slack/GitHub; self-hostable; released 2026-06-16 — <a href="https://github.com/All-Hands-AI/OpenHands" rel="nofollow">🔗</a> |

---

**Managed agent endpoints:** `antigravity-preview-09-2026` replaces the May preview, which shut down on 2026-10-05 00:00 UTC. Vercel Sandbox creation now returns a ready sandbox. A sandbox is an isolated execution environment; browser/desktop control still depends on the agent tools attached to it. <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> <a href="https://vercel.com/changelog" rel="nofollow">🔗</a>.

### Desktop Automation 🖥️

#### 🖥️ Local Machine / Physical Computer Use

These agents run on your own machine, see your screen, and control your keyboard and mouse. No cloud required. *Rechecked 2026-12-03.*

| Agent | Windows | macOS | Linux | Dashboard/UI | CLI | API/LLM | Multi-Agent | Parallel Sessions | Pricing | GitHub |
|-------|:-------:|:-----:|:-----:|:------------:|:---:|:-------:|:----------:|:--------------:|---------|--------|
| **Claude Computer Use** | ✅ | ✅ | ✅ | ❌ | ✅ (API) | ❌ | ❌ | Claude API ($3–$15/M tokens) | Commercial | ❌ |
| **Agent TARS** (ByteDance) | ✅ | ✅ | ✅ | ✅ Web UI | ✅ `npx @agent-tars/cli@latest` | Any LLM | ❌ | ✅ | Free (OSS) | <a href="https://github.com/bytedance/UI-TARS-desktop" rel="nofollow">🔗</a> |
| **Aiden** | ❌ | ❌ | ✅ | ✅ Desktop | ✅ | Local / BYO API | ❌ | ❌ | Free (OSS) | <a href="https://github.com/taracodlabs/aiden" rel="nofollow">🔗</a> |
| **Simular Agent S2** | ✅ | ✅ | ✅ | ❌ | ✅ | Any LLM API | ❌ | ❌ | Free (OSS) | <a href="https://github.com/simular-ai/Agent-S" rel="nofollow">🔗</a> |
| **UI-TARS Desktop** (ByteDance) | ✅ | ✅ | ✅ | ✅ Desktop app | ❌ | UI-TARS-2 model | ❌ | ❌ | Free (OSS) | <a href="https://github.com/bytedance/UI-TARS-desktop" rel="nofollow">🔗</a> |
| **Open Interpreter** | ✅ | ✅ | ✅ | ✅ Web | ✅ `interpreter` | Any (OpenAI, Claude, local) | ❌ | ❌ | Free (OSS) | <a href="https://github.com/OpenInterpreter/open-interpreter" rel="nofollow">🔗</a> |
| **Open-Interface** | ✅ | ✅ | ✅ | ❌ | ✅ | GPT-4V / any vision LLM | ❌ | ❌ | Free (OSS) | <a href="https://github.com/AmberSahdev/Open-Interface" rel="nofollow">🔗</a> |
| **Agent S / S2** | ✅ | ✅ | ✅ | ❌ | ✅ | Any LLM API | ❌ | ❌ | Free (OSS) | <a href="https://github.com/simular-ai/Agent-S" rel="nofollow">🔗</a> |
| **UFO** (Microsoft) | ✅ | ❌ | ❌ | ✅ UI | ✅ | GPT-4V / Azure | ❌ | ❌ | Free (OSS) | <a href="https://github.com/microsoft/UFO" rel="nofollow">🔗</a> |
| **Windows-Use** | ✅ | ❌ | ❌ | ❌ | ✅ | Any vision LLM | ❌ | ❌ | Free (OSS) | <a href="https://github.com/CursorTouch/Windows-Use" rel="nofollow">🔗</a> |
| **Bytebot** | ❌ | ❌ | ✅ | ✅ (Docker) | ✅ | Any LLM | ❌ | ❌ | Free (OSS) | <a href="https://github.com/bytebot-ai/bytebot" rel="nofollow">🔗</a> |
| **OpenCUA** | ✅ | ✅ | ✅ | ❌ | ✅ | Any | ❌ | ❌ | Free (OSS) | <a href="https://github.com/xlang-ai/OpenCUA" rel="nofollow">🔗</a> |
| **Windows Agent Framework** (Microsoft) | ✅ | ❌ | ❌ | Agent Designer in VS 2026 | ✅ `wagent` | Any LLM | ❌ | ❌ | Free (MIT) | <a href="https://github.com/microsoft/agent-framework" rel="nofollow">🔗</a> |
| **Khoj** | ✅ | ✅ | ✅ | ✅ Web UI | ✅ | Any (Ollama, LM Studio, OpenAI) | ❌ | ❌ | Free (OSS) / Cloud $10/mo | <a href="https://github.com/khoj-ai/khoj" rel="nofollow">🔗</a> |
| **Eigent (CAMEL-AI)** | ✅ | ✅ | ✅ | ❌ | ✅ | Any LLM | ✅ | ✅ | Free (OSS) | <a href="https://github.com/eigent-ai/eigent" rel="nofollow">🔗</a> |

---

Local execution describes where tools act; it does not imply local model inference. Confirm operating-system support, supported applications, and whether screenshots or files are sent to the selected model provider.

#### 🌐 Browser-Only Agents

Control a browser with natural language: click, fill forms, scrape, automate. No script writing needed. *Rechecked 2026-12-03.*

| Agent | Type | Pricing | Dashboard | CLI | Multi-Agent | Parallel Sessions | Local LLM | GitHub |
|-------|------|---------|:---------:|:---:|:-----------:|:--------------:|:---------:|--------|
| **Openator** | Python | Free (OSS) | ❌ | ✅ | ❌ | ✅ | ✅ | <a href="https://github.com/docker/openator" rel="nofollow">🔗</a> |
| **Open Operator** | Web UI | Free | ✅ | ❌ | ❌ | ❌ | ❌ | <a href="https://github.com/browserbase/open-operator" rel="nofollow">🔗</a> |

---

Cloudflare Browser Run added typed browser-session and DevTools methods on 2026-09-21 00:00 UTC. Use the documented managed-browser interface and its session limits; a browser agent does not automatically gain host-desktop access. <a href="https://developers.cloudflare.com/changelog/post/2026-09-21-browser-binding-methods/" rel="nofollow">🔗</a>.

#### 🔁 Multi-Agent / Parallel Agent Platforms (Plain English Orchestration)

Coordinate multiple AI agents in parallel to complete complex workflows, driven by plain English goals. *Rechecked 2026-12-03.*

| Platform | Type | Dashboard | CLI | Cloud | Local LLM | Parallel | Pricing | GitHub |
|----------|------|:---------:|:---:|:-----:|:---------:|:--------:|---------|--------|
| **CrewAI** | Multi-agent OSS + Cloud | ✅ AMP Studio | ✅ `crewai` | ✅ AMP | ✅ | ✅ | Free OSS / Starter $99/mo / Pro $299/mo / Enterprise custom | <a href="https://github.com/crewAIInc/crewAI" rel="nofollow">🔗</a> |
| **Microsoft Agent Framework** (AutoGen + Semantic Kernel unified) | Multi-agent conversations (v1.0 GA April 2026; Agent Harness + Foundry Hosted Agents GA August 2026) | ✅ AG2 Studio | ✅ Python | ✅ Azure | ✅ | ✅ | Free (OSS) / Azure pay-per-token | <a href="https://github.com/microsoft/agent-framework" rel="nofollow">🔗</a> |
| **LangGraph** | Stateful agent graphs | ✅ LangSmith | ✅ Python | ✅ Cloud | ✅ | ✅ | Free OSS / Professional $99/mo | <a href="https://github.com/langchain-ai/langgraph" rel="nofollow">🔗</a> |
| **OWL** (Camel-AI) | Distributed multi-agent | ❌ | ✅ Python | ❌ | ✅ | ✅ | Free (OSS) | <a href="https://github.com/camel-ai/owl" rel="nofollow">🔗</a> |
| **n8n** | Workflow + AI agents | ✅ Visual canvas | ✅ `n8n` | ✅ Cloud | ✅ (Ollama node) | ✅ | Free OSS / Starter $24/mo / Pro $60/mo | <a href="https://github.com/n8n-io/n8n" rel="nofollow">🔗</a> |
| **Smolagents** (HuggingFace) | Lightweight code agents | ❌ | ✅ Python | ❌ | ✅ | ⚠️ | Free (OSS) | <a href="https://github.com/huggingface/smolagents" rel="nofollow">🔗</a> |
| **C3 Code** (C3 AI) | Enterprise AI dev platform | ✅ Web | ❌ | ✅ | ❌ | ✅ | Enterprise pricing; full SDLC agents, governed deployment, natural language to production apps | <a href="https://c3.ai/c3-ai-announces-c3-code/" rel="nofollow">🔗</a> |
| **Dify** | Visual LLM platform | ✅ Web UI | ✅ | ✅ Cloud | ✅ | ✅ | Free OSS / Cloud plans | <a href="https://github.com/langgenius/dify" rel="nofollow">🔗</a> |
| **OpenAI Agents SDK** | Agent handoffs + tool orchestration | ❌ | ✅ Python / TS | ✅ OpenAI API | ❌ | ✅ | Free (OSS) / OpenAI API costs | <a href="https://github.com/openai/openai-agents-python" rel="nofollow">🔗</a> |
| **Google ADK** | Hierarchical agent tree, A2A protocol | ✅ Vertex AI | ✅ Python | ✅ Vertex AI | ❌ | ✅ | Free (OSS) / Vertex AI pay-per-token | <a href="https://github.com/google/adk-python" rel="nofollow">🔗</a> |
| **ADK Go 2.0** | Graph-based agent workflow engine | - | ✅ `go run` | ✅ Google Cloud | ❌ | ✅ | Free (OSS) | <a href="https://github.com/google/adk-go" rel="nofollow">🔗</a> |
| **Genkit Agents** | Full-stack agent framework | ✅ Developer UI | - | - | ✅ | ✅ | Free (OSS) | <a href="https://github.com/genkit-ai/genkit" rel="nofollow">🔗</a> |
| **AI SDK 7** | Production agent platform (TypeScript) | - | ✅ `@ai-sdk/tui` | ✅ Vercel | ✅ | ✅ | Free (OSS) | <a href="https://vercel.com/changelog/ai-sdk-7" rel="nofollow">🔗</a> |
| **Mastra** | Agent framework with file-based agents, skills, workspace, and subagents | - | ✅ `mastra` | ✅ Vercel | ✅ | ✅ | Free (OSS) | <a href="https://mastra.ai/blog/introducing-file-based-agents" rel="nofollow">🔗</a> |
| **Ruflo** | Multi-agent orchestration | ❌ | ✅ Python | ❌ | ✅ | ✅ | Free OSS / Cloud plans | <a href="https://github.com/ruvnet/ruflo" rel="nofollow">🔗</a> |
| **Vercel eve** | Open-source agent framework with Agent Runs traces via Vercel MCP/CLI | ✅ Web | ✅ `vercel agent-runs` | ✅ Vercel | ✅ | ✅ | Free (OSS) / Vercel hosting costs | <a href="https://vercel.com/changelog" rel="nofollow">🔗</a> |
| **Omnigent** (Databricks) | Meta-harness for agents | ✅ Web/App | ✅ | ✅ | ✅ | ✅ | Free (Apache 2.0) | <a href="https://github.com/databricks/omnigent" rel="nofollow">🔗</a> |
| **GitKraken Kepler** | Agentic Development Environment | ✅ Desktop | ✅ | ❌ | ✅ | ✅ | Free tier / paid plans | <a href="https://www.gitkraken.com/blog/introducing-kepler-the-delivery-engine-for-agent-driven-development" rel="nofollow">🔗</a> |
| **LangChain Deep Agents** | Long-horizon agent harness | ❌ | ✅ Python | ❌ | ✅ | ✅ | Free (MIT) | <a href="https://github.com/langchain-ai/deepagents" rel="nofollow">🔗</a> |
| **Wheelie** (Continua) | Agentic dev OS + service runtime | ✅ Web | ✅ | ✅ VMs | ✅ | ✅ | Free (waiting list) | <a href="https://blog.continua.ai/p/introducing-wheelie" rel="nofollow">🔗</a> |
| **Cloudflare Flue** | Agent framework on Workers | ✅ Dashboard | ✅ | ✅ Cloudflare | ❌ | ✅ | Free (OSS) / Workers pricing | <a href="https://github.com/cloudflare/workers-sdk" rel="nofollow">🔗</a> |
| **Salesforce Agentforce 3** | MCP-native agent platform | ✅ Web | ❌ | ✅ | ❌ | ✅ | Enterprise pricing | ❌ |
| **Konecta Kolibri** | Agentic AI orchestration | ✅ | ❌ | ✅ | ❌ | ✅ | Enterprise | ❌ |

---

**Current orchestration:** Kiro IDE 1.4.154 and Kiro CLI 3.0.0 (2026-11 00:00 UTC ⭐) expand custom steering workflows; AI SDK 7 Harness adds subscription authentication adapters with credentials retained on the host. Parallel tasks need explicit concurrency and cost limits; a platform's agent count is not a throughput guarantee. <a href="https://kiro.dev/changelog/" rel="nofollow">🔗</a> <a href="https://vercel.com/changelog/ai-sdk-harness-native-subscription-authentication" rel="nofollow">🔗</a>.

#### Multi-Agent & Parallel Execution Summary

Summary of parallel execution, local execution, browser execution, MCP support, and enterprise controls across agent platforms. *Rechecked 2026-12-03.*

Tools supporting parallel agent orchestration (✅) vs single-agent only (❌):

| Category | Supports Parallel Agents | Tools |
|----------|:-----------------------:|-------|
| **Cloud Automation** | ✅ | Mistral Managed Agents, OpenAI Agents API + hosted sandbox (concurrent subagents), Grok Bot (Team Bots), Cloudflare Sandboxes (Cursor Cloud Agents), Vercel Sandbox, Amazon Bedrock AgentCore, Claude Managed Agents |
| **Cloud Sandbox** | ✅ | Manus AI, OpenHands, E2B Desktop Sandbox, Cua (trycua), Airtop, Skyvern Cloud, Amazon Nova Act, Perplexity Computer, OpenAI Computer Use (API) |
| **Cloud Sandbox** | ❌ | ChatGPT Agent, Gemini Computer Use, Devin, Convergence Proxy, Project Mariner |
| **Local Machine** | ✅ | Agent TARS, E2B Desktop Sandbox, Cua (trycua) |
| **Local Machine** | ❌ | Claude Computer Use, UI-TARS Desktop, Open Interpreter, Open-Interface, Agent S/S2, UFO, Windows-Use, Bytebot, OpenCUA, Khoj |
| **Browser-Only** | ✅ | Browser-use, Skyvern, Airtop, MultiOn, Browser Operator |
| **Browser-Only** | ❌ | Stagehand, NanoBrowser, Openator, Open Operator |
| **Developer Libraries** | ✅ | Browser-use, Browser Harness, Vercel agent-browser, Skyvern, Cloudflare Browser Run, Langflow, LlamaIndex, Haystack, AgentQL, ScrapeGraphAI, WebVoyager, Hyperbrowser, Anchor Browser, Steel |
| **Developer Libraries** | ❌ | Chrome DevTools MCP, Stagehand, LaVague, Notte, Firecrawl, Playwright MCP |
| **Multi-Agent Platforms** | ✅ | CrewAI, Microsoft Agent Framework, LangGraph, OpenHands, OWL, Manus AI, n8n, Smolagents, Dify, OpenAI Agents SDK, Google ADK, ADK Go 2.0, Genkit Agents, AI SDK 7, Mastra, Vercel eve |
| **Multi-Agent Platforms** | ❌ | Devin |

---

This is a capability cross-reference to primary tool entries, not a second product catalog. Distinguish independent sessions, subagents sharing a task, worktree isolation, and distributed workers when assessing parallel support.

## AI Infrastructure 🏗️

Tools, frameworks, and specialized models for building production AI systems, from embeddings and video generation to safety, evaluation, and model routing.

### Embedding & Reranking Models 🧲

Specialized models for converting text (or images) into dense vector representations and for reranking retrieval results. Essential infrastructure for RAG pipelines and semantic search. *Prices rechecked 2026-12-03.*

#### Embedding Models

| Model | Developer | Dimensions | Max Tokens | Pricing | Best For | GitHub |
|-------|-----------|-----------|------------|---------|----------|--------|
| **Embed 5 Pro / Fast** | Cohere | 256-2,048 (Matryoshka) | 128K | See official rate card | Shared embedding space; text/image/PDF retrieval; 100+ languages; released 2026-09-30 00:00 UTC | <a href="https://docs.cohere.com/changelog/embed-v5" rel="nofollow">🔗</a> |
| **EmbeddingGemma 2** | Google DeepMind | 768 (truncation supported) | See modality limits | 🆓 Free weights (Apache 2.0); compute separate | 740M total; modular text, image, audio, video encoders; released 2026-10-06 00:00 UTC | <a href="https://huggingface.co/google/embeddinggemma-2" rel="nofollow">🔗</a> |
| **Mistral Multimodal Embed 1B (Clipstral)** | Mistral AI | 1,024 | See model card | Free weights; license and deployment terms in model card | Multilingual text/image/video embeddings in one shared space; 1B/1.24B variants; released 2026-11-30 00:00 UTC ⭐ | <a href="https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B" rel="nofollow">🔗</a> |
| Gemini Embedding 2 | Google | 3,072 | 8,192 text / 6 images / 120s video / 180s audio | $0.20/1M text tokens; GA 2026-04-22 (`gemini-embedding-2-preview` deprecated 2026-11-06 00:00 UTC ⭐, auto-routing to `gemini-embedding-2`) | First natively multimodal embedding - text, image, video, audio, PDF in one space | - |
| Granite Embedding Multilingual R2 (311M) | IBM | 768 | 32,768 | Free (Apache 2.0) | MTEB Multilingual Retrieval 65.2 (#2 open <500M); 200+ languages; 32K context (64x R1) | <a href="https://huggingface.co/ibm-granite/granite-embedding-311m-multilingual-r2" rel="nofollow">🔗</a> |
| Granite Embedding Multilingual R2 (97M) | IBM | 384 | 32,768 | Free (Apache 2.0) | Best sub-100M multilingual embedder (MTEB 60.3); 200+ languages | <a href="https://huggingface.co/ibm-granite/granite-embedding-97m-multilingual-r2" rel="nofollow">🔗</a> |
| pplx-embed-v1 (4B) | Perplexity | 3,072 | 8,192 | API pay-per-use | MTEB Multilingual leader; web-scale retrieval; contextual variant available | <a href="https://huggingface.co/perplexity-ai/pplx-embed-v1-4b" rel="nofollow">🔗</a> |
| LFM2.5-Embedding-350M | Liquid AI | 1,024 | 8,192 | Free (open-source) | 350M-param bidirectional embedder; 11 languages; best-in-class multilingual; runs on CPU/edge | <a href="https://huggingface.co/LiquidAI/LFM2.5-Embedding-350M" rel="nofollow">🔗</a> |
| LFM2.5-ColBERT-350M | Liquid AI | Per-token vectors | 8,192 | Free (open-source) | First bidirectional ColBERT; word-by-word matching for higher accuracy; 11 languages; runs on CPU/edge | <a href="https://huggingface.co/LiquidAI/LFM2.5-ColBERT-350M" rel="nofollow">🔗</a> |
| ML-Embed-0.6B (CodeFuse) | CodeFuse AI | 1,024 | 8,192 | Free (Apache 2.0) | 3D Matryoshka Learning; multilingual; ICML 2026 paper | <a href="https://huggingface.co/codefuse-ai/ML-Embed-0.6B" rel="nofollow">🔗</a> |
| Qwen3-Embedding-8B | Alibaba / Qwen | 4,096 (flex) | 32K | Free (Apache 2.0) | MTEB leader (70.6); 100+ languages, instruction-aware, flexible dimensions; 0.6B/4B/8B sizes | <a href="https://huggingface.co/Qwen/Qwen3-Embedding-8B" rel="nofollow">🔗</a> |
| jina-embeddings-v5-omni-small | Jina AI / Elastic | 1,024 (Matryoshka 32-1,024) | 32K text; image, video, audio, PDF | API pay-per-use | Multimodal embedding model for text, image, video, audio, and PDF search; frozen v5 text backbone keeps text outputs aligned with v5-text-small | <a href="https://jina.ai/models/jina-embeddings-v5-omni-small/" rel="nofollow">🔗</a> |
| jina-embeddings-v4 | Jina AI | 32–2,048 (flex) | 8,192 | API pay-per-use | Built on Qwen2.5-VL-3B (3.8B); 3 LoRA adapters (query/passage/matching) | <a href="https://huggingface.co/jinaai/jina-embeddings-v4" rel="nofollow">🔗</a> |
| text-embedding-3-small | OpenAI | 1,536 | 8,191 | $0.02/1M tokens | Cost-effective English embeddings | - |
| text-embedding-3-large | OpenAI | 3,072 | 8,191 | $0.13/1M tokens | Highest-quality English retrieval | - |
| Embed v4 | Cohere | 1,536 | 128K | $0.12/1M (text), $0.47/1M (image) | Multimodal text + image RAG | - |
| voyage-4-large | Voyage AI | 256–2,048 (flex) | 32K | $0.12/1M tokens | Best general-purpose + multilingual retrieval; shared embedding space across voyage-4 family | - |
| voyage-code-4 | Voyage AI | 256–2,048 (flex) | 32K | $0.12/1M tokens | Code retrieval built for coding agents; outperforms Cohere Embed v4 and Gemini Embedding 2 on code retrieval; released 2026-08-13 00:00 UTC | - |
| BGE-M3 | BAAI | 1,024 | 8,192 | Free (open-source) | Multi-functional: dense + sparse + ColBERT | <a href="https://github.com/FlagOpen/FlagEmbedding" rel="nofollow">🔗</a> |
| Nomic Embed v2 (MoE) | Nomic AI | 256–768 (flex) | 512 | Free (open-source) | Multilingual, MoE efficiency (305M active) | <a href="https://github.com/nomic-ai/nomic" rel="nofollow">🔗</a> |
| text-embedding-005 | Google (Vertex AI) | 768 | 2,048 | $0.10/1M tokens | GCP-native semantic search | - |

#### Reranking Models

| Model | Developer | Max Tokens | Pricing | Best For | GitHub |
|-------|-----------|-----------|---------|----------|--------|
| **Rerank 5 Pro** | Cohere | 32K | $0.05/1M tokens | Highest-accuracy reranking (`rerank-v5.0-pro`); Context Focus span extraction, calibrated 0-1 relevance scores, 100+ languages; released 2026-10-21 00:00 UTC ⭐ | <a href="https://cohere.com/blog/rerank-5" rel="nofollow">🔗</a> |
| **Rerank 5 Fast** | Cohere | 32K | $0.02/1M tokens | High-throughput low-latency production reranking (`rerank-v5.0-fast`); Context Focus span extraction, 100+ languages; released 2026-10-21 00:00 UTC ⭐ | <a href="https://cohere.com/blog/rerank-5" rel="nofollow">🔗</a> |
| Rerank 4.0 Pro | Cohere | 32K | $1.00/1K queries | High-accuracy domain-specific reranking | - |
| Rerank 4.0 Fast | Cohere | 32K | $0.50/1K queries | Low-latency production reranking | - |
| rerank-2.5 | Voyage AI | 32K | $0.05/1M tokens | Instruction-following, multilingual | - |
| jina-reranker-v3.5 | Jina AI | 131K | API pay-per-use / CC BY-NC 4.0 weights | 0.6B listwise reranker; BEIR 63.20 nDCG@10, beats Qwen3-Reranker-4B at ~7x fewer params; 1.22-1.56x faster than v3; released 2026-07-27 00:00 UTC | <a href="https://jina.ai/models/jina-reranker-v3.5/" rel="nofollow">🔗</a> |
| Qwen3-Reranker-4B | Alibaba / Qwen | 32K | Free (Apache 2.0) | MTEB-R 69.76, MMTEB-R 72.74; 100+ languages; instruction-following | <a href="https://huggingface.co/Qwen/Qwen3-Reranker-4B" rel="nofollow">🔗</a> |
| BGE Reranker v2-m3 | BAAI | 8,192 | Free (open-source) | Open-source cross-encoder reranking | <a href="https://github.com/FlagOpen/FlagEmbedding" rel="nofollow">🔗</a> |
| Jina Reranker v2 | Jina AI | 8,192 | API pay-per-use | Multilingual, long-context reranking | - |

Reranking scores candidate documents relative to a query; it does not replace corpus embeddings. Compare supported document length, query billing, batch size, and relevance on your corpus before interpreting a public retrieval score.

### Video Generation Models 🎬

Text-to-video and image-to-video generation models for creating short clips from prompts. The field moves fast, and resolutions, durations, and pricing change often. *Specs as of November 2026.*

| Model | Developer | Resolution | Duration | Pricing | Open Source | Best For | GitHub |
|-------|-----------|-----------|---------|---------|-------------|----------|--------|
| Veo 3.1 | Google DeepMind | 1080p | Up to 8s (extendable) | ~$0.20–$0.40/s | No | Native 48kHz audio + video, realistic physics; only model with synced dialogue | - |
| **Gemini Omni 1.1 Flash** | Google DeepMind | 1080p | Public preview | $0.10/s | No | High-quality video generation + conversational editing; text/image/video input; released 2026-06-30 | - |
| Seedance 2.0 | ByteDance | 1080p | Up to 16s | API pay-per-use | No | #1 Artificial Analysis leaderboard (Elo 1213, June 2026); accepts 9 images + 3 clips + 3 audio | - |
| Luma Ray3.14 | Luma AI | Up to 1080p | Up to 10s | $29–$99/mo | No | Native 1080p, 4× faster at 720p vs Ray2, 3× lower cost | - |
| LTX-2 | Lightricks | Up to 4K | Up to 20s @ 50fps | Free (open-source; commercial license for >$10M ARR) | Yes (Apache 2.0) | First open-source 4K audio+video sync model, 19B DiT params, runs on consumer GPU | <a href="https://github.com/Lightricks/LTX-Video" rel="nofollow">🔗</a> |
| **FLUX 3** | Black Forest Labs | 1080p (FHD 1920x1088) | Up to 20s @ 24fps | API pay-per-use | No (open weights planned) | First BFL video model: synchronized multilingual speech with lipsync, keyframe control, video continuation (up to 15s), draft enhance; launched 2026-08-04 | - |
| Runway Gen-4 / Gen-4.5 | Runway | Up to 4K | Up to 16s | $12–$76/mo; Team Plan 6,900 credits/seat | No | Professional creative workflows; Runway Ads (2026-10-30 00:00 UTC ⭐), App Studio with GitHub sync (2026-10-21 00:00 UTC ⭐), GPT Image 2.6 Flare integration (2026-11-09 00:00 UTC ⭐), Adobe Premiere Pro / After Effects plugins, MCP workflow support | <a href="https://runway.com/changelog" rel="nofollow">🔗</a> |
| Kling 3.0 | Kuaishou | 1080p | Up to 15s | Free / $5.99–$66/mo | No | Multi-Shot Storyboard, best value-for-money; released 2026-02-04 | - |
| Pika 2.0 | Pika Labs | 1080p | Up to 5s | Free / $8–$58/mo | No | Social media, creative effects | - |
| MiniMax Video-01 | MiniMax | 720p | Up to 6s | ~$0.40/video | No | Strong text-motion responsiveness | - |
| HunyuanVideo | Tencent | 720p–2K | Up to 16s | Free (self-host; ~60GB VRAM) | Yes (Apache 2.0) | High per-frame fidelity, long clips | <a href="https://github.com/Tencent/HunyuanVideo" rel="nofollow">🔗</a> |
| Wan 2.2 (14B) | Alibaba | 480p–1080p | Up to 10s | ~$0.10–$0.30/clip (API) | Yes (Apache 2.0) | Motion quality, VBench #1 benchmark | <a href="https://github.com/Wan-Video/Wan2.1" rel="nofollow">🔗</a> |
| **MiniMax Hailuo 2.3** | MiniMax | 1080p | Up to 10s | API pay-per-use | No | Released 2026-06-22; successor to Hailuo 02 | - |
| **MiniMax H3** | MiniMax | 768p (open weights); up to 2K (API) | Up to 15s | API pay-per-use; open weights 🆓 Free | Yes (MiniMax H3 Community License) | Open omni-modal 33B model: text/image/video/audio context, native 32kHz stereo audio, dialogue in 11 languages, FL2VA + Ref2VA checkpoints; open-sourced 2026-08-03 | <a href="https://huggingface.co/MiniMaxAI/MiniMax-H3" rel="nofollow">🔗</a> |
| **MiniMax Hailuo 02** | MiniMax | 1080p | Up to 10s | API pay-per-use | No | 3x params vs predecessor, 4x training data, best complex instruction adherence; #2 Artificial Analysis Video Arena; released 2026-06-20 | - |
| **Kling 3.0 Turbo** | Kuaishou | 480p–720p | 1–15s preview | Free / paid | No | Fast-preview mode for rapid iteration; released 2026-06-17 | - |
| **Grok Imagine Video 1.5** | xAI | 720p | Up to 15s | $0.06/s ($4.20/min at 720p) | No | #1 Image-to-Video Arena leaderboard (Elo 1,473); native audio+video sync; Fast variant 25s for 6s clip; GA 2026-06-16 | - |
| **HappyHorse-1.0** | Alibaba (ATH) | 1080p | Up to 5s | Free (open-source) | Yes (open-source) | #1 on Artificial Analysis video leaderboard; unified Transformer; simultaneous audio/video; 15B params; API coming 2026-04-30 | <a href="https://github.com/Alibaba-ATH/HappyHorse" rel="nofollow">🔗</a> |
| **Seedance 2.1** | ByteDance | 1080p | Up to 16s | API pay-per-use | No | Sharper motion, tighter character consistency; available on Atlas Cloud Day 0 | - |
| **Seedance 2.5** | ByteDance | 4K (10-bit color) | Up to 30s (beta long-video mode to 180s) | API pay-per-use | No | Up to 50 mixed references (vs 15 on 2.0); joint audio-video generation in shared latent space; region editing; ~20% better prompt adherence than 2.0; released 2026-07-31; API on Volcano Engine/BytePlus ModelArk from early August 2026 | - |
| **Microsoft Mirage** | Microsoft Research | - | - | Free (research) | Research | Video world model with persistent spatial memory; 10.57x faster generation; built on Wan2.2 | <a href="https://github.com/microsoft/mirage" rel="nofollow">🔗</a> |
| **MoVerse** | Academic/MSFT | - | - | Free (research) | Research | Real-time video world model; panoramic Gaussian scaffold; 8 FPS on RTX 4090 | - |
| **Echo-Infinity** | JD/Echo Team | - | 24h+ rollouts | Free (research) | Research | Real-time infinite video generation; learnable evolving memory; 1.3M+ frames | <a href="https://github.com/Echo-Team-Joy-Future-Academy-JD/Echo-Infinity" rel="nofollow">🔗</a> |
| **JoyAI-Echo** | JD | Up to 1080p | Minute-level | Free (research) | Research | Multi-shot audio-video generation; 7.5x speedup via DMD distillation | <a href="https://github.com/jd-opensource/joyai-echo" rel="nofollow">🔗</a> |
| Mochi 1 | Genmo | 480p | Up to 5.4s @ 30fps | Free (open-source) | Yes (Apache 2.0) | High-quality open text-to-video | <a href="https://github.com/genmoai/mochi" rel="nofollow">🔗</a> |
| CogVideoX | Zhipu AI / Tsinghua | 720p | ~6s | Free (open-source) | Yes (Apache 2.0) | Image-to-video quality, LoRA fine-tuning | <a href="https://github.com/THUDM/CogVideo" rel="nofollow">🔗</a> |

**Availability:** Sora's API shut down on 2026-09-24 00:00 UTC; the Omni preview endpoint was deprecated on 2026-09-30 00:00 UTC, with GA `gemini-omni-1.1-flash` available. Runway added Seedance 2.5 Draft (2026-10-02), App Studio (2026-10-21 00:00 UTC ⭐), Runway Ads (2026-10-30 00:00 UTC ⭐), and GPT Image 2.6 Flare (2026-11-09 00:00 UTC ⭐). Resolution, upscaling, audio, duration, and billing units differ by model. <a href="https://elevenlabs.io/docs/changelog" rel="nofollow">🔗</a> <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> <a href="https://runway.com/changelog" rel="nofollow">🔗</a>.

### Speech & TTS Models 🔊

Text-to-speech (TTS) and speech-to-text (STT / ASR) models for voice generation, transcription, and real-time audio. *Prices rechecked 2026-12-03.*

#### Speech Quality & Preference Evaluations

Preference rankings change as models and samples change. Use the live leaderboard for its current ranking and confidence intervals rather than treating the previous September snapshot as current.

| Evaluation | What it measures | Source |
|------------|------------------|--------|
| Artificial Analysis speech arena | Blind listener preference, with separate latency/speed measurements | <a href="https://artificialanalysis.ai/text-to-speech/models" rel="nofollow">🔗</a> |
| Hume VoiceEQ | Voice quality across multiple human qualities | <a href="https://www.hume.ai/blog/newly-released-google-s-gemini-3-8-flash-tts-tops-hume-s-real-world-voiceeq-leaderboard" rel="nofollow">🔗</a> |
| Hume voice controllability | Whether requested voice directions are followed | <a href="https://www.hume.ai/blog/introducing-the-hume-voice-controllability-leaderboard" rel="nofollow">🔗</a> |

Gemini 3.8 Flash TTS was added to Hume's September evaluation. These leaderboards measure different outcomes; do not combine their ranks into one score.

#### Text-to-Speech (TTS) - Proprietary & API

| Model | Developer | Languages | Real-time | Open Source | Pricing | Best For | GitHub |
|-------|-----------|-----------|----------|-------------|---------|----------|--------|
| **Mistral Voxtral Mini TTS 3** | Mistral AI | 35+ | Yes | No | $13.00 / 1M chars | Expressive multilingual TTS (`voxtral-mini-tts-2610`); released 2026-10-20 00:00 UTC ⭐ | <a href="https://docs.mistral.ai/resources/release-notes" rel="nofollow">🔗</a> |
| **Grok Voice 3.0** | xAI | 20+ | Yes (full-duplex) | No | $0.08/min ($4.80/hr) | Speech-to-speech voice agent API (`grok-voice-3.0`) with tool calling and WebSearch; released 2026-10-14 00:00 UTC ⭐ | <a href="https://x.ai/news/grok-voice-3" rel="nofollow">🔗</a> |
| **Seed Audio 1.5** | ByteDance / Seed | 30+ | No | No | See Dreamina/official platform | Audio creation from text, audio, and video references; dubbing, multi-track separation, and clips up to six minutes; released 2026-11-30 00:00 UTC ⭐ | <a href="https://seed.bytedance.com/en/blog/introducing-seed-audio-1-5-audio-creation-for-professional-production" rel="nofollow">🔗</a> |
| **Eleven v4 / v4 Turbo** | ElevenLabs | 90+ | Yes (Turbo) | No | See current rate card | Expressive speech and cloning; Turbo low-latency voice-agent model; 2026-09-28 00:00 UTC | <a href="https://elevenlabs.io/docs/changelog/2026/9/28" rel="nofollow">🔗</a> |
| **Gemini 3.8 Flash TTS / Flash-Lite TTS** | Google | See voice catalog | Yes | No | Text/audio-token pricing, not characters | GA 2026-09-22 00:00 UTC; Voices endpoint | <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> |
| **Sonic-3.5** | Cartesia | 42 | Yes (sub-90ms) | No | See Cartesia pricing | Fastest, most natural production Cartesia TTS model; GA in 2026 changelog | <a href="https://docs.cartesia.ai/build-with-cartesia/tts-models/latest" rel="nofollow">🔗</a> |
| **Sonic-3.6** | Cartesia | 44 | Yes | No | See Cartesia pricing | September 2026 preference result; adds Odia and Urdu, better accent adherence for instant clones, locale-aware date/time/number pronunciation; GA (graduated from preview within a week) | <a href="https://www.cartesia.ai/blog/sonic-3.6" rel="nofollow">🔗</a> |
| **Eleven v3 Conversational** | ElevenLabs | 70+ | Yes | No | Subscription / API | Real-time conversational speech model for expressive voice agents; released 2026-09 | <a href="https://elevenlabs.io/docs/changelog" rel="nofollow">🔗</a> |
| **Gemini 3.1 Flash TTS** | Google | 70+ | Yes | No | Text/audio token billing; see Google rate card | Audio tags for granular style/pace control, SynthID watermarking | - |
| **Realtime TTS-2** (Research Preview) | Inworld AI | 100+ | Yes | No | $25–$35 / 1M chars | Realtime conversation, cross-lingual voice identity, emotional perception | - |
| **Sonic 4** | Cartesia | 40+ | Yes | No | ~$46.70 / 1M chars | Sonic 4 Turbo ~40ms TTFA (May 2026); 40+ languages, 95% world pop; instant 3s voice clone | - |
| **Realtime TTS 1.5 Max** | Inworld AI | 100+ | Yes | No | $35 / 1M chars | Realtime conversational agents, low latency + low cost | - |
| **Eleven v3** | ElevenLabs | 70+ | No | No | Subscription / API (up to 55% price cut May 2026) | Most expressive TTS, inline audio tags `[whispers]`, `[laughs]`, multi-speaker dialogue | - |
| **Eleven Flash v2.5** | ElevenLabs | 32 | Yes (~75ms) | No | Subscription / API | Ultra-fast real-time, same voice library as offline | - |
| **Eleven Multilingual v2** | ElevenLabs | 30 | Yes | No | Subscription / API | Emotionally-aware multilingual synthesis | - |
| **gpt-4o-mini-tts** | OpenAI | 50+ | Yes | No | $0.60 / $12 per 1M (in/out) | Natural-language voice steering, 13 built-in voices | - |
| **GPT-Realtime-2** | OpenAI | - | Yes | No | - | Speech-to-speech with GPT-5-class reasoning, tool calls, interruptions - released 2026-05-07 | - |
| **gpt-realtime** | OpenAI | - | Yes | No | $32 / $64 per 1M audio input/output tokens; $0.40 cached input | GA speech-to-speech model with tool calling, remote MCP, image input, and SIP; released 2026-11-20 00:00 UTC ⭐ | <a href="https://openai.com/index/introducing-gpt-realtime/" rel="nofollow">🔗</a> |
| **GPT-Realtime 2.1 / 2.1-mini** | OpenAI | - | Yes | No | - | Newer Realtime API speech-to-speech models with function calling, MCP servers, and SIP; shipped 2026-07-06 | <a href="https://platform.openai.com/docs/guides/realtime" rel="nofollow">🔗</a> |
| **gpt-realtime-mini** | OpenAI | - | Yes | No | - | Cost-efficient speech-to-speech | - |
| **GPT-Live-1 / 1 mini** | OpenAI | - | Yes (full-duplex) | No | ChatGPT tiers; API $0.05/min for the voice layer (backend model billed separately) | Full-duplex voice model that listens while speaking and delegates reasoning to a backend model (e.g. GPT-6 Astra or Codex); ChatGPT launch 2026-07-08; **API GA 2026-09-10 00:00 UTC** with custom voices, tone/pace mirroring, language and response-length controls, and telephony support | <a href="https://openai.com/index/introducing-gpt-live/" rel="nofollow">🔗</a> |
| **gpt-audio-mini** | OpenAI | - | Yes | No | - | Cost-efficient audio generation | - |
| **OpenAI TTS / TTS HD** | OpenAI | 57 | Yes | No | $15 / $30 per 1M chars | Enterprise, seamless GPT integration | - |
| **Grok TTS** | xAI | 25+ | Yes | No | $15.00 / 1M chars | Speech tags, 80+ voices, SOC 2 / HIPAA compliant | - |
| **Deepgram Aura-2** | Deepgram | 7 | Yes (~90–200ms) | No | $0.030 / 1K chars ($30/1M) | Enterprise voice agents, unified STT+TTS stack, on-prem deployment | - |
| **Hume Octave 2** | Hume AI | 11+ | Yes (~100–200ms) | No | Varies (contact sales) | Emotional intelligence, voice conversion, phoneme editing | - |
| **Supertonic 3** | Supertone | 31 | Yes | No | Subscription / API | Fast, cost-efficient multilingual narration | - |
| **Lightning V3.1 / V3.2** | Smallest.ai | 15 | Yes | No | Pay-as-you-go | Conversational TTS, MOS 3.89, auto language detection, mid-sentence switching | - |
| **StepAudio 2.5 Realtime** | StepFun | Chinese, English | Yes | No | - | End-to-end real-time speech LLM, paralinguistic comprehension, persona RLHF | - |
| **MAI-Voice-2** | Microsoft | 15 | Yes | No | API (Foundry) | Most expressive Microsoft TTS; granular emotion control (whisper/sad/etc.); 15 languages; custom voice from 5-60s clip; released 2026-06-02 | - |
| **Higgs Audio v3 TTS** | Boson AI | 100+ | Yes | No | API / free (self-host) | Voice chat optimized; inline emotion/style/prosody tags; zero-shot voice cloning; released 2026-06-04 | <a href="https://huggingface.co/bosonai/higgs-audio-v3-tts" rel="nofollow">🔗</a> |
| **MiniMax Speech 2.8** | MiniMax | 40+ | Yes | No | API pay-per-use | Native sound tags, high-fidelity cloning, studio-grade clarity; introduced 2026-01-23 00:00 UTC | <a href="https://www.minimax.io/news/minimax-speech-28" rel="nofollow">🔗</a> |
| **MiniMax Speech-01-HD** | MiniMax | 17 | Yes | No | API | 300+ pre-built voices; high-fidelity voice cloning from 10s audio; released 2026-06-19 | - |
| **Qwen-Audio-3.0-TTS (Flash / Plus)** 🇨🇳 | Alibaba | 16 (+20 Chinese dialects) | Yes (Flash ~300ms) | No | $27.59 / 1M chars (Plus) | Hosted via Alibaba Cloud Model Studio; led AA provider-voices arena at launch; natural-language style + tag control; released 2026-07-20 00:00 UTC | <a href="https://www.alibabacloud.com/blog/qwen-audio-3-0-tts-more-multilingual-easier-to-direct_603379" rel="nofollow">🔗</a> |
| **Deepgram Flux TTS** | Deepgram | English | Yes | No | $45 / 1M chars ($0.045/1K; standard pricing from 2026-09-13, free trial ended) | Conversation-native TTS for voice agents; cross-turn context, barge-in aware; on-prem, HIPAA/SOC 2; GA 2026-08-12 00:00 UTC | <a href="https://deepgram.com/product/text-to-speech/flux" rel="nofollow">🔗</a> |
| **Simba 3.2** | SpeechifyAI | English (multilingual planned) | Yes (streaming-native) | No | $6–$10 / 1M chars | Streaming flagship; instant voice cloning; SSML prosody; topped AA Speech Arena July 2026; API release 2026-07-08 00:00 UTC | <a href="https://speechify.ai/blog/simba-3-2-streaming-model" rel="nofollow">🔗</a> |
| **Stability Audio 3.0** | Stability AI | Music/SFX | Yes (small/medium OSS) | Yes (small/medium, Apache 2.0) | Free (small/medium OSS weights); commercial via API |Professional-grade music >6 min, open-weight small/medium variants | <a href="https://techcrunch.com/2026/05/20/stability-ai-release-a-new-audio-model-that-can-create-six-minute-songs/" rel="nofollow">🔗</a> |

#### Text-to-Speech (TTS) - Open Source & Self-Hostable

Models with downloadable weights for local inference, fine-tuning, or air-gapped deployment. *Prices rechecked 2026-12-03.*

| Model | Developer | Params | Languages | Real-time | License | Best For | GitHub |
|-------|-----------|--------|-----------|----------|---------|----------|--------|
| **VibeVoice-Realtime-0.5B** | Microsoft | 0.5B | English (9 experimental) | Yes (~300ms) | MIT | Streaming TTS, 10-min robust generation, Qwen2.5 base, <300ms TTFA | <a href="https://github.com/microsoft/VibeVoice" rel="nofollow">🔗</a> |
| **Qwen3-TTS** 🇨🇳 | Alibaba | - | 10 | Yes (streaming) | Apache 2.0 | Voice design, voice cloning, instruction control, multilingual | <a href="https://github.com/QwenLM/Qwen3-TTS" rel="nofollow">🔗</a> |
| **Sesame CSM** | Sesame AI Labs | - | English | Yes | Free | Conversational, emotionally expressive (4.7 MOS) | <a href="https://github.com/SesameAILabs/csm" rel="nofollow">🔗</a> |
| **Chatterbox Multilingual v3** | Resemble AI | 0.5B (Llama backbone) | 25 | Yes | MIT | PerTh watermarking, improved speaker similarity, released 2026-06-10 | <a href="https://github.com/resemble-ai/chatterbox" rel="nofollow">🔗</a> |
| **MisoTTS** | Miso Labs | 8B | - | Yes | Modified MIT | Emotive TTS, RVQ scales vocabulary, conditions on text + audio, released 2026-06-03 | <a href="https://huggingface.co/miso-labs/misoTTS" rel="nofollow">🔗</a> |
| **ZONOS2** | Zyphra | 8B MoE | Multilingual | Yes | Apache 2.0 | First open-source MoE TTS, multilingual + code-switched, zero-shot voice cloning, ECAPA-TDNN speaker embeddings, released 2026-06-12 | <a href="https://huggingface.co/Zyphra/zonos-2" rel="nofollow">🔗</a> |
| **Mistral Voxtral TTS** | Mistral AI | 4B | 9 | Yes | CC BY-NC 4.0 | 70ms latency, voice cloning from 3s audio, released 2026-06-18 | <a href="https://mistral.ai/news/voxtral-tts" rel="nofollow">🔗</a> |
| **dots.tts** | RedNote (Xiaohongshu) | 2B | - | Yes | Apache 2.0 | Fully continuous AR TTS, 48kHz AudioVAE, no discrete tokens, released 2026-06 | <a href="https://github.com/rednote-hilab/dots.tts" rel="nofollow">🔗</a> |
| **Kokoro-82M** | Kokoro | 82M | - | Yes | Apache 2.0 | Ultra-lightweight on-device TTS | <a href="https://huggingface.co/hexgrad/Kokoro-82M" rel="nofollow">🔗</a> |
| **MOSS-TTS-Nano** | Fudan NLP | - | - | Yes | Apache 2.0 | Nano-scale TTS for edge deployment | <a href="https://github.com/OpenMOSS/MOSS-TTS" rel="nofollow">🔗</a> |
| **IndexTTS-2** | IndexTeam | - | - | Yes | Apache 2.0 | Precise duration control + emotion for video dubbing | <a href="https://github.com/index-tts/index-tts" rel="nofollow">🔗</a> |
| **Fish Audio S2 Pro** | Fish Audio | - | 80+ | Yes | Free (self-host) / API | High-fidelity cloning, studio-grade clarity | <a href="https://github.com/fishaudio/fish-speech" rel="nofollow">🔗</a> |
| **Stability Audio 3.0** (small/medium) | Stability AI | — | Music/SFX | Yes | Apache 2.0 | Professional-grade music >6 min, open-weight small/medium variants | <a href="https://techcrunch.com/2026/05/20/stability-ai-release-a-new-audio-model-that-can-create-six-minute-songs/" rel="nofollow">🔗</a> |

A downloadable TTS checkpoint may use a non-commercial or custom license. Confirm both weight and voice-data permissions, runtime support, language coverage, and measured memory before describing it as production-ready or cost-free.

#### Speech-to-Text (STT / ASR)

| Model | Developer | Languages | Real-time | Open Source | Pricing | Best For | GitHub |
|-------|-----------|-----------|----------|-------------|---------|----------|--------|
| **ElevenLabs Scribe v3 / Scribe v3 Live** | ElevenLabs | 90+-102 | Yes (Live) | No | $0.20/hr batch / $0.22/hr live | Next-generation multilingual batch (`scribe_v3`) and realtime (`scribe_v3_live`) ASR; 50% price cut over v2; released 2026-11-10 00:00 UTC ⭐ | <a href="https://elevenlabs.io/blog/introducing-scribe-v3" rel="nofollow">🔗</a> |
| **Mistral Voxtral Transcribe 3 (Mini / Small / Realtime)** | Mistral AI | 50+ | Yes (Realtime) | No | From $0.003/min | Batch and streaming ASR, diarization, context biasing, and audio up to 60 minutes; released 2026-12-01 00:00 UTC ⭐ | <a href="https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive" rel="nofollow">🔗</a> |
| **Scribe v2 Medical** | ElevenLabs | See model docs | API | No | See rate card | Medical-vocabulary transcription; GA 2026-09-11 00:00 UTC | <a href="https://elevenlabs.io/docs/changelog" rel="nofollow">🔗</a> |
| **Nova-3 Pharma** | Deepgram | English | Yes (batch/streaming) | No | See rate card | Pharmaceutical vocabulary; released 2026-09-17 00:00 UTC | <a href="https://developers.deepgram.com/changelog" rel="nofollow">🔗</a> |
| **Ink-2** | Cartesia | 40+ | Yes (~100ms) | No | Credit-based | Real-time transcription model paired with Sonic-3.5 for voice-agent workflows; launched 2026-06-30 00:00 UTC | <a href="https://www.cartesia.ai/launch" rel="nofollow">🔗</a> |
| **Gemini 3.5 Transcribe** | Google | 85+ | Yes (live variant) | No | $2.00 / 1M input audio + $12.00 / 1M output text | "Most precise STT yet"; 2.6% avg WER (non-streaming), diarization + word-level timestamps; separate `gemini-3.5-transcribe` (unary) and `gemini-3.5-transcribe-live` (WebSocket); powers Gboard Rambler and Chrome extension; released 2026-08-26 00:00 UTC | <a href="https://ai.google.dev/gemini-api/docs/models/gemini-3.5-transcribe" rel="nofollow">🔗</a> |
| **Muse Voice Transcribe** | Meta Superintelligence Labs | 25 verified (70+ trained) | Yes (adaptive delay) | No (closed weights) | $3.00 / 1K audio minutes ($0.18/hr) | First Meta real-time audio perception model; native streaming ASR + 20+ speaker diarization + endpointing in a single model; 3.1% WER on Artificial Analysis streaming STT (rank #1); powers Fn-key dictation in Meta AI Mac and voice input in Muse Code; released 2026-09-01 00:00 UTC | <a href="https://research.meta.ai/blog/introducing-muse-voice-transcribe" rel="nofollow">🔗</a> |
| **MAI-Transcribe-1.5** | Microsoft | 43 | Yes | No | API (Foundry) | SOTA on FLEURS; #3 Artificial Analysis; 5x faster than Gemini 3.1; keyword biasing; 1hr audio in <15s; released 2026-06-02 | - |
| **Cohere Transcribe** | Cohere | 14 | No | Yes (Apache 2.0) | Free (self-host) / Model Vault | #1 HuggingFace Open ASR Leaderboard (5.42% WER); 2B Conformer; released 2026-03-26 | <a href="https://huggingface.co/CohereLabs/cohere-transcribe-03-2026" rel="nofollow">🔗</a> |
| **VibeVoice-ASR-7B** | Microsoft | 50+ | Yes (~15s for 60min audio) | Yes (MIT) | Free (self-host) | 60-min single-pass ASR; speaker diarization + timestamps; 50+ languages; structured Who/When/What output; released 2026-01-21; HuggingFace transformers integration 2026-03-06 | <a href="https://github.com/microsoft/VibeVoice" rel="nofollow">🔗</a> |
| **Cohere Transcribe v2** | Cohere | 14 | Yes | Yes (Apache 2.0) | Free (self-host) | Real-time streaming STT; open-source; released 2026-05 | <a href="https://huggingface.co/CohereLabs/cohere-transcribe-03-2026" rel="nofollow">🔗</a> |
| **Gladia Solaria-3** | Gladia | 5 (EU) | Yes | No | API | #1 on business audio; optimized for noisy/real-world European languages; released 2026-06-10 | - |
| **Speechmatics Melia** | Speechmatics | 55+ | Yes (preview) | No | From $0.129/hr (credit-based billing since 2026-08-01) | Code-switching across 55+ languages; lowest-priced Speechmatics model; released 2026-06-17 | - |
| **Voxtral Realtime** | Mistral AI | 13 | Yes | Yes (Apache 2.0) | Free (self-host) | Natively streaming ASR; 480ms delay matches Whisper quality; 4B params; released 2026-02 | <a href="https://huggingface.co/mistralai/Voxtral-Realtime" rel="nofollow">🔗</a> |
| **Soniox v5 Async** | Soniox | - | No | No | API | Structured speech-to-text; speaker separation; language IDs; normalized structured entities; released 2026-06-11 | - |
| **NVIDIA Nemotron 3.5 ASR Streaming 0.6B** | NVIDIA | 40 | Yes | Yes (Apache 2.0) | Free (self-host) / API | 40 language-locales; language-ID prompt conditioning; punctuation/capitalization; released 2026-06-04 | <a href="https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b" rel="nofollow">🔗</a> |
| **Gnani Prisma v2.5** | Gnani AI | 9 (Indian) | Yes | No | API | #1 in 8/9 Indian languages on real-world benchmarks; 15% lower WER for rural Hindi; 14M hours training data; released 2026-06-19 | - |
| **Grok Voice Transcribe 2.0** | xAI | 25+ | Yes | No | $0.10/hr (batch) / $0.20/hr (streaming) | Current slug grok-voice-transcribe-2.0; 1.0 retired 2026-10-02 and routes to 2.0 at the same rate | - |
| **Whisper large-v3** | OpenAI | 100+ | No | Yes (MIT) | $0.006/min (API) | Open-source multilingual baseline | <a href="https://github.com/openai/whisper" rel="nofollow">🔗</a> |
| **GPT-4o Transcribe** | OpenAI | 50+ | Yes | No | $0.006/min | High-accuracy managed STT | - |
| **GPT-4o-mini-transcribe** | OpenAI | 50+ | Yes | No | $0.003/min | Cost-efficient managed STT | - |
| **Deepgram Nova-3** | Deepgram | 36+ | Yes | No | $0.0043/min | Ultra-low latency, production STT | - |
| **Deepgram Nova-3 Fast** | Deepgram | 36+ | Yes | No | - | Lowest-latency Deepgram tier | - |
| **AssemblyAI Universal-2** | AssemblyAI | Multilingual | Yes | No | $0.0025/min | Accurate, feature-rich transcription | - |
| **AssemblyAI Universal-3.5 Pro** | AssemblyAI | 18 | Yes | No | $0.45/hr (realtime) | Flagship STT; 4.1% WER on AA-WER Streaming (~0.4s to first final); turn-by-turn agent context without reconnect; default model since 2026-08-07 00:00 UTC | - |
| **Inworld AI Multilingual Streaming** | Inworld AI | Multilingual | Yes | No | API | Real-time multilingual STT for voice agents; launched May 7, 2026 alongside Universal-3 Pro | - |
| **ElevenLabs Scribe v2** | ElevenLabs | 90+ | Yes | No | - | State-of-the-art transcription, word-level timestamps, diarization | - |
| **ElevenLabs Scribe v2 Realtime** | ElevenLabs | 90+ | Yes (~150ms) | No | - | Live transcription, ultra-low latency | - |
| **Grok STT** | xAI | 25+ | Yes | No | $0.10/hr (batch) / $0.20/hr (streaming) | Entity recognition (medical/legal/financial), diarization, multichannel, SOC 2 / HIPAA | — |

#### TTS Pricing Comparison (Per 1M Characters)

Do not convert token- or minute-based speech prices into a fixed character price without stating a workload assumption. Voice subscriptions and model API rates are separate products.

| Provider/model | Billing unit | Current rate source |
|----------------|--------------|---------------------|
| Mistral Voxtral Mini TTS 3 | $13.00 per 1M characters | <a href="https://docs.mistral.ai/resources/release-notes" rel="nofollow">🔗</a> |
| OpenAI tts-1 / tts-1-hd | Characters | <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a> |
| OpenAI GPT audio/TTS models | Input text and output audio tokens | <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a> |
| Gemini 3.8 TTS family | Text input and audio output tokens | <a href="https://ai.google.dev/gemini-api/docs/pricing" rel="nofollow">🔗</a> |
| Eleven v4 family | Plan credits and model-specific API usage | <a href="https://elevenlabs.io/pricing" rel="nofollow">🔗</a> |
| Cartesia Sonic 3.6 | Plan credits and usage allowance | <a href="https://cartesia.ai/pricing" rel="nofollow">🔗</a> |
| Deepgram TTS | Model-specific character charges | <a href="https://deepgram.com/pricing" rel="nofollow">🔗</a> |
| Self-hosted speech checkpoints | Hardware time and operating cost | Check the checkpoint's license and runtime |
| **VibeVoice-Realtime** (vibevoice-realtime-0.5b) | Historical per-1M-character price (2026-09-13): Free; languages English (9 experimental); streaming ✅ | — |
| **SpeechifyAI** (simba-3.2) | Historical per-1M-character price (2026-09-13): $6–$10; languages English; streaming ✅ | — |
| **Deepgram** (flux-tts) | Historical per-1M-character price (2026-09-13): $45 (free trial ended 2026-09-12); languages English; streaming ❌ | — |
| **Inworld** (realtime-tts-1.5-max) | Historical per-1M-character price (2026-09-13): $35; languages 100+; streaming ✅ | — |
| **ElevenLabs** (flash-v2.5) | Historical per-1M-character price (2026-09-13): ~$60 (effective); languages 32; streaming ✅ | — |

For a cost comparison, measure the same generated duration, language, voice, and latency target, then include retries and any voice-cloning charges.

#### Use-Case Recommendations

| Use Case | Top Picks |
|----------|-----------|
| **Real-time voice agents** | Grok Voice 3.0 ($0.08/min speech-to-speech), ElevenLabs Scribe v3 Live ($0.22/hr), Mistral Voxtral Mini Transcribe Realtime 3 ($0.008/min), Cartesia Sonic-3.6/3.5 (sub-90ms), Ink-2 (~100ms STT), Muse Voice Transcribe (3.1% WER, $0.18/hr) |
| **Long-form narration / audiobooks** | ElevenLabs v4 / v3, Mistral Voxtral Mini TTS 3 ($13/1M chars), Gemini 3.8 / 3.1 Flash TTS, Fish Audio S2 Pro |
| **Multilingual content** | ElevenLabs Scribe v3 (90+-102 STT), Gemini 3.1 Flash TTS (70+), ElevenLabs v4 (90+), Fish Audio S2 Pro (80+), Mistral Voxtral 3 (35+ TTS / 50+ STT) |
| **Emotional fidelity** | Hume Octave 2 (reads for meaning), ElevenLabs v4 / v3 (audio tags), Fish Audio S2 Pro |
| **On-device / low cost** | Kokoro-82M, MOSS-TTS-Nano, Qwen3-TTS (0.6B), Voxtral TTS (4B), VibeVoice-Realtime (0.5B) |
| **Video dubbing (duration control)** | IndexTTS-2 (precise duration control + emotion) |
| **Enterprise / compliance** | Deepgram Aura-2 (on-prem, HIPAA), Grok TTS (SOC 2 / HIPAA) |
| **Open-source production** | Fish Audio S2 Pro, MOSS-TTS-v1.5, IndexTTS-2, Chatterbox Multilingual v3, ZONOS2 |

For live agents, test turn detection, interruption handling, and first-audio latency. For narration, test long-form stability and pronunciation. For cloning, evaluate speaker similarity separately from naturalness. Recent candidates include ElevenLabs Scribe v3, Mistral Voxtral 3, Grok Voice 3.0, Eleven v4 Turbo, and Gemini 3.8 TTS; leaderboard preference alone is insufficient.

### AI Safety & Guardrails 🛡️

Tools and frameworks for detecting unsafe content, preventing prompt injection, validating outputs, and enforcing policy compliance in LLM-powered applications. *Rechecked 2026-12-03.*

| Tool | Developer | Type | Open Source | Pricing | Best For | GitHub |
|------|-----------|------|-------------|---------|----------|--------|
| Llama Guard 3 | Meta | Safety classifier (8B LLM) | Yes (Meta license) | Free / ~$0.02/1M tokens (API) | Input/output safety classification, 8 languages | <a href="https://github.com/meta-llama/PurpleLlama" rel="nofollow">🔗</a> |
| LlamaFirewall | Meta | Agent security framework | Yes (permissive) | Free | Real-time agent guardrails: Prompt Guard injection/jailbreak detection, alignment checking, CodeShield insecure-code filtering | <a href="https://github.com/meta-llama/PurpleLlama" rel="nofollow">🔗</a> |
| NeMo Guardrails | NVIDIA | Programmable guardrail toolkit (Colang DSL) | Yes (Apache 2.0) | Free | Dialog safety, policy enforcement, LangChain-native; latest v0.23; repo moved to NVIDIA-NeMo/Guardrails | <a href="https://github.com/NVIDIA-NeMo/Guardrails" rel="nofollow">🔗</a> |
| OpenAI Privacy Filter | OpenAI | PII detection & redaction | Yes (Apache 2.0) | Free (OSS) | Detects & redacts personal info in text | <a href="https://openai.com/index/introducing-openai-privacy-filter/" rel="nofollow">🔗</a> |
| Guardrails AI | Guardrails AI | Python validator framework | Yes | Free (OSS) | Output validation, PII detection, hallucination guards | <a href="https://github.com/guardrails-ai/guardrails" rel="nofollow">🔗</a> |
| Amazon Bedrock Guardrails | AWS | Managed safety layer | No | Pay-per-use (AWS) | AWS-native, zero-ops compliance and content filtering | - |
| ShieldGemma 2 | Google | Safety classifier (open weights) | Yes (open weights) | Free | Text safety (2B/9B/27B), image safety (4B) | - |
| LLM Guard ⚠️ | Protect AI | Open-source middleware toolkit | Yes (MIT) | Free | PII + toxicity filtering; chains multiple scanners; drop-in middleware. **Archived by owner 2026-07-09 - no longer actively developed or maintained.** | <a href="https://github.com/protectai/llm-guard" rel="nofollow">🔗</a> |
| Rebuff ⚠️ | Protect AI | Prompt injection detector | Yes | Free | Self-hardening anti-injection using vector memory. **Archived (read-only); was already a prototype, "cannot provide 100% protection."** | <a href="https://github.com/protectai/rebuff" rel="nofollow">🔗</a> |
| Lakera Guard | Lakera (Check Point) | Managed LLM security API | No | Free tier + Enterprise | Runtime LLM security, <50ms latency, PII + injection; Lakera is now a Check Point company | - |
| **Sponsio** | Sponsio Labs | Runtime contract enforcement | Yes (Apache 2.0) | Free (OSS) | Deterministic agent safety; trajectory-level policy enforcement; <0.01ms per tool call; OWASP Agentic Top 10 bundles; released 2026-05-06 | <a href="https://github.com/SponsioLabs/Sponsio" rel="nofollow">🔗</a> |
| **ToolShield** | CHATS-lab (ICML 2026) | Multi-turn safety defense | Yes (MIT) | Free | Training-free MCP tool guard; 30% attack reduction; plug-and-play for 5 coding agents | <a href="https://github.com/CHATS-lab/ToolShield" rel="nofollow">🔗</a> |
| **AgentGuard** | WhitzardAgent | Attribute-based access control | Yes (GPL-3.0) | Free | Tool-call-level access control; supports LangChain/AutoGen/OpenAI Agents SDK | <a href="https://github.com/WhitzardAgent/AgentGuard" rel="nofollow">🔗</a> |
| **Mirage** | ysham123 | Policy gateway | Yes (MIT) | Free | Deterministic policy DSL; same YAML for CI and production; no LLM in decision loop | <a href="https://github.com/ysham123/Mirage" rel="nofollow">🔗</a> |
| **ToolSafe** | MurrayTom | Step-level guardrail | Yes | Free | Proactive monitoring + feedback-driven reasoning; reduces harmful tool executions | <a href="https://github.com/MurrayTom/ToolSafe" rel="nofollow">🔗</a> |
| **SafeHarbor** | ljj-cyber (ICML 2026) | Memory-augmented guardrail | Yes | Free | Hierarchical Risk Tree; Safety Projector; no fine-tuning of underlying model | <a href="https://github.com/ljj-cyber/SafeHarbor" rel="nofollow">🔗</a> |
| **NEXUS** | eliashossain001 | Runtime safety monitor | Yes | Free | Structured plan IR; 4 graded interventions (allow/block/confirm/revise); deterministic + learned | <a href="https://github.com/eliashossain001/nexus" rel="nofollow">🔗</a> |
| **mech-gov-framework** | Santander AI Lab | Mechanical governance | Yes (Apache 2.0) | Free | Model-agnostic governance regimes (R1/R2/R3); hard gates; entropy commit-reveal | <a href="https://github.com/SantanderAI/mech-gov-framework" rel="nofollow">🔗</a> |
| **Vermillio** | Vermillio | Guardrails-as-a-Service SDK | No | Paid | Real-time prompt/response filtering; copyright and data leakage protection; modular safety filters | - |
| **Amazon Bedrock Guardrails InvokeGuardrailChecks API** | AWS | Per-request safeguard checks | No | Pay-per-use | Granular per-turn safety checks; numeric scores; custom thresholds; detect-only mode; released 2026-06-16 | - |
| **Google AI Control Roadmap** | Google DeepMind | Agent security framework | No (internal) | Free (published) | Defense-in-depth; MITRE ATT&CK-based threat modeling; AI supervisor monitoring; D1-D4/R1-R3 levels; published 2026-06-18 | - |

Guardrails are application controls, not a guarantee of safe output. Evaluate prompt injection, tool authorization, data disclosure, and task-specific false positives with the model and toolchain actually deployed. Keep model filters separate from gateway policies and agent permission checks.

### RAG Frameworks 🗂️

Frameworks and libraries for building Retrieval-Augmented Generation (RAG) pipelines that connect LLMs to external knowledge sources. *Rechecked 2026-12-03.*

| Framework | Developer | Language | Key Features | Open Source | GitHub |
|-----------|-----------|---------|--------------|-------------|--------|
| LlamaIndex | LlamaIndex | Python | 160+ data connectors, hybrid search, multi-agent support; OCRia-1 layout-aware multimodal OCR and updated v0.14.x integrations (Oct-Nov 2026 ⭐) | Yes (MIT) | <a href="https://github.com/run-llama/llama_index" rel="nofollow">🔗</a> |
| LangChain | LangChain AI | Python / JS | Chains, agents, memory, 50K+ integrations, LangGraph | Yes (MIT) | <a href="https://github.com/langchain-ai/langchain" rel="nofollow">🔗</a> |
| RAGFlow | InfiniFlow | Go / Python | Visual workflow builder, deep document parsing (PDF/tables); **v1.0.0 GA** (2026-11 00:00 UTC ⭐) complete Go backend rewrite (10x smaller Docker image ~150MB, 6-10x faster throughput, single-binary engine), built on v0.27 agentic RAG | Yes (Apache 2.0) | <a href="https://github.com/infiniflow/ragflow" rel="nofollow">🔗</a> |
| Haystack | deepset | Python | Modular pipelines, enterprise-grade, built-in monitoring | Yes (Apache 2.0) | <a href="https://github.com/deepset-ai/haystack" rel="nofollow">🔗</a> |
| GraphRAG | Microsoft Research | Python | Graph-based RAG: entity knowledge graphs + community summaries from unstructured text; 35K+ stars; now maintenance mode | Yes (MIT) | <a href="https://github.com/microsoft/graphrag" rel="nofollow">🔗</a> |
| LightRAG | HKUDS | Python | Lightweight knowledge-graph RAG; dual-layer graph + vector retrieval; multimodal parsing via MinerU/Docling; 39K+ stars | Yes (MIT) | <a href="https://github.com/HKUDS/LightRAG" rel="nofollow">🔗</a> |
| Verba | Weaviate | Python | No-code UI, Weaviate-native vector search | Yes | <a href="https://github.com/weaviate/Verba" rel="nofollow">🔗</a> |
| Mem0 | Mem0 AI | Python / JS | Persistent memory layer, graph memory, session recall | Yes (Apache 2.0) | <a href="https://github.com/mem0ai/mem0" rel="nofollow">🔗</a> |
| txtai | NeuML | Python | All-in-one semantic search + workflow automation | Yes (Apache 2.0) | <a href="https://github.com/neuml/txtai" rel="nofollow">🔗</a> |
| R2R | SciPhi | Python | Lightweight, low-latency, REST API, production-first | Yes (MIT) | <a href="https://github.com/SciPhi-AI/R2R" rel="nofollow">🔗</a> |
| **Ultra RAG** | rblake2320 | Python | 7-stage ingestion + 10-step query pipeline; KG+PPR, RAPTOR, CRAG, Self-RAG, HyDE; adversarial self-testing | Yes (MIT) | <a href="https://github.com/rblake2320/ultra-rag" rel="nofollow">🔗</a> |
| **ForgeRAG** | deeplethe | Python | Production-ready; structure-aware reasoning; BM25+vector+KG; pixel-precise citations | Yes (MIT) | <a href="https://github.com/deeplethe/ForgeRAG" rel="nofollow">🔗</a> |
| **GRIP** (ACL 2026) | WisdomShell | Python | Retrieval-as-generation; token-level retrieval control; self-triggered information planning | Yes (MIT) | <a href="https://github.com/WisdomShell/GRIP" rel="nofollow">🔗</a> |
| **MOTHRAG** | Julian Geymonat | Python | Deterministic multi-hop RAG; research-SOTA parity on commodity APIs; no GPU; proof tree per answer | Yes (Apache 2.0) | <a href="https://github.com/juliangeymonat-jpg/mothrag" rel="nofollow">🔗</a> |
| **AkasicDB / Omni RAG** | KAIST/GraphAI | SQL/GQL | Unified vector-graph-relational DBMS; Omni RAG improves accuracy 78% vs conventional RAG; 20x faster queries | Yes (SIGMOD 2026) | - |
| **Ennoia** | vunone | Python | Declarative Document Indexing; typed schemas; hybrid filter+vector search; MCP tool surface | Yes (Apache 2.0) | <a href="https://github.com/vunone/ennoia" rel="nofollow">🔗</a> |
| **VORTEXRAG** | vignesh2027 | Python | 7-layer pipeline solving semantic drift + context poisoning; EM=74.8 on multi-hop QA | Yes (MIT) | <a href="https://github.com/vignesh2027/VORTEXRAG" rel="nofollow">🔗</a> |
| **MemGraphRAG** | XMUDeepLIT | Python | Memory-based multi-agent graph RAG; three-layer memory architecture; KDD 2026 | Yes (MIT) | <a href="https://github.com/XMUDeepLIT/MemGraphRAG" rel="nofollow">🔗</a> |
| **UnWeaver** | Academic | Python | Entity-based decomposition RAG; better than GraphRAG precision without explicit graph; ICLR 2026 | Yes | <a href="https://github.com/UnWeaver" rel="nofollow">🔗</a> |
| **Google Agentic RAG** | Google | Cloud | Multi-agent workflow with sufficient context agent; +34% accuracy vs standard RAG; public preview 2026-06-05 | No | - |

**Retrieval refresh:** Cohere Rerank 5 Pro/Fast (2026-10-21 00:00 UTC ⭐) adds Context Focus span extraction and calibrated 0-1 relevance scores; RAGFlow v1.0.0 GA (2026-11 00:00 UTC ⭐) ships a Go backend rewrite. Framework choice does not remove the need to evaluate chunking, recall, citations, and document access controls. <a href="https://cohere.com/blog/rerank-5" rel="nofollow">🔗</a> <a href="https://github.com/infiniflow/ragflow/releases" rel="nofollow">🔗</a>.

### Fine-tuning Platforms ⚙️

Tools and platforms for adapting pre-trained LLMs to specific tasks or domains via supervised fine-tuning, RLHF, LoRA/QLoRA, and related methods. *Prices rechecked 2026-12-03.*

| Platform | Type | Supported Models | Pricing | Best For | GitHub |
|----------|------|-----------------|---------|----------|--------|
| Unsloth | OSS library | Llama, Mistral Large 4, Gemma 4, Qwen, Phi, DeepSeek, GLM, Kimi K3.1 Pro, + more | Free | 2–5× faster training, 80% VRAM reduction; MoE 12× faster (2026), FP8 RL support; Dynamic v3.1 GGUF quants and day-zero Mistral Large 4 / Kimi K3.1 Pro / MiniMax M3.1 Flash support (Oct-Nov 2026 ⭐); Windows officially supported | <a href="https://github.com/unslothai/unsloth" rel="nofollow">🔗</a> |
| Axolotl | OSS framework | Most Hugging Face models | Free | Config-as-code (YAML), reproducibility, multi-GPU training | <a href="https://github.com/axolotl-ai-cloud/axolotl" rel="nofollow">🔗</a> |
| OpenAI Fine-tuning | Managed API | GPT-4.1, GPT-4.1-mini (SFT/DPO), o4-mini (RFT) | GPT-4.1: ~$3.00/1M training tokens; GPT-4.1-mini: ~$0.80/1M | Managed, no infra; note: closed to new users as of 2026 - existing users only | - |
| Google Vertex AI | Managed cloud | Gemini 3.1 Pro/Flash, Gemma 4 | Gemini 3.1 Pro: $25/1M training tokens | GCP-native, Gemini model access | - |
| SiliconFlow | Managed cloud | 100+ open-source models | Free tier + pay-per-use | Managed fine-tuning + inference; 3-step pipeline (upload→train→deploy); 2.3× faster than avg cloud; H100/H200/MI300 | <a href="https://siliconflow.com" rel="nofollow">🔗</a> |
| **Unsloth Desktop** | Desktop app (Mac/Windows/Linux) | 500+ models (GGUF, MLX, diffusion, audio) | Free (OSS, beta) | No-code local training + inference; successor to Unsloth Studio; Oct-Nov 2026 updates ⭐ add local coding-agent harnesses (Claude Code / OpenCode / Codex local GGUF routing), auto compaction, and remote/LAN access | <a href="https://github.com/unslothai/unsloth" rel="nofollow">🔗</a> |
| **Arkor** | TypeScript framework (WlyZhang) | Open-weight LLMs | Free (alpha) | TypeScript framework for fine-tuning; type-safe configs; local Studio; managed GPUs | <a href="https://github.com/WlyZhang/arkor" rel="nofollow">🔗</a> |
| **Langtrain** | Python platform | 20+ open-source models | Free (public beta) | Sovereign AI platform; fine-tune, align, deploy on own infrastructure; no per-token cost | <a href="https://www.langtrain.xyz/" rel="nofollow">🔗</a> |
| **Tuning Engines** | Python control layer (ShinyLaunch) | 100+ models | Free tier + paid | Unified AI control and governance layer; single OpenAI-compatible endpoint; fine-tuning + inference + guardrails | <a href="https://shinylaunch.com/product/tuning-engines" rel="nofollow">🔗</a> |
| Predibase / LoRAX | Cloud + OSS server | Llama, Mistral, 50+ HF models | Free tier + per-GPU pricing | Multi-adapter serving: many LoRA adapters on one GPU | <a href="https://github.com/predibase/lorax" rel="nofollow">🔗</a> |
| PEFT | Hugging Face | All Hugging Face models | Free | LoRA, QLoRA, prefix tuning, prompt tuning - full HF ecosystem | <a href="https://github.com/huggingface/peft" rel="nofollow">🔗</a> |
| LLaMA-Factory | Community | 100+ models | Free | Web UI, low-code interface, beginner-friendly fine-tuning | <a href="https://github.com/hiyouga/LLaMA-Factory" rel="nofollow">🔗</a> |
| torchtune | PyTorch | Llama, Gemma, Mistral, Phi | Free | PyTorch-native, composable training recipes | <a href="https://github.com/pytorch/torchtune" rel="nofollow">🔗</a> |
| **Tinker** | Managed fine-tuning API (Thinking Machines Lab) | Qwen (4B–397B), DeepSeek-V3.1, Kimi-K2.6, GPT-OSS, Nemotron-3, Inkling | Usage-based per-token; checkpoints $0.10/GB-mo | Python training-loop primitives (forward_backward, sample); LoRA + RL post-training on managed distributed GPUs | <a href="https://github.com/thinking-machines-lab/tinker-cookbook" rel="nofollow">🔗</a> |
| **Pioneer** (Fastino Labs) | Managed agentic fine-tuning | Qwen, Gemma, Llama, GLiNER | API-based | First agentic fine-tuning agent; synthetic dataset generation; 10-min fine-tuning; adaptive inference | <a href="https://pioneer.ai/blog/introducing-pioneer" rel="nofollow">🔗</a> |
| **Fireworks Training** | Managed cloud | 100B+ models (Kimi K2.5 1T, etc.) | Preview (contact sales) | Full-parameter training; custom loss functions; frontier RL; multi-LoRA serving | <a href="https://fireworks.ai/training" rel="nofollow">🔗</a> |
| **Together AI Fine-tuning** | Managed cloud | 100B+ open-source models | Pay-per-use | Multi-node orchestration; 100B+ models; fine-tuning + inference in one platform | <a href="https://www.together.ai/fine-tuning" rel="nofollow">🔗</a> |
| **NeuralForge** | Local-first platform | 1-3B models on consumer GPUs | Free (OSS) | QLoRA training on consumer GPUs; web UI; GGUF export; single 12GB card sufficient | <a href="https://github.com/isilderrr1/NeuralForge" rel="nofollow">🔗</a> |
| **LLM Fine-Tuner v3.2** | No-code local tool | Most HF models | Free (GPL-3.0) | No-code web UI; SFT/DPO/RLHF/ORPO; GGUF export; Unsloth 2-5x acceleration | <a href="https://huggingface.co/spaces/Yog-Sotho/LLM-fine-tuner" rel="nofollow">🔗</a> |

Fine-tuning support is model- and provider-specific. Confirm the base-model version, trainable weights, license, supported method, training charges, and deployment charges. Hosted API availability does not imply that fine-tuning or downloadable weights are available.

### Evaluation & Observability 📊

Tools for tracing LLM calls, evaluating output quality, debugging RAG pipelines, and monitoring production AI systems. *Prices rechecked 2026-12-03.*

| Tool | Developer | Type | Open Source | Pricing | Best For | GitHub |
|------|-----------|------|-------------|---------|----------|--------|
| LangSmith | LangChain AI | Tracing + evaluation platform | No (enterprise self-host) | Free (5K traces/mo), paid plans | LangChain apps, chain + agent debugging | - |
| Braintrust | Braintrust Data | Eval-first platform | Partial (AI proxy OSS) | Free (1M spans), enterprise | CI/CD evals, dataset management, LLM-as-judge; Topics active observability (production trace pattern discovery) GA June 2026 | - |
| Helicone | Helicone (Mintlify) | Proxy-based observability | Yes | Free tier, usage-based | Cost tracking, request caching, drop-in API proxy; acquired by Mintlify 2026-03-03, now in maintenance mode (no new features) | <a href="https://github.com/Helicone/helicone" rel="nofollow">🔗</a> |
| Arize Phoenix | Arize AI | OSS tracing + evaluation | Yes | Free (OSS); Arize Cloud paid | RAG debugging, LLM-as-judge, local dev | <a href="https://github.com/Arize-ai/phoenix" rel="nofollow">🔗</a> |
| Langfuse | Langfuse | Tracing + evaluation + AI Gateway | Yes (MIT) | Free / self-host; cloud paid | Open-source, OpenTelemetry-native; Rust-based **Langfuse AI Gateway** beta, Python SDK v5 / JS SDK v6, and Corrections launched Oct-Nov 2026 ⭐; Langfuse Cloud switches to v4-only architecture on 2026-11-16 00:00 UTC ⭐ | <a href="https://github.com/langfuse/langfuse" rel="nofollow">🔗</a> |
| MLflow | Linux Foundation / Databricks | Full AI engineering platform | Yes (Apache 2.0) | Free (OSS); Databricks managed paid | 30M+ monthly downloads; observability, eval, prompt optimization, governance - no enterprise paywall | <a href="https://github.com/mlflow/mlflow" rel="nofollow">🔗</a> |
| Ragas | Ragas | RAG evaluation framework | Yes | Free | RAG-specific metrics: faithfulness, recall, precision | <a href="https://github.com/explodinggradients/ragas" rel="nofollow">🔗</a> |
| DeepEval | Confident AI | LLM evaluation framework | Yes | Free (OSS); cloud paid | 14+ built-in metrics, pytest-style eval runner, 50+ research-backed metrics, production anomaly detection | <a href="https://github.com/confident-ai/deepeval" rel="nofollow">🔗</a> |
| W&B Weave | Weights & Biases | Tracing + evaluation toolkit | Yes (Apache 2.0) | Free (OSS); W&B cloud paid plans | @weave.op auto-tracing of LLM calls, rigorous evals, experimentation-to-production tracking | <a href="https://github.com/wandb/weave" rel="nofollow">🔗</a> |
| **Laminar** | lmnr-ai | Open-source observability | Yes (MIT) | Free (OSS); managed platform paid | Rust-based; ultra-fast; OpenTelemetry-native; traces + evals + AI monitoring; YC S24 | <a href="https://github.com/lmnr-ai/lmnr" rel="nofollow">🔗</a> |
| **Peekr** | ashwanijha04 | Zero-config observability | Yes (MIT) | Free | Auto-instruments OpenAI/Anthropic/LiteLLM; claim-level hallucination detection; HIPAA/GDPR guardrails | <a href="https://github.com/ashwanijha04/peekr" rel="nofollow">🔗</a> |
| **TraceMind** | Aayush-engineer | Open-source eval + observability | Yes | Free | Self-hosted; automatic quality scoring; eval suites; regression alerts; hallucination detection | <a href="https://github.com/Aayush-engineer/TraceMind" rel="nofollow">🔗</a> |
| **Agentic CLEAR** (ACL 2026) | IBM Research | Multi-level agent eval | Yes (OSS) | Free | Automated multi-level evaluation; dynamic issue discovery; MLflow/Langfuse integration | <a href="https://ibm.github.io/CLEAR/" rel="nofollow">🔗</a> |
| **Styxx** | fathom-lab | Cognitive observability | Yes (MIT) | Free | 9 cognometric instruments; hallucination/refusal/tool-call drift/goal-drift detection; per-step localization | <a href="https://github.com/fathom-lab/styxx" rel="nofollow">🔗</a> |
| **Aether** | Samanyu-dev | Local-first cognition debugger | Yes | Free | Chrome DevTools for AI; real-time reasoning tree inspection; VS Code extension; hallucination debugging | <a href="https://github.com/Samanyu-dev/Aether" rel="nofollow">🔗</a> |
| **Dynatrace dt-evals** | Dynatrace | LLM/agent eval from traces | Yes (OSS) | Free (OSS); cloud paid | Eval from real GenAI traces; LLM judge; CI/CD integration; supports OpenAI/Anthropic/Google/AWS/Azure | <a href="https://www.dynatrace.com/news/blog/evaluate-llm-and-agent-quality-in-dynatrace-ai-observability/" rel="nofollow">🔗</a> |
| **Currai** | Currai | AI observability platform | No | Paid | Prompt tracing; A/B testing; LLM evaluations; cost analytics; OpenTelemetry | - |
| **tracesage** | Open-source | LangGraph observability | Yes (MIT) | Free | Local-first; interactive graph + timeline UI; MCP tool-source attribution; pytest fixture | <a href="https://github.com/kjgpta/tracesage" rel="nofollow">🔗</a> |
| **Opik** | Comet | LLM lifecycle platform | Yes (Apache 2.0) | Free (OSS); cloud paid | Evaluation, testing, monitoring, optimization; Opik Guardrails | <a href="https://github.com/comet-ml/opik" rel="nofollow">🔗</a> |
| **Orq.ai** | Orq.ai | Observability + monitoring | No | Paid | Real-time monitoring; automated evaluations; trace automation; custom dashboards | - |

**Langfuse:** Oct-Nov 2026 updates ⭐ add the Rust-based Langfuse AI Gateway (beta), Python SDK v5 and JS SDK v6, Corrections for human-in-the-loop ground-truth overrides, expiring API keys, and GPT-6 Luna / Gemini Decision 1 judge support ahead of the 2026-11-16 v4-only Cloud cutover. Record evaluator model/version alongside results; judge scores are not human truth labels. <a href="https://langfuse.com/changelog" rel="nofollow">🔗</a>.

### MCP Ecosystem 🔌

The <a href="https://modelcontextprotocol.io" rel="nofollow">Model Context Protocol (MCP)</a> is an open standard originally by Anthropic, now governed by the **Agentic AI Foundation (AAIF)** under the Linux Foundation (co-founded by Anthropic, Block, and OpenAI; supported by Google, Microsoft, AWS, Cloudflare, Bloomberg). It connects LLMs to external tools and data sources via a unified JSON-RPC 2.0 interface, supporting STDIO and Streamable HTTP transports. The official MCP Registry at <a href="https://registry.modelcontextprotocol.io/" rel="nofollow">registry.modelcontextprotocol.io</a> is currently in preview as the centralized metadata repository for publicly accessible MCP servers, with registry docs at <a href="https://modelcontextprotocol.io/registry/about" rel="nofollow">modelcontextprotocol.io/registry</a>. Official registry docs now explicitly position it as metadata infrastructure for downstream aggregators and compatible registries, not the primary direct integration point for host apps. The **2026-07-28 specification** shipped final on 2026-07-28, the largest revision since launch: a fully stateless protocol core (initialize handshake and Mcp-Session-Id removed), Multi Round-Trip Requests (MRTR), header-based routing (Mcp-Method / Mcp-Name), cacheable list results, a formal extensions framework with Tasks (long-running work, contributed by AWS) and MCP Apps (server-rendered UIs) as official extensions, and authorization hardening (Client ID Metadata Documents replace Dynamic Client Registration; RFC 9207 issuer validation). Roots, Sampling, Logging, and the legacy HTTP+SSE transport are deprecated with a 12-month support window. All four Tier 1 SDKs (TypeScript, Python, Go, C#) support the final spec; the Rust SDK is in beta. An updated MCP roadmap published 2026-08-22 prioritizes server-initiated events (webhooks and channels), HTTP-native transport unification, agent identity (DPoP, Workload Identity Federation), progressive tool discovery, and SDK developer experience. Docker Custom MCP Catalogs and Profiles reached GA in May 2026. Microsoft Power BI MCP server released June 2026.

**MCP Clients:** Claude Desktop, Claude Code, Cursor, Windsurf, VS Code (Copilot + ACP Client), Continue.dev, Zed, ChatGPT, Gemini, Microsoft Copilot, LibreChat, and more.

#### Popular MCP Servers

| Tool / Server | Developer | Category | Open Source | Best For | GitHub |
|--------------|-----------|---------|-------------|----------|--------|
| MCP Filesystem | Anthropic / Community | File I/O | Yes (MIT) | Read/write local files from any MCP client | <a href="https://github.com/modelcontextprotocol/servers" rel="nofollow">🔗</a> |
| MCP GitHub | GitHub / Anthropic | Code & DevOps | Yes | Repo management, issues, PRs, code search | <a href="https://github.com/modelcontextprotocol/servers" rel="nofollow">🔗</a> |
| MCP Slack | Community | Messaging | Yes | Slack workspace read/write interaction | <a href="https://github.com/modelcontextprotocol/servers" rel="nofollow">🔗</a> |
| MCP PostgreSQL | Community | Database | Yes | Read-only SQL queries against Postgres | <a href="https://github.com/modelcontextprotocol/servers" rel="nofollow">🔗</a> |
| MCP Google Drive | Community | Storage | Yes | Drive file access and search | <a href="https://github.com/modelcontextprotocol/servers" rel="nofollow">🔗</a> |
| MCP Docker | Community | DevOps | Yes | Container management and inspection | <a href="https://github.com/modelcontextprotocol/servers" rel="nofollow">🔗</a> |
| MCP Brave Search | Brave | Search | Yes | Web + local search via Brave API | <a href="https://github.com/modelcontextprotocol/servers" rel="nofollow">🔗</a> |
| MCP AWS | AWS Labs | Cloud | Yes (Apache 2.0) | AWS service integration | <a href="https://github.com/awslabs/mcp" rel="nofollow">🔗</a> |
| MCP Notion | Community | Productivity | Yes | Notion page and database access | <a href="https://github.com/modelcontextprotocol/servers" rel="nofollow">🔗</a> |
| FastMCP | Community | Framework | Yes | Python framework for building MCP servers fast | <a href="https://github.com/jlowin/fastmcp" rel="nofollow">🔗</a> |
| Context7 | Upstash | Dev Tools | Yes | Up-to-date library docs for AI coding assistants | <a href="https://github.com/upstash/context7" rel="nofollow">🔗</a> |

> Verify server publisher, supported protocol/SDK version, scopes, and deployment instructions. MCP compatibility does not imply Agent Skills support or authorization to invoke every tool. <a href="https://modelcontextprotocol.io/specification" rel="nofollow">🔗</a>.

Chrome DevTools MCP is maintained at the official ChromeDevTools repository; AWS servers are maintained under awslabs/mcp. <a href="https://github.com/ChromeDevTools/chrome-devtools-mcp" rel="nofollow">🔗</a> <a href="https://github.com/awslabs/mcp" rel="nofollow">🔗</a>.

### Agent Skills & Registries 🎯

Modular capability packages that extend AI agents with specialized knowledge, workflows, and procedural instructions without bloating model context.

#### skills.sh

**<a href="https://skills.sh" rel="nofollow">skills.sh</a>** is the primary registry and package manager for Agent Skills, an open standard developed by Anthropic for packaging and distributing reusable agent capabilities. Skills follow a **progressive disclosure** pattern: agents load only a skill's name and description at startup, then pull full instructions only when a task matches, keeping context overhead minimal.

Vercel's official Agent Resources now publish installable skills for React, Next.js, AI SDK, design/UI, browser automation, deployment, commerce, and workflow use cases. Source: <a href="https://vercel.com/docs/agent-resources/skills" rel="nofollow">🔗</a>

| Feature | Detail |
|---------|--------|
| **Standard** | Agent Skills (open, SKILL.md format) - created by Anthropic and donated to the **Agentic AI Foundation (AAIF)** under the Linux Foundation on 2026-10-22 00:00 UTC ⭐ |
| **Registry URL** | <a href="https://skills.sh" rel="nofollow">skills.sh</a> / <a href="https://agentskills.io" rel="nofollow">agentskills.io</a> |
| **Directory size** | Live catalog and install counters; counts are not a census of unique skills |
| **Compatible agents** | Claude Code, Cursor, Windsurf, VS Code Copilot, Continue.dev, Zed, and other clients with explicit Agent Skills support |
| **License** | Open (skills are author-licensed; spec is open standard under AAIF governance) |

Use the live directory and inspect the publisher repository, license, scripts, and required permissions before installing a package. Skills and MCP servers extend agents through different mechanisms. <a href="https://skills.sh/" rel="nofollow">🔗</a> <a href="https://agentskills.io/" rel="nofollow">🔗</a>.

#### Top Skills by Category

| Skill | Publisher | Category | Installs |
|-------|-----------|----------|----------|
| **find-skills** | vercel-labs/skills | Discovery | See live directory |
| **grill-me** | mattpocock/skills | Code Review | See live directory |
| **frontend-design** | anthropics/skills | Design | See live directory |
| **grill-with-docs** | mattpocock/skills | Code Review | See live directory |
| **improve-codebase-architecture** | mattpocock/skills | Dev | See live directory |
| **tdd** | mattpocock/skills | Dev | See live directory |
| **agent-browser** | vercel-labs/agent-browser | Browser | See live directory |
| **setup-matt-pocock-skills** | mattpocock/skills | Meta | See live directory |
| **vercel-react-best-practices** | vercel-labs/agent-skills | Frontend | See live directory |
| **handoff** | mattpocock/skills | Dev | See live directory |
| **triage** | mattpocock/skills | Dev | See live directory |
| **prototype** | mattpocock/skills | Dev | See live directory |
| **lark-doc** | open.feishu.cn | Workspace | See live directory |
| **web-design-guidelines** | vercel-labs/agent-skills | Design | See live directory |
| **lark-vc-agent** | open.feishu.cn | Workspace | See live directory |

#### Notable Publisher Ecosystems

| Publisher | Skills Count | Focus |
|-----------|-------------|-------|
| **microsoft/azure-skills** | See publisher repository | Azure cloud, AI, Kubernetes, cost optimization |
| **vercel-labs/agent-skills** | See publisher repository | React, Next.js, Tailwind, deployment |
| **anthropics/skills** | See publisher repository | Design, docs, coding, web artifacts |
| **coreyhaines31/marketingskills** | See publisher repository | SEO, marketing, content, analytics |
| **obra/superpowers** | See publisher repository | Dev workflows, parallel agents, TDD |
| **mattpocock/skills** | See publisher repository | Dev workflows, TDD, code review (grill-me), prototyping |
| **firebase/agent-skills** | See publisher repository | Firebase, Firestore, GenKit |
| **larksuite/cli** | See publisher repository | Lark workspace automation |
| **pbakaus/impeccable** | See publisher repository | Design polish, code quality |

### Model Routers & Load Balancers 🔀

Tools for routing LLM requests across multiple providers, models, and deployments, optimizing for cost, latency, quality, or reliability. *Prices rechecked 2026-12-03.*

| Tool | Developer | Key Features | Open Source | Pricing | GitHub |
|------|-----------|-------------|-------------|---------|--------|
| LiteLLM | BerriAI | 100+ provider support, proxy server, load balancing, fallbacks, spend tracking; **Security note:** v1.107.0 (2026-10-21) had a compromised PyPI artifact, upgrade to hardened v1.108+ (2026-11 00:00 UTC ⭐) which adds Claude Fable 5.2, Gemini 4 Carbon, and GPT-6.1 Terra support | Yes (MIT) | Free OSS; see hosted pricing | <a href="https://github.com/BerriAI/litellm" rel="nofollow">🔗</a> |
| Portkey | Portkey | Gateway 2.0, AI gateway, guardrails, observability, virtual keys; Oct-Nov 2026 updates ⭐ add MCP Gateway with OAuth 2.1, AWS/Azure IAM assume-role, and day-zero Gemini 4 Carbon / Claude Fable 5.2 routing | Yes (Apache 2.0) | Free OSS; see hosted pricing | <a href="https://github.com/Portkey-AI/gateway" rel="nofollow">🔗</a> |
| RouteLLM | LMSys | Open-source router (strong vs. weak model) using classifier or matrix factorization | Yes | Free | <a href="https://github.com/lm-sys/RouteLLM" rel="nofollow">🔗</a> |
| Not Diamond | Not Diamond | Pre-trained + custom task-specific routers, cost/quality tradeoff | No | Free tier + enterprise | - |
| Unify AI | Unify | Quality / cost / latency-aware routing across 100+ model deployments | No | Usage-based | - |
| Semantic Router | Aurelio AI | Embedding-based semantic intent routing for agents and pipelines | Yes | Free | <a href="https://github.com/aurelio-labs/semantic-router" rel="nofollow">🔗</a> |
| **Bifrost** | Maxim AI | OpenAI-compatible gateway for 1000+ models; automatic failover, API-key load balancing, semantic caching, MCP integration; self-reported <100 µs overhead at 5K RPS | Yes (Apache 2.0) | Free (OSS); enterprise features paid | <a href="https://github.com/maximhq/bifrost" rel="nofollow">🔗</a> |

Routing needs compatible tool calls, structured outputs, context limits, and failure policies across candidate endpoints. A lower token rate can cost more after retries or longer outputs; log routing decisions and total request cost.

### Small Language Models (SLMs) 📱

Compact models designed for on-device inference, edge deployment, low-latency APIs, and resource-constrained environments. Generally defined as models under ~15B parameters. *Specs as of November 2026.*

| Model | Developer | Params | Context | License | Best For |
|-------|-----------|--------|---------|---------|----------|
| **IBM Granite Switch 4.1 / 4.1.1** | IBM | 8B / 30B dense + 470M speech | 128K | Apache 2.0 | Enterprise multilingual text/speech SLMs (`granite-switch-4.1-8b-a470m`) with hot-swappable activated LoRA (`aLoRA`) adapters; released 2026-10-29 00:00 UTC ⭐ |
| **Liquid AI LFM3 (1.7B / VL-2B / Omni-2B / d1-2B)** | Liquid AI | 1.7B–2B | 128K–256K | LFM Open License v1.0 | Hybrid Conv+GQA architecture for on-device text (`LFM3-1.7B`, 256K ctx), vision (`LFM3-VL-2B`), audio/speech (`LFM3-Omni-2B`), and diffusion decoding (`d1-2B`); released 2026-10-27 00:00 UTC ⭐ |
| **MiniCPM5-2B** | OpenBMB | 2.5B dense | 128K | Apache 2.0 | On-device agents; 53.9 avg over 34 benchmarks vs 51.1 for Qwen3.5-4B (vendor eval); XML-style tool calling; deep-thinking SFT + RL/on-policy distillation from 16 expert models; released 2026-09-08 |
| Phi-4 | Microsoft | 14B | 16K | MIT | Reasoning, math, code; STEM benchmark leader at class size |
| Phi-4-mini | Microsoft | 3.8B | 128K | MIT | On-device STEM reasoning with long context |
| Phi-4-multimodal | Microsoft | 5.6B | 128K | MIT | Vision + audio + text multimodal, edge deployment |
| Gemma 4 E4B | Google | 4B dense | 256K | Apache 2.0 | On-device, CPU inference, multimodal (text+image+audio) |
| Gemma 4 E2B | Google | 2B dense | 256K | Apache 2.0 | Ultra-lightweight, on-device, 5GB RAM (4-bit) |
| **Gemma 4 12B** | Google | 12B dense | 256K | Apache 2.0 | Encoder-free unified multimodal (text+image+audio), hybrid-thinking |
| **Aion 1.0 Instruct** | Microsoft | - | - | Open weights (July 2026) | On-device SLM for Windows; smaller/faster than current Windows SLM; Edge Insider preview; open-source on HuggingFace July 2026 |
| **Aion 1.0 Plan** | Microsoft | 14B | 32K | - | On-device reasoning/tool-calling SLM; agentic workflows locally; shipping in-box Windows "in the coming months" |
| **edge-lm (Gemma 4 E2B/E4B)** | TheStageAI | 2B/4B | 256K | MIT | 7x smaller Gemma 4 checkpoints; E2B in 1.44GB; MLX-ready; optimized for Apple Silicon/edge |
| **Atome LM** | TilelliLab | 60K | - | Apache 2.0 | Ternary zero-heap LM for microcontrollers; runs on ESP32; ~1 tok/s on Cortex-M3 |
| Gemma 3 4B | Google | 4B | 128K | Apache 2.0 | CPU inference, 140+ languages, mobile-friendly |
| Gemma 3 1B | Google | 1B | 32K | Apache 2.0 | On-device, embedded, ultra-lightweight |
| Qwen3.5-9B | Alibaba | 9B | 256K | Apache 2.0 | Thinking + non-thinking modes; native multimodal; 201 languages; reasoning closes gap to 30B+ models |
| Qwen3.5-4B | Alibaba | 4B | 256K | Apache 2.0 | Multimodal (native VLM), agentic, on-device; edge deployment |
| Qwen3.5-2B | Alibaba | 2B | 256K | Apache 2.0 | Runs on recent iPhones (offline); 201 languages; text+image |
| Qwen3.5-0.8B | Alibaba | 0.8B | 256K | Apache 2.0 | IoT / rapid prototyping; non-thinking mode only; ultra-lightweight |
| SmolLM3 | Hugging Face | 3B | 128K | Apache 2.0 | Efficient, tool use, multilingual, reasoning |
| Qwen2.5 3B | Alibaba | 3B | 128K | Apache 2.0 | Asian and multilingual tasks, coding |
| Qwen2.5 7B | Alibaba | 7B | 128K | Apache 2.0 | Strong multilingual baseline, function calling |
| Llama 3.2 3B | Meta | 3B | 128K | Llama 3.2 license | General-purpose, on-device, Meta ecosystem |
| Llama 3.2 1B | Meta | 1B | 128K | Llama 3.2 license | Lightweight edge inference, distillation target |
| Granite 3.3 8B | IBM | 8B | 128K | Apache 2.0 | Enterprise tasks, tool use, business-domain |
| MiniCPM 3.0 | ModelBest / Tsinghua | 4B | 32K | Apache 2.0 | Compact yet capable, mobile and edge |
| Danube 3 500M | H2O.ai | 500M | 8K | Apache 2.0 | Ultra-lightweight on-device, IoT |
| **MobileMoE** | Academic | 0.3B–0.9B active (1.3B–5.3B total) | 128K | Research | First sub-billion MoE family for on-device; 1.8-3.8x faster than dense baselines |
| **SLM-10M** (Liodon AI) | Liodon AI | 9.97M | 1K | Apache 2.0 | Leads sub-10M Open SLM Leaderboard (32.38%); beats Pythia-31M with 1/3 params |
| **MiniGPT-16MB** | david-spies | 1.46M | 256 | MIT | Sub-16MB model; runs in browser via WebAssembly; 60-120+ tok/s |
| **Micro Language Models (muLMs)** | Sensente | 8M–30M | - | Research | Instant on-device response initiation; masks cloud latency; collaborative generation |
| **PhoneLM** | UbiquitousLearning | 0.5B / 1.5B | 32K / 128K | Apache 2.0 | Smartphone-native SLM; architecture searched for NPU efficiency; Android intent invocation |
| **LFM2.5-2.6B** | Liquid AI | 2.6B | 128K | LFM1.0 (open) | On-device agents; 220 tok/s on Apple M5 Max in under 2.5 GB memory; strong tool use and instruction following at size |
| **LFM2.5-VL-3B** | Liquid AI | 3.1B | 32K | LFM1.0 (open) | On-device vision-language; screen reading, grounding, tool calling; 228 tok/s on M5 Max in under 3.3 GB |
| Gemma 4 26B A4B | Google | 26B MoE (4B active) | 256K | Apache 2.0 | Multimodal, efficient MoE, agentic workflows |
| Gemma 3 27B | Google | 27B | 128K | Apache 2.0 | Top open model, multilingual (140+ languages) |

> **Apple Foundation Models 3rd Generation** (June 8, 2026): Apple announced five foundation models powering Apple Intelligence. **AFM 3 Core** (3B dense) and **AFM 3 Core Advanced** (20B sparse, 1-4B active) run on-device. **AFM 3 Cloud**, **ADM 3 Cloud (Image)**, and **AFM 3 Cloud Pro** run on Private Cloud Compute. Not available via public API. AFM 3 Core Advanced achieves 4.15 MOS for TTS (vs 3.87 production baseline) and 44.7% preference on dictation quality. Source: <a href="https://machinelearning.apple.com/research/introducing-third-generation-of-apple-foundation-models" rel="nofollow">🔗</a>

**Notable GitHub repos:**
- SmolLM / SmolLM2: <a href="https://github.com/huggingface/smollm" rel="nofollow">🔗</a>
- Granite 3.x: <a href="https://github.com/ibm-granite/granite-3.0-language-models" rel="nofollow">🔗</a>
- MiniCPM: <a href="https://github.com/OpenBMB/MiniCPM" rel="nofollow">🔗</a>
- Danube 3: <a href="https://github.com/h2oai/h2o-danube3" rel="nofollow">🔗</a>
- MobileMoE: <a href="https://github.com/UCBerkeley-MobileMoE/MobileMoE" rel="nofollow">🔗</a>
- SLM-10M: <a href="https://huggingface.co/liodon-ai/slm-10m" rel="nofollow">🔗</a>
- MiniCPM5-2B: <a href="https://huggingface.co/openbmb/MiniCPM5-2B" rel="nofollow">🔗</a>

---

Use total and active parameter counts separately for MoE models. A small model is a deployment choice, not a quality guarantee; compare measured memory, latency, target-language accuracy, and tool-call reliability. EmbeddingGemma 2 belongs to the embedding catalog because it produces vectors rather than chat answers.

## Guides 📚

Tutorials, how-tos, and in-depth guides for getting the most out of AI models and tools.

### Getting Started 🚀

A beginner-friendly introduction to AI models and how to start using them effectively.

#### Understanding LLMs

| Concept | Description |
|---------|-------------|
| **Parameters** | Size of model (B = billions). Parameter count alone does not determine capability; MoE total and active counts differ |
| **Context Window** | Maximum request context, including input and output; varies by model and endpoint |
| **Tokens** | Tokenizer units; the words-per-token ratio varies by language, code, and tokenizer |

#### Accessing AI Models

| Method | Best For | Setup Difficulty |
|--------|----------|------------------|
| **Web Interfaces** | Quick experiments | Easiest |
| **API Access** | Building applications | Easy |
| **Self-Hosting** | Privacy, no API costs | Medium-Hard |
| **IDE Integration** | Daily coding | Easy |

### Model Selection Guide 🎯

#### Model Recommendations by Task

| Task | Free Option | Premium Option |
|------|-------------|----------------|
| **Chat** | DeepSeek-V4.1-Flash, Mistral Large 4 (self-hosted) | GPT-6 Astra, Claude Fable 5.2, Gemini 4 Carbon |
| **Coding** | Kimi K3.1 Pro, Mistral Large 4, MiniMax M3.1 Flash (self-hosted) | Claude Fable 5.2, Claude Opus 5.5, GPT-6.1 Sol / Terra, Gemini 4 Carbon |
| **Reasoning** | DeepSeek-R1, GLM-5.3 (99.2% AIME 2026) | GPT-6 Astra (96.0% GPQA Diamond, 97.6% FrontierMath Tier 4), Claude Fable 5.2 (93.9% GPQA Diamond), Gemini 4 Carbon |
| **Long docs** | Kimi K3.1 Pro (1M), Mistral Large 4 (1M), DeepSeek-V4.1-Flash (1M) | GPT-6 Astra / 6.1 Sol / Terra (1.05M), Claude Fable 5.2 / 5.5 family (1M), Gemini 4 Carbon (1M) |
| **Vision** | NVIDIA Nemotron 3.5 Super VL 120B, Meta Muse Glimmer 30B | Gemini 4 Carbon (~89% MMMU-Pro), GPT-6 Astra (87% MMMU-Pro) |

Self-hosted options require suitable hardware and a permitted license; they are not free hosted APIs. Start with a small evaluation set from your own tasks, then compare correctness, latency, and complete session cost.

### Free Models & APIs for Vibe Coding 💻

Vibe coding, where you describe what you want in plain language and let the model write the code, has exploded in 2026. The ecosystem splits into two tracks: **free AI APIs** you plug into your own editor/agent, and **free vibe coding IDEs/platforms** that bundle everything together.

#### Free AI APIs for Coding

These are the raw API endpoints you can use in tools like Cursor (BYOK), Cline, or any agent framework.

| Provider | Free access | Paid baseline if you outgrow free | Best For | Source |
|----------|-------------|----------------------------------|----------|--------|
| **Google Gemini API** | Gemini Developer API free tier is free of charge | Gemini 3.5 Flash-Lite is $0.30 / $2.50; Gemini 2.5 Pro/Flash marked deprecated 2026-11-02 00:00 UTC ⭐ | Long-context and multimodal coding helpers | <a href="https://ai.google.dev/gemini-api/docs/pricing" rel="nofollow">🔗</a> |
| **Groq Cloud** | GroqCloud Free plan | Llama 3.1 8B Instant is $0.05 / $0.08 on paid usage | Very fast code loops and agent backends | <a href="https://groq.com/groqcloud" rel="nofollow">🔗</a>, <a href="https://groq.com/pricing" rel="nofollow">🔗</a> |
| **Cohere** | Trial keys are free but limited; Command A+ is free until rate limits are reached | Command R is $0.15 / $0.60 | Tool use, RAG, and multilingual coding support | <a href="https://docs.cohere.com/docs/how-does-cohere-pricing-work" rel="nofollow">🔗</a>, <a href="https://docs.cohere.com/docs/command-a-plus" rel="nofollow">🔗</a>, <a href="https://docs.cohere.com/docs/command-r" rel="nofollow">🔗</a> |
| **Mistral AI** | Free mode is enabled by default with no credit card required | Mistral Small 4 is $0.15 / $0.60 on Scale | Cheap coding and multimodal experiments | <a href="https://docs.mistral.ai/getting-started/quickstarts/studio/activate-and-generate-api-key" rel="nofollow">🔗</a>, <a href="https://docs.mistral.ai/models/model-cards/mistral-small-4-0-26-03" rel="nofollow">🔗</a> |
| **Anthropic** | New users receive a small amount of free credits | Haiku 5.5 is $0.10 / $0.50 up to 100K prompt; higher above | Claude-first agent and prompt testing | <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a>, <a href="https://claude.com/pricing" rel="nofollow">🔗</a> |
| **Vercel AI Gateway** | $5/month included on the free tier for eligible models | Paid usage follows provider list rates with zero markup | Multi-provider prototyping behind one endpoint | <a href="https://vercel.com/docs/ai-gateway/pricing" rel="nofollow">🔗</a> |
| **OpenAI** | Developer quickstart includes one free test API request | GPT-6 Luna is $0.10 / $0.50 | OpenAI SDK integration checks | <a href="https://developers.openai.com/api/docs/quickstart" rel="nofollow">🔗</a>, <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a> |

#### Free Vibe Coding IDEs & Platforms

| Tool | Type | Key Features | Best For |
|-------|------|--------------|----------|
| **Cursor** | AI IDE | Agent Mode, Composer 2, multi-agent workspace | Professional development |
| **Cline** | VS Code Extension | Open-source, BYOK/Ollama, MCP tools | Self-hosted, local model; hardware-limited |
| **Windsurf (now Devin Desktop)** | AI IDE | Rebranded 2026-06-02; Devin Local agent (Cascade retired 2026-07-01), live browser preview | IDE with browser integration |
| **OpenHands** | Docker Agent | Self-hosted, local LLM support, full SDLC | Local development; hardware-limited |
| **bolt.diy** | Browser IDE | 19+ LLM providers, Ollama, full-stack apps | Free web app building |
| **Open Interpreter** | CLI | Natural language → code, local LLM | Simple local automation |

Free client software, a hosted free quota, and local inference are different cost models. Local use still consumes hardware and electricity; BYOK clients incur API charges unless a local backend is selected. Avoid assuming unlimited hosted generation.

#### Chrome DevTools MCP - Game Changer for Web Dev

Google's **Chrome DevTools MCP** connects AI agents directly to Chrome for debugging, profiling, and automation:
- Browser inspection, navigation, performance, network, and debugging tools; see current tool documentation
- Run Lighthouse audits, capture performance traces, inspect network requests
- Works with Claude Code, Cursor, Copilot via MCP
- Supports BYOK/local LLMs through MCP clients
- <a href="https://github.com/ChromeDevTools/chrome-devtools-mcp" rel="nofollow">GitHub</a> | official maintained repository

#### Cloudflare Browser Run

Managed browser infrastructure for AI agents:
- Chrome DevTools Protocol (CDP) direct endpoint
- MCP client support (Claude, Cursor, OpenCode)
- Session recordings, Live View, WebMCP, and `/json` schema extraction with Workers AI or BYOK
- Free Workers plan / $5+/mo paid
- <a href="https://developers.cloudflare.com/browser-run/" rel="nofollow">Browser Run</a>

Typed session and DevTools methods were added in September. Browser binding, direct CDP, and MCP integrations have different interfaces and limits; check the documented path for your agent. <a href="https://developers.cloudflare.com/changelog/post/2026-09-21-browser-binding-methods/" rel="nofollow">🔗</a>.

#### Recommendations by Use Case

**Free + Local LLM:** Cline + Ollama, OpenHands + Qwen3 Coder, bolt.diy + Ollama

**Fast API Iteration:** Groq (speed) + Cerebras (check account limits)

**Web Development:** Chrome DevTools MCP + Cline (local browser debugging)

**Many Models:** OpenRouter (unified API)

**Production Inference:** NVIDIA NIM, Cerebras

> 💡 **Pro Tip:** Combine Chrome DevTools MCP with a local LLM (Ollama) via Cline for local-model-backed web development and debugging.

### Self-Hosting Guide 🖥️

A practical guide to running models on your own hardware.

#### Benefits

| Benefit | Description |
|---------|-------------|
| **Privacy** | Data can remain local if the runtime, tools, and integrations are configured accordingly |
| **Cost Control** | No model API bill for local inference; hardware, energy, and maintenance remain |
| **Customization** | Fine-tune models for specific needs |
| **No Rate Limits** | Capacity is limited by memory, throughput, concurrency, and tooling |
| **Offline Access** | Work without internet |

#### Quick Start with Ollama

For installation and usage instructions, refer to the <a href="https://ollama.com" rel="nofollow">official Ollama documentation</a>.

Choose a supported small checkpoint first, verify its license and download size, and test with realistic context before increasing model size. Official setup and model support: <a href="https://docs.ollama.com/" rel="nofollow">🔗</a> <a href="https://ollama.com/library" rel="nofollow">🔗</a>.

#### Local GPU Quick Guide

**Recommended apps (local-first):**
- <a href="https://ollama.com" rel="nofollow">Ollama</a> - Simple local runtime with a local HTTP API
- <a href="https://lmstudio.ai" rel="nofollow">LM Studio</a> - Desktop UI for downloading and running models locally
- <a href="https://github.com/ggerganov/llama.cpp" rel="nofollow">llama.cpp</a> - Fast local inference (CPU/GPU), great for quantized models
- <a href="https://github.com/open-webui/open-webui" rel="nofollow">Open WebUI</a> - Optional local web UI (pairs well with local runtimes)

**If you want “server-style” hosting (advanced):**
- <a href="https://github.com/vllm-project/vllm" rel="nofollow">vLLM</a> - High-throughput serving for NVIDIA GPUs
- <a href="https://github.com/sgl-project/sglang" rel="nofollow">SGLang</a> - Structured generation and serving workflows

**Practical setup tips:**
1. Install the latest NVIDIA drivers (enable GPU acceleration in your chosen app)
2. Start with smaller quantized models (Q4 is a common “best default”)
3. Keep context windows realistic for local hardware (lower context = faster, less memory)
4. Watch VRAM first, then system RAM; reduce model size or quantization if either saturates
5. Prefer running locally on `localhost` and only expose to LAN if you understand firewall rules

**Example hardware configurations:**
| Hardware | Good starting point | Notes |
|----------|---------------------|------|
| **Consumer GPU (24-32 GB VRAM)** | 7B-32B quantized | e.g., RTX 5090 (32 GB), RTX 4090, RTX 3090 - great for chat/coding |
| **Pro GPU (48-80 GB VRAM)** | 14B-70B quantized | e.g., A6000, A100; coding agents, longer contexts |
| **Multi-GPU (160+ GB VRAM)** | 70B+ quantized | e.g., 2×A100; larger open-source models |
| **CPU-only (32–64 GB RAM)** | 7B–14B quantized | Slower but viable for offline chat; keep context moderate |

#### Deployment Options

| Option | Best For | Pros | Cons |
|--------|----------|------|------|
| **Local Machine** | Personal use | Simple, no latency | Limited hardware |
| **Dedicated Server** | Team use | Full control | Maintenance |
| **Cloud GPU Rental** | Experimentation | On-demand | Hourly costs |
| **Kubernetes** | Enterprise | Scalable | Complex |

### Cost Analysis 💰

Comprehensive pricing comparisons and cost calculations.

#### Pricing Tiers

Tiers below refer to **standard input tokens per 1M**, not output prices or monthly subscriptions. Output, cache-write, long-prompt, peak-time, and tool charges must be added separately.

| Tier | Input price band | Example current model |
|------|------------------|-----------------------|
| Free allowance | Account/model-specific quota | Gemini free tier, Groq Free, Mistral Free mode |
| Budget | Up to $0.50 | GPT-6 Luna; Meta Muse Ember; Claude Haiku 5.5; MiniMax M3.1 Flash; DeepSeek V4.1 Flash |
| Mid-range | Over $0.50 to $5.00 | GPT-6.1 Terra ($1.00); GPT-6.1 Sol ($2.00); Gemini 4 Carbon ($2.00 intro / $4.00 list); Kimi K3.1 Pro ($2.00); Claude Sonnet/Opus 5.5; Meta Muse Wonder ($4.00) |
| Premium | Over $5.00 | Claude Fable 5.2 ($8.00); GPT-6 Astra ($10.00); approved high-end specialist APIs |

Mistral Large 4's temporary launch rate ($0.68 sale / $1.36 list) belongs in its own row, with the list rate shown alongside it.

#### Subscription Pricing (Monthly, USD)

**AI chat apps**

| Product | Plans (USD) | Notes | Official Source |
|--------|-------------|-------|:---:|
| **ChatGPT** | Go **$8**, Plus **$20**, Pro **$100** or **$200**, Business **$25/seat** (annual) or **$30/seat** (monthly), Enterprise (contact sales; also available on AWS Marketplace since 2026-11-09 00:00 UTC ⭐) | Two distinct Pro tiers since 2026-04-09 (both labeled "Pro" in-app); GPT-6 Astra and GPT-6.1 Sol/Terra included on Pro tiers, Business, and Enterprise; consumer prices are US-listed, Go localized in some markets | <a href="https://openai.com/chatgpt/pricing/" rel="nofollow">🔗</a> |
| **Claude** | Pro **$20**, Max **$100** (5×) or **$200** (20×), Team/Enterprise (see pricing) | Prices shown exclude applicable taxes; availability varies by region | <a href="https://www.anthropic.com/max" rel="nofollow">🔗</a> |
| **Google AI (Gemini)** | Free, Plus **$4.99**, Pro **$19.99**, Ultra **$99.99** (5× limits / 20TB storage) or **$200** (20× limits / 20TB storage) | US pricing; Plus price dropped from $7.99 on June 8, 2026 with storage doubled to 400GB; Ultra reduced from $249.99 at I/O 2026; $99.99 tier added with Gemini 3.5 Flash integration and Antigravity priority access | <a href="https://blog.google/products-and-platforms/products/google-one/google-ai-ultra/" rel="nofollow">🔗</a> |
| **Perplexity** | Free, Pro **$20**, Max **$200** ($2,000/yr annual), Enterprise (contact sales) | Max includes unlimited Labs and Perplexity Computer credits; annual Max billing is web only | <a href="https://www.perplexity.ai/hub/pricing" rel="nofollow">🔗</a> |
| **Microsoft Copilot** | Free, Microsoft 365 Premium **$19.99** (or $199.99/yr) | Consumer Copilot is sold via Microsoft 365 Premium; standalone Copilot Pro no longer offered to new customers and stopped renewing after 2026-08-01 | <a href="https://www.microsoft.com/en-us/microsoft-365/premium" rel="nofollow">🔗</a> |

**Coding assistants**

| Tool | Plans (USD) | Notes | Official Source |
|------|-------------|-------|:---:|
| **GitHub Copilot** | Free **$0**, Pro **$10** including **$5** monthly AI Credits, Pro+ **$39** including **$31** AI Credits, Business **$19/user**, Enterprise **$39/user** | Usage-based billing since June 1, 2026; chat, agent mode, code review, cloud agent, CLI, and apps draw from GitHub AI Credits | <a href="https://github.com/features/copilot/plans" rel="nofollow">🔗</a> |
| **Claude Code** | Pro **$20**, Max **$100** (5×) or **$200** (20×), Team/Enterprise (see pricing) | Interactive Claude Code included in the Claude subscription; Agent SDK, `claude -p` and GitHub Actions bill against separate metered credits since 2026-06-15 | <a href="https://www.anthropic.com/max" rel="nofollow">🔗</a> |
| **Devin Desktop (formerly Windsurf)** | Free (light quota), Pro **$20**, Teams from **$40** flex seat or **$80** full user, Max **$200** | Quota-based plans since March 2026; rebranded by Cognition 2026-06-02 | <a href="https://devin.ai/pricing" rel="nofollow">🔗</a> |
| **JetBrains AI (AI Assistant + Junie)** | AI Pro **$10/mo**, AI Ultimate **$249/yr**; included in All Products Pack | Junie GA 2026-06-17; BYOK and local models supported | <a href="https://www.jetbrains.com/ai-ides/buy/" rel="nofollow">🔗</a> |
| **Cursor** | Hobby **$0**, Pro **$20**, Pro+ (3× usage) and Ultra (20× usage) tiers, Teams **$40/user**, Enterprise (contact sales) | Paid plans draw from monthly credit pools; individual tiers differ by usage multiplier | <a href="https://cursor.com/pricing" rel="nofollow">🔗</a> |

Subscription access and API usage are separate entitlements. Listed prices are USD examples; tax, annual commitments, region, account eligibility, model quotas, and metered overages can change the effective bill. Check the linked plan before purchasing.

#### Model Pricing Comparison

Selected API rate comparisons. Current releases use the linked rate cards; older model entries are retained as historical reference, not a claim of globally cheapest access. As of 2026-11-11 23:09 UTC ⭐.

| Model | Input | Output | Cached Input | Best For | Source |
|-------|-------|--------|--------------|----------|--------|
| **Meta Muse Ember** | $0.10 (<=200K) / $0.30 (>200K) | $0.50 / $1.50 | $0.004 / $0.012 read | Ultra-low-cost multimodal reasoning (1M context, 512K max output); released 2026-11-09 00:00 UTC ⭐ | <a href="https://research.meta.ai/" rel="nofollow">🔗</a> |
| **GPT-6.1 Terra** | $1.00 | $5.00 | $0.05 read (95% off) | Fast mid-tier frontier coding and reasoning (50% cheaper than GPT-5.6 Terra); released 2026-10-26 00:00 UTC ⭐ | <a href="https://developers.openai.com/api/docs/models/gpt-6.1-terra" rel="nofollow">🔗</a> |
| **Gemini 4 Carbon** | $2.00 intro / $4.00 list | $10.00 intro / $20.00 list | $0.10 read | Frontier reasoning and agentic workflows (intro rate through 2026-11-30); GA 2026-11-10 00:00 UTC ⭐ | <a href="https://ai.google.dev/gemini-api/docs/pricing" rel="nofollow">🔗</a> |
| **Kimi K3.1 Pro** | $2.00 | $10.00 | $0.20 read (90% off) | Open-weight 2.8T MoE frontier model (65.7% Terminal-Bench 4.0); released 2026-11-04 00:00 UTC ⭐ | <a href="https://platform.moonshot.ai/" rel="nofollow">🔗</a> |
| **Meta Muse Wonder** | $4.00 | $20.00 | $0.20 read | Flagship Meta multimodal reasoning model (1M context); released 2026-10 00:00 UTC | <a href="https://research.meta.ai/" rel="nofollow">🔗</a> |
| **Claude Fable 5.2** | $8.00 | $40.00 | $0.20 read | Flagship Anthropic Mythos-class coding and reasoning (20% price cut vs 5.1); released 2026-11-09 00:00 UTC ⭐ | <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a> |
| **MiniMax M3.1 Flash** | $0.15 | $0.60 | $0.015 read (90% off) | Open-weight 1M-context multimodal MoE; released 2026-10-19 00:00 UTC ⭐ | <a href="https://www.minimax.io/news" rel="nofollow">🔗</a> |
| **GPT-6 Luna** | $0.10 | $0.50 | $0.01 read | Low-cost text/image requests; >272K surcharge | <a href="https://developers.openai.com/api/docs/models/gpt-6-luna" rel="nofollow">🔗</a> |
| **GPT-6.1 Sol** | $2.00 | $10.00 | $0.10 read | Coding/tools via Responses; >272K surcharge | <a href="https://developers.openai.com/api/docs/models/gpt-6.1-sol" rel="nofollow">🔗</a> |
| **Claude Haiku 5.5** | $0.10 / $0.50 | $0.50 / $2.50 | $0.01 / $0.05 read | <=100K / >100K prompt, including cache | <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a> |
| **Claude Sonnet 5.5** | $2.00 | $10.00 | $0.10 read | Full 1M standard context | <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a> |
| **Claude Opus 5.5** | $4.00 | $20.00 | $0.20 read | Full 1M standard context | <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a> |
| **Grok 4.7** | $2.00 / $4.00 | $6.00 / $12.00 | $0.50 / $1.00 read | Up to / over 200K prompt | <a href="https://docs.x.ai/developers/models/grok-4.7" rel="nofollow">🔗</a> |
| **Mistral Large 4** | $0.68 sale / $1.36 list | $2.04 sale / $4.08 list | $0.07 sale / $0.14 list | Open weights released 2026-10-29 00:00 UTC ⭐; hosted API sale continues | <a href="https://docs.mistral.ai/models/mistral-large-4-0" rel="nofollow">🔗</a> |
| **Llama 3.1 8B Instant** (Groq) | $0.05 | $0.08 | - | Lowest verified public direct text API price | <a href="https://groq.com/pricing" rel="nofollow">🔗</a> |
| **Mercury 2.5 Preview** | $0.04 | $0.15 | $0.004 (hit) | Diffusion reasoning LLM; 260K context; ~1,107 tok/s output; released 2026-08-31 00:00 UTC | <a href="https://openrouter.ai/inception/mercury-2.5-preview" rel="nofollow">🔗</a> |
| **GPT OSS 20B** (Groq) | $0.075 | $0.30 | $0.0375 | Cheap open-weight routing and agents | <a href="https://groq.com/pricing" rel="nofollow">🔗</a> |
| **Gemini 2.5 Flash-Lite** | $0.10 | $0.40 | $0.01 | Prior active users only; not available to new projects | <a href="https://ai.google.dev/gemini-api/docs/pricing" rel="nofollow">🔗</a> |
| **Gemini 3.7 / 3.8 Flash** | $0.75 (intro through 2026-12-31) | $3.75 (intro) | $0.075 | 1M context; coding + agentic workhorse; 3.8 Flash released 2026-09-02 | <a href="https://ai.google.dev/gemini-api/docs/pricing" rel="nofollow">🔗</a> |
| **DeepSeek-V4.1-Flash** | $0.15 off-peak / $0.30 peak | $0.60 off-peak / $1.20 peak | $0.003 - $0.006 (hit) | Strong price/performance for long-context work; supersedes V4-Flash (2026-09-10); peak hours 01:00-04:00 and 06:00-10:00 UTC weekdays | <a href="https://api-docs.deepseek.com/quick_start/pricing" rel="nofollow">🔗</a> |
| **Mistral Small 4** | $0.15 | $0.60 | - | Low-cost coding and multimodal work | <a href="https://docs.mistral.ai/models/model-cards/mistral-small-4-0-26-03" rel="nofollow">🔗</a> |
| **Command R** (Cohere) | $0.15 | $0.60 | - | RAG and tool use | <a href="https://docs.cohere.com/docs/command-r" rel="nofollow">🔗</a> |
| **GPT-5.4 nano** | $0.20 | $1.25 | $0.02 | Earlier small-model tier | <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a> |
| **Claude Haiku 4.5** | $1.00 | $5.00 | $0.10 (read) | Earlier Claude small-model tier | <a href="https://claude.com/pricing" rel="nofollow">🔗</a> |
| **GPT-5.6 Luna** | $0.20 | $1.20 | $0.02 | Cheapest current GPT-5.6 tier; price cut 2026-07-30 | <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a> |
| **Kimi K3** | $3.00 | $15.00 | $0.30 (hit, 90% cached) | Open-weight frontier model; weights released 2026-07-27 under the Kimi K3 License (104B active params); 2.8T MoE, 1M context, native vision | <a href="https://www.kimi.com/blog/kimi-k3" rel="nofollow">🔗</a> |
| **Meta Muse Spark 1.3** | $1.25 | $4.25 | $0.15 (hit) | Agentic coding update to 1.2; ~20% fewer tool calls, ~25% fewer tokens; released 2026-09-02 00:00 UTC | <a href="https://research.meta.ai/blog/introducing-muse-spark-1-3" rel="nofollow">🔗</a> |
| **Grok 4.6** | $2.00 (<200K) / $4.00 (200K+) | $6.00 (<200K) / $12.00 (200K+) | $0.50 (hit) | Earlier xAI frontier model (2026-08-12); 500K context; requests reaching 200K prompt tokens bill at the higher tier | <a href="https://docs.x.ai/developers/pricing" rel="nofollow">🔗</a> |
| **GPT-6 Astra** | $10.00 | $50.00 | $1.00 (hit) / $12.50 (cache write) | 1.05M context; 96.0% GPQA Diamond; staged rollout Pro/Business/Enterprise/API first; released 2026-09-03 00:00 UTC | <a href="https://openai.com/index/gpt-6-astra/" rel="nofollow">🔗</a> |
| **Grok 4.3** | $1.25 | $2.50 | $0.20 | xAI mid-tier at the current public rate card | <a href="https://docs.x.ai/developers/pricing" rel="nofollow">🔗</a> |
| **Qwen 3.8** | $2.00 | $6.00 | - | GA on Alibaba Cloud Model Studio 2026-08-03; open checkpoint Qwen3.8-2.4T-A95B on Hugging Face | <a href="https://www.alibabacloud.com/help/en/model-studio/models" rel="nofollow">🔗</a> |
| **GLM-5.3** | $1.40 | $4.40 | - | Zhipu flagship (2026-08-14); open weights released 2026-08-28 (custom GLM-5.3 license) | <a href="https://docs.z.ai/" rel="nofollow">🔗</a> |
| **GLM-5.3-Flash** | $0.15 | $0.50 | - | First natively multimodal GLM-5 (text/image/video), 320B/18B MoE, 1M context, MIT weights; released 2026-08-26 | <a href="https://z.ai/blog/glm-5.3-flash" rel="nofollow">🔗</a> |
| **Claude Sonnet 5** | $2.00 | $10.00 | $0.20 (read) | $2/$10 intro pricing made permanent; planned 2026-09-01 increase cancelled | <a href="https://claude.com/pricing" rel="nofollow">🔗</a> |
| **Claude Fable 5.1** | $10.00 | $50.00 | $0.25 (read, 75% cut) | Mythos-class update; cache reads $1.00 → $0.25; June 2026 cutoff; released 2026-09-01 00:00 UTC | <a href="https://www.anthropic.com/claude-fable-and-mythos-5-1" rel="nofollow">🔗</a> |

#### Self-Hosting vs API (Monthly)

Compare the same workload and service requirements. A single GPU cannot serve every model or any arbitrary monthly token volume.

| Cost component | API | Self-hosted |
|----------------|-----|-------------|
| Model usage | Input × input rate + output × output rate | Measured GPU/CPU hours for the workload |
| Caching | Read/write/storage rules vary | KV cache consumes memory; serving cache needs storage |
| Idle capacity | Often no model charge between requests | Rental or owned hardware may keep costing money |
| Scale and reliability | Rate limits and provider availability | Replicas, orchestration, networking, maintenance |
| Additional costs | Tools, searches, storage, retries, tax | Storage, egress, energy, administration, depreciation |

Illustration: 1M uncached input tokens plus 1M output tokens on GPT-6 Luna at the standard short-prompt rate cost **$0.60**, excluding tools and tax. A GPU billed at a quoted hourly rate costs that rate × billed hours; a full 30-day month is 720 hours. Break-even requires measured throughput and model quality, not a universal monthly GPU fee. <a href="https://developers.openai.com/api/docs/models/gpt-6-luna" rel="nofollow">🔗</a>.

## Reference 📖

Reference materials including glossary, comparison tables, and data sources.

### Glossary 📖

Definitions of common terms used throughout the documentation.

#### A-E

| Term | Definition |
|------|------------|
| **Agent** | AI system that autonomously performs tasks and interacts with environments |
| **API** | Interface for programmatically accessing AI models |
| **Attention Mechanism** | Neural network component focusing on relevant input parts |
| **Benchmark** | Standardized test measuring model performance |
| **Chain-of-Thought (CoT)** | Prompting technique showing step-by-step reasoning |
| **Computer Use** | An agent driving a real desktop or browser through screenshots, mouse and keyboard rather than an API |
| **Decisions API** | Calibrated zero-output-token scoring endpoint returning probabilities across binary, categorical, or rubric criteria (e.g. OpenAI Decisions API, Google `gemini-decision-1`) |
| **Diffusion LLM (dLLM)** | LLM that generates and refines text in parallel via denoising passes instead of left-to-right autoregressive decoding (e.g. Mercury 2.5 Preview, Celeris-1) |
| **dLLM** | See Diffusion LLM |
| **Diarization** | Identifying and labelling distinct speakers in an audio stream (e.g. Muse Voice Transcribe handles 20+ speakers) |

#### F-L

| Term | Definition |
|------|------------|
| **Fine-Tuning** | Adapting pre-trained model to specific tasks |
| **Frontier Model** | State-of-the-art proprietary model |
| **GPU** | Hardware accelerator essential for ML |
| **LLM** | Large Language Model |
| **LoRA** | Efficient fine-tuning method |

#### M-R

| Term | Definition |
|------|------------|
| **MCP** | Model Context Protocol for tool interaction |
| **MMLU** | Massive Multitask Language Understanding benchmark |
| **MoE** | Mixture of Experts architecture |
| **Multimodal** | Processing multiple input types |
| **Open Weights** | Model whose trained parameters are publicly downloadable, though the license may restrict use |
| **Prompt Caching** | Billing previously processed input tokens at a discounted cache-hit rate |
| **Peak / Off-peak Pricing** | Time-of-day API rates; DeepSeek bills 50% less outside its 01:00-04:00 and 06:00-10:00 UTC peak windows |
| **Reasoning Effort** | API knob (low / medium / high / xhigh / max) that sets how many thinking tokens a model spends before answering; benchmark scores are usually quoted at a named effort level |
| **RAG** | Retrieval-Augmented Generation |

#### S-Z

| Term | Definition |
|------|------------|
| **Self-Hosting** | Running models on own infrastructure |
| **SLM** | Small Language Model |
| **SWE-bench** | Benchmark for real GitHub issue resolution |
| **Token** | Basic unit of text processing |
| **VRAM** | GPU memory for model storage |
| **Watermark** | An invisible numerical signal embedded in model output to help identify AI-generated text; Anthropic applies it to Claude models released after 2026-08-02 per the EU AI Act |

**Terminology:** open weights describes access to parameters; open source depends on license and released artifacts. GA describes a provider's availability status, not benchmark quality. A reasoning effort is a compute setting, while a knowledge cutoff is a training-data boundary.

### Comparison Tables 📊

Side-by-side comparisons of AI models sorted by various criteria.

#### Sort by Latest Update (Default)

Selected public releases since the previous review. Dates are release dates, not the current verification timestamp; time defaults to 00:00 UTC when the source supplies a date only.

| Release date | Item | Primary catalog | Source |
|--------------|------|-----------------|--------|
| 2026-11-11 00:00 UTC ⭐ | Qwen4-Max-Preview; Gemini Decision 1; Grok Bot 1.0.1 | Frontier models; reasoning; cloud automation | <a href="https://www.alibabacloud.com/help/en/model-studio/models" rel="nofollow">🔗</a> <a href="https://blog.google/technology/developers/gemini-decisions-api/" rel="nofollow">🔗</a> <a href="https://x.ai/news" rel="nofollow">🔗</a> |
| 2026-11-10 00:00 UTC ⭐ | Gemini 4 Carbon GA; ElevenLabs Scribe v3 / Live; MiniMax H3-Image; Codex CLI 0.167.1; OpenCode 2.2.7 | Frontier models; STT; image generation; CLI tools | <a href="https://blog.google/technology/google-deepmind/gemini-4-carbon-available/" rel="nofollow">🔗</a> <a href="https://elevenlabs.io/blog/introducing-scribe-v3" rel="nofollow">🔗</a> <a href="https://developers.openai.com/codex/changelog" rel="nofollow">🔗</a> |
| 2026-11-09 00:00 UTC ⭐ | Claude Fable 5.2; Meta Muse Ember; Devin Desktop 3.12.43; Goose 1.58.0 | Frontier models; IDEs; CLI tools | <a href="https://www.anthropic.com/news/claude-fable-5-2-and-claude-mythos-5-2" rel="nofollow">🔗</a> <a href="https://research.meta.ai/" rel="nofollow">🔗</a> <a href="https://github.com/aaif-goose/goose/releases" rel="nofollow">🔗</a> |
| 2026-11-05 00:00 UTC ⭐ | Mistral Managed Agents preview; Cursor Voice Chat with Agents; Grok Build 1.0.77 | Cloud automation; IDEs; CLI tools | <a href="https://mistral.ai/news" rel="nofollow">🔗</a> <a href="https://cursor.com/changelog" rel="nofollow">🔗</a> |
| 2026-11-04 00:00 UTC ⭐ | Kimi K3.1 Pro; GPT Image 2.6 (Flare / Sunburst); Zed 1.27.0 | Free-source models; image generation; IDEs | <a href="https://platform.moonshot.ai/" rel="nofollow">🔗</a> <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a> <a href="https://zed.dev/releases/stable" rel="nofollow">🔗</a> |
| 2026-11-02 00:00 UTC ⭐ | Grok Bot 1.0 GA | Cloud automation | <a href="https://x.ai/news" rel="nofollow">🔗</a> |
| 2026-10-29 00:00 UTC ⭐ | Mistral Large 4 open weights (`Mistral-Large-4-1T-A52B`); IBM Granite Switch 4.1 | Free-source models; SLMs | <a href="https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B" rel="nofollow">🔗</a> <a href="https://huggingface.co/ibm-granite" rel="nofollow">🔗</a> |
| 2026-10-27 00:00 UTC ⭐ | Liquid AI LFM3 family (`LFM3-1.7B`, `VL-2B`, `Omni-2B`, `d1-2B`) | SLMs | <a href="https://huggingface.co/LiquidAI" rel="nofollow">🔗</a> |
| 2026-10-26 00:00 UTC ⭐ | GPT-6.1 Terra | Frontier models | <a href="https://developers.openai.com/api/docs/models/gpt-6.1-terra" rel="nofollow">🔗</a> |
| 2026-10-21 00:00 UTC ⭐ | Cohere Rerank 5 Pro / Fast | Reranking models | <a href="https://cohere.com/blog/rerank-5" rel="nofollow">🔗</a> |
| 2026-10-20 00:00 UTC ⭐ | Mistral Voxtral 3 (Mini TTS 3, Transcribe 3 Mini/Small/Realtime) | TTS; STT | <a href="https://docs.mistral.ai/resources/release-notes" rel="nofollow">🔗</a> |
| 2026-10-19 00:00 UTC ⭐ | MiniMax M3.1 Flash | Free-source models | <a href="https://www.minimax.io/news" rel="nofollow">🔗</a> |
| 2026-10-17 00:00 UTC ⭐ | DeepSeek-V4.1-Flash-1017 checkpoint | Free-source models | <a href="https://huggingface.co/deepseek-ai" rel="nofollow">🔗</a> |
| 2026-10-14 00:00 UTC ⭐ | Grok Voice 3.0 | TTS / speech-to-speech | <a href="https://x.ai/news/grok-voice-3" rel="nofollow">🔗</a> |
| 2026-10-07 00:00 UTC | Claude Haiku 5.5 | Frontier models | <a href="https://platform.claude.com/docs/en/models/overview" rel="nofollow">🔗</a> |
| 2026-10-06 00:00 UTC | Nano Banana 2.1; EmbeddingGemma 2 | Image generation; embeddings | <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> <a href="https://huggingface.co/google/embeddinggemma-2" rel="nofollow">🔗</a> |
| 2026-09-30 00:00 UTC | Embed 5 Pro / Fast | Embeddings | <a href="https://docs.cohere.com/changelog/embed-v5" rel="nofollow">🔗</a> |
| 2026-09-29 00:00 UTC | GPT-6.1 Sol | Frontier models | <a href="https://developers.openai.com/api/docs/changelog" rel="nofollow">🔗</a> |
| 2026-09-28 00:00 UTC | Claude Sonnet 5.5; Eleven v4 family | Frontier models; TTS | <a href="https://platform.claude.com/docs/en/models/overview" rel="nofollow">🔗</a> <a href="https://elevenlabs.io/docs/changelog/2026/9/28" rel="nofollow">🔗</a> |
| 2026-09-22 00:00 UTC | GPT-6 Luna; Claude Opus 5.5; Gemini 3.8 TTS | Frontier models; TTS | <a href="https://developers.openai.com/api/docs/changelog" rel="nofollow">🔗</a> <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> |
| 2026-09-21 00:00 UTC | Grok 4.7 | Frontier models | <a href="https://docs.x.ai/developers/release-notes" rel="nofollow">🔗</a> |
| 2026-09-15 00:00 UTC | Gemini 3.8 Live family | Multimodal models | <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> |

#### Release Windows (Month-level)

| 🏢 Company | 🤖 Model | 📅 Release Window | Notes | 🔗 Official Site |
|:---:|---|---|---|:---:|
| 🇨🇳 Alibaba | Qwen4-Max-Preview | 2026-11 | Flagship multimodal reasoning preview; 1M context, ~393K max output | <a href="https://www.alibabacloud.com/help/en/model-studio/models" rel="nofollow">🔗</a> |
| 🌐 Google DeepMind | Gemini 4 Carbon / Gemini Decision 1 | 2026-11 | 1M unified context; $2.00/$10.00 intro through 2026-11-30; Decision 1 zero-output-token scoring | <a href="https://blog.google/technology/google-deepmind/gemini-4-carbon-available/" rel="nofollow">🔗</a> |
| 🤖 Anthropic | Claude Fable 5.2 / Mythos 5.2 | 2026-11 | 20% price cut to $8.00/$40.00; 93.9% GPQA Diamond, 93.0% SWE-bench Pro; Mythos restricted to CVP/LSVP/Glasswing | <a href="https://www.anthropic.com/news/claude-fable-5-2-and-claude-mythos-5-2" rel="nofollow">🔗</a> |
| 🦙 Meta | Muse Ember / Muse Wonder | 2026-10 / 2026-11 | 1M context on Meta Model API; Ember $0.10/$0.50 (<=200K); Wonder $4.00/$20.00 | <a href="https://research.meta.ai/" rel="nofollow">🔗</a> |
| 🇨🇳 Moonshot AI | Kimi K3.1 Pro | 2026-11 | 2.8T/104B MoE open weights (Kimi License) and $2.00/$10.00 API; 65.7% Terminal-Bench 4.0 | <a href="https://platform.moonshot.ai/" rel="nofollow">🔗</a> |
| 🇫🇷 Mistral AI | Mistral Large 4 (Open Weights) / Voxtral 3 | 2026-10 | 1.05T/52B MoE open weights (Mistral Ecosystem Open-Weight License); Voxtral 3 TTS and STT | <a href="https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B" rel="nofollow">🔗</a> |
| 🤖 OpenAI | GPT-6.1 Terra / GPT Image 2.6 | 2026-10 / 2026-11 | GPT-6.1 Terra $1.00/$5.00 (95% cache discount), 1.05M context; GPT Image 2.6 Flare/Sunburst | <a href="https://developers.openai.com/api/docs/models/gpt-6.1-terra" rel="nofollow">🔗</a> |
| 🇨🇳 MiniMax | MiniMax M3.1 Flash / H3-Image | 2026-10 / 2026-11 | M3.1 Flash open-weight 1M MoE ($0.15/$0.60); H3-Image 4K up to 20MP open weights | <a href="https://www.minimax.io/news" rel="nofollow">🔗</a> |
| 🐡 Sakana AI | Fugu Ultra v2.0 / Max v1.0 | 2026-09 | Routes across a pool of frontier/specialist models; 1M context; not available in EU/EEA | <a href="https://sakana.ai/fugu-release/" rel="nofollow">🔗</a> |
| 🔬 DeepSeek | DeepSeek-V4.1-Flash | 2026-09 | 552B MoE Causal Encoder-Decoder; native multimodal; supersedes V4-Flash/Vision-Exp; MIT open weights | <a href="https://api-docs.deepseek.com/news/news260910/" rel="nofollow">🔗</a> |
| 🤖 OpenAI | GPT-6 Astra | 2026-09 | Successor to GPT-5.6 Sol; 1.05M context; 96.0% GPQA Diamond; $10.00/$50.00 | <a href="https://openai.com/index/gpt-6-astra/" rel="nofollow">🔗</a> |
| 🦙 Meta | Muse Spark 1.3 | 2026-09 | Agentic coding update to 1.2; ~20% fewer tool calls, ~25% fewer tokens | <a href="https://research.meta.ai/blog/introducing-muse-spark-1-3" rel="nofollow">🔗</a> |
| 🚀 xAI | Grok 4.6 | 2026-08 | Frontier agentic model; 500K context; tiered $2/$6 and $4/$12 | <a href="https://x.ai/news/grok-4-6" rel="nofollow">🔗</a> |
| 🌐 Google DeepMind | Gemini 3.8 Flash | 2026-09 | Successor to 3.7 Flash; same introductory $0.75/$3.75 through 2026-12-31; 3.8 Flash Cyber restricted to Fairwind Program | <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/" rel="nofollow">🔗</a> |
| 🤖 Anthropic | Claude Fable 5.1 / Mythos 5.1 | 2026-09 | Mythos-class update; 75% cache-read price cut; June 2026 cutoff; Mythos restricted to Glasswing/CVP/LSVP | <a href="https://www.anthropic.com/claude-fable-and-mythos-5-1" rel="nofollow">🔗</a> |
| 🦙 Meta | Muse Voice Transcribe | 2026-09 | First Meta real-time audio perception model; streaming ASR + 20+ speaker diarization + endpointing; $0.18/audio hour | <a href="https://research.meta.ai/blog/introducing-muse-voice-transcribe" rel="nofollow">🔗</a> |
| 🧪 Inception Labs | Mercury 2.5 Preview | 2026-08 | Diffusion reasoning LLM; 260K context; ~1,107 tok/s; OpenAI-compatible | <a href="https://openrouter.ai/inception/mercury-2.5-preview" rel="nofollow">🔗</a> |
| 🇨🇳 Tencent | Hy4 preview | 2026-08 | 770B/49B MoE; 1M context; Gated DeepSeek Sparse Attention; Apache 2.0 open weights | <a href="https://www.tencent.com/tencent-releases-and-open-sources-tencent-hy4-preview" rel="nofollow">🔗</a> |
| 🇨🇳 Zhipu AI | GLM-5.3 | 2026-08 | Coding + cyber-defense flagship; $1.40/$4.40; open weights released 2026-08-28 (custom license) | <a href="https://z.ai/blog/glm-5.3" rel="nofollow">🔗</a> |
| 🇨🇳 Zhipu AI | GLM-5.3-Flash | 2026-08 | First natively multimodal GLM-5; 320B/18B MoE; 1M context; MIT weights; $0.15/$0.50 | <a href="https://z.ai/blog/glm-5.3-flash" rel="nofollow">🔗</a> |
| 🌐 Google DeepMind | Gemini 3.6 / 3.7 Flash | 2026-07 / 2026-08 | Intro $0.75/$3.75 through 2026-12-31, then $1.50/$7.50 | <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> |
| 🇨🇳 Alibaba | Qwen3.8-Max | 2026-08 | GA at $2.00/$6.00; open Qwen3.8-2.4T-A95B checkpoint on Hugging Face | <a href="https://www.alibabacloud.com/help/en/model-studio/models" rel="nofollow">🔗</a> |
| 🦙 Meta | Muse Spark 1.2 / Muse Glimmer 30B | 2026-08 | Global Meta Model API at $1.25/$4.25; Glimmer 30B Apache 2.0 open weights | <a href="https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2" rel="nofollow">🔗</a> |
| 🔬 DeepSeek | V4-Pro / V4-Flash open weights | 2026-08 | MIT open weights (1.7T / 304B); peak/off-peak API pricing | <a href="https://api-docs.deepseek.com/news" rel="nofollow">🔗</a> |
| 🤖 Anthropic | Claude Opus 5 | 2026-07 | New Opus flagship at $5/$25; 96.0% SWE-bench Verified | <a href="https://www.anthropic.com/news/claude-opus-5" rel="nofollow">🔗</a> |
| 🤖 OpenAI | GPT-5.6 | 2026-07 | Sol/Terra/Luna three-tier family; repriced 2026-07-30: Sol $4/$20 promo, Terra $2/$12, Luna $0.20/$1.20 | <a href="https://openai.com/index/gpt-5-6/" rel="nofollow">🔗</a> |
| 🇨🇳 Moonshot AI | Kimi K3 | 2026-07 | 2.8T MoE open-weight frontier; 1M context; $3.00/$15.00; 90% cache-hit discount; open weights promised by 2026-07-27 | <a href="https://www.kimi.com/blog/kimi-k3" rel="nofollow">🔗</a> |
| 🇨🇳 Meta | Meta Muse Spark 1.1 | 2026-07 | Closed-weights frontier multimodal reasoning; agentic tool and computer use; 1M context; API-only (Meta Model API) | <a href="https://ai.meta.com/blog/introducing-muse-spark-meta-model-api" rel="nofollow">🔗</a> |
| 🇨🇳 MiniMax | M2 / M2.1 | 2026-07 | Open-source MoE (230B/10B active); 1M context; Apache 2.0; $0.30/$1.20 API | <a href="https://www.minimax.io/news/minimax-m2" rel="nofollow">🔗</a> |
| 🌐 Google DeepMind | Gemini Omni Flash | 2026-06 | $0.10/s video generation; any-to-any multimodal; conversational editing | <a href="https://deepmind.google/models/gemini/" rel="nofollow">🔗</a> |
| 🌐 Google DeepMind | Nano Banana 2 Lite | 2026-06 | Fastest Gemini Image; 4s gen; $0.034/1K images | <a href="https://deepmind.google/models/gemini/" rel="nofollow">🔗</a> |
| 🤖 Anthropic | Claude Fable 5 | 2026-06 | First publicly available Mythos-class model; $10/$50; free on subscription through June 22 | <a href="https://www.anthropic.com/" rel="nofollow">🔗</a> |
| 🤖 Anthropic | Claude Mythos 5 | 2026-06 | Restricted to Project Glasswing partners; same model as Fable 5 with safeguards lifted | <a href="https://www.anthropic.com/" rel="nofollow">🔗</a> |
| 🇨🇳 Alibaba | Qwen3.7-Max | 2026-05 | Proprietary; $2.50 / $7.50 | <a href="https://qwenlm.github.io/" rel="nofollow">🔗</a> |
| 🇨🇳 Zhipu AI | GLM-5.2 | 2026-06 | 753B params, 1M context, MIT open-weight; AIME 2026 99.2%; API $1.40/$4.40 | <a href="https://z.ai/" rel="nofollow">🔗</a> |
| 🌐 Google DeepMind | Gemini 3.5 Flash | 2026-05 | GA at I/O 2026; 4x faster than 3.1 Pro | <a href="https://deepmind.google/models/gemini/" rel="nofollow">🔗</a> |
| 🌐 Google DeepMind | Gemini Omni Flash | 2026-05 | Any-to-any multimodal creation; rolling out to AI Plus/Pro/Ultra | <a href="https://deepmind.google/models/gemini/" rel="nofollow">🔗</a> |
| 🤖 Anthropic | Claude Opus 4.8 | 2026-05 | Improved Opus 4.7; SWE-bench 88.6%; fast mode $10/$50 | <a href="https://www.anthropic.com/" rel="nofollow">🔗</a> |
| 🚀 xAI | Grok 4.20 / 4.3 / 4 Fast | 2026-05 | Major price cuts; Grok 4.20 now $1.25/$2.50; 4 Fast → 4.3 alias | <a href="https://x.ai/" rel="nofollow">🔗</a> |
| 🤖 Anthropic | Claude Mythos Preview | 2026-04 | Invitation-only via Project Glasswing | <a href="https://www.anthropic.com/" rel="nofollow">🔗</a> |
| 🤖 OpenAI | GPT-5.5 Instant | 2026-05 | Default ChatGPT model since 2026-05-05 | <a href="https://openai.com/" rel="nofollow">🔗</a> |
| 🚀 xAI | Grok 4.3 | 2026-05 | Always-on reasoning; $1.25 / $2.50 | <a href="https://x.ai/" rel="nofollow">🔗</a> |
| 🧠 MiniMax | MiniMax M2.5 | 2026-02 | $0.30 / $1.20 | <a href="https://platform.minimax.io/docs/guides/models-intro" rel="nofollow">🔗</a> |
| 🇨🇳 Alibaba/Qwen | Qwen 3.5-Max | 2026-02 | Open-source release window | <a href="https://qwenlm.github.io/" rel="nofollow">🔗</a> |
| 🌐 Google DeepMind | Gemini 3.1 Flash-Lite | 2026-02 | Budget Gemini model | <a href="https://ai.google.dev/gemini-api/docs/models" rel="nofollow">🔗</a> |
| 🌐 Google DeepMind | Gemini 3 Pro | 2026-01 | Tiered pricing | <a href="https://deepmind.google/models/gemini/" rel="nofollow">🔗</a> |
| 🤖 OpenAI | GPT-5.4 family | 2026-03 | GPT-5.4, GPT-5.4 mini, GPT-5.4 nano | <a href="https://openai.com/news/?display=list" rel="nofollow">🔗</a> |
| 🤖 OpenAI | GPT-4.1 family | 2026-04 | GPT-4.1 ($2/$8), GPT-4.1 mini ($0.40/$1.60), GPT-4.1 nano ($0.10/$0.40); 1M context; June 2024 cutoff; retired from ChatGPT Feb 13, 2026; API still available | <a href="https://openai.com/" rel="nofollow">🔗</a> |
| 🇫🇷 Mistral AI | Mistral Large 3 | 2025-11 | Apache 2.0 open-source, 123B params | <a href="https://mistral.ai/news/" rel="nofollow">🔗</a> |

September through November 2026 public releases are listed in the latest-update reference above. Month-only dates in historical rows are approximate release windows, not invented exact launch timestamps. Restricted announcements and planned weight releases are excluded from current release comparisons.

#### Sort by Price (Cheapest)

Selected current standard text rates, sorted by uncached input price. This is not an exhaustive cheapest-model ranking; output volume and prompt thresholds can change the total cost.

| Model | Input / output per 1M | Conditions |
|-------|------------------------|------------|
| GPT-6 Luna | $0.10 / $0.50 | Prompt <=272K; cache and tools separate |
| Meta Muse Ember | $0.10 / $0.50 | Prompt <=200K ($0.30 / $1.50 above 200K); cached read $0.004 |
| Claude Haiku 5.5 | $0.10 / $0.50 | Prompt <=100K including cached tokens |
| MiniMax M3.1 Flash | $0.15 / $0.60 | Cached read $0.015; open weights also available |
| DeepSeek-V4.1-Flash | $0.15 / $0.60 | Off-peak; peak $0.30 / $1.20 |
| Gemini 3.5 Flash-Lite | $0.30 / $2.50 | Eligible new-project model; free quota separate |
| Mistral Large 4 | $0.68 / $2.04 | Temporary hosted sale (list $1.36 / $4.08); open weights released 2026-10-29 00:00 UTC ⭐ |
| GPT-6.1 Terra | $1.00 / $5.00 | Prompt <=272K; cached read $0.05 (95% off) |
| Gemini 4 Carbon | $2.00 / $10.00 | Intro through 2026-11-30 (list $4.00 / $20.00); cached read $0.10 |
| Kimi K3.1 Pro | $2.00 / $10.00 | Cached read $0.20; open weights also available |
| GPT-6.1 Sol | $2.00 / $10.00 | Prompt <=272K |
| Claude Sonnet 5.5 | $2.00 / $10.00 | Full 1M context at standard rate |
| Grok 4.7 | $2.00 / $6.00 | Prompt <=200K |
| Claude Opus 5.5 | $4.00 / $20.00 | Full 1M context at standard rate |
| Meta Muse Wonder | $4.00 / $20.00 | Full 1M context; cached read $0.20 |
| Claude Fable 5.2 | $8.00 / $40.00 | Full 1M context; cached read $0.20 |
| GPT-6 Astra | $10.00 / $50.00 | Prompt <=272K |

Sources and cache tiers: <a href="#model-pricing-comparison" rel="nofollow">Model Pricing Comparison</a>.

#### Sort by Performance (Coding)

| Rank | Model | SWE-bench Verified | Self-Host |
|------|-------|:------------------:|:---------:|
| 1 | **Claude Opus 5** | 96.0% | ❌ |
| 2 | **Claude Mythos 5.1 / 5.2** | 95.5%+ (93.0% SWE-bench Pro on 5.2) | ❌ |
| 3 | **Claude Fable 5.2** | - (93.0% SWE-bench Pro) | ❌ |
| 4 | **Claude Sonnet 5** | 92.4% | ❌ |
| 5 | **GPT-5.5 Pro** | 92.3% | ❌ |
| 6 | **Claude Opus 4.8** | 88.6% | ❌ |
| 7 | **Claude Opus 4.7** | 87.6% | ❌ |
| 8 | **GPT-5.3-Codex** | 85.0% | ❌ |
| 9 | **Claude Opus 4.6** | 80.8% | ❌ |
| 9 | **Gemini 3.1 Pro** | 80.6% | ❌ |
| 11 | **Kimi K3 / K3.1 Pro** | - (65.7% Terminal-Bench 4.0 on K3.1 Pro) | ✅ |
| 12 | **MiniMax M3.1 Flash** | - (73.7% DeepSWE v1.1) | ✅ |
| 13 | **GLM-5.2** | - | ✅ |

**Reading scores:** SWE-bench Verified, SWE-bench Pro, DeepSWE, LiveCodeBench, and Terminal-Bench are different tests. Results require the named model snapshot, agent harness, tools, reasoning budget, and evaluation date. Missing comparable results are shown as `-`; a new version does not inherit its predecessor's score.

#### Sort by Context Window

Selected API/checkpoint limits, sorted by advertised maximum. Large windows do not guarantee accurate retrieval or affordable serving at that length.

| Context | Model family | Deployment caveat |
|---------|--------------|-------------------|
| 10M | Llama 4 Scout | Checkpoint/runtime configuration and substantial KV-cache memory |
| 1.05M | GPT-6 Astra / GPT-6.1 Sol / GPT-6.1 Terra / GPT-6 Luna | Input/cache 2x and output 1.5x above 272K prompt |
| 1M | Claude Fable 5.2 / Opus 5.5 / Sonnet 5.5 / Haiku 5.5 | Haiku price tier changes above 100K prompt |
| 1M | Gemini 4 Carbon / Gemini 3.8 Flash | Unified multimodal context; intro rate on Carbon through 2026-11-30 |
| 1M | Meta Muse Wonder / Muse Ember | Muse Ember price tier changes above 200K prompt; up to 512K max output |
| 1M | Kimi K3.1 Pro / Mistral Large 4 / MiniMax M3.1 Flash | Large MoE open weights require multi-GPU / cluster memory for self-hosting |
| 1M | DeepSeek V4 family | Model-specific vision support and large self-hosting requirements |
| 500K | Grok 4.7 | Higher price tier above 200K prompt |

Check individual model cards in <a href="#output-token-limits" rel="nofollow">Output Token Limits</a>; Gemini 3 Flash is not a 10M-context model.

### Data Sources 📚

Attribution, verification sources, and methodology.

#### Primary Sources

| Company | Source | URL |
|---------|--------|-----|
| **OpenAI** | GPT-6.1 Terra / GPT-6.1 Sol / GPT-6 Luna model cards and current rate card | <a href="https://developers.openai.com/api/docs/models/gpt-6.1-terra" rel="nofollow">🔗</a> <a href="https://developers.openai.com/api/docs/models/gpt-6.1-sol" rel="nofollow">🔗</a> <a href="https://developers.openai.com/api/docs/models/gpt-6-luna" rel="nofollow">🔗</a> <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a> |
| **Anthropic** | Claude Fable 5.2 / Mythos 5.2 and 5.5 family pricing and overview | <a href="https://www.anthropic.com/news/claude-fable-5-2-and-claude-mythos-5-2" rel="nofollow">🔗</a> <a href="https://platform.claude.com/docs/en/models/overview" rel="nofollow">🔗</a> <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a> |
| **Google DeepMind** | Gemini 4 Neon, Hydrogen, Carbon model cards, availability, file slicing, and Gemini Decisions API | <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon?hl=en" rel="nofollow">🔗</a> <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen" rel="nofollow">🔗</a> <a href="https://blog.google/technology/google-deepmind/gemini-4-carbon-available/" rel="nofollow">🔗</a> <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/file-slicing-controls" rel="nofollow">🔗</a> <a href="https://blog.google/technology/developers/gemini-decisions-api/" rel="nofollow">🔗</a> |
| **Mistral AI** | Large 4 open weights (`Mistral-Large-4-1T-A52B`) and Voxtral 3 release notes | <a href="https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B" rel="nofollow">🔗</a> <a href="https://docs.mistral.ai/models/mistral-large-4-0" rel="nofollow">🔗</a> <a href="https://docs.mistral.ai/resources/release-notes" rel="nofollow">🔗</a> |
| **Meta / Moonshot / MiniMax** | Muse Wonder & Ember, Kimi K3.1 Pro, MiniMax M3.1 Flash & H3-Image | <a href="https://research.meta.ai/" rel="nofollow">🔗</a> <a href="https://platform.moonshot.ai/" rel="nofollow">🔗</a> <a href="https://www.minimax.io/news" rel="nofollow">🔗</a> |
| **Google / Cohere / ElevenLabs** | Embeddings, Rerank 5 Pro/Fast, and Scribe v3 | <a href="https://huggingface.co/google/embeddinggemma-2" rel="nofollow">🔗</a> <a href="https://cohere.com/blog/rerank-5" rel="nofollow">🔗</a> <a href="https://elevenlabs.io/blog/introducing-scribe-v3" rel="nofollow">🔗</a> |
| **OpenAI** | Official Documentation | <a href="https://openai.com" rel="nofollow">openai.com</a> |
| **OpenAI** | ChatGPT agent release notes | <a href="https://help.openai.com/en/articles/11794368-chatgpt-agent-release-notes" rel="nofollow">help.openai.com</a> |
| **OpenAI** | Model release notes | <a href="https://help.openai.com/en/articles/9624314-model-release-notes/" rel="nofollow">help.openai.com</a> |
| **OpenAI** | API pricing | <a href="https://platform.openai.com/docs/pricing" rel="nofollow">platform.openai.com</a> |
| **OpenAI** | API pricing (overview) | <a href="https://openai.com/api/pricing/" rel="nofollow">openai.com/api/pricing</a> |
| **OpenAI** | GPT-5.5 pro model reference | <a href="https://developers.openai.com/api/docs/models/gpt-5.5-pro" rel="nofollow">developers.openai.com</a> |
| **OpenAI** | GPT-5.3-Codex model reference | <a href="https://developers.openai.com/api/docs/models/gpt-5.3-codex" rel="nofollow">developers.openai.com</a> |
| **OpenAI** | March 2026 model news | <a href="https://openai.com/news/?display=list" rel="nofollow">openai.com</a> |
| **OpenAI** | ChatGPT subscriptions (Go/Plus/Pro) | <a href="https://openai.com/index/introducing-chatgpt-go/" rel="nofollow">openai.com</a> |
| **OpenAI** | ChatGPT Business pricing | <a href="https://help.openai.com/en/articles/8542115-chatgpt-business-faq" rel="nofollow">help.openai.com</a> |
| **OpenAI** | GPT-4.5 API deprecation | <a href="https://developers.openai.com/api/docs/deprecations" rel="nofollow">developers.openai.com/api/docs/deprecations</a> |
| **OpenAI** | GPT-4.1 / GPT-4o retirement from ChatGPT | <a href="https://openai.com/index/retiring-gpt-4o-and-older-models/" rel="nofollow">openai.com</a> |
| **OpenAI** | GPT-Image-2 / ChatGPT Images 2.0 | <a href="https://openai.com/index/introducing-chatgpt-images-2-0/" rel="nofollow">openai.com</a> |
| **OpenAI** | Codex changelog and CLI docs | <a href="https://developers.openai.com/codex/changelog" rel="nofollow">developers.openai.com</a> |
| **OpenAI** | Workspace agents in ChatGPT | <a href="https://openai.com/index/introducing-workspace-agents-in-chatgpt/" rel="nofollow">openai.com</a> |
| **OpenAI** | GPT-Live voice models announcement | <a href="https://openai.com/index/introducing-gpt-live/" rel="nofollow">openai.com</a> |
| **OpenAI** | Realtime API (gpt-realtime 2.1) docs | <a href="https://platform.openai.com/docs/guides/realtime" rel="nofollow">platform.openai.com</a> |
| **OpenAI** | Developer quickstart (free test request) | <a href="https://developers.openai.com/api/docs/quickstart" rel="nofollow">developers.openai.com</a> |
| **Anthropic** | Claude Documentation | <a href="https://www.anthropic.com" rel="nofollow">anthropic.com</a> |
| **Anthropic** | Claude API pricing | <a href="https://docs.anthropic.com/en/docs/about-claude/pricing" rel="nofollow">docs.anthropic.com</a> |
| **Anthropic** | Claude rate card and plan pricing | <a href="https://claude.com/pricing" rel="nofollow">claude.com</a> |
| **Anthropic** | Claude Sonnet 5 announcement | <a href="https://www.anthropic.com/news/claude-sonnet-5" rel="nofollow">anthropic.com</a> |
| **Anthropic** | Claude Sonnet 5 system card | <a href="https://www-cdn.anthropic.com/480e0bb54327b9622282e9c39a83a4f490ed377e/Claude%20Sonnet%205%20System%20Card.pdf" rel="nofollow">anthropic.com</a> |
| **Anthropic** | Claude Fable 5 redeployment | <a href="https://www.anthropic.com/news/redeploying-fable-5" rel="nofollow">anthropic.com</a> |
| **Anthropic** | Claude Opus 4.8 announcement | <a href="https://www.anthropic.com/news/claude-opus-4-8" rel="nofollow">anthropic.com</a> |
| **Anthropic** | Claude Fable 5 / Mythos 5 announcement | <a href="https://www.anthropic.com/news/claude-fable-5-mythos-5" rel="nofollow">anthropic.com</a> |
| **Anthropic** | Claude Tag announcement | <a href="https://www.anthropic.com/news/introducing-claude-tag" rel="nofollow">anthropic.com</a> |
| **Anthropic** | Claude Science workbench | <a href="https://www.anthropic.com/news/claude-science-ai-workbench" rel="nofollow">anthropic.com</a> |
| **Anthropic** | Claude Haiku 4.5 announcement | <a href="https://www.anthropic.com/news/claude-haiku-4-5?type=product" rel="nofollow">anthropic.com</a> |
| **Anthropic** | Claude Pro pricing | <a href="https://www.anthropic.com/news/claude-pro" rel="nofollow">anthropic.com</a> |
| **Anthropic** | Max plan pricing | <a href="https://www.anthropic.com/max" rel="nofollow">anthropic.com</a> |
| **Anthropic** | Claude model selection and deprecations | <a href="https://docs.anthropic.com/en/docs/about-claude/models/choosing-a-model" rel="nofollow">docs.anthropic.com</a> |
| **Google** | Gemini Documentation | <a href="https://deepmind.google/models/gemini/" rel="nofollow">deepmind.google</a> |
| **Google Cloud** | Vertex AI Gemini pricing | <a href="https://cloud.google.com/vertex-ai/generative-ai/pricing" rel="nofollow">cloud.google.com</a> |
| **Google** | Gemini Developer API pricing | <a href="https://ai.google.dev/gemini-api/docs/pricing" rel="nofollow">ai.google.dev</a> |
| **Google** | Gemini API models (Flash-Lite pricing) | <a href="https://ai.google.dev/gemini-api/docs/models" rel="nofollow">ai.google.dev</a> |
| **Google** | Project Mariner | <a href="https://deepmind.google/en/models/project-mariner/" rel="nofollow">deepmind.google</a> |
| **Google** | Google AI plans | <a href="https://one.google.com/about/google-ai-plans/" rel="nofollow">one.google.com</a> |
| **Google** | Google AI Plus pricing | <a href="https://blog.google/products-and-platforms/products/google-one/google-ai-plus-availability/" rel="nofollow">blog.google</a> |
| **Google** | Google AI Pro pricing | <a href="https://one.google.com/about/plans" rel="nofollow">one.google.com</a> |
| **Google** | Google AI Ultra pricing | <a href="https://blog.google/products-and-platforms/products/google-one/google-ai-ultra/" rel="nofollow">blog.google</a> |
| **Google** | Gemini API model catalog | <a href="https://ai.google.dev/gemini-api/docs/models" rel="nofollow">ai.google.dev</a> |
| **Google** | Gemini image model cards | <a href="https://deepmind.google/models/model-cards/" rel="nofollow">deepmind.google</a> |
| **GitHub** | Copilot plans & pricing | <a href="https://github.com/features/copilot/plans" rel="nofollow">github.com</a> |
| **GitHub** | Copilot changelog | <a href="https://github.blog/changelog/label/copilot/" rel="nofollow">github.blog</a> |
| **Kiro** | IDE changelog | <a href="https://kiro.dev/changelog/ide/" rel="nofollow">kiro.dev</a> |
| **Cursor** | Pricing and changelog | <a href="https://cursor.com/pricing" rel="nofollow">cursor.com</a>, <a href="https://cursor.com/changelog" rel="nofollow">cursor.com</a> |
| **Windsurf** | Pricing and usage docs | <a href="https://windsurf.com/pricing" rel="nofollow">windsurf.com</a>, <a href="https://docs.windsurf.com/windsurf/accounts/usage" rel="nofollow">docs.windsurf.com</a> |
| **Zhipu AI (Z.ai)** | Developer Documentation | <a href="https://docs.z.ai/" rel="nofollow">docs.z.ai</a> |
| **Zhipu AI (Z.ai)** | GLM-5.2 announcement | <a href="https://z.ai/blog/glm-5.2" rel="nofollow">z.ai</a> |
| **DeepSeek** | Models & API pricing; corporate site | <a href="https://api-docs.deepseek.com/quick_start/pricing" rel="nofollow">api-docs.deepseek.com</a>, <a href="https://www.deepseek.com" rel="nofollow">deepseek.com</a> |
| **Mistral AI** | Mistral Small 4 model card | <a href="https://docs.mistral.ai/models/model-cards/mistral-small-4-0-26-03" rel="nofollow">docs.mistral.ai</a> |
| **Mistral AI** | Free mode API key quickstart | <a href="https://docs.mistral.ai/getting-started/quickstarts/studio/activate-and-generate-api-key" rel="nofollow">docs.mistral.ai</a> |
| **MiniMax** | Developer Documentation | <a href="https://platform.minimax.io/docs/guides/models-intro" rel="nofollow">platform.minimax.io</a> |
| **MiniMax** | Pricing (Pay‑as‑you‑go) | <a href="https://platform.minimax.io/docs/guides/pricing-paygo" rel="nofollow">platform.minimax.io</a> |
| **MiniMax** | Speech 2.8 announcement | <a href="https://www.minimax.io/news/minimax-speech-28" rel="nofollow">minimax.io</a> |
| **Moonshot AI** | Developer Documentation | <a href="https://platform.moonshot.ai/docs/overview" rel="nofollow">platform.moonshot.ai</a> |
| **Moonshot AI** | Models & Pricing | <a href="https://platform.moonshot.ai/docs/pricing/chat" rel="nofollow">platform.moonshot.ai</a> |
| **Moonshot AI** | Kimi K3 announcement | <a href="https://www.kimi.com/blog/kimi-k3" rel="nofollow">kimi.com</a> |
| **Meta** | Llama Documentation | <a href="https://llama.meta.com" rel="nofollow">llama.meta.com</a> |
| **Meta** | Muse Spark 1.1 announcement | <a href="https://ai.meta.com/blog/introducing-muse-spark-meta-model-api" rel="nofollow">ai.meta.com</a> |
| **Cohere** | Developer Documentation | <a href="https://docs.cohere.com" rel="nofollow">docs.cohere.com</a> |
| **Cohere** | Pricing overview and trial usage | <a href="https://docs.cohere.com/docs/how-does-cohere-pricing-work" rel="nofollow">docs.cohere.com</a> |
| **Cohere** | Command R and Command A+ pricing | <a href="https://docs.cohere.com/docs/command-r" rel="nofollow">docs.cohere.com</a>, <a href="https://docs.cohere.com/docs/command-a-plus" rel="nofollow">docs.cohere.com</a> |
| **Groq** | On-demand model pricing | <a href="https://groq.com/pricing" rel="nofollow">groq.com</a> |
| **Groq** | GroqCloud free and developer plans | <a href="https://groq.com/groqcloud" rel="nofollow">groq.com</a> |
| **Cartesia** | Sonic 3.5 / Ink-2 launch and docs | <a href="https://www.cartesia.ai/launch" rel="nofollow">cartesia.ai</a>, <a href="https://docs.cartesia.ai/build-with-cartesia/tts-models/latest" rel="nofollow">docs.cartesia.ai</a> |
| **AWS** | Amazon Bedrock AgentCore | <a href="https://aws.amazon.com/bedrock/agentcore/" rel="nofollow">aws.amazon.com</a> |
| **Cloudflare** | Browser Run and `/json` Quick Action | <a href="https://developers.cloudflare.com/browser-run/quick-actions/json-endpoint/" rel="nofollow">developers.cloudflare.com</a> |
| **Browser Use** | Browser Use pricing, cloud docs, and releases | <a href="https://browser-use.com/pricing" rel="nofollow">browser-use.com</a>, <a href="https://docs.browser-use.com/cloud/faq" rel="nofollow">docs.browser-use.com</a>, <a href="https://github.com/browser-use/browser-use/releases" rel="nofollow">github.com</a> |
| **Browser Use** | Browser Harness | <a href="https://github.com/browser-use/browser-harness" rel="nofollow">github.com</a> |
| **Vercel** | agent-browser docs | <a href="https://agent-browser.dev/" rel="nofollow">agent-browser.dev</a> |
| **Vercel** | AI SDK 7 | <a href="https://vercel.com/changelog/ai-sdk-7" rel="nofollow">vercel.com</a> |
| **Vercel** | AI Gateway routing rules and pricing | <a href="https://vercel.com/changelog/ai-gateway-routing-rules" rel="nofollow">vercel.com</a>, <a href="https://vercel.com/docs/ai-gateway/pricing" rel="nofollow">vercel.com</a> |
| **Vercel** | eve Agent Runs in MCP/CLI | <a href="https://vercel.com/changelog" rel="nofollow">vercel.com</a> |
| **Vercel** | Sandbox FUSE support | <a href="https://vercel.com/changelog/vercel-sandbox-now-supports-fuse-based-filesystems" rel="nofollow">vercel.com</a> |
| **Vercel** | Agent Resources skills | <a href="https://vercel.com/docs/agent-resources/skills" rel="nofollow">vercel.com</a> |
| **Google** | ADK 2.0 and ADK Go 2.0 | <a href="https://adk.dev/2.0/" rel="nofollow">adk.dev</a>, <a href="https://developers.googleblog.com/announcing-adk-go-20/" rel="nofollow">developers.googleblog.com</a> |
| **Google** | Genkit Agents | <a href="https://developers.googleblog.com/build-agentic-full-stack-apps-with-genkit/" rel="nofollow">developers.googleblog.com</a> |
| **Mastra** | File-based agents | <a href="https://mastra.ai/blog/introducing-file-based-agents" rel="nofollow">mastra.ai</a> |
| **DeepReinforce** | Ornith-1.0 model family | <a href="https://huggingface.co/collections/deepreinforce-ai/ornith-10" rel="nofollow">huggingface.co</a>, <a href="https://huggingface.co/deepreinforce-ai/Ornith-1.0-9B" rel="nofollow">huggingface.co</a> |
| **Jina AI** | jina-embeddings-v5-omni | <a href="https://jina.ai/models/jina-embeddings-v5-omni-small/" rel="nofollow">jina.ai</a> |
| **Model Context Protocol** | Official registry and 2026-07-28 SDK betas | <a href="https://registry.modelcontextprotocol.io/" rel="nofollow">registry.modelcontextprotocol.io</a>, <a href="https://blog.modelcontextprotocol.io/posts/sdk-betas-2026-07-28/" rel="nofollow">blog.modelcontextprotocol.io</a> |
| **AI21 Labs** | Developer Documentation | <a href="https://docs.ai21.com/docs/jamba-foundation-models" rel="nofollow">docs.ai21.com</a> |
| **Perplexity** | Developer Documentation | <a href="https://docs.perplexity.ai" rel="nofollow">docs.perplexity.ai</a> |
| **ByteDance (Volcengine)** | Developer Documentation | <a href="https://www.volcengine.com/docs/82379/1263482" rel="nofollow">volcengine.com</a> |
| **Tencent (Hunyuan)** | Cloud Documentation | <a href="https://cloud.tencent.com/document/product/1729/97730" rel="nofollow">cloud.tencent.com</a> |
| **Baidu (ERNIE)** | AI Studio Documentation | <a href="https://ai.baidu.com/ai-doc/AISTUDIO/Mmhslv9lf" rel="nofollow">ai.baidu.com</a> |
| **xAI** | Grok API pricing & models (incl. Grok 4.6 long-context tiers) | <a href="https://docs.x.ai/developers/pricing" rel="nofollow">docs.x.ai</a>, <a href="https://docs.x.ai/developers/models" rel="nofollow">docs.x.ai</a> |
| **Perplexity** | Subscription plans and pricing | <a href="https://www.perplexity.ai/hub/pricing" rel="nofollow">perplexity.ai</a> |
| **Microsoft** | Microsoft 365 Premium (consumer Copilot) pricing | <a href="https://www.microsoft.com/en-us/microsoft-365/premium" rel="nofollow">microsoft.com</a> |
| **Alibaba Cloud** | Model Studio models & pricing (Qwen 3.8) | <a href="https://www.alibabacloud.com/help/en/model-studio/models" rel="nofollow">alibabacloud.com</a> |
| **Apple** | Foundation Models 3rd Gen announcement | <a href="https://machinelearning.apple.com/research/introducing-third-generation-of-apple-foundation-models" rel="nofollow">machinelearning.apple.com</a> |
| **Anthropic** | Claude Fable 5.1 / Mythos 5.1 announcement | <a href="https://www.anthropic.com/claude-fable-and-mythos-5-1" rel="nofollow">anthropic.com</a> |
| **Anthropic** | Claude text watermark (EU AI Act) | <a href="https://www.anthropic.com/news/claude-text-watermark" rel="nofollow">anthropic.com</a> |
| **Anthropic** | Claude Code changelog (v2.1.257/v2.1.258) | <a href="https://code.claude.com/docs/en/changelog" rel="nofollow">code.claude.com</a> |
| **Google** | Gemini 3.8 Flash and 3.8 Flash Cyber | <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/" rel="nofollow">blog.google</a> |
| **Google** | Gemini 3.8 Flash model card | <a href="https://deepmind.google/models/model-cards/gemini-3-8-flash/" rel="nofollow">deepmind.google</a> |
| **Google** | Gemini 3.5 Transcribe | <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-5-transcribe/" rel="nofollow">blog.google</a> |
| **Google** | Gemini 3.5 Transcribe API docs | <a href="https://ai.google.dev/gemini-api/docs/models/gemini-3.5-transcribe" rel="nofollow">ai.google.dev</a> |
| **Google** | Fairwind Program | <a href="https://blog.google/innovation-and-ai/technology/safety-security/fairwind-program/" rel="nofollow">blog.google</a> |
| **Meta** | Muse Voice Transcribe | <a href="https://research.meta.ai/blog/introducing-muse-voice-transcribe" rel="nofollow">research.meta.ai</a> |
| **Inception Labs** | Mercury 2.5 Preview (OpenRouter catalog) | <a href="https://openrouter.ai/inception/mercury-2.5-preview" rel="nofollow">openrouter.ai</a> |
| **Inception Labs** | Mercury models page | <a href="https://www.inceptionlabs.ai/models" rel="nofollow">inceptionlabs.ai</a> |
| **Tencent** | Hy4 preview press release | <a href="https://www.tencent.com/tencent-releases-and-open-sources-tencent-hy4-preview" rel="nofollow">tencent.com</a> |
| **Tencent** | Hy4 preview (Hugging Face) | <a href="https://huggingface.co/tencent/Hy4-preview" rel="nofollow">huggingface.co</a> |
| **NVIDIA** | Hugging Face acquisition announcement | <a href="https://blogs.nvidia.com/blog/nvidia-to-acquire-hugging-face/" rel="nofollow">blogs.nvidia.com</a> |
| **Runway** | Product changelog | <a href="https://runway.com/changelog" rel="nofollow">runway.com</a> |
| **OpenAI** | Agents API announcement | <a href="https://openai.com/index/introducing-the-agents-api/" rel="nofollow">openai.com</a> |
| **OpenAI** | GPT-Live-1 in the API | <a href="https://openai.com/index/introducing-gpt-live-1-in-the-api/" rel="nofollow">openai.com</a> |
| **OpenAI** | GPT-6 Astra announcement | <a href="https://openai.com/index/gpt-6-astra/" rel="nofollow">openai.com</a> |
| **Sakana AI** | Fugu Ultra v2.0 / Max v1.0 release | <a href="https://sakana.ai/fugu-release/" rel="nofollow">sakana.ai</a> |
| **DeepSeek** | DeepSeek-V4.1-Flash model card | <a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash" rel="nofollow">huggingface.co</a> |
| **Zhipu AI (Z.ai)** | GLM-5.3 open weights | <a href="https://huggingface.co/zai-org/GLM-5.3" rel="nofollow">huggingface.co</a> |
| **Zhipu AI (Z.ai)** | GLM-5.3-Flash announcement | <a href="https://z.ai/blog/glm-5.3-flash" rel="nofollow">z.ai</a> |
| **OpenBMB** | MiniCPM5-2B model card | <a href="https://huggingface.co/openbmb/MiniCPM5-2B" rel="nofollow">huggingface.co</a> |
| **Zed Industries** | Zed stable release notes | <a href="https://zed.dev/releases/stable" rel="nofollow">zed.dev</a> |
| **Artificial Analysis** | MMMU-Pro leaderboard | <a href="https://artificialanalysis.ai/evaluations/mmmu-pro" rel="nofollow">artificialanalysis.ai</a> |

#### Benchmark Sources

| Benchmark | Source | Description |
|-----------|--------|-------------|
| **GPQA Diamond** | Rein et al.; <a href="https://arxiv.org/abs/2311.12022" rel="nofollow">🔗</a> | Graduate-level science questions (PhD difficulty) |
| **MMLU-Pro** | TIGER-Lab | Extended multi-task language understanding |
| **Arena Elo** | <a href="https://lmarena.ai" rel="nofollow">lmarena.ai</a> | Crowdsourced human preference ranking |
| **HLE** | <a href="https://lastexam.ai" rel="nofollow">Scale AI</a> | Humanity's Last Exam; expert-level questions |
| **SWE-bench Verified** | <a href="https://www.swebench.com" rel="nofollow">Princeton</a> | Real GitHub issue resolution (human-verified) |
| **SWE-bench Pro** | Scale AI | Separate benchmark; not a SWE-bench Verified subset; <a href="https://scale.com/blog/swe-bench-pro" rel="nofollow">🔗</a> |
| **LiveCodeBench** | <a href="https://livecodebench.github.io" rel="nofollow">LiveCodeBench</a> | Live competitive programming problems |
| **AIME 2025** | MAA | American Invitational Mathematics Examination |
| **ARC-AGI-2** | <a href="https://arcprize.org" rel="nofollow">ARC Prize</a> | Abstract reasoning challenge (fluid intelligence) |
| **MMMU / MMMU-Pro** | <a href="https://mmmu-benchmark.github.io" rel="nofollow">MMMU</a> | Multi-discipline multimodal understanding |
| **IFEval** | Google Research | Instruction-following evaluation |
| **FrontierMath** | <a href="https://epoch.ai/frontiermath/tiers-1-4/about" rel="nofollow">Epoch AI</a> | Expert-level research mathematics |
| **Terminal-Bench** | <a href="https://www.tbench.ai" rel="nofollow">tbench.ai</a> | Agentic terminal task completion (2.1 and 4.0 harnesses quoted in this doc) |
| **DeepSWE** | <a href="https://artificialanalysis.ai" rel="nofollow">Artificial Analysis</a> | Long-horizon software engineering agent benchmark quoted for GPT-6 Astra, Sakana Fugu and GLM-5.3-Flash |
| **HumanEval** | OpenAI | 164 Python programming problems |

#### Verification Methodology

1. Use publisher model cards, official API rate cards, changelogs, release repositories, and benchmark creators' documentation.
2. Distinguish public GA, usable public preview, restricted programs, scheduled changes, and retired endpoints.
3. Keep model release date, training cutoff, and row verification date separate. Date-only releases are displayed at 00:00 UTC by convention, not as a claimed launch time.
4. Compare the same benchmark dataset/version and agent harness. Do not copy predecessor scores to a new snapshot or put another benchmark in a SWE-bench column.
5. Show pricing units, input/output rates, thresholds, cache read/write fees, service tiers, and temporary offers separately.
6. Review the entire document; retain historical verification dates where a row was not independently re-established. The header records the document review, not a blanket assertion that every historical figure is current.
7. Check link reachability separately from factual verification. A 403, timeout, or authentication requirement is unresolved access, not proof that a product is retired. A broken official release link cannot establish release eligibility.

Review timestamp: **2026-11-11 23:09 UTC ⭐**. Primary catalogs hold one entry per model/tool; capability and comparison tables are cross-references.

### Supplemental agent & CLI notes 📎

Use the primary catalogs for product details and the changelog for historical changes.

- **Runtime versus model:** a coding CLI is a harness; its subscription, model ID, reasoning settings, and tools can change independently of the CLI version.
- **Local versus hosted:** local command execution does not imply local inference. A hosted sandbox is distinct from the user's physical desktop.
- **Parallelism:** worktrees isolate Git changes; they do not isolate credentials or automatically make independent tasks safe to run concurrently.
- **Protocol support:** MCP, Agent Skills (donated to the Agentic AI Foundation under the Linux Foundation on 2026-10-22 00:00 UTC ⭐), ACP, and WebMCP are separate interfaces. Confirm the exact client/server version and available public dependencies.
- **Retired endpoints:** Gemini's May Antigravity preview shut down on 2026-10-05 00:00 UTC; Sora's API shutdown passed on 2026-09-24 00:00 UTC; xAI retired `grok-imagine-image-quality` on 2026-11-02 00:00 UTC ⭐ (routing to `grok-imagine-image-2.0`); Grok transcription 1.0 routes to 2.0; GitHub Copilot completed its October 19, 2026 model retirements; Roo Code Cloud shut down on 2026-08-31.
- **Scheduled changes:** GitHub Copilot retires Claude Opus 4.8, Claude Opus 5, and GPT-5.6 Terra on 2026-11-16 00:00 UTC ⭐; Langfuse Cloud cuts over to v4-only architecture on 2026-11-16 00:00 UTC ⭐; Gemini 2.5 Pro and 2.5 Flash (marked deprecated 2026-11-02 00:00 UTC ⭐) begin auto-routing to Gemini 3.8 Flash and 3.5 Flash-Lite on 2026-12-01.

Official lifecycle sources: <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> <a href="https://docs.x.ai/developers/release-notes" rel="nofollow">🔗</a> <a href="https://elevenlabs.io/docs/changelog" rel="nofollow">🔗</a> <a href="https://github.blog/changelog/label/copilot/" rel="nofollow">🔗</a>.

#### Earlier notes retained from version 3.61

These dated notes were carried over from the previous version and are shown as originally verified (2026-09-13 or earlier). Check the linked source before relying on them.

- **NVIDIA to acquire Hugging Face** (2026-09-03): $12.93B definitive agreement (about $11.9B to stockholders plus up to $1B retention equity), expected to close in H1 2027 pending regulatory approval; NVIDIA says the hub stays open to every model builder, multi-cloud and multi-accelerator, with no NVIDIA compute requirement. Source: <a href="https://blogs.nvidia.com/blog/nvidia-to-acquire-hugging-face/" rel="nofollow">🔗</a>
- **Cursor Projects and self-hosted machines** (2026-09-10 / 2026-09-02): Projects let a coordinator agent delegate to thousands of cloud subagents with persistent context that survives months of work; self-hosted machines keep tool execution inside your own network with pool scheduling and Linux/Mac computer use. Source: <a href="https://cursor.com/changelog" rel="nofollow">🔗</a>
- **Claude Opus 4.1 retirement** - Anthropic retired Claude Opus 4.1 from the Claude API on 2026-08-05 (previously deprecated 2026-06-05). Pricing still listed on Anthropic's pricing page for Amazon Bedrock and Google Cloud availability. Source: <a href="https://platform.claude.com/docs/en/about-claude/models/overview" rel="nofollow">🔗</a>
- **CrowdStrike Cyber Superintelligence Lab** - CrowdStrike announced the Cyber Superintelligence Lab on 2026-09-01 00:00 UTC to bring frontier AI research to cyber defense. Source: <a href="https://www.crowdstrike.com/news/" rel="nofollow">crowdstrike.com</a>
- **Google I/O 2026 agent announcements** - Antigravity 2.0 (desktop + CLI + SDK) GA on 2026-05-19; Gemini Spark (24/7 personal agent) included with AI Ultra; Android CLI 1.0 stable for AI agent Android development; Gemini CLI sunset on 2026-06-18.
- **Microsoft Build 2026** - Windows Agent Framework open-sourced (MIT); Aion 1.0 Instruct and Aion 1.0 Plan on-device SLMs announced; Windows 365 for Agents GA; Surface RTX Spark Dev Box and DGX Station for Windows announced.
- **Kimi K2.7 Code in GitHub Copilot** - Moonshot AI's open-weight coding model became generally available in GitHub Copilot model picker on July 1, 2026; first open-weight model offered in Copilot; rolled out to Pro, Pro+, and Max plans.

> **Free Tier Verification (September 2026):** Eight providers offer standing free tiers: Google Gemini (Flash models free, no card), Groq (30 req/min, 131K context on gpt-oss-120b), OpenRouter (14 free models, up to 1M context, 50 req/day), Cloudflare Workers AI (10,000 Neurons/day across 82 models), Cerebras, NVIDIA NIM (build.nvidia.com), Cohere Command A+ (until rate limits), Mistral Free mode (default, no card).

> GPU pricing as of September 2026. RunPod/Vast.ai prices vary by community vs. secure cloud and spot vs. on-demand. RTX 4090 pricing from RunPod starts at $0.34/hr (community); RTX 5090 from $0.69/hr. Modal Labs production workloads cost 3.75x base rates (3x non-preemptible multiplier x 1.25x US regional multiplier). CoreWeave A100/H100 pricing normalized from 8-GPU nodes; per-GPU H200 ~$6.31/hr and B200 ~$8.60/hr on-demand, with spot at roughly 40-50% of on-demand. Lambda Labs A100 40GB PCIe at $1.99/hr, A100 80GB SXM at $2.79/hr, H100 PCIe at $3.29/hr, H100 SXM at $3.99/hr, B200 SXM6 at $6.69/hr. RunPod H200 at $3.59-$4.59/hr and B200 at $5.98-$6.79/hr (community/secure). Modal H200 ~$4.54/hr and B200 ~$6.25/hr. Fireworks on-demand H100/H200 at $7.00/hr through 2026-08-31 ($8.00/hr from 2026-09-01), B200 at $10.00/hr. Vast.ai prices are market-set medians.

> **MCP 2026-07-28 Specification** (final, released 2026-07-28): The largest revision since launch. Key changes: stateless core (no sessions, no initialize handshake, plain HTTP load balancing), Multi Round-Trip Requests, header-based routing, cacheable list results, official Tasks and MCP Apps extensions, authorization hardening (Client ID Metadata Documents, RFC 9207 issuer validation). Roots, Sampling, Logging, and the legacy HTTP+SSE transport are deprecated with a 12-month window. Tier 1 SDKs (TypeScript, Python, Go, C#) updated; Rust in beta.

> **New MCP roadmap** (2026-08-22): five priorities - agentic messaging primitives (server-initiated events via webhooks/channels; Tasks maturing into the core spec), HTTP-native transport unification (stdio over HTTP), agent identity and enterprise security (DPoP, Workload Identity Federation), improved primitives (progressive discovery), and SDK developer experience. Source: <a href="https://blog.modelcontextprotocol.io/posts/mcp-roadmap/" rel="nofollow">🔗</a>


---

**Last Updated:** 2026-12-03 07:05 UTC ⭐
**Document Version:** 3.67
**Maintained by:** ReadyPixels LLC

---

## 📖 Additional Resources

### Related Projects
- **<a href="https://github.com/owainlewis/awesome-artificial-intelligence" rel="nofollow">Awesome AI</a>** - Curated list of AI resources
- **<a href="https://github.com/josephmisiti/awesome-machine-learning" rel="nofollow">Awesome Machine Learning</a>** - ML frameworks and libraries
- **<a href="https://huggingface.co/models" rel="nofollow">Hugging Face Open Source Models</a>** - Open-source model hub

### Community
- **Discussions**: <a href="https://github.com/ReadyPixels/AI_Models_Matrix/discussions" rel="nofollow">GitHub Discussions</a>
- **Issues**: <a href="https://github.com/ReadyPixels/AI_Models_Matrix/issues" rel="nofollow">Report Issues</a>

### Support
- **📚 Documentation**: <a href="https://github.com/ReadyPixels/AI_Models_Matrix/blob/main/docs/" rel="nofollow">Full Docs</a>

---

<span id="license"></span>

## 📄 License

<a href="https://creativecommons.org/licenses/by/4.0/" rel="nofollow"><img src="https://licensebuttons.net/l/by/4.0/88x31.png" alt="CC BY 4.0"></a>

This work is licensed under a <a href="https://creativecommons.org/licenses/by/4.0/" rel="nofollow">Creative Commons Attribution 4.0 International License</a>. You are free to copy, adapt, and redistribute the data, including commercially, as long as you credit this repository.

---

Made with ❤️ by ReadyPixels LLC

<a href="https://github.com/ReadyPixels/AI_Models_Matrix" rel="nofollow"><img src="https://img.shields.io/github/stars/ReadyPixels/AI_Models_Matrix?style=social" alt="Star on GitHub"></a>
