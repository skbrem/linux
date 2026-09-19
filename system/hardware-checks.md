These are some hardware checks to get more information about a Linux system.

## `uname`

Command: `uname a`. 

This command provides some basic information about the Linux system, including the version of the kernel.

## `lsb_release`

Command: `lsb_release -a`.

This provides detailed information about the specific Linux distribution being used.

## `hostnamectl`

Command: `hostnamectl`.

This command provides a detailed overview of the system, including the name, the form factor, the distribution, and the version of the kernel.

## `lscpu`

Command: `lscpu`.

This offers information about the CPU architecture, including core count, thread count, the family of CPU, and current operating frequencies.

## `free`

Command `free -h`.

`free` allows the admin to check RAM information, including how much memory is available, how much is being used, how much is free, and how much swap space is available.

## `df`

Command `df -h .`

This command provides information on total used and free disk space on a system. It's an easy way of quickly learning how much disk space is available for use. 

## `lsblk`

Command: `lsblk`. 

`lsblk` is used to list all the block devices on the computer, including both internal drives and any drives that may be attached at the time. It's the best way to learn the name of a drive as well as its path.

## `dmidecode`

Command `sudo dmidecode -t system`.

This tool is used to extract information about the system's firmware and BIOS, providing more details than most other similar tools. It's a powerful tool for getting information about the product name, manufacturer, and serial number.
