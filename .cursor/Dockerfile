# Cloud Agent base image for RubyRoad.
# Ubuntu 24.04 ships Ruby 3.2.3, matching .ruby-version exactly.
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

# Ruby toolchain plus build tools for native gem extensions (puma, nio4r),
# and git/curl for source checkout and spec fetching over http(s).
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ruby-full \
        ruby-dev \
        build-essential \
        git \
        curl \
        ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Match the Bundler pinned in Gemfile.lock (BUNDLED WITH).
RUN gem install bundler -v 2.4.19

# The Cloud Agent runs as the pre-existing "ubuntu" user in this image.
USER ubuntu
