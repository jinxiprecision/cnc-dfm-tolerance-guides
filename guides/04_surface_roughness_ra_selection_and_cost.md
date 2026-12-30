# Surface Roughness (`Ra`) Selection & Cost Optimization Guide

Calling out `Ra 0.8 μm` or `Ra 0.4 μm` globally in a drawing title block when only one sealing groove requires it can double CNC machining time or force secondary grinding on non-functional walls.

## Roughness Tier Comparison (`ISO 4287 / ISO 21920`)

| `Ra` (`μm`) | `Ra` (`μin`) | Typical Process Route | Relative Cost | Where to Use It |
| :---: | :---: | :--- | :---: | :--- |
| **`Ra 3.2`** | `125` | Standard CNC milling/turning *(default finish)* | `1.0×` | Structural brackets, housings, clearance pockets, heat sinks |
| **`Ra 1.6`** | `63` | Tighter feed/rev + stepover, sharp finishing tool | `1.25–1.4×` | Gasketed flanges, precision mounting plates, lightly stressed faces |
| **`Ra 0.8`** | `32` | Wiper-geometry turning insert / light spring finish | `1.6–2.0×` | Static/dynamic O-ring glands, hydraulic valve seats, waveguide faces |
| **`Ra 0.4`** | `16` | Precision OD/surface grinding, honing, or lapping | `2.2–3.5×+` | Rotary seal shaft journals, precision dowel pins, bearing seats |

## Drawing & Inspection Best Practices

1. **Apply Finer `Ra` Symbol Callouts Locally:** Set title-block default finish to `Ra 3.2 μm`, and place `Ra 0.8` or `Ra 0.4` symbols strictly on sealing grooves or seal lands.
2. **Mind Anodize Growth Direction on Roughness:** Type III hardcoat anodizing adds micro-nodular surface texture; if a housing needs `Ra 0.4–0.8 μm` sliding seal smoothness after hardcoat, specify **post-anodize lapping/honing** on that bore rather than trying to mill `Ra 0.2` raw aluminum.
3. **Verify Quantitatively (`Mitutoyo SJ-410` or equivalent):** Always note probe cutoff length (`λc = 0.8 mm` for `Ra 0.1–2.0 μm`) and lay direction relative to shaft axis on critical sealing diameters.

See also: [Practical Guide to Surface Roughness Ra Selection](https://www.jinxiprecision.com/surface-roughness-ra-selection-a-practical-guide/)
