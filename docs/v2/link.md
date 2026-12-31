# NanoFabric V2 GPIO and management protocol

Corrected Phase 7K. UI, UO and UIO denote the dedicated inputs, dedicated outputs and bidirectional pins. Drive only UIO[3:0]. The chip drives UIO[7:4] (OE = F0). Operations are binary. Keep ena high. Drive inputs before the rising edge, sample settled outputs at the edge and observe board setup and hold requirements. Commands and byte values use hexadecimal. See the [first packet example](../info.md#how-to-test).

## GPIO and packet format

| Lane j | Source symbol | Input operation | Destination symbol | Offer accepted | Output committed |
|---|---|---|---|---|---|
| 0 | UI[3:0] | UIO[1:0] | UO[3:0] | UIO[4] | UIO[6] |
| 1 | UI[7:4] | UIO[3:2] | UO[7:4] | UIO[5] | UIO[7] |

* Operation 01 offers a flit, 10 also returns one output-j VC0 token, 11 instead returns a VC1 token. Each offered or transmitted symbol is {VC, flit[2:0]}. 00 means no offer. Its symbol is then 00 followed by a two-bit independent return mask, bit v for VC v. Return both credits on a lane together only with operation 00. At most one per bank per edge. Defer excess tokens externally, fairly. A rejected offer **still returns** any indicated credit. Do not repeat a pulse on retry.
* A source drives without waiting for ready. The response is acceptance for the offered VC only, zero absent an offer. Retain a rejected flit at that VC's head. The next cycle can try the other VC. Never reorder within a source VC. Output valid means an actual transmission. No downstream ready pin exists. Do not use invalid UO data. Incoming data never bypasses empty storage. No feedback from incoming offers or returns into arbitration.
* In single-VC mode a VC1 offer is rejected and its credit strobe ignored. Decode a simultaneous real-bank return independently. Malformed idle high bits suppress that lane's returns. When **both** ops are 00, UI[7:6] = 01/10/11 reserves an entire no-transfer, no-return, frozen cycle. The management commands below use this pause. With UI[7:6] = 00, valid idle masks still allow buffered output traffic. Idle the pins with zeros.
* Per (source,VC), the first accepted word after reset or packet completion is {destination, payload length[1:0]}, then 0–3 opaque three-bit payloads. At most 4 flits or 9 payload bits. Reassemble independently per (output,VC). The switched non-final header reserves that bank until the switched final payload. A header-only packet does not retain ownership. Never infer boundaries from payload bits. No timeout or unilateral flush.
* Reserve two downstream slots **per output VC** at reset. Each input VC has one slot. A pulse represents a slot freed for an earlier transmission. Initially all slots are free. A return at capacity is ignored even with a simultaneous send. A legal simultaneous return and send cancel. Zero cannot borrow the arriving token. Coordinate reset through at least one rising edge, suppress handshakes, abandon partial packets at both ends, cancel queued returns and reinitialize receiver space. A one-sided reset, mislabelled credit or missing payload cannot be repaired locally.

## Management transactions

With both operations zero, UI values 40–FF select management. Sample pre-edge UO on the same edge. UIO[7:4] stays zero. The command pauses transfers, credit returns, waiting ages and watchdog progression on both routers. Buffer pending returns externally. Consecutive management reads keep datapath state coherent. Insert normal data edges between polls to permit draining. Unsupported reads return zero and set error bit 2.

### Router A policy

| UI hex | Operation |
|---|---|
| 40–4F | Start or restart staging with weight bits 3:0 |
| 50–5F | Stage weight bits 7:4 on the next edge |
| C0–DF | Commit immediately after both words. Bits 4:2 give the aging threshold. Bits 1:0 select RR, WRR, QoS or adaptive in order. |
| 80 | Read threshold and mode in bits 4:0 |
| 81 / 82 | Read packed weights / zero |
| BC / BD / BE | Equal priority / VC0 high / VC1 high (default) |

Two-bit weight fields encode 1–4 as 0–3. From least significant to most significant they index A0 VC0, A0 VC1, A1 VC0, A1 VC1. Reset gives RR, unit weights and threshold zero. A policy commit resets budgets and ages for the next data edge. An incomplete sequence leaves the active policy unchanged. A PMU payload immediately after 95 takes precedence over policy commit.

Example sequence `42 50 CD` sets weights 3,1,1,1 and WRR with threshold three. Reads 80 and 81 yield 0D and 02. Use `40 50 C0` to restore the reset policy. [Scheduling semantics](architecture.md#scheduling).

### Runtime resources and diagnostics

| UI hex | Action or register fields, least significant first |
|---|---|
| 87 | External credits per VC, reset 02 |
| A8 / A9 | Select one / two external credits per VC |
| B8 / B9 | Select VC0 only / both VCs (default) across both routers |
| B0 | Bit 0 dual VC, bits 2:1 high-priority mask (bit 1 VC0, bit 2 VC1), bit 3 network quiescent |
| B1 | Bits 0–4 nonempty A0.VC0, A0.VC1, A1.VC0, B1.VC0, B0.VC0. Bit 5 B0.VC0 active packet. Bits 7:6 zero at depth one. |
| B2 | Free external credits in bits 1:0, 3:2, 5:4 for endpoint 0 VC0, endpoint 0 VC1, endpoint 1 VC0. Bits 6 and 7 give free A→B and B→A VC0 credits. |
| B3 | Bits 0–3 packet active for the first four B1 queues. Bits 4–7 corresponding destination when active. |
| B4 | Free credits in bits 1:0, 3:2, 5:4 for A→B VC1, B→A VC1, endpoint 1 VC1. Bits 6 and 7 report nonempty A1.VC1 and B0.VC1. |
| B5 | Bit 0 nonempty B1.VC1. Bits 1–3 active A1.VC1, B0.VC1, B1.VC1. Bit 4 active B1.VC1 destination. |

A0 and B1 ports face endpoints 0 and 1. A1 and B0 face the link. A1 arrivals always go to endpoint 0, B0 arrivals to endpoint 1. Distinguish port names from hexadecimal register addresses.

Stop new packets, finish payloads and return all credits. Wait for B0 bit 3, which requires empty FIFOs, no reservations and no outstanding credits at either router. Coordinate buffer sizes with both receivers. Send the change and confirm via B0 and 87. A busy change sets A0 bit 3 and preserves the configuration. Reasserting the current value is safe. The external capacity applies to disabled banks too. Internal capacity stays one per VC per direction.

## Network PMU

Every enabled data edge counts, including idle edges. The selector payload after 95 uses bits 3:0. Bits 5:4 are ignored. Send no intervening edges.

| UI hex | Action |
|---|---|
| 90 | Read enable bit 0, sticky cycle overflow bit 1 and event overflow bit 2 |
| 91 | Read event ID in bits 3:0 |
| 92 / 93 | Run or resume / freeze both counters |
| 94 | Clear counts and overflow flags, preserving enable and event ID |
| 95 then C0–CF | Select one event by low nibble |
| 96 / 99 | Read elapsed cycles / selected event count |
| 97–98 / 9A–9B | Unused upper bytes read zero |
| 9C–9F | Unsupported |

For a fresh interval issue 93 (freeze), 95 immediately followed by C0 OR the ID, 91 (verify), 94 (clear), 92 (run). For example, 95 CD selects reuse. Finish with 93 then read 96 (cycles), 99 (events) and 90 (status). Selector changes preserve the accumulated total and take effect at the payload edge for subsequent edges. A live change mixes intervals unless the host clears or subtracts a boundary reading. Reset selects ID 0 and disables counting. Both eight-bit counts wrap with sticky overflow.

| ID (decimal) | Increment |
|---|---|
| 0, 1 | Endpoint deliveries, completed endpoint packets respectively |
| 2, 3, 4 | One per data cycle with arbitration loss, unserved head or empty target credit pool respectively on either router. ID 4 excludes successful reuse but includes ownership conflicts. |
| 5, 6 | Endpoint flits on VC0, VC1 respectively |
| 7 | One per edge with any protocol fault or new watchdog timeout, including management faults |
| 8, 9 | A→B, B→A link flits respectively |
| 10, 11 | Internal VC0, VC1 flits respectively across both directions |
| 12 | One per data cycle with any ownership-eligible internal request lacking a slot and a guaranteed reusable release, independent of watchdog selection |
| 13 | Successful replacements using same-cycle credit reuse |
| 14, 15 | Local, remote packet completions respectively at final endpoint delivery, including header-only packets |

Transfer events count accepted flits or final flits, up to two per data edge across both directions. Directional IDs 8 and 9 each count at most one. Management pauses exclude cycles and all events except legacy ID 7. Read one event per measurement interval.

## Watchdog selection

Read 84 for the shared threshold and 85 for the four sticky timer bits. Send 89–8F to set a threshold of 1–7 consecutive stalled data edges and rearm all timers. Send 88 to disable and clear them (reset default). Recovery before timeout reloads the countdown. Zero is sticky after timeout. A management edge holds the timer unless an explicit command rearms it.

| Command | Group | 85 bit 0 | Bit 1 | Bit 2 | Bit 3 |
|---|---:|---|---|---|---|
| A2 (reset mapping) | 0 | A external VC0 | A external VC1 | B external VC0 | A→B VC0 |
| A3 | 1 | B→A VC0 | B→A VC1 | B external VC1 | A→B VC1 |

A4 bit 0 reads the active group. No duplicate assignments are encodable. Writing the current group preserves sticky bits and elapsed time. A group change immediately clears all four flags and reloads all four countdowns at the existing threshold. Read old events before switching. A0 bit 5 summarizes the current sticky mask. 86 rearms timers only. A1 also clears protocol faults. Selection and clearing preserve PMU counts. Selector 7 records one event per edge with any new timeout or fault.

Timers count consecutive data edges with a pending, ownership-eligible head and no usable credit. An external return still counts at zero registered credits. An irrevocable internal release with reuse enabled does not count, even if ordinary arbitration consumes the source input. Disabled VC1 has no pending requests and cannot produce a new timeout. A prior sticky timeout survives a VC mode change until cleared or reassigned. Monitoring is passive.

## Phase 7A error reporting

With UIO[3:0] zero, A0 reads the pre-edge sticky status on UO and A1 clears it. A2–A4 control watchdog groups. A5–A7 are unsupported. Synchronous reset clears all bits. On a clear edge each newly detected fault remains set. Reads also terminate incomplete writes, so a new fault may appear on the next read.

| Bit | Condition |
|---|---|
| 0 | A return targets a bank already full before this edge, including a concurrent send. The receiver can only return an earlier debit. |
| 1 | Bad policy staging order or padding, premature commit, interrupted policy staging or missing PMU payload. Index zero is a legal restart. |
| 2 | Unknown address, unavailable command or complete policy selecting a disabled mode |
| 3 | VC1 offered or its credit strobed while disabled or absent, or a VC or capacity change rejected while busy. |
| 4 | Two active peers reserve one bank or the two switch grants share a physical input or output, or an internal send disagrees with peer acceptance |
| 5 | Any watchdog timed out (see 85) |
| 6 | Internal credit conservation failure (7K) |
| 7 | Zero |

On every non-reset edge, including management, each internal sender free bit must complement the peer FIFO occupied bit. Disabled VC1 remains empty and fully credited. A same-edge pop and replacement preserve this invariant. Bit 6 combines four banks without locating the failing bank. Correlated errors preserving the sum, bad payload data and remote endpoint accounting are outside the check. No automatic recovery or first-fault snapshot is implemented. See [credit checker evidence](https://github.com/Khush-patel-10/NanoFabric/tree/88859446ff5fbf4c720387bf0625ad413e960d4c/reports/v2/phase7k/) and [watchdog reset correction](https://github.com/Khush-patel-10/NanoFabric/tree/88859446ff5fbf4c720387bf0625ad413e960d4c/reports/v2/phase7k-fix/).
