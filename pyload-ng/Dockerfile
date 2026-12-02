ARG BUILD_FROM=ghcr.io/hassio-addons/base-python:20.0.1

FROM ghcr.io/linuxserver/unrar:7.3.2 AS unrar
# hadolint ignore=DL3006
FROM ${BUILD_FROM}

# Set workdir
WORKDIR /tmp

# Copy Python requirements file
COPY requirements.txt /tmp/

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ENV PYTHONUNBUFFERED=1
ENV PYCURL_SSL_LIBRARY=openssl
ARG BUILD_ARCH="amd64"

# Execute during the build of the image

RUN \
    apk update && \
    apk add --no-cache \
        musl=1.2.6-r3 \
        libcrypto3=3.5.10-r0 \
        libssl3=3.5.10-r0 \
        openssl-dev=3.5.10-r0 \
        curl=8.23.0-r0 \
        libcurl=8.23.0-r0 && \
    apk add --no-cache --virtual .build-dependencies \
        libffi-dev=3.8.2-r0 \
        build-base=0.5-r4 \
        curl-dev=8.23.0-r0 \

    \
    && apk add --no-cache \
        7zip=26.01-r0 \
        sqlite=3.53.4-r0 \
        ffmpeg=8.1.3-r0 \
        tesseract-ocr=5.5.2-r0 \
        libjpeg-turbo=3.1.3-r0 \
        gcompat=1.1.0-r4 \
    \
    && pip --no-cache-dir install -r /tmp/requirements.txt  \
    \
    && rm -rf /tmp/* /root/.cache \
    && apk del --purge .build-dependencies


# Copy root filesystem
COPY rootfs /

COPY --from=unrar /usr/bin/unrar-alpine /usr/bin/unrar

ARG BUILD_DESCRIPTION
ARG BUILD_NAME
ARG BUILD_REF
ARG BUILD_REPOSITORY
ARG BUILD_VERSION
LABEL \
    io.hass.name="${BUILD_NAME}" \
    io.hass.description="${BUILD_DESCRIPTION}" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="addon" \
    io.hass.version=${BUILD_VERSION} \
    maintainer="tr4nt0r (https://github.com/tr4nt0r)" \
