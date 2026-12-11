# nasbackup

Nightly backup of one NAS to a second NAS that is only switched on for the backup.

A small Linux host (in my setup a Debian LXC container on Proxmox) wakes the backup NAS via Wake-on-LAN, mounts the shares of both NAS via NFS, runs [rsnapshot](https://rsnapshot.org/) and sends the log by mail. Afterwards it sets a flag file on the backup NAS, which then shuts itself down.

Written for two Synology NAS, but anything that exports NFS shares and can run a scheduled shell script should work.

## Quick start

```bash
git clone https://github.com/mrasdev/nasbackup.git /opt/nasbackup && cd /opt/nasbackup && cp config.example config && ${EDITOR:-nano} config
```

Then adjust `/etc/rsnapshot.conf` and add a cron job, see [Installation](#installation).

## How it works

`nasbackup` runs these steps:

1. Take a lock (`flock`) so that only one instance runs.
2. Wake up the target NAS via Wake-on-LAN, if needed, and wait until it answers ping and NFS (port 2049).
3. Mount the source shares and the target share via NFS. Shares that are already mounted are left alone.
4. Remove the shutdown flag from the target share.
5. Optional cleanup: delete old files in a configured directory (e.g. camera recordings).
6. Run `rsnapshot monthly` on the configured day of the month, `rsnapshot weekly` on the configured day of the week and `rsnapshot daily` every time.
7. Set the shutdown flag, unless the keepalive flag exists.
8. Unmount everything it mounted, also on errors or when aborted.
9. Mail a summary with errors, command output and the rsnapshot log. The subject is `nasbackup OK` or `nasbackup ERROR`.

On an error before the backup, the script stops at that point, sets the shutdown flag (if the target share was mounted) and mails the error.

## Files

| File | Purpose |
|---|---|
| `nasbackup` | The backup run, meant for cron |
| `naswakeup` | Wake up the target NAS and remove the shutdown flag, e.g. to restore files |
| `naskeepalive` | Set the keepalive flag: the target NAS stays on after the next backup |
| `nasshutdown` | Remove the keepalive flag and set the shutdown flag |
| `common` | Shared functions, sourced by all scripts |
| `config.example` | Template for `config` |
| `rsnapshot.conf.example` | Template for `/etc/rsnapshot.conf` |

`config` holds your IP addresses, MAC address and mail address. It is listed in `.gitignore` and must be in the same directory as the scripts.

## Requirements

- bash, `flock`, `mountpoint`, `timeout` (util-linux, coreutils)
- `rsnapshot`, `rsync`
- NFS client (`nfs-common`)
- `wakeonlan`
- A working `mail` command, e.g. `mailutils` with a Postfix relay
- Root rights (mounting, rsnapshot)
- Both NAS export the shares via NFS to the backup host. Wake-on-LAN is enabled on the target NAS.

On Debian:

```bash
apt install rsnapshot rsync nfs-common wakeonlan mailutils git
```

When running in an LXC container on Proxmox, the container needs NFS mounts allowed (privileged container or the `mount=nfs` feature).

## Installation

```bash
git clone https://github.com/mrasdev/nasbackup.git /opt/nasbackup
cd /opt/nasbackup
cp config.example config
cp rsnapshot.conf.example /etc/rsnapshot.conf
```

1. Edit `config`: IP addresses, host names, shares, MAC address of the target NAS, mail address. `nfsPrefix` is the path in front of the share name in the NFS export (Synology: `/volume1`).
2. Create the mount points. The scripts mount to `/mnt/<host>/<share>`:

   ```bash
   mkdir -p /mnt/sourcenas/{backup,homes,media} /mnt/backupnas/backup
   ```

3. Edit `/etc/rsnapshot.conf`: `snapshot_root` is the target mount point, the `backup` lines point to the source mount points. Use tabs between fields. Then test:

   ```bash
   rsnapshot -c /etc/rsnapshot.conf configtest
   ```

4. Run `./nasbackup` once by hand and check the mail.
5. Add a cron job, e.g. in `/etc/crontab`:

   ```
   00 4	* * *	root	/opt/nasbackup/nasbackup
   ```

## Shutting down the target NAS

The scripts only create the file `shutdown.now` in the root of the target share. The target NAS has to check for it and shut itself down. On a Synology this is a scheduled task in DSM (Control Panel > Task Scheduler > Create > Scheduled Task > User-defined script), run as `root`, e.g. every 5 minutes:

```bash
flag=/volume1/backup/shutdown.now
if [ -f "$flag" ]; then
	rm -f "$flag"
	poweroff
fi
```

Adjust the path to your target share. This is an example, check it on your NAS before relying on it.

While `keepalive` exists in the target share, `nasbackup` does not set the shutdown flag. Use `naskeepalive` before maintenance (e.g. data scrubbing or a disk replacement) and `nasshutdown` when you are done.

## Notes

- `rsnapshot.conf` uses `no_create_root 1`. If the target share is not mounted, rsnapshot stops instead of filling the local disk.
- rsync exclude patterns starting with `/` are matched against the full source path when rsnapshot uses `--relative`. Patterns without a leading `/` match at any depth in all backup points.
- The optional cleanup deletes files older than `cleanupDays` in subdirectories of `cleanupDir`, not in `cleanupDir` itself. Exclude that directory in `rsnapshot.conf` if it should not be backed up.

## License

MIT, see [LICENSE](LICENSE).
