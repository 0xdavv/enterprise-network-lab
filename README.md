# Enterprise Network Design and Implementation (Cisco Packet Tracer)

A three-floor office network serving four departments, with VLAN segmentation, gateway redundancy, dynamic routing and a guest wireless network.

**Status: work in progress.** Core switching and routing are configured and tested. Guest wireless, ACL verification and device hardening are not finished.

![Network topology](images/topology.png)

## Equipment

| Role | Devices |
|---|---|
| Edge routers | 2 x Cisco 2911 (R1, R2) |
| Distribution | 2 x Cisco 3560 (DSW1, DSW2) |
| Access | 3 x Cisco 2960 (ASW1 to ASW3) |
| Wireless | Cisco 2504 WLC, 1 lightweight AP |
| Services | 1 server (DHCP, DNS address for clients) |
| Outside | Simulated ISP router |

## VLAN and IP plan

| VLAN | Name | Subnet | Virtual gateway |
|---|---|---|---|
| 10 | ENG_STAFF | 192.168.10.0/24 | 192.168.10.1 |
| 20 | FINANCE | 192.168.20.0/24 | 192.168.20.1 |
| 30 | HR | 192.168.30.0/24 | 192.168.30.1 |
| 40 | OPS | 192.168.40.0/24 | 192.168.40.1 |
| 50 | GUEST_WLAN | 192.168.50.0/24 | 192.168.50.1 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 |
| 999 | NATIVE_UNUSED | none | none |

DSW1 uses `.2` and DSW2 uses `.3` on each VLAN interface.

## What is implemented

- 802.1Q trunks with an unused native VLAN (999)
- LACP EtherChannel between the distribution switches
- Rapid-PVST, with DSW1 as primary root and DSW2 as secondary
- Inter-VLAN routing on the multilayer switches
- HSRP, with DSW1 active and DSW2 standby
- OSPF area 0 with passive SVIs and default route advertisement
- Central DHCP server with relay (`ip helper-address`)
- PAT on both edge routers
- WLC with a registered access point

## Test results

| Feature | Result |
|---|---|
| VLANs, trunks, EtherChannel, STP | Verified with show commands |
| HSRP failover | Passed (priority change; link and device failure not yet tested) |
| OSPF adjacencies | FULL |
| DHCP, wired clients | Passed |
| NAT and simulated ISP reachability | Passed |
| AP registration | Passed |
| Guest ACL | Configured, enforcement not yet verified |
| Guest SSID and wireless client | Not working yet |

### Evidence

![HSRP state on DSW1](images/hsrp.png)
![EtherChannel summary](images/etherchannel.png)
![OSPF neighbours](images/ospf.png)

## Problems I hit and how I fixed them

| Problem | Cause | Fix |
|---|---|---|
| PCs got no DHCP address | Access ports still in VLAN 1 | Assigned ports to the correct VLANs |
| Management DHCP gave wrong settings | Default server pool was misconfigured | Corrected it and added a management pool |
| EtherChannel port suspended | LACP not consistent across members | Fixed channel config on both sides |
| NAT showed zero translations | No internal traffic had crossed the router | Generated client traffic and rechecked |

## Known issues and next steps

- [ ] Fix the guest SSID so the laptop can see and join it
- [ ] Verify guest isolation (`show ip interface vlan 50` disagrees with the running config)
- [ ] Add SSH, console and enable passwords, and login banners
- [ ] Configure port security
- [ ] Shut down unused ports and move them to VLAN 999
- [ ] Run full failover and end-to-end tests

## How to open

1. Install Cisco Packet Tracer (free with a Cisco Networking Academy account).
2. Download the `.pkt` file from this repository.
3. Open it and wait for the links to turn green before testing.

## Author

David Adenuga ([github.com/0xdavv](https://github.com/0xdavv))
