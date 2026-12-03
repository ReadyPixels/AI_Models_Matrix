## [2026-12-03] - Version 3.67 - Second freshness audit and model catalog expansion

Review timestamp: 2026-12-03 07:05 UTC. Re-audited all 94 logical sections and refreshed the canonical matrix and root README against current official release notes and API documentation.

### Added

- **GPT-5.4 mini and nano** (Coding Models, pricing, benchmarks): updated official output rates, 400K context for mini, and OpenAI-published SWE-bench Pro, Terminal-Bench 2.0, GPQA Diamond, and OSWorld-Verified results. Source: <a href="https://openai.com/index/introducing-gpt-5-4-mini-and-nano/" rel="nofollow">🔗</a>.
- **gpt-realtime** (Speech & TTS): added the GA speech-to-speech model with remote MCP, image input, SIP, and current audio-token pricing. Source: <a href="https://openai.com/index/introducing-gpt-realtime/" rel="nofollow">🔗</a>.
- **Claude Managed Agents** (Cloud Automation): added the beta managed-agent service on Amazon Bedrock with AWS billing and IAM access control. Source: <a href="https://platform.claude.com/docs/en/release-notes/overview" rel="nofollow">🔗</a>.
- **Gemini 4 Neon and Hydrogen** (Frontier Models): added current public API models, pricing, context, and release dates. Sources: <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon?hl=en" rel="nofollow">🔗</a> <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen" rel="nofollow">🔗</a>.
- **GPT-6 Sol and GPT-6 Luna** (Frontier Models): added the 2026-12-02 public API release, pricing, cached-input discount, and DeepSWE scores. Source: <a href="https://openai.com/index/introducing-gpt-6-sol-and-luna" rel="nofollow">🔗</a>.
- **Qwen3.8-Flash-Next** (Free-Source Models): added the official 180B open-weight model with 1.15M context. Source: <a href="https://huggingface.co/Qwen/Qwen3.8-Flash-Next" rel="nofollow">🔗</a>.
- **Gemini 4 Live / Live Translate** (Multimodal Models): added audio/video input and 70+ language live translation capabilities. Source: <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate" rel="nofollow">🔗</a>.
- **Mistral Multimodal Embed 1B and Seed Audio 1.5** (Embedding and Speech & TTS): added the official multimodal embedding model and ByteDance's professional audio-creation model. Sources: <a href="https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B" rel="nofollow">🔗</a> <a href="https://seed.bytedance.com/en/blog/introducing-seed-audio-1-5-audio-creation-for-professional-production" rel="nofollow">🔗</a>.
- **GPT-5.2, Amazon Ergo, and GLM-5.4** (Frontier and Coding Models): added OpenAI's new professional model, Amazon's 1.1T open-weight coding/agent model, and GLM-5.4's public Mistral Cloud availability. Sources: <a href="https://openai.com/index/introducing-gpt-5-2" rel="nofollow">🔗</a> <a href="https://aws.amazon.com/ergo" rel="nofollow">🔗</a> <a href="https://mistral.ai/news/glm-5-4" rel="nofollow">🔗</a>.

### Updated

- **Access and deprecations**: recorded Claude Sonnet 4.5 API retirement on 2026-11-30 and kept provider/platform-specific migration caveats explicit. Source: <a href="https://platform.claude.com/docs/en/release-notes/overview" rel="nofollow">🔗</a>.
- **README metadata**: synchronized the root README and canonical document version/date; historical row verification dates remain unchanged.
- **Development and automation sections**: updated Kiro 1.6.32, Cloudflare Browser Run script/snapshot support, Vercel Sandbox lifecycle/desktop capabilities, and Google Gemini API file/tool retrieval. Sources: <a href="https://kiro.dev/changelog/" rel="nofollow">🔗</a> <a href="https://developers.cloudflare.com/changelog/product/browser-run" rel="nofollow">🔗</a> <a href="https://vercel.com/changelog/vercel-sandbox-adds-session-lifecycle-webhooks" rel="nofollow">🔗</a> <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/file-slicing-controls" rel="nofollow">🔗</a>.
- **Freshness labels and speech data**: advanced stale September/November section labels to the 2026-12-03 audit date and refreshed Voxtral Transcribe 3 to the 2026-12-01 release details and pricing. Source: <a href="https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive" rel="nofollow">🔗</a>.

## [2026-11-11] - Version 3.63 - November 2026 Full Documentation Audit

Review timestamp: 2026-11-11 23:09 UTC. Complete 94-section audit of the AI Models Matrix covering October 9 to November 11, 2026 releases, pricing updates, open-weight migrations, and deprecations.

### Added

- **Frontier models (`GPT-6.1 Terra`, `Claude Fable 5.2`, `Gemini 4 Carbon`, `Meta Muse Wonder`, `Meta Muse Ember`, `Qwen4-Max-Preview`):** public API availability, context and output limits, cached/batch rates, knowledge cutoffs, and benchmark scores (`SWE-bench Verified`, `GPQA Diamond`, `MMMU-Pro`, `Terminal-Bench 3.0`). Sources: <a href="https://developers.openai.com/api/docs/models/gpt-6.1-terra" rel="nofollow">🔗</a> <a href="https://www.anthropic.com/news/claude-fable-5-2-and-claude-mythos-5-2" rel="nofollow">🔗</a> <a href="https://blog.google/technology/google-deepmind/gemini-4-carbon-available/" rel="nofollow">🔗</a> <a href="https://research.meta.ai/" rel="nofollow">🔗</a> <a href="https://www.alibabacloud.com/help/en/model-studio/models" rel="nofollow">🔗</a>.
- **Open-weight & multimodal models (`Kimi K3.1 Pro`, `MiniMax M3.1 Flash`, `NVIDIA Nemotron 3.5 Super VL 120B`, `GPT Image 2.6 Flare/Sunburst`, `MiniMax H3-Image`):** added to Free-Source, Multimodal, and Image Generation catalogs alongside restricted-access notes for `Claude Mythos 5.2` and `GPT-6-Cyber`. Sources: <a href="https://huggingface.co/MoonshotAI" rel="nofollow">🔗</a> <a href="https://www.minimax.io/news" rel="nofollow">🔗</a> <a href="https://build.nvidia.com/" rel="nofollow">🔗</a> <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a>.
- **Decision models & Decisions API (`Gemini Decision 1`):** added `gemini-decision-1` (`2026-10-20 ⭐`), OpenAI Decisions API support, and the `Decisions API` glossary entry. Sources: <a href="https://blog.google/technology/developers/gemini-decisions-api/" rel="nofollow">🔗</a> <a href="https://developers.openai.com/api/docs/changelog" rel="nofollow">🔗</a>.
- **Speech, reranking, and SLMs (`Cohere Rerank 5 Pro/Fast`, `ElevenLabs Scribe v3 / Live`, `Mistral Voxtral 3` TTS/STT, `Grok Voice 3.0`, `Liquid AI LFM3`, `IBM Granite Switch 4.1`):** added across Reranking, TTS, STT, and Small Language Models tables. Sources: <a href="https://docs.cohere.com/changelog" rel="nofollow">🔗</a> <a href="https://elevenlabs.io/docs/changelog" rel="nofollow">🔗</a> <a href="https://mistral.ai/news/" rel="nofollow">🔗</a> <a href="https://x.ai/news" rel="nofollow">🔗</a> <a href="https://www.liquid.ai/blog" rel="nofollow">🔗</a> <a href="https://www.ibm.com/granite" rel="nofollow">🔗</a>.
- **Cloud automation (`Mistral Managed Agents`):** added public preview (`mistralai-agents` SDK, persistent workspaces, MCP tools, sub-agents). Source: <a href="https://docs.mistral.ai/" rel="nofollow">🔗</a>.

### Updated

- **Open-weight migration (`Mistral Large 4`):** moved `Mistral Large 4` (`Mistral-Large-4-1T-A52B`, Apache 2.0, `2026-10-28 ⭐`) from Frontier API-only preview to the Free-Source Models catalog following public weight release, and updated `DeepSeek-V4.1-Flash` (`DeepSeek-V4.1-Flash-1017`). Sources: <a href="https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B" rel="nofollow">🔗</a> <a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash" rel="nofollow">🔗</a>.
- **Developer tools & CLIs:** refreshed `Claude Code 2.1.311`, `Codex CLI 0.167.1`, `Goose 1.58.0`, `OpenHands 1.26.0 / Enterprise 0.90.1`, `OpenCode 2.2.7`, `Crush 0.100.0`, `Grok Build 1.0.77`, `Kiro IDE 1.4.154 / Kiro CLI 3.0.0`, `Zed 1.27.0`, `Devin Desktop 3.12.43`, `Cursor` (Nov 2026 Voice Chat, Live Apps, Agent SDK), and `Cline 4.1.26`. Sources: <a href="https://github.com/anthropics/claude-code/releases" rel="nofollow">🔗</a> <a href="https://github.com/openai/codex/releases" rel="nofollow">🔗</a> <a href="https://github.com/block/goose/releases" rel="nofollow">🔗</a> <a href="https://github.com/anomalyco/opencode/releases" rel="nofollow">🔗</a> <a href="https://zed.dev/releases/stable" rel="nofollow">🔗</a> <a href="https://kiro.dev/changelog/" rel="nofollow">🔗</a> <a href="https://cursor.com/changelog" rel="nofollow">🔗</a>.
- **Infrastructure & agents:** updated `Grok Bot 1.0 / 1.0.1` GA, `RAGFlow 1.0.0 GA` (Go rewrite), `LlamaIndex OCRia-1`, `Unsloth Dynamic v3.1 GGUF`, `Langfuse AI Gateway` (Rust beta) and Python SDK v5 / JS SDK v6, `LiteLLM v1.107.0` security advisory and `v1.108+` hardening, `Portkey` MCP OAuth gateway, and Anthropic's donation of the `Agent Skills` specification (`agentskills.io`) to the Linux Foundation AAIF. Sources: <a href="https://github.com/infiniflow/ragflow/releases" rel="nofollow">🔗</a> <a href="https://langfuse.com/changelog" rel="nofollow">🔗</a> <a href="https://docs.litellm.ai/" rel="nofollow">🔗</a> <a href="https://www.anthropic.com/news" rel="nofollow">🔗</a>.

### Removed / Deprecated

