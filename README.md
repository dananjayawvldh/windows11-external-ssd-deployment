# SYS-001 | Windows 11 Manual Deployment on an External SSD

**System administration · Windows PE · CLI image deployment · UEFI/GPT**

A practical case study of deploying Windows 11 Pro onto a USB-connected SSD from Kali Linux and Windows PE, using Ventoy, DiskPart, DISM and BCDBoot instead of the conventional graphical installer.

**Project status:** Windows image application and external EFI boot-file creation succeeded. First Windows boot, independent internal Kali boot and sustained external SSD reliability are not yet verified in the recorded evidence.

> **Safety:** Disk cleaning and formatting erase the selected drive. Identify devices by model, bus, size and partition layout, not just disk numbers. Back up important files. Do not run this guide as an unattended script. Windows 11 booting from USB is an unofficial Windows To Go-style experiment, not a supported Windows To Go installation.

## Project objectives

- Prepare bootable Windows media using Linux.
- Diagnose storage, filesystem and USB transport errors.
- Deploy a Windows image with command-line tools.
- Configure a separate external EFI system partition.
- Avoid modifying the existing internal Kali Linux installation.
- Document real-world errors and their resolutions.

## Environment

| Component | Configuration |
|---|---|
| Computer | Huawei laptop, x64 UEFI |
| Internal drive | WD PC SN740 512 GB NVMe, GPT, Kali Linux |
| Internal layout | 976 MiB EFI, 460.3 GiB EXT4 root, 15.7 GiB swap |
| External drive | HS-SSD-E100 512 GB SATA SSD over USB |
| Installer | 16 GB USB flash drive (14.6 GiB usable) |
| Media tool | Ventoy 1.1.19 (case-study version) |
| Deployment tools | WinPE CMD, DiskPart, DISM, BCDBoot |
| Target OS | Windows 11 Pro |

The original **external** Kali installation was not preserved: its attempted filesystem shrink failed with an I/O error, and the drive was subsequently reformatted at the operator's request. The final design allocates the external SSD to Windows. The **internal** Kali installation was not targeted by destructive commands.

## Architecture

~~~mermaid
flowchart TD
    A[UEFI laptop] --> B[Internal NVMe: Kali Linux]
    A --> C[External USB SSD: Windows 11]
    A --> D[16 GB Ventoy USB]
    D --> E[Windows PE CMD]
    E --> F[DiskPart: GPT / EFI / MSR / NTFS]
    F --> G[DISM: Apply Windows image]
    G --> H[BCDBoot: External EFI boot files]
    H --> I[External UEFI boot: validation pending]
~~~

## Documentation

| Document | Contents |
|---|---|
| [A–Z deployment guide](docs/DEPLOYMENT.md) | Prerequisites, Linux commands, Ventoy, WinPE, DiskPart, DISM, BCDBoot and first boot |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | Actual errors, suspected causes, fixes and unresolved hardware risks |
| [Validation checklist](docs/VALIDATION.md) | Verified results, pending tests and acceptance criteria |
| [Evidence guide](screenshots/README.md) | Screenshot naming and redaction requirements |

## Key commands

These are examples from this specific lab. Read the full guide before using them.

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
select disk 1
detail disk
list volume
~~~

Disk 1 was verified as the external USB SSD in this session. Device numbering may change.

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
| External Windows first boot | Not yet verified |
| Internal Kali independent boot | Not yet verified |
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

This repository documents a personal lab, not a production-ready or officially supported Windows USB deployment. No Windows installation media, private logs or product keys are distributed.
