# A–Z Windows 11 CLI deployment

[Back to project](../README.md) · [Troubleshooting](TROUBLESHOOTING.md) · [Validation](VALIDATION.md)

> **Destructive operations:** The target external SSD will be erased. Back up files to independent storage. Stop if a disk identity is uncertain, any I/O error recurs or a command fails. This is an unsupported Windows 11 USB boot experiment, not a production deployment or a guide to preserving an existing external Linux installation.

## 1. Prerequisites

- UEFI x64 computer and a compatible Windows 11 license.
- Working internal Linux installation (Kali Linux in the case study).
- Reliable external SSD and USB connection; a 16 GB or larger installer flash drive.
- [Official Windows 11 x64 ISO](https://www.microsoft.com/software-download/windows11), [Ventoy for Linux](https://www.ventoy.net/en/download.html).
- Independent data backup, mains power and time to verify both systems.

The original case used an approximately 8.5 GiB ISO. Its official origin/hash was not independently established, so use an authentic Microsoft image rather than relying on the case filename.

## 2. Identify devices in Linux

~~~bash
findmnt -no SOURCE /
lsblk -o NAME,SIZE,MODEL,TRAN,FSTYPE,LABEL,MOUNTPOINTS
swapon --show
~~~

Example mapping during the final session:

| Device | Model / size | Purpose |
|---|---|---|
| /dev/nvme0n1 | WD PC SN740, 476.9 GiB | Internal Kali; do not modify |
| /dev/sda | HS-SSD-E100, 476.9 GiB, USB | External Windows target |
| /dev/sdb | ProductCode, 14.6 GiB, USB | Installer flash drive |

Device letters change after reconnecting. Verify each time. The two SSDs have the same capacity, so size alone cannot establish identity.

For read-only partition inspection:

~~~bash
sudo parted /dev/sda unit s print free
sudo wipefs -n /dev/sda
~~~

## 3. Historical storage analysis and failed resize

This is background, not a required step for the final deployment. The original external SSD had MBR extended partition 2, EXT4 logical partition 5 and logical swap partition 6. Only 117.10 GiB of raw free filesystem blocks were initially available. The intended 150 GiB release required cleanup.

~~~bash
sudo mkdir -p /mnt/external-linux
sudo mount -o ro,noload /dev/sda5 /mnt/external-linux
sudo du -xhd1 /mnt/external-linux
sudo du -xhd3 /mnt/external-linux/home | sort -hr | head -35
sudo du -xhd2 /mnt/external-linux/var | sort -hr | head -30
sudo du -h /mnt/external-linux/var/log/openvpn.log
df -h /
~~~

The largest unnecessary file was an approximately 83 GiB OpenVPN log. Only clear logs when no historical diagnostic or incident evidence is needed; preserve required records first. After the log cleanup, df reported 177 GiB available. Raw filesystem blocks and usable space differ because of filesystem overhead and reserved blocks.

The partition was unmounted and checked, and an estimated minimum size of 68,536,754 4 KiB blocks (261.45 GiB) was reported.

~~~bash
sudo umount /mnt/external-linux
sudo sfdisk --dump /dev/sda > ~/external-ssd-partitions.backup
sudo e2fsck -f /dev/sda5
sudo resize2fs -P /dev/sda5
~~~

A partition table dump is not a file backup. The historical command below **failed during block relocation**:

~~~bash
sudo resize2fs -p /dev/sda5 300G
~~~

Do not repeat a failed resize on an unreliable disk or reduce partition boundaries afterward. If data matters, stop writing and arrange recovery/cloning before filesystem repair. The original external Kali installation was later abandoned and reformatted by request. No successful 150 GiB shrink was established.

## 4. Diagnose SSD and USB stability

~~~bash
sudo apt install smartmontools
sudo smartctl -a -d sat /dev/sda
sudo dmesg -T | tail -60
lsusb -t
~~~

Observed SMART health PASSED, 30°C, zero reallocated sectors, five historical ATA errors. Kernel logs showed UAS resets, data phase errors, I/O errors and USB descriptor error -71. SMART passing does not rule out an SSD or USB transport fault.

Try a known-good cable, direct USB port and, if necessary, another enclosure. Verify the device before any test.

~~~bash
sudo smartctl -t short -d sat /dev/sda
# After the drive reports the test has completed:
sudo smartctl -l selftest -d sat /dev/sda
~~~

The case recorded a successful partial read:

~~~bash
sudo dd if=/dev/sda of=/dev/null bs=4M count=1024 iflag=direct status=progress
~~~

Result: 4 GiB at about 413 MB/s. This is a read-only partial test, not proof of reliable writes or whole-drive health. A completed SMART self-test and sustained read/write test remain unverified. Do not trust this drive for important work until these tests pass. If errors recur, isolate or replace the failing hardware.

## 5. Prepare the 16 GB installer USB

The flash drive originally exposed a 6.3 MiB partition despite having 14.65 GiB physical capacity. The old bootable-media layout was the cause of the misleading visible capacity. Ventoy can replace that layout directly; manually formatting the USB to FAT32 is unnecessary.

Extract the official Linux Ventoy archive (version shown is the case-study version):

~~~bash
cd ~/Downloads
tar -xzf ventoy-1.1.19-linux.tar.gz
cd ventoy-1.1.19
lsblk -o NAME,SIZE,MODEL,TRAN,FSTYPE,MOUNTPOINTS
~~~

Only if /dev/sdb is the verified 16 GB pen drive, and its partition is mounted, unmount it. Close programs accessing the USB.

~~~bash
sudo umount /dev/sdb1
sudo sh Ventoy2Disk.sh -i /dev/sdb
~~~

Accept erase prompts for the flash drive only. Expected: exFAT data partition named Ventoy and small FAT EFI partition named VTOYEFI. Never target the internal NVMe or external Windows destination with this command.

## 6. Copy and verify the ISO

Mount the Ventoy data partition if it is not already mounted elsewhere. Confirm the source and label.

~~~bash
sudo mkdir -p /mnt/ventoy
sudo mount /dev/sdb1 /mnt/ventoy
findmnt /mnt/ventoy
~~~

Set ISO to the actual official ISO filename in Downloads (the filename below is the historical example).

~~~bash
ISO=Windows11_Client_x64_en-gb_26300_9457.iso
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
2. Open the UEFI firmware boot menu (F12 was recommended for this Huawei laptop; actual keys vary).
3. Select the Ventoy USB, then the Windows ISO.
4. Try normal boot; use WIMBOOT as a fallback if normal mode fails.
5. At Windows Setup, press Shift + F10 (or Shift + Fn + F10) to open Command Prompt.

Standard graphical Windows Setup rejected the external USB disk. The following manual deployment bypasses the graphical workflow but does not make Windows 11 USB boot officially supported.

## 8. Identify target in DiskPart

~~~cmd
diskpart
list disk
select disk 1
detail disk
list volume
~~~

Observed WinPE mapping: Disk 0 was the internal NVMe, Disk 1 the external HS-SSD-E USB SSD, Disk 2 the 16 GB Ventoy USB. Confirm the target model, USB bus, capacity, partition layout and online/read-only status. If possible, disconnect or disable the internal drive before destructive operations and identify the target again afterward.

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
| Windows | Remaining capacity (~476 GiB) | NTFS | W: |

This minimal experimental layout does not include a separate Windows Recovery Environment partition. It allocates the entire external SSD to Windows; it is not a dual-boot partition layout on the external drive. Do not format the internal Kali EFI partition.

## 10. Locate and inspect the Windows image

In the observed session the Windows ISO was E:, the external Windows partition W:, the external EFI partition S:, and Ventoy C:. Confirm your actual letters.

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

## 13. First Windows boot (pending verification)

~~~cmd
wpeutil shutdown
~~~

After complete shutdown, remove the installer pen drive, keep the external SSD connected and select its UEFI boot option. Complete Windows OOBE if successful. Check winver, msinfo32, Disk Management, device drivers and activation; install security updates. Test repeated clean reboots and sustained I/O before relying on the drive. Do not unplug the external SSD while Windows runs.

A successful DISM/BCDBoot operation is not a guarantee of USB boot compatibility.

## 14. Independently verify internal Kali (pending)

Fully shut down, disconnect external SSD and installer, then boot the internal NVMe. Check:

~~~bash
findmnt -no SOURCE /
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
df -h /
sudo efibootmgr -v
~~~

Expected root on the case-study machine: /dev/nvme0n1p2. Verify personal files, applications and clean reboots. If boot fails, investigate UEFI selection and GRUB without reinstalling or formatting.

## 15. Completion criteria

See [Validation checklist](VALIDATION.md). The final project status is image and EFI boot files successfully deployed; Windows first boot, internal Kali verification, and external drive sustained reliability remain pending.
