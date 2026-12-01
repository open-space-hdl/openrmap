# OpenRMAP Roadmap

The development follows the plan of the [architecture](architecture.md) (section 11). This page tracks the state of
every module; a module is done when its verification report is written and its regression is green.

## Technology readiness

The RMAP Target is at **TRL 4** (tested on hardware in the laboratory) in the configuration that ran on hardware,
described below. The RMAP Initiator, the passthrough and every other configuration are at TRL 3 (fully verified by
simulation). The core has no flight heritage. The [TRL page](https://openspacehdl.org/trl/) explains what the levels
mean for an IP core.

### Evidence

Hardware test of the Open Space HDL reference system spfi_compress on the AMD VCK190 evaluation kit (Versal AI Core
XCVC1902), 2026-11-25, with OpenRMAP 0.1.2: 23 of 23 test cases passed against a commercial SpaceFibre interface,
which sent every RMAP command of the run to the Target; the device image met every timing constraint (worst negative
slack 0.529 ns at the system clock of 150 MHz, which clocks the core). In the system, `omap_core` uses 3935 LUTs and
3464 flip-flops. The system's hardware test plan and report are the evidence; they state which requirements of the
core each test case exercised. Version 1.0.0 has the HDL of 0.1.2 unchanged (sources, testbenches and Open Logic pin),
so the evidence applies to it.

### Scope of TRL 4

The configuration of the system: `omap_core` with the Target only (`Initiator_g`, `Passthrough_g` and `ExtAuth_g`
false), the packets carried on a SpaceFibre virtual channel through an N-Char bridge, the AXI4 master on the register
windows of the system. The functions on hardware are those of the RMAP target: write, read and verified commands
with authorisation, the error statuses of the target, ECC of its memories (single errors corrected in the three memory
channels, a double error detected in one).

The test exercised 43 of the 82 requirements of the core on hardware (Target 28 of 35, core 6 of 13, management 9
of 12). Every requirement is verified in simulation by the regression ([compliance matrix](compliance.md)).

### Not covered by TRL 4

These are verified by simulation only:

- the RMAP Initiator (18 requirements) and the passthrough of other protocols: the system has a Target only;
- packets that end with an EEP, and the cases that need one (the transport ends every packet with an EOP);
- the external authorisation interface, the interrupt, double errors in memory channels 1 and 2;
- a SpaceWire port as the transport;
- the requirements of the package.

### Next level

| Next level | What is needed | State |
| --- | --- | --- |
| TRL 4 for the Initiator | Hardware test of a reference system that contains the Initiator, against independent RMAP equipment | Open |
| TRL 5 | Radiation-tolerant target FPGA; single-event effects test (heavy-ion or proton beam) with the core in operation that confirms the single-event mitigation (ECC of the buffers, TMR, safe state machines) and quantifies the error rates (ECSS-E-HB-11A, Annex B, Table B-1); operation over the temperature range | Open |

## Modules

| Module | Blocks (architecture section 7) | Status |
| --- | --- | --- |
| `omap_pkg` | Common constants, RMAP CRC, register package | Done |
| `tb` (shared) | RMAP model, AXI memory model, AXI4-Stream and AXI4-Lite VVC wrappers | Done |
| `omap_target` | TG-1 to TG-5 (RMAP Target) | Done |
| `omap_initiator` | IN-1 to IN-3 (RMAP Initiator) | Done |
| `omap_mib` | MG-1, MG-2 (register file, EDAC monitor) | Done |
| `omap_core` | Core top level, CO-1, CO-2 | Done |

## Open items

| Item | State |
| --- | --- |
| Synthesis on a target device: resources and timing | Target configuration in the reference system spfi_compress: 3935 LUTs and 3464 flip-flops, timing met at 150 MHz on the XCVC1902. The other configurations are open; `tools/synth_vivado.py` runs the out-of-context flow with AMD Vivado, `lint/synth_check.py` checks the synthesizability of three node types with GHDL |
| Hardware test as part of a reference system of the family | Target: done in the reference system spfi_compress ([Technology readiness](#technology-readiness)). Open: the Initiator, the passthrough and a SpaceWire port as the transport |
| Double error in the write path | Open, no change planned. A double error in the write buffer of the Target or in the write data of the memory master is written to memory with the other data of the command, and the command ends with status 1; this also holds for verified writes, whose Data CRC is checked as the data enters the buffer. Two later solutions: byte enables for the write data of `olo_axi_master_full`, so that a byte with a double error is not written and the command writes partly; or, for verified writes, a pass of the buffered data through the ECC before the AXI write starts, so that the command writes all or nothing. The behaviour stays because it needs two upsets in the same byte during the short time the byte is buffered, and the Initiator sees status 1 and can repeat the write ([user guide, section 6](user_guide.md#6-protection-scope)) |
| Code coverage with QuestaSim | Done: [coverage.md](coverage.md) |
