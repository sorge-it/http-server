# VHS records the terminal; PHP with SQLite runs the demo app inside it, and the Chromium of the VHS
# image loads the page.
FROM ghcr.io/charmbracelet/vhs:v2.0.1@sha256:fa3ee7d3a83ff04336b62cb9071ba81ad6a8ef3f55942d15b3d3cc40252b961c

RUN apt-get update \
 && apt-get install -y --no-install-recommends php-cli php-sqlite3 git unzip \
 && rm -rf /var/lib/apt/lists/*

COPY --from=composer:2.10.3@sha256:2cf275428757e5435a667bfc0d038b14520ca02be2b1b70d44a05c8c19e2de48 /usr/bin/composer /usr/local/bin/composer

ENTRYPOINT []
