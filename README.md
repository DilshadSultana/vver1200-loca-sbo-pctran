# VVER-1200 Hot-Leg and Cold-Leg LOCA with Station Blackout — PCTRAN

**Project type:** Group coursework project  
**Institution:** Khulna University of Engineering & Technology (KUET)  
**Date:** April 2026  
**Simulator:** PCTRAN VVER-1200

## Objective

The project compares the effects of break size and break location in selected loss-of-coolant accident (LOCA) cases combined with station blackout (SBO), with active and passive emergency core cooling system (ECCS) unavailable in the modelled scenarios.

## Simulation setup

| Parameter | Modelled condition |
|---|---|
| Initial state | 100% power, beginning of cycle |
| Break sizes | 1,200 cm² and 12,350 cm² |
| Break locations | Hot leg and cold leg |
| Accident start | 10 s |
| Simulated duration | 300 s |

## Results reported in the group project

The values below are transcribed from the group's submitted results. They are not independently re-simulated or validated in this repository.

| Case | Peak fuel temperature (°C) | Peak cladding temperature (°C) | Reported core-melt onset |
|---|---:|---:|---|
| Hot leg, 1,200 cm² | 1800.8 | 613.1 | None within 300 s |
| Cold leg, 1,200 cm² | 1800.7 | 610.9 | None within 300 s |
| Hot leg, 12,350 cm² | 2226.7 | 661.1 | 39 s |
| Cold leg, 12,350 cm² | 2226.7 | 650.3 | 35 s |

Within these reported cases, break size had a larger effect on the reported response than break location. For the large-break cases, the reported melt-onset time for the cold-leg case was 4 s earlier than for the hot-leg case. These observations are limited to the listed PCTRAN scenarios.

## Repository contents

```text
README.md
figures/
  Doc1.docx
presentation/
  final presenattion.pptx
report/
  Group_1.docx
results/
  Result_and_Discussion.pdf
  summary.csv
```

The original filenames are retained to avoid breaking references to the supplied files. The presentation filename contains a spelling error; it is listed as supplied and can be renamed in a later housekeeping pass.

## My contribution

My contribution to this group project included:
- Running the assigned PCTRAN LOCA/SBO simulation cases.
- Preparing visualizations and graphs from the simulation results.
- Writing the conclusion section of the group report.
- Presenting the project and its findings to the course instructors.

The project was completed collaboratively. The results and report should not be interpreted as solely authored individual research.

## Limitations

PCTRAN is a simplified, lumped-parameter simulator. The project covers two break sizes, two break locations and a 300 s simulation period. The results have not been validated against plant measurements or an independent system code. They are coursework results and should not be used as a plant safety assessment.

## Files and evidence

The repository includes the group's report, presentation, results PDF and summary CSV. The reported values above should be checked against those source files before reuse in any publication or independent analysis.
