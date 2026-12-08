# UniFi OS Server — unattended install from a Ventoy USB

One USB stick turns a bare x64 PC into a ready UniFi OS Server in about 15 minutes:
Ubuntu Server 26.04.1 is installed unattended, and on first boot the server updates
itself and installs the latest UniFi OS Server.

## Files

| File | Goes to | Purpose |
| --- | --- | --- |
| `ventoy.json` | `/ventoy/ventoy.json` on the USB | Tells Ventoy to offer the template for the Ubuntu ISO |
| `unifi-os-server.yaml` | `/ventoy/unifi-autoinstall/unifi-os-server.yaml` on the USB | Ubuntu autoinstall template |

## USB layout

```
<USB drive>
├── iso
│   └── ubuntu-26.04.1-live-server-amd64.iso
└── ventoy
    ├── ventoy.json
    └── unifi-autoinstall
        └── unifi-os-server.yaml
```

Everything goes on the large `Ventoy` partition, never on the small `VTOYEFI` one.
Ubuntu ISO: https://releases.ubuntu.com/26.04.1/ubuntu-26.04.1-live-server-amd64.iso

## Install

1. Boot the target PC from the USB, pick the Ubuntu ISO, then template **1**.
2. **Storage screen** — the largest internal disk is pre-selected (USB and removable
   disks are skipped). Check it, choose Done, then confirm the destructive action.
3. **Profile screen** — server name, username and a per-site password.
4. **Reboot Now**, remove the USB when asked, press Enter.
5. When the console shows `UniFi setup: READY`, open `https://<server-ip>:11443`
   in one browser tab and run the setup wizard.

## What happens automatically

- Whole disk to LVM, root volume grown to all free space
- Time zone Asia/Jerusalem, chrony with `il.pool.ntp.org` plus the gateway
- OpenSSH server
- The DHCP address received during install is frozen as a static address
- First boot: full upgrade, podman, download and install of the latest
  UniFi OS Server (x64); retries every 2 minutes until there is internet

## Logs

- `/var/log/novocom-autoinstall.log` — install-time steps
- `/var/log/novocom-firstboot.log` — first boot, updates and UniFi install

## Status

Tested in a virtual machine. Not yet tested from the USB stick on physical hardware.
