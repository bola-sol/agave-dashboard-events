# Events the dashboard needs

The dashboard is a web page for one validator. This document lists the events it needs from agave's event system: the `agave-event-system` crate, which [anza-xyz/agave#16054](https://github.com/anza-xyz/agave/pull/16054) adds to the validator. It assumes the dashboard runs as its own process and reads only events and the host. Each dashboard branch's `dashboard/INPUTS.md` lists what that build reads today, with each exact field.

Each event has a priority:

- **1**: replaces a metrics datapoint, the bank notification channel, or a parse of ledger bytes. These are the fragile inputs today. Most are static events where the validator already reports.
- **2**: state that a separate process cannot read itself.
- **3**: new. The validator does not expose it today.

The **In process** column is for a dashboard that runs inside the validator. **Needed** means it needs the event too. Otherwise the column names the direct read it can keep.

## Rules for every stream

- Include the slot where there is one.
- Include a time: monotonic nanoseconds for spans on this node, and wall clock where the table says so, to compare with other nodes.
- Send counters as running totals since the validator started, not counts since the last event. Then a dropped event loses detail, not totals.
- Bound every event. Give strings and lists a maximum size.
- For state, send the full value at start, on each change, and at a fixed interval. A subscriber that starts late then gets it without waiting for a change. So does one that reconnects after a validator restart clears the event directory.
- Where an event replaces a datapoint, the datapoint's fields are enough. INPUTS.md lists them.
- Put the dashboard's streams under few name prefixes, so that one short filter enables them.

## Events

### Slots

