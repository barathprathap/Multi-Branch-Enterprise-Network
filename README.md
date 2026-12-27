# Multi-Branch Enterprise Network (Cisco Packet Tracer)

A lab network with a head office and one branch.

## Topology
![Topology](screenshots/01-topology.png)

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
![VLANs](screenshots/02-vlans.png)
![EtherChannel](screenshots/03-etherchannel.png)
![OSPF neighbours](screenshots/04-ospf-neighbors.png)
![Successful pings](screenshots/05-ping-success.png)
![Guest ACL test](screenshots/06-guest-acl-test.png)
