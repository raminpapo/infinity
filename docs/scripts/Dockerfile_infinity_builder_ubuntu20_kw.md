# Keywords Index: Dockerfile_infinity_builder_ubuntu20

**Source:** `scripts/Dockerfile_infinity_builder_ubuntu20`
**Total Keywords:** 314

---


## A

### `APT`

```

# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Add`

```

# Add LLVM APT repository and install clang 20
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `abi`

```
        clang-20 clang++-20 clang-format-20 clang-tidy-20 clang-tools-20 \
        libc++-20-dev libc++abi-20-dev \
        lld-20 lldb-20 \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `add`

```
    --mount=type=cache,id=inf_lib,target=/var/lib/apt,sharing=locked \
    wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | apt-key add - \
    ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `address`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `after`

```
    cd /opt/vcpkg && \
    /opt/vcpkg/vcpkg install --clean-after-build

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `alternatives`

```
        lld-20 lldb-20 \
    && update-alternatives --install /usr/bin/clang clang /usr/bin/clang-20 100 \
    && update-alternatives --install /usr/b...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `altinstall`

```
    && cd Python-3.10.18 && ./configure --enable-shared \
    && make -j$(nproc) && make altinstall \
    && ldconfig && cd /root && rm -rf Python-3.1...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `and`

```

# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `apt`

```
# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
    --mount=ty...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `archive`

```
    apt-get update && apt-get install -y ca-certificates \
    && sed -i 's|http://archive.ubuntu.com|https://mirrors.ustc.edu.cn|g' /etc/apt/sources....
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `autoconf`

```
        libssl-dev unzip bzip2 libtool m4 tree \
        autoconf automake pkg-config \
        software-properties-common gnupg2 lsb-release \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `automake`

```
        libssl-dev unzip bzip2 libtool m4 tree \
        autoconf automake pkg-config \
        software-properties-common gnupg2 lsb-release \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## B

### `BEFORE`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `BuildKit`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `bash`

```
ENV DEBIAN_FRONTEND=noninteractive
SHELL ["/bin/bash", "-c"]

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `basic`

```

# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `benchmark`

```
# Install infinity python sdk and other packages for later use by infinity tests
RUN --mount=type=bind,source=python/requirements.txt,target=/root/req...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `bin`

```
ENV DEBIAN_FRONTEND=noninteractive
SHELL ["/bin/bash", "-c"]

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `binary`

```
# Pre-build vcpkg dependencies using manifest mode
# This populates the binary cache at /root/.cache/vcpkg for later use by infinity builds
RUN --moun...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `bind`

```
# Install GCC 15 from source with complete libstdc++ support
RUN --mount=type=bind,source=gcc-15.2.0.tar.gz,target=/root/gcc-15.2.0.tar.gz \
    cd /r...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `binutils`

```
        libpcap-dev libpcre3-dev \
        perl flex bison binutils gdb zip rpm iproute2\
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `bison`

```
        libpcap-dev libpcre3-dev \
        perl flex bison binutils gdb zip rpm iproute2\
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `bootstrap`

```
    && cd /opt/vcpkg \
    && ./bootstrap-vcpkg.sh --disableMetrics

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `bridge`

```
        libbz2-dev libexpat1-dev liblzma-dev tk-dev uuid-dev \
        postgresql graphviz sudo bridge-utils iptables \
        libpcap-dev libpcre3-d...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `build`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `building`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `builds`

```
# Pre-build vcpkg dependencies using manifest mode
# This populates the binary cache at /root/.cache/vcpkg for later use by infinity builds
RUN --moun...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `buildsystems`

```
# Set Python paths for CMake to find the correct Python installation
ENV CMAKE_TOOLCHAIN_FILE=/opt/vcpkg/scripts/buildsystems/vcpkg.cmake  \
    Pytho...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `bz2`

```
        libnss3-dev libreadline-dev libffi-dev libsqlite3-dev \
        libbz2-dev libexpat1-dev liblzma-dev tk-dev uuid-dev \
        postgresql grap...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `bzip2`

```
        git make wget curl vim file gettext \
        libssl-dev unzip bzip2 libtool m4 tree \
        autoconf automake pkg-config \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## C

### `CFLAGS`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `CMAKE_TOOLCHAIN_FILE`

```
# Set Python paths for CMake to find the correct Python installation
ENV CMAKE_TOOLCHAIN_FILE=/opt/vcpkg/scripts/buildsystems/vcpkg.cmake  \
    Pytho...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `CMake`

```

# Set vcpkg toolchain path for CMake
# Set Python paths for CMake to find the correct Python installation
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `CXX`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `CXXFLAGS`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Composition`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Configure`

```

# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Copy`

```
    && mkdir -p /usr/lib64/gcc/x86_64-linux-gnu/15 \
    # Copy static libraries to expected locations
    && cp /usr/lib64/libstdc++.a /usr/lib64/gcc...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Create`

```
    && ldconfig \
    # Create symlinks for dynamic libraries
    && ln -sf /usr/lib64/libstdc++.so.6.0.34 /lib/x86_64-linux-gnu/libstdc++.so.6 \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `cache`

```
# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
    --mount=ty...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `cause`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `certificates`

```
    --mount=type=cache,id=inf_lib,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y ca-certificates \
    && sed -i 's|htt...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `chmod`

```
RUN ln -s /opt/vcpkg/vcpkg_installed/x64-linux/tools/thrift/thrift /usr/local/bin/thrift \
    && chmod 1777 /tmp

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `clang`

```

# Add LLVM APT repository and install clang 20
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `clean`

```
    cd /opt/vcpkg && \
    /opt/vcpkg/vcpkg install --clean-after-build

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `clone`

