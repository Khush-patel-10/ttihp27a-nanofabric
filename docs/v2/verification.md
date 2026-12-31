# NanoFabric V2 verification

## Corrected Phase 7K

The [hosted bench](../../test/) runs [test_network.network](../../verification/unit/v2/test_network.py) through the Tiny Tapeout pins. Python models track packet boundaries, queue order, reservations and receiver credits. Directed cases exercise eight paths including VC identity, concurrent service, same-edge replacement, stalls, resets, four policies, configuration, watchdog selection, error status and all 16 PMU events. Seeds 11 and 29 contribute 704 packets and 1,760 flits across the randomized intervals.

[Historical SG13G2 run 52758820621](https://github.com/Khush-patel-10/NanoFabric/actions/runs/52758820621) passed the functional gate-level network test through 169,440 ns. The corrected [watchdog reset](https://github.com/Khush-patel-10/NanoFabric/tree/88859446ff5fbf4c720387bf0625ad413e960d4c/reports/v2/phase7k-fix/) gives reset and rearm explicit priority. The 0x85 read at 3,330 ns passed with the original four-state checks. The [credit checker report](https://github.com/Khush-patel-10/NanoFabric/tree/88859446ff5fbf4c720387bf0625ad413e960d4c/reports/v2/phase7k/) describes separate RTL fault injection. The pin test cannot force arbitrary internal faults.

### Reproduction

- From the repository root use `make -C test SIM=icarus GATES=no` in a Cocotb 1.8.0 environment with Icarus and GNU Make. The hosted job supplies the generated netlist and standard-cell models for functional GLS. See [test instructions](../../test/README.md).
- To reproduce functional GLS, push the intended commit to this repository. The ttihp27a workflow must build a fresh SG13CMOS5L netlist and run it against the matching models selected by the generated `pdk.json`. Check the job conclusion, the `test_network.network` result and the commit ID in the submission artifact. The standalone RTL job and gate-level job exercise the same GPIO test.

Comprehensive coverage closure, UVM and timing-annotated gate simulation have not been completed. No silicon results are available. For board validation use the [datasheet sequences](../info.md), log rising-edge handshakes per VC, replay them against the packet ledger and vary receiver latency before sweeping clock rate.
