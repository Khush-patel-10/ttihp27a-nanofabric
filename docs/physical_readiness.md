# NanoFabric V2 physical readiness

## SG13CMOS5L shuttle target

Use the [ttihp27a workflow](../.github/workflows/gds.yaml) with `ihp-sg13cmos5l` for both hardening and documentation. The [shuttle action](https://github.com/TinyTapeout/tt-gds-action/blob/ttihp27a/action.yml) selects LibreLane (3.1.0 at review). Record the resolved action SHA, flow version and hardening PDK revision from the new run. Preserve 1×1, 20 ns and 60 µm CTS spacing. No SG13CMOS5L physical result is asserted here.

## Frozen Phase 7K RTL and historical SG13G2 baseline

[Hosted run 52758820621](https://github.com/Khush-patel-10/NanoFabric/actions/runs/52758820621) built corrected Phase 7K at commit `88859446ff5fbf4c720387bf0625ad413e960d4c`, tree `de34ed9ada902725a334feb172044e7491175ed4`. That run used the development repository before migration to the fabrication template. Verify the new submission commit independently after pushing it.

[info.yaml](../info.yaml) selects seven ordered RTL files and `tt_um_nanofabric_v2`. The network uses two VCs, one slot per input VC, one internal credit per VC with reuse and two external credits per VC at reset. Router A has two-bit weights and three-bit ages. Runtime controls, four selectable three-bit watchdogs, credit checking and sticky errors are enabled. The extended PMU uses an eight-bit cycle counter and **one eight-bit event counter**.

The SG13G2 baseline used LibreLane 3.0.17. The hosted IHP SG13G2 PDK revision was `c4b8b4e5e7a05f375cca3815d51b3a37721fbf5c`. Keep the [physical configuration](../src/config.json) at 20 ns and 60 µm CTS spacing. In Phase 6 the root drove 16 loads against a limit of eight. Phase 7A run 52464488673 reduced this to four with the current spacing.

## Historical SG13G2 results only

| Metric | Corrected Phase 7K |
|---|---:|
| 1×1 die dimensions | 202.08 × 154.98 µm |
| Core area | 28,941.50 µm² |
| Physical cell area excluding fillers | 27,555.30 µm² |
| Core utilization | 95.21% |
| Physical cells excluding fillers, including 164 flip-flops | 1,972 |
| Global routing utilization / peak layer | 45.36% / Metal3 73.97% |
| Routing overflow / routed wire length | 0 / 79,848 µm |
| Clock root fanout | 4 |
| Fanout, slew and capacitance violations | 0 |

| Corner | Setup slack (ns) | Hold slack (ns) |
|---|---:|---:|
| Slow, 1.08 V, 125 °C | +2.7206 | +0.6178 |
| Typical, 1.20 V, 25 °C | +6.0582 | +0.2930 |
| Fast, 1.32 V, −40 °C | +8.0289 | +0.1127 |

The limiting setup path ran from reset to UIO[5]. The limiting hold path was in the policy staging register. DRC, LVS, antenna, functional gate simulation and Tiny Tapeout precheck passed. The final inventory includes 485 additional filler cells. The high occupancy leaves little placement flexibility. The 60% placement target is an input to placement. The table reports final core utilization. Any change to the implementation or toolchain warrants another hosted check.

## Submission checks

Run `sha256sum -c docs/v2/submission.sha256` from the root. The RTL and metadata hashes come from the frozen revision. The physical config selects `SYNTH_STRATEGY = AREA 0` for the SG13CMOS5L placement retry. Confirm the effective setting in the hosted Yosys step and compare its cell mix and adjusted placement area before accepting results. Workflow and test Makefile hashes cover the CMOS5L migration. The RTL test uses the same seven sources in the same order. Compare the submitted commit ID, resolved source list, PDK and timing constraints with the expected values after each hosted build.

Require the following for the exact submission SHA before release.

- Check the generated PDK identity in `tt_submission/pdk.json`, the SG13CMOS5L standard cells, DEF template, effective routing layers and extracted corners in the hosted artifacts. Reject stale SG13G2 outputs.
- Require legal placement, zero final routing overflow, clean DRC, LVS, antenna, fanout, capacitance and slew checks, and all Tiny Tapeout prechecks. Check setup and hold at every reported corner with nonnegative slack, zero TNS and no unexplained unconstrained paths.
- Inspect congestion and CTS explicitly. The old design used Metal5 for horizontal routing and had 95.21% core utilization. The five-layer process removes Metal5 and TopMetal2. Recheck reset to UIO[5] and policy register hold paths.
- Require GDS, viewer, docs, standalone RTL and functional GLS success. Verify the full GPIO network regression with the new models, including the watchdog timeout read at 3,330 ns. Verify the portal accepts this commit for ttihp27a.

## Retrieve the run

After pushing the checkpoint branch and once the run appears, use GitHub CLI from the same checkout.

```bash
run_id=$(gh run list --workflow gds.yaml --commit "$(git rev-parse HEAD)" --limit 1 --json databaseId --jq '.[0].databaseId')
test -n "$run_id" || exit 1
gh run watch "$run_id" --exit-status
gh run download "$run_id" --dir "build/hosted/$run_id"
```

Record the commit, resolved clock constraints, die and core geometry, placement rows and actual utilization. Compare mapped and final cell inventories, including CTS, repair, tap, filler and decap cells. Check congestion overflow, route violations, extracted setup and hold WNS/TNS by corner, unconstrained paths, DRC, LVS and precheck. Distinguish skipped checks from clean reports. Estimate usable headroom from legal placement sites, routing and timing margins together. The 60% placement density setting and synthesis figures alone cannot establish physical feasibility.