```
# Setup vcpkg for manifest mode (no global VCPKG_ROOT)
RUN git clone https://github.com/microsoft/vcpkg.git /opt/vcpkg \
    && cd /opt/vcpkg \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `cmake`

```

# Install cmake-4.1.0
RUN --mount=type=bind,source=cmake-4.1.0-linux-x86_64.tar.gz,target=/root/cmake-4.1.0-linux-x86_64.tar.gz \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `com`

```
    apt-get update && apt-get install -y ca-certificates \
    && sed -i 's|http://archive.ubuntu.com|https://mirrors.ustc.edu.cn|g' /etc/apt/sources....
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `common`

```
        autoconf automake pkg-config \
        software-properties-common gnupg2 lsb-release \
        build-essential zlib1g-dev libncurses5-dev libg...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `compiler`

```

# Add thrift compiler to PATH
RUN ln -s /opt/vcpkg/vcpkg_installed/x64-linux/tools/thrift/thrift /usr/local/bin/thrift \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `complete`

```

# Install GCC 15 from source with complete libstdc++ support
RUN --mount=type=bind,source=gcc-15.2.0.tar.gz,target=/root/gcc-15.2.0.tar.gz \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `conf`

```
        libssl-dev unzip bzip2 libtool m4 tree \
        autoconf automake pkg-config \
        software-properties-common gnupg2 lsb-release \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `config`

```
        libssl-dev unzip bzip2 libtool m4 tree \
        autoconf automake pkg-config \
        software-properties-common gnupg2 lsb-release \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `configure`

```
    && cd gcc-releases-gcc-15.2.0 && mkdir build && cd build \
    && ../configure --prefix=/usr \
        --enable-languages=c,c++ \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `correct`

```
    && ln -sf /usr/lib64/libstdc++.so.6.0.34 /usr/lib/x86_64-linux-gnu/libstdc++.so.6 \
    # Verify the symlink points to the correct version
    && ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `cpp`

```
    && update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-15 150 \
    && update-alternatives --install /usr/bin/cpp cpp /usr/bin/cpp-15 150 ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `crash`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `curl`

```
    && apt-get update && apt-get install -y \
        git make wget curl vim file gettext \
        libssl-dev unzip bzip2 libtool m4 tree \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## D

### `DEBIAN_FRONTEND`

```

ENV DEBIAN_FRONTEND=noninteractive
SHELL ["/bin/bash", "-c"]
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Docker`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Dockerfile`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `deb`

```
    wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | apt-key add - \
    && echo "deb http://apt.llvm.org/focal/ llvm-toolchain-focal-20 main" >...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `default`

```
    && echo 'url = "https://pypi.tuna.tsinghua.edu.cn/simple"' >> /etc/uv/uv.toml \
    && echo "default = true" >> /etc/uv/uv.toml \
    && tar xzf /...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `dependencies`

```

# Install GCC 15 build dependencies
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `depends`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `dev`

```
        git make wget curl vim file gettext \
        libssl-dev unzip bzip2 libtool m4 tree \
        autoconf automake pkg-config \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `disable`

```
        --enable-libstdcxx-filesystem-ts \
        --disable-multilib \
        --with-system-zlib \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `docker`

```
# Install Docker
RUN --mount=type=bind,source=docker-28.3.3.tgz,target=/root/docker-28.3.3.tgz \
    cd /root \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `done`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `download_deps_infinity_builder_ubuntu20`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `dynamic`

```
    && ldconfig \
    # Create symlinks for dynamic libraries
    && ln -sf /usr/lib64/libstdc++.so.6.0.34 /lib/x86_64-linux-gnu/libstdc++.so.6 \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## E

### `ENTRYPOINT`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `ENV`

```

ENV DEBIAN_FRONTEND=noninteractive
SHELL ["/bin/bash", "-c"]
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `echo`

```
        perl flex bison binutils gdb zip rpm iproute2\
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib64' >...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `edu`

```
    apt-get update && apt-get install -y ca-certificates \
    && sed -i 's|http://archive.ubuntu.com|https://mirrors.ustc.edu.cn|g' /etc/apt/sources....
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `enable`

```
    && ../configure --prefix=/usr \
        --enable-languages=c,c++ \
        --enable-shared \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `ensure`

```
    && cp /usr/lib64/libstdc++exp.a /usr/lib64/gcc/x86_64-linux-gnu/15/ \
    # Update library paths and ensure new libstdc++ is used
    && echo "/us...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `environment`

```

# Set environment variables for vcpkg and infinity build
ENV CC=clang CXX=clang++
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `essential`

```
        software-properties-common gnupg2 lsb-release \
        build-essential zlib1g-dev libncurses5-dev libgdbm-dev \
        libnss3-dev libreadli...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `etc`

```
    apt-get update && apt-get install -y ca-certificates \
    && sed -i 's|http://archive.ubuntu.com|https://mirrors.ustc.edu.cn|g' /etc/apt/sources....
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `exec`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `exp`

```
        libnss3-dev libreadline-dev libffi-dev libsqlite3-dev \
        libbz2-dev libexpat1-dev liblzma-dev tk-dev uuid-dev \
        postgresql grap...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `expected`

```
    && mkdir -p /usr/lib64/gcc/x86_64-linux-gnu/15 \
    # Copy static libraries to expected locations
    && cp /usr/lib64/libstdc++.a /usr/lib64/gcc...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## F

### `FROM`

```

FROM ubuntu:20.04

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `file`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `filesystem`

```
        --enable-libstdcxx-time \
        --enable-libstdcxx-filesystem-ts \
        --disable-multilib \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `find`

