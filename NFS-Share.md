Since the T9 is likely formatted as **ext4** or another native Linux filesystem (and not NTFS), we don't need to worry about the specific mounting drivers like `ntfs-3g`. However, the **Permission Mapping** part becomes even more important because Linux filesystems strictly enforce UID/GID ownership.

Here is the updated guide for your `README.md`, specifically tailored to your T9 media library and your existing permissions.

---

# NFS Share: Sharing T9 Media Library to macOS

This guide allows you to share `/mnt/t9medialibrary` with your Mac while **preserving existing permissions** required by Jellyfin.

## 1. Identify Ownership

First, see who currently owns the files so we can tell NFS to "impersonate" that user.

```bash
ls -ld /mnt/t9medialibrary

```

*Take note of the owner name (e.g., `eugeneb`). Now get that user's ID:*

```bash
id eugeneb

```

*(Commonly `uid=1000` and `gid=1000`. We will use **1000** in the steps below.)*

## 2. Configure the NFS Export

Instead of changing the folder's permissions (which would break Jellyfin), we configure the NFS server to map all Mac traffic to your user ID.

1. Open the exports file:
```bash
sudo nano /etc/exports

```


2. Add this line (Replace `1000` if your ID was different):

```text
    /mnt/t9medialibrary 192.168.1.0/24(rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000,insecure)
    ```

### Why this configuration?
*   **`all_squash`**: Treats every connection from your Mac as an anonymous user.
*   **`anonuid/gid=1000`**: Tells Ubuntu that this "anonymous" user is actually you (`eugeneb`). This gives your Mac the same rights to the files that you have on the N100.
*   **`insecure`**: **Required for macOS.** Macs connect using higher-numbered ports that Linux considers "insecure" by default.

---

## 3. Activate the Share
Run these commands to apply the logic and open the firewall:

```bash
# Reload the export table
sudo exportfs -ra

# Ensure the server is running
sudo systemctl restart nfs-server

# Allow the Mac through the firewall
sudo ufw allow from 192.168.1.0/24 to any port nfs

```

---

## 4. Connect from macOS

You don't need to install anything on your Mac.

1. Open **Finder**.
2. Press `Cmd + K`.
3. Enter the URL:
`nfs://<N100_IP_ADDRESS>/mnt/t9medialibrary`
4. Click **Connect**.

---

## Troubleshooting

* **Permission Denied:** Ensure that the user `eugeneb` (UID 1000) actually has `rwx` permissions on the folder on the Ubuntu side.
* **Connection Timed Out:** Double-check your N100 IP address and ensure `ufw` (firewall) isn't blocking the connection.
* **Files are Read-Only:** Verify the T9 drive is mounted as `rw` on Ubuntu by running `mount | grep t9medialibrary`.

```

```