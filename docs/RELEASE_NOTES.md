# Release v3.67

Release v3.67

## Latest Changelog Entry

### [2026-12-03] - Version 3.67 - Second freshness audit and model catalog expansion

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

## Files in Release

- docs/readme.md
- docs/readme.pdf

---
*Generated on 2026-12-03T08:21:39.896Z*