```
# Set vcpkg toolchain path for CMake
# Set Python paths for CMake to find the correct Python installation
ENV CMAKE_TOOLCHAIN_FILE=/opt/vcpkg/scripts/...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `flex`

```
        libpcap-dev libpcre3-dev \
        perl flex bison binutils gdb zip rpm iproute2\
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `focal`

```
    wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | apt-key add - \
    && echo "deb http://apt.llvm.org/focal/ llvm-toolchain-focal-20 main" >...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `for`

```
    && apt-get install -y \
        clang-20 clang++-20 clang-format-20 clang-tidy-20 clang-tools-20 \
        libc++-20-dev libc++abi-20-dev \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `format`

```
    && apt-get install -y \
        clang-20 clang++-20 clang-format-20 clang-tidy-20 clang-tools-20 \
        libc++-20-dev libc++abi-20-dev \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `from`

```

# Install GCC 15 from source with complete libstdc++ support
RUN --mount=type=bind,source=gcc-15.2.0.tar.gz,target=/root/gcc-15.2.0.tar.gz \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `fsanitize`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## G

### `GCC`

```

# Install GCC 15 build dependencies
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `gcc`

```
# Install GCC 15 from source with complete libstdc++ support
RUN --mount=type=bind,source=gcc-15.2.0.tar.gz,target=/root/gcc-15.2.0.tar.gz \
    cd /r...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `gdb`

```
        software-properties-common gnupg2 lsb-release \
        build-essential zlib1g-dev libncurses5-dev libgdbm-dev \
        libnss3-dev libreadli...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `get`

```
# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
    --mount=ty...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `gettext`

```
    && apt-get update && apt-get install -y \
        git make wget curl vim file gettext \
        libssl-dev unzip bzip2 libtool m4 tree \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `git`

```
    && apt-get update && apt-get install -y \
        git make wget curl vim file gettext \
        libssl-dev unzip bzip2 libtool m4 tree \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `github`

```
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# Refers to https://github.c...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `global`

```

# Setup vcpkg for manifest mode (no global VCPKG_ROOT)
RUN git clone https://github.com/microsoft/vcpkg.git /opt/vcpkg \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `gnu`

```
        autoconf automake pkg-config \
        software-properties-common gnupg2 lsb-release \
        build-essential zlib1g-dev libncurses5-dev libg...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `gnupg2`

```
        autoconf automake pkg-config \
        software-properties-common gnupg2 lsb-release \
        build-essential zlib1g-dev libncurses5-dev libg...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `gperftools`

```

# Install gperftools-2.17
RUN --mount=type=bind,source=gperftools-2.17.tar.gz,target=/root/gperftools-2.17.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `gpg`

```
    --mount=type=cache,id=inf_lib,target=/var/lib/apt,sharing=locked \
    wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | apt-key add - \
    ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `graphviz`

```
        libbz2-dev libexpat1-dev liblzma-dev tk-dev uuid-dev \
        postgresql graphviz sudo bridge-utils iptables \
        libpcap-dev libpcre3-d...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## H

### `host`

```

RUN pip3 config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple && pip3 config set global.trusted-host pypi.tuna.tsinghua.edu.cn

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `http`

```
    apt-get update && apt-get install -y ca-certificates \
    && sed -i 's|http://archive.ubuntu.com|https://mirrors.ustc.edu.cn|g' /etc/apt/sources....
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `https`

```
    apt-get update && apt-get install -y ca-certificates \
    && sed -i 's|http://archive.ubuntu.com|https://mirrors.ustc.edu.cn|g' /etc/apt/sources....
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## I

### `Install`

```

# Install GCC 15 build dependencies
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `image`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `include`

```
    Python3_EXECUTABLE=/usr/local/bin/python3.10 \
    Python3_INCLUDE_DIR=/usr/local/include/python3.10 \
    Python3_LIBRARY=/usr/local/lib/libpytho...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `index`

```
    mkdir -p /etc/uv \
    && echo "[[index]]" > /etc/uv/uv.toml \
    && echo 'url = "https://pypi.tuna.tsinghua.edu.cn/simple"' >> /etc/uv/uv.toml \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `inf_apt`

```
# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
    --mount=ty...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `inf_lib`

```
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,id=inf_lib,target=/var/lib/apt,sharing=locked \
    ap...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `infinity`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `initial`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `initialization`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `input`

```
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,source=python/benchmark/requirements.txt,target...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `install`

```

# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `installation`

```
# Set vcpkg toolchain path for CMake
# Set Python paths for CMake to find the correct Python installation
ENV CMAKE_TOOLCHAIN_FILE=/opt/vcpkg/scripts/...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `iproute2`

```
        libpcap-dev libpcre3-dev \
        perl flex bison binutils gdb zip rpm iproute2\
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `iptables`

```
        libbz2-dev libexpat1-dev liblzma-dev tk-dev uuid-dev \
        postgresql graphviz sudo bridge-utils iptables \
        libpcap-dev libpcre3-d...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `issue`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `issues`

```
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# Refers to https://github.c...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## J

### `jemalloc`

```

# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `json`

```
# This populates the binary cache at /root/.cache/vcpkg for later use by infinity builds
RUN --mount=type=bind,source=vcpkg.json,target=/opt/vcpkg/vcp...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## K

### `Known`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `key`

```
    --mount=type=cache,id=inf_lib,target=/var/lib/apt,sharing=locked \
    wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | apt-key add - \
    ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## L

### `LLVM`

```

# Add LLVM APT repository and install clang 20
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `languages`

```
    && ../configure --prefix=/usr \
        --enable-languages=c,c++ \
        --enable-shared \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `later`

