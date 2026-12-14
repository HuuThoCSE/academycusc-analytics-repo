ARG BASE_IMAGE=openedx-dev:22.0.4

FROM ${BASE_IMAGE}

LABEL org.opencontainers.image.title="Open edX Development with Aspects"
LABEL org.opencontainers.image.version="22.0.4-aspects-9.1.0"

USER root

COPY requirements.txt /tmp/aspects-requirements.txt

RUN /openedx/venv/bin/python -m pip install \
        --no-cache-dir \
        --no-deps \
        -r /tmp/aspects-requirements.txt \
    && /openedx/venv/bin/python -m pip check \
    && rm /tmp/aspects-requirements.txt

USER app

WORKDIR /openedx/edx-platform
