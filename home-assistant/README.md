# home-assistant

Home Assistant, running the official image in the cluster. Everything is set up in its own UI;
this folder only says how it runs.

| | |
|---|---|
| Address at home | `https://homeassistant.mw.local` |
| Namespace | `home-assistant` |
| Runs on | `pi5-m1`, on the node's own network (port 8123) |
| Its data | `/mnt/ext1/home-assistant` on `pi5-m1` |

## First start

1. Add a DNS record for `homeassistant.mw.local`, like the other `mw.local` addresses.
2. Push this folder and the entry in `HomeLab.ArgoCD.Applications`. Argo CD deploys it; the folder on the disk is created by itself.
3. Open `http://192.168.0.11:8123` (straight to the Pi, not through Traefik) and create your account.
   The first start can take a few minutes.
4. Set the trusted proxies (see below). Until then `homeassistant.mw.local` answers "400 Bad Request".
5. Turn on two-step login under your profile before giving it a public address.

## Trusted proxies

Traefik and the Cloudflare tunnel pass on the visitor's real address, and Home Assistant refuses
that from anyone it does not trust. Since 2026.8 this is set in the UI only; an `http:` block in
`configuration.yaml` is ignored.

Settings, System, Network, Reverse proxy: turn on **Trust X-Forwarded-For** and add

| Trusted proxy | Who it is |
|---|---|
| `10.42.0.0/16` | pods in the cluster (Traefik, the Cloudflare tunnel) |
| `192.168.0.11/32` | `pi5-m1` |
| `192.168.0.76/32` | `pi5-w1` |

The log line `A request from a reverse proxy was received from <address>` names an address that is missing here.

## Update

Change `image.tag` in `values.yaml` and push. Read the release notes for a new monthly release first.

## The config folder

Everything Home Assistant knows is in `/mnt/ext1/home-assistant` and nowhere else: back it up
(Settings, System, Backups makes a file you can download).

`configuration.yaml` is put there on the first start only, from `templates/configmap.yaml`.
After that the file on the disk counts: a change to the template does nothing until you edit
the file on the disk too, or delete it and restart the pod.

## A public address

In the Cloudflare tunnel, add a public hostname that points at
`http://home-assistant.home-assistant.svc.cluster.local:8123`.

## A Zigbee or Z-Wave USB stick

Not set up. The stick must sit in `pi5-m1`, and the deployment then needs the device passed in
to the container.