```
# Pre-build vcpkg dependencies using manifest mode
# This populates the binary cache at /root/.cache/vcpkg for later use by infinity builds
RUN --moun...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `ldconfig`

```
    && echo "/usr/lib/x86_64-linux-gnu" >> /etc/ld.so.conf.d/gcc-15.conf \
    && ldconfig \
    # Create symlinks for dynamic libraries
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `lib`

```
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,id=inf_lib,target=/var/lib/apt,sharing=locked \
    ap...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `lib64`

```
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib64' >> /etc/ld.so.conf.d/local.conf

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libbz2`

```
        libnss3-dev libreadline-dev libffi-dev libsqlite3-dev \
        libbz2-dev libexpat1-dev liblzma-dev tk-dev uuid-dev \
        postgresql grap...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libc`

```
        clang-20 clang++-20 clang-format-20 clang-tidy-20 clang-tools-20 \
        libc++-20-dev libc++abi-20-dev \
        lld-20 lldb-20 \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libdl`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libexec`

```
    && cp -rf mold-2.40.3-x86_64-linux/lib/* /usr/local/lib \
    && cp -rf mold-2.40.3-x86_64-linux/libexec/* /usr/local/libexec \
    && rm -rf mold...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libexpat1`

```
        libnss3-dev libreadline-dev libffi-dev libsqlite3-dev \
        libbz2-dev libexpat1-dev liblzma-dev tk-dev uuid-dev \
        postgresql grap...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libffi`

```
        build-essential zlib1g-dev libncurses5-dev libgdbm-dev \
        libnss3-dev libreadline-dev libffi-dev libsqlite3-dev \
        libbz2-dev li...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libgdbm`

```
        software-properties-common gnupg2 lsb-release \
        build-essential zlib1g-dev libncurses5-dev libgdbm-dev \
        libnss3-dev libreadli...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libgmp`

```
    --mount=type=cache,id=inf_lib,target=/var/lib/apt,sharing=locked \
    apt install -y libgmp-dev libmpfr-dev libmpc-dev libisl-dev

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libisl`

```
    --mount=type=cache,id=inf_lib,target=/var/lib/apt,sharing=locked \
    apt install -y libgmp-dev libmpfr-dev libmpc-dev libisl-dev

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `liblzma`

```
        libnss3-dev libreadline-dev libffi-dev libsqlite3-dev \
        libbz2-dev libexpat1-dev liblzma-dev tk-dev uuid-dev \
        postgresql grap...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libmpc`

```
    --mount=type=cache,id=inf_lib,target=/var/lib/apt,sharing=locked \
    apt install -y libgmp-dev libmpfr-dev libmpc-dev libisl-dev

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libmpfr`

```
    --mount=type=cache,id=inf_lib,target=/var/lib/apt,sharing=locked \
    apt install -y libgmp-dev libmpfr-dev libmpc-dev libisl-dev

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libncurses5`

```
        software-properties-common gnupg2 lsb-release \
        build-essential zlib1g-dev libncurses5-dev libgdbm-dev \
        libnss3-dev libreadli...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libnss3`

```
        build-essential zlib1g-dev libncurses5-dev libgdbm-dev \
        libnss3-dev libreadline-dev libffi-dev libsqlite3-dev \
        libbz2-dev li...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libpcap`

```
        postgresql graphviz sudo bridge-utils iptables \
        libpcap-dev libpcre3-dev \
        perl flex bison binutils gdb zip rpm iproute2\
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libpcre3`

```
        postgresql graphviz sudo bridge-utils iptables \
        libpcap-dev libpcre3-dev \
        perl flex bison binutils gdb zip rpm iproute2\
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libpython3`

```
    Python3_INCLUDE_DIR=/usr/local/include/python3.10 \
    Python3_LIBRARY=/usr/local/lib/libpython3.10.so

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libraries`

```
    && mkdir -p /usr/lib64/gcc/x86_64-linux-gnu/15 \
    # Copy static libraries to expected locations
    && cp /usr/lib64/libstdc++.a /usr/lib64/gcc...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `library`

```

# Configure GCC 15 library paths and symlinks for infinity build system
RUN mkdir -p /usr/lib64/gcc/15 \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libreadline`

```
        build-essential zlib1g-dev libncurses5-dev libgdbm-dev \
        libnss3-dev libreadline-dev libffi-dev libsqlite3-dev \
        libbz2-dev li...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libsqlite3`

```
        build-essential zlib1g-dev libncurses5-dev libgdbm-dev \
        libnss3-dev libreadline-dev libffi-dev libsqlite3-dev \
        libbz2-dev li...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libssl`

```
        git make wget curl vim file gettext \
        libssl-dev unzip bzip2 libtool m4 tree \
        autoconf automake pkg-config \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libstdc`

```

# Install GCC 15 from source with complete libstdc++ support
RUN --mount=type=bind,source=gcc-15.2.0.tar.gz,target=/root/gcc-15.2.0.tar.gz \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libstdcxx`

```
        --enable-static \
        --enable-libstdcxx \
        --enable-libstdcxx-time \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libtool`

```
        git make wget curl vim file gettext \
        libssl-dev unzip bzip2 libtool m4 tree \
        autoconf automake pkg-config \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `libunwind`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `linked`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `linux`

```
RUN mkdir -p /usr/lib64/gcc/15 \
    && mkdir -p /usr/lib64/gcc/x86_64-linux-gnu/15 \
    # Copy static libraries to expected locations
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `list`

```
    apt-get update && apt-get install -y ca-certificates \
    && sed -i 's|http://archive.ubuntu.com|https://mirrors.ustc.edu.cn|g' /etc/apt/sources....
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `lld`

```
        libc++-20-dev libc++abi-20-dev \
        lld-20 lldb-20 \
    && update-alternatives --install /usr/bin/clang clang /usr/bin/clang-20 100 \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `lldb`

