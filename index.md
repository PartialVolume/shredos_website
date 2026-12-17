---
layout: home
title: ShredOS
subtitle: Minimal, Open-Source Bootable Disc Wipe Linux Distribution for Secure Disk Erasure and Sanitization
seo_title: ShredOS Official Free Disk Wipe & Data Erasure Software
---

**ShredOS** is a lightweight, fast-booting Linux distribution built specifically to securely erase hard drives, SSDs, and NVMe storage devices. Designed as a modern, actively maintained successor to DBAN, ShredOS boots directly into **nwipe** in seconds from a USB flash drive or PXE network environment, supporting both legacy BIOS and modern UEFI systems.

> **Official Source Notice:** `shredos.com` and [github.com/PartialVolume/shredos.x86_64](https://github.com/PartialVolume/shredos.x86_64) are the only official homes of ShredOS. Always verify SHA256 checksums and download images exclusively from the official GitHub Releases page.

[Download Latest Release on GitHub](https://github.com/PartialVolume/shredos.x86_64/releases){: .btn .btn-success .btn-lg}
[View Source Code](https://github.com/PartialVolume/shredos.x86_64){: .btn .btn-default .btn-lg}

---

### Why Choose ShredOS Disk Wipe Software??

| Feature | Details |
| :--- | :--- |
| **Wipe Engine** | Boots directly into **nwipe** with an interactive ncurses interface or fully unattended `nwipe.conf` automation. |
| **Erasure Standards** | DoD 5220.22-M 7 pass & 3 pass, HMG IS5 Enhanced, Gutmann, PRNG Stream, Schneier 7-pass, RCMP TSSIT OPS-II, BMB21-2019, Zero Fill, Ones Fill, Verify Ones, Verify Zeros, plus NIST SP 800-88 Rev. 1 Clear/Purge, **Hardware-Native Sanitize** (ATA Secure Erase & NVMe Block/Crypto Erase). |
| **Broad Hardware Support** | Full support for NVMe, SATA, PATA/IDE, SAS, SCSI, USB enclosures, and enterprise HBAs / Intel VMD controllers. |
| **Audit-Ready Certificates** | Automatically writes detailed PDF erasure certificates (with speed and temperature graphs) and JSON/text logs back to the boot USB drive by default or uploaded using ssh/ftp/tftp/http. |
| **Built-In Diagnostics** | Multi-console tools (`ALT+F1` to `ALT+F5`) including raw hex disk inspection [shredos_hexviewer](https://github.com/PartialVolume/shredos_hexviewer) ALT+F5, [SmartDMT smart data viewer](https://github.com/desertwitch/smartdmt) (ALT+F4), `smartctl`, `hdparm` HPA/DCO checks, `OpenSeaChest`, `SG3_Utils`, `nvme_cli` |
| **100% Free & Open Source** | No ads, no telemetry, no nagware, and no artificial drive size limits. |

---

### License & No Warranty
**Disclaimer:** ShredOS is a bootable aggregate distribution comprising thousands of third-party open-source programs (including Buildroot, the Linux kernel, and nwipe). No single overarching license covers the entire compilation; each included component remains subject to its own individual license terms.

**No Warranty:** ShredOS is distributed in the hope that it will be useful, but is provided "AS IS" with NO WARRANTY OF ANY KIND, express or implied, including but not limited to the implied warranties of merchantability, fitness for a particular purpose, and non-infringement, to the fullest extent permitted by applicable law. By using ShredOS, you do so strictly at your own risk. Neither the ShredOS project nor its contributors shall be held liable for accidental data loss or damages arising from its use.

---

### Quick Start in 3 Steps

1. **Download the Image:** Grab the latest `.img` file (64-bit `x86_64` or legacy 32-bit `i686`) from the [GitHub Releases](https://github.com/PartialVolume/shredos.x86_64/releases) page.
2. **Flash to USB:** Write the image directly to a USB stick using `dd`, Rufus, balenaEtcher, or copy it onto a **Ventoy** drive.
3. **Boot & Wipe:** Boot the target machine from USB. ShredOS loads into RAM and launches `nwipe` automatically—you can even unplug the USB stick once booted if you don't need logs saved back to it.

---

### Frequently Asked Questions

**Is ShredOS completely free and open-source?**
Yes. ShredOS and `nwipe` are 100% free, open-source software. There are no commercial paywalls, drive capacity restrictions, or feature locks. See [License and No Warranty](https://shredos.com/#license--no-warranty)

**How is ShredOS different from DBAN?**
DBAN has not been updated since 2015 and lacks support for modern UEFI systems, NVMe SSDs, USB 3.x controllers, and hardware-level sanitization. ShredOS is actively maintained with modern Linux kernels, full UEFI boot support, native NVMe/ATA Sanitize commands, and automated PDF erasure certificates.

**Can ShredOS securely wipe SSDs and NVMe drives?**
Yes. Alongside multi-pass and single-pass software overwrites, nwipe natively supports modern firmware-level Sanitize (Block Erase and Crypto Erase) supported by modern SSD/NVMe drives, in the Nwipe GUI, clearing over-provisioned flash blocks that software writes cannot reach. For older SSDs, ATA Secure Erase and Enhanced Secure Erase are available via command line tools, though they are not currently supported in the nwipe GUI.

**Does ShredOS support UEFI and Secure Boot?**
ShredOS supports native **UEFI** booting (on 64-bit `x86_64` builds) as well as legacy BIOS/CSM mode. However, the ShredOS bootloader is not signed for **Secure Boot**, so Secure Boot must be disabled in your system's UEFI/BIOS firmware settings before booting from the ShredOS USB drive.

---

### Contribute to This Site

Notice outdated documentation or want to add hardware compatibility notes? Every page on `shredos.com` is open source—click **"Edit this page"** below to submit a pull request on GitHub.
