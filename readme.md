# Setting up SMR Disks in OpenMediaVault 8
## Requirements
Debian 14 "Forky" (Currently running Testing Branch)
- Kernel 7.2 or higher is required
OpenMediaVault 8 8
Host-Managed SMR Drives
- In this project, I used 8x WD Ultrastar DC HC690 30TB Disks


## Step 1 - Install OpenMediaVault 8

This assumes you already have Debian 14 installed. NOTE: OMV requires no desktop GUI to be installed.

Dependencies installed in this step:

systemd-resolved
gpgv
curl
snapraid
mergerfs
collectd
collectd-core
openmediavault

```
sudo apt update && sudo apt upgrade -y
sudo apt install systemd-resolved gpgv curl snapraid mergerfs
curl --proto '=https' --tlsv1.2 -sSf https://packages.openmediavault.io/archive.key \
  | gpg --yes --dearmor -o /usr/share/keyrings/openmediavault-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/openmediavault-archive-keyring.gpg] \
  http://packages.openmediavault.org/public/ synchrony main" \
  > /etc/apt/sources.list.d/openmediavault.list
sudo apt-get update
wget https://deb.debian.org/debian/pool/main/c/collectd/collectd-core_5.12.0-26_amd64.deb
wget https://deb.debian.org/debian/pool/main/c/collectd/collectd_5.12.0-26_amd64.deb
sudo apt install -y ./collectd-core_5.12.0-26_amd64.deb ./collectd_5.12.0-26_amd64.deb
sudo apt-get install -y openmediavault
```

## Step 2 — Verify before formatting

```
uname -r                                  # 7.2.x or higher
ls -l /dev/disk/by-id/                    # write down the serial→bay map (video + ops)
blkzone info /dev/sdX | head -3           # per drive: expect "Zone model: host-managed"
```


## Step 3 — Format all 8 with XFS (whole device, no partitions)

```
mkfs.xfs /dev/sdX        # ×8, each whole drive
```


## Step 4 - Add Disks to OMV via GUI

Navigate to Storage -> File Systems

Click "Mount an existing file system"

Add each of your disks, clicking "Save" in between.

When all disks have been added, click the checkbox to Apply Changes to OMV.


## Step 5 - Configure MergerFS for Data Disks

Next, merge your Data disks together into a single directory at /mnt/storage

```
sudo mkdir /mnt/storage
```

Now open fstab, and note the UUIDs of the disks mounted by OMV. They will show up between the >>> [openmediavault] markers. Below is my OMV server's fstab.

```
sudo nano /etc/fstab

# >>> [openmediavault]
/dev/disk/by-uuid/402f5b68-bc72-4fd7-aa56-d441594f7805          /srv/dev-disk-by-uuid-402f5b68-bc72-4fd7-aa56-d441594f7805      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
/dev/disk/by-uuid/68a124d3-aa9c-43fb-a70a-cd1fcb0521c2          /srv/dev-disk-by-uuid-68a124d3-aa9c-43fb-a70a-cd1fcb0521c2      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
/dev/disk/by-uuid/83de954f-e6d0-4a3a-9bd8-81eca7772964          /srv/dev-disk-by-uuid-83de954f-e6d0-4a3a-9bd8-81eca7772964      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
/dev/disk/by-uuid/d44bd1c1-4fb1-460e-95c5-bc0e6fdfe081          /srv/dev-disk-by-uuid-d44bd1c1-4fb1-460e-95c5-bc0e6fdfe081      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
/dev/disk/by-uuid/5280fe2c-4d2a-4c42-ac7f-47bf2c67a00b          /srv/dev-disk-by-uuid-5280fe2c-4d2a-4c42-ac7f-47bf2c67a00b      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
/dev/disk/by-uuid/a36614de-ec7f-4f31-b7a8-a856558591c0          /srv/dev-disk-by-uuid-a36614de-ec7f-4f31-b7a8-a856558591c0      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
/dev/disk/by-uuid/e680e4b3-c974-4c9d-8f7f-3cf098ed7df6          /srv/dev-disk-by-uuid-e680e4b3-c974-4c9d-8f7f-3cf098ed7df6      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
/dev/disk/by-uuid/94b9d1cf-9312-4202-8335-8399c373927f          /srv/dev-disk-by-uuid-94b9d1cf-9312-4202-8335-8399c373927f      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
# <<< [openmediavault]
```

We'll be assigning the first 6 disks to the datapool with mergerfs. Copy the mount point (/srv/dev-by#######) of the data disks, and paste into a colon delimited string, with mergerfs settings at the end.

```
/srv/dev-disk-by-uuid-<D1>:/srv/dev-disk-by-uuid-<D2>:/srv/dev-disk-by-uuid-<D3>:/srv/dev-disk-by-uuid-<D4>:/srv/dev-disk-by-uuid-<D5>:/srv/dev-disk-by-uuid-<D6>  /mnt/storage  mergerfs  defaults,allow_other,category.create=epmfs,minfreespace=10G,moveonenospc=true,cache.files=off  0  0
```

Place this on the line immediately underneath  <<< [openmediavault], and your fstab should look like this (with your own UUIDs)