```
        libc++-20-dev libc++abi-20-dev \
        lld-20 lldb-20 \
    && update-alternatives --install /usr/bin/clang clang /usr/bin/clang-20 100 \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `llvm`

```
    --mount=type=cache,id=inf_lib,target=/var/lib/apt,sharing=locked \
    wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | apt-key add - \
    ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `local`

```
        perl flex bison binutils gdb zip rpm iproute2\
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib64' >...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `locations`

```
    && mkdir -p /usr/lib64/gcc/x86_64-linux-gnu/15 \
    # Copy static libraries to expected locations
    && cp /usr/lib64/libstdc++.a /usr/lib64/gcc...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `locked`

```
# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
    --mount=ty...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `lsb`

```
        autoconf automake pkg-config \
        software-properties-common gnupg2 lsb-release \
        build-essential zlib1g-dev libncurses5-dev libg...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## M

### `main`

```
    wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | apt-key add - \
    && echo "deb http://apt.llvm.org/focal/ llvm-toolchain-focal-20 main" >...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `make`

```
    && apt-get update && apt-get install -y \
        git make wget curl vim file gettext \
        libssl-dev unzip bzip2 libtool m4 tree \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `mallctl`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `manifest`

```

# Setup vcpkg for manifest mode (no global VCPKG_ROOT)
RUN git clone https://github.com/microsoft/vcpkg.git /opt/vcpkg \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `microsoft`

```
# Setup vcpkg for manifest mode (no global VCPKG_ROOT)
RUN git clone https://github.com/microsoft/vcpkg.git /opt/vcpkg \
    && cd /opt/vcpkg \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `mirrors`

```

# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `mkdir`

```
    cd /root && tar xf gcc-15.2.0.tar.gz \
    && cd gcc-releases-gcc-15.2.0 && mkdir build && cd build \
    && ../configure --prefix=/usr \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `mode`

```

# Setup vcpkg for manifest mode (no global VCPKG_ROOT)
RUN git clone https://github.com/microsoft/vcpkg.git /opt/vcpkg \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `mold`

```

# Install mold-2.40.3
RUN --mount=type=bind,source=mold-2.40.3-x86_64-linux.tar.gz,target=/root/mold-2.40.3-x86_64-linux.tar.gz \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `mount`

```
# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
    --mount=ty...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `multilib`

```
        --enable-libstdcxx-filesystem-ts \
        --disable-multilib \
        --with-system-zlib \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `musl`

```
# Install sqllogictest
RUN --mount=type=bind,source=sqllogictest-bin-v0.28.3-x86_64-unknown-linux-musl.tar.gz,target=/root/sqllogictest-bin-v0.28.3-x8...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `must`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## N

### `NOTICE`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `new`

```
    && cp /usr/lib64/libstdc++exp.a /usr/lib64/gcc/x86_64-linux-gnu/15/ \
    # Update library paths and ensure new libstdc++ is used
    && echo "/us...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `ninja`

```

# Install ninja-1.13.1
RUN --mount=type=bind,source=ninja-linux.zip,target=/root/ninja-linux.zip \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `noninteractive`

```

ENV DEBIAN_FRONTEND=noninteractive
SHELL ["/bin/bash", "-c"]
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `nproc`

```
        --program-suffix=-15 \
    && make -j$(nproc) \
    && make install \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## O

### `opt`

```
# Setup vcpkg for manifest mode (no global VCPKG_ROOT)
RUN git clone https://github.com/microsoft/vcpkg.git /opt/vcpkg \
    && cd /opt/vcpkg \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `org`

```
    --mount=type=cache,id=inf_lib,target=/var/lib/apt,sharing=locked \
    wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | apt-key add - \
    ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `other`

```

# Install infinity python sdk and other packages for later use by infinity tests
RUN --mount=type=bind,source=python/requirements.txt,target=/root/re...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## P

### `PATH`

```

# Add thrift compiler to PATH
RUN ln -s /opt/vcpkg/vcpkg_installed/x64-linux/tools/thrift/thrift /usr/local/bin/thrift \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Pre`

```

# Pre-build vcpkg dependencies using manifest mode
# This populates the binary cache at /root/.cache/vcpkg for later use by infinity builds
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Python`

```

# Install Python 3.10 from source
RUN --mount=type=bind,source=Python-3.10.18.tar.xz,target=/root/Python-3.10.18.tar.xz \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Python3_EXECUTABLE`

```
ENV CMAKE_TOOLCHAIN_FILE=/opt/vcpkg/scripts/buildsystems/vcpkg.cmake  \
    Python3_EXECUTABLE=/usr/local/bin/python3.10 \
    Python3_INCLUDE_DIR=/us...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Python3_INCLUDE_DIR`

```
    Python3_EXECUTABLE=/usr/local/bin/python3.10 \
    Python3_INCLUDE_DIR=/usr/local/include/python3.10 \
    Python3_LIBRARY=/usr/local/lib/libpytho...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Python3_LIBRARY`

```
    Python3_INCLUDE_DIR=/usr/local/include/python3.10 \
    Python3_LIBRARY=/usr/local/lib/libpython3.10.so

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `packages`

```

# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `path`

```

# Configure GCC 15 library paths and symlinks for infinity build system
RUN mkdir -p /usr/lib64/gcc/15 \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `paths`

```

# Configure GCC 15 library paths and symlinks for infinity build system
RUN mkdir -p /usr/lib64/gcc/15 \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `perl`

```
        libpcap-dev libpcre3-dev \
        perl flex bison binutils gdb zip rpm iproute2\
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `pip3`

```
    && update-alternatives --install /usr/bin/python3 python3 /usr/local/bin/python3.10 50 \
    && update-alternatives --install /usr/bin/pip3 pip3 /...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `pkg`

