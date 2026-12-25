# CS 332 Lab Handbook: Rocky Linux Server Lab

A 34-page, step-by-step handbook documenting a small server environment I built and
hardened for **CS 332: Systems & Security Administration** at the University of Oregon
(Fall 2026).

**[Read the handbook (PDF)](Shane_Powell_CS332_Handbook.pdf)**

## What I built

Two Rocky Linux 10.2 virtual machines in Oracle VirtualBox on an isolated host-only
network, set up the way a small production server would be:

- **Verified installs:** every download checked against its published SHA-256 checksum
- **Access control:** a named admin account with sudo via the `wheel` group
- **SSH hardening:** key-only logins, root login disabled, and a user allowlist
- **Resilient storage:** mirrored ZFS pools with LZ4 compression, checksumming and
  snapshot rollback
- **File sharing:** a ZFS dataset exported over NFS to one client host, with root
  squashing; the client serves a website from the share through Apache
- **Containers:** nginx, a chess server and an Icecast internet-radio stack running as
  rootless Podman containers, managed by systemd (Quadlet), with passwords kept as
  Podman secrets
- **Network security:** only the required services opened in firewalld, and SELinux
  left enforcing (handled with labels and booleans instead of being turned off)
- **Reliability:** every service comes back on its own after a reboot

## Services and ports

| Port | Service | Host |
|---|---|---|
| 22/tcp | SSH (keys only) | Both VMs |
| 80/tcp | Apache serving the NFS share | Client |
| 2049/tcp | NFS | Server |
| 8080/tcp | nginx (Podman) | Server |
| 5000/tcp | Chess server (Podman) | Server |
| 5001/tcp | Radio request desk (Podman) | Server |
| 8000/tcp | Icecast stream (Podman) | Server |

## Tools

Rocky Linux 10.2, Oracle VirtualBox 7.2, OpenSSH, sudo, firewalld, SELinux, ZFS, NFS,
Apache, nginx, Podman, Quadlet/systemd, PowerShell.

## Contents

1. Hypervisor and virtual machine setup
2. Sudo and SSH hardening
3. ZFS on Linux
4. NFS on ZFS
5. Containers with Podman
6. Appendix: ports, services and useful commands
