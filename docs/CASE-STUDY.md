# Reference lab — SYS-001

[Main guide](../README.md) · [Deployment](DEPLOYMENT.md) · [Troubleshooting](TROUBLESHOOTING.md)

This page records the hardware and observations from one completed lab. None of the device names, capacities or drive letters are universal requirements.

## Hardware used

| Component | Reference configuration |
|---|---|
| Computer | Huawei x64 UEFI laptop |
| Existing OS | Kali Linux on WD PC SN740 512 GB NVMe |
| Internal partitions | 976 MiB EFI, 460.3 GiB EXT4 root, 15.7 GiB swap |
| External target | HS-SSD-E100 512 GB SATA SSD, USB adapter |
| Installer | 16 GB flash drive (14.6 GiB usable) |
| Software | Ventoy 1.1.19, WinPE, DiskPart, DISM, BCDBoot |
| Windows edition | Windows 11 Pro |

Linux mapping in the final preparation session: /dev/nvme0n1 (internal OS), /dev/sda (external target), /dev/sdb (installer). WinPE mapping: Disk 0 (internal), Disk 1 (external), Disk 2 (installer). ISO E:, external EFI S:, external Windows W:. Never reuse these identifiers without checking.

## Historical storage incident

The external SSD originally held Kali Linux on an MBR extended partition with EXT4 logical partition 5 and swap partition 6. An initial inspection found 117.10 GiB of raw free filesystem blocks and an approximately 83 GiB OpenVPN log. After clearing the unnecessary log, the mounted filesystem reported 177 GiB available.

The operator unmounted the external filesystem, backed up the partition table and ran e2fsck and resize2fs -P. The estimated minimum filesystem size was 68,536,754 blocks of 4 KiB (261.45 GiB). A shrink attempt to 300 GiB failed during block relocation with an input/output error. No successful 150 GiB shrink was established. The operator subsequently chose to erase the external disk; the previous **external** Kali installation was not preserved. The internal Kali installation remained the preservation target.

Diagnostic findings:

- SMART overall result PASSED, temperature 30°C, reallocated sectors 0, five historical ATA errors.
- Kernel reported UAS abort/reset, data phase and I/O errors, and USB descriptor error -71.
- A non-destructive 4 GiB read completed at approximately 413 MB/s.
- Completed SMART self-test, sustained write test and root cause were not established.

These observations do not guarantee that the drive or enclosure is reliable.

## Final deployment

The installer USB was restored to full usable capacity, Ventoy was installed, and the Windows ISO was copied again following initial boot/setup errors. Windows Setup rejected the USB target through its normal graphical workflow. DiskPart created GPT, a 300 MB FAT32 EFI partition, a 16 MB MSR and an NTFS Windows partition consuming the remaining capacity.

DISM completed Windows image application at 100%, and BCDBoot reported successful creation of EFI boot files on the external drive. The project author subsequently confirmed successful first boot of Windows from the external SSD and independent boot of Kali from the internal drive.

## Results

| Test | Status |
|---|---|
| Windows image application | Successful, console evidence |
| External EFI boot files | Successful, console evidence |
| External Windows first boot | Successful, author confirmed |
| Internal Kali independent boot | Successful, author confirmed |
| Sustained SSD reliability | Not established |
| ISO authenticity | Not independently verified |

This is one successful reference deployment, not proof that every x64 computer, USB controller or Windows build supports external Windows boot. See the [general guide](DEPLOYMENT.md) before attempting the procedure on other hardware.
