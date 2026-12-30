# NPI-to-Repeat-Production & First Article Inspection (FAI) Checklist

Bridging from 5–10 prototype pieces to 50–500 piece repeat OEM batches succeeds when engineering data, material traceability, and inspection methodology stay locked across every lot.

---

## 1. Pre-RFQ Drawing Release Package

- [ ] **Paired 3D + 2D Files:** Supply native neutral 3D (`STEP` / `IGES` / `X_T`) alongside a **2D PDF** carrying title-block tolerances (`ISO 2768-m`), datum scheme (`A / B / C`), thread callouts, surface finish `Ra`, and explicit pre-/post-coating rules.
- [ ] **Single Master Revision ID:** Match filename, title block, and RFQ email revision code (e.g., `Rev C`) to prevent old prototype revisions entering Lot #2 tooling.
- [ ] **Critical-to-Quality (CTQ) Flagging:** Bubble or mark the top 3–8 mating dimensions requiring `100%` or SPC batch charting during production.

## 2. Prototype vs. Repeat-Batch Control Gates

| Control Gate | Prototype Stage (`1–10 pcs`) | Repeat Bridge / Lot #2+ (`25–500 pcs`) |
| :--- | :--- | :--- |
| **Material Lot Traceability** | Alloy verification & mill spec confirmation | Heat/batch **Material Test Certificate (EN 10204 3.1 MTC)** linked to PO |
| **Process Routing** | DFM check + verified CNC setup sheet | **Frozen CAM program, fixture sketch, & tool-offset sheet** (no silent supplier swaps) |
| **Dimensional Metrology** | Full-feature CMM / optical FAI balloon report | Paired **Bridge CMM** (3D datums) + **Optical Instant SPC** (high-speed multi-part check) |
| **Surface Coating Verification** | Coupon & post-plate visual/thickness check | Pre-plate CMM baseline + Post-plate eddy-current & CMM correlation log |
| **Compliance Documentation** | Process / inspection sheet as requested | Dimensional FAI report, MTC, CoC, and on-request **RoHS 2.0** batch verification |

## 3. Repeat-Batch Supplier Questions Worth Asking Up Front

1. *"Are all prototypes and repeat production machined on the same in-house equipment (e.g., Haas/FANUC machining centers, Tsugami/Citizen Swiss lathes) without unapproved subcontracting?"*
2. *"How are 2D print revisions locked between PO #1 and PO #5 if a minor chamfer or thread depth updates?"*
3. *"For tight anodized housings, will you report both pre-plate CMM and post-plate CMM/eddy-current readings on the FAI sheet?"*

Reference Quality & Inspection Framework: [Jinxi Precision Inspection & Quality Documentation](https://www.jinxiprecision.com/cnc-inspection-documentation/) · [NPI Bridge Manufacturing IATF 16949 Checklist](https://www.jinxiprecision.com/npi-bridge-manufacturing-china-iatf-16949-checklist/) · [Quality Documents Portal](https://www.jinxiprecision.com/quality-documents/)
