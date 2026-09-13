# Release v3.61

Release v3.61: [2026-09-13] - Version 3.61 - Full 94-section refresh: GPT-6 Astra, DeepSeek-V4.1-Flash, Sakana Fugu, GLM-5.3 weights, Agents API

## Latest Changelog Entry

### [2026-09-13] - Version 3.61 - Full 94-section refresh: GPT-6 Astra, DeepSeek-V4.1-Flash, Sakana Fugu, GLM-5.3 weights, Agents API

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

---

## Files in Release

- docs/readme.md
- docs/readme.pdf

---
*Prepared 2026-09-13 16:30 UTC*
