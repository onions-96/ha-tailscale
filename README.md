# Minimal Tailscale app for Home Assistant

A small Home Assistant app that runs the official Tailscale client with as few
permissions as possible. Home Assistant builds it from source on your machine
and checks the Tailscale download against Tailscale's published SHA-256 checksum.

Add `https://github.com/onions-96/ha-tailscale` under Settings → Apps →
Repositories. See [tailscale/DOCS.md](tailscale/DOCS.md).
