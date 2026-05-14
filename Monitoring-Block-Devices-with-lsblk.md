### Monitoring Block Devices with `lsblk`

The `lsblk` (list block devices) command is a standard Linux utility used to display information about all available or specified block devices (like hard drives, SSDs, and USB sticks). It reads the `sysfs` file system and `udev db` to gather information.

---

## 1. Basic Usage

To see a tree-like list of your drives and partitions:

```bash
lsblk

```

## 2. Recommended Flags for N100 Setup

When managing your media library and external drives (like the T9), these flags provide the most useful information:

* **`-f` (File System):** Shows the UUID, mount point, and file system type (e.g., ext4, ntfs). This is essential for your `/etc/fstab` configuration.


```bash
lsblk -f

```


* **`-m` (Permissions):** Shows ownership, group, and mode (permissions) of the device.


```bash
lsblk -m

```


* **`-p` (Full Paths):** Prints the full device path (e.g., `/dev/sdb1` instead of just `sdb1`).


```bash
lsblk -p

```



---

## 3. Identifying the T9 Drive

In your specific setup, you can combine flags to quickly identify which device is your Samsung T9:

```bash
lsblk -fo NAME,FSTYPE,SIZE,MOUNTPOINT,UUID

```

### Columns Breakdown:

| Column | Use Case |
| --- | --- |
| **NAME** | The device identifier (e.g., `sdb2`).

 |
| **FSTYPE** | Confirms if the drive is `ntfs` or `ext4`.

 |
| **SIZE** | Helps distinguish between a small OS drive and a 2TB T9 SSD.

 |
| **MOUNTPOINT** | Confirms where the drive is attached (e.g., `/mnt/t9medialibrary`).

 |
| **UUID** | The unique ID needed for persistent mounting in your notes.

 |

---

## 4. Common Troubleshooting

If a drive is plugged in but not appearing in `lsblk`:

1. Check physical connections (USB port/cable).
2. Run `dmesg | tail` to see if the kernel detected the hardware.
3. Ensure the drive has been formatted with a partition table (GPT or MBR).

```

```