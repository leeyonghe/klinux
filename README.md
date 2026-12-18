# KLinux

**English** | [한국어](README.ko.md)

**A light, tidy desktop with solid server features.**
KLinux is a Debian-based Linux distribution that bundles a Korean-first environment, a clean desktop, enterprise server features, Zero Trust security, plus **K (케이)**, an AI assistant, and **A (에이)**, a coding assistant, both running entirely on your own PC.

> ⚠️ **Development preview.** Use it for testing only. It is not yet recommended for production servers or PCs with important data.

- Website: https://klinux.store
- How it was built (lecture series 1–12, Korean): [KLinux 배포판 만들기](https://leeblog.store/category/klinux-%EB%B0%B0%ED%8F%AC%ED%8C%90-%EB%A7%8C%EB%93%A4%EA%B8%B0/)
- APT repository for KLinux tool updates: [leeyonghe/klinux-apt](https://github.com/leeyonghe/klinux-apt)

## Versions

| Version | Base | Status | Contents |
|---|---|---|---|
| **1.1 preview** | Debian 13 (trixie) | **Available now: Desktop and Server, x86_64 and ARM64** | Disk installer, two desktop looks, FIPS 140-3 module, AI assistant K and more ([below](#coming-in-the-11-preview-in-preparation)) |
| **1.0 preview** | Debian 12 (bookworm) | End of life (superseded by 1.1) | PC (amd64) desktop Live ISO |

## Download

**1.1 preview, Desktop x86_64 (recommended):** [Releases → v1.1-preview](https://github.com/leeyonghe/klinux/releases/tag/v1.1-preview) — `KLinux-20261217-2225-desktop-amd64.iso` (about 2.0 GB, includes K and A; its AI model is downloaded on first use)

**1.1 preview, Server x86_64:** same page — `KLinux-20261217-2240-server-amd64.iso` (about 1.8 GB, no graphical desktop, text installer). 

**1.1 preview, Server ARM64 (UEFI):** same page — `KLinux-20261218-1123-server-arm64.iso` (about 1.9 GB), with the ARM builds of K's and A's AI engine.

**1.1 preview, Desktop ARM64 (UEFI):** same page — `KLinux-20261218-1336-desktop-arm64.iso` (about 2.1 GB, includes K and A). ARM64 builds were boot-tested in QEMU, not yet on real ARM hardware.

Check every file with `SHA256SUMS`.

**Docker image (server tools, x86_64 and ARM64):** [lyhdra99/klinux](https://hub.docker.com/r/lyhdra99/klinux) — Debian 13 with the KLinux commands, OpenSCAP, Ansible and lynis.

```bash
docker run --rm -it lyhdra99/klinux
```

The older 1.0 preview is still on the [v1.0-preview](https://github.com/leeyonghe/klinux/releases/tag/v1.0-preview) page; its details follow.

| Item | Details |
|---|---|
| File | `KLinux-20261213-1436-amd64.iso` (about 1.5 GB) |
| Hardware | 64-bit x86_64, boots with both UEFI and BIOS |
| Base | Debian 12 (bookworm), kernel 6.1 |
| Type | Live ISO (runs without installing) |

Verify the download with the `SHA256SUMS` file attached to the release.

```bash
sha256sum -c SHA256SUMS                                  # Linux / macOS
```
```powershell
Get-FileHash .\KLinux-*-amd64.iso -Algorithm SHA256      # Windows PowerShell
```

### How to run

1. **From USB**: write the ISO to a USB stick with [balenaEtcher](https://etcher.balena.io/) or `dd`, then boot from it.
   ```bash
   sudo dd if=KLinux-*-amd64.iso of=/dev/sdX bs=4M status=progress conv=fsync   # sdX is the USB device
   ```
2. **In a virtual machine**: attach the ISO to Hyper-V (Generation 2, Secure Boot off), VirtualBox or KVM. 4 GB of RAM or more is recommended.
3. Choose **KLinux Live (amd64)** in the boot menu; you are logged in to the desktop automatically.
   - User `user` / password `live` (change it with `passwd` before enabling any remote access)

### What is in the 1.0 preview

| Area | Details |
|---|---|
| Korean | fcitx5 Hangul input, Noto CJK fonts, Korean locale, Seoul time zone |
| Performance | zram compressed swap, BBR, per-device I/O scheduler, earlyoom, low-latency kernel options |
| Desktop | XFCE-based: global menu bar, dock, round window buttons, rounded corners |
| Base security | firewalld deny-by-default, AppArmor (enforced profiles for web servers and the AI engine, `klinux-server mac`), kernel hardening, auditd, fail2ban, automatic security updates |
| Server features | `klinux-server`: Cockpit, Podman, KVM, OpenSCAP, fapolicyd, Pacemaker, eBPF, crypto policies, 4 Ansible roles |
| Zero Trust | `klinux-zerotrust`: public key + OTP, deny-by-default firewall and WireGuard management network, USBGuard, audit rules |

Limits of 1.0: no disk installer (Live only), and it does not boot with Secure Boot enabled.

## Coming in the 1.1 preview (in preparation)

**All 1.1 builds are available now: Desktop (with K and A) and Server, for x86_64 and ARM64.**

### Editions and architectures

| Edition | amd64 (PC, BIOS + UEFI) | arm64 (ARM servers, laptops, VMs; UEFI) |
|---|---|---|
| **Desktop** | Clean desktop + K + server features | Same (Windows programs via box64 translation, experimental) |
| **Server** | Server features only, no X Window (Korean text on the text console) | Same |

- Based on **Debian 13** (kernel 6.12, OpenSSL 3.5, XFCE 4.20)
- **Disk installer**: graphical (Calamares) on the desktop edition, text installer on the server edition. Btrfs by default, optional disk encryption (LUKS)
- **Secure Boot** support (Microsoft-signed shim + Debian-signed GRUB)

### AI assistant K

- Runs Qwen3-1.7B with llama.cpp **only on your PC**. Conversations never leave the machine.
- Open it with **Super+Space**; in a terminal, over SSH or on the server edition, chat with **`kei`** (or `케이`).
- **Listens (whisper.cpp) and speaks (espeak-ng)** in Korean, English, Chinese and Japanese.
- Answers KLinux how-to questions from a built-in guide and performs **only allowed actions** such as opening apps, searching, volume and timers. Shutdown and restart always ask first.
- Writing mode: `kei --spell` (spelling correction), plus `kei --lecture` (lecture style) and `kei --formal` (formal English, Chinese, Japanese) as beta, using a separate small model (Qwen2.5-1.5B, downloaded with `klinux-ai setup write`).
- The AI and voice models (about 1.5 GB) are downloaded once on first use with `klinux-ai setup`.

### Coding assistant A

- Runs Qwen2.5-Coder-Instruct (Apache-2.0) with llama.cpp **only on your PC**. 1.5B by default (about 1.1 GB); with 8 GB of RAM or more you can pick 7B (about 4.7 GB).
- Open the window with **Super+A**; in a terminal, over SSH or on the server edition, ask with **`ei`** (or `에이`): `cat app.py | ei "explain this"`, `ei -f app.py "find bugs"`, `ei --cmd "find files changed yesterday"`.
- A **only shows** code and commands; it never runs them.
- Editor integration: `klinux-code editor` prints a Continue config for VS Code / VSCodium (OpenAI-compatible `/v1`, autocompletion `/infill`).
- The model is downloaded once with `klinux-code setup` (`klinux-code setup large` for 7B) from Qwen's official repository and checked with SHA256.

### Desktop conveniences

| Feature | Details | Command |
|---|---|---|
| Look | Two looks switched with one command: top menu bar and dock (WhiteSur theme), or bottom taskbar and start menu (Fluent theme). A chooser appears after installation | `klinux-look mac / windows` |
| App store | Debian packages + Flathub apps in one place; Snap apps can be added in one step | `klinux-store`, `sudo klinux-store snap` |
| Power | Performance on AC power, power saving on battery, switched automatically | `klinux-power` |
| Devices and connectivity | Bluetooth, NFC card readers (libnfc, pcscd), LTE/5G modems (ModemManager), serial and CAN devices, network printers/scanners work out of the box (Bluetooth is off on the server edition) | |
| Personal backup | Encrypted, deduplicated backups to an external disk or NAS; restore a single file | `klinux-backup init / now / restore` |
| Firmware and disks | BIOS/SSD firmware updates, early warning of failing disks | `fwupdmgr`, `smartctl` |
| Remote desktop | Connect with Windows "Remote Desktop Connection" (off by default) | `sudo klinux-server enable rdp` |
| Updates | KLinux tools are installed as .deb packages and updated from a signed APT repository | `sudo apt update && sudo apt upgrade` |

### Security

- **Privacy**: browser sandboxing (firejail), a different MAC address per Wi-Fi network, encrypted DNS (`sudo klinux-server enable private-dns`)
- **FIPS 140-3 validated module**: **OpenSSL FIPS Provider 3.5.9**, NIST CMVP certificate #5586, built from source following its security policy. Enable it with `sudo klinux-server fips enable`.
  What is validated is this cryptographic module; **the KLinux distribution as a whole is not FIPS certified.**
- A `FIPS` level for the system-wide crypto policy; Zero Trust and FIPS can be used together

### Enterprise server features

| Feature | In KLinux | Command |
|---|---|---|
| Web console, containers, virtualization | Cockpit, Podman/Buildah/Skopeo, KVM | `klinux-server enable cockpit / podman / kvm` |
| Compliance scanning | OpenSCAP + **automatically generated remediation scripts (bash and Ansible)** for failed rules | `klinux-server scan standard` |
| System health report | lynis + debsecan, **fleet-wide checks**, plain-language explanations from K | `klinux-server insights / fleet / explain` |
| Configuration automation | **14 Ansible roles** (users, SSH, crypto/FIPS, certificates, LVM, logging, audit, Podman, patching …) | `klinux-server roles` |
| System snapshots | Btrfs + Snapper: automatic snapshots before and after updates, **undo with one command**, **boot into a snapshot from the boot menu** | `klinux-snapshot last-update-undo` |
| Text-mode setup tool | Keyboard-driven administration screen (server edition, SSH) | `sudo klinux-setup` |
| Unattended installs | Generates an answer file to install many machines the same way | `klinux-server autoinstall` |
| Storage | **Stratis** (built from source), **VDO** (deduplication and compression), LVM thin provisioning | `klinux-server enable stratis` |
| High availability | Pacemaker/Corosync + OCFS2, DRBD, SBD | `klinux-server enable cluster` |
| Monitoring, other distros' apps | Prometheus node exporter (off by default), distrobox | `klinux-server enable monitoring` |
| Windows programs | Double-click an .exe → Wine is installed once, then the program runs | `klinux-server enable windows` |

## Building it yourself

The configuration and scripts that build the ISO (Debian live-build, run in Docker) are kept in a separate project. The lecture series explains the build step by step.

## License

The parts written for KLinux (build scripts, configuration, `klinux-*` commands, K, etc.) are licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE) for the full text and [NOTICE](NOTICE) for the copyright notice and the list of bundled software.

KLinux is made of Debian packages, and each included program keeps its own license.
Components built from source and included: OpenSSL FIPS Provider (Apache-2.0), llama.cpp and whisper.cpp (MIT), Qwen3 (Apache-2.0), Stratis (MPL-2.0 / Apache-2.0), grub-btrfs (GPL-3.0), WhiteSur themes (MIT / GPL-3.0), Fluent themes (GPL-3.0).
Apple, macOS, Microsoft and Windows are trademarks of their respective owners; KLinux is not affiliated with them and contains none of their logos, fonts or wallpapers.
