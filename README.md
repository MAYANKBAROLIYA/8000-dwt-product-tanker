# 8,000 DWT Coastal Product Tanker — Preliminary Design

**OE3016 Ship Design | Department of Ocean Engineering | IIT Madras | Academic Year 2026**

A preliminary academic basic-design study for an 8,000 t deadweight coastal petroleum-product tanker operating on the Mumbai–Kandla route, with loaded outbound service and ballast return.

> **Design status:** Preliminary academic design only. This repository is not a class-approved, flag-approved, shipyard-issued or construction-ready design. Open engineering and statutory verification items are listed below and in the report.

## Principal particulars

| Parameter | Design value |
|---|---:|
| Deadweight | 8,000 t |
| Length between perpendiculars | 107.50 m |
| Moulded breadth | 19.20 m |
| Moulded depth | 9.50 m |
| Scantling draught | 7.00 m |
| Block coefficient | 0.7843 |
| Service speed | 12.5 kn |
| Propulsion | Single screw, geared low-speed diesel |
| Selected propeller diameter | 4.476 m |
| Selected engine MCR in final matching sheet | 2,971.5 kW |

## Project scope

The study brings together the following preliminary design activities:

- Parent-ship data collection and trend/regression checks for principal dimensions.
- Preliminary principal-dimension selection and six iterations of sectional-area-curve development.
- Guldhammer–Harvald calm-water resistance estimation and preliminary effective-power calculation.
- Single-screw propeller selection and a later propeller–engine matching calculation.
- Preliminary general arrangement, six cargo tanks, ballast spaces and service-tank capacities.
- Type A freeboard and minimum bow-height assessment as provisionally treated in the source study.
- Preliminary midship plate/stiffener sizing and longitudinal-section strength check.
- Lightship/deadweight build-up, weight–displacement closure and operating-condition GM estimates.

## Key reported results

| Item | Reported result |
|---|---:|
| Total resistance estimate | 220.03 kN |
| Effective power estimate | 1,414.8 kW |
| Final propeller–engine matching service point | 2,104.8 kW |
| Weight–displacement difference | −2.73% |
| Required / available summer freeboard | 1.673 m / 2.510 m |
| Preliminary bow height | 4.810 m |
| Minimum GM among listed operating cases | 1.164 m |
| Combined longitudinal bending stress | 127.13 N/mm² vs. 175 N/mm² course allowable |

These values are reported from the supplied academic report and calculation workbook. They are preliminary calculation outputs, not independent class or model-test validation.

## Repository contents

```text
report/
  8000_DWT_Coastal_Product_Tanker_Preliminary_Design_Report.pdf
  8000_DWT_Coastal_Product_Tanker_Preliminary_Design_Report.docx
  figures/                         Selected figures used in the revised report

calculations/
  OE3016_Ship_Design_Calculations.xlsx   Original calculation workbook

cad/
  preliminary_tanker_hull.3dm      Current preliminary Rhino hull model
  README.md                        CAD model status and open items

drawings/
  README.md                        Status of separate editable GA drawing

source/
  Original_OE3016_Design_Report.pdf Original 25-page academic report
```

## CAD and drawing status

The Rhino `.3dm` file is included as the current preliminary hull model. The model has **not** been represented as a final faired or fully integrated ship model. The designer has identified these outstanding items:

1. The Rhino model does not yet contain the poop and forecastle as complete 3D superstructure geometry.
2. The run, parallel-body and aft-body segmentation in the current model differs from the workbook/sectional-area-curve design basis and must be reconciled.
3. The target longitudinal segments are `LR = 25.75 m`, `LP = 61.82 m`, `LE = 19.93 m`. The retained Iteration 6 values are `LR = 25.72 m`, `LP = 61.85 m`, `LE = 19.93 m`.
4. The current Rhino geometry should be checked against the principal dimensions, displacement and LCB before it is used as the final hydrostatic or CFD model.

A preliminary GA profile/main-deck plan and tank-capacity drawing are already reproduced in the revised report and the original source report. A separate editable AutoCAD GA `.dwg` was not part of the uploaded files and can be added in a later commit.

## Calculation items retained for reconciliation

- The early propulsion calculation sheet reports `PD = 1,763 kW` and `NCR/MCR = 2,225.5/2,618.3 kW`. The later propeller–engine matching sheet records a `2,104.8 kW` service matching point and `NCR/MCR = 2,525.8/2,971.5 kW`. Both calculation stages are retained as given in the source; the power chain and final engine selection require reconciliation before design freeze.
- Iteration 5 gives the closer displacement and prismatic-coefficient match. Iteration 6 is retained because it gives the closest LCB match. The report records the residuals rather than describing the final curve as an exact match.
- The freeboard calculation provisionally uses a Type A treatment. Applicability and statutory interpretation require confirmation against the final design and governing rules.

## Further verification required

- Complete the hull model, add the end superstructures and reconcile its lines/sectional geometry with the workbook.
- Add the standalone editable AutoCAD GA drawing.
- Complete a full intact-stability assessment and statutory damage-stability/subdivision calculation. The adjacent-compartment spacing plot is only a geometric screening check.
- Complete detailed class-rule scantling, buckling, fatigue, direct-strength, local-load and global hull-girder assessments.
- Confirm the propeller–engine power chain, maker selection, cavitation, vibration, shaft alignment and propeller–hull interaction.
- Confirm freeboard/type assumptions and all applicable flag/class/statutory requirements.

## Files and provenance

The calculation workbook, Rhino model and original report are included as the source files supplied for this portfolio package. The revised report reorganises and explains the supplied design material; it flags open items rather than silently changing or reconciling source values.

**Prepared by:** Mayank Baroliya | B.Tech, Naval Architecture and Ocean Engineering | IIT Madras
