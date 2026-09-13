# Contributing to AI Models Matrix

Thanks for wanting to help. This file explains how to suggest a change, how to file a correction, and what a row needs before it can be merged.

> **Where the content lives:** everything goes in `docs/readme.md`. Don't add tables or entries to this file or to the root README.

## Two ways to contribute

### Suggest a new model or tool

1. Open an issue with the **New Model / Tool Request** template.
2. Fill in the required fields:
   - **Name**: the official product name, spelled the way the developer spells it
   - **Developer**: the company or org behind it
   - **Official source URL**: the docs, announcement, or pricing page
   - **Pricing**: USD per 1M tokens for APIs, or the monthly plan price
   - **Key features**: what it does and what it's for
3. Only suggest something you can back with an official or primary source. If the only evidence is a blog post or a leaderboard aggregator, it isn't ready yet.

### Send a pull request

1. Fork the repo and branch from `main`.
2. Add or edit the row in `docs/readme.md`, matching the table it goes in.
3. Every fact you add needs a link to an official source.
4. Keep rows short. One line per item, no marketing copy.
5. Give the PR a title that says what changed, for example `Add GLM-5.3-Flash to Free-Source Models`.

## Fixing something that's wrong

Corrections are the most useful thing you can send. Either open an issue with the **Error Report** template or send a PR straight away. In both cases include:

- which row is wrong
- what it should say
- a link to the official page that proves it
- the date you checked

Pricing fixes must link to the vendor's pricing page. Benchmark fixes must name the benchmark version and where the score was published.

## What a row needs

| Field | What goes there | Example |
|-------|-----------------|---------|
| Name | Official product name, in bold | **Claude Opus 5** |
| Developer | Company or org | Anthropic |
| Pricing | `$X.XX / $X.XX` per 1M tokens (input / output), or `🆓 Free` | $5.00 / $25.00 |
| Dates | `YYYY-MM-DD HH:MM UTC` | 2026-07-24 00:00 UTC |
| Link | Emoji-only anchor with `rel="nofollow"` | `<a href="https://..." rel="nofollow">🔗</a>` |
| Benchmarks | Verified score, `~` for estimates, `—` when nothing is published | 96.0% |

A ⭐ goes next to any date within the last 30 days. Once an entry is older than that, the star comes off.

## Rules that get PRs rejected

- **One section per entry.** A model or tool appears in exactly one primary section (Frontier, Free-Source, Coding, IDEs, CLI Tools, and so on). If it fits two, pick the one that matches its main purpose. Comparison and summary tables at the bottom of the document are the exception, since they're built from the primary sections.
- **Never put an IDE extension in the IDEs section**, or the other way round.
- **No announced-but-unreleased models.** It has to be something a person can use today.
- **No guessed numbers.** Missing data stays as `—`.
- **No archived or abandoned projects.** If the repo is read-only, it doesn't go in (or it gets flagged ⚠️ and eventually removed).
- **No unofficial names.** Use the name the vendor uses.
- **No changelog content in `docs/readme.md`.** Dated history goes in `docs/CHANGELOG.md`.
- **No secrets, API keys, or personal data** anywhere in the repo.

## Sources, in the order we trust them

1. Official company websites
2. Official API and developer docs
3. Official GitHub repositories
4. Company press releases
5. Hugging Face model cards from the official org
6. Papers written by the model's creators
7. Major tech press, as a last resort, and labelled as such

## Style notes

- Bold the model or tool name in the first cell.
- Use hyphens or commas in prose, not em dashes.
- Separate features with commas or semicolons inside a cell, not bullet points.
- Keep the emoji set consistent with what's already in the doc (🔗 for links, 🆓 for free, ⭐ for recent, ⚠️ for restricted or deprecated).
- Don't add badges or CI status images to the readme.

## Code of conduct

Be decent to people. Spam, off-topic self-promotion, and hostile comments get closed. The full text is in `CODE_OF_CONDUCT.md`.

## Questions

Open a <a href="https://github.com/ReadyPixels/AI_Models_Matrix/discussions" rel="nofollow">Discussion</a> or file an issue.
