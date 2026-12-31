[![GDS](https://github.com/Khush-patel-10/ttihp27a-nanofabric/actions/workflows/gds.yaml/badge.svg?branch=main)](https://github.com/Khush-patel-10/ttihp27a-nanofabric/actions/workflows/gds.yaml)
[![Docs](https://github.com/Khush-patel-10/ttihp27a-nanofabric/actions/workflows/docs.yaml/badge.svg?branch=main)](https://github.com/Khush-patel-10/ttihp27a-nanofabric/actions/workflows/docs.yaml)
[![Test](https://github.com/Khush-patel-10/ttihp27a-nanofabric/actions/workflows/test.yaml/badge.svg?branch=main)](https://github.com/Khush-patel-10/ttihp27a-nanofabric/actions/workflows/test.yaml)
# NanoFabric V2

NanoFabric is a two-router network-on-chip for one Tiny Tapeout IHP SG13CMOS5L tile. It lets an external traffic generator compare arbitration policies, measure congestion and exercise backpressure through 24 GPIOs. Both endpoints can inject and receive a flit on the same clock.

This is the **ttihp27a fabrication repository**. The [NanoFabric development repository](https://github.com/Khush-patel-10/NanoFabric) holds the design history, prior experiments and engineering reports. All source and test dependencies specific to this design are included here.

**Submission candidate** — corrected Phase 7K, top module `tt_um_nanofabric_v2`. The [hosted implementation](https://github.com/Khush-patel-10/NanoFabric/actions/runs/52758820621) passed GDS, precheck, functional gate-level simulation and viewer jobs. Shuttle acceptance, fabrication and silicon measurements are pending.

[Board quick start](docs/info.md) · [Architecture](docs/v2/architecture.md) · [GPIO and registers](docs/v2/link.md) · [Physical results](docs/physical_readiness.md) · [Verification](docs/v2/verification.md)

## Architecture

<img width="1362" height="1155" alt="NanoFabric V2 Router Architecture" src="https://github.com/user-attachments/assets/c14bf8ce-c28f-4d55-8e4d-81d7b1b9d479" />



- Each router has two physical inputs, two outputs and one FIFO slot per input VC. Packets stay ordered within a source, destination and VC. Independent VC ownership allows flit interleaving between VCs.
- Router A supports round robin, weighted round robin, programmable strict priority and adaptive scheduling with aging. Router B uses round robin. Software can select one or two VCs and one or two external credits per output VC after draining the network.
- Each internal direction has one credit per VC. A guaranteed downstream pop can fund a replacement on the same edge. External returns become usable on a later data edge.
- Four programmable watchdogs monitor one of two groups of four credit banks. Sticky status reports timeouts, protocol faults, allocation conflicts and internal credit inconsistencies. A cycle counter and **one** selectable event counter measure 16 event types. Both counters are eight bits with sticky wrap flags.

## Pins and packets

Drive a shared clock and synchronous active-low reset. Each nibble of `ui_in` or `uo_out` carries a VC tag and a three-bit flit. Lane 0 uses the low nibble. The header is `{destination, payload_length[1:0]}`, followed by zero to three payload flits. Each flit repeats its VC tag. Destination 0 is endpoint 0 and destination 1 is endpoint 1.

Drive `uio[3:0]` for offers and credit returns. Sample `uio[5:4]` for acceptance and `uio[7:6]` for transmitted flits. With both operations idle, nonzero `ui_in[7:6]` selects a management cycle. See the [pin-level examples](docs/info.md) before driving the interface.

## Performance and physical implementation

| Traffic in RTL simulation | Minimum latency | Sustained aggregate rate |
|---|---:|---:|
| Concurrent local delivery | 1 clock | 2 flits/clock |
| Bidirectional remote, fixed VC0 or fixed VC1 | 2 clocks | 2 flits/clock |
| Bidirectional remote, alternating VCs | 2 clocks | 2 flits/clock |

Latency runs from input acceptance to output transfer. These [stream tests](https://github.com/Khush-patel-10/NanoFabric/tree/88859446ff5fbf4c720387bf0625ad413e960d4c/reports/v2/phase7g/) use both directions, two external credits per bank, next-edge returns and uninterrupted service. At the 50 MHz constraint, two flits per clock correspond to 300 Mbit/s of flit data including headers, or at most 225 Mbit/s of payload with three payloads per packet. Management, contention and delayed returns reduce these rates.

| Hosted physical implementation, run 52758820621 | Result |
|---|---:|
| Process / footprint / clock constraint | IHP SG13CMOS5L 130 nm / 1×1 / 20 ns |
| Core / standard cells excluding fillers | 28,941.50 / 27,555.30 µm² |
| Core utilization | 95.21% |
| Physical cells / flip-flops | 1,972 / 164 |
| Worst setup / hold slack | +2.7206 / +0.1127 ns |
| DRC, LVS, antenna, functional GLS, precheck | Pass |

These results describe the frozen routed design. They provide no measured silicon frequency or power data.

## Reproduce the checks

From the repository root, use an existing environment with GNU Make, Icarus Verilog and the Cocotb version in [test/requirements.txt](test/requirements.txt).

```sh
sha256sum -c docs/v2/submission.sha256
make -C test SIM=icarus GATES=no
```

The GPIO regression uses independent Python models and packet checks. The hosted gate-level job uses the same test with the generated netlist and IHP models. See the [test instructions](test/README.md) for prerequisites and the [verification guide](docs/v2/verification.md) for coverage. The recorded run belongs to the development repository. Verify the new commit in this repository's Actions tab before submission.

## Repository guide

| Path | Purpose |
|---|---|
| [info.yaml](info.yaml), [src/](src/), [.github/workflows/gds.yaml](.github/workflows/gds.yaml) | Ordered submission manifest, frozen sources, physical configuration and hosted checks |
| [docs/info.md](docs/info.md), [docs/v2/](docs/v2/) | Tiny Tapeout datasheet and engineering guides |
| [test/](test/), [verification/](verification/) | Hosted harness, Cocotb network regression and independent models |

Only the seven files listed in `info.yaml` feed synthesis.

## Planned silicon validation

Start with a slow shared clock and the datasheet packet examples. Use an FPGA or microcontroller to emulate both receivers, log handshakes, vary credit latency and compare packet traces with the Python model. Measure latency, throughput, fairness and watchdog responses before increasing the clock. Comprehensive UVM, timing-annotated GLS and post-silicon validation remain outside the completed checks.

## License and provenance

This repository retains the [Apache License 2.0](LICENSE) from the [Tiny Tapeout IHP Verilog template](https://github.com/TinyTapeout/ttihp-verilog-template). NanoFabric replaces the example design, metadata, documentation and simulation harness. The original SG13G2 physical baseline comes from the [validated source revision](https://github.com/Khush-patel-10/NanoFabric/tree/88859446ff5fbf4c720387bf0625ad413e960d4c/). The template documentation and RTL test workflows were adapted for SG13CMOS5L and Cocotb 1.8.0. The IHP PDK and simulator libraries are supplied separately by the hosted environment.

## Manufacturing PDK migration

The original Phase 7K physical implementation was validated
using IHP SG13G2. The fabrication target is now IHP SG13CMOS5L
for shuttle compatibility.

The frozen RTL architecture is unchanged. Previously reported
SG13G2 physical metrics are historical baseline results and
must not be interpreted as SG13CMOS5L signoff results.
Fresh physical implementation and signoff are required.
