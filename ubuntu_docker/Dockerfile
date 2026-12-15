FROM ubuntu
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


ARG MINIFORGE_NAME=Miniforge3
ARG MINIFORGE_VERSION=26.9.4-2
ARG TARGETPLATFORM

ENV CONDA_DIR=/opt/conda
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
ENV PATH=${CONDA_DIR}/bin:${PATH}

# 1. Install just enough for conda to work
# 2. Keep $HOME clean (no .wget-hsts file), since HSTS isn't useful in this context
# 3. Install miniforge from GitHub releases
# 4. Apply some cleanup tips from https://jcrist.github.io/conda-docker-tips.html
#    Particularly, we remove pyc and a files. The default install has no js, we can skip that
# 5. Activate base by default when running as any *non-root* user as well
#    Good security practice requires running most workloads as non-root
#    This makes sure any non-root users created also have base activated
#    for their interactive shells.
# 6. Activate base by default when running as root as well
#    The root user is already created, so won't pick up changes to /etc/skel
RUN apt-get update > /dev/null && \
    apt-get install --no-install-recommends --yes \
        wget bzip2 ca-certificates \
        git \
        tini \
        > /dev/null && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* && \
    wget --no-hsts --quiet https://github.com/conda-forge/miniforge/releases/download/${MINIFORGE_VERSION}/${MINIFORGE_NAME}-${MINIFORGE_VERSION}-Linux-$(uname -m).sh -O /tmp/miniforge.sh && \
    /bin/bash /tmp/miniforge.sh -b -p ${CONDA_DIR} && \
    rm /tmp/miniforge.sh && \
    conda clean --tarballs --index-cache --packages --yes && \
    find ${CONDA_DIR} -follow -type f -name '*.a' -delete && \
    find ${CONDA_DIR} -follow -type f -name '*.pyc' -delete && \
    conda clean --force-pkgs-dirs --all --yes  && \
    echo ". ${CONDA_DIR}/etc/profile.d/conda.sh && conda activate base" >> /etc/skel/.bashrc && \
    echo ". ${CONDA_DIR}/etc/profile.d/conda.sh && conda activate base" >> ~/.bashrc

ENTRYPOINT ["tini", "--"]
CMD [ "/bin/bash" ]
