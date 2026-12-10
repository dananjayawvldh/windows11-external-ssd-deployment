# Validation and acceptance criteria

[Back to project](../README.md)

## Verified from recorded console output

- [x] Full installer USB capacity detected and Ventoy installed.
- [x] Windows PE booted and reached disk selection and CMD.
- [x] External USB SSD model verified in DiskPart.
- [x] External GPT, EFI, MSR and NTFS partitions created.
- [x] DISM reached 100% and reported successful completion.
- [x] BCDBoot reported boot files successfully created on the designated external EFI partition.

## Verified by the project author

- [x] Windows 11 successfully booted from the external SSD.
- [x] Internal Kali Linux independently booted successfully.

These two results are author-reported; boot screenshots have not been added. Readers must verify both boots on their own hardware.

## Pending independent verification

- [ ] Original ISO independently authenticated against official checksum.
- [ ] Completed SMART self-test and sustained external SSD read/write stability.
- [ ] Full Windows OOBE and post-installation checks documented.
- [ ] Windows edition, license, UEFI mode, drivers and updates verified.
- [ ] Internal root filesystem, applications and important files checked.
- [ ] Both systems pass repeated clean shutdown and boot cycles.

## Acceptance criteria

For each reader: confirm Windows boots from the external SSD without the installer USB, and the existing Linux OS independently boots from its internal drive with the external SSD removed. No new transport errors occur during representative workloads. Maintain independent backups and avoid trusting the USB SSD with irreplaceable data until stability is established.

**Current status:** Image deployment, EFI boot files and both OS boots succeeded in the reference lab; sustained reliability and remaining post-installation checks are pending. Original external Kali was reformatted by request; it was not preserved.
