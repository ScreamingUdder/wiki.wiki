Steps to install CentOS 7.1:
- During install choose "Minimal install" with the "Development Tools" option selected
- Configure the hostname
- Do manual partitioning on the RAID array:
  - Format main partition (mount point /) as XFS
  - Mount the existing efi partition at /boot/efi
  - Create a small swap partition, for example 32 GB is plenty
- Set root password but no user account during install process
- After install, download and install the ethernet drivers
  - Firstly disable "Secure boot" in the BIOS
  - Download ethernet drivers from [here](https://downloadcenter.intel.com/download/15817/Intel-Network-Adapter-Driver-for-PCI-E-Gigabit-Network-Connections-under-Linux-?product=71307)
  - Transfer them to the test machine using a usb drive, you can mount it with `mkdir /mnt/usb && mount /dev/sdc1 /mnt/usb`
  - Copy the tar to the local machine, then extract and do `make install` from the src directory. Ignore the `catman mode` error; it is only about the manual
  - Use `modprobe e1000e`, if it complains about a missing key then you have not disabled "Secure boot" in BIOS
  - Reboot, ethernet should now be working
  - `yum install net-tools`, after which you can use `ifconfig` to see ip etc

