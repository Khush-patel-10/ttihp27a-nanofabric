# Tiny Tapeout network simulation

Use GNU Make, Icarus Verilog, Python 3.11 and [Cocotb 1.8.0](requirements.txt) in an isolated environment. Ensure `iverilog`, `vvp` and `cocotb-config` are on PATH. Run from the repository root.

```sh
make -C test SIM=icarus GATES=no
```

The [Makefile](Makefile) selects the same seven RTL files as [info.yaml](../info.yaml). It adds `verification/unit/v2` and `verification/models` to the Python search path. Keep both directories in the submission checkout. [tb.v](tb.v) instantiates the frozen top and records `tb.vcd`. [test_network.py](../verification/unit/v2/test_network.py) accesses the design through its pins. Cocotb writes `results.xml` in this directory.

The hosted ttihp27a functional GLS job sets `GATES=yes` and provides `test/gate_level_netlist.v` and the IHP models under `PDK_ROOT`. RTL and gate builds use separate ignored simulator directories. Keep the default network settings. No unknown-value override is required.

Check that `results.xml` contains a passing `test_network.network` test. The default settings select both VCs, single-entry links, credit reuse, both watchdog groups and extended PMU events. The Python modules in this checkout supply all project-specific model code.
