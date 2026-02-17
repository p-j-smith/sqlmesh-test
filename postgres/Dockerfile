FROM postgres:18-bookworm

RUN export DEBIAN_FRONTEND=noninteractive && \
    apt-get update && \
    apt-get install --yes --no-install-recommends procps ca-certificates locales tzdata && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
RUN sed -i '/en_GB.UTF-8/s/^# //g' /etc/locale.gen && locale-gen

ENV LANG=en_GB.UTF-8
ENV LC_ALL=en_GB.UTF-8

COPY ./postgres/initdb.d/ /docker-entrypoint-initdb.d/
