# Network Architecture

## 1. Overview

The homelab uses a segmented virtual network architecture hosted on Proxmox VE. The design separates the host management network from isolated lab workloads while providing secure remote administration.

The network is being developed in phases. This document distinguishes between currently deployed infrastructure and planned components.

## 2. Current Network Architecture

### Physical Infrastructure

| Component | Configuration |
|---|---|
| Hypervisor | Proxmox VE 9.3.1 |
| Physical NIC | Intel I219-LM Gigabit Ethernet |
| Network connection | Ethernet via powerline adapter |
| Home router | AT&T gateway |
| Hypervisor hostname | `pve` |

### Proxmox Network Interfaces

| Interface | Type | Purpose | Status |
|---|---|---|---|
| `nic0` | Physical NIC | Physical network connection | Deployed |
| `vmbr0` | Linux bridge | Home LAN and Proxmox management | Deployed |
| `vmbr1` | Linux bridge | Isolated virtual lab network | Deployed |

**vmbr0 — Management / Home LAN**

- Connected to the physical Ethernet interface `nic0`.
- Provides connectivity to the existing home network.
- Hosts the Proxmox management interface.
- Currently uses a static IP configuration.

**vmbr1 — Isolated Lab Network**

- Virtual bridge without a physical network interface.
- Provides Layer 2 connectivity between attached virtual machines.
- Does not directly connect to the physical home LAN.
- Intended to host isolated lab workloads behind a virtual firewall.

## 3. Remote Access Architecture

### Tailscale VPN

Tailscale provides secure remote access to the Proxmox host without exposing its management interface directly to the public internet.

**Deployed configuration:**

| Component | Configuration |
|---|---|
| VPN solution | Tailscale |
| Underlying protocol | WireGuard |
| Proxmox operating system | Debian GNU/Linux 13 |
| Tailscale service | `tailscaled` |
| DNS integration | Disabled using `--accept-dns=false` |
| Automatic startup | Enabled |
| Remote management port | TCP 8006 |

Tailscale establishes encrypted connectivity between authorized devices through a private network called a tailnet.

The Proxmox host and MacBook Air are both registered devices.

### Remote Access Verification

The following tests were completed successfully:

- Installed Tailscale using its official Debian package repository.
- Authenticated the Proxmox host.
- Connected the MacBook Air to the same tailnet.
- Verified connectivity using ICMP ping.
- Accessed the Proxmox web interface through its Tailscale address.
- Repeated the access test using an external mobile hotspot.
- Confirmed that the `tailscaled` service is enabled and active.

**Result:** Remote management was successfully verified outside the home network.

### Security Decisions

- No public port forwarding is required.
- Proxmox management port TCP 8006 is not intentionally exposed to the public internet.
- Remote access is provided through authenticated Tailscale connectivity.
- Tailscale DNS integration is disabled on the Proxmox host to avoid changing its existing DNS configuration.
- Device membership and access policies are managed through the Tailscale administration console.

## 4. Planned Network Architecture

### OPNsense Virtual Firewall

The next major networking milestone is deploying OPNsense as a virtual firewall and router.

| Interface | Proxmox Bridge | Intended Role |
|---|---|---|
| WAN | `vmbr0` | Upstream home network |
| LAN | `vmbr1` | Isolated lab network |

The OPNsense VM will provide:

- Routing between the lab and upstream network.
- Stateful firewall enforcement.
- DHCP services for lab devices.
- Network segmentation.
- Controlled outbound internet access.
- Logging and traffic visibility.

The intended security model is to deny unsolicited access from the lab network to the existing home LAN while selectively allowing required outbound traffic.

The Proxmox management interface will remain accessible independently of the lab network.

**Important:** Because the firewall is virtualized on the same physical host