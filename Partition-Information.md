Partitions:
```
/dev/mmcblk0p1   *     4513792     7782399     1634304    b  W95 FAT32		/mnt/data/
/dev/mmcblk0p2           73728       90111        8192    6  FAT16		boot?
/dev/mmcblk0p3               1     4423680     2211840    5  Extended		-
/dev/mmcblk0p5           90112      122879       16384   83  Linux		no filesystem?
/dev/mmcblk0p6          122880      253951       65536   83  Linux		/mnt/default/
/dev/mmcblk0p7          253952     1302527      524288   83  Linux		looks like full root filesystem without ssh key !!! ro.product.device=MI001748_RUBY-S_MP_S2019022600REL_M3.3.0_RELEASE_20190226-144211 ro.build.display.id=RUBY-S_MP_R16_RELEASE_20190226-144211 ro.sys.cputype=R16.STM32.A3.G1 ro.build.version.release=001748 ro.build.date.utc=1551163331
/dev/mmcblk0p8         1302528     2351103      524288   83  Linux		looks like full root filesystem + custom ssh key
/dev/mmcblk0p9         2351104     3399679      524288   83  Linux		looks like full root filesystem + custom ssh key
/dev/mmcblk0p10        3399680     4481023      540672   83  Linux		/mnt/updbuf/
/dev/mmcblk0p11        4481024     4513791       16384   83  Linux		/mnt/reserve/
```
Default Mountpoints:
```
root@rockrobo:~# cat /etc/fstab
# UNCONFIGURED FSTAB FOR BASE SYSTEM
tmpfs /tmp tmpfs size=30m 0 0
tmpfs /run/shm tmpfs size=100m 0 0
/dev/mmcblk0p1      /mnt/data/		    	ext4  defaults 0 0
/dev/mmcblk0p6      /mnt/default/		ext4  ro 0 0
/dev/mmcblk0p10     /mnt/updbuf/		ext4  defaults 0 0
/dev/mmcblk0p11     /mnt/reserve/		ext4  defaults 0 0
```
