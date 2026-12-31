# VVER-1200 Hot Leg vs Cold Leg LOCA with Station Blackout (PCTRAN)

Group project, Khulna University of Engineering & Technology (KUET), April 2026.

## Objective
Compare how break size and break location affect a loss of coolant accident (LOCA) combined with station blackout (SBO), with active and passive ECCS unavailable.

## Setup
| Item | Value |
|---|---|
| Simulator | PCTRAN VVER-1200 |
| Initial state | 100% power, beginning of cycle |
| Break sizes | 1200 cm², 12350 cm² |
| Break locations | Hot leg, cold leg |
| Accident start | t = 10 s |
| Simulated time | 300 s |

## Key results
| Case | Peak fuel temp (°C) | Peak cladding temp (°C) | Core melt onset |
|---|---|---|---|
| Hot leg, 1200 cm² | 1800.8 | 613.1 | None within 300 s |
| Cold leg, 1200 cm² | 1800.7 | 610.9 | None within 300 s |
| Hot leg, 12350 cm² | 2226.7 | 661.1 | 39 s |
| Cold leg, 12350 cm² | 2226.7 | 650.3 | 35 s |

- Break size had a much larger effect on severity than break location.
- For the large break, the cold leg case reached melt onset 4 s earlier (simulation time).

## Limitations
PCTRAN is a simplified, lumped-parameter simulator. Only two break sizes and 300 s were simulated, and the results are not validated against a system code or plant data. They are for learning, not safety assessment.

## Authors
Dilshad Sultana, Jyoti Prokash Mondal, Md Hasibul Hassan Joy, Sudipta Das, Hasibul Islam Shawon, Monzur Mahmud

Supervisors: Shohagh Hossain, Golam Sharoar Fahim

## My contribution

My contributions to this group project included:
- Running the PCTRAN simulations for the assigned LOCA/SBO cases.
- Preparing visualizations and generating graphs from the simulation results.
- Writing the conclusion section of the project report.
- Presenting the project work and findings to the course instructors.
