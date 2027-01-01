# Day 1: Open-Source EDA, OpenLANE Setup & PicoRV32A Synthesis

## Overview

In the first session of the OpenLANE Sky130 Workshop, I walked through the open-source ASIC implementation flow from RTL to GDSII, set up the `picorv32a` design inside OpenLane v1.0.2 (Docker on Ubuntu 22.04), and ran initial synthesis and floorplanning checks against the **Sky130A PDK (`sky130_fd_sc_hd`)**.

All logs, reports, and outputs documented below come from run **`RUN_2027.01.01_05.24.13`**.

---

## Core Concepts Covered

### Why Open-Source EDA Matters (and Current Gaps)
Open-source EDA lowers the barrier to learning chip design, though real-world adoption still faces three key hurdles:
- **Tool Qualification:** Verifying that open-source tools generate silicon-accurate results.
- **Tool Calibration:** Tuning configurations and corners to match foundry PDKs reliably.
- **Missing Pieces:** Bridging gaps where commercial flows still have more mature signoff utilities.

### From Software Stack to Silicon Layout
We looked at how high-level application software connects through system software down to physical hardware blocks, and how the **RTL-to-GDSII** pipeline translates digital hardware descriptions into manufacturable layouts:

1. **RTL Description** → Behavioral hardware model (Verilog)
2. **Logic Synthesis** → Gate-level netlist mapped to standard cells (Yosys)
3. **Floorplanning** → Core area, die size, and macro/pin layout
4. **Placement** → Placing standard cells inside the core
5. **Clock Tree Synthesis (CTS)** → Balanced clock distribution
6. **Routing** → Physical metal interconnections (TritonRoute)
7. **Signoff & Verification** → DRC, LVS, and Static Timing Analysis (Magic, Netgen, OpenSTA)
8. **GDSII Tapeout File** → Final layout database for fabrication

---

## Hands-On: Navigating OpenLANE & Inspecting `picorv32a`

### Workspace Navigation
```bash
pwd
ls -ltr
cd ~/Desktop/work/tools/openlane_working_dir/openlane/designs/picorv32a/
ls -ltr
```

### 1. Design Entry Configuration (`config.tcl`)
Defines the top-level module name, RTL/SDC source paths, clock port (`clk`), and initial target clock period (`5.000` ns).

```bash
less ~/Desktop/work/tools/openlane_working_dir/openlane/designs/picorv32a/config.tcl
```
<img width="955" height="910" alt="picorv32a_config" src="https://github.com/user-attachments/assets/2f803495-9564-4aff-aeeb-c412822e6fc3" />

### 2. Sky130 Standard Cell Library Overrides (`sky130A_sky130_fd_sc_hd_config.tcl`)
Sets technology-specific constraints for the high-density library, including `GLB_RT_ADJUSTMENT` (`0.1`), `SYNTH_MAX_FANOUT` (`6`), `CLOCK_PERIOD` (`24.73` ns), `FP_CORE_UTIL` (`35`), and `PL_TARGET_DENSITY`.

```bash
less ~/Desktop/work/tools/openlane_working_dir/openlane/designs/picorv32a/sky130A_sky130_fd_sc_hd_config.tcl
```


<img width="955" height="910" alt="sky130A_sky130_fd_sc_hd_config" src="https://github.com/user-attachments/assets/562f45e1-ab25-447f-baae-b1134fe7302c" />

