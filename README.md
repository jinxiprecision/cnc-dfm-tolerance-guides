# CNC DFM & Tolerance Engineering Reference (`cnc-dfm-tolerance-guides`)

Vendor-neutral, shop-floor DFM and dimensional-control reference tables for mechanical engineers, sourcing leads, and supplier quality engineers (SQEs) designing CNC-machined metal and engineering-polymer parts.

Compiled and maintained by engineering teams at [Jinxi Precision](https://www.jinxiprecision.com/) (`Shanghai Jinxi Precision Machinery Co., Ltd.`, Est. 2006, Shanghai; **IATF 16949:2016** certified for manufacturing of metal machined parts, Clause 8.3 excluded).

## Repository Index

| File | Scope |
| :--- | :--- |
| [guides/01_iso2768_and_cnc_tolerance_guide.md](guides/01_iso2768_and_cnc_tolerance_guide.md) | ISO 2768-f/m/c/v general tolerances, practical CNC machining tiers down to `±0.003 mm` after drawing review, and `20 °C` thermal-expansion math |
| [data/iso2768_linear_tolerances.csv](data/iso2768_linear_tolerances.csv) / [JSON](data/iso2768_linear_tolerances.json) | Machine-readable ISO 2768-1 linear & angular tolerance lookup tables |
| [guides/02_anodizing_and_coating_allowance_matrix.md](guides/02_anodizing_and_coating_allowance_matrix.md) | Pre-plate allowances for Type II/III anodizing, electroless nickel, passivation, chromate, and zinc; masking & post-boring rules |
| [data/surface_finish_buildup_allowances.csv](data/surface_finish_buildup_allowances.csv) | Machine-readable buildup per side, OD/ID shift formulas, and fine-thread risk thresholds |
| [guides/03_ptfe_and_engineering_polymer_machining_dfm.md](guides/03_ptfe_and_engineering_polymer_machining_dfm.md) | Virgin vs. glass-filled PTFE, PEEK, and POM tolerances, thermal soak rules, and non-contact optical metrology |
| [guides/04_surface_roughness_ra_selection_and_cost.md](guides/04_surface_roughness_ra_selection_and_cost.md) | Selecting `Ra 3.2` to `Ra 0.4 μm`, cycle-time cost drivers, and tactile profilometer (`Mitutoyo SJ-410`) verification |
| [data/surface_roughness_ra_reference.csv](data/surface_roughness_ra_reference.csv) | Machine-readable Ra vs. Rz correspondence, applications, and finishing routes |
| [guides/05_npi_to_repeat_production_fai_checklist.md](guides/05_npi_to_repeat_production_fai_checklist.md) | 2D print release checklist, revision lock, Material Test Certificate (MTC), and dual-stage CMM + optical SPC workflow |

## Quick Rules That Prevent Most CNC Scrap

1. **Keep ultra-tight tolerances strictly on functional interfaces:** Apply `±0.003–0.015 mm` only to bearing bores, dowel holes, and datum sealing steps; default non-critical walls to `ISO 2768-m`.
2. **Account for surface-treatment buildup explicitly on 2D drawings:** State whether each critical bore applies **pre-plate** or **post-plate**, and specify silicone masking or post-coating line-boring on `H7` bores and `≤ M6` threads under Type III hardcoat.
3. **Standardize inspection temperature (`20 °C ± 1 °C`):** Across a `150 mm` span, a `7 °C` temperature delta shifts 6061 aluminum by `~0.025 mm` and virgin PTFE by `~0.14 mm`.
4. **Match metrology tool to material stiffness:** Use tactile bridge CMM for rigid metallic 3D datums and non-contact optical measurement for thin walls, multi-hole pitch, and soft fluoropolymers.

## Deeper Technical References

- [Custom Precision CNC Machining Capabilities](https://www.jinxiprecision.com/cnc-custom-processing-services/)
- [PTFE & Engineering Polymer CNC Machining Guide](https://www.jinxiprecision.com/ptfe-teflon-cnc-machining/)
- [Surface Roughness (Ra) Selection Guide](https://www.jinxiprecision.com/surface-roughness-ra-selection-a-practical-guide/)
- [Inspection & Quality Documentation Standards (CMM / Keyence IM-8000 / FAI)](https://www.jinxiprecision.com/cnc-inspection-documentation/)
- [Quality Documents & Sample-Level RoHS Compliance](https://www.jinxiprecision.com/quality-documents/)

## License

Released under the [MIT License](LICENSE) for engineering reuse and integration into internal DFM checklists.
