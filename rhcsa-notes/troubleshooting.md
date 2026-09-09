## RHEL Boot Procedure

The following steps summarise the boot procedure for RHEL.

1. **Post**: The machine starts and the Power-On Self-Test is executed. The hardware needed is initialised.
2. A bootable device is located.
3. From theh bootable device, a boot loader is found. In this case, the boot loader is GRUB2.
4. **Kernel**: The kernel is loaded alongside initramfs. Initramfs contains kernel modules for all the hardware that required to boot, along with initial scripts that are needed to move on to the next stage of the booting. The initramfs contains a fully operational system, and can be used for troubleshooting.
5. `/sbi/init`: With the kernel loaded into memory, the first process runs from iniramfs, the `/sbin/init` process, linked to Systemd. The systemd-udevd daemon is laed to help with hardware initialisation, all happening from the initramfs image.
6. `initrd.target`: The systemd process executes all units from the `initrd.target`, which starts a minimal operationg environment, and the root file system on the disk is mounted on the `/sysroot` directory. At this point, everything is passed onto the main drive.
7. The system switches to the root filesystem on the disk, and the Systemd process is also loaded from disk.
8. **Default target**: The default target is searched for, which is executed and all the units are run. At some pint, a login prompt is provided, but this does not necessarily mean that the server is fully operational.

### Boot Phase Configuration Table

| Phase | Configuration | Fix
| --- | --- | --- |
| POST | Hardeare config (Esc, F2, F10, etc) | Replace hardware |
| Boot Device | Hardware / BIOS / UEFI menus | Rescue or replace hardware |
| Boot loader | Edit `/etc/default/grub` or `grub2-install` | Edit GRUB2 config and use `grub2-mkconfig` |
| Kernel | GRUB config and `/etc/dracut.conf` edits | Edit GRUB2 config and use `grub2-mkconfig` |
| `/sbin/init` | Compiled into initramfs | Use init=kernel boot argument |

## Kernel Boot Arguments

If the server is not booting correctly, the GRUB boot prompt allows the admin to pass specific options to the kernel during the boot process.

### Boot Process

It's possible to briefly see the GRUB2 boot menu, but it usually only lasts for a few seconds. Tap `e` to enter a mode to edit commands, or use `c` to enter a GRUB command prompt. Use `e` to pass options to the kernel. 

Once entered, scroll down and locate the section that starts with `linux ($root)/vmlinuz` followed by arguments. It's worth removing the "quite" and the "rhgb" options from the one line so that boot messages are not hidden.


After choosing boot options, press `Ctrl-x` to start the kernel with the selected options. Note that these optios are not persistent across reboots. Editing the `/etc/default/grub` config file and running `grub2-mkconfig - /boot/grub2/grub.cfg` is needed in order to make the changes persistent. 

### Troubleshooting Target

There are different options available on the GRUB2 boot prompt:

- **rd.break**: Stops the boot process while in the initramfs stage. At this stage, the root filesystem will not be moounted on `/`. The root password is needed to enter this stage.
- **init=/bin/sh or init=/bin/bash**: Specifies the shell to be used after the kernel and the initrd are loaded. Offers the earliest access to a running system. The root password is not needed. The root filesystem is mounted by remains as read-only.
- **systemd.unit=emergency.target**: Loads the bare minimum number of systemd units, and requires root password. To see which units are loaded, use the `systemctl list-units` commnad.
- **systemd.unit=rescue.target**: Starts more systemd units, providing a more complete system. Requires a root password.

## Rescue Disk

### Restoring System Access
