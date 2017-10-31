Create and format partition on `madara` which had an msdos (MBR) partition table:
```
[root@madara ~]# fdisk -l

Disk /dev/sdb: 1200.2 GB, 1200243695616 bytes, 2344225968 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x000926e8

   Device Boot      Start         End      Blocks   Id  System

Disk /dev/sda: 800.2 GB, 800166076416 bytes, 1562824368 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disk label type: dos
Disk identifier: 0x000dbef0

   Device Boot      Start         End      Blocks   Id  System
/dev/sda1            2048    67110911    33554432   82  Linux swap / Solaris
/dev/sda2   *    67110912  1562820607   747854848   83  Linux

Disk /dev/mapper/docker-8:2-2149292159-pool: 107.4 GB, 107374182400 bytes, 209715200 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 65536 bytes / 65536 bytes

[root@madara ~]# fdisk /dev/sdb
Welcome to fdisk (util-linux 2.23.2).

Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.


Command (m for help): p

Disk /dev/sdb: 1200.2 GB, 1200243695616 bytes, 2344225968 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x000926e8

   Device Boot      Start         End      Blocks   Id  System

Command (m for help): n
Partition type:
   p   primary (0 primary, 0 extended, 4 free)
   e   extended
Select (default p): p
Partition number (1-4, default 1): 
First sector (2048-2344225967, default 2048): 
Using default value 2048
Last sector, +sectors or +size{K,M,G} (2048-2344225967, default 2344225967): 
Using default value 2344225967
Partition 1 of type Linux and of size 1.1 TiB is set

Command (m for help): w
The partition table has been altered!

Calling ioctl() to re-read partition table.
Syncing disks.
[root@madara ~]# fdisk -l /dev/sdb

Disk /dev/sdb: 1200.2 GB, 1200243695616 bytes, 2344225968 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x000926e8

   Device Boot      Start         End      Blocks   Id  System
/dev/sdb1            2048  2344225967  1172111960   83  Linux
[root@madara ~]# mkfs.xfs /dev/sdb1
meta-data=/dev/sdb1              isize=256    agcount=4, agsize=73256998 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=0        finobt=0
data     =                       bsize=4096   blocks=293027990, imaxpct=5
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0 ftype=0
log      =internal log           bsize=4096   blocks=143080, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
[root@madara ~]# fdisk -l

Disk /dev/sdb: 1200.2 GB, 1200243695616 bytes, 2344225968 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x000926e8

   Device Boot      Start         End      Blocks   Id  System
/dev/sdb1            2048  2344225967  1172111960   83  Linux

Disk /dev/sda: 800.2 GB, 800166076416 bytes, 1562824368 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disk label type: dos
Disk identifier: 0x000dbef0

   Device Boot      Start         End      Blocks   Id  System
/dev/sda1            2048    67110911    33554432   82  Linux swap / Solaris
/dev/sda2   *    67110912  1562820607   747854848   83  Linux

Disk /dev/mapper/docker-8:2-2149292159-pool: 107.4 GB, 107374182400 bytes, 209715200 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 65536 bytes / 65536 bytes
```

Use `blkid` to find the UUID of the drive, make a directory (`/data` in this case) to mount at, then add to `/etc/fstab`. Don't forget to `mount -a` to catch any error introduced to fstab before doing a reboot, reduces the risk of finding you are not able to boot.

The machines with RAID 0 arrays required use of GPT not MBR and therefore I instead used `parted` to create their partitions:
```
parted
print all
quit
parted /dev/sdb
mktable gpt
mkpart primary xfs 1MB -1
quit
partprobe /dev/sdb
mkfs.xfs /dev/sdb1
```
Then update fstab as described above.