```
# >>> [openmediavault]
/dev/disk/by-uuid/402f5b68-bc72-4fd7-aa56-d441594f7805          /srv/dev-disk-by-uuid-402f5b68-bc72-4fd7-aa56-d441594f7805      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
/dev/disk/by-uuid/68a124d3-aa9c-43fb-a70a-cd1fcb0521c2          /srv/dev-disk-by-uuid-68a124d3-aa9c-43fb-a70a-cd1fcb0521c2      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
/dev/disk/by-uuid/83de954f-e6d0-4a3a-9bd8-81eca7772964          /srv/dev-disk-by-uuid-83de954f-e6d0-4a3a-9bd8-81eca7772964      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
/dev/disk/by-uuid/d44bd1c1-4fb1-460e-95c5-bc0e6fdfe081          /srv/dev-disk-by-uuid-d44bd1c1-4fb1-460e-95c5-bc0e6fdfe081      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
/dev/disk/by-uuid/5280fe2c-4d2a-4c42-ac7f-47bf2c67a00b          /srv/dev-disk-by-uuid-5280fe2c-4d2a-4c42-ac7f-47bf2c67a00b      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
/dev/disk/by-uuid/a36614de-ec7f-4f31-b7a8-a856558591c0          /srv/dev-disk-by-uuid-a36614de-ec7f-4f31-b7a8-a856558591c0      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
/dev/disk/by-uuid/e680e4b3-c974-4c9d-8f7f-3cf098ed7df6          /srv/dev-disk-by-uuid-e680e4b3-c974-4c9d-8f7f-3cf098ed7df6      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
/dev/disk/by-uuid/94b9d1cf-9312-4202-8335-8399c373927f          /srv/dev-disk-by-uuid-94b9d1cf-9312-4202-8335-8399c373927f      xfs     defaults,nofail,usrquota,grpquota,inode64       0 2
# <<< [openmediavault]
/srv/dev-disk-by-uuid-<D1>:/srv/dev-disk-by-uuid-<D2>:/srv/dev-disk-by-uuid-<D3>:/srv/dev-disk-by-uuid-<D4>:/srv/dev-disk-by-uuid-<D5>:/srv/dev-disk-by-uuid-<D6>  /mnt/storage  mergerfs defaults,allow_other,category.create=epmfs,minfreespace=10G,moveonenospc=true,cache.files=off  0  0
```

At this point, refresh systemd, and then reboot the server for all changes to apply.

```
sudo systemctl daemon-reload
sudo reboot
```

When the server boots back up, check to make sure the disks and disk pool have properly mounted.

```
findmnt -no TARGET | grep -E 'dev-disk|storage'

├─/mnt/storage
├─/srv/dev-disk-by-uuid-68a124d3-aa9c-43fb-a70a-cd1fcb0521c2
├─/srv/dev-disk-by-uuid-d44bd1c1-4fb1-460e-95c5-bc0e6fdfe081
├─/srv/dev-disk-by-uuid-402f5b68-bc72-4fd7-aa56-d441594f7805
├─/srv/dev-disk-by-uuid-94b9d1cf-9312-4202-8335-8399c373927f
├─/srv/dev-disk-by-uuid-83de954f-e6d0-4a3a-9bd8-81eca7772964
├─/srv/dev-disk-by-uuid-5280fe2c-4d2a-4c42-ac7f-47bf2c67a00b
├─/srv/dev-disk-by-uuid-a36614de-ec7f-4f31-b7a8-a856558591c0
├─/srv/dev-disk-by-uuid-e680e4b3-c974-4c9d-8f7f-3cf098ed7df6
```

If /mnt/storage is mounted, the pool's data disks are properly configured.


## Step 6 - Configure SnapRAID parity disks

Running just the XFS pool above, we're essentially in a big RAID 1 with no failover. To enable parity, we're going to configure SnapRAID on the last two disks, giving us a 2-drive failover, similar to a RAID 6 or RaidZ2. First, create a configuration file for SnapRAID:

```
sudo mkdir /var/snapraid
sudo nano /etc/snapraid.conf

# parity (sdf / ZPG71YPG, sdg / ZPG71A0G)
parity   /srv/dev-disk-by-uuid-<07>/snapraid.parity
2-parity /srv/dev-disk-by-uuid-<08>/snapraid.parity

# content: 3 copies, 3 different disks (boot + d1 + d2)
content /var/snapraid/snapraid.content
content /srv/dev-disk-by-uuid-<07>/snapraid.content
content /srv/dev-disk-by-uuid-<08>/snapraid.content

# data
data d1 /srv/dev-disk-by-uuid-<01>/
data d2 /srv/dev-disk-by-uuid-<02>/
data d3 /srv/dev-disk-by-uuid-<03>/
data d4 /srv/dev-disk-by-uuid-<04>/
data d5 /srv/dev-disk-by-uuid-<05>/
data d6 /srv/dev-disk-by-uuid-<06>/
```

In this file, Disks # 7 + 8 are used as parity disks, with Disks # 1 - 6 already defined as our drive pool as data disks.

Next, create a script that will synchronize disk parity. NOTE: Unlike traditional RAID / ZFS systems, parity only occurs on a schedule, not live during disk writes.

```
sudo nano /usr/local/bin/snapraid-sync-safe.sh

#!/usr/bin/env bash
set -euo pipefail
for d in \
  /srv/dev-disk-by-uuid-<01> \
  /srv/dev-disk-by-uuid-<02> \
  /srv/dev-disk-by-uuid-<03> \
  /srv/dev-disk-by-uuid-<04> \
  /srv/dev-disk-by-uuid-<05> \
  /srv/dev-disk-by-uuid-<06>; do
  mountpoint -q "$d" || { echo "ABORT: $d not mounted"; exit 1; }
done
snapraid sync
snapraid -p 8 scrub
```

Next, add that script to a cronjob, scheduled to run AFTER backups will occur.

```
sudo crontab -e

0 7 * * * /usr/local/bin/snapraid-sync-safe.sh >> /var/log/snapraid-sync.log 2>&1
```

This will run `snapraid sync` and `snapraid scrub` Daily at 7AM.
