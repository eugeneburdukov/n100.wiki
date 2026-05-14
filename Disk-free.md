# 📖 Disk free. System Reference: Linux `df -h` Command

This reference guide breaks down the core utility used to audit, track, and monitor disk space availability and mounting architecture across the server.

---

## 🛠️ The Command Breakdown

The `df` command stands for **Disk Free**. At its core, it queries the file system to analyze space metrics.

```bash
eugeneb@n100:~$ df -h /mnt/*
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1       3.6T  3.3T  330G  92% /mnt/satamedialibrary
/dev/sdd2       1.9T  1.7T  211G  89% /mnt/ssd2tb
/dev/sdb1       916G  475G  395G  55% /mnt/t5medialibrary
/dev/sdc1       3.6T  3.0T  510G  86% /mnt/t9medialibrary
```

### 🔬 Flag & Layer Breakdown

* **df (Core Command):** By default, running raw `df` outputs numbers in raw 1-Kilobyte blocks. This makes rapid calculation highly prone to human error (e.g., displaying `342938492` instead of a recognizable size).
* **-h (Human-Readable Flag):** Instructs the system to automatically compute power-of-two blocks and append metric suffixes. It converts raw numbers into clear, readable expressions like `M` (Megabytes), `G` (Gigabytes), and `T` (Terabytes).


# 🔍 Directory Analyzer: T9 Media Library (ncdu)
When specific drives begin approaching maximum capacity thresholds, use the NCurses Disk Usage (ncdu) analyzer to identify large folders, duplicate data, or expanding caches.

```bash
ncdu /mnt/t9medialibrary
```

