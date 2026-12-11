# Setting up SMR Disks in OpenMediaVault 8
## Requirements
Debian 14 "Forky" (Currently running Testing Branch)
- Kernel 7.2 or higher is required
OpenMediaVault 8 8
Host-Managed SMR Drives
- In this project, I used 8x WD Ultrastar DC HC690 30TB Disks

## Step 1 — Verify before formatting

```
uname -r                                  # 7.2.x or higher
ls -l /dev/disk/by-id/                    # write down the serial→bay map (video + ops)
blkzone info /dev/sdX | head -3           # per drive: expect "Zone model: host-managed"
```

