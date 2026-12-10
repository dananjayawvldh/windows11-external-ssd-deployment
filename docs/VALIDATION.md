# Validation and acceptance criteria

[Back to project](../README.md)

## Verified from recorded console output

- [x] Full installer USB capacity detected and Ventoy installed.
- [x] Windows PE booted and reached disk selection and CMD.
- [x] External USB SSD model verified in DiskPart.
- [x] External GPT, EFI, MSR and NTFS partitions created.
- [x] DISM reached 100% and reported successful completion.
- [x] BCDBoot reported boot files successfully created on the designated external EFI partition.

## Pending independent verification

- [ ] Original ISO independently authenticated against official checksum.
- [ ] Completed SMART self-test and sustained external SSD read/write stability.
- [ ] Windows 11 first boot and OOBE.
- [ ] Windows edition, license, UEFI mode, drivers and updates verified.
- [ ] Internal Kali independent boot with both USB devices disconnected.
- [ ] Internal root filesystem, applications and important files checked.
- [ ] Both systems pass repeated clean shutdown and boot cycles.

## Acceptance criteria

Windows boots from the external SSD without the installer USB, and Kali independently boots from the internal NVMe with the external SSD removed. No new transport errors occur during representative workloads. Maintain independent backups and avoid trusting the USB SSD with irreplaceable data until stability is established.

**Current status:** Image deployment and EFI boot files verified; overall system acceptance pending. Original external Kali was reformatted by request; it was not preserved.
