ARG BUILDER_IMAGE=debian:trixie-20261123

FROM ${BUILDER_IMAGE} AS builder

ARG MAINTAINER_NAME="Andrey Volk"
ARG MAINTAINER_EMAIL="andrey@signalwire.com"

ARG DATA_DIR=/data

LABEL maintainer="${MAINTAINER_NAME} <${MAINTAINER_EMAIL}>"

SHELL ["/bin/bash", "-c"]

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get -q update \
    && apt-get -y -q install \
        build-essential \
        ca-certificates \
        debhelper \
        dpkg-dev \
        flac \
        sox \
        wget \
        xz-utils

RUN update-ca-certificates --fresh

# The packaging only: the sounds come from the releases, see get-orig-source
# in debian/rules.tmpl
COPY debian ${DATA_DIR}/freeswitch-sounds/debian
COPY debian.sh ${DATA_DIR}/freeswitch-sounds/
WORKDIR ${DATA_DIR}/freeswitch-sounds

# Every source package of debian/. debian.sh builds one in a directory next
# to this one and leaves its files in ${DATA_DIR}; "bash -e" stops it at the
# first command that fails.
RUN set -e; \
    for changelog in debian/*.changelog; do \
        bash -e ./debian.sh "$(basename "${changelog}" .changelog)"; \
    done; \
    mkdir OUT; \
    mv -v ../*.deb OUT/.

# Artifacts image (mandatory part, the resulting image must have a single filesystem layer)
FROM scratch
COPY --from=builder /data/freeswitch-sounds/OUT/ /
