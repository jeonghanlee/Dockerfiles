# check=skip=InvalidDefaultArgInFrom
#  author  : Jeong Han Lee
#  email   : jeonghan.lee@gmail.com
#  version : 0.2.0
#
# Test image: the supervised runner image plus a recceiver, so that an IOC with
# reccaster can be checked against a recceiver in one container. The recceiver
# runs as a second s6 service next to the IOCs. It is not part of the
# 18-image release set.
#
# Pinned inputs: the recsync commit, hashed Python wheels, and the pyCFClient
# archive by sha256. Inputs that are not pinned (the base image tag, the
# python3-venv revision) are recorded in /etc/epics-bake.manifest at build time.
# Build with docker_builder.bash: it passes BASE_IMAGE_DIGEST, the digest of the
# FROM image, which a Dockerfile cannot read by itself; the build stops without it.
ARG IMAGE_VERSION
FROM jeonghanlee/debian13-epics-runner:${IMAGE_VERSION}

ARG IMAGE_VERSION
ARG BASE_IMAGE_DIGEST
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
LABEL epics.base-image-digest=$BASE_IMAGE_DIGEST

# The runner image has the venv module but not ensurepip, so python3-venv is
# installed first. Package versions follow the Debian archive.
# hadolint ignore=DL3008
RUN apt-get update -y && \
    apt-get install -y --no-install-recommends python3-venv && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# The recceiver server runs from a venv (PEP 668). The wheels install with
# hash checking, including setuptools; the two source installs then use that
# setuptools without build isolation, so pip fetches no unpinned build tools.
# The recsync server comes from the pinned commit without its dependency list.
COPY requirements.txt requirements-source.txt /tmp/
RUN test -n "${BASE_IMAGE_DIGEST}" || { echo "error: BASE_IMAGE_DIGEST is empty; build with docker_builder.bash" >&2; exit 1; }; \
    git clone "${RECSYNC_REPO}" /tmp/recsync && \
    git -C /tmp/recsync checkout "${RECSYNC_REF}" && \
    python3 -m venv /opt/recceiver-venv && \
    /opt/recceiver-venv/bin/pip install --no-cache-dir --require-hashes -r /tmp/requirements.txt && \
    /opt/recceiver-venv/bin/pip install --no-cache-dir --no-deps --no-build-isolation -r /tmp/requirements-source.txt && \
    /opt/recceiver-venv/bin/pip install --no-cache-dir --no-deps --no-build-isolation /tmp/recsync/server && \
    /opt/recceiver-venv/bin/pip check && \
    install -d /etc/recceiver && \
    /opt/recceiver-venv/bin/pip list --format=freeze > /etc/recceiver/pip-freeze.txt && \
    printf '%s %s %s %s\n' recsync "${RECSYNC_REPO}" "$(git -C /tmp/recsync rev-parse HEAD)" "$(date -u +%FT%TZ)" >> /etc/epics-bake.manifest && \
    printf '%s %s %s %s\n' base-image "jeonghanlee/debian13-epics-runner:${IMAGE_VERSION}" "${BASE_IMAGE_DIGEST}" "$(date -u +%FT%TZ)" >> /etc/epics-bake.manifest && \
    printf '%s %s %s %s\n' python3-venv debian-archive "$(dpkg-query -W -f='${Version}' python3-venv)" "$(date -u +%FT%TZ)" >> /etc/epics-bake.manifest && \
    printf '%s %s %s %s\n' python3.13-venv debian-archive "$(dpkg-query -W -f='${Version}' python3.13-venv)" "$(date -u +%FT%TZ)" >> /etc/epics-bake.manifest && \
    printf '%s %s %s %s\n' recceiver-venv-python /opt/recceiver-venv "$(/opt/recceiver-venv/bin/python -c 'import sys; print(sys.version.split()[0])')" "$(date -u +%FT%TZ)" >> /etc/epics-bake.manifest && \
    printf '%s %s %s %s\n' recceiver-venv-freeze /etc/recceiver/pip-freeze.txt "sha256:$(sha256sum /etc/recceiver/pip-freeze.txt | cut -d' ' -f1)" "$(date -u +%FT%TZ)" >> /etc/epics-bake.manifest && \
    rm -rf /tmp/recsync /tmp/requirements.txt /tmp/requirements-source.txt

# Entry point: with arguments it runs them; without, it writes the recceiver
# configuration, adds the recceiver to the s6 scan directory, and hands over
# to the s6-svscan entry point of the runner image.
COPY recceiver-entrypoint /usr/local/bin/recceiver-entrypoint
RUN chmod 0755 /usr/local/bin/recceiver-entrypoint
ENTRYPOINT ["/usr/local/bin/recceiver-entrypoint"]
