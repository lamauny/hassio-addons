ARG BUILD_ARCH
ARG BUILD_VERSION=latest
FROM ghcr.io/music-assistant/server:${BUILD_VERSION}

# Installation de patch et nettoyage du cache apt
RUN apt-get update && \
    apt-get install -y --no-install-recommends patch && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Ajout des fichiers locaux
COPY rootfs/ /

# Déplacement des providers et application des patchs
RUN SITE="$(python3 -c 'import sysconfig; print(sysconfig.get_paths()["purelib"])')" && \
    if [ -d "/providers" ]; then \
        cp -a /providers/. "$SITE/music_assistant/providers/" && \
        rm -rf /providers; \
    fi && \
    if [ -d "/patches" ]; then \
        cd "$SITE/music_assistant/" && \
        for p in /patches/*; do \
            [ -f "$p" ] && patch -p1 < "$p"; \
        done && \
        rm -rf /patches; \
    fi
