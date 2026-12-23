---
id: "15680538-da3e-4f7a-9338-33953107fd5f"
name: "SSH stack"
micro_summary: "Custom sshd setup on the Fascinate (CyanogenMod). Where the binary lives, how it autostarts via userinit.sh, the stale-PID failure mode after reboot, and the ssh-up backup script that always works."
status: "resolved"
see_also: []
scope: "Custom sshd setup on the Fascinate (CyanogenMod). Where the binary lives, how it autostarts via userinit.sh, the stale-PID failure mode after reboot, and the ssh-up backup script that always works."
warnings: "After a phone reboot, userinit.sh may skip starting sshd because a stale PID file from the previous boot is still on disk. If SSH is unreachable after reboot, run `su -c \"/data/local/bin/ssh-up\"` from a terminal app on the phone — it kills zombies, removes the stale PID, starts fresh."
position: 3072
---
## Binary location

The sshd binary lives at `/data/local/sshd/sshd`. It is part of a directory bundle (`/data/local/sshd/` also contains `etc/`, `host keys/`, `run/`, `ssh/`, `scp/`, `sftp-server/`, `var/`). The bundle is required — invoking `sshd` from outside that directory fails because the dynamic linker needs `LD_LIBRARY_PATH=/data/local/sshd` and the binary expects relative paths into the bundle.

## Autostart

CyanogenMod's `/system/etc/init.d/90userinit` runs `/data/local/userinit.sh` on every boot, and userinit.sh starts sshd if it's not already running.

## The stale-PID failure mode

userinit.sh checks for a PID file before starting sshd. After a reboot, the PID file from the previous boot is still on disk but the process is dead. userinit.sh sees the stale PID file, thinks sshd is already running, and skips starting it. SSH is then unreachable until manual intervention.

**Fix applied**: userinit.sh updated to verify the PID is actually live (`kill -0 $PID`) before skipping. Stale PID files are deleted and sshd is started fresh.

## Backup script — `ssh-up`

If autostart still fails for any reason, run from a terminal app on the phone:

```bash
su -c "/data/local/bin/ssh-up"
```

This kills any zombie sshd, removes any stale PID file, and starts sshd fresh.