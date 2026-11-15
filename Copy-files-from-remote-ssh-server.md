---
layout: default
title: Copy Files from Remote SSH Server
---

# Copy Files from Remote SSH Server

Quick reference commands for transferring files and folders from a remote Linux server to a local Mac over SSH.

## 1. Using `scp` (Standard Copy)

Best for quick, uninterrupted transfers. Wrap remote paths containing parentheses or spaces in single quotes `'...'` so Zsh does not misinterpret them, and use `-r` for folders.

```bash
scp -r 'eugeneb@192.168.1.54:/mnt/t5medialibrary/t5library/t5medialibrary/Movies/The_Odyssey_(2026)' /Users/eugenebws/Downloads/Movies
```

## 2. Using rsync (Resumable Transfer)
```bash
rsync -avP 'eugeneb@192.168.1.54:/mnt/t5medialibrary/t5library/t5medialibrary/Movies/The_Odyssey_(2026)' /Users/eugenebws/Downloads/Movies
```