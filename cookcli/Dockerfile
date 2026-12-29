ARG BUILD_FROM=ghcr.io/hassio-addons/ubuntu-base:stable

FROM $BUILD_FROM AS base

ENV LANG C.UTF-8
ARG BUILD_ARCH
ARG BUILD_VERSION

COPY rootfs /
COPY --from=ghcr.io/cooklang/cookcli:0.44.0@sha256:67b8a4142efc5f75c9752d2484e1d01365042b026d388fefc008348d32886783 /usr/local/bin/cook /
