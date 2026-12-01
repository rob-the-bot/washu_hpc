FROM quay.io/condaforge/miniforge3
# Choosing the noninteractive mode to avoid all the input during docker image build
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    # install compilers and stuff for opencv
    build-essential \
    cmake \
    libgl1 \
    libglx-mesa0 \
    libxcursor1 \
    libglib2.0-dev \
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
    # install package which makes downloading (from collaborators) faster
    aria2 \
    # install 7z
    p7zip-full \
    # install ssh stuff
    openssh-server \
    openssh-client \
    # install blas and lapack
    libblas-dev \
    liblapack-dev \
    # install Liberation Sans and Nimbus Sans fonts for Matplotlib SVG/plot rendering
    fontconfig \
    fonts-liberation \
    fonts-urw-base35 \
    # rebuild font cache and clean apt caches to minimize image size
    && fc-cache -fv \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