```
        libssl-dev unzip bzip2 libtool m4 tree \
        autoconf automake pkg-config \
        software-properties-common gnupg2 lsb-release \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `points`

```
    && ln -sf /usr/lib64/libstdc++.so.6.0.34 /usr/lib/x86_64-linux-gnu/libstdc++.so.6 \
    # Verify the symlink points to the correct version
    && ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `populates`

```
# Pre-build vcpkg dependencies using manifest mode
# This populates the binary cache at /root/.cache/vcpkg for later use by infinity builds
RUN --moun...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `postgresql`

```
        libbz2-dev libexpat1-dev liblzma-dev tk-dev uuid-dev \
        postgresql graphviz sudo bridge-utils iptables \
        libpcap-dev libpcre3-d...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `prefix`

```
    && cd gcc-releases-gcc-15.2.0 && mkdir build && cd build \
    && ../configure --prefix=/usr \
        --enable-languages=c,c++ \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `prof`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `program`

```
        --with-system-zlib \
        --program-suffix=-15 \
    && make -j$(nproc) \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `properties`

```
        autoconf automake pkg-config \
        software-properties-common gnupg2 lsb-release \
        build-essential zlib1g-dev libncurses5-dev libg...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `pypi`

```
    && echo "[[index]]" > /etc/uv/uv.toml \
    && echo 'url = "https://pypi.tuna.tsinghua.edu.cn/simple"' >> /etc/uv/uv.toml \
    && echo "default =...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `python`

```
    && ldconfig && cd /root && rm -rf Python-3.10.18 \
    && update-alternatives --install /usr/bin/python3 python3 /usr/local/bin/python3.10 50 \
  ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `python3`

```
    && ldconfig && cd /root && rm -rf Python-3.10.18 \
    && update-alternatives --install /usr/bin/python3 python3 /usr/local/bin/python3.10 50 \
  ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## R

### `RUN`

```
# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
    --mount=ty...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Refers`

```
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# Refers to https://github.c...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `release`

```
        autoconf automake pkg-config \
        software-properties-common gnupg2 lsb-release \
        build-essential zlib1g-dev libncurses5-dev libg...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `releases`

```
    cd /root && tar xf gcc-15.2.0.tar.gz \
    && cd gcc-releases-gcc-15.2.0 && mkdir build && cd build \
    && ../configure --prefix=/usr \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `repository`

```

# Add LLVM APT repository and install clang 20
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `requirements`

```
# Install infinity python sdk and other packages for later use by infinity tests
RUN --mount=type=bind,source=python/requirements.txt,target=/root/req...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `requirements_1`

```
# Install infinity python sdk and other packages for later use by infinity tests
RUN --mount=type=bind,source=python/requirements.txt,target=/root/req...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `requirements_2`

```
# Install infinity python sdk and other packages for later use by infinity tests
RUN --mount=type=bind,source=python/requirements.txt,target=/root/req...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `requirements_3`

```
# Install infinity python sdk and other packages for later use by infinity tests
RUN --mount=type=bind,source=python/requirements.txt,target=/root/req...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `requirements_4`

```
# Install infinity python sdk and other packages for later use by infinity tests
RUN --mount=type=bind,source=python/requirements.txt,target=/root/req...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `restart_test`

```
# Install infinity python sdk and other packages for later use by infinity tests
RUN --mount=type=bind,source=python/requirements.txt,target=/root/req...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `root`

```
# Install GCC 15 from source with complete libstdc++ support
RUN --mount=type=bind,source=gcc-15.2.0.tar.gz,target=/root/gcc-15.2.0.tar.gz \
    cd /r...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `rpm`

```
        libpcap-dev libpcre3-dev \
        perl flex bison binutils gdb zip rpm iproute2\
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `run`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## S

### `SHELL`

```
ENV DEBIAN_FRONTEND=noninteractive
SHELL ["/bin/bash", "-c"]

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Set`

```

# Set environment variables for vcpkg and infinity build
ENV CC=clang CXX=clang++
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Setup`

```

# Setup vcpkg for manifest mode (no global VCPKG_ROOT)
RUN git clone https://github.com/microsoft/vcpkg.git /opt/vcpkg \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `script`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `scripts`

```
# Set Python paths for CMake to find the correct Python installation
ENV CMAKE_TOOLCHAIN_FILE=/opt/vcpkg/scripts/buildsystems/vcpkg.cmake  \
    Pytho...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `sdk`

```

# Install infinity python sdk and other packages for later use by infinity tests
RUN --mount=type=bind,source=python/requirements.txt,target=/root/re...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `security`

```
    && sed -i 's|http://archive.ubuntu.com|https://mirrors.ustc.edu.cn|g' /etc/apt/sources.list \
    && sed -i 's|http://security.ubuntu.com|https://...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `sed`

```
    apt-get update && apt-get install -y ca-certificates \
    && sed -i 's|http://archive.ubuntu.com|https://mirrors.ustc.edu.cn|g' /etc/apt/sources....
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `set`

```

RUN pip3 config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple && pip3 config set global.trusted-host pypi.tuna.tsinghua.edu.cn

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `share`

```
        --enable-languages=c,c++ \
        --enable-shared \
        --enable-static \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `shared`

```
        --enable-languages=c,c++ \
        --enable-shared \
        --enable-static \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `sharing`

```
# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
    --mount=ty...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `simple`

```
    && echo "[[index]]" > /etc/uv/uv.toml \
    && echo 'url = "https://pypi.tuna.tsinghua.edu.cn/simple"' >> /etc/uv/uv.toml \
    && echo "default =...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `sleep`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `snapshot`

