# Tailscale (minimal)

Runs the official Tailscale client so you can reach Home Assistant from your
own Tailscale devices. It does nothing else.

## First start

Open the **Log** tab and open the `https://login.tailscale.com/...` link it
prints, then sign in. The device appears in your tailnet as `homeassistant`.

## What it does not do (on purpose)

- No Serve/Funnel: Home Assistant is never published to the internet.
- No exit node, no subnet routes, no Tailscale SSH, no Taildrop/Taildrive.
- No access to the Home Assistant API or to any Home Assistant folders.
- No logs sent to Tailscale (`--no-logs-no-support`).

## Updating

Change `TAILSCALE_VERSION` and both checksums in the `Dockerfile` (from
`https://pkgs.tailscale.com/stable/tailscale_<version>_<arch>.tgz.sha256`),
and bump `version` in `config.yaml`. The build fails if a checksum doesn't match.
