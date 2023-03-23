To provision a node, the user will create a USB their node boots off of.

Ubuntu provides Autoinstall, which is a similar system cloud-init. Cloud-init is used by major cloud providers to provision VMs. Autoinstall is similar but also works with the USB installation media.

Cloud-init/Autoinstall uses text files (YAML) that describe how to proceed with the installation. This YAML describes partitioning disks, setting up user accounts, and more.

These text files can be retrieved through HTTPS or sourced locally. Placing the YAML files onto USB looks like the best approach.

This document talks about:
1. How Autoinstall works
2. Legal considerations
3. How to create a USB that can autoinstall Ubuntu (technically speaking)
4. How the Conglobo desktop provisioning app will work (or how users will use our desktop app)

# How Autoinstall works
See [this](https://ubuntu.com/server/docs/install/autoinstall)

In our situation, we want to add a directory to the installation USB. This directory will contain 2 YAML-formatted files: `user-data` and `meta-data`. `meta-data` will be blank, but `user-data` will contain information that lets the installer know how to:
* Where to install Ubuntu (including partitioning and swap)
* Initial user account and its password
* Packages/snaps to install
* SSH keys
* Any last-minute scripts
* Etc.

# Legal Considerations
We cannot modify Ubuntu ISOs and redistribute them legally. To get around this, we can create a desktop application that the user runs instead. This desktop application will produce the USBs.

# USB Creation Procedure
This section describes how to create Ubuntu USB from a technical perspective. The next section describes how the user will use the system. For simplicity, we can focus on creating **UEFI-compatible** USBs. This excludes machines that are only compatible with MBR. UEFI has been around for 10+ years, so this is a reasonable approach.

The basic technical procedure to create UEFI-compatible USB boot drives is as follows:
1. Download an installation ISO from Canonical
2. Format the target USB to FAT32:
   1. Create a new partition table onto USB. The partition table tracks all partitions ("drives")
   2. Create 1 partition that occupies the entire USB drive. This partition should be FAT32
3. Copy and paste the contents of the installation ISO conto the partition we just created
   * There may be trivial errors because we cannot create symbolic links on FAT32 partitions. We can safely ignore these errors
   * We want to copy the **contents** of the installation ISO. We want to copy each file and folder within the ISO onto the USB.
   * We do not want to copy the ISO itself
4. Create the Autoinstall material
   1. Create a directory `nocloud` onto the root of the USB drive
   2. Insert `user-data` and `meta-data` into `nocloud` directory
   3. Modify `boot/grub/grub.cfg` (located at root of the USB drive), replacing all text in this file with the one listed below.
        ```
        set timeout=30

        loadfont unicode

        set menu_color_normal=white/black
        set menu_color_highlight=black/light-gray
        menuentry "Autoinstall Ubuntu Server" {
           set gfxpayload=keep
           linux	/casper/vmlinuz	autoinstall	ds=nocloud\;s=/cdrom/nocloud/	---
           initrd	/casper/initrd
        }
        ```
      * We can replace all entries with this. A static `grub.cfg` will work.
   4. (optionally) Update `md5sum.txt`, replacing the MD5 of `grub.cfg` and adding the MD5 of `user-data` and `meta-data`

# Conglobo desktop app workflow
This section describes the steps users will take when using the desktop app:
1. (optional) Choose Ubuntu version
   * e.g.,. "22.04.2" or "jammy"
2. Select VPN
   * e.g., "TailScale" or "NetMaker"
3. Provide VPN details
   * e.g., Tailscale authentication key or netmaker endpoint + authentication key
4. (If USB is not inserted) Insert USB Drive
5. Select USB Drive

Our initial design is focusing on using Tailscale for now for simplicity. 
* Step 2 should exist for when we add VPN providers
* Step 3 will simply ask for Tailscale authentication key

# Read further
* [disks_desktop pub.dev package](https://pub.dev/packages/disks_desktop)
   * This package lets us discover USB drives
   * This package may not let us interact/format these drives. We can rely on simply CLI tools instead.