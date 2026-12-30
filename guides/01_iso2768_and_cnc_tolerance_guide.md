# ISO 2768 & Practical CNC Machining Tolerance Guide

Specifying unnecessarily tight tolerances across non-mating contours inflates CNC cycle time, setup frequency, and inspection cost without improving assembly fit. This guide pairs **ISO 2768-1** general tolerances with realistic shop-floor precision tiers and thermal-expansion checks.

---

## 1. ISO 2768-1 General Linear Tolerance Summary (`mm`)

| Nominal Dimension Range (`mm`) | Fine (`f`) | Medium (`m`) *(Standard Metal CNC Default)* | Coarse (`c`) |
| :--- | :---: | :---: | :---: |
| `0.5` to `3` | `±0.05` | `±0.10` | `±0.20` |
| Over `3` to `6` | `±0.05` | `±0.10` | `±0.30` |
| Over `6` to `30` | `±0.10` | `±0.20` | `±0.50` |
| Over `30` to `120` | `±0.15` | `±0.30` | `±0.80` |
| Over `120` to `400` | `±0.20` | `±0.50` | `±1.20` |
| Over `400` to `1000` | `±0.30` | `±0.80` | `±2.00` |

> **Recommendation:** Specify **`ISO 2768-mK`** in the drawing title block for structural aluminum, steel, copper, and brass CNC parts, then apply explicit geometric or bilateral tolerances only to locating pins, bearing housings, sealing surfaces, and datum bores. For unfilled polymers such as PTFE or nylon, default non-critical features to `ISO 2768-c` (`±0.15–0.30 mm` on functional cuts after `20 °C` soak).

---

## 2. Practical CNC Precision Tiers & Cost Impact

| Tolerance Band | Typical Metallic Features | Required Shop & QC Routing | Relative Cost |
| :--- | :--- | :--- | :---: |
| **`ISO 2768-m`** / `±0.050–0.100 mm` | External profiles, clearance pockets, brackets, cover plates | Standard multi-axis milling/turning, caliper & pin verification | `1.0×` |
| **`±0.015–0.025 mm`** | Slip-fit housings, O-ring grooves, valve seats, RF step flanges | Light finishing spring pass, tool-offset compensation, `20 °C` soak | `1.2–1.5×` |
| **`±0.005–0.012 mm`** *(e.g. `H7` / `g6`)* | Bearing bores, precision shafts, optical sensor mounts, Swiss pins | Single-datum boring, Swiss-type turning, or cylindrical grinding; CMM FAI | `1.6–2.3×` |
| **Down to `±0.003 mm`** *(Special callouts)* | Selected metal bores, small concentric shafts, ground bearing journals | Drawing & material review required; sub-zero/stress stabilization + CMM + optical SPC | `2.5×+` |

---

## 3. Thermal Drift Formula (`20 °C` Standard Reference)

Every dimensional print assumes parts are measured at **`20 °C` (`68 °F`)**. Measuring warm parts directly off a machining bed introduces systematic error:

$$\Delta L = L_0 \times \alpha \times (T_{\text{part}} - 20\text{ }^\circ\text{C})$$

| Material | Linear CTE $\alpha$ (`×10⁻⁶ /°C`) | Shift Across `100 mm` for `+5 °C` (`25 °C` vs `20 °C`) | Practical QC Takeaway |
| :--- | :---: | :---: | :--- |
| **Titanium (`Ti-6Al-4V`)** | `8.6` | `+0.004 mm` | Low thermal sensitivity; main risk is work-hardening heat during cutting. |
| **Alloy/Carbon Steel (`4140` / `52100`)** | `11.5` | `+0.006 mm` | Allow parts to cool after finish grinding before CMM probing. |
| **Stainless Steel (`316L`)** | `16.0` | `+0.008 mm` | High heat retention during drilling/milling; flood cool before gauging. |
| **Copper (`C11000`)** | `17.0` | `+0.009 mm` | Soft chip/burr control matters alongside thermal soak. |
| **Aluminum (`6061-T651` / `7075-T651`)** | `23.4–23.6` | **`+0.012 mm`** | Consumes nearly an entire `H7` bore tolerance band at `+7 °C`; require `30–90 min` soak. |
| **Acetal (`POM`)** | `110` | **`+0.055 mm`** | Avoid over-tightening micrometers; verify temperature-controlled fixture checks. |
| **Virgin PTFE** | `120–150` | **`+0.068 mm`** | Requires `≥24 h` post-roughing stress relaxation + `20 °C` soak + non-contact measurement. |

---

## 4. Minimum Feature & Tooling Geometry Guidelines

1. **Internal Pocket Corner Radii:** Avoid sharp zero-radius corners. Make vertical pocket radii at least **`1.1 ×` cutter radius** (minimum `R0.5–R1.0 mm` for shallow pockets, and target **pocket depth ≤ `4 ×` cutter corner diameter** to avoid chatter).
2. **Minimum Metallic Wall Thickness:** Target **`≥ 0.8 mm`** in aluminum/steel (short ribs) and **`≥ 1.5–2.0 mm`** on deep tall pocket walls (`> 25 mm` height) to avoid clamping distortion.
3. **Tapped Holes:** Standard practical depth is **`1.5×–2.0×` nominal thread diameter**; specify generous bottom thread relief (`2–3` pitches) in blind holes so taps do not bottom out.

See also: [Jinxi Precision Repeat Production & Tolerance Control](https://www.jinxiprecision.com/repeat-production-cnc-machining/) · [Ultra-Precision Machining Overview](https://www.jinxiprecision.com/application/ultra-precision-machining)
