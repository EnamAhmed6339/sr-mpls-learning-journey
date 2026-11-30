# 5G SR-MPLS Hands-On Lab — Architecture Blueprint

Use this blueprint before generating configuration for a multi-vendor 5G mobile-backhaul lab. It turns the design into testable decisions and creates a baseline for later troubleshooting.

## 1. Topology and node roles

Document every node before assigning protocols or labels.

| Field | Required decision |
| --- | --- |
| Node name | Stable hostname and inventory ID |
| Role | Cell site, aggregation, regional site, core, gNodeB, UPF or NMS |
| Platform | Vendor, operating system and release |
| Failure domain | Site, power, fibre route, line card and shared-risk group |
| IGP level | IS-IS level and area design |
| Loopback | Router ID, transport endpoint and management address |

Validate that the topology contains no undocumented single point of failure and that the physical or emulated links match the logical diagram.

## 2. Addressing and Segment Routing plan

Freeze the numbering plan before configuring the IGP.

- Assign infrastructure prefixes for loopbacks and point-to-point links.
- Select one documented SRGB policy for the lab and record any platform exceptions.
- Reserve SRLB space separately from the SRGB.
- Allocate Prefix-SID indexes by role or site using a repeatable rule.
- Reserve Anycast SIDs only for services that genuinely need nearest-instance behaviour.
- Record Adjacency-SID expectations for links that may appear in explicit paths.
- Check every platform's maximum SID depth and label-stack capability.

### Required evidence

- No overlapping infrastructure prefixes.
- No duplicate Prefix-SID indexes unless they are intentional Anycast SIDs.
- Each local label resolves as `SRGB base + SID index`.
- SRGB, SRLB and maximum SID-depth values are documented per platform.

## 3. Underlay and control-plane baseline

Define the expected IS-IS state before testing services.

- Adjacency matrix and expected level for every link.
- Wide metrics and a documented metric policy.
- Passive-interface policy for loopbacks.
- BFD use, timers and failure-detection target.
- Segment Routing capability and Prefix-SID advertisements.
- Authentication and management-plane protection where supported.

### Required evidence

- All intended adjacencies are Up with no unexpected neighbours.
- The link-state database contains every expected node and prefix.
- Each router installs the expected loopbacks and labels.
- RIB, FIB and LFIB agree for representative destinations.

## 4. Service-to-transport matrix

Map each 5G service to an explicit transport and protection objective.

| Service | Endpoints | VPN/VRF or EVI | Path objective | Protection target | Verification |
| --- | --- | --- | --- | --- | --- |
| User plane | gNodeB to UPF | Define | Lowest practical delay | Define | Throughput, loss and latency |
| Control plane | gNodeB to core control functions | Define | Stable protected path | Define | Session continuity |
| Management | NMS to network elements | Define | Reachable during failures | Define | Access and telemetry |
| Synchronisation | Timing source to cell sites | Define | Delay and asymmetry limits | Define | Timing-specific test |

Do not use Flex-Algo or an SR Policy unless the row states the requirement it satisfies.

## 5. Flex-Algo and SR Policy intent

For every non-default path, document:

- Headend, color and endpoint.
- Optimization metric: IGP, TE or delay.
- Include/exclude affinities.
- SRLG or disjointness requirement.
- Candidate-path source and preference.
- Binding SID, if used.
- Fallback behaviour when the constrained path is invalid.

### Required evidence

- The selected candidate path is valid and wins for the documented reason.
- Every SID in the active segment list resolves correctly.
- The service route actually steers into the intended policy.
- Counters increase on the expected path.

## 6. Protection and convergence plan

Treat detection, repair, convergence and restoration as separate events.

1. Detect the failure using the documented mechanism and timer.
2. Verify TI-LFA activates the intended repair path.
3. Verify microloop-avoidance behaviour during convergence.
4. Confirm traffic moves to the final post-convergence path.
5. Test restoration and reversion when the failed resource returns.

Test link, node and shared-risk failures separately. Record packet loss, recovery time and the observed label stack for each test.

## 7. MTU and label-depth budget

Byte overhead and label depth are different constraints.

- Record the end-to-end IP and MPLS MTU for every path class.
- Calculate the worst-case label stack, including transport, service, Binding SID and repair labels.
- Compare the stack against each platform's maximum supported depth.
- Test large packets with the intended label stack, not only unlabeled traffic.

## 8. Telemetry and operational ownership

Define what will be collected through NETCONF, gNMI, Prometheus and Grafana.

- IGP adjacency and BFD state.
- Prefix-SID and label installation.
- SR Policy state, candidate path and active segment list.
- Interface loss, errors, utilization and delay.
- VPN route and service reachability.
- Failure, repair, convergence and restoration timestamps.

Assign an owner, alert threshold, runbook and escalation path for every monitored signal.

## 9. Acceptance evidence

The lab is ready for sign-off only when all four evidence groups pass:

### Control plane

- Intended adjacencies, topology and SID advertisements are correct.
- Flex-Algo or SR Policy state matches the design.

### Forwarding plane

- RIB, FIB and LFIB agree.
- Observed label stacks match the expected transport and service labels.

### Service plane

- User-plane, control-plane, management and synchronisation tests meet their targets.
- Service routes steer over the intended transport behaviour.

### Failure timeline

- Detection, repair, convergence, restoration and reversion are measured separately.
- Each required failure scenario meets its recovery objective.

## 10. Change log

Record every design or configuration change with:

- Date and owner.
- Reason for change.
- Affected nodes and services.
- Pre-change evidence.
- Rollback method.
- Post-change validation.

The purpose of the blueprint is simple: configuration should be generated from documented intent, and acceptance should be based on observable evidence.
