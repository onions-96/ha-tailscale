# Official Home Assistant base image, pinned by digest (the same one the
# official Samba app uses as of 2026-11).
ARG BUILD_FROM=ghcr.io/home-assistant/base:3.24-2026.11.1@sha256:5021aac8a4b7f2a1397e23a9749dfe9f736463ffa471df6b200216c68d530fe6
FROM $BUILD_FROM

ARG BUILD_ARCH
# To update Tailscale: change the version and both checksums. The checksums come
# from https://pkgs.tailscale.com/stable/tailscale_<version>_<arch>.tgz.sha256
# Then bump "version" in config.yaml.
ARG TAILSCALE_VERSION=1.106.6
ARG TAILSCALE_SHA256_AMD64=c5913f5e0ffe507759df6bdc318c6668b808dd798dd48ccdb085403c3b702eb7
ARG TAILSCALE_SHA256_ARM64=76acc25127c51ea02241030e996e986144d8b9e1097140bba84bd37853ed0c28

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN \
    case "${BUILD_ARCH}" in \
        amd64)   ts_arch=amd64; ts_sha=${TAILSCALE_SHA256_AMD64} ;; \
        aarch64) ts_arch=arm64; ts_sha=${TAILSCALE_SHA256_ARM64} ;; \
        *) echo "Unsupported architecture: ${BUILD_ARCH}"; exit 1 ;; \
    esac \
    && apk add --no-cache iproute2 iptables \
    && if [ -x /sbin/xtables-nft-multi ]; then \
           ln -sf /sbin/xtables-nft-multi /sbin/iptables; \
           ln -sf /sbin/xtables-nft-multi /sbin/ip6tables; \
       fi \
    && curl -fsSL -o /tmp/tailscale.tgz \
        "https://pkgs.tailscale.com/stable/tailscale_${TAILSCALE_VERSION}_${ts_arch}.tgz" \
    && echo "${ts_sha}  /tmp/tailscale.tgz" | sha256sum -c - \
    && tar xzf /tmp/tailscale.tgz -C /tmp \
    && install -m 0755 \
        "/tmp/tailscale_${TAILSCALE_VERSION}_${ts_arch}/tailscale" \
        "/tmp/tailscale_${TAILSCALE_VERSION}_${ts_arch}/tailscaled" \
        /usr/local/bin/ \
    && rm -rf /tmp/tailscale.tgz "/tmp/tailscale_${TAILSCALE_VERSION}_${ts_arch}"

COPY rootfs /
