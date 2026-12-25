FROM alpine:3.21 AS alpine
FROM docker.io/n8nio/n8n:nightly

USER root

# Restore apk from the Alpine base stage
COPY --from=alpine /sbin/apk /sbin/apk
COPY --from=alpine /usr/lib/libapk.so* /usr/lib/

RUN apk update && apk add --no-cache \
  python3 \
  py3-pip \
  py3-virtualenv \
  gcc \
  musl-dev \
  libffi-dev \
  openssl-dev

RUN python3 -m venv /opt/venv && \
  /opt/venv/bin/pip install --upgrade pip && \
  /opt/venv/bin/pip install \
    pymongo \
    requests

ENV PATH="/opt/venv/bin:$PATH"

RUN mkdir -p /home/node/.cache && chown -R node:node /home/node/.cache

USER node
