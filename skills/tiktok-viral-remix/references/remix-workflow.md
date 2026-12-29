# Viral Remix Workflow & Workspace MCP Reference

Use this reference for both offline remix briefs and end-to-end Workspace OAuth MCP execution (`https://reelflock.com/api/v1/external/mcp`).

---

## 1. Offline Structural Remix Brief Template

```markdown
### Remix Overview
- **Reference Source:** [Authorized TikTok URL / Template ID / Pasted Script]
- **Target SKU:** [Product name, variant/color, price tier, key included items]
- **Target Buyer & Objection:** [Who buys this and what makes them hesitate]
- **Target Duration & Language:** [e.g., 22s, US English]

### Keep vs. Replace Matrix
- **Keep (Structure):** Opening hook cadence, beat transitions, visual-to-proof ratio, CTA placement
- **Replace 100% (Originality):** Spoken script wording, product physical proof, on-screen text, creator/setting context, pricing/offer claims

### Beat-by-Beat Remix Plan
| Time | Beat | Structural Role | Adapted SKU Visual | Safe-Zone OST | Original Voiceover |
| --- | --- | --- | --- | --- | --- |
| 0-3s | Hook | Scroll stop | ... | ... | ... |
| 3-8s | Context | Buyer friction | ... | ... | ... |
| 8-17s | Proof | Physical demo | ... | ... | ... |
| 17-22s | CTA | Action cue | ... | ... | ... |

### Alternate 0-3s Hook Variant
- **Visual:** ... | **OST:** ... | **Voiceover:** ...

### Custom Constraints, Compliance & US AI Disclosure Check
- **Accurate SKU Specs to Preserve:** [Dimensions, finish, cord/battery, box contents]
- **Claims & Synthetic Risks to Avoid:** [No promised outcomes, no medical cures, no fake experts or face swaps posing as real endorsements]
- **US AI Disclosure Plan:** [If fully AI-generated, significantly edited, realistic synthetic scene, or synthetic face/voice: use either TikTok's AI-generated content toggle or clear disclosure in the content or description; using both is optional]
- **Originality Check:** Confirmed zero copied phrases and distinct physical demonstration
```

---

## 2. Verified Workspace OAuth MCP Tool Sequence

Discover live authorized tools and schemas through your MCP host first (request minimum required OAuth scopes; omitting `scope` requests all external capabilities). Tool names below match ReelFlock's production `/api/v1/external/mcp` server:

