# Troubleshooting

# Incident 001: Proxmox Network Connectivity Failure

**Date:** December 15, 2026  
**System:** Dell OptiPlex 7050 SFF  
**Platform:** Proxmox VE 9.3-1  
**Severity:** Low — Host remained operational, but web management was inaccessible.

## 1. Incident Summary

The Proxmox host became inaccessible through its web management interface following an unexpected shutdown. The host remained operational locally, but connections from the MacBook and network gateway failed.

## 2. Environment

| Component | Configuration |
|---|---|
| Hypervisor | Proxmox VE 9.3-1 |
| Host hardware | Dell OptiPlex 7050 SFF |
| Ethernet controller | Intel I219-LM |
| Linux driver | e1000e |
| Network interface | nic0 |
| Network bridge | vmbr0 |
| Host IP | 192.0.2.77 |
| Default gateway | 192.0.2.1 |
| Powerline adapter | TP-Link TL-PA9020P |

## 3. Symptoms

- Proxmox web interface was inaccessible from the MacBook.
- Ping requests to the Proxmox host failed.
- Proxmox could not reach the default gateway.
- ARP neighbor resolution returned FAILED.
- Physical Ethernet link remained active at 1 Gbps.
- Network interface reported zero received packets.

## 4. Troubleshooting Performed

1. Verified that the Proxmox host had the expected IP address and gateway.
2. Inspected the Linux network bridge configuration.
3. Confirmed that the physical Ethernet interface was attached to vmbr0.
4. Checked connectivity between Proxmox, the router, and the MacBook.
5. Inspected Ethernet interface statistics and confirmed zero received packets.
6. Verified the Intel I219-LM controller and e1000e driver.
7. Restarted the Proxmox host.
8. Power-cycled the downstairs powerline adapter.
9. Tested both Ethernet ports on the downstairs adapter.
10. Replaced the Ethernet cable connecting the OptiPlex to the adapter.
11. Inspected the upstairs powerline adapter and discovered its Ethernet connection to the router was disconnected.

## 5. Root Cause

The Ethernet cable connecting the upstairs TP-Link powerline adapter to the AT&T router was disconnected.

The powerline adapters still indicated an active powerline connection, and the downstairs adapter maintained a physical Ethernet link with the OptiPlex. However, the network path to the router was interrupted.

## 6. Resolution

Reconnected the Ethernet cable between the upstairs powerline adapter and the AT&T router.

Proxmox network connectivity was restored, and the web management interface became accessible again.

## 7. Lessons Learned

- A physical Ethernet link does not guarantee end-to-end network connectivity.
- Linux bridge status alone does not establish that the upstream network is reachable.
- ARP failures can help identify Layer 2 connectivity problems.
- Powerline adapters can maintain a powerline connection while their Ethernet connection to the router is disconnected.
- Physical network troubleshooting should precede unnecessary changes to host configuration.

## 8. Preventive Actions

- Label the Ethernet cable connecting the powerline adapter to the router.
- Document the physical network topology.
- Avoid disconnecting network equipment during routine router maintenance.
- Consider a UPS for the Proxmox host and network equipment.

## 9. Final Status

**Resolved.** Proxmox management access was restored without reinstalling Proxmox or modifying its network bridge configuration.