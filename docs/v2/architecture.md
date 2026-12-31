# NanoFabric V2 architecture

This guide covers the corrected Phase 7K network in [the submission manifest](../../info.yaml). The [GPIO specification](link.md) describes commands and [the datasheet](../info.md) gives a first transaction. Earlier [engineering reports](https://github.com/Khush-patel-10/NanoFabric/tree/88859446ff5fbf4c720387bf0625ad413e960d4c/reports/v2/) document development decisions.

## Datapath and ordering

| Router port | Input comes from | Output goes to |
|---|---|---|
| A0 | Endpoint 0 | Endpoint 0 |
| A1 | B0 | B0 |
| B0 | A1 | A1 |
| B1 | Endpoint 1 | Endpoint 1 |

Each router contains a 2×2 crossbar. Its two inputs each hold one flit per VC. A local header selects the endpoint output or the link. A flit arriving from the link always targets the receiving router's endpoint. There is no return route through the network. Both tags work on all four paths.

Each input VC tracks the destination and payloads remaining. A transferred nonempty header reserves the local output VC until its final payload transfers. The reservation survives credit stalls, pauses and empty input gaps. A header-only packet completes immediately. Reservations at the two hops are independent. Different VCs may interleave, and different sources may contend for an output. Ordering holds within each source, destination and VC. Never infer packet boundaries from payload data.

## Scheduling

Every data edge starts with buffered heads that have downstream credit and no conflicting packet owner. The first grant leaves only the other input and the other output available for a compatible partner. A grant transfers one flit including headers. A router can send at most two flits per edge. Router B always uses RR. Router A implements four modes.

| Mode | Rule |
|---|---|
| 00 RR | Give the opposite physical input first choice after primary service. Each input prefers its other VC after service. Skip ineligible candidates. |
| 01 WRR | The primary circular cursor grants up to the queue's weight in flits per visit. A different winner starts a fresh visit. Compatible partner traffic has separate per-input VC turns and budgets. Only ordinary service spends these quotas. |
| 10 QoS | Rank eligible VCs by the programmed priority mask, then use circular order. Either VC can be high, or both classes can be equal. Strict priority can starve the low class. |
| 11 Adaptive | Rank promoted heads first, then heads with at least two credits, then other eligible heads. Break ties in circular order. A depth-one FIFO provides no additional fullness distinction. |

Weights are 1–4 per logical input queue. With fixed weights and continuous eligibility on one contested output, complete ordinary primary rounds give proportional flit shares. The bound including service is one plus the other weights' sum. Partner and refill opportunities can change total shares.

Adaptive age counts unserved buffered data edges, including ownership and credit stalls. It saturates at seven. Empty queues, service, reset, leaving adaptive mode or a policy restart clear age. At threshold T a head enters the promoted tier. Under stable configuration a continuously eligible head wins within T + 4 data opportunities including service. Eligibility requires ownership availability and credit. Management pauses, missing payloads, repeated reconfiguration or withheld credits can extend elapsed time indefinitely.

## Credits and replacement

Each endpoint provides one or two slots per output VC. A return represents a previous delivery and cannot enable a zero-credit transmission on that edge. A legal simultaneous send and return leave the count unchanged.

Each internal direction has one receive slot and one token per VC. The sender's free token and receiving FIFO occupancy sum to one at each sampled edge. A transfer enqueues and debits together. A pop returns that token. There is no in-flight register.

Ordinary grants use registered credits. An irrevocable peer link-input pop can fund a replacement on the same VC when the sender's endpoint input remains unused and its head otherwise qualifies. Only that input can request the link. The replacement cannot change the original grants or generate another release. It updates packet and VC state, clears the serviced age and leaves occupancy full and credit zero. There is no empty-FIFO bypass.

## Control and observability

Management pauses both routers. Only a complete staged policy updates scheduling, preserving packet state and rotation. Changing VC count or external capacity requires a drained network. Internal capacities stay fixed. The four watchdogs, error status and credit-consistency checker only observe the datapath. A fault never drops a packet, revokes ownership or creates a token. Loss of framing requires coordinated reset.

The PMU provides one eight-bit cycle counter and one eight-bit selectable event counter. Collect different events over repeated workloads. See [event definitions](link.md#network-pmu) and [watchdog groups](link.md#watchdog-selection).
