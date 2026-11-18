FROM antsx/ants:latest
# Choosing the noninteractive mode to avoid all the input during docker image build
ENV DEBIAN_FRONTEND noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    # install useful packages (ca-certificates is required for HTTPS with --no-install-recommends)
    ca-certificates \
    htop \
    vim \
    nano \
    tmux \
    git \
    rsync \
    wget \
    curl \
    # clean apt caches to minimize image size
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
