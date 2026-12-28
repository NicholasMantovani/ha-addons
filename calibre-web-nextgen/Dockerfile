# ==============================================================================
# Home Assistant add-on wrapper for Calibre-Web NextGen
# Upstream: https://github.com/new-usemame/Calibre-Web-NextGen
# (a drop-in continuation of Calibre-Web Automated: same volumes, same data)
#
# BUILD_FROM is injected by the Supervisor from build.yaml (per architecture).
# The default below allows a plain `docker build` and is kept in sync by
# .github/workflows/sync-upstream.yml.
# ==============================================================================
ARG BUILD_FROM=ghcr.io/new-usemame/calibre-web-nextgen:v4.1.110
# hadolint ignore=DL3006
FROM ${BUILD_FROM}

ARG BUILD_ARCH
ARG BUILD_VERSION

# Add-on overlay:
#   /etc/s6-overlay/s6-rc.d/init-ha-setup/            s6-rc oneshot definition
#   /etc/s6-overlay/s6-rc.d/user/contents.d/          enables it
#   /etc/s6-overlay/s6-rc.d/init-migrations/dependencies.d/init-ha-setup
#                                                     runs it BEFORE the LSIO init chain
#   /etc/s6-overlay/scripts/00-ha-setup.sh            the actual setup script
#   /etc/s6-overlay/s6-rc.d/svc-ha-ingress/        nginx for Home Assistant Ingress
#   /etc/nginx/ha-ingress.conf                     its configuration
#
# nginx: Ingress reverse proxy (X-Ingress-Path -> X-Script-Name)
# jq: ships with the LinuxServer.io base image; installed only if missing
# hadolint ignore=DL3008
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends nginx; \
    if ! command -v jq >/dev/null 2>&1; then \
        apt-get install -y --no-install-recommends jq; \
    fi; \
    rm -rf /var/lib/apt/lists/*

COPY rootfs/ /

# - Strip CRLF in case the repo was checked out on Windows without .gitattributes
# - Make the scripts executable (git on Windows does not preserve the +x bit)
RUN set -eux; \
    find /etc/s6-overlay/s6-rc.d/init-ha-setup /etc/s6-overlay/s6-rc.d/svc-ha-ingress \
        /etc/s6-overlay/scripts/00-ha-setup.sh /etc/nginx/ha-ingress.conf \
        -type f -exec sed -i 's/\r$//' {} +; \
    chmod 0755 /etc/s6-overlay/scripts/00-ha-setup.sh /etc/s6-overlay/s6-rc.d/svc-ha-ingress/run; \
    nginx -t -c /etc/nginx/ha-ingress.conf

# HEALTHCHECK is inherited from the upstream image: /usr/local/bin/cwa-healthcheck
# checks the web app, the library database and the ingest / metadata services.

LABEL \
    io.hass.name="Calibre-Web NextGen" \
    io.hass.description="Calibre-Web NextGen packaged as a Home Assistant add-on" \
    io.hass.type="addon" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.version="${BUILD_VERSION}" \
    org.opencontainers.image.title="Calibre-Web NextGen (Home Assistant add-on)" \
    org.opencontainers.image.source="https://github.com/NicholasMantovani/ha-addons" \
    org.opencontainers.image.licenses="GPL-3.0"
