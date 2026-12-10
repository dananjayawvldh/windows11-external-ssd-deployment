# A–Z Windows 11 CLI deployment

[Back to project](../README.md) · [Troubleshooting](TROUBLESHOOTING.md) · [Validation](VALIDATION.md)

> **Destructive operations:** The target external SSD will be erased. Back up files to independent storage. Stop if a disk identity is uncertain, any I/O error recurs or a command fails. This is an unsupported Windows 11 USB boot experiment, not a production deployment or a guide to preserving an existing external Linux installation.

## 1. Prerequisites

- Compatible x64 UEFI PC with USB boot support, TPM 2.0, Secure Boot capability, supported processor, at least 4 GB RAM and suitable graphics. See [official Windows 11 requirements](https://www.microsoft.com/en-us/windows/windows-11-specifications).
- Existing Linux installation on a separate internal drive (Kali, Debian, Ubuntu, Fedora or another distribution with equivalent tools).
- Reliable USB SATA or NVMe SSD with enough room for boot partitions and at least 64 GB of Windows storage; 128 GB or more recommended. Use an installer flash drive large enough for the ISO and Ventoy; 16 GB or more recommended.
- [Official Windows 11 x64 ISO](https://www.microsoft.com/software-download/windows11), [Ventoy for Linux](https://www.ventoy.net/en/download.html).
- Independent data backup, mains power and time to verify both systems.

This workflow is independent of computer brand, storage brand and exact capacity. Legacy BIOS-only and ARM64 systems are outside its scope; Windows 11 USB boot is unofficial and hardware compatibility is not guaranteed. Use an authentic Microsoft ISO and verify its official checksum.

## 2. Identify devices in Linux

~~~bash
findmnt -no SOURCE /
lsblk -o NAME,SIZE,MODEL,TRAN,FSTYPE,LABEL,MOUNTPOINTS
swapon --show
~~~

Record your own device mapping before writing anything:

| Role | How to identify |
|---|---|
| Existing OS drive | Disk backing the current root filesystem, EFI and swap; do not modify |
| External Windows target | USB SSD model, serial (local use only), capacity and partition layout |
| Installer USB | Separate flash drive with sufficient ISO capacity |

Use lsblk and findmnt to verify the underlying disk, including LVM or encrypted mappings where applicable. Device letters may change after reconnecting. Do not identify a disk by capacity alone.

**Command convention:** Replace placeholders such as /dev/TARGET, /dev/INSTALLER, /dev/INSTALLER_PARTITION and N with your verified whole-disk path, installer disk path, installer partition path and DiskPart disk number respectively. Do not run placeholders literally. Example WinPE letters E:, S: and W: must also be verified or replaced. See the [reference case study](CASE-STUDY.md) for actual lab mappings.

For read-only partition inspection (substitute target path):

~~~bash
sudo parted /dev/TARGET unit s print free
sudo wipefs -n /dev/TARGET
~~~

## 3. Back up and plan the target

This workflow erases the entire external target SSD. Copy important files to independent storage and verify the backup. If you need to preserve a Linux installation on that same external drive, stop: this is not a same-disk dual-boot guide.

If you encounter filesystem resize or storage issues, see the [reference case study](CASE-STUDY.md) and [troubleshooting](TROUBLESHOOTING.md). Resizing is not necessary for the final deployment.

## 4. Diagnose SSD and USB stability

~~~bash
sudo apt install smartmontools  # Debian, Ubuntu, Kali; use your distribution's package manager otherwise
sudo smartctl --scan-open
sudo smartctl -a -d sat /dev/TARGET
sudo dmesg -T | tail -60
lsusb -t
~~~

The -d sat option is suitable for compatible USB-to-SATA bridges; USB NVMe enclosures may require a different device type or may not expose SMART. Consult smartctl --scan-open and the adapter documentation. SMART passing does not rule out an SSD or USB transport fault.

Try a known-good cable, direct USB port and, if necessary, another enclosure. Verify the device before any test.

~~~bash
sudo smartctl -t short -d sat /dev/TARGET
# After the drive reports the test has completed:
sudo smartctl -l selftest -d sat /dev/TARGET
~~~

Optional non-destructive partial read test (verify the target before running):

~~~bash
sudo dd if=/dev/TARGET of=/dev/null bs=4M count=1024 iflag=direct status=progress
~~~

This reads up to 4 GiB and is not proof of reliable writes or whole-drive health. Complete SMART self-tests where supported and sustained read/write verification on backed-up or disposable storage before relying on the disk. Do not trust this drive for important work until these tests pass. If errors recur, isolate or replace the failing hardware.

## 5. Prepare the installer USB

Ventoy replaces the old installer USB partition layout. Manually formatting it first is unnecessary. Download the current compatible Linux Ventoy release and substitute its actual version in the following commands:

~~~bash
cd ~/Downloads
tar -xzf ventoy-VERSION-linux.tar.gz
cd ventoy-VERSION
lsblk -o NAME,SIZE,MODEL,TRAN,FSTYPE,MOUNTPOINTS
~~~

Only if the installer device and its partition have been verified, unmount all mounted installer partitions. Close programs accessing the USB. Substitute the actual paths below.

~~~bash
sudo umount /dev/INSTALLER_PARTITION
sudo sh Ventoy2Disk.sh -i /dev/INSTALLER
~~~

Accept erase prompts for the flash drive only. Expected: exFAT data partition named Ventoy and small FAT EFI partition named VTOYEFI. Never target the internal NVMe or external Windows destination with this command.

## 6. Copy and verify the ISO

Mount the Ventoy data partition if it is not already mounted elsewhere. Confirm the source and label.

~~~bash
sudo mkdir -p /mnt/ventoy
sudo mount /dev/INSTALLER_PARTITION /mnt/ventoy
findmnt /mnt/ventoy
~~~

Set ISO to the actual official ISO filename in Downloads; replace the example filename.

~~~bash
ISO=Windows11_x64.iso
sudo rsync -ah --info=progress2 "$HOME/Downloads/$ISO" /mnt/ventoy/
sync
sha256sum "$HOME/Downloads/$ISO" /mnt/ventoy/"$ISO"
~~~

Matching hashes prove copy equality, not authenticity. Compare the original hash against the official Microsoft checksum if available. For a stronger check, unmount and reconnect/remount the USB before hashing the stored copy. GParted Live can optionally be copied as rescue media but is not required.

~~~bash
cd ~
sudo umount /mnt/ventoy
~~~

If busy, close any file manager or terminal using the mount. Inspect lsblk, losetup -a and fuser -vm /mnt/ventoy. In this case a loop-mounted Windows ISO needed to be unmounted. Verify the loop backing file before detaching a loop device. See [Troubleshooting](TROUBLESHOOTING.md).

## 7. Boot Windows PE

1. Restart with installer USB and external SSD connected.
2. Open the UEFI firmware boot menu (consult your manufacturer's instructions; F12, F9, F11 and Esc are common).
3. Select the Ventoy USB, then the Windows ISO.
4. Try normal boot; use WIMBOOT as a fallback if normal mode fails.
5. At Windows Setup, press Shift + F10 (or Shift + Fn + F10) to open Command Prompt.

Standard graphical Windows Setup rejected the external USB disk. The following manual deployment bypasses the graphical workflow but does not make Windows 11 USB boot officially supported.

## 8. Identify target in DiskPart

~~~cmd
diskpart
list disk
select disk N
detail disk
list volume
~~~

Replace N with the actual external SSD disk number. Confirm the target model, USB bus, capacity, partition layout and online/read-only status. If possible, disconnect or disable the internal drive before destructive operations and identify the target again afterward.

## 9. Create GPT partitions (destructive)

The following commands erase the entire selected external disk. Run them individually only after confirming the target. Stop on any failure.

~~~cmd
clean
convert gpt
create partition efi size=300
format fs=fat32 quick
assign letter=S
create partition msr size=16
create partition primary
format fs=ntfs quick
assign letter=W
list partition
list volume
exit
~~~

| Partition | Size | Filesystem | WinPE letter |
|---|---:|---|---|
| EFI System | 300 MB | FAT32 | S: |
| Microsoft Reserved | 16 MB | None | None |
| Windows | Remaining capacity | NTFS | W: |

This minimal experimental layout does not include a separate Windows Recovery Environment partition. It allocates the entire external SSD to Windows; it is not a dual-boot partition layout on the external drive. Do not format the internal Kali EFI partition.

## 10. Locate and inspect the Windows image

The examples use E: for the ISO, W: for the external Windows partition and S: for its EFI partition. Confirm your actual letters with DiskPart list volume, and choose unused letters if S: or W: are already assigned.

~~~cmd
dir E:\sources\install.*
dism /Get-ImageInfo /ImageFile:E:\sources\install.wim
~~~

If the ISO contains install.esd instead, use that filename. Consult the DISM documentation for split images. Select an edition you are licensed to use and verify its exact name or index.

### Backslash keyboard workaround

The physical keyboard did not produce a backslash in WinPE. The following workaround succeeded, without requiring keyboard reconfiguration:

~~~cmd
set b=%windir:~2,1%
echo %b%
dir E:%b%sources%b%install.*
~~~

The echo output must be one backslash. This assumes windir is a normal absolute path such as X:\Windows. The suggested keyboard-layout change was unsuccessful in the recorded session.

## 11. Apply the Windows 11 Pro image

Before applying, verify W: is the external NTFS partition and S: is the external EFI partition.

~~~cmd
dism /Apply-Image /ImageFile:E:\sources\install.wim /Name:"Windows 11 Pro" /ApplyDir:W:\ /CheckIntegrity
~~~

Equivalent keyboard workaround:

~~~cmd
dism /Apply-Image /ImageFile:E:%b%sources%b%install.wim /Name:"Windows 11 Pro" /ApplyDir:W:%b% /CheckIntegrity
~~~

Use the exact edition name returned by DISM. Keep power connected and do not disconnect either USB device. The observed deployment reached 100% and reported that the operation completed successfully. Do not proceed to bootloader creation if the application failed.

## 12. Create independent external UEFI boot files

~~~cmd
bcdboot W:\Windows /s S: /f UEFI
~~~

Equivalent workaround:

~~~cmd
bcdboot W:%b%Windows /s S: /f UEFI
~~~

Observed output: Boot files successfully created.

Using /s S: explicitly targets the external EFI partition and does not intentionally create a new firmware NVRAM boot entry. Removable-media boot fallback depends on the firmware. Do not write boot files to the internal Kali EFI partition.

Optional verification:

~~~cmd
dir W:%b%Windows
dir S:%b%EFI%b%Microsoft%b%Boot
dir S:%b%EFI%b%Boot
bcdedit /store S:%b%EFI%b%Microsoft%b%Boot%b%BCD /enum
~~~

## 13. First Windows boot

~~~cmd
wpeutil shutdown
~~~

After complete shutdown, remove the installer pen drive, keep the external SSD connected and select its UEFI boot option. Complete Windows OOBE if successful. Check winver, msinfo32, Disk Management, device drivers and activation; install security updates. Test repeated clean reboots and sustained I/O before relying on the drive. Do not unplug the external SSD while Windows runs.

The project author confirmed a successful Windows first boot on the reference machine. A successful DISM/BCDBoot operation is not a guarantee of USB boot compatibility on other machines.

## 14. Independently verify the existing Linux OS

Fully shut down, disconnect external SSD and installer, then boot the existing internal Linux drive. Check:

~~~bash
findmnt -no SOURCE /
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
df -h /
sudo efibootmgr -v
~~~

The root source should match your original Linux installation (recorded in Step 2). The project author confirmed independent internal Kali boot in the reference lab. Verify personal files, applications and clean reboots on your own machine. If boot fails, investigate UEFI selection and GRUB without reinstalling or formatting.

## 15. Completion criteria

See [Validation checklist](VALIDATION.md). The reference deployment and both OS boots succeeded (author-confirmed); sustained external drive reliability remains pending. Each reader must validate their own system.
