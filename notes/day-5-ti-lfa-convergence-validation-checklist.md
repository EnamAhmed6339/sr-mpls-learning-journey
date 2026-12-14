# Day 5 — TI-LFA Convergence Validation Checklist

Use this checklist to prove that a Segment Routing TI-LFA repair is calculated, installed and effective before a real link failure occurs.

## 1. Define the protection objective

- [ ] Identify the protected source, destination Prefix-SID and primary outgoing interface.
- [ ] Record whether the requirement is link protection, node protection or both.
- [ ] Define the acceptable packet-loss and restoration targets.
- [ ] Confirm that the topology has a genuinely disjoint repair path.
- [ ] Record the failure being tested and the exact rollback command.

## 2. Capture the healthy baseline

- [ ] Verify the intended IS-IS adjacency, metric and Prefix-SID advertisements.
- [ ] Confirm the primary RIB, FIB and LFIB next hop.
- [ ] Record the primary outgoing interface and label operation.
- [ ] Confirm end-to-end reachability before the failure test.
- [ ] Start a continuous traffic probe at a known interval and record the baseline loss.

Suggested checks:

```text
show isis interface
show isis topology
show mpls ftn-table
```

## 3. Prove that the repair is precomputed

- [ ] Identify the P-space nodes for the protected failure.
- [ ] Identify the Q-space nodes for the destination.
- [ ] Derive the expected PQ node and compare it with the router output.
- [ ] Record the backup next hop, interface and label stack.
- [ ] Confirm that the forwarding table contains a backup cross-connect or bypass entry.
- [ ] Audit every critical destination for a protection gap.

Suggested checks:

```text
show isis tilfa pq
show mpls ftn-table
```

Look for the primary forwarding entry together with the backup cross-connect and bypass FTN information.

## 4. Run a controlled failure test

- [ ] Start continuous traffic before changing the network.
- [ ] Shut only the approved primary link during the maintenance window.
- [ ] Record the first lost packet, total loss and recovery time.
- [ ] Confirm that traffic uses the expected repair interface and label stack.
- [ ] Verify that the control plane reconverges to the intended post-failure path.
- [ ] Check for loops, unexpected ECMP changes or traffic on a shared-risk path.

Example lab sequence:

```text
# traffic source
ping -i 0.2 <destination>

# repairing router
configure terminal
 interface <primary-interface>
  shutdown
 commit
```

## 5. Compare protected and unprotected behaviour

- [ ] Record packet loss with TI-LFA enabled.
- [ ] Remove TI-LFA only in an isolated lab or approved maintenance test.
- [ ] Repeat the same failure with the same traffic interval.
- [ ] Record packet loss without TI-LFA.
- [ ] Restore the protection configuration and save it.
- [ ] Explain the difference between local repair time and full IGP convergence time.

Example configuration check:

```text
fast-reroute ti-lfa level-2 proto ipv4
```

## 6. Validate restoration and reversion

- [ ] Restore the failed link and confirm that the adjacency returns cleanly.
- [ ] Verify the intended primary path is reinstalled.
- [ ] Confirm that the backup remains available after restoration.
- [ ] Check for micro-loops or traffic oscillation during reversion.
- [ ] Confirm that alarms clear and telemetry returns to the healthy baseline.

## 7. Evidence to preserve

| Evidence | Required result |
| --- | --- |
| Primary path | Expected next hop, interface and label operation |
| PQ calculation | Router output matches the derived repair logic |
| Backup programming | Backup cross-connect or bypass is installed before failure |
| Protected test | Loss and recovery meet the agreed target |
| Unprotected comparison | Demonstrates the value of local repair |
| Post-convergence path | Matches the intended topology after SPF completes |
| Restoration | Primary path returns without loops or persistent alarms |

## Acceptance gate

Do not mark TI-LFA ready until all of the following are true:

- Every critical destination has a justified, installed repair path.
- The observed repair matches the predicted PQ-node and label-stack behaviour.
- A controlled failure meets the packet-loss target.
- The post-convergence path is correct.
- Restoration and reversion complete without loops, oscillation or stale forwarding.
- The evidence, owner, timestamp and rollback result are recorded.

> A configuration line proves intent. A precomputed backup plus a measured failure test proves protection.
