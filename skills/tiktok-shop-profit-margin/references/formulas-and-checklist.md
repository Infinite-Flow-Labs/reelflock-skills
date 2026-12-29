# TikTok Shop Profit Formulas, MCP Contract & Settlement Checklist

This reference matches the arithmetic implemented in ReelFlock's public profit calculator and `reelflock_tiktok_shop_profit_and_video_cost`.

---

## 1. Exact Order Economics Formulas

All fee percentages apply to **revenue after seller discount** (`revenue_after_discount`):

```text
revenue_after_discount = selling_price - seller_discount
  (Validation: selling_price > 0; 0 <= seller_discount < selling_price)

platform_fee           = revenue_after_discount * (platform_referral_fee_pct / 100) + fixed_fee_per_order
affiliate_fee          = revenue_after_discount * (affiliate_commission_pct / 100)

total_pre_ad_costs     = product_cost_cogs + shipping_cost + packaging_other_cost + platform_fee + affiliate_fee
profit_before_ads      = revenue_after_discount - total_pre_ad_costs

ad_cost_per_order (set ad_spend_mode explicitly; omitted defaults to "per_order"):
  - if ad_spend_mode == "per_order": ad_cost_per_order
  - if ad_spend_mode == "roas":      revenue_after_discount / target_roas        (target_roas > 0)
  - if ad_spend_mode == "total":     total_ad_spend / attributed_orders          (attributed_orders >= 1, integer)

net_profit_per_order   = profit_before_ads - ad_cost_per_order
profit_margin_pct      = (net_profit_per_order / revenue_after_discount) * 100

break_even_roas        = revenue_after_discount / profit_before_ads   (if profit_before_ads > 0; else null / "Not profitable before ads")
break_even_cpa         = profit_before_ads                            (if profit_before_ads >= 0; else null / "Not profitable before ads")
actual_roas            = revenue_after_discount / ad_cost_per_order   (if ad_cost_per_order > 0; else null / "No ad spend")
monthly_profit         = net_profit_per_order * monthly_orders        (if monthly_orders provided)
```

*Precision note:* Do not round intermediate fee lines before computing `profit_before_ads`, `net_profit_per_order`, or `break_even_roas`. Round only when displaying final currency figures (2 decimals for USD/GBP/EUR/etc., 0 decimals for zero-decimal currencies like JPY/IDR/VND).

---

## 2. Public MCP Response Contract (`reelflock_tiktok_shop_profit_and_video_cost`)

- **Order-only input (`order_economics` without `video_production`):** Returns `order_economics_result` and `pricing_url` only. Do not promise plan comparison fields unless `video_production` is supplied.
- **With `video_production` input:** Read these exact fields:
  - `pricing_source` and `pricing_verified_note` — always display both; notes single-segment, no-reference fixed-credit assumptions and clarifies this is an estimate (not a live settlement invoice, and fallback data may apply).
  - `reelflock_production_estimate.recommended_sku` — cheapest fitting monthly tier `sku`, or `"Custom"` if no standard tier fits.
  - Match `recommended_sku` inside `reelflock_production_estimate.tier_comparison[]` by `sku` to display:
    - `monthly_usd`
    - `usd_per_planned_video` (populated when `fits && monthly_usd`, else `null`)
    - `orders_to_cover_plan` (populated **only** when `fits && monthly_usd && currency === "USD" && net_profit_per_order > 0`, else `null`)
- **Null / Currency / Floating-Point Boundary Rules:**
  - Never report `0` when `orders_to_cover_plan` is `null`, and never silently convert non-USD order profits into USD.
  - Because server JavaScript uses IEEE-754 floating-point math, exact boundaries (such as `$12.00` monthly cost divided by `$1.1999999999999993` vs. exact decimal `$1.20`) can cause `Math.ceil` to return `11` on the server versus `10` in exact decimal math. When such a boundary discrepancy occurs, present the server value and decimal check side-by-side without silently altering the server output.

---

## 3. Supported Currencies & Settlement Verification Checklist

Supported currency codes in `reelflock_tiktok_shop_profit_and_video_cost`:
`USD`, `GBP`, `EUR`, `MXN`, `IDR`, `MYR`, `THB`, `VND`, `PHP`, `SGD`, `BRL`, `JPY`.

