# 8-bit Counter — RTL-to-GDSII Physical Design (OpenLane / SKY130)

A complete ASIC physical design implementation of an 8-bit synchronous up-counter,
taken from RTL through to a fully signed-off GDSII layout using the open-source
OpenLane flow and the SkyWater SKY130 process design kit — achieving a completely
clean signoff with zero violations of any kind.

## Overview

| | |
|---|---|
| **Design** | 8-bit synchronous up-counter with synchronous reset |
| **Flow** | OpenLane (Yosys synthesis → OpenROAD PnR → Magic/KLayout signoff) |
| **PDK** | SkyWater SKY130 (130nm open-source PDK) |
| **Synthesis cell count** | 30 standard cells |
| **Die area** | 0.00242 mm² |
| **Core utilization** | 39.5% |
| **Critical path** | 0.95 ns |
| **Target clock** | 100 MHz (10ns period) |
| **Timing result** | 0 setup violations, 0 hold violations (WNS = 0.0, TNS = 0.0) |
| **Routing/DRC/antenna violations** | 0 across every category checked |

## Repository structure

```
├── src/
│   └── counter.v              # 8-bit counter RTL
├── config/
│   └── config.json            # OpenLane configuration
├── layout/
│   └── counter_layout.png     # Final signed-off layout
├── logs/
│   └── metrics.csv            # Full OpenLane metrics report
└── README.md
```

## Flow stages completed
- [x] RTL synthesis (Yosys) — 0 linter errors, 0 warnings
- [x] Floorplanning, IO placement, tap/decap insertion, PDN generation
- [x] Global and detailed placement
- [x] Clock Tree Synthesis (CTS)
- [x] Global and detailed routing — 0 DRC violations
- [x] Multi-corner Static Timing Analysis (min/max/nominal)
- [x] GDSII streamout (Magic + KLayout, cross-checked with 0 XOR differences)
- [x] DRC, LVS, antenna rule checking (0 pin and 0 net antenna violations), IR drop analysis

## Final layout

![8-bit Counter Layout](layout/counter_layout.png)

## Why this started as a 4-bit counter, and became 8-bit

This design began as a 4-bit counter. Across three separate attempts at getting a
4-bit version through the floorplanning stage, the flow consistently failed at PDN
(power distribution network) generation with the same class of error:

```
[ERROR PDN-0175] Pitch X is too small for, must be atleast 6.6000
```

This is a known, documented OpenLane behavior for very small designs: the floorplan
for a 4-bit counter is tiny (around 20×20 microns), and the power grid generator
cannot fit valid strap spacing into an area that small, regardless of utilization
or explicit pitch settings — I tried raising `FP_CORE_UTIL`, explicitly setting
`FP_PDN_VPITCH`/`FP_PDN_HPITCH`, and adjusting `DIE_AREA` directly, and the error
persisted across all three attempts with only the exact pitch number changing.

Rather than continue tuning floorplan parameters on a design that was fundamentally
too small for the power grid's minimum spacing requirements, I widened the design
to 8 bits. This gave synthesis more cells to place (30 vs. roughly a dozen),
producing a floorplan large enough (33.12 × 32.64 microns) for the PDN generator to
work correctly on the first attempt — and the flow then completed cleanly through
every remaining stage with zero violations.

## Challenges and how I solved them

**PDN pitch failures on an undersized floorplan.** Documented above — the real fix
wasn't a config tweak, it was recognizing that the design itself was too small for
the power grid's physical constraints, and that widening it was a more reliable
solution than continuing to guess at pitch/utilization values.

**Generating a layout preview without a GUI.** Same approach used across this and
my other OpenLane-based projects: KLayout's headless batch mode
(`klayout -zz -r script.py`) with a short Python script using the `pya` API to load
the GDS and export a PNG directly, avoiding the need for X11/display forwarding
inside WSL/Docker.

## How to run

```bash
# Place counter.v under designs/counter/src/ in your OpenLane installation
# Copy config.json to designs/counter/config.json
cd OpenLane
make mount
./flow.tcl -design counter
```

## References
- OpenLane: https://github.com/The-OpenROAD-Project/OpenLane
- SKY130 PDK: https://github.com/google/skywater-pdk

## Author
Saurabh Manerikar — [LinkedIn](https://linkedin.com/in/saurabh-manerikar7b1815263)