### 3. Technology & Physical Views (`merged.nom.lef`)
OpenLane v1.0.2 merges technology and cell LEF files into nominal (`merged.nom.lef`), minimum (`merged.min.lef`), and maximum (`merged.max.lef`) corners. From the nominal LEF header:
- **LEF Version:** `5.7`
- **Manufacturing Grid:** `0.005` µm
- **Database Units:** `1000` per micron
- **Core Site (`unithd`):** `0.46 × 2.72` µm (single-height high-density)

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane/designs/picorv32a/runs/RUN_2027.01.01_05.24.13/tmp
ls -ltr
less merged.nom.lef
```


<img width="955" height="910" alt="picorv32a_merged_lef_file" src="https://github.com/user-attachments/assets/c04fc423-3867-446d-ab6e-4ef59e288e27" />

### 4. Resolved Run Settings (`runs/.../config.tcl`)
After launching a run, OpenLane snapshots all effective environment variables—PDK paths, CTS settings, TritonRoute options, decap/diode cells, and clock period (`24.73` ns)—inside the run folder.

```bash
less ~/Desktop/work/tools/openlane_working_dir/openlane/designs/picorv32a/runs/RUN_2027.01.01_05.24.13/config.tcl
```
<img width="955" height="910" alt="picorv32a_run_config_tcl" src="https://github.com/user-attachments/assets/63932d33-795f-444a-b355-6319b5b75bc6" />


---

## Synthesis & Floorplan Results (`RUN_2027.01.01_05.24.13`)

Inside the OpenLane interactive Tcl shell (`%`), both `run_synthesis` and `run_floorplan` completed cleanly.

### Gate-Level Netlist (`picorv32a.v`)
Synthesized with **Yosys `0.30+48`**, mapping RTL logic onto `sky130_fd_sc_hd` cells and internal nets.

```bash
less ~/Desktop/work/tools/openlane_working_dir/openlane/designs/picorv32a/runs/RUN_2027.01.01_05.24.13/results/synthesis/picorv32a.v
```


<img width="955" height="910" alt="picorv32a_synthesis_netlist_verilog" src="https://github.com/user-attachments/assets/c63445c3-fc81-4f0c-b078-1b6ac00585e8" />


### Area & Cell Breakdown (`1-synthesis.AREA_0.stat.rpt`)
```tcl
exec cat /openLANE_flow/designs/picorv32a/runs/RUN_2027.01.01_05.24.13/reports/synthesis/1-synthesis.AREA_0.stat.rpt
```

| Parameter | Measured Value |
| :--- | :--- |
| **Total Wires** | 16,605 (16,987 wire bits) |
| **Public Wires** | 1,475 (1,857 wire bits) |
| **Total Cells** | 16,885 |
| **D Flip-Flops (`sky130_fd_sc_hd__dfxtp_2`)** | 1,613 |
| **Buffers (`buf_1` / `buf_2`)** | 3,356 / 24 |
| **Synthesized Area** | 165,052.05 µm² |
| **Floorplan Dimensions** | 686.32 µm × 685.44 µm |


<img width="955" height="910" alt="picorv32a_synthesis_stats" src="https://github.com/user-attachments/assets/df4b9e36-708c-46f0-9d55-2df19f307908" />


### Hold Timing Check (`2-sta.log`)
OpenSTA ran timing checks at the **Typical Corner**. For the inspected min-delay (hold) path:
- **Startpoint:** `_31049_` (`clk` rising edge)
- **Endpoint:** `_31050_` (`clk` rising edge)
- **Data Arrival Time:** `0.40`
- **Data Required Time:** `0.24`
- **Hold Slack:** `0.16` (**MET**)

```bash
less ~/Desktop/work/tools/openlane_working_dir/openlane/designs/picorv32a/runs/RUN_2027.01.01_05.24.13/logs/synthesis/2-sta.log
```
<img width="955" height="910" alt="picorv32a_synthesis_timing_report" src="https://github.com/user-attachments/assets/4c81f9d5-6f36-4567-8a9a-0038352c8784" />


### Run Output Directory Layout
OpenLane groups artifacts under `results/`, `reports/`, `logs/`, and `tmp/`, alongside `config.tcl`, `openlane.log`, `cmds.log`, `warnings.log`, `runtime.yaml`, `OPENLANE_COMMIT`, and `PDK_SOURCES`.

```bash
ls -ltr ~/Desktop/work/tools/openlane_working_dir/openlane/designs/picorv32a/runs/RUN_2027.01.01_05.24.13/
```

<img width="955" height="910" alt="openlane_run_results_reports_dirs" src="https://github.com/user-attachments/assets/1b419e41-5a35-49b6-8ce2-d63fc8c3ecf4" />

---

## Linux Quick Reference Used Today

| Command | What It Does |
| :--- | :--- |
| `pwd` | Shows the current directory path |
| `ls -ltr` | Lists files with details, oldest to newest |
| `cd` | Moves into another directory |
| `cat` / `less` | Prints a file or scrolls through it page by page (`q` to exit) |
| `head -n <N>` | Displays the first `N` lines of a file |
| `find` / `grep` | Searches for files or text patterns |

---

## Day 1 Takeaways
- Got comfortable running OpenLane inside Docker (`/openLANE_flow` mount) and locating design vs. run-level configs.
- Learned how `merged.nom.lef`, `.sdc` constraints, and `sky130_fd_sc_hd` overrides feed into synthesis and floorplanning.
- Verified a clean `picorv32a` synthesis run (**16,885** cells, **165,052.05 µm²**, **0.16** hold slack MET).

**Next up:** Day 2 — Good Floorplan vs. Bad Floorplan & Library Cells.
