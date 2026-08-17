# MomentBackup Unraid templates

Unraid Community Applications metadata for **MomentBackup Hub**.

- Template: [`templates/momentbackup-hub.xml`](templates/momentbackup-hub.xml)
- Image: `ghcr.io/momentbackup/momentbackup-hub`, tag `1.0` (moving minor tag),
  published for `linux/amd64` and `linux/arm64`
- Setup guide: <https://momentbackup.com/hub/>
- Support: <https://momentbackup.com/support/>
- Vendor: Watari Labs Pty Ltd

## What the Hub is

MomentBackup Hub is a private overview of MomentBackup protection that runs on
your own server. It shows whether each computer is protected, warns when
backups stop, and relays signed hub commands. It stores no backup data.

It starts in heartbeat-reporting mode and keeps its identity, accounts, machine
trust, notification queue, and audit history under `/data`. Back that folder up
before changing or removing the container.

## Before the first start

Set **Hub HTTPS address** to the exact HTTPS origin every computer uses. The
template ships the placeholder `https://REPLACE-WITH-UNRAID-IP:8675` so it
cannot be left as it is.

**Use this server's IP address.** An IP needs no name resolution. That matters
in one place that is easy to miss: the container health check asks this address
for the Hub's readiness, and the image carries no mDNS resolver, so it cannot
resolve a `.local` name even when your desktop can. A Hub serving perfectly is
then reported `unhealthy` by `docker ps`, which anything acting on container
health treats as a stopped Hub. A name that resolves inside the container works
too; to keep one, set `MBHUB_HEALTH_PROBE_URL` to a readiness address the
container can reach.

The Hub writes that host into its durable certificate, so changing it later
requires enrolling every computer again.

## Ports, storage, and account

| Setting | Value |
| --- | --- |
| Web UI | HTTPS on container port `8675` |
| Durable state | `/data` (default `/mnt/user/appdata/momentbackup-hub`) |
| Runs as | uid/gid `10001` |
| Privileged | no |
| Health check | built into the image |

`MBHUB_SCAN_PATHS` is empty by default, which means heartbeat mode. Add
container paths only if you deliberately mount backup storage read-only and
want disk scanning.

## Licensing

The MIT license in this repository covers **the catalog metadata only** — the
template XML, the icons, and this README. The MomentBackup Hub container image
itself is proprietary software owned by Watari Labs Pty Ltd and is not covered
by the MIT license.

## Repository layout

```
ca_profile.xml                     repository profile shown in Community Applications
icon.png                           repository icon (512x512)
icons/momentbackup-hub-256.png     application icon used by the template
icons/momentbackup-hub-512.png     larger application icon
templates/momentbackup-hub.xml     the MomentBackup Hub application template
LICENSE                            MIT, covering this metadata only
```
