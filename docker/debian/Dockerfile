# Debian, on glibc, with the lowest PHP the package requires, pcntl for the test of a signal in
# `stream_select()`, sockets for the test of a reset before the accept, and the Go of the reference
# of GoNetHttpTest. A Dockerfile, so Dependabot updates the digests.
FROM composer:2.11.3@sha256:7300b1d7254fa3d1db0d6b30f006f7898fc768f28db6720607cb66e59566032f AS composer

FROM golang:1.27.4@sha256:6c84d962396dfb090cedb41e7ec9e9f979888641bb159a317a2bcb11c4f99bd5 AS go

FROM php:8.4.28-cli@sha256:150f2510d8d74a01a9dffa2fcaf1ec59050b9b8d6cf5c29ffa32b668f4fa0f01

COPY --from=composer /usr/bin/composer /usr/local/bin/composer
COPY --from=go /usr/local/go /usr/local/go
ENV PATH=/usr/local/go/bin:$PATH

RUN apt-get -qq update \
    && apt-get -qq install -y --no-install-recommends unzip > /dev/null \
    && rm -rf /var/lib/apt/lists/* \
    && docker-php-ext-install pcntl sockets > /dev/null
