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
| **Pi-hole** | Network-wide ad and tracker blocking for the whole house, with an allow-list so shopping links still work. |
| **Homelable** | A live, auto-discovered map of every device on the home network. |

## Taking load off the Mac
The Mac mini's memory is mostly needed for the local AI model, so always-on services that don't need a Mac moved to the server. One example is the network map, which used to run in a Docker VM on the Mac.
- **Least privilege for a network scanner:** the map's scanner needs to see the LAN directly, including device MAC addresses. So it runs on host networking with every Linux capability dropped except raw sockets. Its API is firewalled so that only its own containers, on a dedicated Docker bridge, can reach it.
- **Read-only by default:** containers mount their code and settings read-only, with only the folders and files that must change mounted writable. Mounts refuse to start if the source is missing, instead of quietly writing to the wrong disk.
- **Updates that can be rolled back:** before an update, a script records the exact registry digest of every running image and checks that each one can still be pulled. New images are pulled while the old ones keep running. The database is snapshotted with SQLite's backup API, including anything still in the write-ahead log, and checked before the switch. If the snapshot fails, the old version starts again.
- **Reviewed before commit:** every change went through rounds of review by a second AI agent (Codex), seven for this move, and was only committed once it approved. Each finding was fixed and re-tested live on the server.

## Camera clip archive
Home Assistant now copies each new clip from the Blink doorbell camera to the server, and only deletes it from Blink's cloud once the server has proved it holds a good copy.
- **A narrow door in:** Home Assistant logs in with an SSH key that can do exactly one thing: run a small receiver script that accepts two commands, "store this clip" and "confirm this clip". It has no shell, and the key only works from Home Assistant's own address.
- **Proof before delete:** the receiver decodes the video before keeping it (almost every frame must decode, and the length must match what Blink reports). It writes through a temporary file, flushes it to disk, and answers with the file's size and SHA-256 hash. Home Assistant deletes from Blink only after a fresh "confirm" matches.
- **Never overwrites:** a name that already exists is either the same bytes (fine) or a refusal. The clips live in their own folder tree, away from the photo library, and the network share for them is read-only.
- **Tested on the server:** a script runs the receiver against real and deliberately damaged clips (17 cases, all passing).
- **Motion kept separately:** with the camera's live view always on, Blink labels almost every recording as live view, so its own motion folder stayed nearly empty. Home Assistant's motion excerpts now go there instead, through the same narrow door, trimmed to start on a keyframe so they pass the decode check. The first five days were cut out of the full recordings already on the server (199 clips).
- **A nightly cleanup by folder date:** full recordings (about 9 GB a day) are kept for 30 days and motion clips (about 0.35 GB a day) for a year, so the archive levels off instead of filling the disk in about three months.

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
