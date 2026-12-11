# Koala MCP Skills

Koala MCP Skills is an open-source Agent Skills pack for Koala AI MCP. Use its 26 skills in Claude Code, Codex, Antigravity, or OpenCode to diagnose content decay with Google Search Console, find internal-link opportunities, and recover existing KoalaWriter jobs.

This community project is independent of Koala AI. The included catalogue covers 62 tool definitions reviewed on October 1, 2026. Check live tools and account permissions before acting.

[Install by client](#install-by-client) · [Try the offline demo](#try-the-offline-demo) · [Browse all 26 skills](docs/SKILLS.md) · [Tool catalogue](docs/TOOLS.md) · [Releases](https://github.com/savethepolarbears/koala-mcp-skills/releases)

## Install by client

To preview the available skills from any directory with Node.js and npm installed:

```bash
npx skills add savethepolarbears/koala-mcp-skills --list
```

Start with one skill in an OpenCode project, for example:

```bash
npx skills add savethepolarbears/koala-mcp-skills --agent opencode --skill koala-content-decay --copy
```

For a global install with the repository's Python installer, clone the repo or extract a release and run the installer from that directory. Run without `--apply` to preview, then repeat with `--apply` to install. Use one installation method per host.

| Client | Global skills installer | Plugin and MCP setup |
|---|---|---|
| Claude Code | `python3 scripts/install.py --agent claude-code` | [Claude Code plugin](docs/INSTALL.md#claude-code-plugin-path) |
| Codex | `python3 scripts/install.py --agent codex` | [Codex marketplace](docs/INSTALL.md#codex--portable-plugin-path) |
| Antigravity | `python3 scripts/install.py --agent antigravity` | [Antigravity setup](docs/INSTALL.md#google-antigravity--gemini-cli) |
| OpenCode | `python3 scripts/install.py --agent opencode` | [OpenCode setup](docs/INSTALL.md#opencode) |

The Python installer defaults to eight starter skills. Add `--profile all` for all 26. If it reports a foreign skill directory, verify the existing copy's owner and use the [conflict recovery instructions](docs/INSTALL.md#resolve-an-install-conflict).

In Claude Code 2.1.275 or later, you can install the GitHub-hosted plugin from a Claude session:

```text
/plugin install koala-mcp-skills --marketplace savethepolarbears/koala-mcp-skills
```

Reuse an existing Koala MCP connection, or follow the [client connection guide](docs/INSTALL.md#connect-the-actual-mcp-server). Skill installation and Koala authorization are separate. Start with only the read permissions you need.

## Try the offline demo

From the cloned or extracted repository root, run:

```bash
python3 scripts/koala.py demo
python3 scripts/check.py
```

The demo uses synthetic data to show a budgeted read loop, receipts, a period comparison, and duplicate prevention. It requires Python 3.10+ and makes zero network calls and spends zero Koala credits or Writer words.

## Example prompts

**[Diagnose content decay in Google Search Console](skills/koala-content-decay/SKILL.md)**

> Use koala-content-decay for the brand I select. Compare two complete 28-day GSC periods, inspect the five largest meaningful declines, and propose refresh briefs. Read-only, at most 10 platform credits, no Writer words. Separate measured losses from hypotheses about why they happened.

**[Find topics without creating duplicates](skills/koala-opportunity-research/SKILL.md)**

> Use koala-opportunity-research for example.com in the UK, English. Find five worthwhile topics, check existing coverage and scheduled work, and classify each as refresh, new candidate, investigate or skip. Maximum 8 platform credits. Do not generate or schedule anything.

**[Find internal-link opportunities](skills/koala-internal-links/SKILL.md)**

> Use koala-internal-links to find pages that could link to the guide I select. Explain each link's relevance, suggest anchor text, and return recommendations without editing the site.

**[Recover an existing KoalaWriter job](skills/koala-queue-operations/SKILL.md)**

> Use koala-queue-operations to recover my existing article job. Reuse its article ID, or identify it from recent articles. Do not create a replacement. Return its observed state and the next safe action.

`example.com` is an illustrative domain. Supply your own site and resolve the correct brand before live research.

## What is in the pack?

| Job family | Skills |
|---|---|
| Start safely | Core/router, connection, budgets, brand audit, beta-schema review |
| Choose the work | Opportunities, content plans, decay diagnosis, competitor analysis, seasonal demand, prospect audits |
| Produce and recover | Article production, page refresh, editorial QA, queue recovery, approved calendar operations |
| Improve discovery | On-page audits, internal links, Google AI Overview visibility, link prospecting, indexing |
| Expand formats | Affiliate product research, video-to-article, image briefs and approved generation |
| Close the loop | Measured performance review, bounded multi-brand operations |

Each skill has a narrow trigger, concrete inputs, decision branches, stop conditions, a report schema, a declarative workflow contract, relevant tool notes and a synthetic pressure example. Full references load only when needed. All tools map to at least one non-core workflow; this is not a list of 62 one-tool wrappers.

## What “deterministic” means here

The optional helper deterministically checks known input contracts, fractional credit estimates, Writer reservations, explicit brand scope, exact-plan approval hashes, bounded action lists and local state transitions. SQLite transactions coordinate reservations across workers that use the **same ledger**. It blocks a repeated stable write operation key and preserves uncertain outcomes for reconciliation.

The model’s reasoning, search data, text generation and keyword intent judgments are **not deterministic**. The helper does not call MCP, authenticate approval identities, enforce Koala billing, validate the truth of supplied receipts, or intercept calls made outside it. Host permissions remain the real access boundary. See [the local guard guide](docs/LOCAL-GUARD.md).

```text
scope → inspect → propose → approve effects → reserve → native MCP call
                                                ↓
                                  record → read back → decide
                                     ↘ uncertain: reconcile, never blindly retry
```

## The publishing trap this pack handles

A KoalaWriter creation request can automatically upload or publish when its brand or project has an integration. “Write a draft” in article instructions is not a publishing switch. Presets can replace defaults, and scheduled tasks inherit settings that are live when they run.

These skills check the effective settings, explain the effects and require explicit authorization. Unknown delivery behavior stops generation. The conservative local helper refuses attached creation in `draft` mode; it requires `connected-write` plus fresh, argument-bound integration evidence. For strict no-upload work, use verified standalone creation without a brand/project or keep the brief local.

## Repository map

```text
skills/                   26 self-contained Agent Skills
  koala-core/scripts/     Optional standard-library policy and receipt helper
  koala-core/references/  62-tool catalogue and individual reference cards
catalog/                  Machine-readable skill/tool index
examples/                 Synthetic plans and normalized evidence formats
benchmarks/               52 host-agent scenarios, explicitly not yet run
scripts/                  Installer, checks, deterministic evaluation, ZIP builder
docs/                    Contracts, safety, source research and verification
.claude-plugin/           Claude compatibility manifest and local marketplace
.codex-plugin/            Codex compatibility manifest
.agents/                  Local Codex marketplace and Antigravity/Gemini mcp_config.json
.cursor/                  Cursor IDE MCP configuration
plugin.json, mcp.json      Portable Agent Plugins package
```

## Testing and contributing

```bash
python3 -m unittest discover -s tests -v
python3 scripts/validate_repo.py
python3 scripts/evaluate.py
```

Read [CONTRIBUTING.md](CONTRIBUTING.md) before adding a tool or changing effects. The [verification report](docs/evidence/verification.md) separates observed local tests from unperformed live-client, OAuth and LLM tests. No “production-proven” or model-quality score is inferred from static validation.

Plugin loading and authenticated Koala execution still need a local canary in your actual host. A [read-only smoke-test checklist](docs/LIVE-SMOKE-TEST.md) is included. [Research and precedents](docs/RESEARCH.md) explain the public repositories and official formats examined.

MIT licensed. No private accounts, portfolio domains or credentials are bundled.