- **Model & service deprecations:** noted `Gemini 2.5 Pro` and `Gemini 2.5 Flash` deprecation (`2026-11-02 ⭐`, routing to `3.6` on `2026-12-01`), `gemini-embedding-2-preview` deprecation (`2026-11-06 ⭐`), xAI `grok-imagine-image-quality` retirement (`2026-10-19 ⭐`), GitHub Copilot `Claude Sonnet 4.7` and `Codex 6.3` completions (`2026-10-19 ⭐`) and scheduled `2026-11-16` retirements, and `RooCode Cloud` shutdown (`2026-10-19 ⭐`). Sources: <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> <a href="https://docs.x.ai/developers/release-notes" rel="nofollow">🔗</a> <a href="https://github.blog/changelog/label/copilot/" rel="nofollow">🔗</a> <a href="https://github.com/RooCodeInc/Roo-Code" rel="nofollow">🔗</a>.

## [2026-10-09] - Version 3.62 - Whole-document review and public-release refresh

Review timestamp: 2026-10-09 06:27 UTC. The root README has been rewritten and the complete matrix reviewed. Historical row dates remain visible; blocked source access is not presented as fresh verification.

### Added

- **GPT-6.1 Sol and GPT-6 Luna:** public models, context/output limits, cache rates, reasoning controls, and long-prompt surcharges. Sources: <a href="https://developers.openai.com/api/docs/models/gpt-6.1-sol" rel="nofollow">🔗</a> <a href="https://developers.openai.com/api/docs/models/gpt-6-luna" rel="nofollow">🔗</a>.
- **Claude Opus, Sonnet, and Haiku 5.5:** current model family and pricing; Haiku's whole-prompt threshold and Opus fast-mode price are stated separately. Sources: <a href="https://platform.claude.com/docs/en/models/overview" rel="nofollow">🔗</a> <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a>.
- **Grok 4.7, Mistral Large 4 public preview, and Step 5 Preview:** current public API access with pricing conditions; Mistral's planned weights are excluded from the open-weight catalog. Sources: <a href="https://docs.x.ai/developers/models/grok-4.7" rel="nofollow">🔗</a> <a href="https://docs.mistral.ai/models/mistral-large-4-0" rel="nofollow">🔗</a> <a href="https://vercel.com/ai-gateway/models/step-5-preview" rel="nofollow">🔗</a>.
- **Gemini 3.8 Live and TTS, Nano Banana 2.1, FLUX 3 Image, Eleven v4/Turbo, Embed 5, and EmbeddingGemma 2:** specialized public releases in their primary catalogs. Sources: <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> <a href="https://vercel.com/changelog/flux-3-image-now-available-on-ai-gateway" rel="nofollow">🔗</a> <a href="https://elevenlabs.io/docs/changelog/2026/9/28" rel="nofollow">🔗</a> <a href="https://docs.cohere.com/changelog/embed-v5" rel="nofollow">🔗</a> <a href="https://huggingface.co/google/embeddinggemma-2" rel="nofollow">🔗</a>.
- **Kimi Code Desktop, SERA CLI, Scribe v2 Medical, and Nova-3 Pharma:** released desktop, CLI, and specialized speech products. Sources: <a href="https://www.kimi.com/code/docs/en/kimi-code/whats-new.html" rel="nofollow">🔗</a> <a href="https://github.com/allenai/sera-cli" rel="nofollow">🔗</a> <a href="https://elevenlabs.io/docs/changelog" rel="nofollow">🔗</a> <a href="https://developers.deepgram.com/changelog" rel="nofollow">🔗</a>.

### Updated

- **Entire README:** overview, task comparisons, specifications, provider access, automation distinctions, infrastructure, local deployment, cost guides, glossary, source methodology, and navigation.
- **Developer releases:** Claude Code 2.1.295, Codex CLI 0.162.0, Goose 1.54.0, OpenHands 1.26.0, Crush 0.98.0, OpenCode 1.18.35, Kimi Code CLI 2.1.0, Zed 1.23.2, Cursor 3.23, and Kiro 1.2.4. Sources: <a href="https://github.com/anthropics/claude-code/releases/tag/v2.1.295" rel="nofollow">🔗</a> <a href="https://github.com/openai/codex/releases/tag/rust-v0.162.0" rel="nofollow">🔗</a> <a href="https://zed.dev/releases/stable" rel="nofollow">🔗</a> <a href="https://cursor.com/changelog" rel="nofollow">🔗</a> <a href="https://kiro.dev/changelog/" rel="nofollow">🔗</a>.
- **Automation and infrastructure:** refreshed Cloudflare browser bindings, sandbox readiness, AI SDK Harness authentication, IBM Bob self-hosted availability, retrieval integrations, Langfuse updates, MCP provenance, and skill discovery. Sources: <a href="https://developers.cloudflare.com/changelog/post/2026-09-21-browser-binding-methods/" rel="nofollow">🔗</a> <a href="https://vercel.com/changelog/ai-sdk-harness-native-subscription-authentication" rel="nofollow">🔗</a> <a href="https://bob.ibm.com/blog/" rel="nofollow">🔗</a> <a href="https://langfuse.com/changelog" rel="nofollow">🔗</a> <a href="https://modelcontextprotocol.io/specification" rel="nofollow">🔗</a>.
- **Comparisons:** removed cross-benchmark SWE-bench labels and inherited scores, fixed Gemini's incorrect 10M context claim, clarified included Copilot credits, and replaced unsupported fixed GPU rental/break-even claims with workload-based costing.

### Restored

- **Catalog entries kept from 3.61:** GPT-OSS-20B, GLM-5-Code, Nano Banana 2 Lite, PolyAI ADK, Gemma 4 26B A4B, Gemma 3 27B, Stability Audio 3.0, Grok STT, Langflow, OpenHands Agent Canvas, Anyscale, OctoAI, Predibase, RunPod Serverless, and the GPU, hosted-inference, TTS-price and browser-agent rows (Dendrite, ChatGPT Agent Mode, AnythingLLM, Browserless Agent, Kane CLI, Browsewright, Lightpanda Agent, Veilbrowser, Dev Browser, Intuned, Webwright, SimuLang). Price-bearing rows in the reworked tables are marked as historical listings dated 2026-09-13.
- **Earlier notes:** NVIDIA-Hugging Face agreement, Cursor Projects, Claude Opus 4.1 retirement, CrowdStrike lab, Google I/O and Microsoft Build notes, Kimi K2.7 Code in Copilot, free-tier verification, MCP 2026-07-28 spec and roadmap, GPU pricing note.
- **Root README:** the refresh cadence, sourcing order and exclusion rules.

### Removed / Deprecated

- **Retired endpoints:** Sora API shutdown passed on 2026-09-24; Gemini 2.5 Flash Image shut down on 2026-10-02; May Antigravity preview shut down on 2026-10-05; Grok transcription 1.0 routes to 2.0. Sources: <a href="https://elevenlabs.io/docs/changelog" rel="nofollow">🔗</a> <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> <a href="https://docs.x.ai/developers/release-notes" rel="nofollow">🔗</a>.
- **Access restrictions:** Gemini 2.5 text models remain served for prior active users, rather than new projects. Copilot's selected October 19 model retirements remain scheduled, not completed. Sources: <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a> <a href="https://github.blog/changelog/2026-09-18-upcoming-deprecation-of-selected-github-copilot-models-in-mid-october/" rel="nofollow">🔗</a>.
- **Catalog cleanup:** consolidated duplicate primary entries, kept restricted security models in availability notes, and removed transcription/music entries from TTS. Corrected verified repository paths and retained historical provenance where sources could not be refreshed.

## [2026-09-13] - Version 3.61 - Full 94-section refresh: GPT-6 Astra, DeepSeek-V4.1-Flash, Sakana Fugu, GLM-5.3 weights, Agents API

This entry rolls up the nine passes made on 2026-09-13 (v3.53 through v3.61) so there's one place to read the day's changes.