Before trusting any margin output for ad scaling, confirm each item against the seller's latest TikTok Shop settlement report (strip all personal/account identifiers before sharing):

- [ ] **Platform referral fee %:** Taken from actual settlement statement (never guessed).
- [ ] **Fixed per-order fee:** Checked for any transaction, small-order, or fulfillment surcharge.
- [ ] **Seller-funded vs. platform-funded vouchers:** Only seller-funded discounts reduce `revenue_after_discount`.
- [ ] **Shipping subsidy & fulfillment:** Entered net out-of-pocket shipping + pick/pack/3PL fee.
- [ ] **Affiliate commission base:** Confirmed whether open-collab or targeted-collab rate applies to paid-ad orders as well.
- [ ] **Returns & damaged units:** Consider adding an allowance in `packaging_other_cost` for high-return categories (apparel, footwear, electronics).

---

## 4. Worked Illustrative Example (Hypothetical SKU Only)

> *All figures below are illustrative examples for a hypothetical product—replace with your real settlement numbers.*

- **Inputs:** Currency `USD`, Selling price `$32.00`, Seller discount `$2.00`, COGS `$9.50`, Shipping `$4.00`, Packaging `$0.50`, Platform referral fee `6%` (illustrative), Fixed fee `$0.00`, Affiliate commission `10%`, `ad_spend_mode: "roas"` (`target_roas = 3.0`), Monthly orders `300`.
- **Baseline Calculations:**
  - `revenue_after_discount` = `$32.00 - $2.00` = **`$30.00`**
  - `platform_fee` = `$30.00 * 0.06` = **`$1.80`**
  - `affiliate_fee` = `$30.00 * 0.10` = **`$3.00`**
  - `profit_before_ads` = `$30.00 - ($9.50 + $4.00 + $0.50 + $1.80 + $3.00)` = **`$11.20`**
  - `ad_cost_per_order` = `$30.00 / 3.0` = **`$10.00`**
  - `net_profit_per_order` = `$11.20 - $10.00` = **`$1.20`** (`4.00%` net margin)
  - `break_even_roas` = `$30.00 / $11.20` = **`2.68x`**
  - `break_even_cpa` = **`$11.20`**
  - `monthly_profit` = `$1.20 * 300` = **`$360.00`**
- **Sensitivity Checks (Illustrative):**
  - *Shock A (an additional 10% off the original selling price -> discount rises to `$5.20`):* net profit `-$0.42`, break-even ROAS `3.15x`, break-even CPA `$8.51`, monthly profit `-$126.40`.
  - *Shock B (+5 percentage points on affiliate commission rate -> `15%`):* net profit `-$0.30`, break-even ROAS `3.09x`, break-even CPA `$9.70`, monthly profit `-$90.00`.

---

## 5. Standard Sensitivity & Budget Coverage Output Table

```markdown
### Unit Economics Summary ([Currency])
| Metric | Baseline | Shock A: Additional 10% Off Original Selling Price | Shock B: +5 Percentage Points on Affiliate Commission Rate |
| --- | --- | --- | --- |
| Revenue After Discount | ... | ... | ... |
| Platform Fee | ... | ... | ... |
| Affiliate Commission | ... | ... | ... |
| Profit Before Ads | ... | ... | ... |
| Ad Cost / Order | ... | ... | ... |
| Net Profit / Order | ... | ... | ... |
| Net Margin (%) | ... | ... | ... |
| Break-Even ROAS | ... | ... | ... |
| Break-Even CPA | ... | ... | ... |
| Monthly Net Profit | ... | ... | ... |

### Video Production Coverage (Choose Mode Actually Used)
- **Offline Same-Currency Calculation:** Monthly budget `[amount]` -> Estimated Payback Orders (Offline Same-Currency Calculation) = `[ceil(budget / net_profit_per_order), or warning if <= 0]`
- **Public MCP Estimate (only when `video_production` supplied):** `recommended_sku`, matched `tier_comparison[]` (`monthly_usd`, `usd_per_planned_video`, `orders_to_cover_plan` or `null` if non-USD/unprofitable/Custom), plus `pricing_source` and `pricing_verified_note` (note any server floating-point vs. decimal boundary difference side-by-side).
```