```
    --mount=type=cache,id=inf_lib,target=/var/lib/apt,sharing=locked \
    wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | apt-key add - \
    ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `software`

```
        autoconf automake pkg-config \
        software-properties-common gnupg2 lsb-release \
        build-essential zlib1g-dev libncurses5-dev libg...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `source`

```
    apt-get update && apt-get install -y ca-certificates \
    && sed -i 's|http://archive.ubuntu.com|https://mirrors.ustc.edu.cn|g' /etc/apt/sources....
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `sources`

```
    apt-get update && apt-get install -y ca-certificates \
    && sed -i 's|http://archive.ubuntu.com|https://mirrors.ustc.edu.cn|g' /etc/apt/sources....
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `sqllogictest`

```

# Install sqllogictest
RUN --mount=type=bind,source=sqllogictest-bin-v0.28.3-x86_64-unknown-linux-musl.tar.gz,target=/root/sqllogictest-bin-v0.28.3-x...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `src`

```
    && echo "deb http://apt.llvm.org/focal/ llvm-toolchain-focal-20 main" >> /etc/apt/sources.list.d/llvm.list \
    && echo "deb-src http://apt.llvm....
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `static`

```
        --enable-shared \
        --enable-static \
        --enable-libstdcxx \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `staticly`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `sudo`

```
        libbz2-dev libexpat1-dev liblzma-dev tk-dev uuid-dev \
        postgresql graphviz sudo bridge-utils iptables \
        libpcap-dev libpcre3-d...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `suffix`

```
        --with-system-zlib \
        --program-suffix=-15 \
    && make -j$(nproc) \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `support`

```

# Install GCC 15 from source with complete libstdc++ support
RUN --mount=type=bind,source=gcc-15.2.0.tar.gz,target=/root/gcc-15.2.0.tar.gz \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `symlink`

```

# Configure GCC 15 library paths and symlinks for infinity build system
RUN mkdir -p /usr/lib64/gcc/15 \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `symlinks`

```

# Configure GCC 15 library paths and symlinks for infinity build system
RUN mkdir -p /usr/lib64/gcc/15 \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `system`

```
        --enable-libstdcxx-time \
        --enable-libstdcxx-filesystem-ts \
        --disable-multilib \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## T

### `This`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `tar`

```
# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
    --mount=ty...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `target`

```
# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
    --mount=ty...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `test_cluster`

```
# Install infinity python sdk and other packages for later use by infinity tests
RUN --mount=type=bind,source=python/requirements.txt,target=/root/req...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `tests`

```

# Install infinity python sdk and other packages for later use by infinity tests
RUN --mount=type=bind,source=python/requirements.txt,target=/root/re...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `tgz`

```
# Install Docker
RUN --mount=type=bind,source=docker-28.3.3.tgz,target=/root/docker-28.3.3.tgz \
    cd /root \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `the`

```
    && ln -sf /usr/lib64/libstdc++.so.6.0.34 /usr/lib/x86_64-linux-gnu/libstdc++.so.6 \
    # Verify the symlink points to the correct version
    && ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `this`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `thrift`

```

# Add thrift compiler to PATH
RUN ln -s /opt/vcpkg/vcpkg_installed/x64-linux/tools/thrift/thrift /usr/local/bin/thrift \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `tidy`

```
    && apt-get install -y \
        clang-20 clang++-20 clang-format-20 clang-tidy-20 clang-tools-20 \
        libc++-20-dev libc++abi-20-dev \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `time`

```
        --enable-libstdcxx \
        --enable-libstdcxx-time \
        --enable-libstdcxx-filesystem-ts \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `tls`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `tmp`

```
RUN --mount=type=bind,source=sqllogictest-bin-v0.28.3-x86_64-unknown-linux-musl.tar.gz,target=/root/sqllogictest-bin-v0.28.3-x86_64-unknown-linux-musl...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `toml`

```
    mkdir -p /etc/uv \
    && echo "[[index]]" > /etc/uv/uv.toml \
    && echo 'url = "https://pypi.tuna.tsinghua.edu.cn/simple"' >> /etc/uv/uv.toml \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `toolchain`

```
    wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | apt-key add - \
    && echo "deb http://apt.llvm.org/focal/ llvm-toolchain-focal-20 main" >...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `tools`

```
    && apt-get install -y \
        clang-20 clang++-20 clang-format-20 clang-tidy-20 clang-tools-20 \
        libc++-20-dev libc++abi-20-dev \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `tree`

```
        git make wget curl vim file gettext \
        libssl-dev unzip bzip2 libtool m4 tree \
        autoconf automake pkg-config \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `true`

```
    && echo 'url = "https://pypi.tuna.tsinghua.edu.cn/simple"' >> /etc/uv/uv.toml \
    && echo "default = true" >> /etc/uv/uv.toml \
    && tar xzf /...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `trusted`

```

RUN pip3 config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple && pip3 config set global.trusted-host pypi.tuna.tsinghua.edu.cn

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `tsinghua`

```
    && echo "[[index]]" > /etc/uv/uv.toml \
    && echo 'url = "https://pypi.tuna.tsinghua.edu.cn/simple"' >> /etc/uv/uv.toml \
    && echo "default =...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `tuna`

```
    && echo "[[index]]" > /etc/uv/uv.toml \
    && echo 'url = "https://pypi.tuna.tsinghua.edu.cn/simple"' >> /etc/uv/uv.toml \
    && echo "default =...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `txt`

```
# Install infinity python sdk and other packages for later use by infinity tests
RUN --mount=type=bind,source=python/requirements.txt,target=/root/req...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `type`