| Stage | Verified MCP Tool | Key Inputs, Approval Gates & Guardrails |
| --- | --- | --- |
| 1. Check delegated allowance & balance | `reelflock_context` (and optional `reelflock_billing_balance_get`) | `reelflock_context({})` returns autonomy (`L0`/`L1`), delegated credit limit period, remaining allowance, timezone, and reset time—not tool schemas or actual account balance. Use `reelflock_billing_balance_get` if authorized for actual balance. |
| 2. Discover workspace IDs | `reelflock_products_list`, `reelflock_accounts_list`, `reelflock_handles_list`, `reelflock_assets_list`, `reelflock_models_videos_list` | Use account `id` from `reelflock_accounts_list` (never `handle.id`). Note `reelflock_accounts_list` does not return complete country, category, or language fields—never guess from account names; confirm with the user or rely on server validation. Stop on ambiguity or missing permissions. |
| 3. Quote reference parse (Paid Plan #1) | `reelflock_prepare_references_parse` | `{ requestKey, input: { source_url, max_duration_seconds } }`. Accepts **HTTPS TikTok `source_url` only** (no uploaded asset IDs or template IDs). Quoted separately from remix video generation. **STOP and display purpose, inputs, `id`, `revision`, `estimatedCredits`, and wait for explicit approval of this exact `id` + `revision` (even under L1).** |
| 4. Confirm parse plan | `reelflock_plan_confirm` + `reelflock_plan_get` | `{ id, revision, maxCredits? }`. `CONFIRMATION_REQUIRED` errors do not contain a URL—deliver the `confirmationUrl` saved from `prepare` or fetched via `reelflock_plan_get({ id })`, wait for web approval, then verify `submitted` and read `result.resource.id` via `reelflock_plan_get({ id })`. Never bypass `QUOTE_OVER_BUDGET`. |
| 5. Verify parsed reference | `reelflock_references_get` | Poll `{ id: result.resource.id }` until `status === "parsed"`. Use that `resource.id` as `reference_video_id`. Stop on failure. Never pass `sourceAssetId`. |
| 6. Optional media upload | `reelflock_uploads_images_browser` / `reelflock_uploads_videos_browser`, or direct `reelflock_uploads_images_create`, `reelflock_uploads_images_signPart`, `reelflock_uploads_images_complete`, `reelflock_uploads_images_get`, `reelflock_uploads_images_cancel` (and matching `reelflock_uploads_videos_create`, `reelflock_uploads_videos_signPart`, `reelflock_uploads_videos_complete`, `reelflock_uploads_videos_get`, `reelflock_uploads_videos_cancel`) | Browser upload: verify `organizationId`, then confirm via `reelflock_assets_list` (`source: "upload"`, `asset_type`, `status: "ready"`); stop if unauthorized or filename match is ambiguous. Direct upload: `create` takes `{ input, requestKey }` -> PUT each signed part without ReelFlock auth headers/cookies or redirects -> `complete` -> poll `get` by upload session ID -> use `complete`'s `resource.id` or ready `get`'s `result.id` (**never pass upload session ID as an asset ID**). |
| 7. Quote remix batch (Paid Plan #2) | `reelflock_prepare_remix_create` | New independent `{ requestKey, input: { name, source_type: "viral_clone", allocation_mode, product_allocations, video_config, reference_video_id, persona_asset_id?, spoken_language?, remix_replacements?, remix_custom_constraints? } }`. **STOP and display purpose, inputs, quantity, `id`, `revision`, `estimatedCredits`, and full `summary`, and wait for explicit approval of this exact `id` + `revision` (even under L1).** |
| 8. Revise or discard (if needed) | `reelflock_plan_revise` / `reelflock_plan_reject` | Editing inputs via `reelflock_plan_revise({ id, revision, input })` invalidates the old approval and requires fresh approval on the new `revision`. Check `reelflock_plan_get` before retrying an uncertain reject. |
| 9. Confirm remix batch | `reelflock_plan_confirm` + `reelflock_plan_get` | Call only after explicit approval of the current `id` + `revision`. Follow the same `CONFIRMATION_REQUIRED` -> saved `confirmationUrl` / `reelflock_plan_get({ id })` -> verify `submitted` & `result.resource.id` flow. |
| 10. Track & deliver | `reelflock_matrix_get`, `reelflock_tasks_get`, `reelflock_tasks_list` | Use `scope: "remix"` for remix history (`scope: "progress"` + `status: "review_pending"` for review queue). Paginate with `page.next_cursor` before reporting totals. |

---

## 3. High-Risk Error & State Handling

- **Never mix IDs:** `remix.create`'s `reference_video_id` must be the parsed reference record ID verified via `reelflock_references_get`—never a downloaded media `sourceAssetId`, upload session ID, or template ID.
- **Timeout & retry discipline:** Branch by whether you already have a `plan id`: (a) **if you already have a `plan id`**, inspect `reelflock_plan_get({ id })` first—if `status === "submitted"`, inspect `result.resource.type`: for `reference_video`, call `reelflock_references_get` with `result.resource.id`; for `creation_batch`, call `reelflock_matrix_get` with `result.resource.id`; call `reelflock_tasks_get` only with a task ID returned in `tasks[].id`; stop if the resource type or ID is missing or unexpected. Stop if the plan is not found, expired, or has a mismatched `revision`; only consider resuming `reelflock_plan_confirm` (`confirm` has no `requestKey`) if the plan is still a valid `draft` on the originally approved `revision`; (b) **if the initial `prepare` timed out before returning a `plan id`**, replay `prepare` idempotently using only the original `requestKey` and identical input to retrieve the original plan—never mint a new `requestKey` or guess an ID.
- **Link delivery priority:**
  - Finished or review-ready remix clip: share `remixResultUrl` (original vs. remixed comparison page).
  - Pending review (`review_pending`): explicitly note review is required and share `reviewUrl` separately as the review link.
  - Batch progress: share `detailUrl` from `reelflock_matrix_get`. Never report `queued` or `running` as completed, never guess a URL when `detailUrl` is `null`, and never treat a short-lived media preview URL as a permanent detail link.
- **Wait states & admission errors:**
  - `waiting_product_asset`: if `productAssetWait.reason === "preparing"`, keep waiting; if `source_image_missing`, share `productUrl` so the user can add a source product image.
  - `waiting_manual`: explain that manual configuration or account/handle setup is needed in ReelFlock.
  - `PUBLISH_ACCOUNT_NOT_AVAILABLE`, `PERSONA_NOT_READY`, `HANDLE_MANUAL_ONLY`, `HANDLE_LANGUAGE_REQUIRED`, or country/category mismatch: guide the user to confirm or select a compatible account from `reelflock_accounts_list` or update handle settings in ReelFlock.
