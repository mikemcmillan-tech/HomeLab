# Building a Second Proxmox VE Host (HP Z230)

**Date:** December 2026
**Skills:** Hardware installation · BIOS/UEFI configuration · Proxmox VE · Linux package management · Static IP addressing · Structured troubleshooting

## Summary

I converted a retired HP Z230 workstation into a second Proxmox VE 9.3 hypervisor. That meant installing SATA storage and a 4-port Intel gigabit NIC, configuring UEFI virtualization (VT-x/VT-d), and deploying the host on a static address. I worked through six issues along the way, including a repository authentication failure (HTTP 401), and documented each one.

**Why a second host:** network experiments (firewall, VLANs) run on a dedicated machine, isolated from the host that runs household services. A misconfiguration on the lab box can't take down production.

---

## Hardware

| Component | Detail |
|---|---|
| Machine | HP Z230 SFF workstation |
| CPU | Intel Xeon E3-1241 v3 (4 cores / 8 threads, no integrated graphics) |
| RAM | 16 GB DDR3 |
| Boot disk | Patriot P210 512 GB SATA SSD (added) |
| GPU | NVIDIA Quadro K620 (required for video output) |
| Onboard NIC | Intel I217-LM, used for Proxmox management |
| Add-in NIC | Supermicro 4-port Intel 82576 gigabit (added), reserved for a virtual firewall |

**Data handling:** the Z230 came with an M.2 drive holding a previous owner's Windows installation. I removed it unused and set it aside for a secure wipe.

---

## Network Design

| Host | IP | Role |
|---|---|---|
| pve | 10.0.0.250 | Production services (media server, DNS filtering, home automation) |
| pbs | 10.0.0.251 | Proxmox Backup Server |
| **lab** | **10.0.0.253** | **Network lab (firewall, VLANs, directory services)** |

- FQDN `lab.home.lan`, `10.0.0.253/24`, gateway `10.0.0.1`
- Management traffic on the onboard NIC. The 4-port NIC stays disconnected until the firewall build.

---

## Implementation

### 1. Hardware
- Removed the optical drive and reused its SATA power and data cables for the SSD (connected to SATA0).
- Removed the M.2 PCIe adapter card and installed the 4-port NIC in that slot using the low-profile bracket.

### 2. BIOS/UEFI
| Setting | Before | After | Why |
|---|---|---|---|
| VT-x | Disabled | Enabled | Required to run virtual machines |
| VT-d | Disabled | Enabled | Allows passing the 4-port NIC directly to a firewall VM |
| After Power Loss | Off | On | Host recovers on its own after an outage |
| SATA mode | AHCI | AHCI | Already correct |

The BIOS detected the SSD and all five network ports before any OS was installed, which confirmed the hardware.

### 3. Installation media
- Verified the ISO's SHA256 against the published checksum before flashing:
  ```powershell
  Get-FileHash .\proxmox-ve_9.3-1.iso -Algorithm SHA256
  ```
- Confirmed the target IP was unused before assigning it.

### 4. Installation
- UEFI boot; Proxmox VE 9.3 installed to the SSD (ext4).
- Replaced the DHCP-offered address with a static IP so the server's address can't change or conflict.
- Generated the root credential in a password manager before entering it.

### 5. Post-install hardening and updates
- Switched from the subscription-only enterprise repositories to the no-subscription repository.
- Applied all updates and rebooted into the new kernel.

---

## Verification

| Check | Result |
|---|---|
| Ping from workstation | Replies from 10.0.0.253, TTL 64 ✅ |
| Web management UI | Reachable at `https://10.0.0.253:8006` ✅ |
| CPU | All 8 threads detected ✅ |
| Package updates | `apt update` clean, system up to date ✅ |
| Kernel after reboot | `7.0.14-36-pve` ✅ |

---

## Troubleshooting

I worked each issue the same way: gather information, form a hypothesis, test it, fix, then document.

| Symptom | Evidence | Root cause | Resolution |
|---|---|---|---|
| No video on first boot | Monitor connected to motherboard DisplayPort | Xeon E3-1241 v3 has no integrated graphics | Connected to the discrete GPU |
| System attempted a network (PXE) boot | No OS on disk, no boot media inserted | Expected fallback order | Booted install media from the one-time boot menu |
| USB drive not detected by the imaging tool | Drive not visible through the USB hub | Faulty drive or hub | Replaced the drive |
| Imaging tool failed to start its write process | Checksum already verified, so the image wasn't the issue | Helper process lacked admin privileges | Ran the tool elevated |
| Graphical installer cropped; disk selection not visible | Controls rendered off-screen | Installer resolution vs. display scaling | Used the text-mode installer instead of selecting a disk blind |
| Package update task failed (exit code 100) | `apt update`: Debian repos succeeded; `enterprise.proxmox.com` returned **401 Unauthorized** | Enterprise repos require a paid subscription | Disabled the enterprise repos, enabled no-subscription, and confirmed a clean update |

---

## Key Takeaways

- **Know the hardware first.** Checking the CPU spec explained the video issue right away.
- **Read the reply, not the summary.** A ping where *my own host* replies "Destination host unreachable" means ARP failed on the local subnet, even though Windows counts it as received.
- **Isolate variables.** Since the Debian repos worked, the 401 couldn't be DNS or internet. It was authorization.
- **Don't act blind on destructive steps.** I switched installers rather than select a disk I couldn't see.
- **Servers get static addresses** so other devices and services can rely on them.

---

## Certification Alignment

| Certification | Topics practiced |
|---|---|
| CompTIA A+ | Expansion cards, SATA storage, BIOS/UEFI, boot options, OS installation, troubleshooting methodology |
| CompTIA Network+ | Static vs. DHCP addressing, CIDR, ARP, ICMP/TTL, DNS, default gateway |
| CompTIA Linux+ | APT repositories, package and kernel updates, CLI |

---

## Next

Deploy OPNsense as a virtual firewall on this host using the 4-port NIC, and segment the lab network with VLANs. Before any change that touches the home network, I'll write a rollback plan and take a snapshot.