```
# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
    --mount=ty...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## U

### `USTC`

```

# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Update`

```
    && cp /usr/lib64/libstdc++exp.a /usr/lib64/gcc/x86_64-linux-gnu/15/ \
    # Update library paths and ensure new libstdc++ is used
    && echo "/us...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `ubuntu`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `unknown`

```
# Install sqllogictest
RUN --mount=type=bind,source=sqllogictest-bin-v0.28.3-x86_64-unknown-linux-musl.tar.gz,target=/root/sqllogictest-bin-v0.28.3-x8...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `unzip`

```
        git make wget curl vim file gettext \
        libssl-dev unzip bzip2 libtool m4 tree \
        autoconf automake pkg-config \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `update`

```
    --mount=type=cache,id=inf_lib,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y ca-certificates \
    && sed -i 's|htt...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `url`

```
    && apt-get update && apt-get install -y \
        git make wget curl vim file gettext \
        libssl-dev unzip bzip2 libtool m4 tree \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `use`

```

# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `used`

```
    && cp /usr/lib64/libstdc++exp.a /usr/lib64/gcc/x86_64-linux-gnu/15/ \
    # Update library paths and ensure new libstdc++ is used
    && echo "/us...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `using`

```

# Pre-build vcpkg dependencies using manifest mode
# This populates the binary cache at /root/.cache/vcpkg for later use by infinity builds
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `usr`

```
        perl flex bison binutils gdb zip rpm iproute2\
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib64' >...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `ustc`

```
    apt-get update && apt-get install -y ca-certificates \
    && sed -i 's|http://archive.ubuntu.com|https://mirrors.ustc.edu.cn|g' /etc/apt/sources....
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `utils`

```
        libbz2-dev libexpat1-dev liblzma-dev tk-dev uuid-dev \
        postgresql graphviz sudo bridge-utils iptables \
        libpcap-dev libpcre3-d...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `uuid`

```
        libnss3-dev libreadline-dev libffi-dev libsqlite3-dev \
        libbz2-dev libexpat1-dev liblzma-dev tk-dev uuid-dev \
        postgresql grap...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## V

### `VCPKG_ROOT`

```

# Setup vcpkg for manifest mode (no global VCPKG_ROOT)
RUN git clone https://github.com/microsoft/vcpkg.git /opt/vcpkg \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `Verify`

```
    && ln -sf /usr/lib64/libstdc++.so.6.0.34 /usr/lib/x86_64-linux-gnu/libstdc++.so.6 \
    # Verify the symlink points to the correct version
    && ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `var`

```
# Configure APT to use USTC mirrors and install basic packages
RUN --mount=type=cache,id=inf_apt,target=/var/cache/apt,sharing=locked \
    --mount=ty...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `variables`

```

# Set environment variables for vcpkg and infinity build
ENV CC=clang CXX=clang++
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `vcpkg`

```

# Set environment variables for vcpkg and infinity build
ENV CC=clang CXX=clang++
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `vcpkg_installed`

```
# Add thrift compiler to PATH
RUN ln -s /opt/vcpkg/vcpkg_installed/x64-linux/tools/thrift/thrift /usr/local/bin/thrift \
    && chmod 1777 /tmp
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `version`

```
    && ln -sf /usr/lib64/libstdc++.so.6.0.34 /usr/lib/x86_64-linux-gnu/libstdc++.so.6 \
    # Verify the symlink points to the correct version
    && ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `vim`

```
    && apt-get update && apt-get install -y \
        git make wget curl vim file gettext \
        libssl-dev unzip bzip2 libtool m4 tree \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## W

### `wget`

```
    && apt-get update && apt-get install -y \
        git make wget curl vim file gettext \
        libssl-dev unzip bzip2 libtool m4 tree \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `while`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `with`

```

# Install GCC 15 from source with complete libstdc++ support
RUN --mount=type=bind,source=gcc-15.2.0.tar.gz,target=/root/gcc-15.2.0.tar.gz \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## X

### `x64`

```
# Add thrift compiler to PATH
RUN ln -s /opt/vcpkg/vcpkg_installed/x64-linux/tools/thrift/thrift /usr/local/bin/thrift \
    && chmod 1777 /tmp
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `x86_64`

```
RUN mkdir -p /usr/lib64/gcc/15 \
    && mkdir -p /usr/lib64/gcc/x86_64-linux-gnu/15 \
    # Copy static libraries to expected locations
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `xjf`

```
RUN --mount=type=bind,source=jemalloc-5.3.0.tar.bz2,target=/root/jemalloc-5.3.0.tar.bz2  \
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `xzf`

```
RUN --mount=type=bind,source=gperftools-2.17.tar.gz,target=/root/gperftools-2.17.tar.gz  \
    cd /root && tar xzf gperftools-2.17.tar.gz \
    && cd ...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## Y

### `You`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You must run download_deps_infinity_builder_ubuntu20.sh script BEFORE building this image

```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


## Z

### `zip`

```
        git make wget curl vim file gettext \
        libssl-dev unzip bzip2 libtool m4 tree \
        autoconf automake pkg-config \
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `zlib`

```
        software-properties-common gnupg2 lsb-release \
        build-essential zlib1g-dev libncurses5-dev libgdbm-dev \
        libnss3-dev libreadli...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `zlib1g`

```
        software-properties-common gnupg2 lsb-release \
        build-essential zlib1g-dev libncurses5-dev libgdbm-dev \
        libnss3-dev libreadli...
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)

### `zxf`

```
    cd /root \
    && tar zxf docker-28.3.3.tgz \
    && cp docker/* /usr/bin
```

[↑ Back to docs](Dockerfile_infinity_builder_ubuntu20_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
