# Day 3 — Prefix-SID Label-Path Verification

Use this checklist after the IGP underlay is stable and before adding VPNs, Flex-Algo, SR Policies, or traffic-engineering services.

## 1. Control-plane evidence

- [ ] Every intended IS-IS adjacency is Up at the correct level.
- [ ] The LSDB contains every node and loopback prefix.
- [ ] Each SR-capable node advertises the expected SR capability and SRGB.
- [ ] Each loopback advertises the intended Prefix-SID.
- [ ] Prefix-SIDs are unique and consistent with the design plan.
- [ ] No unexpected route, metric, overload bit, or duplicate SID changes path selection.

## 2. RIB and FIB correlation

For each destination loopback:

- [ ] Record the selected RIB route, metric, preference, and next hop.
- [ ] Confirm all intended ECMP next hops are present.
- [ ] Confirm the FIB installs the same forwarding choice.
- [ ] Investigate any RIB/FIB difference before continuing.

## 3. LFIB validation

For each source, transit, and penultimate-hop node:

- [ ] Record the local label for the destination Prefix-SID.
- [ ] Confirm the expected outgoing label and interface.
- [ ] Confirm the intended operation: push, swap, pop, or implicit-null.
- [ ] Verify ECMP paths use valid label operations consistently.
- [ ] Check that no stale or unexpected label binding remains installed.

## 4. Observed forwarding

- [ ] Run an ordinary IP reachability test as a baseline.
- [ ] Run a labeled traceroute or equivalent forwarding-path test.
- [ ] Compare the observed path with the LSDB, RIB, FIB, and LFIB evidence.
- [ ] Verify return-path behavior when symmetry is required.
- [ ] Capture packet or interface-counter evidence when a path remains ambiguous.

## 5. MTU and label-stack headroom

- [ ] Test the largest expected payload without fragmentation.
- [ ] Include the intended transport and service-label depth.
- [ ] Verify every core link supports the required frame size.
- [ ] Record the tested payload, label depth, and result.

## 6. Failure and restoration

For one controlled link or node failure:

- [ ] Record the steady-state label path.
- [ ] Trigger the approved failure.
- [ ] Verify the planned local repair or alternate next hop.
- [ ] Measure traffic loss and convergence time.
- [ ] Confirm the post-convergence LFIB and observed path.
- [ ] Restore the component and verify clean reversion.
- [ ] Confirm no stale label or route remains.

## 7. Acceptance record

Preserve the following evidence for each critical destination:

| Evidence | Expected result | Observed result | Pass/Fail |
| --- | --- | --- | --- |
| LSDB / Prefix-SID | Correct SR capability, SRGB, and SID |  |  |
| RIB | Intended metric and next hop(s) |  |  |
| FIB | Matches the selected RIB path |  |  |
| LFIB | Correct label and operation |  |  |
| Labeled path | Matches the intended topology |  |  |
| MTU | Passes at the required label depth |  |  |
| Failure test | Repairs and reconverges as designed |  |  |
| Restoration | Returns cleanly with no stale state |  |  |

## Acceptance rule

Do not add the service layer until this chain agrees:

**LSDB → Prefix-SID → RIB → FIB → LFIB → observed labeled forwarding**

Any disagreement is a failed acceptance condition and should be resolved at the underlay or label-programming layer first.
