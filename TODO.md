# AI Models Matrix — TODO

## Pre-Launch Checklist for a Public Reddit Post (2026-09-08 review)

Reviewed the public repo the way a cold Reddit reader lands on it. Of the seven
ReadyPixels public repos, this is the one closest to ready to post: awesome-lists
travel well on Reddit, it costs a reader nothing to check, and the repo already has
CONTRIBUTING, CODE_OF_CONDUCT, SECURITY and a real changelog history through v3.50,
last updated 2026-09-02. Star count is not the blocker. These are.

- [x] **LAUNCH-001 (blocker)**: The license shows on GitHub as "NOASSERTION", which means
      GitHub could not match `LICENSE` to a known license. For a reference list this is the
      single biggest trust problem: people want to know whether they can copy, fork and reuse
      the data. Pick a standard license and let GitHub detect it. CC0-1.0 or CC-BY-4.0 fit a
      data/list project better than MIT. Once detected, the sidebar shows the license name
      instead of "NOASSERTION".
      **Done 2026-09-10**: relicensed to **CC BY 4.0**. `LICENSE` now holds the verbatim
      Creative Commons Attribution 4.0 International text taken from GitHub's own
      `choosealicense.com` corpus, which is what `licensee` matches against, so detection
      should resolve to `CC-BY-4.0` on the next push. The old file was CC BY-NC 4.0 with a
      non-standard header line, which is why detection failed. Badges, the At a Glance block
      and the License section in `docs/readme.md` were updated to match.
- [x] **LAUNCH-002**: No `README.md` at the repo root. The README lives at `docs/readme.md`
      (lowercase), which GitHub renders on the repo page, so it looks fine in a browser but
      `raw.githubusercontent.com/ReadyPixels/AI_Models_Matrix/HEAD/README.md` returns 404 and a
      clone shows no README at the top level. Add a root `README.md`.
      **Done 2026-09-10**: added a root `README.md` landing page. It does not duplicate model
      data (the single-file rule in CLAUDE.md still holds); it carries the pitch, the preview
      image, the last-verified date, cadence and sourcing, the corrections path, and a section
      index that links into `docs/readme.md`.
- [x] **LAUNCH-003**: Nothing in the README shows the list. A comparison table this large is
      hard to judge from prose, and a Reddit post with no image gets scrolled past. Put one
      screenshot of the main comparison table at the top of the README (`assets/` already
      exists) and reuse it in the post.
      **Done 2026-09-10**: `assets/preview.png` (3200x2734, 2x DPI) shows Top Models by
      Category plus a 14-row excerpt of the Frontier Models table on a dark GitHub-style
      background, with the last-verified stamp in the header. It renders from the live tables
      in `docs/readme.md` via `automation/scripts/generate-preview.js` (Puppeteer), so it can
      be regenerated after any data refresh with
      `node automation/scripts/generate-preview.js`. Use this same PNG as the Reddit post image.
- [x] **LAUNCH-004**: State the update cadence and the sourcing method near the top. The
      value of this list over a blog post is that it is current and sourced from official
      pages. Say so plainly: how often it updates, where the numbers come from, and how
      someone submits a correction. That is what earns the stars and the return visits.
      **Done 2026-09-10**: "How it's kept current" section in the root README covers cadence
      (full refresh every one to two weeks, same-week entries for major launches), the
      sourcing priority order, what is deliberately excluded (unreleased models, unpublished
      benchmarks, unofficial names), and the per-row verified dates. A "Found something
      wrong?" section gives the issue and PR paths and states that a claim without a primary
      source link cannot be merged.
- [x] **LAUNCH-005**: Add a dated "last verified" line to the README header. Pricing and
      benchmark lists rot fast, and readers have been burned by stale comparison tables. A
      visible date, matching the latest data timestamp already tracked in the content, does
      more for credibility than any claim about accuracy.
      **Done 2026-09-10**: a "Last Verified" badge and a dedicated "Last verified" block at
      the top of the root README, both reading 2026-09-02 22:30 UTC, the same timestamp as
      the Last Updated field in `docs/readme.md`. Deliberately not bumped to today: no data
      was re-verified in this pass, and the whole point of the line is that it stays honest.
- [ ] **LAUNCH-006**: Decide the posting target before writing the post. r/LocalLLaMA and
      r/coolgithubprojects fit a sourced comparison list. Check each subreddit's rules on
      self-promotion first, and remember the standing exclusions in the
      reddit-browser-automation skill.
      **Decision 2026-09-10 (rule check still outstanding)**: post to
      **r/coolgithubprojects first**. It is explicitly for sharing your own repos, the
      whiteboard-animator precedent from 2026-09-08 is a direct comparison, and a preview
      image plus a one-line pitch is the native format there. Hold r/LocalLLaMA as a second
      post a week later, and pitch it on the open-source angle (the Free-Source Models table,
      hardware requirements by tier, and the Ollama self-hosting guide) rather than as a
      general "I made a list" post, which reads as self-promo there. r/ChatGPTCoding and
      r/AI_Agents are the fallbacks if either lands flat.
      **Blocked**: reddit.com refuses the requests from this environment (both
      `/about/rules.json` endpoints return non-JSON), and the `reddit-browser-automation`
      skill is not installed under `~/.claude/skills/`, so its standing exclusions could not
      be read. Both subreddits' current self-promotion rules and the exclusion list need a
      manual check before anything gets posted.

## Draft post (r/coolgithubprojects)

Title: `[Markdown] AI Models Matrix — 140+ models compared on price, context and benchmarks, every number sourced`

Body: one paragraph on what it is, the preview image, the last-verified date, and the line
that corrections get merged if they come with an official source link. Link to the repo root,
not to `docs/readme.md`.

## Notes

Posting a repo with few stars is fine. The whiteboard-animator project posted to
r/coolgithubprojects on 2026-09-08 had zero stars and did fine, because a stranger
could see the result immediately (the post led with a GIF of it working) and run it
in about five minutes. That is the bar to clear, not a star count.
