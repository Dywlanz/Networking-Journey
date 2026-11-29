```text

Current configuration : 2889 bytes
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname SW2
!
enable secret 5 $1$mERr$5.a6P4JqbNiMX01usIfka/
!
!
!
ip ssh version 2
ip domain-name lab.local
!
username admin secret 5 $1$mERr$5.a6P4JqbNiMX01usIfka/
!
ip arp inspection vlan 10
!
ip dhcp snooping vlan 10
no ip dhcp snooping information option
ip dhcp snooping
!
spanning-tree mode rapid-pvst
spanning-tree extend system-id
spanning-tree vlan 10,20,99 priority 28672
!
interface Port-channel1
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 switchport mode trunk
!
interface FastEthernet0/1
 switchport access vlan 10
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky 
 switchport port-security mac-address sticky 0001.C73E.EBC3
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/2
 switchport access vlan 20
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky 
 switchport port-security mac-address sticky 000C.CF1D.7707
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/3
 shutdown
!
interface FastEthernet0/4
 shutdown
!
interface FastEthernet0/5
 shutdown
!
interface FastEthernet0/6
 shutdown
!
interface FastEthernet0/7
 shutdown
!
interface FastEthernet0/8
 shutdown
!
interface FastEthernet0/9
 shutdown
!
interface FastEthernet0/10
 shutdown
!
interface FastEthernet0/11
 shutdown
!
interface FastEthernet0/12
 shutdown
!
interface FastEthernet0/13
 shutdown
!
interface FastEthernet0/14
 shutdown
!
interface FastEthernet0/15
 shutdown
!
interface FastEthernet0/16
 shutdown
!
interface FastEthernet0/17
 shutdown
!
interface FastEthernet0/18
 shutdown
!
interface FastEthernet0/19
 shutdown
!
interface FastEthernet0/20
 shutdown
!
interface FastEthernet0/21
 shutdown
!
interface FastEthernet0/22
 shutdown
!
interface FastEthernet0/23
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 ip arp inspection trust
 ip dhcp snooping trust
 switchport mode trunk
 channel-group 1 mode active
!
interface FastEthernet0/24
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 ip arp inspection trust
 ip dhcp snooping trust
 switchport mode trunk
 channel-group 1 mode active
!
interface GigabitEthernet0/1
 switchport trunk native vlan 99
 ip arp inspection trust
 ip dhcp snooping trust
 switchport mode trunk
!
interface GigabitEthernet0/2
 shutdown
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan99
 ip address 172.16.1.69 255.255.255.240
!
!
!
!
access-list 102 permit tcp 172.16.1.64 0.0.0.15 any eq 22
access-list 102 deny ip any any
line con 0
!
line vty 0 4
 access-class 102 in
 login local
 transport input ssh
line vty 5 15
 access-class 102 in
 login local
 transport input ssh
!
!
!
!
end
