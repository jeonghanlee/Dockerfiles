# check=skip=InvalidDefaultArgInFrom
#  author  : Jeong Han Lee
#  email   : jeonghan.lee@gmail.com
#  version : 0.1.0
#
# Test image: the supervised runner image plus a recceiver, so that an IOC with
# reccaster can be checked against a recceiver in one container. The recceiver
# runs as a second s6 service next to the IOCs. It is not part of the
# 18-image release set.
ARG IMAGE_VERSION
FROM jeonghanlee/debian13-epics-runner:${IMAGE_VERSION}

ARG RECSYNC_REPO=https://github.com/ChannelFinder/recsync.git
ARG RECSYNC_REF=9834b94
ARG BUILD_DATE
ARG BUILD_VERSION

LABEL org.label-schema.schema-version="1.0"
LABEL org.label-schema.build-date=$BUILD_DATE
LABEL org.label-schema.name="jeonghanlee/debian13-epics-recceiver-test"
LABEL org.label-schema.description="Debian 13 EPICS runner image with a recceiver for IOC reccaster checks"
LABEL org.label-schema.url="https://github.com/jeonghanlee/Dockerfiles/"
LABEL org.label-schema.version=$BUILD_VERSION
LABEL epics.recsync-ref=$RECSYNC_REF

# The runner image has the venv module but not ensurepip, so python3-venv is
# installed first. Package versions follow the Debian archive.
# hadolint ignore=DL3008
RUN apt-get update -y && \
    apt-get install -y --no-install-recommends python3-venv && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# The recceiver server runs from a venv (PEP 668): the pinned requirements
# first, then the server source from the pinned recsync commit without its
# unpinned dependency list.
COPY requirements.txt /tmp/requirements.txt
RUN git clone "${RECSYNC_REPO}" /tmp/recsync && \
    git -C /tmp/recsync checkout "${RECSYNC_REF}" && \
    python3 -m venv /opt/recceiver-venv && \
    /opt/recceiver-venv/bin/pip install --no-cache-dir -r /tmp/requirements.txt && \
    /opt/recceiver-venv/bin/pip install --no-cache-dir --no-deps /tmp/recsync/server && \
    printf '%s %s %s %s\n' recsync "${RECSYNC_REPO}" "$(git -C /tmp/recsync rev-parse HEAD)" "$(date -u +%FT%TZ)" >> /etc/epics-bake.manifest && \
    rm -rf /tmp/recsync /tmp/requirements.txt && \
    install -d /etc/recceiver

# Entry point: with arguments it runs them; without, it writes the recceiver
# configuration, adds the recceiver to the s6 scan directory, and hands over
# to the s6-svscan entry point of the runner image.
COPY recceiver-entrypoint /usr/local/bin/recceiver-entrypoint
RUN chmod 0755 /usr/local/bin/recceiver-entrypoint
ENTRYPOINT ["/usr/local/bin/recceiver-entrypoint"]
