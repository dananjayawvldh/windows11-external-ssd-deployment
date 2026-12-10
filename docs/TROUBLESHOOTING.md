# Troubleshooting and incident record

[Back to project](../README.md) · [Deployment guide](DEPLOYMENT.md)

The observed symptoms below are distinguished from suspected causes. Device paths, drive letters, capacities and error history are from the [reference lab](CASE-STUDY.md), not universal values. Verify your own device mapping before following any command. Successful command execution is not proof that hardware problems were permanently fixed.

| Observed symptom | Diagnosis | Response / outcome |
|---|---|---|
| 16 GB pen drive displayed ~6.6 MB | Small old partition; physical disk detected as 14.65 GiB | Repartitioned; Ventoy later installed successfully |
| Active EXT4 root cannot shrink | Filesystem is mounted | Use a separate boot environment; never force an online shrink |
| Insufficient external disk space | Large log and personal files | Inspect storage; preserve needed evidence; log cleanup recovered space |
| resize2fs: Input/output error | Failure during block relocation; exact hardware cause unknown | Stop resizing; diagnose/clone if data matters; original external Linux preservation abandoned |
| wipefs: Device or resource busy | Disk held by a process or kernel reference | Inspect mounts, swap and open handles; close tools and safely reconnect |
| Error fsyncing/closing: Input/output error | Write or transport failure | Check cable, port, enclosure, SMART and kernel logs; do not assume formatting repairs hardware |
| UAS abort/reset, data phase error | Possible USB transport/controller fault | Isolate cable/port/enclosure; reassess under sustained load |
| USB descriptor error -71 | USB communication/protocol failure | Try known-good direct connection; check whether disconnects are manual |
| umount: target is busy | Current directory or loop-mounted ISO references USB | Leave directory, close file manager, unmount verified loop ISO |
| 0xc000014c, EFI Microsoft Boot BCD path | Boot manager could not read valid BCD | Verify ISO and UEFI boot choice; WIMBOOT alternative |
| 0x80070001 - 0x4002C | Setup failure; incomplete ISO copy suspected, not proven | Recopy, sync and verify; Setup later reached disk selection |
| Windows cannot install on selected drive | Standard graphical Setup rejects USB destination | Manual DiskPart/DISM/BCDBoot deployment; unsupported USB boot |
| DiskPart invalid format arguments | Typo lable instead of label | Use format fs=fat32 quick |
| Physical backslash key produces wrong symbol | Suspected keyboard-layout mismatch | CMD variable workaround succeeded |
| WinPE keyboard layout change unsuccessful | Exact cause not established | Continue with verified variable workaround |
| DISM Error 3 | Missing colon after E | Use E:%b%sources%b%install.wim |
| DISM Error 87 | Applt-Image instead of Apply-Image | Correct spelling and arguments |
| DISM Error 2 | Image not found under X:\sources | Use absolute ISO path E:\sources\install.wim |

## Linux USB busy diagnosis

~~~bash
lsblk -o NAME,SIZE,MODEL,FSTYPE,MOUNTPOINTS
swapon --show
sudo fuser -vm /mnt/ventoy
sudo losetup -a
~~~

Move out of the mount directory and close file manager windows. If a verified loop-mounted ISO on the USB is the cause, unmount that loop filesystem and detach only its confirmed loop device if necessary. In the recorded session that device was /dev/loop0, but never assume it is always loop0.

~~~bash
cd ~
sync
sudo umount /mnt/ventoy
~~~

Do not force unmount during writes.

## I/O error protocol

- Stop destructive operations and do not alter partition boundaries after a failed filesystem shrink.
- If data is valuable, recover or clone first instead of running repair tools on unstable media.
- Check dmesg, SMART and connection quality. A Linux UAS driver fallback may help diagnose a bridge issue but is not a guaranteed Windows fix.
- Confirm sustained reads and writes on disposable or backed-up media before OS use.
- Replace the unreliable component if errors recur.

Case evidence: SMART PASSED, 30°C, no reported reallocated sectors, five historical ATA errors; 4 GiB read at 413 MB/s. No completed SMART self-test or sustained write test was recorded. The hardware root cause remains unconfirmed.

## Windows path and keyboard corrections

~~~cmd
set b=%windir:~2,1%
echo %b%
dir E:%b%sources%b%install.*
dism /Get-ImageInfo /ImageFile:E:%b%sources%b%install.wim
~~~

If the source is elsewhere, use DiskPart list volume to find the ISO. The expected echo output is a single backslash. Correct the missing colon and ensure Apply-Image is spelled correctly.

~~~cmd
dism /Apply-Image /ImageFile:E:%b%sources%b%install.wim /Name:"Windows 11 Pro" /ApplyDir:W:%b% /CheckIntegrity
~~~

Verify W: before writing. The case recorded successful application after correcting the syntax and absolute source path. Both Windows and the existing Kali installation subsequently booted successfully, as confirmed by the author.

## Potential future issues (not observed)

If firmware cannot boot Windows, inspect external EFI files and select its UEFI boot option. If Windows reports an inaccessible boot device, investigate USB controller compatibility and storage reliability; the manual USB deployment is unsupported and may not boot. If the existing Linux OS is missing from the firmware menu, shut down, detach external devices and diagnose its boot entry/GRUB without formatting or reinstalling. Do not run indiscriminate boot repair commands that may target the wrong EFI partition.

See [deployment guide](DEPLOYMENT.md) and [validation checklist](VALIDATION.md).
