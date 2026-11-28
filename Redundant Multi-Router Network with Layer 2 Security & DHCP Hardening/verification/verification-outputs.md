# Verification Outputs

Selected CLI `show` outputs confirming normal lab operation across switching, gateway redundancy, routing, NAT, ACLs, and Layer 2 security.

---

## Switching, HSRP & OSPF

```text
SW1# show etherchannel summary
Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------
1      Po1(SU)           LACP   Fa0/23(P) Fa0/24(P)

R1# show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gig         10   110 P Active   local           172.16.0.3      172.16.0.1     
Gig         20   110 P Active   local           172.16.1.3      172.16.1.1     
Gig         99   110 P Active   local           172.16.1.67     172.16.1.65    

R3# show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   FULL/BDR        00:00:36    172.16.2.5      GigabitEthernet0/0/1
1.1.1.1           1   FULL/BDR        00:00:35    172.16.2.1      GigabitEthernet0/0/0

```

## NAT, ACLs & Layer 2 Security

```text
R3# show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 203.0.113.1:1     172.16.0.12:1      198.51.100.1:1     198.51.100.1:1
icmp 203.0.113.1:2     172.16.0.12:2      198.51.100.1:2     198.51.100.1:2
icmp 203.0.113.1:3     172.16.0.12:3      198.51.100.1:3     198.51.100.1:3
icmp 203.0.113.1:4     172.16.0.12:4      198.51.100.1:4     198.51.100.1:4

R1# show access-lists
Extended IP access list 101
    10 permit tcp 172.16.0.0 0.0.0.255 host 172.16.1.10 eq www
    20 permit tcp 172.16.0.0 0.0.0.255 host 172.16.1.10 eq 443
    30 deny ip 172.16.0.0 0.0.0.255 172.16.1.0 0.0.0.63
    40 permit ip any any (189 match(es))
Extended IP access list 102
    10 permit tcp 172.16.1.64 0.0.0.15 any eq 22 (2 match(es))
    20 deny ip any any (16 match(es))

SW1# show ip dhcp snooping
Switch DHCP snooping is enabled
DHCP snooping is configured on following VLANs:
10
Interface                  Trusted    Rate limit (pps)
-----------------------    -------    ----------------
FastEthernet0/1            no         unlimited       
FastEthernet0/2            no         unlimited       
FastEthernet0/23           yes        unlimited       
GigabitEthernet0/1         yes        unlimited       
FastEthernet0/24           yes        unlimited       
Port-channel1              no         unlimited       

SW1# show port-security
Secure Port MaxSecureAddr CurrentAddr SecurityViolation Security Action
               (Count)       (Count)        (Count)
--------------------------------------------------------------------
        Fa0/1        1          1                 0         Shutdown
        Fa0/2        1          1                 0         Shutdown