| Event | Fields | When | Size | Replaces | P | In process |
| --- | --- | --- | --- | --- | --- | --- |
| Block frozen | slot, parent slot, leader, transactions, non-vote transactions, failed transactions, entries, block cost, block cost limit, account cost limit, total fees, priority fees, tips (jito), blockhash; counts for this block only | replay freezes a bank | Static | the bank notification channel, the reads under "Frozen banks" in INPUTS.md, and the working bank's counts for TPS | 1 | Needed |
| Slot replayed | fields of `replay-slot-stats` | replay completes a slot | Static | `replay-slot-stats` | 1 | Needed |
| Block full | fields of `shred_insert_is_full`, wall clock ns | a slot's last shred is inserted | Static | `shred_insert_is_full` | 1 | Needed |
| Turbine layers | fields of `retransmit-stage-slot-stats` | each slot | Static | `retransmit-stage-slot-stats` | 1 | Needed |
| Block cost | fields of `cost_tracker_stats`, plus write locks (the writable accounts of each transaction, summed) and executed compute units (what the programs consumed, without the cost model's fixed charges) | replay freezes a bank, ours included | Static | `cost_tracker_stats`; the two counts are new | 1 | Needed |
| Transaction outcome | slot, fee payer, succeeded, priority fee, total fee | each non-vote transaction committed, in every bank: by replay, or by the banking stage in our own blocks | Static | `status_cache` `get_status`, `get_signature_status_slot`, and `Blockstore::get_slot_entries` on every frozen bank | 1 | Needed |
| First shred | slot, wall clock ms, monotonic ns, source (turbine, repaired or recovered from erasure coding), turbine layer it came from (root, 1 or 2) where known, shred index and type | a slot's first shred arrives | Static | `Blockstore::meta`, `Blockstore::highest_slot`; the other fields are new | 2 | `Blockstore::meta` |
| Slot status | slot, status (optimistically confirmed, rooted, finalized, skipped), monotonic ns | each change | Static | `BlockCommitmentCache`, `get_latest_optimistic_slots`, `Validator::highest_finalized`, `BankForks::root_bank` | 2 | those reads |
| Our leader slots this epoch | epoch, leader slots passed, produced, skipped | each root, and at an interval | Static, state | `Bank::get_slot_history` | 2 | `Bank::get_slot_history` |
| Shred arrival | slot, shred index, FEC set index, source (turbine, repaired or recovered from erasure coding), turbine layer it came from where known, whether it is the slot's last shred (`last_in_slot`), monotonic ns | each shred | Static | nothing: a new shred timeline | 3 | Needed |
| Repair requested | slot, shred index, monotonic ns | each shred this node asks a peer to repair | Static | nothing: when a missing shred was noticed, apart from when it came | 3 | Needed |
| Replay progress | slot, highest shred index replayed so far, first and last entry index of the batch, transactions, executed compute units, write locks, execute ns summed over its transactions, monotonic ns | each batch of entries replay executes | Static | nothing: how far replay has got through a block while it arrives, and what each batch cost | 3 | Needed |

Transaction outcome runs to thousands of events a second on mainnet. A summary for each block, with failed and total counts by fee payer, would send far fewer, but needs a bound on its list.

Replay runs each transaction as its own task and interleaves entries, so a batch's execute time is CPU time summed across threads, not a span.

### Our blocks

| Event | Fields | When | Size | Replaces | P | In process |
| --- | --- | --- | --- | --- | --- | --- |
| Leader slot timings | fields of `slot-metrics`, `leader-slot-start-to-cleared-elapsed-ms`, `broadcast-transmit-shreds-stats`, `broadcast-process-shreds-stats`, `banking_stage_scheduler_slot_timing` | each of our slots | Static | those datapoints | 1 | Needed |
| Scheduler counts | fields of `banking_stage_scheduler_slot_counts`, scheduler id | each of our slots | Static | `banking_stage_scheduler_slot_counts` | 1 | Needed |
| Worker timing | fields of `banking_stage_worker_timing`, worker id, **slot** | each report | Static | `banking_stage_worker_timing`; the slot is new | 1 | Needed |
| Worker counts | fields of `banking_stage_worker_counts` and `banking_stage_worker_error_metrics`, worker id, the bank's slot | each report | Static | the per-second points; the slot is new | 3 | Needed |
| TPU totals at slot end | slot, monotonic ns, and the running totals of `quic_streamer_tpu`, `quic_streamer_tpu_forwards`, `quic_streamer_tpu_vote` and `tpu-verifier` | the end of each of our leader slots, and the start of each leader turn | Static | the per-second points, differenced per turn | 3 | Needed |
| Transaction source | signature, source address, whether the connection is staked, monotonic ns | each non-vote packet leaving signature verification during our leader turns | Static | nothing: the address never reaches a block | 3 | Needed |
| Vote worker timing | fields of `banking_stage-leader_slot_vote_execute_and_commit_timings` | each of our slots | Static | that datapoint | 1 | Needed |
| Bundles (jito) | fields of `bundle_stage-stats` | each of our slots | Static | `bundle_stage-stats` | 1 | Needed |
| Message versions | slot, non-vote transactions that are legacy, v0, v1 | each of our slots, once full | Static | `Blockstore::get_slot_entries` | 2 | `Blockstore::get_slot_entries` |
| Block production started | slot, monotonic ns, and whether production started from an optimistic parent or at ParentReady | each of our blocks | Static | nothing | 3 | Needed |
| Our block closed | slot, monotonic ns and wall clock ns when the block creation loop closes the block and produces its footer | each of our blocks | Static | nothing: the footer's time is clamped wall clock | 3 | Needed |
| Shreds sent | slot, FEC set index, shreds in it, monotonic ns | each FEC set this node broadcasts as leader | Static | nothing: `broadcast-transmit-shreds-stats` gives one total per slot | 3 | Needed |

QUIC and verify run before a packet has a slot, so their split is by time: the totals at each slot's end. The workers know their bank, so their counts carry its slot exactly. With the scheduler counts above, each section of the TPU path can be shown for each slot.

Transaction source joins Transaction outcome by signature, so the banking stage does not need to carry the address. The address is the connection that delivered the packet, which can be an RPC node, relay or forwarder rather than the original sender. Deduplication runs first, so only the first copy to arrive is reported. Packets that never land are reported too, so this runs above Transaction outcome's volume.

### Votes and certificates (alpenglow)

| Event | Fields | When | Size | Replaces | P | In process |
| --- | --- | --- | --- | --- | --- | --- |
| Vote timing | fields of `event_handler_slot_tracking` | as votor reports | Static | `event_handler_slot_tracking` | 1 | Needed |
| Reward certificate | rewarded slot, writer slot, notarize or skip, ranks paid (bitmap), notarize count, skip count, block producer time (wall clock ns), the finalization certificate the footer carries: its slot, and fast or slow | each block footer replayed | Bounded: a bitmap of the admitted set | the parse of block footers (`get_slot_components_with_shred_info`) | 1 | the footer parse, which reads ledger bytes |
| Finalization certificate | finalized slot, ranks that voted (bitmap) | each certificate | Bounded | `Bank::vote_accounts` `last_voted_slot` at freeze | 2 | `Bank::vote_accounts` |
| Vote latency | fields of `consensus_vote_metrics`, vote account | once per epoch per vote account | Static | `consensus_vote_metrics` | 1 | Needed |
| Parent ready | slot, parent slot, monotonic ns | each ParentReady votor observes | Static | nothing: the `parent_ready` time in `event_handler_slot_tracking` counts from a start that differs per slot, and is sent only once the slot is rooted | 3 | Needed |
| Vote batch arrived | slot, vote type (notarize, notarize fallback, finalize, skip, skip fallback), block id for notarize votes, ranks in the batch (bitmap), monotonic ns when the verified batch reaches the pool | each verified vote batch | Bounded: a bitmap of the admitted set | nothing: `consensus_vote_metrics` keeps one mean per voter per epoch | 3 | Needed |
| Our vote sent | slot, vote type, block id for notarize votes, monotonic ns | each vote this node sends | Static | nothing: our votes skip the verify path, and the `vote_notarize` time in `event_handler_slot_tracking` counts from a start that differs per slot | 3 | Needed |
| Certificate formed | slot, certificate type (notarize, notarize fallback, skip, fast finalize, finalize), block id, ranks in it (bitmap), built here or received, monotonic ns | each certificate the pool builds or ingests | Bounded: a bitmap of the admitted set | nothing: no report says when a block was notarized; for finalization, the Finalization certificate row too | 3 | Needed |

### Counters

All of these are running totals, sent each second (gossip every two seconds).

| Event | Fields | Size | Replaces | P | In process |
| --- | --- | --- | --- | --- | --- |
| TPU ingest | fields of `quic_streamer_tpu`, `quic_streamer_tpu_forwards`, `quic_streamer_tpu_vote`, `tpu-verifier`, `banking_stage_scheduler_counts` (with its `id`), `banking_stage_worker_counts`, `banking_stage_worker_error_metrics`, `bundle_stage-loop_stats` (jito) | Static | those datapoints | 1 | Needed |
| Receivers and senders | fields of `shred_fetch_receiver`, `shred_fetch_repair_receiver`, `gossip_receiver`, `tpu_vote_receiver`, `votor_datagram_server`, the `Gossip` and `Repair` senders, `retransmit-stage` | Static | those datapoints | 1 | Needed |
| Accounts and caches | fields of `accounts_db_store_timings`, `accounts_db_load_accounts`, `accounts_db-stores`, `accounts_db-flush_accounts_cache`, `loaded-programs-cache-stats` | Static | those datapoints | 1 | Needed |
| Gossip | fields of `cluster_info_stats` to `cluster_info_stats5`, `cluster_info_crds_stats`, `cluster_info_crds_stats_fails` | Static | those datapoints | 1 | Needed |

### Peers, stake and epoch

| Event | Fields | When | Size | Replaces | P | In process |
| --- | --- | --- | --- | --- | --- | --- |
| Peer | identity, shred version, client, version, gossip, TVU, TPU, TPU QUIC, RPC and votor addresses, start time, last heard (wall clock), full and incremental snapshot slots | on change; all peers at an interval | Per peer, bounded | `ClusterInfo::all_peers`, `gossip.crds` | 2 | `ClusterInfo::all_peers` |
| Votor link (alpenglow) | identity, votor address, direction (ours or theirs), state (connecting, established, closed), the last close reason; running totals of attempts, connections established, failed, timed out and lost; on a live connection, round-trip time, packets sent and lost, and congestion events from quinn's path stats | each attempt's outcome and each close; all live connections at an interval | Per peer, bounded by the admitted set | nothing: `votor_datagram_client` and `votor_datagram_server` count all peers together, and the per-peer failures are only `warn!` lines in the log | 3 | Needed |
| Votor inbound failures (alpenglow) | remote address, running totals of handshakes timed out, failed and refused (not admitted or banned, or the table full), by address | at an interval, for the addresses with the most failures | Per address, bounded | nothing: a handshake that fails before TLS completes gives no identity, and the counts are only totals in `votor_datagram_server` | 3 | Needed |
| Vote account | vote key, identity, activated stake, commission, credits this epoch, BLS key set, last voted slot, pending delegator rewards | each epoch and each change of stake or commission; last voted slot and all accounts at an interval | Per account | `Bank::vote_accounts` | 2 | `Bank::vote_accounts` |
| Stake delegation | stake account, vote account, delegated lamports, activation epoch, deactivation epoch | each stake account write that the stakes cache records | Static | nothing: a new stake view | 3 | Needed |
| Epoch stake | epoch, vote account, effective, activating and deactivating lamports, as the runtime calculates them; once per epoch, the cluster's stake history entry | each epoch boundary | Per vote account | `Bank::epoch_stakes`, for effective stake only | 3 | Needed |
| Our delegations | the Stake delegation fields, for each stake account delegated to this node's vote account | at start and at an interval | Per stake account | nothing | 3 | Needed |
| Admitted set (alpenglow) | epoch, rank, identity, vote key, stake; for this node: seat this epoch, seat next epoch, ticket shortfall | each epoch, for this epoch and the next; all ranks at an interval | Per rank | `Bank::get_rank_map`, `get_vat_health_for_next_epoch` | 2 | those reads |
| Epoch | epoch, first slot, slots in epoch, ns per slot, cluster type, consensus (tower or alpenglow), lamports per signature, admission ticket minimum, rent-exempt minimum for a vote account | at start, each epoch, and at an interval | Static, state | `Bank::epoch_schedule`, `ns_per_slot_at_slot`, `cluster_type`, `migration_status`, the fee and ticket reads | 2 | those reads |
| Slot clock | slot, block height, clock unix timestamp | each root | Static | `Bank::block_height`, `Bank::clock` | 2 | those reads |
| Leader schedule | epoch, the leader of each four-slot turn | each epoch, for this epoch and the next | Large: about 108,000 turns in a 432,000-slot epoch | `LeaderScheduleCache` | 2 | `LeaderScheduleCache` |
| Validator info | identity, name, icon URL, parsed in the validator | on change; all validators at an interval, from the config accounts the snapshot load listed while building the accounts index | Per validator, bounded: under 700 bytes, as validator info is at most 576 bytes | the config program's accounts | 2 | `get_filtered_indexed_accounts` (4.x) or `Bank::snapshot_config_pubkeys` (a runtime addition on the 5.0 and events branches), `get_program_accounts_modified_since_parent` |

The leader schedule is too large for one event. Send it one turn at a time, or send the epoch's node stakes so that the dashboard calculates it.

Activation depends on the cluster's warmup and cooldown rate. So Epoch stake carries the runtime's own figures, and the subscriber does not calculate them. Our delegations is the only stream for this node alone: it gives a late subscriber the full list without resending every stake account in the cluster.

### Node and start-up

| Event | Fields | When | Size | Replaces | P | In process |
| --- | --- | --- | --- | --- | --- | --- |
| Node | identity, vote account, client, version, commit, shred version, our ports, process id, snapshot archive directories and intervals | at start and at an interval | Bounded, state | `Version::this_build`, `my_contact_info`, `SnapshotConfig` | 2 | those reads |
| Start progress | phase, detail, fraction, time in phase, phases taken | each change, and at an interval | Bounded, state | `ValidatorStartProgress` | 2 | `ValidatorStartProgress` |
| Supermajority wait | per validator: identity, stake, version, seen in gossip; totals: fields of `wfsm_gossip` | each check during the wait | Per validator | the gossip-ready channel, `ClusterInfo::tvu_peers`, `wfsm_gossip` | 2 | the gossip-ready channel |
| XDP setup | fields of `xdp-network-config` | at start, and at an interval | Bounded, state | `xdp-network-config` | 1 | Needed |
| Snapshot written | slot, full or incremental, start and end time | each archive | Static | a scan of the archive directories | 3 | the directories |

### New events that add panels

Each of these is priority 3. The dashboard shows none of them today.

- Shred arrival, in the table above: a shred timeline for each block, showing which FEC sets were lost and rebuilt, which shreds repair fetched, and where in turbine they came from.
- Repair requested, Replay progress and Shreds sent, in the tables above: the same timeline live across the cluster, with when each missing shred was asked for, how far replay got while a block arrived, and the shreds this node sent for its own blocks.
- Vote batch arrived, Our vote sent, Certificate formed and Our block closed, in the tables above: each block's certificate forming, with when stake arrived, where our vote fell and who was late. Our own blocks are timed from when we closed them, with skip votes showing the stake our block reached too late.
- Certificate formed, in the table above: which path finalized each slot, fast finalize or the second round, and by how much the first certificate led. Votor's `is_fast_finalization` turns true when a fast certificate forms after the second round has finalized the slot, so it can report fast for a slot the second round finalized first, though rarely (0.2% of slots on the alpenglow cluster, none on testnet).
- Shred arrival's `last_in_slot`, Parent ready and Block production started, in the tables above: the gaps between shreds within each leader's blocks and at each handover between leaders. For our own windows, the time from our start to ParentReady: the optimistic prefix whose mainnet mean [SIMD-0630](https://github.com/solana-foundation/solana-improvement-documents/pull/630) sets `HANDOVER_COMPENSATION` to and asks to be measured. Both can be followed before and after SIMD-0630 and [SIMD-0675](https://github.com/solana-foundation/solana-improvement-documents/pull/675). First shred's source and layer split each handover gap by the turbine layer the slot's first shred came through, and its index and type let a dashboard inside the validator name that shred's root and our parent. Agave notes the first shred per batch in the retransmit stage, so it is the first shred handled in the slot's first batch.
- Replay progress and Block cost, in the tables above: an execution profile for each block and each batch of entries, with compute units per µs of execution, transactions and compute units per entry, and write locks per transaction.
- Stake delegation, Epoch stake and Our delegations, in the table above: stake activating and deactivating for this node and the cluster, and the changes to it.
- Votor link and Votor inbound failures, in the table above: for each peer in the Gossip table, how often our votor connection to it fails, times out or is lost, and its round-trip time and loss while it is up; and the addresses that fail to reach us, for a peer whose votes do not arrive.
- Worker counts and TPU totals at slot end, in the table above: the TPU path for each slot, not each leader turn.
- Transaction outcome, in the table above, with signature, compute and execution time added for our blocks. The signature names the rows of each block's top transactions by fee. The record is bounded, and does not need the transaction itself.
- Transaction source, in the table above: which connection delivered each transaction in our blocks.
- The reason for each skipped slot.
- The costliest accounts of each of our blocks, as a bounded list.
- Compute for each of our blocks, split into votes, bundles and the rest.
- Delivered packet counts for the serve repair, ancestor hashes and block id repair receivers.
- Counters for failed QUIC accepts and refused connections.
- Address lookup failures, counted apart from malformed transactions.
- Gossip traffic for each peer, and bytes for each gossip message type.
- Replay time for each program, without trace logging.
- Separate worker ids for the bundle stage and BAM.

## What the dashboard reads itself

- The host: CPU, memory, disks, network interfaces and sockets, from `/proc`, `/sys` and `statvfs`. INPUTS.md lists them.
- The validator's memory and threads: `/proc/<pid>/status` and `/proc/<pid>/task`, with the process id from the Node event.
- Snapshot archives: the directories in the Node event.
- The event directory: `<ledger>/events`. The operator gives the dashboard the ledger path.
- Nothing for the pages' own requests. The dashboard answers them from what it keeps.

## Limits of the first version

- Raw account and transaction data. The dashboard needs neither. The validator can parse what the dashboard uses into bounded events: validator info is at most 576 bytes on chain, and a transaction record needs a signature and a few numbers.
- A large value in one event. Each queue cell is the size of the largest event. So the leader schedule, the vote accounts and the peers go one item at a time. The stream's capacity must hold a full set, or the publisher spreads the set over time.
- Start-up before the event system exists. agave#16054 starts it after the ledger loads, so searching for RPC, downloading a snapshot and loading the ledger send no events.
- State for a late subscriber. A subscriber starts at the newest event, and agave#16054 clears the event directory at each validator start. State streams must resend.
- A slow subscriber. When any subscriber falls a full queue behind, the publisher rejects new events for every subscriber. Subscribers see the loss only in each lane's rejected count.
- A subscriber that exits without dropping its handle. It keeps its place, so the stream rejects every event for every subscriber. Only a validator restart, or turning the stream off and on, recreates it.

## If the dashboard runs inside the validator

- It needs only the events marked Needed. It keeps the direct reads that the column names.
- State streams need no resends, because the direct reads give the current state.
- `/proc/self` is the validator, so it needs no process id.
- Validator names, the leader schedule and the early start-up phases stay available.
- Without the bank notification channel, it refreshes validator names with a periodic reload of the config accounts the snapshot load listed, so an account created after that snapshot waits for the next restart.
- Upstream, it still needs the run command's flags and start-up code, and three public fields on `Validator`: `block_commitment_cache`, `leader_schedule_cache` and `highest_finalized`. The events remove the metrics observer, the bank notification relay and the gossip-ready channel.

## What each dashboard build reads today

Each branch's INPUTS.md lists the inputs that build reads, with each exact field.

| Validator | Branch | INPUTS.md |
| --- | --- | --- |
| Agave 4.3 | `dashboard/v4.3.2` | [bola-sol/agave](https://github.com/bola-sol/agave/blob/dashboard/v4.3.2/dashboard/INPUTS.md) |
| Agave 4.4 | `dashboard/v4.4.2` | [bola-sol/agave](https://github.com/bola-sol/agave/blob/dashboard/v4.4.2/dashboard/INPUTS.md) |
| Agave 4.5 | `dashboard/v4.5.1` | [bola-sol/agave](https://github.com/bola-sol/agave/blob/dashboard/v4.5.1/dashboard/INPUTS.md) |
| Jito 4.3 | `dashboard/v4.3.2-jito.0` | [bola-sol/jito-solana](https://github.com/bola-sol/jito-solana/blob/dashboard/v4.3.2-jito.0/dashboard/INPUTS.md) |
| Jito 4.4 | `dashboard/v4.4.2-jito` | [bola-sol/jito-solana](https://github.com/bola-sol/jito-solana/blob/dashboard/v4.4.2-jito/dashboard/INPUTS.md) |
| Jito 4.5 | `dashboard/v4.5.1-jito` | [bola-sol/jito-solana](https://github.com/bola-sol/jito-solana/blob/dashboard/v4.5.1-jito/dashboard/INPUTS.md) |
