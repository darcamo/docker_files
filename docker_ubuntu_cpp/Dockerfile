# Use the latest Ubuntu base image
FROM ubuntu:latest

# Set non-interactive mode for installations
ENV DEBIAN_FRONTEND=noninteractive

# Update and install required packages
RUN apt update && apt install -y \
    curl \
    ca-certificates \
    gpg \
    wget \
    build-essential \
    gdb \
    ninja-build \
    python3 \                       
    python3-pip \
    doxygen \
    graphviz \
    git                            
    # && apt clean && rm -rf /var/lib/apt/lists/*


# CMake
RUN test -f /usr/share/doc/kitware-archive-keyring/copyright || \
    wget -O - https://apt.kitware.com/keys/kitware-archive-latest.asc 2>/dev/null \
    | gpg --dearmor - | tee /usr/share/keyrings/kitware-archive-keyring.gpg >/dev/null \
    && echo 'deb [signed-by=/usr/share/keyrings/kitware-archive-keyring.gpg] https://apt.kitware.com/ubuntu/ noble main' \
    |  tee /etc/apt/sources.list.d/kitware.list >/dev/null && apt-get update \
    && test -f /usr/share/doc/kitware-archive-keyring/copyright \
    || rm /usr/share/keyrings/kitware-archive-keyring.gpg \
    && apt install kitware-archive-keyring \
    && apt install -y cmake

# Switch to the non-root 'ubuntu' user
USER ubuntu

# Install uv Python package manager
RUN curl -LsSf https://astral.sh/uv/install.sh | sh

# Install and set-up Conan
RUN /home/ubuntu/.local/bin/uv tool install conan \
    && /home/ubuntu/.local/bin/uv tool run conan profile detect
    # && /home/ubuntu/.local/bin/conan profile update settings.compiler.libcxx=libstdc++11 default

# Set the working directory inside the container
WORKDIR /home/ubuntu/workspace

LABEL author="Darlan Cavalcante Moreira <darcamo@gmail.com>"
LABEL description="A simple Ubuntu based image with what you need to develop in C++"
LABEL version="1.0"

# Default command (can be overridden)
CMD ["/bin/bash"]
