# 📂 Linux File System Table (fstab) Reference

The `/etc/fstab` file is the configuration registry that tells the **Intel N100** how to automatically mount storage drives at boot. 

---

```bash
cat /etc/fstab 
# /etc/fstab: static file system information.
#
# Use 'blkid' to print the universally unique identifier for a
# device; this may be used with UUID= as a more robust way to name devices
# that works even if disks are added and removed. See fstab(5).
#
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
# / was on /dev/nvme0n1p1 during curtin installation
/dev/disk/by-uuid/609272d2-a84f-49cc-a260-cdd89be2ce2c / ext4 defaults 0 1
# /home was on /dev/nvme0n1p3 during curtin installation
/dev/disk/by-uuid/3257aa9d-edc3-4693-9657-4228a76b2a09 /home ext4 defaults 0 1
# /boot/efi was on /dev/nvme0n1p2 during curtin installation
/dev/disk/by-uuid/B5E3-E5F4 /boot/efi vfat defaults 0 1
/swap.img	none	swap	sw	0	0
# 3.6T SATA Internal Drive (sda1)
UUID=9bd5b362-2f49-4a83-8b88-0062c15ea1e5 /mnt/satamedialibrary ext4 defaults,nofail 0 2

# 3.6T External Drive (sdc1 - Label: t9medialibrary)
UUID=3680470d-26fa-4290-a64c-b69999f81e1f /mnt/t9medialibrary ext4 defaults,nofail 0 2

# 931G Samsung Drive (sdb1 - Label: t5medialibrary)
UUID=388af9b6-c272-43e3-90e5-89452ee81bfe /mnt/t5medialibrary ext4 defaults,nofail 0 2

# 2.0T Crucial SSD (sdd2)
UUID=203842A123063CC2 /mnt/ssd2tb ntfs-3g defaults,uid=1000,gid=1000,umask=022,nofail 0 0
```
