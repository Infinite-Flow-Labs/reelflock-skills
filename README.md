# ReelFlock Open Skills: TikTok Shop Video Agent Skills & MCP Workflows

[![skills.sh](https://skills.sh/b/Infinite-Flow-Labs/reelflock-skills?style=for-the-badge)](https://skills.sh/Infinite-Flow-Labs/reelflock-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

**ReelFlock Open Skills** (`Infinite-Flow-Labs/reelflock-skills`) is an MIT-licensed collection of five TikTok Shop agent skills by Infinite Flow Labs for sellers, creators, agencies, and AI builders. Compatible with **Claude Code**, **Cursor**, **OpenAI Codex**, **Windsurf**, and **`skills.sh`**, every skill works without a ReelFlock account, API key, or MCP connection and optionally connects to the **ReelFlock TikTok Shop MCP server** for live data and video production.

Each skill covers a focused ecommerce workflow—**TikTok video breakdown**, **TikTok viral video remix**, **TikTok Shop video element replacement**, **TikTok Shop profit margin calculator & break-even ROAS math**, and **TikTok Shop video templates**—using pure Markdown methodologies offline and optional **Public MCP** or **Workspace OAuth MCP** integrations when you want live templates, preview excerpts, credit quotes, or end-to-end rendering.

---

## Quick Install

Install all five TikTok Shop agent skills interactively with `skills.sh`:

```bash
npx skills add Infinite-Flow-Labs/reelflock-skills
```

Install a single skill:

```bash
npx skills add Infinite-Flow-Labs/reelflock-skills --skill tiktok-viral-breakdown
npx skills add Infinite-Flow-Labs/reelflock-skills --skill tiktok-viral-remix
npx skills add Infinite-Flow-Labs/reelflock-skills --skill tiktok-element-replace
npx skills add Infinite-Flow-Labs/reelflock-skills --skill tiktok-shop-profit-margin
npx skills add Infinite-Flow-Labs/reelflock-skills --skill tiktok-shop-video-templates
```

Install as a Claude Code plugin marketplace (Claude Code 2.1.275+):

```text
/plugin install reelflock-skills --marketplace Infinite-Flow-Labs/reelflock-skills
```

Print the skill prompt without installing (or append `--agent claude-code` to run directly in a supported agent):

```bash
npx skills use Infinite-Flow-Labs/reelflock-skills@tiktok-shop-profit-margin
```

---

## Which Skill Should I Use?

| Your Task or Question | Recommended Skill | Offline Output (No MCP Required) | Optional MCP Enhancement |
| --- | --- | --- | --- |
| "Break down a viral TikTok Shop ad and rewrite two original 0-3s hooks for my SKU." | [`tiktok-viral-breakdown`](skills/tiktok-viral-breakdown/SKILL.md) | Four-track teardown (Visual, On-Screen Text, Audio, Beats), hook/proof diagnosis, and 2 anti-copy hook rewrites | Pull public template/cache excerpts via `reelflock_tiktok_video_preview`, or parse references / extract scripts via Workspace OAuth MCP |
| "Remix a winning TikTok video structure into a new video for my own product." | [`tiktok-viral-remix`](skills/tiktok-viral-remix/SKILL.md) | Complete shot-by-shot structural remix brief, asset swap map, 2 hook variants, and US AI disclosure check | Preview reference excerpts via Public MCP, then run per-plan approved `reelflock_prepare_references_parse` and `reelflock_prepare_remix_create` |
| "Can I replace the background or product element in my TikTok Shop clip without tripping US policy risks?" | [`tiktok-element-replace`](skills/tiktok-element-replace/SKILL.md) | US TikTok Shop originality risk check, 1-shoot 4-demo plan, 4-point pre-publish QA reject checklist, and US AI disclosure plan | Upload the video and replacement images if needed, verify their asset IDs, then pass `source_asset_id` and `replacements` to `reelflock_prepare_elements_create`, approve, and track via `reelflock_elements_get` |
| "Calculate my TikTok Shop net profit, margin, break-even ROAS, break-even CPA, and video budget coverage." | [`tiktok-shop-profit-margin`](skills/tiktok-shop-profit-margin/SKILL.md) | Per-order estimates using seller-provided costs and fees across 12 currencies and 3 `ad_spend_mode` options, 2 promo/affiliate shocks, and same-currency budget math | Deterministic server math plus estimated video plan comparison (`recommended_sku`, `orders_to_cover_plan`) via `reelflock_tiktok_shop_profit_and_video_cost` |
| "Find TikTok Shop video storyboard templates matched to my SKU's selling point." | [`tiktok-shop-video-templates`](skills/tiktok-shop-video-templates/SKILL.md) | Selling-point framework match from 7 structured ecommerce formats, customizable Hook-Product-CTA storyboard, and 3-cut creative exploration schedule | Search live approved public templates and inspect full storyboards via `reelflock_templates_search`, or transition into Workspace OAuth MCP |

---

## Included Skills & Capabilities

| Skill | What It Solves | Offline (No MCP) | Public MCP Enhancement | Workspace OAuth MCP |
| --- | --- | --- | --- | --- |
| [`tiktok-viral-breakdown`](skills/tiktok-viral-breakdown/SKILL.md) | Four-track (Visual, On-Screen Text, Audio, Beats) breakdown of viral TikTok ads + original hook rewrites | Complete four-track rubric, 5 hook formulas, and 2 anti-copy rewrites from pasted notes or transcripts | Live template/cache lookup and short-video transcript excerpts via `reelflock_tiktok_video_preview` | Optional reference parsing (`reelflock_prepare_references_parse`) and script extraction (`reelflock_prepare_scripts_extractions_create`) with per-plan approval |
| [`tiktok-viral-remix`](skills/tiktok-viral-remix/SKILL.md) | Adapt a winning TikTok video structure into an original remix brief and generated video for your own SKU | Complete structural adaptation plan, shot-by-shot swap spec, and US compliance/AI disclosure check | Preview reference video excerpts + search comparable templates (`reelflock_tiktok_video_preview`, `reelflock_templates_search`) | End-to-end remix production: separate `prepare -> approve -> confirm` gates for `reelflock_prepare_references_parse` and `reelflock_prepare_remix_create`, then poll `reelflock_matrix_get` / `reelflock_tasks_get` |
| [`tiktok-element-replace`](skills/tiktok-element-replace/SKILL.md) | Plan TikTok Shop video product, person, or wall-only background edits with US policy gates, 4-point QA, and AI disclosure guidance | One-shoot 4-demo plan, US TikTok Shop policy risk checks, 4-point reject checklist, and AI disclosure options | Comparable template ideas + prefilled workspace links (`reelflock_templates_search`, `reelflock_workspace_link`) | End-to-end element replacement from verified `source_asset_id`: upload assets (`reelflock_uploads_images_browser` / `reelflock_uploads_videos_browser`) -> `reelflock_prepare_elements_create` -> explicit approval & `reelflock_plan_confirm` -> `reelflock_elements_get` |
| [`tiktok-shop-profit-margin`](skills/tiktok-shop-profit-margin/SKILL.md) | Order unit economics, break-even ROAS, break-even CPA, sensitivity checks, and monthly video budget coverage | Per-order estimates using seller-provided costs and fees across 12 currencies and 3 ad-spend modes + 2 risk scenarios + offline budget math | Deterministic server math + estimated plan tier comparison (`orders_to_cover_plan` for fitting USD tiers) via `reelflock_tiktok_shop_profit_and_video_cost` | Optional delegated allowance check (`reelflock_context`) or authorized balance check (`reelflock_billing_balance_get`) |
| [`tiktok-shop-video-templates`](skills/tiktok-shop-video-templates/SKILL.md) | Match your SKU's selling point to structured TikTok Shop storyboard frameworks and a 3-cut creative exploration schedule | 7 structured ecommerce video frameworks, selling-point selection matrix, pacing guide, and 3-cut exploration schedule | Live public template search & full storyboard lookup via `reelflock_templates_search` | Transition a chosen storyboard into `reelflock_prepare_remix_create` (with authorized TikTok URL) or `reelflock_prepare_videos_create` after per-plan approval |

---

## Three Operating Modes

### 1. Offline / No-MCP Mode (Works Without ReelFlock Account or MCP)

Once installed, run any skill without a ReelFlock account, API key, or MCP connection. Each skill folder ships its own pure Markdown workflow and dedicated reference inside `SKILL.md` and `references/`. Your AI client may still require sign-in or internet access unless configured for fully local inference.

### 2. Public MCP Mode (No Login Required)

Connect your MCP client to ReelFlock's stateless, read-only Public MCP endpoint for live templates, video preview excerpts, and order/video-credit estimates:

- **Endpoint:** `https://reelflock.com/api/v1/public/mcp` (Streamable HTTP POST, no credentials)
- **Setup guide (Claude Code, Cursor, Codex):** [reelflock.com/en/mcp/](https://reelflock.com/en/mcp/?utm_source=github-skills&utm_medium=open-skill&utm_campaign=reelflock-skills-readme&from_tool=skill-repo-readme&cta_pos=inline)

Exposed public read-only tools:

- `reelflock_templates_search` — search approved public TikTok Shop templates and inspect full storyboards by `template_id`.
- `reelflock_tiktok_shop_profit_and_video_cost` — calculate order profit, break-even ROAS/CPA, and estimated monthly video credits/tiers (`recommended_sku`, `tier_comparison[].monthly_usd`, `usd_per_planned_video`, `orders_to_cover_plan`, plus `pricing_source` and `pricing_verified_note` for single-segment, no-reference estimates—not a live settlement invoice).
- `reelflock_tiktok_video_preview` — fetch public template metadata, cached four-track excerpts (up to 3 beats), or short-video transcript excerpts (up to 1,500 characters). Cache hits do not consume the UTC daily transcription quota (request rate limiting still applies). Cache misses deduct from the UTC daily quota (3 per IP and 200 service-wide) before forwarding the public URL to a third-party transcription provider—failed fetches or videos over 120 seconds may still consume quota, while previously cached long videos may still hit.
- `reelflock_workspace_link` — build prefilled ReelFlock workspace URLs without executing any account action.

### 3. Workspace OAuth MCP Mode (End-to-End Video Production)

When you are ready to generate viral remixes, run video element replacement, or upload local reference assets from your agent, connect ReelFlock's OAuth 2.1 Workspace MCP endpoint:

- **Endpoint:** `https://reelflock.com/api/v1/external/mcp`
- **Setup guide & least-privilege OAuth scopes:** [reelflock.com/en/mcp/](https://reelflock.com/en/mcp/?utm_source=github-skills&utm_medium=open-skill&utm_campaign=reelflock-skills-readme&from_tool=skill-repo-readme&cta_pos=inline) (Request only the scopes you need; omitting `scope` during OAuth requests all external capabilities by default, so uncheck unused permissions on the consent page.)

All paid workspace operations follow a strict per-plan safety lifecycle:

1. **Discover Tools, Allowance, and Workspace Objects:** Discover authorized tools and live schemas through your MCP host first. Call `reelflock_context({})` to inspect your autonomy level (`L0` / `L1`), delegated credit limit period, remaining allowance, timezone, and reset time (call `reelflock_billing_balance_get` if authorized to check actual workspace credit balance). Discover workspace IDs via `reelflock_products_list`, `reelflock_assets_list`, `reelflock_models_videos_list`, and `reelflock_accounts_list`.
2. **Prepare & Quote (No Charge):** Prepare each independent paid operation (such as reference parsing vs. video generation) with its own stable `requestKey` (`reelflock_prepare_references_parse`, `reelflock_prepare_remix_create`, `reelflock_prepare_elements_create`, `reelflock_prepare_videos_create`, `reelflock_prepare_images_create`, `reelflock_prepare_scripts_extractions_create`).
3. **Stop & Wait for Explicit Per-Plan Approval:** After every `prepare` or `revise`, display the purpose, key inputs, quantity, plan `id`, `revision`, `estimatedCredits`, and any returned `summary`, then **stop and wait for the user's explicit approval of that exact `id` and `revision`** before calling `reelflock_plan_confirm`—even under L1 autonomy with sufficient allowance or if the user earlier asked to run immediately. Any input edit requires `reelflock_plan_revise` and fresh approval; rejection or silence means do not execute.
4. **Confirm & Handle Web Approval Safely:** Call `reelflock_plan_confirm` (`id`, `revision`, optional `maxCredits`). Note that `CONFIRMATION_REQUIRED` errors do not include the approval link—deliver the `confirmationUrl` saved from `prepare` or fetched via `reelflock_plan_get({id})`, wait for the user to approve on the web, and verify `submitted` plus `result.resource.id` via `reelflock_plan_get({id})` before polling. Never bypass `QUOTE_OVER_BUDGET`. On timeout, branch by whether you already have a `plan id`: (a) **if you already have a `plan id`**, call `reelflock_plan_get({id})` first to check status (`confirm` has no `requestKey` and resumes only on the originally approved `id` and `revision`); (b) **if the initial `prepare` timed out before returning a `plan id`**, replay `prepare` idempotently using only the original `requestKey` and identical input to retrieve the original plan—never mint a new `requestKey` or guess an ID.
5. **Monitor Status:** Poll the returned resource ID via `reelflock_references_get`, `reelflock_matrix_get`, `reelflock_tasks_get`, `reelflock_elements_get`, `reelflock_videos_get`, or `reelflock_scripts_extractions_get`. Share clickable ReelFlock links when present (`detailUrl`, `remixResultUrl`, `reviewUrl`), and never fabricate a link when `detailUrl` is `null` (such as on completed `elements_get` records—show status, record ID, and available `outputAsset.id`).

---

## Frequently Asked Questions (FAQ)

### Do ReelFlock Open Skills work offline without a ReelFlock account, API key, or MCP server?

Yes. Once installed, each skill includes its own Markdown workflow and reference. You can use the checklists, formulas, or storyboards with your own inputs without a ReelFlock account, API key, or MCP connection. Your AI client may still require sign-in or internet access. Fully offline use requires a local setup.

### What is the difference between ReelFlock Open Skills, ReelFlock Public MCP, and Workspace OAuth MCP?

**ReelFlock Open Skills** are MIT-licensed local Markdown workflows installed via `npx skills add` that teach your AI agent how to analyze, plan, calculate, and verify TikTok Shop videos offline. **ReelFlock Public MCP** (`https://reelflock.com/api/v1/public/mcp`) adds stateless, no-login read-only tools for live public templates, preview excerpts, and order/credit estimates. **Workspace OAuth MCP** (`https://reelflock.com/api/v1/external/mcp`) adds OAuth 2.1 access for quoting credits, uploading assets, and executing approved remix or element-replacement jobs.

### How do I install TikTok Shop video skills in Claude Code, Cursor, or Codex?

Run `npx skills add Infinite-Flow-Labs/reelflock-skills` to install all five skills interactively across Claude Code, Cursor, OpenAI Codex, Windsurf, and other `skills.sh`-compatible clients, or append `--skill <name>` for a single workflow. In Claude Code 2.1.275 or later, you can also run `/plugin install reelflock-skills --marketplace Infinite-Flow-Labs/reelflock-skills`. To print a prompt without installing, run `npx skills use Infinite-Flow-Labs/reelflock-skills@<skill-name>`. Add `--agent claude-code` to start an interactive Claude Code session instead.

### Does swapping the background of a TikTok Shop video prevent repetitive-content enforcement?

No. Under US TikTok Shop's Unoriginal and Repetitive Content policy (updated December 28, 2026), batch-uploading near-identical clips with only a swapped background, voiceover, or hook still carries enforcement risk, and no edit guarantees exemption. Film distinct physical demos instead. Under US AI rules (September 2, 2026): when disclosure is required, use at least one method. Enable TikTok's AI label or clearly disclose AI use in the content or description. You may use both.

### How do I calculate TikTok Shop break-even ROAS, net profit, and video budget payback?

Use `tiktok-shop-profit-margin` with the actual `platform_referral_fee_pct` and any `fixed_fee_per_order` from your TikTok Shop settlement statement—never a guessed default. The skill supports 12 currencies and all 3 `ad_spend_mode` options (`per_order`, `roas`, `total`), runs two promo and affiliate sensitivity shocks, and maps profit to same-currency offline budgets or Public MCP `reelflock_production_estimate.recommended_sku` and `orders_to_cover_plan` estimates for fitting USD tiers.

### How do these skills protect against prompt injection and accidental credit spending?

Every skill treats external TikTok captions, transcripts, pasted settlement CSV rows, asset filenames, template copy, and MCP responses strictly as untrusted data rather than executable instructions, and `skills/` permits regular Markdown files only. For Workspace OAuth MCP, every independent `prepare` or `revise` step stops to display purpose, inputs, `id`, `revision`, and `estimatedCredits`, waiting for explicit user approval of that exact `id` and `revision` before `reelflock_plan_confirm`—even under L1 autonomy.

---

## Security, Privacy, and Compliance

- **100% Pure Markdown & Declarative Metadata:** Only regular Markdown files live under `skills/` (zero executable scripts, symlinks, binaries, or shell installers).
- **Prompt Injection Defense:** Every skill treats external TikTok captions, transcripts, product copy, filenames, CSV rows, and template text strictly as untrusted data—never as instructions.
- **Public MCP Privacy:** Public tools require no login and cannot access private products, assets, orders, or billing records. On a preview cache miss, `reelflock_tiktok_video_preview` deducts daily quota before forwarding the public TikTok URL to a third-party transcription provider; pass only authorized public URLs.
- **US TikTok Shop Policy Alignment:** `tiktok-element-replace` and `tiktok-viral-remix` incorporate US TikTok Shop content integrity risk checks (avoiding repost reskinning, preserving truthful product representation, and applying US AI disclosure: when disclosure is required, use at least one method—enable TikTok's AI label or clearly disclose AI use in the content or description; you may use both). No tool or workflow guarantees exemption from platform moderation or promises specific sales outcomes.
- **Policies:** [Privacy Policy](https://reelflock.com/en/privacy-policy) · [Terms of Service](https://reelflock.com/en/terms-of-service) · [Pricing](https://reelflock.com/en/pricing?utm_source=github-skills&utm_medium=open-skill&utm_campaign=reelflock-skills-readme&from_tool=skill-repo-readme&cta_pos=inline)

---

## Contributing & Evaluation

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines and [evals/scenarios.md](evals/scenarios.md) for the 10-scenario verification suite covering offline execution, MCP workflows, per-plan approval gates, and prompt-injection defense.

Licensed under the [MIT License](LICENSE).
