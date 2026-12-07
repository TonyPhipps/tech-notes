# Pre-Upgrade Checklist

1. **Clear Package Cache and Check Space:** Command Prompt.
Run `pkg clean -a -y`, then run `zfs list -o name,used,avail,mountpoint pfSense/ROOT/default/var_cache_pkg` and `zpool list`.
*Verification:* `zpool list` reports `HEALTH` as `ONLINE` and `AVAIL` / `FREE` space has increased enough for the upgrade payload.

2. **Review Existing Boot Environments**
Check **System > Boot Environments** (or `bectl list`) to confirm the active environment is healthy and remove any obsolete boot environments you no longer need.

1. **Run the Upgrade and Watch Output**
Start the upgrade via **System > Update** or a direct shell/console session running `pfSense-upgrade` to see any errors at the end of the run.


## What Each Command Does

* **`pkg clean -a -y`**
* Deletes cached `.pkg` archives from `/var/cache/pkg` (`-a` cleans all cached packages, not just outdated ones, and `-y` skips the confirmation prompt).
* Helps before an upgrade because cached packages can consume hundreds of megabytes on a constrained storage pool while `pfSense-upgrade` stages new downloads and clones a boot environment.


* **`zfs list -o name,used,avail,mountpoint pfSense/ROOT/default/var_cache_pkg`**
* Prints the dataset name, space used (`USED`), available pool space (`AVAIL`), and mountpoint (`/var/cache/pkg`) for the package cache dataset.
* Confirms whether cleaning the cache actually freed space in the ZFS dataset hierarchy before you start the upgrade.


* **`zpool list`**
* Shows summary metrics for the entire ZFS pool (`SIZE`, `ALLOC`, `FREE`, `CAP`, `HEALTH`), such as `pfSense` (`6.75G` total).
* Verifies overall pool `HEALTH` (`ONLINE`) and total free capacity so you know there is headroom for ZFS snapshots, boot environment clones, and kernel/base updates.
