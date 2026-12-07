# Day 1 — SR-MPLS Underlay Acceptance Checklist

Use this checklist after the initial IS-IS and Segment Routing configuration and before adding VPN services, Flex-Algo or SR Policies. The goal is to prove that control-plane intent becomes correct forwarding behaviour.

## 1. Adjacency baseline

Record the expected neighbour relationship for every routed link.

| Local node | Interface | Expected neighbour | IS-IS level | Metric | BFD | Result |
| --- | --- | --- | --- | --- | --- | --- |
| Define | Define | Define | Define | Define | Define | Pending |

### Pass criteria

- Every intended adjacency is Up.
- No unexpected neighbour is present.
- The configured level, metric and authentication policy match the design.
- BFD state and timers match the failure-detection objective where BFD is used.

## 2. Link-state database consistency

Verify the same topology facts from more than one point in the network.

- Every expected router and link appears in the LSDB.
- Each loopback prefix is advertised once unless the design explicitly uses anycast.
- Wide metrics match the approved metric plan.
- Segment Routing capability is advertised by every SR-enabled node.
- Prefix-SID indexes are unique except for documented Anycast SIDs.
- Overload, attached and reachability flags match the intended role.

### Evidence to capture

- IS-IS neighbour output.
- Local and remote LSDB views.
- SR capability and Prefix-SID advertisement details.
- Any difference between nodes, with an explanation or corrective action.

## 3. RIB, FIB and LFIB correlation

Choose representative destinations from each site or node role and trace the complete decision chain.

| Destination | LSDB metric | RIB next hop | FIB next hop/interface | Expected label | LFIB operation | Result |
| --- | --- | --- | --- | --- | --- | --- |
| Define | Define | Define | Define | Define | Define | Pending |

### Pass criteria

- The RIB selects the path expected from the link-state metric policy.
- The FIB installs the same usable next hop and outgoing interface.
- The local Prefix-SID label resolves from the documented SRGB and SID index.
- LFIB operations—push, swap or pop—match the node’s position in the path.
- ECMP is present only where the topology and metric plan intend it.

## 4. Forwarding and label observation

Validate forwarding from multiple sources rather than relying on a single ping.

- Test loopback-to-loopback reachability across each failure domain.
- Trace the IP and MPLS path for representative destinations.
- Capture the active label stack at the ingress and one transit node.
- Confirm counters increase on the expected interfaces and label entries.
- Test large packets against the documented IP and MPLS MTU.
- Record packet loss, latency and unexpected path variation.

## 5. Controlled failure test

Test one approved failure at a time and preserve a common timeline.

1. Record the stable pre-failure path and label stack.
2. Introduce the approved link or node failure.
3. Measure failure detection.
4. Confirm the intended local repair activates, if configured.
5. Measure IGP convergence to the final path.
6. Verify end-to-end forwarding and service-independent reachability.
7. Restore the resource and measure restoration or reversion.

| Event | Timestamp | Observed path | Packet loss | Notes |
| --- | --- | --- | --- | --- |
| Stable state | Define | Define | Define | Define |
| Failure detected | Define | Define | Define | Define |
| Repair active | Define | Define | Define | Define |
| Converged | Define | Define | Define | Define |
| Restored | Define | Define | Define | Define |

## 6. Acceptance gate

Do not add services until all of the following are true:

- [ ] Expected adjacencies and BFD sessions are stable.
- [ ] LSDB views are consistent across representative nodes.
- [ ] Prefix-SID advertisements and local labels match the numbering plan.
- [ ] RIB, FIB and LFIB agree for representative destinations.
- [ ] Observed paths and label operations match the design.
- [ ] MTU tests pass with the intended label stack.
- [ ] The controlled failure test meets its detection and recovery objective.
- [ ] All deviations have an owner, corrective action and retest result.

## 7. Evidence record

Store the following with the lab change log:

- Date, engineer and software versions.
- Configuration revision or commit.
- Commands or telemetry queries used.
- Raw outputs and packet captures where applicable.
- Expected versus observed results.
- Deviations, fixes and retest evidence.

The underlay is accepted only when the network can explain and demonstrate how it reaches each representative destination under both stable and failed conditions.
