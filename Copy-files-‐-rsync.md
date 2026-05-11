# 🔄 Efficient File Syncing with rsync

This guide covers how to use `rsync` with the `-ahP` flag combination to move or back up media libraries on the **Intel N100**. This is the most reliable way to ensure data integrity while getting real-time feedback.

---

## The Master Command

```bash
rsync -ahP /source/path/ /destination/path/
```

### 🛠️ Flag Breakdown

| Flag | Name | Function |
| :--- | :--- | :--- |
| **`-a`** | **Archive** | Preserves permissions, ownership, symlinks, and timestamps. Essential for backups. |
| **`-h`** | **Human-Readable** | Converts speeds and sizes into easy formats (e.g., `1.2 GB` instead of bytes). |
| **`-P`** | **Progress + Partial** | Shows a live progress bar **AND** allows resuming an interrupted transfer. |