# Home server

An old desktop (i5-3330, 16 GB RAM, GTX 750 Ti) given a second life as a home server, mainly to replace a Google Photos subscription.

## Build
- **OS:** Debian 13 (netinst), installed headless from a 2 GB USB stick. Managed over SSH with keys only; password and root logins are off.
- **Disks:** a 120 GB SSD holds the OS, Docker and the Immich database (fast random I/O). A 2 TB HDD holds photos, the file share and nightly database dumps. Each disk can help rebuild the other.
- **Everything is a compose file** in a git repo, one folder per app, with secrets in untracked `.env` files.
- **Security:** key-only SSH, a default-deny firewall with services limited to the home network and a private VPN, and automatic security updates.

## Services
| Service | What it does |
|---|---|
| **Immich** | Self-hosted Google Photos: phone backup, face recognition, smart search, albums. |
| **Samba** | A network share that shows up in Finder and on other devices. |
| **Tailscale** | Private remote access: the apps are reached through the VPN, not opened to the internet. |
| **avahi** | `homeserver.local` keeps working when DHCP hands out a new address. |
| **smartd + ntfy** | Regular disk self-tests; failures and overheating send a push to the phone. |

## Small automations around Immich
- A 15-minute systemd timer adds every new upload (phone backup or Google Takeout import) to a "Photo Backup" album, through the Immich API.
- A one-off job waited for a 156 GB copy to finish, scanned it as an external library, and sorted it into albums by source folder.

## Rescuing an old Windows drive
The 2 TB drive still held a Windows install and years of family photos. Windows Fast Startup had left NTFS marked as "in use", so Linux would only open it read-only. The order of work:
1. Mount everything read-only and list it. Nothing gets wiped without a folder-by-folder review.
2. Wipe only the Windows system partitions, by **disk serial** (device letters swapped between boots, and `sdb` turned out to be the OS SSD), and make an ext4 storage partition there.
3. Copy the wanted folders off the old partition, then verify file counts, byte totals and an rsync dry run per folder.
4. Recover two JPEGs that NTFS couldn't read (a damaged compressed run) with `ntfscat`, at 99.8%.
5. Find 211 files that had been blank (all `0xFF`) since a failed copy years earlier, and set them aside instead of letting them show as broken tiles.
6. Delete the old partition and grow ext4 across the whole disk while it was in use (`resizepart` + `resize2fs`), with no downtime.
