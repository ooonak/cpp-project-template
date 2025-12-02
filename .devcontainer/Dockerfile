# Ubuntu 24.04 LTS (Noble) - Latest stable Ubuntu LTS release
FROM mcr.microsoft.com/devcontainers/base:noble

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Install base development tools
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    cmake \
    ninja-build \
    git \
    curl \
    vim \
    wget \
    gnupg \
    lsb-release \
    software-properties-common \
    ca-certificates \
    gdb \
    valgrind \
    pkg-config \
    libtool \
    autoconf \
    automake \
    python3 \
    python3-pip \
    python3-venv \
    && rm -rf /var/lib/apt/lists/*

# Add the LLVM APT repo and install LLVM/Clang‑21
RUN wget --progress=dot:giga https://apt.llvm.org/llvm.sh && chmod +x llvm.sh && ./llvm.sh 21

# Optionally make clang‑21 the default clang/clang++
RUN update-alternatives --install /usr/bin/clang clang /usr/bin/clang-21 100 \
    && update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-21 100 \
    && rm -rf /var/lib/apt/lists/*

# Switch to user vscode (UID 1000)
USER 1000
ENV WORKDIR=/home/vscode
WORKDIR $WORKDIR

# Consolidated installation of pipx and conan inside a virtual environment
RUN python3 -m venv "$WORKDIR/venv" && \
    "$WORKDIR/venv/bin/pip" install pipx && \
    "$WORKDIR/venv/bin/pipx" install conan && \
    # Add venv/bin to PATH for future layers
    echo "export PATH=\"$WORKDIR/venv/bin:\$PATH\"" >> "$WORKDIR/.bashrc"
