# Troubleshooting Log

Controlled failure drills and real build/troubleshooting findings from the lab, structured by symptom, checks, root cause, and fix.

---

## Controlled Failure Drills

### 1. R1 LAN-Facing Interface Shutdown (HSRP Failover)
- **Symptom:** HSRP fails over to `R2`; a continuous ping from `PC1` drops only a few packets.
- **What You Checked:** `show standby brief` on `R1` and `R2`, interface status, and continuous `ping` output from `PC1`.
- **Cause:** Shutting `R1`'s LAN-facing interface stopped its HSRP Hellos and pulled down its gateway path, letting `R2` take over as `Active` (with preemption restoring `R1` once re-enabled).
- **Fix:** Re-enabled the interface (`no shutdown`) and verified HSRP state and `PC1` reachability recovered.

### 2. R1–R3 Link Shutdown (OSPF Reroute)
- **Symptom:** OSPF adjacency over the `R1`–`R3` link drops, traffic reroutes via `R2` and `R3`, and external reachability stays up.
- **What You Checked:** `show ip ospf neighbor`, `show ip route ospf`, and external `ping` from a LAN host.
- **Cause:** Loss of the direct `R1`–`R3` transit path invalidated that route; OSPF converged onto the alternate path through `R2`.
- **Fix:** Brought the `R1`–`R3` link back up (`no shutdown`) and confirmed neighbor state returned to `FULL` and primary routes reconverged.

### 3. Subnet Excluded from NAT ACL
- **Symptom:** Staff (`172.16.0.0/24`) loses Internet/external reachability (`198.51.100.1`), while inter-VLAN / local pings still succeed.
- **What You Checked:** Local/inter-VLAN `ping`, `show ip route`, `show ip nat translations`, and `show ip nat statistics` on `R3`.
- **Cause:** The NAT/PAT ACL on `R3` no longer matched `172.16.0.0/24`, so outbound traffic was not translated.
- **Fix:** Restored the `172.16.0.0/24` permit entry in the NAT ACL and verified new ICMP translations appeared in `show ip nat translations`.

### 4. Mismatched Subnet Mask on OSPF Transit Link
- **Symptom:** OSPF neighbor drops or fails to form on the affected transit link, and remote OSPF routes disappear.
- **What You Checked:** `show ip ospf neighbor`, `show ip interface brief`, and interface IP/mask settings on both routers.
- **Cause:** Subnet mask mismatch on the shared link prevented OSPF adjacency formation.
- **Fix:** Matched the subnet mask (`30` bit mask) on both sides and confirmed the neighbor reached `FULL` and routes returned.

### 5. DHCP Snooping Trust Moved to Wrong Port
- **Symptom:** VLAN 10 clients stop receiving DHCP leases.
- **What You Checked:** `show ip dhcp snooping`, `show ip dhcp snooping binding`, and client `ipconfig /renew` or DHCP status.
- **Cause:** Moving `ip dhcp snooping trust` off the upstream/trunk path onto an untrusted or wrong port caused DHCP server replies (`DHCPOFFER`/`DHCPACK`) to be dropped by DHCP snooping.
- **Fix:** Restored `ip dhcp snooping trust` on the proper upstream trunk/port and confirmed clients obtained IP leases again.

---

## Build & Self-Discovery Findings

### 6. Native VLAN HSRP Peer Discovery Failure (VLAN 99)
- **Symptom:** `R1` showed HSRP group 99 (`VLAN 99`) as `Active` with an unknown Standby peer, while tagged `VLAN 10` and `VLAN 20` HSRP groups over the same trunk formed normally.
- **What You Checked:** `show standby brief` on `R1` and `R2`, trunk native VLAN settings, and sub-interface encapsulation configs.
- **Cause:** `R2`'s `VLAN 99` sub-interface used `encapsulation dot1Q 99` without `native`. Untagged native VLAN frames arriving at `R2` did not match a tagged-only sub-interface expectation, breaking HSRP peer negotiation.
- **Fix:** Configured `encapsulation dot1Q 99 native` on the matching sub-interface and verified HSRP `Active`/`Standby` negotiation completed.

### 7. OSPF Passive-Interface Optimization on Gateway Sub-interfaces
- **Symptom:** `R1` and `R2` formed unnecessary OSPF adjacencies with each other (`2.2.2.2`) across client/management VLAN sub-interfaces (`Gig0/0/2.10`, `.20`, `.99`).
- **What You Checked:** `show ip ospf neighbor` and `show ip route ospf` before and after applying passive interfaces.
- **Cause:** OSPF Hellos were sent out LAN/management sub-interfaces facing the switch trunk rather than only router-to-router transit links.
- **Fix:** Set those gateway sub-interfaces as `passive-interface` under `router ospf 1`, dropping redundant LAN OSPF adjacencies while keeping `172.16.0.0/24`, `172.16.1.0/26`, and `172.16.1.64/28` advertised in Area 0.

### 8. R3 Loopback OSPF Integration for DHCP Relay
- **Symptom:** VLAN 10 clients failed to get DHCP leases from `R3` even though `ip helper-address` pointed to `R3`'s loopback IP on `R1` and `R2`.
- **What You Checked:** Gateway `ip helper-address` configuration, `R1`/`R2` routing tables for `R3`'s loopback prefix, and client DHCP requests.
- **Cause:** `R3`'s `Loopback0` was not advertised into OSPF Area 0, so `R1` and `R2` had no route to forward unicast DHCP relay packets to it.
- **Fix:** Added `R3`'s `Loopback0` to OSPF Area 0 (`ip ospf 1 area 0`), verified route propagation on `R1` and `R2`, and confirmed VLAN 10 DHCP leases succeeded.
