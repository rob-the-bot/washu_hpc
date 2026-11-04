FROM quay.io/condaforge/miniforge3
# Choosing the noninteractive mode to avoid all the input during docker image build
ENV DEBIAN_FRONTEND=noninteractive

RUN apt update
# install compilers and stuff for opencv
RUN apt install -y build-essential cmake libgl1 libglx-mesa0 libxcursor1 libglib2.0-dev
# install useful packages
RUN apt install -y htop vim nano tmux git rsync wget curl

# install package which makes downloading (from collaborators) faster
RUN apt install -y aria2

# install 7z
RUN apt install -y p7zip-full

# install blas and lapack
RUN apt install -y libblas-dev liblapack-dev
