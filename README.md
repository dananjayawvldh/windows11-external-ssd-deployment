# SYS-001 | Windows 11 Manual Deployment on an External SSD

**System administration · Windows PE · CLI image deployment · UEFI/GPT**

A reusable, hardware-independent guide and practical case study for deploying Windows 11 Pro onto a USB-connected SSD from Kali Linux and Windows PE, using Ventoy, DiskPart, DISM and BCDBoot instead of the conventional graphical installer.

**Project status:** Image deployment, EFI boot-file creation, external Windows first boot and independent internal Kali boot succeeded in the reference lab (both boots confirmed by the project author). Long-term external SSD reliability remains unverified.

> **Safety:** Disk cleaning and formatting erase the selected drive. Identify devices by model, bus, size and partition layout, not just disk numbers. Back up important files. Do not run this guide as an unattended script. Windows 11 booting from USB is an unofficial Windows To Go-style experiment, not a supported Windows To Go installation.

## Project objectives

- Prepare bootable Windows media using Linux.
- Diagnose storage, filesystem and USB transport errors.
- Deploy a Windows image with command-line tools.
- Configure a separate external EFI system partition.
- Avoid modifying the existing internal Kali Linux installation.
- Document real-world errors and their resolutions.

## Hardware and software requirements

This guide is written for users of different laptop and desktop brands, not a particular model or storage capacity. The workflow targets compatible x64 UEFI PCs with USB boot support; it is not a guarantee of compatibility with every device.

| Component | General requirement |
|---|---|
| Computer | Windows 11-compatible x64 laptop or desktop (Intel or AMD supported processor) |
| CPU and memory | Compatible 64-bit CPU, at least 2 cores at 1 GHz, 4 GB RAM minimum; 8–16 GB recommended |
| Firmware | UEFI, Secure Boot capable, TPM 2.0; firmware must permit external USB boot |
| Graphics | DirectX 12 compatible with WDDM 2.0 driver |
| Existing system | Linux on a separate internal drive; Kali, Ubuntu, Debian, Fedora or other distributions with equivalent tools |
| Target drive | Reliable external USB SATA or NVMe SSD; enough capacity for EFI/MSR and at least 64 GB Windows storage; 128 GB or more recommended |
| Installer media | USB flash drive large enough for the selected ISO and Ventoy (16 GB or more recommended) |
| USB interface | USB 3.x recommended; compatible enclosure, cable and storage controller |
| Software | Official Windows 11 x64 ISO, valid license, Ventoy Linux release, WinPE CMD, DiskPart, DISM, BCDBoot |

See [Microsoft's system requirements](https://www.microsoft.com/en-us/windows/windows-11-specifications) before starting. Legacy BIOS-only and ARM64 systems are outside the tested scope. USB boot reliability, Secure Boot behavior and storage driver compatibility vary. No TPM or Secure Boot bypass is required or recommended.

**Disk identification:** The installer USB, external target and existing OS drive must be distinct devices. Never assume a disk number or drive letter from an example matches your machine.

The [reference lab case study](docs/CASE-STUDY.md) contains the author's actual hardware, original external Linux resize failure, diagnostics and final successful dual-drive boot results.

## Architecture

~~~mermaid
flowchart TD
    A[Compatible x64 UEFI PC] --> B[Internal drive: existing Linux]
    A --> C[External USB SSD: Windows 11]
    A --> D[Ventoy installer USB]
    D --> E[Windows PE CMD]
    E --> F[DiskPart: GPT / EFI / MSR / NTFS]
    F --> G[DISM: Apply Windows image]
    G --> H[BCDBoot: External EFI boot files]
    H --> I[External Windows UEFI boot]
~~~

## Documentation

| Document | Contents |
|---|---|
| [A–Z deployment guide](docs/DEPLOYMENT.md) | Prerequisites, Linux commands, Ventoy, WinPE, DiskPart, DISM, BCDBoot and first boot |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | Actual errors, suspected causes, fixes and unresolved hardware risks |
| [Validation checklist](docs/VALIDATION.md) | Verified results, pending tests and acceptance criteria |
| [Reference lab](docs/CASE-STUDY.md) | Original hardware and observed results |
| [Evidence guide](screenshots/README.md) | Screenshot naming and redaction requirements |

## Key commands

Read the full guide before using these commands. Disk numbers and WinPE drive letters are examples; substitute your verified values.

Linux disk identification:

~~~bash
findmnt -no SOURCE /
lsblk -o NAME,SIZE,MODEL,TRAN,FSTYPE,LABEL,MOUNTPOINTS
swapon --show
~~~

Windows PE disk identification:

~~~cmd
diskpart
list disk
select disk N
detail disk
list volume
~~~

Replace N with the verified external SSD disk number. Do not execute the placeholder literally.

Windows image deployment (after preparing and verifying the external NTFS and EFI partitions):

~~~cmd
dism /Get-ImageInfo /ImageFile:E:\sources\install.wim
dism /Apply-Image /ImageFile:E:\sources\install.wim /Name:"Windows 11 Pro" /ApplyDir:W:\ /CheckIntegrity
bcdboot W:\Windows /s S: /f UEFI
~~~

## Observed results

| Milestone | Result |
|---|---|
| Ventoy installation | Successful |
| Windows PE boot and CMD | Successful |
| External SSD GPT/EFI/MSR/NTFS layout | Created |
| DISM image application | 100%, operation completed successfully |
| BCDBoot | Boot files successfully created |
| External Windows first boot | Verified — successful (author confirmed) |
| Internal Kali independent boot | Verified — successful (author confirmed) |
| External SSD reliability | Not established; earlier I/O errors |

## Skills demonstrated

Linux storage administration, disk identification, SMART diagnostics, kernel log analysis, GPT/UEFI design, Windows image deployment, bootloader configuration, troubleshooting, risk management and technical documentation.

## Official references

- [Microsoft: Capture and apply Windows using a WIM file](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/capture-and-apply-windows-using-a-single-wim?view=windows-11)
- [Microsoft: DISM image management options](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/dism-image-management-command-line-options-s14)
- [Microsoft: BCDBoot command-line options](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/bcdboot-command-line-options-techref-di?view=windows-11)
- [Microsoft: Windows To Go overview](https://learn.microsoft.com/windows/deployment/planning/windows-to-go-overview)
- [Microsoft: Windows 11 download](https://www.microsoft.com/software-download/windows11)
- [Ventoy: installation guide](https://www.ventoy.net/en/doc_start.html)
- [Ventoy: WIMBOOT mode](https://www.ventoy.net/en/doc_wimboot.html)

This repository is a public learning guide supported by a successful personal lab; it is not a production-ready or officially supported Windows USB deployment. No Windows installation media, private logs or product keys are distributed.