### Added
- **GPT-6 Astra** (Frontier, Specs, Benchmarks, Vision, Comparison tables): released 2026-09-03. 1.05M context, 128K output, $10.00 / $50.00 (cache read $1.00, write $12.50). 96.0% GPQA Diamond, 97.6% FrontierMath Tier 4 v2 (tier now saturated per Epoch AI), 87% MMMU-Pro (#1 on Artificial Analysis), 74.1% DeepSWE v1.1. OpenAI hasn't published a SWE-bench Verified score. Sources: <a href="https://openai.com/index/gpt-6-astra/" rel="nofollow">🔗</a>, <a href="https://x.com/EpochAIResearch/status/2098103831502708864" rel="nofollow">🔗</a>, <a href="https://artificialanalysis.ai/evaluations/mmmu-pro" rel="nofollow">🔗</a>
- **DeepSeek-V4.1-Flash** (Free-Source, Specs, Pricing, Multimodal, Benchmarks, Comparison tables): released 2026-09-10. 552B MoE causal encoder-decoder (8B/16B active), 1M context, image input at no premium, MIT weights, $0.15 / $0.60 off-peak. 90.9% GPQA Diamond, 74.1% MMLU-Pro. Retires V4-Flash and V4-Flash-Vision-Exp (kept as "(retired)" in historical rows). Source: <a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash" rel="nofollow">🔗</a>
- **Sakana Fugu Ultra v2.0 / Fugu Max v1.0** (Frontier, Regional, Comparison tables, Pricing Tiers): released 2026-09-11. Ultra routes across a pool of models, 1M context, $5.00 / $30.00 (2x/1.5x above 272K). Max is the $2.00-input variant. Neither is sold in the EU/EEA yet. Source: <a href="https://sakana.ai/fugu-release/" rel="nofollow">🔗</a>
- **Meta Muse Spark 1.3** (Frontier, Multimodal, Comparison tables): released 2026-09-02. ~20% fewer tool calls and ~25% fewer tokens than 1.2. $1.25 / $4.25. Source: <a href="https://research.meta.ai/blog/introducing-muse-spark-1-3" rel="nofollow">🔗</a>
- **GLM-5.3-Flash** (Free-Source, Pricing, Output Limits, Comparison tables): released 2026-08-26. First natively multimodal GLM-5, 320B/18B MoE, 1M context, MIT weights, $0.15 / $0.50. Source: <a href="https://z.ai/blog/glm-5.3-flash" rel="nofollow">🔗</a>
- **GPT Image 2.5 (Flare / Sunburst)** (Image Generation): released 2026-09-08. Output-token pricing. Source: <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a>
- **MiniCPM5-2B** (SLMs): OpenBMB, 2.5B dense, 128K context, Apache 2.0, released 2026-09-08. Vendor average 53.9 vs 51.1 for Qwen3.5-4B. Source: <a href="https://huggingface.co/openbmb/MiniCPM5-2B" rel="nofollow">🔗</a>
- **Seedance 2.5** (Video Generation): ByteDance, released 2026-07-31. 4K, up to 30s, joint audio-video.
- **OpenAI Agents API + hosted sandbox** (Cloud Automation, Execution Summary): public beta 2026-09-10. Codex harness as a managed cloud agent with subagents, HTTP MCP, hosted sandbox at container rates. Source: <a href="https://openai.com/index/introducing-the-agents-api/" rel="nofollow">🔗</a>
- **Cloudflare Sandboxes for Cursor Cloud Agents** (Cloud Automation): announced 2026-09-02. Source: <a href="https://www.cloudflare.com/press/press-releases/2026/cloudflare-expands-support-for-ai-coding-agents-with-cursor-cloud-agents-on-cloudflare-sandboxes/" rel="nofollow">🔗</a>
- **Gemini Enterprise Agent Platform (Computer Use)** (Cloud Sandbox): Google Cloud preview. Source: <a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/computer-use" rel="nofollow">🔗</a>
- **Sonic-3.6 GA, Eleven v3 Conversational** (TTS Proprietary, Speech Arena): Sonic-3.6 #1 on both AA Speech Arenas (Elo 1276). Top-5 refreshed to September 2026. Sources: <a href="https://www.cartesia.ai/blog/sonic-3.6" rel="nofollow">🔗</a>, <a href="https://elevenlabs.io/docs/changelog" rel="nofollow">🔗</a>, <a href="https://artificialanalysis.ai/text-to-speech" rel="nofollow">🔗</a>
- **Stagehand v4, Cloudflare Kitesurf** (Developer Libraries): 2026-08-10 and 2026-08-06. Sources: <a href="https://browserbase.com/changelog/stagehand-v4" rel="nofollow">🔗</a>, <a href="https://developers.cloudflare.com/changelog/post/2026-08-06-kitesurf" rel="nofollow">🔗</a>
- **Langfuse v4 GA, Helicone maintenance mode, Dify Agent v1.16, RAGFlow v0.27, Unsloth Desktop** (Evaluation, RAG, Fine-tuning). Sources: <a href="https://langfuse.com/changelog" rel="nofollow">🔗</a>, <a href="https://www.helicone.ai/blog/joining-mintlify" rel="nofollow">🔗</a>, <a href="https://github.com/langgenius/dify" rel="nofollow">🔗</a>, <a href="https://github.com/infiniflow/ragflow" rel="nofollow">🔗</a>, <a href="https://github.com/unslothai/unsloth" rel="nofollow">🔗</a>
- **Claude Code, Devin Desktop, JetBrains AI** (Subscription Pricing - Coding assistants). **Sakana AI, Zhipu AI** (Regional Availability). **Terminal-Bench, DeepSWE** (Benchmark Sources). **Computer Use, Peak / Off-peak Pricing, Reasoning Effort** (Glossary). New Primary Sources rows for every vendor page cited in this entry.

### Updated
- **GLM-5.3 open weights** (six rows): published 2026-08-28 under a custom GLM-5.3 license, so the "pending" notes are gone. **MiniMax M3** weights were also on Hugging Face already, which the doc hadn't caught up with. Sources: <a href="https://huggingface.co/zai-org/GLM-5.3" rel="nofollow">🔗</a>, <a href="https://huggingface.co/MiniMaxAI/MiniMax-M3" rel="nofollow">🔗</a>
- **Vision Capabilities**: Gemini 3.1 Pro and GPT-5.4 MMMU-Pro corrected to the official 80.5% and 81.2%. The old 95% / 94% figures didn't match either vendor's model card. Sources: <a href="https://deepmind.google/models/evals-methodology/gemini-3-1-pro" rel="nofollow">🔗</a>, <a href="https://openai.com/index/introducing-gpt-5-4/" rel="nofollow">🔗</a>
- **AIME 2025 Leaderboard**: duplicate GLM-4.7 row removed, re-ranked by score, GLM-5.2's AIME 2026 score separated with a note.
- **CLI tools**: Claude Code v2.1.270 (2026-09-12), Codex CLI v0.154.0 (2026-09-09), OpenHands v1.18.0 (2026-09-11), Qwen Code v0.21.11. Sources: <a href="https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md" rel="nofollow">🔗</a>, <a href="https://github.com/openai/codex/releases" rel="nofollow">🔗</a>, <a href="https://github.com/All-Hands-AI/OpenHands/releases" rel="nofollow">🔗</a>
- **IDEs**: Cursor Projects (2026-09-10) and self-hosted machines (2026-09-02) on top of 3.13. Anysphere now a SpaceX subsidiary (2026-08-14), pricing unchanged. Devin Desktop 3.1 series and Cascade retired 2026-07-01 in favour of Devin Local. Zed 1.19.2 (2026-09-09). Sources: <a href="https://cursor.com/changelog" rel="nofollow">🔗</a>, <a href="https://zed.dev/releases/stable" rel="nofollow">🔗</a>
- **API providers**: OpenRouter acquired by Stripe (~$7.5B, 2026-08-19). Portkey Gateway 2.0 open source. Vercel AI Gateway September model additions. NVIDIA to acquire Hugging Face ($12.93B, 2026-09-03, hub stays open). B200/H200 pricing for RunPod, Lambda, Vast.ai. Fireworks pricing from Sep 1. Sources: <a href="https://openrouter.ai/blog/announcements/openrouter-is-joining-stripe" rel="nofollow">🔗</a>, <a href="https://portkey.ai/blog/gateway-2-0" rel="nofollow">🔗</a>, <a href="https://vercel.com/changelog" rel="nofollow">🔗</a>, <a href="https://blogs.nvidia.com/blog/nvidia-to-acquire-hugging-face/" rel="nofollow">🔗</a>, <a href="https://www.runpod.io/pricing" rel="nofollow">🔗</a>
- **Speech**: GPT-Live-1 API launched 2026-09-10 at $0.05/min. Deepgram Flux trial ended 2026-09-12 ($45/1M chars). Cartesia pricing row moved to Sonic-3.6. Gpt-4o-mini-transcribe $0.003/min. Gpt-4o-mini-tts added. Sources: <a href="https://openai.com/index/introducing-gpt-live-1-in-the-api/" rel="nofollow">🔗</a>, <a href="https://www.cartesia.ai/pricing" rel="nofollow">🔗</a>
- **Runway** (Video Generation): Adobe Premiere/After Effects plugins (2026-09-08), Team Plan (2026-09-04), hosted Wan 3.0, Ruby HDR model. Source: <a href="https://runway.com/changelog" rel="nofollow">🔗</a>
- **AI Safety & Guardrails**: LLM Guard and Rebuff are archived by Protect AI (2026-07-09) and aren't maintained any more, so both rows carry a warning.
- **MCP Ecosystem**: 2026-07-28 spec final and 2026-08-22 roadmap. Chrome DevTools MCP 51,800+ stars. Source: <a href="https://github.com/ChromeDevTools/chrome-devtools-mcp" rel="nofollow">🔗</a>
- **skills.sh**: 1,461,594+ skills listed, find-skills at 3.4M installs. Source: <a href="https://skills.sh" rel="nofollow">🔗</a>
- **Pricing and guides**: ChatGPT Pro shown as two tiers ($100 and $200, since 2026-04-09). Claude Sonnet 5 $2.00 / $10.00 confirmed permanent. Pricing Tiers, Getting Started picks, Reasoning Use Cases, Self-Hosting vs API and the Sort by Price / Context / Latest Update tables refreshed for the models above. Consumer GPU street-price note added (RTX 5090 ~$5,000+). Source: <a href="https://openai.com/chatgpt/pricing/" rel="nofollow">🔗</a>
- **Table repairs**: 26 rows across 12 tables had the wrong cell count (Image Generation, Web IDEs, Terminal Enhancers, Assisted CLI, Unified APIs, Computer Use, Multi-Agent, Fine-tuning, Evaluation, Sort by Latest Update, Release Windows, OpenHands Agent Canvas). Every table now has the same cell count on every row. A duplicate Google Colab CLI row is gone too.
- **Metadata**: version 3.61. Last Updated 2026-09-13 16:30 UTC. Highlights rewritten around September 2026 releases.

### Removed / Deprecated
- **DeepSeek-V4-Flash / V4-Flash-Vision-Exp**: retired by DeepSeek 2026-09-10. The historical benchmark rows stay but they're labeled "(retired)".
- **Claude Opus 5 training-cutoff note**: removed a "most recent cutoff" claim that wasn't true, since Fable 5.1 and Mythos 5.1 cut more recently.

## [2026-09-10] - Repository housekeeping - CC BY 4.0 relicense, root README, preview image

### Changed
- **License**: relicensed from CC BY-NC 4.0 to **CC BY 4.0**. `LICENSE` now carries the verbatim Creative Commons Attribution 4.0 International text so GitHub's license detection recognises it instead of reporting "NOASSERTION". Commercial reuse is now permitted with attribution. Badges, the At a Glance block, and the License section in `docs/readme.md` were updated to match. Source: <a href="https://creativecommons.org/licenses/by/4.0/" rel="nofollow">🔗</a>

### Added
- **Root `README.md`**: a landing page at the repository root so clones and `raw.githubusercontent.com` requests find a README. Covers the last-verified date, the update cadence, the sourcing order, how to submit a correction, and a section index that links into `docs/readme.md`. Model and tool content stays in `docs/readme.md` only.
- **`assets/preview.png`**: rendered screenshot of the Top Models by Category and Frontier Models tables, shown at the top of the root README. Rendered directly from the live tables in `docs/readme.md`, so it can be regenerated after any data refresh.

### Notes
- No model, pricing, or benchmark data changed in this pass. The Last Updated timestamp in `docs/readme.md` stays at 2026-09-02 22:30 UTC because no data was re-verified.

## [2026-09-02] - Version 3.52 - Gemini 3.8 Flash, Claude Fable 5.1, Muse Voice Transcribe, Mercury 2.5, Tencent Hy4

### Added
- **Gemini 3.8 Flash and Gemini 3.8 Flash Cyber** (Frontier Models, Model Specifications, Regional Availability, Comprehensive Benchmark Reference, Sort by Latest Update, Sort by Price, Sort by Performance, Model Pricing Comparison, Highlights): released 2026-09-02 00:00 UTC. Successor to Gemini 3.7 Flash with 1M context, 64K output, three effort levels. Introductory $0.75 / $3.75 per 1M tokens through 2026-12-31. **Gemini 3.8 Flash Cyber** is restricted to Google's new **Fairwind Program** for trusted defenders. Sources: <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/" rel="nofollow">🔗</a>, <a href="https://deepmind.google/models/model-cards/gemini-3-8-flash/" rel="nofollow">🔗</a>
- **Claude Fable 5.1 and Mythos 5.1** (Frontier Models, Model Specifications, SWE-bench Verified Leaderboard, Commercial Coding Models, Reasoning Model Details, Full Benchmark Table, Sort by Performance, Sort by Price, Model Pricing Comparison, Sort by Latest Update, Release Windows, Notes on Limited Availability Models, Highlights, Supplemental notes): released 2026-09-01 00:00 UTC by Anthropic. Same $10.00 / $50.00 base pricing and 1M context as Fable 5 / Mythos 5, but cache reads cut 75% to **$0.25 / 1M tokens** (5-min writes $12.50, 1-hour writes $20.00). Knowledge cutoff June 2026. Retirement not sooner than 2026-09-01 2027. Reported scores: 52.6% Terminal-Bench-Science and 55.8% Terminal-Bench 4.0 (Fable 5.1). 60.9% Terminal-Bench 4.0 (Mythos 5.1). Mythos 5.1 restricted to Glasswing, CVP, and LSVP partners. Sources: <a href="https://www.anthropic.com/claude-fable-and-mythos-5-1" rel="nofollow">🔗</a>, <a href="https://www.anthropic.com/claude/fable" rel="nofollow">🔗</a>
- **Muse Voice Transcribe** (Multimodal Models, Speech-to-Text table, TTS Pricing Comparison, Use-Case Recommendations, Model Labs, Sort by Latest Update, Release Windows, Highlights, Supplemental notes): Meta Superintelligence Labs' first real-time audio perception model released 2026-09-01 00:00 UTC. Combines streaming ASR, 20+ speaker diarization, and endpointing in a single model. 3.1% WER on Artificial Analysis streaming STT (rank #1). 25 verified languages (70+ trained). API $3.00 per 1,000 audio minutes ($0.18/hr). Powers Fn-key dictation in Meta AI Mac and voice input in Muse Code. Sources: <a href="https://research.meta.ai/blog/introducing-muse-voice-transcribe" rel="nofollow">🔗</a>, <a href="https://developer.meta.com/ai/models/muse-voice-transcribe/" rel="nofollow">🔗</a>
- **Mercury 2.5 Preview** (Frontier Models, Model Specifications, Speed & Latency, Commercial Coding Models, Reasoning Model Details, Model Labs, Model Router Services, Sort by Price, Sort by Latest Update, Release Windows, Full Benchmark Table, Highlights, Supplemental notes): Inception Labs diffusion reasoning LLM released 2026-08-31 00:00 UTC via OpenRouter (`inception/mercury-2.5-preview`). 260K context, ~1,107 tok/s output, $0.04 / $0.15 per 1M tokens, $0.004 cached input. OpenAI-compatible endpoint with reasoning, tool use, and structured output. Source: <a href="https://openrouter.ai/inception/mercury-2.5-preview" rel="nofollow">🔗</a>
- **Tencent Hy4 preview** (Free-Source Models, Frontier Models, Model Specifications, Commercial Coding Models, Sort by Context Window, Sort by Latest Update, Release Windows, Highlights, Supplemental notes): Tencent Hunyuan 770B/49B-active MoE released 2026-08-28 00:00 UTC under Apache 2.0. 1M context, Gated DeepSeek Sparse Attention + IndexCache, iHC residual, native MTP speculative decoding. Weights on Hugging Face, ModelScope, GitHub, and GitCode. Reported 31.8% inference throughput gain. Source: <a href="https://www.tencent.com/tencent-releases-and-open-sources-tencent-hy4-preview" rel="nofollow">🔗</a>
- **Gemini 3.5 Transcribe** (Speech-to-Text table, Supplemental notes): Google STT model released 2026-08-26 00:00 UTC in two variants: `gemini-3.5-transcribe` (unary, with diarization + word-level timestamps) and `gemini-3.5-transcribe-live` (WebSocket streaming). 2.6% average WER, 85+ languages, $2.00 / 1M input audio + $12.00 / 1M output text. Powers Gboard Rambler and the Chrome extension. Sources: <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-5-transcribe/" rel="nofollow">🔗</a>, <a href="https://ai.google.dev/gemini-api/docs/models/gemini-3.5-transcribe" rel="nofollow">🔗</a>
- **CrowdStrike Cyber Superintelligence Lab** (Supplemental notes): announced 2026-09-01 00:00 UTC to bring frontier AI research to cyber defense. Source: <a href="https://www.crowdstrike.com/news/" rel="nofollow">🔗</a>
- **Glossary terms** (Reference - Glossary): added Diffusion LLM (dLLM), dLLM, Diarization, and Watermark definitions. Source: <a href="https://www.anthropic.com/news/claude-text-watermark" rel="nofollow">🔗</a>
- **New Primary Sources** (Data Sources): added Anthropic Claude Fable 5.1 announcement, Claude text watermark, Claude Code changelog, Gemini 3.8 Flash blog and model card, Gemini 3.5 Transcribe blog and API docs, Fairwind Program, Meta Muse Voice Transcribe, Inception Labs Mercury 2.5 OpenRouter catalog and models page, and Tencent Hy4 preview press release and Hugging Face.

### Updated
- **Claude Code** (CLI Tools - Autonomous Coding Agents): bumped tracked version to v2.1.258 (2026-09-01 00:00 UTC) with `claude-fable-5-1` default Fable model since v2.1.257. Source: <a href="https://code.claude.com/docs/en/changelog" rel="nofollow">🔗</a>
- **Codex CLI** (CLI Tools - Autonomous Coding Agents): bumped tracked version to v0.149.2 (2026-09-01 00:00 UTC). Source: <a href="https://developers.openai.com/codex/changelog" rel="nofollow">🔗</a>
- **DeepSeek V4 peak/off-peak pricing** (Cached & Batch Pricing, Model Pricing Comparison, Highlights, Supplemental notes): V4-Pro $0.66–$1.32 in / $1.98–$3.96 out. V4-Flash $0.22–$0.44 / $0.66–$1.32. Off-peak 50% of peak. Peak 01:00–04:00 and 06:00–10:00 UTC Mon–Fri. Effective 2026-08-16 16:00 UTC. Source: <a href="https://api-docs.deepseek.com/quick_start/pricing" rel="nofollow">🔗</a>
- **Top Models by Category** (Header): added Speed (Tok/s) row, swapped "Open Source #2" to DeepSeek V4-Pro, and added Fable 5.1 as the #2 coding model. Source: <a href="https://benchlm.ai/models/mercury-2-5-preview" rel="nofollow">🔗</a>
- **Regional Availability** (Model Specifications): added Google Fairwind Program note for Gemini 3.8 Flash Cyber. Source: <a href="https://blog.google/innovation-and-ai/technology/safety-security/fairwind-program/" rel="nofollow">🔗</a>
- **Header metadata**: bumped document version to 3.52, refreshed Last Updated to 2026-09-02 22:30 UTC, rewrote Highlights around the new September 2026 releases.
- **Date stamps** in Model Specifications, Comprehensive Benchmark Reference, and Model Pricing Comparison: refreshed from 2026-08-24 to 2026-09-02.

### Removed / Deprecated
- **Claude Opus 4.1** (Highlights and notes): removed from active model listings. Retired from the Claude API on 2026-08-05 (still listed for Amazon Bedrock and Google Cloud). Source: <a href="https://platform.claude.com/docs/en/about-claude/models/overview" rel="nofollow">🔗</a>

---

## [2026-08-24] - Version 3.51 - Full 94-section refresh: Claude Opus 5, Grok 4.6, GLM-5.3, GPT-5.6 repricing, DeepSeek open weights

### Added
- **Claude Opus 5** (Frontier Models, SWE-bench Verified Leaderboard #1 at 96.0%, Commercial Coding Models, Model Specifications, Full Benchmark Table, comparison tables): new Opus-tier flagship released 2026-07-24 at $5.00 / $25.00, 1M context, 128K output, May 2026 cutoff, ARC-AGI-2 90.4%. Sources: <a href="https://www.anthropic.com/news/claude-opus-5" rel="nofollow">🔗</a>, <a href="https://platform.claude.com/docs/en/about-claude/models/overview" rel="nofollow">🔗</a>, <a href="https://arcprize.org/results/anthropic-claude-opus-5" rel="nofollow">🔗</a>
- **Grok 4.6** (Frontier Models, Model Specifications): xAI flagship released 2026-08-12. 500K context, tiered $2.00 / $6.00 under 200K prompt tokens and $4.00 / $12.00 above. Cutoff 2026-02-01. Sources: <a href="https://x.ai/news/grok-4-6" rel="nofollow">🔗</a>, <a href="https://docs.x.ai/developers/models" rel="nofollow">🔗</a>
- **GLM-5.3** (Frontier Models, Commercial Coding Models, Model Pricing Comparison): Zhipu coding flagship released 2026-08-14 at $1.40 / $4.40. Open weights pending ~2026-08-28. Sources: <a href="https://z.ai/blog/glm-5.3" rel="nofollow">🔗</a>, <a href="https://docs.z.ai/guides/overview/pricing" rel="nofollow">🔗</a>
- **Gemini 3.7 Flash and Gemini 3.6 Flash** (Frontier Models, Model Specifications, Full Benchmark Table): released 2026-08-13 and 2026-07-21 at intro $0.75 / $3.75 through 2026-12-31. Gemini 3.5 Flash-Lite ($0.30 / $2.50) added to pricing specs. Source: <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a>
- **GPT-5.6 Cyber** (Cached & Batch Pricing, Notes on Limited Availability Models): released 2026-08-10 at $12.50 / $75.00, restricted to Daybreak Red partners. Source: <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a>
- **DeepSeek-V4-Pro open weights, Qwen3.8-27B, Qwen3.8-2.4T-A95B, Muse Glimmer 30B, Nemotron 3.5 Lightning** (Free-Source Models): new open-weight releases verified on official Hugging Face orgs. Sources: <a href="https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro-0813" rel="nofollow">🔗</a>, <a href="https://huggingface.co/Qwen/Qwen3.8-2.4T-A95B" rel="nofollow">🔗</a>, <a href="https://huggingface.co/meta-models/Muse-Glimmer-30B" rel="nofollow">🔗</a>, <a href="https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16" rel="nofollow">🔗</a>
- **DeepSeek-V4-Flash-Vision-Exp** (Model Specifications, Leading Multimodal Models): experimental multimodal released 2026-08-21 at V4-Flash rates. Source: <a href="https://api-docs.deepseek.com/news/news260821" rel="nofollow">🔗</a>
- **Meta Muse Spark 1.2** (Frontier Models, Commercial Coding Models, Model Labs): coding-optimized release 2026-08-05 with global Meta Model API at $1.25 / $4.25. Source: <a href="https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2" rel="nofollow">🔗</a>
- **Qwen3-Coder-Next** (Open-Source Coding Models): 80B/3B-active MoE, Apache 2.0. Source: <a href="https://huggingface.co/Qwen/Qwen3-Coder-Next" rel="nofollow">🔗</a>
- **LFM2.5-2.6B and LFM2.5-VL-3B** (Small Language Models): Liquid AI on-device releases 2026-08-04 and 2026-08-12. Source: <a href="https://huggingface.co/LiquidAI/LFM2.5-2.6B" rel="nofollow">🔗</a>
- **Celeris-1, Mercury 2, Ling 3.0 Flash** (Speed & Latency): diffusion LLMs now topping Artificial Analysis throughput. Source: <a href="https://artificialanalysis.ai/models" rel="nofollow">🔗</a>
- **MiniMax H3 and FLUX 3** (Video Generation Models): MiniMax open omni-modal 33B video model (2026-08-03) and first Black Forest Labs video model (2026-08-04). Sources: <a href="https://www.minimax.io/news/minimax-h3-open-source" rel="nofollow">🔗</a>, <a href="https://docs.bfl.ml/release-notes" rel="nofollow">🔗</a>
- **Grok Imagine Image 2.0** (Image Generation): GA 2026-08-07 at $0.04/image. Source: <a href="https://x.ai/news/grok-imagine-image-2" rel="nofollow">🔗</a>
- **Muse Code (beta) and Crush** (Autonomous Coding Agents): Meta terminal agent (2026-08-05) and Charm terminal agent (v0.91.0, 2026-08-22). Sources: <a href="https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2" rel="nofollow">🔗</a>, <a href="https://github.com/charmbracelet/crush" rel="nofollow">🔗</a>
- **Grok Bot** (Cloud Automation): xAI always-on agent teammates, beta 2026-08-11. Source: <a href="https://x.ai/news/introducing-grok-bot" rel="nofollow">🔗</a>
- **Cloudflare AI Gateway** (Unified APIs & Aggregators) and **Cloudflare Workers AI** (Free Tier APIs): unified AI control plane (2026-08-07) and 10K Neurons/day free tier. Sources: <a href="https://blog.cloudflare.com/workers-ai-gateway-unification/" rel="nofollow">🔗</a>, <a href="https://developers.cloudflare.com/workers-ai/platform/pricing/" rel="nofollow">🔗</a>
- **Novita AI** (Budget Model Aggregators): from $0.02/$0.05 per 1M. Source: <a href="https://novita.ai/pricing" rel="nofollow">🔗</a>
- **LlamaFirewall** (AI Safety), **GraphRAG and LightRAG** (RAG Frameworks), **Tinker** (Fine-tuning Platforms), **W&B Weave** (Evaluation & Observability), **Bifrost** (Model Routers): verified additions from official GitHub/vendor pages. Sources: <a href="https://github.com/meta-llama/PurpleLlama" rel="nofollow">🔗</a>, <a href="https://github.com/microsoft/graphrag" rel="nofollow">🔗</a>, <a href="https://github.com/HKUDS/LightRAG" rel="nofollow">🔗</a>, <a href="https://thinkingmachines.ai/tinker/" rel="nofollow">🔗</a>, <a href="https://github.com/wandb/weave" rel="nofollow">🔗</a>, <a href="https://github.com/maximhq/bifrost" rel="nofollow">🔗</a>
- **voyage-code-4 and jina-reranker-v3.5** (Embedding/Reranking Models): released 2026-08-13 and 2026-07-27. Sources: <a href="https://blog.voyageai.com/2026/08/13/voyage-code-4/" rel="nofollow">🔗</a>, <a href="https://jina.ai/models/jina-reranker-v3.5/" rel="nofollow">🔗</a>
- **Sonic-3.6, Qwen-Audio-3.0-TTS, Deepgram Flux TTS, Simba 3.2** (Speech & TTS): new arena leader and TTS releases with per-character pricing rows. Sources: <a href="https://artificialanalysis.ai/text-to-speech" rel="nofollow">🔗</a>, <a href="https://www.alibabacloud.com/blog/qwen-audio-3-0-tts-more-multilingual-easier-to-direct_603379" rel="nofollow">🔗</a>, <a href="https://deepgram.com/product/text-to-speech/flux" rel="nofollow">🔗</a>, <a href="https://docs.speechify.ai/build/changelog/2026/7/8" rel="nofollow">🔗</a>
- **Perplexity, Microsoft Copilot (Microsoft 365 Premium), and Cursor** subscription rows (Cost Analysis). **Open Weights** and **Prompt Caching** glossary terms. New Primary Sources rows (Perplexity, Microsoft, Alibaba Cloud). Sources: <a href="https://www.perplexity.ai/hub/pricing" rel="nofollow">🔗</a>, <a href="https://www.microsoft.com/en-us/microsoft-365/premium" rel="nofollow">🔗</a>, <a href="https://cursor.com/pricing" rel="nofollow">🔗</a>

### Updated
- **GPT-5.6 repricing** (2026-07-30): Sol $4.00 / $20.00 promo through 2026-11-21, Terra $2.00 / $12.00, Luna $0.20 / $1.20. Context 1.05M. Cutoff 2026-02-16. Applied across Frontier, spec, pricing, and guide tables. Source: <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a>
- **DeepSeek peak/off-peak pricing restructure** across all pricing tables (V4-Flash $0.22–$0.44 in / $0.66–$1.32 out. V4-Pro $0.66–$1.32 / $1.98–$3.96). V3.2 delisted note. Source: <a href="https://api-docs.deepseek.com/quick_start/pricing" rel="nofollow">🔗</a>
- **Claude Sonnet 5** $2.00 / $10.00 intro pricing made permanent (2026-09-01 increase cancelled). Source: <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a>
- **Kimi K3 open weights released 2026-07-27** under the Kimi K3 License (2.8T / 104B active). License corrected from "Modified MIT" everywhere. Source: <a href="https://huggingface.co/moonshotai/Kimi-K3" rel="nofollow">🔗</a>
- **Qwen 3.8 → Qwen3.8-Max GA** (2026-08-03, $2.00 / $6.00 on Alibaba Cloud Model Studio). Source: <a href="https://www.alibabacloud.com/help/en/model-studio/models" rel="nofollow">🔗</a>
- **Model Specifications**: Claude Sonnet 4.6 output now 128K. Opus 4.8 spec row added. Batch-output beta header corrected. Anthropic on Microsoft Foundry. XAI/SpaceXAI branding and distribution. Meta Model API global. Sources: <a href="https://platform.claude.com/docs/en/about-claude/models/overview" rel="nofollow">🔗</a>, <a href="https://docs.x.ai/docs/models" rel="nofollow">🔗</a>
- **Benchmarks**: Full Benchmark Table rows for Claude Opus 5, Qwen3.8-Max, Gemini 3.7 Flash. FrontierMath v2 note and GPT-5.6 Sol Tier 4 v2 83.0%. Top Models by Category (Coding/Agentic #1 now Claude Opus 5. Open Source #2 DeepSeek V4-Pro). Sources: <a href="https://epoch.ai/benchmarks/frontiermath-tier-4-v2" rel="nofollow">🔗</a>, <a href="https://deepmind.google/models/model-cards/gemini-3-7-flash/" rel="nofollow">🔗</a>
- **MCP 2026-07-28 specification final** (stateless core, MRTR, Tasks + MCP Apps extensions, auth hardening) plus new roadmap (2026-08-22). Sources: <a href="https://blog.modelcontextprotocol.io/posts/2026-07-28/" rel="nofollow">🔗</a>, <a href="https://blog.modelcontextprotocol.io/posts/mcp-roadmap/" rel="nofollow">🔗</a>
- **CLI tools**: Claude Code v2.1.241 (Opus 5 default since v2.1.219), Codex CLI v0.149.1, Goose v1.47.0, Kimi Code CLI v0.38.0 (+official repo link fix), MiMo Code repo link fix, Antigravity CLI v2.9.1, Qwen Code v0.21.11 + Desktop, Gemini CLI OSS v0.55.1, Warp Factories. Sources: <a href="https://code.claude.com/docs/en/changelog" rel="nofollow">🔗</a>, <a href="https://developers.openai.com/codex/changelog" rel="nofollow">🔗</a>, <a href="https://antigravity.google/changelog" rel="nofollow">🔗</a>, <a href="https://docs.warp.dev/changelog/2026/" rel="nofollow">🔗</a>
- **IDEs**: Cursor 3.12, Windsurf rebranded to Devin Desktop (Cognition), Kiro 1.0.337, Zed 1.16.1, Visual Studio 18.9.1, Qoder Security/Mobile, v0 Platform API GA, Replit Cloud price cuts, GitHub Copilot model picker (Kimi K3 GA, MAI-Code-1.1-Flash). Sources: <a href="https://cursor.com/changelog" rel="nofollow">🔗</a>, <a href="https://devin.ai/desktop" rel="nofollow">🔗</a>, <a href="https://kiro.dev/changelog/ide/" rel="nofollow">🔗</a>, <a href="https://zed.dev/releases/stable/latest" rel="nofollow">🔗</a>, <a href="https://github.blog/changelog/label/copilot/" rel="nofollow">🔗</a>
- **API providers**: OpenRouter 500+ models + Stripe acquisition agreement (2026-08-21), LiteLLM Auto-Router, Portkey Gateway 2.0 (1,600+ models), Vercel AI Gateway updates, GPU cloud repricing (RunPod, Lambda, Fireworks on-demand GPUs, H200/B200 footnote), Cerebras ~3,000 tok/s catalog. Sources: <a href="https://openrouter.ai/announcements" rel="nofollow">🔗</a>, <a href="https://www.runpod.io/pricing" rel="nofollow">🔗</a>, <a href="https://lambda.ai/service/gpu-cloud" rel="nofollow">🔗</a>, <a href="https://fireworks.ai/pricing" rel="nofollow">🔗</a>
- **Automation**: ChatGPT Atlas retired 2026-08-09 (folded into ChatGPT/Codex), Stagehand v4, Cloudflare Kitesurf in Browser Run, Gemini Spark 160+ countries + Chrome auto browse, Claude Cowork web/mobile (2026-08-18), Bedrock AgentCore EC2 runtime GA, Microsoft Agent Framework Harness GA. Sources: <a href="https://help.openai.com/en/articles/20001371-evolving-atlas-into-chatgpt-for-browser-based-agentic-work" rel="nofollow">🔗</a>, <a href="https://www.browserbase.com/changelog/stagehand-v4" rel="nofollow">🔗</a>, <a href="https://blog.cloudflare.com/kitesurf/" rel="nofollow">🔗</a>
- **AI Infrastructure**: Langfuse v4 GA (2026-08-17), Helicone in maintenance mode under Mintlify, RAGFlow v0.27, Dify Agent v1.16, NeMo Guardrails repo move + v0.23, Lakera (Check Point), Unsloth Desktop (2026-08-11) + Dynamic v3.0 GGUFs, skills.sh leaderboard refresh (find-skills 3.1M installs. Mattpocock/skills). Sources: <a href="https://langfuse.com/changelog/2026-08-17-langfuse-v4" rel="nofollow">🔗</a>, <a href="https://ragflow.io/changelog" rel="nofollow">🔗</a>, <a href="https://unsloth.ai/docs/new/changelog" rel="nofollow">🔗</a>, <a href="https://skills.sh" rel="nofollow">🔗</a>
- **Speech**: AA Speech Arena August refresh (Sonic-3.6 #1), AssemblyAI default now Universal-3.5 Pro (2026-08-07), Speechmatics credit billing (2026-08-01), voyage-4-large replaces voyage-3-large, rerank-2.5 $0.05/1M. Sources: <a href="https://artificialanalysis.ai/text-to-speech" rel="nofollow">🔗</a>, <a href="https://www.assemblyai.com/docs/getting-started/universal-3-5-pro" rel="nofollow">🔗</a>, <a href="https://docs.voyageai.com/docs/pricing" rel="nofollow">🔗</a>
- **Hardware & guides**: RTX 5090 (32 GB) added to consumer tiers and self-hosting guide. Pricing tiers, Getting Started, Free APIs, and comparison tables reconciled with all pricing changes. ⭐ markers refreshed to the 2026-07-25+ window. Source: <a href="https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/" rel="nofollow">🔗</a>
- **Header metadata**: document version bumped to 3.51. Last Updated badge and timestamps refreshed to 2026-08-24 00:00 UTC. Highlights rewritten around the July-August 2026 releases.

### Removed / Deprecated
- **TensorZero** (Budget Model Aggregators): removed. Repository archived 2026-06-12 and project wound down. Source: <a href="https://github.com/tensorzero/tensorzero" rel="nofollow">🔗</a>
- **Banana.dev** (Hosted Open Source Models): removed. Service sunset per official site. Source: <a href="https://www.banana.dev/" rel="nofollow">🔗</a>
- **Duplicate rows removed**: Kimi K3 and Meta Muse Spark 1.1 (Output Token Limits), MiniMax Video-01 (Video Generation), Langtrain and Tuning Engines (Fine-tuning Platforms).
- **ChatGPT Atlas** marked discontinued (retired 2026-08-09). **GitHub Models** not added to Free Tier APIs because it was fully retired 2026-07-30. Source: <a href="https://docs.github.com/en/github-models/about-github-models" rel="nofollow">🔗</a>

---

## [2026-07-19] - Version 3.50 - Inkling, Qwen 3.8, LongCat-2.0, Hy3, and MiMo Code additions

### Added
- **Inkling** (Thinking Machines Lab, 2026-07-15): new 975B-parameter open-weight model with 1M context, native multimodal (text/image/audio), Apache 2.0 license, $1.87/$4.68 API pricing, 41 on Artificial Analysis Intelligence Index. Added to Frontier Models, Model Specifications (Output Token Limits, Cached & Batch Pricing, Training Data Cutoffs, Multilingual Support, Regional Availability), and Comparison Tables. Source: <a href="https://www.artificialanalysis.ai/articles/inkling" rel="nofollow">🔗</a>
- **Qwen 3.8** (Alibaba, 2026-07-19): new 2.4T-parameter open-weight model in preview on Token Plan/Qoder/QoderWork. Claims "second only to Fable 5" on coding benchmarks. Added to Frontier Models, Model Specifications (Output Token Limits, Cached & Batch Pricing, Training Data Cutoffs, Multilingual Support, Regional Availability), and Comparison Tables. Source: <a href="https://qwenlm.github.io/" rel="nofollow">🔗</a>
- **LongCat-2.0** (Meituan, 2026-06-30): new 1.6T-parameter open-weight model with ~48B active parameters per token, 1M context, MIT license, agentic coding focus, trained on domestic Chinese ASICs. Added to Free-Source Models and Open-Source Coding Models. Source: <a href="https://longcat.chat/blog/longcat-2.0/" rel="nofollow">🔗</a>
- **Hy3** (Tencent, 2026-07-06): new 295B-parameter open-weight model with 21B active parameters per token, 256K context, Apache 2.0 license, integrated into WeChat. Added to Free-Source Models. Source: <a href="https://cloud.tencent.com/document/product/1729/97730" rel="nofollow">🔗</a>
- **MiMo Code** (Xiaomi, 2026-06-11): new open-source terminal coding agent, MIT-licensed, 62% SWE-bench Pro, integrated with Claude Code, OpenClaw, and Hermes. Added to CLI Tools > Autonomous Coding Agents. Source: <a href="https://github.com/xiaomi/mimo-code" rel="nofollow">🔗</a>

### Updated
- **NVIDIA Nemotron 3 Ultra** (Frontier Models): updated context from 262K to 1M (NVFP4 Blackwell), reflecting the official 1M-token context specification. Source: <a href="https://research.nvidia.com/labs/nemotron/Nemotron-3-Ultra/" rel="nofollow">🔗</a>
- **Header metadata**: bumped document version to 3.50 and refreshed the Last Updated timestamp to 2026-07-19 16:54 UTC.
- **Highlights**: added Inkling, Qwen 3.8, LongCat-2.0, Hy3, and MiMo Code highlights with official source links.
- **Model Specifications**: added Inkling and Qwen 3.8 to Output Token Limits, Cached & Batch Pricing, Training Data Cutoffs, Multilingual Support, and Regional Availability tables.

### Removed / Deprecated
- None.

---

## [2026-07-16] - Version 3.48 - Codex CLI 0.144.5 and IDE release-note refresh

### Added
- None.

### Updated
- **Codex CLI** (CLI Tools - Autonomous Coding Agents, Highlights, Supplemental notes): updated tracked release from 0.144.3 to 0.144.5 and noted the 2026-07-16 dangerous-command detection patch plus the 0.144.4 no-op patch on 2026-07-14. Source: <a href="https://developers.openai.com/codex/changelog" rel="nofollow">🔗</a>
- **Cursor** (IDEs - VS Code Forks, Highlights, Supplemental notes): updated the tracked release from 2026-06-30 to Cursor 3.11 on 2026-07-10 with side chats, conversation search, and simplified project/repo pickers. Source: <a href="https://cursor.com/changelog" rel="nofollow">🔗</a>
- **Kiro** (IDEs - VS Code Forks, Highlights, Supplemental notes): updated the tracked IDE release from 1.0.52 to 1.0.138 on 2026-07-13 with faster sessions, PowerShell trust on Windows, compaction fixes, and improved MCP tool recovery. Source: <a href="https://kiro.dev/changelog/ide/" rel="nofollow">🔗</a>
- **Windsurf and GitHub Copilot pricing guidance** (VS Code Forks, Cursor Alternatives, Subscription Pricing): corrected Windsurf's post-March 2026 plan structure and clarified GitHub Copilot's June 2026 usage-based billing as base subscription plus bundled AI Credits rather than flat all-in monthly pricing. Sources: <a href="https://windsurf.com/pricing" rel="nofollow">🔗</a>, <a href="https://github.com/features/copilot/plans" rel="nofollow">🔗</a>
- **Browser-use, Vercel AI Gateway, and MCP Ecosystem** (Developer Libraries, Browser-Only Agents, Model Router Services, MCP Ecosystem): refreshed Browser Use cloud pricing/free-tier details, clarified AI Gateway availability across Vercel plans with zero-markup paid credits, and updated MCP registry wording to match the official preview registry and spec docs. Sources: <a href="https://browser-use.com/pricing" rel="nofollow">🔗</a>, <a href="https://docs.browser-use.com/cloud/quickstart" rel="nofollow">🔗</a>, <a href="https://vercel.com/docs/ai-gateway" rel="nofollow">🔗</a>, <a href="https://vercel.com/docs/ai-gateway/pricing" rel="nofollow">🔗</a>, <a href="https://modelcontextprotocol.io/registry/about" rel="nofollow">🔗</a>, <a href="https://modelcontextprotocol.io/specification/draft/deprecated" rel="nofollow">🔗</a>
- **Header metadata**: bumped document version to 3.48 and refreshed the Last Updated timestamp to 2026-07-16 07:03 UTC.

### Removed / Deprecated
- None.

---

## [2026-07-15] - Version 3.47 - xAI Grok-4.5, Codex CLI 0.144.3, MCP registry growth

### Added
- **Grok-4.5** (Frontier Models, Model Specifications, Model Labs (Direct), Full Benchmark Table): new xAI frontier multimodal LLM (2026-07-08) with 500K context, text+image input, function calling, structured outputs, and reasoning. API pricing $2.00 input / $0.50 cached input / $6.00 output per 1M tokens. Available in Palantir AIP from 2026-07-14. Source: <a href="https://docs.x.ai/developers/models/grok-4.5" rel="nofollow">🔗</a>
- **Grok-4.5** (Sort by Latest Update, Model Pricing Comparison): mirrored the new flagship into the reference and pricing derived tables. Source: <a href="https://docs.x.ai/developers/models/grok-4.5" rel="nofollow">🔗</a>

### Updated
- **Codex CLI** (Autonomous Coding Agents): bumped tracked version from 0.142.5 (2026-07-01) to 0.144.3 (2026-07-13, version-only) and 0.144.2 (2026-07-13, restored Guardian auto-review policy after a prompting regression). Source: <a href="https://developers.openai.com/codex/changelog" rel="nofollow">🔗</a>
- **MCP Ecosystem**: refreshed the Glama community registry server count to 55,658 on 2026-07-15 (up from ~19,831 in March 2026). Sources: <a href="https://registry.modelcontextprotocol.io/" rel="nofollow">🔗</a>, <a href="https://glama.ai/mcp/servers" rel="nofollow">🔗</a>
- **Header metadata**: bumped document version to 3.47 and refreshed the Last Updated timestamp to 2026-07-15 13:24 UTC. Refreshed the "latest data" reference date and added Grok-4.5 and Codex CLI highlights.

### Removed / Deprecated
- None.

---

## [2026-07-11] - Version 3.46 - API pricing and free-tier refocus

### Updated
- **API Providers - Model Labs (Direct)**: replaced generic provider coverage with cheapest verified direct text APIs and documented free or trial access for Groq, Google Gemini, DeepSeek, Mistral, Cohere, OpenAI, Anthropic, and xAI. Sources: <a href="https://groq.com/pricing" rel="nofollow">🔗</a>, <a href="https://groq.com/groqcloud" rel="nofollow">🔗</a>, <a href="https://ai.google.dev/gemini-api/docs/pricing" rel="nofollow">🔗</a>, <a href="https://api-docs.deepseek.com/quick_start/pricing" rel="nofollow">🔗</a>, <a href="https://docs.mistral.ai/models/model-cards/mistral-small-4-0-26-03" rel="nofollow">🔗</a>, <a href="https://docs.mistral.ai/getting-started/quickstarts/studio/activate-and-generate-api-key" rel="nofollow">🔗</a>, <a href="https://docs.cohere.com/docs/command-r" rel="nofollow">🔗</a>, <a href="https://docs.cohere.com/docs/how-does-cohere-pricing-work" rel="nofollow">🔗</a>, <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a>, <a href="https://developers.openai.com/api/docs/quickstart" rel="nofollow">🔗</a>, <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a>, <a href="https://claude.com/pricing" rel="nofollow">🔗</a>, <a href="https://docs.x.ai/developers/pricing" rel="nofollow">🔗</a>
- **Free Tier APIs, Free AI APIs for Coding, Model Pricing Comparison, and Sort by Price**: rewrote these sections to focus on the cheapest official APIs and explicitly documented free access, including Groq Llama 3.1 8B Instant, Gemini 2.5 Flash-Lite, DeepSeek-V4-Flash, Mistral Small 4, Command R, GPT-5.4 nano, and Claude Haiku 4.5. Sources: <a href="https://groq.com/pricing" rel="nofollow">🔗</a>, <a href="https://ai.google.dev/gemini-api/docs/pricing" rel="nofollow">🔗</a>, <a href="https://api-docs.deepseek.com/quick_start/pricing" rel="nofollow">🔗</a>, <a href="https://docs.mistral.ai/models/model-cards/mistral-small-4-0-26-03" rel="nofollow">🔗</a>, <a href="https://docs.cohere.com/docs/command-r" rel="nofollow">🔗</a>, <a href="https://developers.openai.com/api/docs/pricing" rel="nofollow">🔗</a>, <a href="https://platform.claude.com/docs/en/about-claude/pricing" rel="nofollow">🔗</a>
- **Primary Sources**: added current official pricing and free-access references for OpenAI, Anthropic, Google Gemini, DeepSeek, Mistral, Cohere, Groq, xAI, and Vercel AI Gateway. Source: <a href="https://vercel.com/docs/ai-gateway/pricing" rel="nofollow">🔗</a>
- **Header metadata**: bumped document version to 3.46 and refreshed the Last Updated timestamp to 2026-07-11 19:14 UTC.

### Removed / Deprecated
- **Unsupported recurring free-tier claims**: removed standing free-tier wording for OpenAI and DeepSeek where the official pages did not support it.

---

## [2026-07-11] - Version 3.45 - GPT-Live voice models and Realtime API 2.1

### Added
- **GPT-Live (1 / 1 mini / Medium / High)** (Speech & TTS): OpenAI's full-duplex voice model family powering ChatGPT Voice, announced 2026-07-08. GPT-Live-1 default for paid tiers, GPT-Live-1 mini for Free. GPT-5.5 backend delegates complex work. API pending. Source: <a href="https://openai.com/index/introducing-gpt-live/" rel="nofollow">🔗</a>
- **GPT-Realtime 2.1 / 2.1-mini** (Speech & TTS): newer Realtime API speech-to-speech models with function calling, MCP servers, and SIP. Shipped 2026-07-06. Source: <a href="https://platform.openai.com/docs/guides/realtime" rel="nofollow">🔗</a>

### Updated
- **Speech & TTS section**: refreshed "Prices as of" date to July 2026 and added GPT-Live and GPT-Realtime 2.1 rows to the TTS Proprietary table.
- **Sort by Latest Update**: added a GPT-Live row dated 2026-07-08.
- **Primary Sources**: added OpenAI GPT-Live announcement and Realtime API 2.1 documentation sources.
- **Supplemental agent & CLI notes**: added a GPT-Live voice models note.
- **Evaluation & Observability**: refreshed the "As of" date to July 2026 and added Braintrust Topics active-observability GA (June 2026) to the Braintrust row. Source: <a href="https://www.braintrust.dev/blog/topics-ga" rel="nofollow">🔗</a>
- **Header metadata**: bumped document version to 3.45 and refreshed the Last Updated timestamp to 2026-07-11 21:56 UTC.

### Removed / Deprecated
- None.

---

## [2026-07-11] - Version 3.44 - GPT-5.6 GA and Gemma 4 refresh

### Added
- **Gemma 4**: recorded the 2026-07-06 public release of Gemma 4 31B and Gemma 4 26B-A4B through the Gemini API and AI Studio. Source: <a href="https://ai.google.dev/gemini-api/docs/changelog" rel="nofollow">🔗</a>

### Updated
- **GPT-5.6**: changed Sol, Terra, and Luna from limited preview to general availability and refreshed release dates to 2026-07-09. Source: <a href="https://openai.com/index/gpt-5-6/" rel="nofollow">🔗</a>
- **Header metadata**: bumped document version to 3.44 and refreshed the Last Updated timestamp to 2026-07-11 00:00 UTC.

## [2026-07-03] - Version 3.43 - Deep infrastructure and source consistency refresh

### Added
- **Vercel AI Gateway** (API Providers): added the managed model router with $5/month free credits, zero-markup paid credits, BYOK on paid tier, model fallbacks, observability, and Routing Rules beta. Sources: <a href="https://vercel.com/changelog/ai-gateway-routing-rules" rel="nofollow">🔗</a>, <a href="https://vercel.com/docs/ai-gateway/pricing" rel="nofollow">🔗</a>
- **Vercel Sandbox** (Cloud Automation): added official FUSE support for mounting S3, network, and custom filesystems inside agent/runtime sandboxes. Source: <a href="https://vercel.com/changelog/vercel-sandbox-now-supports-fuse-based-filesystems" rel="nofollow">🔗</a>
- **jina-embeddings-v5-omni-small** (Embedding Models): added Jina's multimodal embedding model for text, image, video, audio, and PDF search. Source: <a href="https://jina.ai/models/jina-embeddings-v5-omni-small/" rel="nofollow">🔗</a>

### Updated
- **Header metadata**: bumped document version to 3.43 and refreshed the Last Updated timestamp to 2026-07-03 21:56 UTC.
- **Cloudflare Browser Run** (Browser Automation): updated the developer-library row and free coding guide with the `/json` Quick Action for schema-shaped extraction using Workers AI or BYOK. Source: <a href="https://developers.cloudflare.com/browser-run/quick-actions/json-endpoint/" rel="nofollow">🔗</a>
- **Vercel eve** (Multi-Agent Platforms): updated the row for Agent Runs inspection through Vercel MCP tools and `vercel agent-runs` CLI commands. Source: <a href="https://vercel.com/changelog" rel="nofollow">🔗</a>
- **Mastra** (Multi-Agent Platforms): updated the row with file-based agents, skills, workspaces, and subagents from the official Mastra release. Source: <a href="https://mastra.ai/blog/introducing-file-based-agents" rel="nofollow">🔗</a>
- **MCP Ecosystem**: replaced the third-party registry reference with the official MCP Registry domain and added the Python, TypeScript, Go, and C# SDK beta support note for the 2026-07-28 spec release candidate. Sources: <a href="https://registry.modelcontextprotocol.io/" rel="nofollow">🔗</a>, <a href="https://blog.modelcontextprotocol.io/posts/sdk-betas-2026-07-28/" rel="nofollow">🔗</a>
- **Agent Skills & Registries**: added Vercel's official Agent Resources skills documentation. Source: <a href="https://vercel.com/docs/agent-resources/skills" rel="nofollow">🔗</a>
- **Multi-Agent & Parallel Execution Summary**: expanded the Multi-Agent Platforms category list to include OpenAI Agents SDK, Google ADK, ADK Go 2.0, Genkit Agents, AI SDK 7, Mastra, and Vercel eve.
- **Primary Sources**: added official sources for Vercel AI Gateway, Vercel Sandbox, Vercel eve Agent Runs, Vercel Agent Resources, Cloudflare Browser Run, DeepReinforce Ornith, Jina AI, Mastra, Google ADK/Genkit, and MCP Registry/SDK betas.
- **Open-Source Coding Models**: corrected the duplicate MiniMax M2 row to MiniMax M2.7.
- **Cursor Alternatives guide**: removed unofficial Reddit/social quote sourcing and replaced it with an official-source basis note.

### Removed / Deprecated
- Replaced the nonofficial Ornith source in the active changelog trail with DeepReinforce's official Hugging Face collection and model card.

---

## [2026-07-03] - Version 3.42 - Open-source models and agent frameworks refresh

### Added
- **Ornith-1.0** open-source coding model family (9B/31B/35B-MoE/397B-MoE, MIT license, built on Gemma 4 and Qwen 3.5, 82.4% SWE-bench Verified) to Free-Source Models, Open-Source Coding Models, SWE-bench Verified Leaderboard, and Comprehensive Benchmark Reference. Sources: <a href="https://huggingface.co/collections/deepreinforce-ai/ornith-10" rel="nofollow">🔗</a>, <a href="https://huggingface.co/deepreinforce-ai/Ornith-1.0-9B" rel="nofollow">🔗</a>
- **AI SDK 7** (Vercel, June 25, 2026): major TypeScript agent platform release with terminal UI, WorkflowAgent, sandbox support, Node 22 minimum, ESM imports required. Source: <a href="https://vercel.com/changelog/ai-sdk-7" rel="nofollow">🔗</a>
- **ADK Go 2.0** (Google, June 30, 2026): graph-based agent workflow engine with human-in-the-loop, dynamic orchestration, and unified node runtime. Source: <a href="https://developers.googleblog.com/announcing-adk-go-20/" rel="nofollow">🔗</a>
- **Genkit Agents** (Google, July 1, 2026): full-stack agent framework with Developer UI, chat() API, and TypeScript/Go support. Source: <a href="https://developers.googleblog.com/build-agentic-full-stack-apps-with-genkit/" rel="nofollow">🔗</a>
- **Mastra** 1.48.0 (Vercel, July 1, 2026): agent framework with file-based agents, subagents, interval handlers, schedule beats, and sandbox exports. Source: <a href="https://github.com/mastra-ai/mastra" rel="nofollow">🔗</a>
- **Copilot Vision GA** (GitHub, July 1, 2026): GitHub Copilot Vision is now generally available. Source: <a href="https://github.blog/changelog/label/copilot/" rel="nofollow">🔗</a>

### Updated
- **Header metadata**: bumped document version to 3.42 and refreshed the Last Updated timestamp to 2026-07-03 19:19 UTC.
- **SWE-bench Verified Leaderboard**: added Ornith-1.0-397B at rank #10 with 82.4% SWE-bench Verified.
- **Comprehensive Benchmark Reference**: added Ornith-1.0-397B to the Full Benchmark Table with 82.4% SWE-bench Verified.
- **Free-Source Models table**: added Ornith-1.0 (9B/31B/35B-MoE/397B-MoE, MIT license).
- **Coding Models > Open-Source Coding Models**: added Ornith-1.0 (DeepReinforce, MIT, 160-320 GB VRAM).
- **Multi-Agent Platforms**: added AI SDK 7, ADK Go 2.0, Genkit Agents, and Mastra.
- **IDE Add-ons > Universal (Cross-Platform)**: added Copilot Vision GA (July 1, 2026) to GitHub Copilot entry.
- **Primary Sources**: added DeepReinforce, Vercel AI SDK, Google ADK Go, Genkit, Mastra, and GitHub Copilot changelog sources.

### Removed / Deprecated
- None
---
---

---

## [2026-07-03] - Version 3.41 - Browser automation refresh

### Added
- **Browser Harness** (Browser Automation - Developer Libraries): added Browser Use's self-healing CDP harness for direct LLM control of Chrome. Source: <a href="https://github.com/browser-use/browser-harness" rel="nofollow">🔗</a>
- **Vercel agent-browser** (Browser Automation - Developer Libraries): added the Rust/Node browser automation CLI for AI agents, with compact snapshots, ref-based actions, Chrome and Lightpanda engines, and packaged agent skill. Source: <a href="https://agent-browser.dev/" rel="nofollow">🔗</a>

### Updated
- **Header metadata**: bumped document version to 3.41 and refreshed the Last Updated timestamp to 2026-07-03 16:32 UTC.
- **Browser-use** (Browser Automation): updated developer-library and browser-only rows for Browser Use CLI 3.0, Browser Harness integration, `browser-use skill`, Cloud v3 premium agent, current free prompt / pay-as-you-go pricing, scheduling, persistent memory, skills, and integrations. Sources: <a href="https://github.com/browser-use/browser-use/releases" rel="nofollow">🔗</a>, <a href="https://browser-use.com/pricing" rel="nofollow">🔗</a>, <a href="https://docs.browser-use.com/cloud/faq" rel="nofollow">🔗</a>
- **Multi-Agent & Parallel Execution Summary** (Automation): updated the Developer Libraries category list to include Browser Harness and Vercel agent-browser.
- **Primary Sources**: added Browser Use, Browser Harness, and Vercel agent-browser sources used in this pass.

### Removed / Deprecated
- None

---
## [2026-07-03] - Version 3.40 - Official July coding-agent refresh

### Added
- **GitHub Copilot enterprise agent session streaming** (IDE Add-ons): added public preview enterprise session streaming/API coverage for Copilot clients. Source: <a href="https://github.blog/changelog/2026-07-02-copilot-agent-session-streaming-is-now-in-public-preview/" rel="nofollow">🔗</a>

### Updated
- **Header metadata**: bumped document version to 3.40 and refreshed the Last Updated timestamp to 2026-07-03 16:06 UTC.
- **Codex CLI** (Autonomous Coding Agents): updated to v0.142.5 and noted the Responses WebSocket trace logging fix. Source: <a href="https://developers.openai.com/codex/changelog" rel="nofollow">🔗</a>
- **GitHub Copilot** (IDE Add-ons): updated Copilot rows with July 2 enterprise agent session streaming, AI credit pools, and `GITHUB_TOKEN` support for Copilot CLI in GitHub Actions. Sources: <a href="https://github.blog/changelog/2026-07-02-copilot-agent-session-streaming-is-now-in-public-preview/" rel="nofollow">🔗</a>, <a href="https://github.blog/changelog/2026-07-02-copilot-cli-no-longer-needs-a-personal-access-token-in-github-actions/" rel="nofollow">🔗</a>
- **GitHub Copilot model availability** (IDE Add-ons): noted Copilot-only deprecation of Gemini 2.5 Pro and Gemini 3 Flash on 2026-07-31. Source: <a href="https://github.blog/changelog/2026-07-02-upcoming-deprecation-of-gemini-2-5-pro-and-gemini-3-flash/" rel="nofollow">🔗</a>
- **Claude Opus 4.7 fast mode** (Speed & Latency): noted Anthropic's 2026-07-24 fast-mode removal guidance and Opus 4.8 migration path. Source: <a href="https://docs.anthropic.com/en/docs/about-claude/models/choosing-a-model" rel="nofollow">🔗</a>
- **Primary Sources**: added the GitHub Copilot changelog source used in this pass.

### Removed / Deprecated
- None

---

## [2026-07-02] - Version 3.39 - Official-source software and speech refresh

### Added
- **MiniMax Speech 2.8** (Speech & TTS): added official launch details for native sound tags, high-fidelity cloning, and studio-grade multilingual TTS. Source: <a href="https://www.minimax.io/news/minimax-speech-28" rel="nofollow">🔗</a>
- **Claude Science** (Cloud Automation): added Anthropic's scientist workbench with auditable artifacts and compute/credit program details. Source: <a href="https://www.anthropic.com/news/claude-science-ai-workbench" rel="nofollow">🔗</a>
- **OpenAI Workspace Agents** (Cloud Automation): added ChatGPT workspace agents for Business, Enterprise, Edu, and Teachers plans. Source: <a href="https://openai.com/index/introducing-workspace-agents-in-chatgpt/" rel="nofollow">🔗</a>
- **Amazon Bedrock AgentCore** (Cloud Automation): added AWS agent runtime, gateway, memory, browser, code interpreter, identity, and observability platform. Source: <a href="https://aws.amazon.com/bedrock/agentcore/" rel="nofollow">🔗</a>

### Updated
- **Header metadata**: bumped document version to 3.39 and refreshed the Last Updated timestamp to 2026-07-02 23:00 UTC.
- **Kiro** (Agentic IDEs): updated to IDE 1.0.52 with custom agents, permissions, agent focus mode, natural-language hooks, dockable chat tabs, and paused 1.0.x auto-updates. Source: <a href="https://kiro.dev/changelog/ide/" rel="nofollow">🔗</a>
- **Cursor** (VS Code Forks): updated 2026-06-30 changelog note for Team MCPs and organization groups in team marketplaces. Source: <a href="https://cursor.com/changelog" rel="nofollow">🔗</a>
- **Windsurf** (VS Code Forks / Cursor Alternatives): corrected current plan structure to Free, Pro $20/mo, Teams $40/user/mo, and Max $200/mo. Source: <a href="https://windsurf.com/pricing" rel="nofollow">🔗</a>
- **Codex CLI** (Autonomous Coding Agents): refreshed official CLI description and v0.142.0 changelog details. Source: <a href="https://developers.openai.com/codex/changelog" rel="nofollow">🔗</a>
- **Cartesia Sonic-3.5 and Ink-2** (Speech & TTS): refreshed from official Cartesia launch and TTS docs. Sources: <a href="https://www.cartesia.ai/launch" rel="nofollow">🔗</a>, <a href="https://docs.cartesia.ai/build-with-cartesia/tts-models/latest" rel="nofollow">🔗</a>
- **Gemini 3.1 Flash-Lite Image** (Image Generation): corrected the row to the current official model-card naming and link. Source: <a href="https://deepmind.google/models/model-cards/" rel="nofollow">🔗</a>
- **Primary Sources**: added official sources used in this pass for OpenAI, Anthropic, Google, Kiro, Cursor, Windsurf, MiniMax, Cartesia, and AWS.

### Removed / Deprecated
- Removed the unofficial Seed 2.1 Pro note because the README update rules require official sources for model entries.
- Removed duplicate Lightpanda Agent and duplicate enterprise agent platform rows from the automation tables.

---

## [2026-07-02] - Version 3.38 - Claude Sonnet 5 and Fable 5 redeployment

### Added
- **Claude Sonnet 5** launched 2026-06-30 00:00 UTC with 1M context, 128K output, $2.00 / $10.00 introductory pricing through 2026-08-31 00:00 UTC, and 92.4% SWE-bench Verified
- **Claude Fable 5 and Mythos 5** access restored 2026-07-01 00:00 UTC after export controls were lifted. Fable 5 globally available while Mythos 5 remains restricted to Project Glasswing partners
- **GPT-5.6 Sol/Terra/Luna** family: limited preview announced. Sol $5/$30, Terra $2.50/$15, Luna $1/$6 per 1M tokens
- **Gemini Omni Flash**: any-to-any video generation at $0.10/s with conversational editing
- **Nano Banana 2 Lite**: fastest Gemini image model at 4s generation with pricing at $0.034/1K images
- **MiniMax M2** (230B/10B active MoE, 1M context, Apache 2.0) and **M2.1** (229B/10B active MoE, 1M context, Apache 2.0). API at $0.30/$1.20 per 1M tokens
- **Kimi K2.7 Code** in GitHub Copilot: first open-weight model in Copilot model picker (July 1, 2026)

### Updated
- **Highlights section**: Added Claude Sonnet 5, Fable 5/Mythos 5, GPT-5.6 pricing, and MiniMax M2/M2.1 information
- **Frontier Models table**: Added Claude Sonnet 5, Claude Fable 5, Claude Mythos 5, GPT-5.6 Sol/Terra/Luna, MiniMax M2.1, Zhipu GLM-5.2
- **Model Specifications**: Updated with Claude Sonnet 5 output token limits and pricing. Added GPT-5.6 Sol/Terra/Luna pricing. Corrected MiniMax M2/M2.1 parameter counts to 230B/10B active and 229B/10B active
- **SWE-bench Verified Leaderboard**: Updated rankings with Claude Sonnet 5 at 92.4%
- **Commercial Coding Models**: Added Claude Sonnet 5, GPT-5.6 family, MiniMax M2/M2.1, Kimi K2.7 Code, Qoder 1.0, Junie CLI. Updated Fable 5 access information
- **Free-Source Models table**: Added MiniMax M2 and M2.1 with corrected specs
- **IDE Add-ons table**: Added Kimi K2.7 Code GitHub Copilot integration
- **Comparison Tables**: Updated Sort by Latest Update with all new releases and corrected MiniMax M2/M2.1 specs

### Removed / Deprecated
- None

---

