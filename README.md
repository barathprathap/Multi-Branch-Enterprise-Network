# Multi-Branch Enterprise Network (Cisco Packet Tracer)

A lab network with a head office and one branch.

## Topology
![Topology](01-topology.png)

## Features
- VLANs for HR, IT and Guest, with inter-VLAN routing
- OSPF between head office and branch
- DHCP and NAT
- ACL blocking Guest from internal networks
- EtherChannel and STP redundancy
- Port security and SSH

## Files
- The `.pkt` file: Packet Tracer project
- `network_configs.txt`: device configurations

## Test Results
![VLANs](02-vlans.png)
![EtherChannel](03-etherchannel.png)
![OSPF neighbours](04-ospf-neighbors.png)
![Successful pings](05-ping-success.png)
![Guest ACL test](06-guest-acl-test.png)
