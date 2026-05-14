This README addition covers how to fix a common Jellyfin startup issue where the server hangs or crashes due to a corrupted or stuck migration process.

---

# Jellyfin Troubleshooting: Migration Failures

If Jellyfin fails to start after an update or migration, it is often due to a conflict in the `migrations.xml` file. Deleting this file forces Jellyfin to re-evaluate the database state and complete the setup.

## Symptoms

* Jellyfin service status shows `active (running)` but the web interface is inaccessible.
* Logs indicate a "Migration failed" or "Database locked" error.
* Server hangs indefinitely during startup tasks.

## Solution: Reset Migration State

### 1. Stop the Jellyfin Service

Before modifying configuration files, ensure the service is not running.

```bash
sudo systemctl stop jellyfin

```

### 2. Locate the Configuration Directory

Navigate to your Jellyfin data path (this may vary based on your installation, e.g., Docker or Bare Metal).

```bash
cd /mnt/home/eugeneb/AppData/jellyfin/config

```

### 3. Remove the Migration File

Check for the existence of `migrations.xml` and delete it.

```bash
# Verify the file exists
ls -la migrations.xml

# Remove the file
rm migrations.xml

```

### 4. Restart Jellyfin

Restart the service. Jellyfin will regenerate the file and attempt to reconcile the database version.

```bash
sudo systemctl start jellyfin

```

---

## Important Notes on Permissions

Ensure your user has ownership of the config directory to avoid "Permission Denied" errors when the application tries to recreate files:

* **Current User:** `eugeneb`
* **Command to fix permissions (if needed):**
```bash
sudo chown -R eugeneb:eugeneb /mnt/home/eugeneb/AppData/jellyfin/config

```



> **Warning:** Always back up your `data` folder before deleting configuration files if you have customized your metadata or user databases extensively.

```

```