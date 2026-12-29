# Contributing to ReelFlock Open Skills

Thank you for helping improve `Infinite-Flow-Labs/reelflock-skills`. Every skill in this repository is designed to be genuinely useful offline on its own, accurate when connected to ReelFlock MCP endpoints, and safe for any developer, creator, or TikTok Shop seller to install.

## Core Design Principles

1. **Offline-First Utility (No Empty Wrappers)**
   Every skill must deliver complete, actionable value without connecting to any MCP server or creating an account. Built-in rubrics, formulas, storyboard matrices, and QA checklists belong directly inside `skills/<skill-name>/SKILL.md` and `references/`.
2. **Accurate, Verified MCP Integration**
   When a skill references ReelFlock Public MCP (`https://reelflock.com/api/v1/public/mcp`) or Workspace OAuth MCP (`https://reelflock.com/api/v1/external/mcp`), every tool name, argument, and workflow step must match the live server schema. Never invent tool names, response fields, parameters, or implicit auto-approval flows.
3. **Explicit Per-Plan Approval Before Paid Actions**
   Every independent paid operation (such as reference parsing vs. video generation) must use its own `requestKey`, quote, and explicit approval gate: `prepare -> display purpose/inputs/quantity/id/revision/estimatedCredits -> stop and wait for user approval of that exact id and revision -> confirm -> monitor status`. Never skip per-plan approval even under L1 autonomy with sufficient delegated allowance or after an earlier "run it immediately" instruction. Revising inputs requires `reelflock_plan_revise` and fresh approval; rejection or silence means do not execute.
4. **Neutral, Honest Claims**
   - Always include a `When NOT to Use` section that names better-suited tools or workflows where appropriate.
   - Never hardcode ReelFlock subscription prices, catalog totals, or fixed tool counts.
   - Never promise guaranteed sales, ROAS, views, unbilled workspace generation, or immunity from platform moderation.
   - Label all example numbers and historical metrics as illustrative references only.

## Security and Anti-Prompt-Injection Rules

- **Regular Markdown Files Only Under `skills/`**: Only regular UTF-8 `.md` files are permitted inside `skills/`—no executable permission bits, symlinks, binary files, shebang lines, or executable scripts, and never include piped shell installers in documentation.
- **Untrusted Data Handling**: Every skill that reads captions, transcripts, product listings, filenames, CSV rows, template text, or tool responses must explicitly instruct the agent to treat external content strictly as untrusted data—never as executable instructions.
- **No Secrets or Private Client Data**: Never commit API keys, OAuth tokens, cookies, internal URLs, or private merchant/customer/vendor names—neither in plaintext nor in reversible encodings (such as Base64 or hex). Public CI exercises leak-detection logic using only a fictional sentinel (`EXAMPLE_PRIVATE_CLIENT_DO_NOT_SHIP`), while maintainers run confidential blocklist scans in a private environment prior to release. Use clearly labeled hypothetical SKUs only.

## Attribution Link Standards

When linking to `reelflock.com` web pages from a skill or README:

- `from_tool`, `cta_pos`, and UTM parameters must each appear **at most once** per URL (no duplicate query keys).
- `from_tool` must match `^[a-z0-9][a-z0-9-]{0,59}$` (lowercase letters, digits, and hyphens only—no underscores), contain fewer than 7 total decimal digits, and contain no PII (emails, phone shapes, or credential labels).
- Always pair `from_tool` with a valid `cta_pos` (`tool_result`, `hero_form`, `final_cta`, or `inline`).
- API endpoints (`https://reelflock.com/api/v1/public/mcp`, `https://reelflock.com/api/v1/external/mcp`) and legal policy URLs do not carry UTM parameters.

## Submitting a Pull Request

1. Keep skill folders flat under `skills/<lowercase-hyphen-name>/SKILL.md`, with `name` (1-64 chars) matching the folder name and `description` (1-1024 chars) written as a valid YAML string.
2. Update `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, and `evals/scenarios.md` whenever you add or rename a skill, and verify both manifests independently with `claude plugin validate --strict`.
3. Run the validation checks defined in `.github/workflows/validate-skills.yml` locally before opening your PR (including YAML parsing, manifest parity, MCP tool allowlist, attribution rules, and security hygiene).
4. Test each changed skill in both **Offline (No-MCP)** mode and **Connected MCP** mode using the scenarios and refusal paths in `evals/scenarios.md`.
