# Anodizing & Surface Coating Dimensional Allowance Matrix

Many post-coating inspection rejects occur because engineering drawings mix tight CNC tolerances (`±0.015 mm` / `H7`) with thick functional coatings (`50 μm` Type III hardcoat or `20 μm` electroless nickel) without clarifying **pre-plate vs. post-plate dimensions**.

---

## 1. Conversion Coating vs. Additive Plating Geometry

- **Anodizing (MIL-PRF-8625F / formerly MIL-A-8625F, and ISO 10074):** Electrochemical conversion on low-copper alloys (such as `6061-T651`) grows roughly **`50%` inward** into the substrate and **`50%` outward**. Per-wall buildup $\Delta_{\text{wall}} \approx +0.5 \times T$.
  - **External Shaft / Boss (`OD`):** Expands by **`+1.0 × T`** (`+0.050 mm` for `50 μm` Type III).
  - **Internal Bore / Slot (`ID`):** Shrinks by **`-1.0 × T`** (`-0.050 mm` for `50 μm` Type III).
  - **60° Tapped Threads:** Perpendicular flank growth causes diametral pitch shift of **`2 × T`** (`4 × Δ_wall`). Just `25 μm` of hardcoat shifts pitch diameter by `0.050 mm`, locking standard `≤ M6` go gauges unless plugged.
- **Electroless Nickel / Zinc Plating:** `100%` outward additive growth ($\Delta_{\text{wall}} = +1.0 \times T$). Diameter shifts by **`±2.0 × T`** (`+0.040 mm` OD / `-0.040 mm` ID for a `20 μm` ENP deposit).

---

## 2. Process Allowance Quick Reference

| Surface Treatment | Typical Film `T` | OD Diameter Shift | ID Bore Shift | Thread / Corner Rule |
| :--- | :---: | :---: | :---: | :--- |
| **Type II Anodize** | `5–18 μm` | `+5` to `+18 μm` | `-5` to `-18 μm` | Mask `H7` dowel bores when film `> 10 μm`. |
| **Type III Hardcoat (`6061`)** | `40–50 μm` | `+40` to `+50 μm` | `-40` to `-50 μm` | Add `R0.3–R0.5 mm` corner radii to stop sharp-edge spalling; mask `≤ M6` threads. |
| **Type III Hardcoat (`7075`)** | `25–40 μm` | `+20` to `+40 μm` | `-20` to `-40 μm` | Copper intermetallic (`Al2CuMg`) dissolution lowers net outward efficiency (~`40%–50%` out); limit spec to `25–40 μm`. |
| **Electroless Nickel (`ENP`)** | `8–25 μm` | `+16` to `+50 μm` | `-16` to `-50 μm` | Uniform throw inside deep bores; requires full `-2T` / `+2T` pre-plate allowance. |
| **Chromate / Passivation** | `< 0.25 μm` | `0` | `0` | Negligible shift; clean blind holes before chemical tank immersion. |

---

## 3. Pre-Plate Compensation vs. Masking vs. Post-Boring Decision Table

Commercial bath tolerance (`±10%–20%`) on a `50 μm` Type III spec can vary by `±15 μm` on bore diameter alone, exceeding an entire `H7` tolerance zone (`+15 / 0 μm` on `Ø10 mm`). Choose routing by final tolerance:

1. **`±0.050 mm` to `±0.100 mm`:** Machine standard pre-plate allowance (`+0.5 × T` per wall) directly.
2. **`±0.015 mm` to `±0.025 mm`:** Pre-size bores/grooves using validated empirical buildup (`0.43×–0.50×` verified via same-lot coupon + paired eddy-current/CMM checks).
3. **`≤ ±0.012 mm` (`H7` / `±0.005 mm`):**
   - *Option A (Most Economical):* Finish CNC bore to final size, then **silicone-plug mask** prior to anodizing; OR
   - *Option B (Highest Concentricity):* Leave `-0.10 mm` bore stock, hardcoat the entire housing, then perform **CNC post-boring** back to print dimension.

## 4. Five Callouts to Put Directly on the 2D PDF Print

- State explicitly: *"All dimensions apply **AFTER** Type III hardcoat anodizing unless marked `[PRE-PLATE]`."*
- Graphically hatch or flag masking zones (grounding pads, `≤ M6` tapped holes, `H7` dowel bores).
- Break exposed `90°` edges by `R0.3–R0.5 mm` or `0.3 × 45°` to eliminate current-density "edge burn."
- Avoid conflicting requirements like *"Mask entire bearing bore"* while simultaneously expecting full hardcoat wear inside the same bore; specify post-anodize line boring if hardcoat wear surfaces are not required there.

See also: [Metal Surface Treatment Allowances](https://www.jinxiprecision.com/application/metal-surface-treatment-types) · [Surface Coating Tolerance Matrix](https://www.jinxiprecision.com/application/surface-treatment-coating)
