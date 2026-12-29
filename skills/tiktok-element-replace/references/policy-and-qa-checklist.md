# US TikTok Shop Policy, QA Checklist & Element Replace Reference

Use this reference for compliance risk checks, 1-shoot 4-demo planning, frame-level QA inspection, and verified Workspace MCP execution.

---

## 1. US TikTok Shop Policy Summary (No Guarantees of Exemption)

| Policy Area | Effective / Updated Reference | Practical Risk-Reduction Rule |
| --- | --- | --- |
| **Promotional Content Best Practices** | Updated December 18, 2026 | Do not re-upload previously posted cuts. Vary product presentation, delivery, angles, and demonstrations across uploads. |
| **Unoriginal & Repetitive Content (US)** | Updated December 28, 2026 | Consecutive batch uploads with near-identical product evidence carry high repetitive-content enforcement risk even if the background, voiceover, clip order, or opening hook changes. No safe reuse percentage exists, and no edit guarantees exemption. |
| **AI-Generated Content Restrictions & Requirements** | Updated September 2, 2026 | Scene/background edits are permitted only if product representation stays truthful (size, color, material, quantity, performance). Never use AI face swaps, fake experts, or synthetic demos to impersonate genuine endorsements. Disclose AI whenever footage is fully generated, significantly edited, realistic enough to be mistaken for an unedited location, or uses synthetic faces/voices (either TikTok's AI-generated content toggle or clear disclosure in content/description; using both is optional). |
| **High-Quality Videos & LIVEs (Short Video Section)** | Updated December 18, 2026 | Feature real environments, the real creator's face, and the actual physical product, aiming for at least 3 seconds of dynamic footage (dynamic motion alone does not satisfy quality or originality standards; LIVE follows separate rules). |

*Note: Policies change frequently. Sellers should keep raw camera files and asset authorization records organized by upload date and review current TikTok Shop Seller University documentation before publishing.*

---

## 2. Edit vs. Reshoot Decision Matrix (Stricter Production Recommendation)

| Shot Type | Recommended Approach | Why |
| --- | --- | --- |
| **Wide on-camera intro against a bare/cluttered wall** | Optional wall-only decorative scene edit (or tidy corner physically) | Does not touch the physical proof action; easy to inspect side-by-side. |
| **Unboxing & box inventory** | **100% Pure Real Footage (Recommended)** | Generative edits can invent or omit accessories and misrepresent order contents. |
| **Fit, clamp, size, or wear test** | **100% Pure Real Footage (Recommended)** | Scale drift or edge haloing invalidates buyer proof. |
| **Lighting, brightness, color, or glare proof** | **100% Pure Real Footage (Recommended)** | AI relighting can exaggerate brightness or hide reflections. |
| **Missed proof angle or blurry focus** | **Reshoot Physically** | Post-processing cannot fabricate verifiable physical evidence. |

---

## 3. Copy-Ready Scene & Shoot Brief Template

```text
SKU:
Target Buyer Persona:
Buyer Question (Distinct Per Cut):
Opening Line (0-3s):
On-Camera Intro (Real Creator Face + Actual SKU):
New Real Evidence on Camera:
Proof Shot to Keep 100% Untouched (Recommended):
Optional Wall-Only Scene Reference (Authorized Only — Use vs. Skip):
Props Excluded From the Order (State Clearly in Caption):
Pre-Publish Reject Triggers:
US AI Disclosure Plan (When disclosure is required, use at least one method: enable TikTok's AI label or clearly disclose AI use in the content or description; you may use both):
Post-Publish Metric to Review (Product CTR / Conversion / Buyer Comments):
```

---

## 4. 4-Point Pre-Publish Reject Checklist

Always scrub the rendered clip side-by-side against the raw footage at normal speed and frame by frame before publishing:

| QA Dimension | What to Inspect Against Raw Clip | Reject the Edit Immediately If... |
| --- | --- | --- |
| **1. Product Identity** | First, middle, and final frames plus camera turns: finish, hardware, seams, buttons, cord, labels. | Proportions thicken/shrink, buttons merge/vanish, or color/finish drifts from the real SKU. |
| **2. Hand & Motion** | Every frame where hands hold, press, fold, pour, or tighten the product. | Fingers blur or disappear, edges pulse or halo around hands, or mechanical motion snaps unnaturally. |
| **3. Lighting & Scale** | Contact shadows on desk/skin/surface, SKU-to-environment scale, and visible brightness vs. raw footage. | Product floats or looks oversized, wall lighting contradicts room shadows, or light output looks artificially brighter. |
| **4. Truthful Meaning** | Background props, captions, and product listing compared with actual box contents. | Decorative tools or accessories look bundled in the order, or a required power cord disappears to imply cordless use. |

---

## 5. US AI Disclosure Options

Whenever footage is fully AI-generated, significantly AI-edited, depicts a realistic synthetic setting viewers could mistake for an unedited location, or uses a synthetic face or voice:

- **Use either TikTok's AI-generated content toggle or clear disclosure in the content or description. Using both is optional.**
- Never assume third-party edits are auto-labeled by TikTok.
- **Never rely on disclosure to salvage a distorted shot:** If an edit alters product dimensions, finish, mounting fit, or visible performance, reject the edit immediately and publish untouched raw footage instead.

---

## 6. Verified Workspace OAuth MCP Tool Sequence (`elements.create`)

Discover live tools and schemas through your MCP host first (request minimum required OAuth scopes; omitting `scope` requests all external capabilities).

| Step | Verified MCP Tool | Key Arguments, Approval Gates & Guardrails |
| --- | --- | --- |
| 1. Check allowance & balance | `reelflock_context` (and optional `reelflock_billing_balance_get`) | `reelflock_context({})` returns autonomy (`L0`/`L1`), delegated credit limit period, remaining allowance, timezone, and reset time. Use `reelflock_billing_balance_get` for actual balance. |
| 2. Discover models & assets | `reelflock_models_videos_list`, `reelflock_assets_list` | Get valid `model_id` (UUID), duration limits, and ready asset UUIDs. Stop on missing permission or ambiguous filenames. |
| 3. Upload local files (if needed) | `reelflock_uploads_images_browser`, `reelflock_uploads_videos_browser` (or direct `reelflock_uploads_images_create`, `reelflock_uploads_images_signPart`, `reelflock_uploads_images_complete`, `reelflock_uploads_images_get`, `reelflock_uploads_images_cancel`, and matching `reelflock_uploads_videos_create`, `reelflock_uploads_videos_signPart`, `reelflock_uploads_videos_complete`, `reelflock_uploads_videos_get`, `reelflock_uploads_videos_cancel`) | Browser upload: confirm `organizationId`, then verify via `reelflock_assets_list` (`source: "upload"`, `asset_type`, `status: "ready"`); stop if lacking read permission or filename match is ambiguous. Direct upload: `create` takes `{ input, requestKey }` -> PUT each signed part without ReelFlock auth headers/cookies or redirects -> `complete` -> poll `get` by upload session ID -> use `complete`'s `resource.id` or ready `get`'s `result.id` (**never pass upload session ID as an asset ID**). |
| 4. Quote element replacement | `reelflock_prepare_elements_create` | `{ requestKey, input: { source_asset_id, model_id, replacements: { product?, person?, scene? }, video_channel_id?, resolution?, aspect_ratio? } }`. **External MCP strictly rejects `source_url`** (requires ready `source_asset_id`, 5–300s within model limits). Every `replacements.*` value MUST be a ready **image asset UUID**—never a product ID. **STOP and display purpose, inputs, `id`, `revision`, `estimatedCredits`, and wait for explicit approval of that exact `id` + `revision` (even under L1).** |
| 5. Revise / Reject / Confirm | `reelflock_plan_revise`, `reelflock_plan_reject`, `reelflock_plan_confirm`, `reelflock_plan_get` | Editing inputs requires `reelflock_plan_revise` + fresh approval on the new `revision`. `CONFIRMATION_REQUIRED` errors contain no URL—deliver saved `confirmationUrl` or `reelflock_plan_get({ id })`, wait for web approval, then verify `submitted` and read `result.resource.id` via `reelflock_plan_get({ id })`. Never bypass `QUOTE_OVER_BUDGET`. `confirm` has no `requestKey`. |
| 6. Track record | `reelflock_elements_get` | Poll `reelflock_elements_get({ id: result.resource.id })` using the element-replacement record ID (never substitute an underlying video generation job ID). Completed records may return `detailUrl: null`: report status, record ID, and available `outputAsset.id`—never synthesize a detail link. |
