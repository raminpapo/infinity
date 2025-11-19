# Keywords Index: Dockerfile_infinity_builder_rocky8

**Source:** `scripts/Dockerfile_infinity_builder_rocky8`
**Total Keywords:** 281

---


## A

### `Add`

```
# Install clang-20.1.8
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `activate`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `additional`

```

# Install Perl dependencies for OpenSSL and enable PowerTools for additional packages
# Install pcre, libpcap and etc. for vectorscan.
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `address`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `aliyun`

```

RUN /usr/bin/pip3.11 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/bin/pip3.11 config set global.trusted-host mirrors.al...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `all`

```
    && cp /tmp/rocky8-china-mirrors.repo /etc/yum.repos.d/Rocky-China.repo \
    && dnf -y update && dnf -y install epel-release \
    && rm -f /etc/y...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `and`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `auditwheel`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `autoconf`

```
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz \
        autoconf automake \
    && dnf clean all \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `autogen`

```
    cd /root && tar xf flex-2.6.4.tar.gz \
    && cd flex-2.6.4 && ./autogen.sh && ./configure \
    && make -j && make install \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `automake`

```
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz \
        autoconf automake \
    && dnf clean all \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## B

### `BuildKit`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `bash`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `bd19b1ab7c0bcdba2772061bc38f6bca5cbba977`

```
# Install colm
RUN --mount=type=bind,source=colm-bd19b1ab7c0bcdba2772061bc38f6bca5cbba977.zip,target=/root/colm-bd19b1ab7c0bcdba2772061bc38f6bca5cbba9...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `benchmark`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `bin`

```
# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
    --mo...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `bind`

```
# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
    --mo...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `bison`

```

# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `boost`

```

# Install boost-1.86.0
RUN --mount=type=bind,source=boost-1.86.0-cmake.tar.xz,target=/root/boost-1.86.0-cmake.tar.xz \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `bridge`

```

RUN dnf install -y sudo bridge-utils iptables && dnf clean all

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `brotli`

```

# Install brotli-1.1.0
RUN --mount=type=bind,source=v1.1.0.tar.gz,target=/root/v1.1.0.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `build`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `bz2`

```
# Refers to https://github.com/jemalloc/jemalloc/issues/2454
RUN --mount=type=bind,source=jemalloc-5.3.0.tar.bz2,target=/root/jemalloc-5.3.0.tar.bz2  ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `bzip2`

```
        python3.11 python3.11-devel python3.11-pip gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz \
 ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## C

### `CFLAGS`

```
    cd /root && tar xf lz4-1.10.0.tar.gz \
    && cd lz4-1.10.0 && CFLAGS="-fPIC" make -j install \
    && ldconfig && cd /root && rm -rf lz4-1.10.0
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `CMake`

```

# Set Python paths for CMake to find the correct Python installation
ENV Python3_EXECUTABLE=/usr/bin/python3.11
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `CXX`

```
        -DLLVM_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi;libunwind" \
        -DLIBCXXABI_USE_LLVM_UNWINDER=ON \
        -DLIBCXX_ENABLE_INCOMPLET...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `CXXFLAGS`

```
    cd /root && tar xf zstd-1.5.7.tar.gz \
    && cd zstd-1.5.7 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" make -j lib-mt && make install \
    && ldconfig &&...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `China`

```
    rm -f /etc/yum.repos.d/* \
    && cp /tmp/rocky8-china-mirrors.repo /etc/yum.repos.d/Rocky-China.repo \
    && dnf -y update && dnf -y install epe...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Chinese`

```

# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Cmd`

```
RUN dnf config-manager --set-enabled powertools \
    && dnf -y install perl-core perl-IPC-Cmd expat libpcap-devel pcre-devel sqlite-devel \
    && dn...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Composition`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Configure`

```

# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Create`

```

# Create symlinks to make Python 3.11 the default python/python3 while keeping system python3.6
RUN ln -sf /usr/bin/python3.11 /usr/local/bin/python ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `can`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `cause`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `centos`

```
# Install Docker
# https://docs.docker.com/engine/install/centos/#install-using-the-convenience-script
# RUN --mount=type=bind,source=get-docker.sh,ta...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `china`

```
# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
    --mo...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `clang`

```

# Install clang-20.1.8
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `clean`

```
        autoconf automake \
    && dnf clean all \
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `cmake`

```

# Install cmake-3.31.7
RUN --mount=type=bind,source=cmake-3.31.7-linux-x86_64.tar.gz,target=/root/cmake-3.31.7-linux-x86_64.tar.gz \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `colm`

```

# Install colm
RUN --mount=type=bind,source=colm-bd19b1ab7c0bcdba2772061bc38f6bca5cbba977.zip,target=/root/colm-bd19b1ab7c0bcdba2772061bc38f6bca5cbba...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `com`

```
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-proje...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `compiler`

```
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi;libunwind" \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `conf`

```
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz \
        autoconf automake \
    && dnf clean all \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `config`

```
    && ninja install/strip \
    && ldconfig && cd /root && rm -rf llvm-project-20.1.8.src

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `configure`

```
    cd /root && tar xf bison-3.8.2.tar.xz && cd bison-3.8.2 \
    && ./configure && make -j && make install \
    && ldconfig && cd /root && rm -rf bi...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `convenience`

```
# Install Docker
# https://docs.docker.com/engine/install/centos/#install-using-the-convenience-script
# RUN --mount=type=bind,source=get-docker.sh,ta...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `core`

```
RUN dnf config-manager --set-enabled powertools \
    && dnf -y install perl-core perl-IPC-Cmd expat libpcap-devel pcre-devel sqlite-devel \
    && dn...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `correct`

```

# Set Python paths for CMake to find the correct Python installation
ENV Python3_EXECUTABLE=/usr/bin/python3.11
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `cpp`

```
    && cd thrift-0.22.0/build && cmake -G Ninja .. && ninja thrift-compiler \
    && cp compiler/cpp/bin/thrift /usr/local/bin/thrift \
    && cd /roo...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `crash`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## D

### `DBOOST_ENABLE_PYTHON`

```
    && cd boost-1.86.0 && mkdir build && cd build \
    && cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DBUILD_SHARED_LIBS=OFF -DBOOST_ENABLE_PYTHON=OF...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DBUILD_SHARED_LIBS`

```
    && cd boost-1.86.0 && mkdir build && cd build \
    && cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DBUILD_SHARED_LIBS=OFF -DBOOST_ENABLE_PYTHON=OF...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DCLANG_DEFAULT_LINKER`

```
# Install clang-20.1.8
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DCMAKE_BUILD_TYPE`

```
    && cd llvm-project-20.1.8.src && mkdir build && cd build \
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=lin...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DCMAKE_C_FLAGS`

```
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_C_FLAGS="-fPIC" .. \
    && ninja install \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DCMAKE_INSTALL_PREFIX`

```
    && cd boost-1.86.0 && mkdir build && cd build \
    && cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DBUILD_SHARED_LIBS=OFF -DBOOST_ENABLE_PYTHON=OF...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DCMAKE_JOB_POOLS`

```
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=link_pool=3 \
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DCMAKE_JOB_POOL_LINK`

```
        -DCMAKE_JOB_POOLS:STRING=link_pool=3 \
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extr...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DFAT_RUNTIME`

```
    && cd build \
    && cmake -DCMAKE_BUILD_TYPE=Release -DFAT_RUNTIME=Off ..  \
    && make -j 12 install \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DLIBCXXABI_USE_LLVM_UNWINDER`

```
        -DLLVM_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi;libunwind" \
        -DLIBCXXABI_USE_LLVM_UNWINDER=ON \
        -DLIBCXX_ENABLE_INCOMPLET...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DLIBCXX_ENABLE_EXPERIMENTAL_LIBRARY`

```
        -DLIBCXX_ENABLE_INCOMPLETE_FEATURES=ON \
        -DLIBCXX_ENABLE_EXPERIMENTAL_LIBRARY=ON \
        -DLIBCXX_INCLUDE_TESTS=OFF \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DLIBCXX_ENABLE_INCOMPLETE_FEATURES`

```
        -DLIBCXXABI_USE_LLVM_UNWINDER=ON \
        -DLIBCXX_ENABLE_INCOMPLETE_FEATURES=ON \
        -DLIBCXX_ENABLE_EXPERIMENTAL_LIBRARY=ON \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DLIBCXX_INCLUDE_BENCHMARKS`

```
        -DLIBCXX_INCLUDE_TESTS=OFF \
        -DLIBCXX_INCLUDE_BENCHMARKS=OFF \
        -DLLVM_TARGETS_TO_BUILD=X86 \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DLIBCXX_INCLUDE_TESTS`

```
        -DLIBCXX_ENABLE_EXPERIMENTAL_LIBRARY=ON \
        -DLIBCXX_INCLUDE_TESTS=OFF \
        -DLIBCXX_INCLUDE_BENCHMARKS=OFF \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DLLVM_ENABLE_PROJECTS`

```
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="c...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DLLVM_ENABLE_RUNTIMES`

```
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi;libunwind" \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DLLVM_TARGETS_TO_BUILD`

```
        -DLIBCXX_INCLUDE_BENCHMARKS=OFF \
        -DLLVM_TARGETS_TO_BUILD=X86 \
        -DPython3_EXECUTABLE=/usr/bin/python3.11 ../llvm \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DNF`

```

# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `DPython3_EXECUTABLE`

```
        -DLLVM_TARGETS_TO_BUILD=X86 \
        -DPython3_EXECUTABLE=/usr/bin/python3.11 ../llvm \
    && ninja install/strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Docker`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Dockerfile`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `default`

```
# Install clang-20.1.8
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `define`

```
RUN echo '#ifndef _LIBCPP_CONFIG_SITE' > /usr/local/include/c++/v1/__config_site && \
    echo '#define _LIBCPP_CONFIG_SITE' >> /usr/local/include/c++...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `dependencies`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `depends`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `devel`

```
    && dnf -y install git make wget which vim file gcc-c++ \
        python3.11 python3.11-devel python3.11-pip gettext-devel openssl-devel \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `disable`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `dnf`

```
    && cp /tmp/rocky8-china-mirrors.repo /etc/yum.repos.d/Rocky-China.repo \
    && dnf -y update && dnf -y install epel-release \
    && rm -f /etc/y...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `docker`

```
# Install Docker
# https://docs.docker.com/engine/install/centos/#install-using-the-convenience-script
# RUN --mount=type=bind,source=get-docker.sh,ta...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `docs`

```
# Install Docker
# https://docs.docker.com/engine/install/centos/#install-using-the-convenience-script
# RUN --mount=type=bind,source=get-docker.sh,ta...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `done`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `download`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `download_deps_infinity_builder_rocky8`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## E

### `ENTRYPOINT`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `ENV`

```

ENV CC=clang CXX=clang++ LZ4_ROOT=/usr/local PATH=/usr/local/bin:/usr/local/ragel/bin:$PATH

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `echo`

```
    && dnf clean all \
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib64' >> /etc/ld.so.conf.d/local.conf
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `enable`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `enabled`

```
# Install pcre, libpcap and etc. for vectorscan.
RUN dnf config-manager --set-enabled powertools \
    && dnf -y install perl-core perl-IPC-Cmd expat ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `endif`

```
    echo '' >> /usr/local/include/c++/v1/__config_site && \
    echo '#endif // _LIBCPP_CONFIG_SITE' >> /usr/local/include/c++/v1/__config_site

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `engine`

```
# Install Docker
# https://docs.docker.com/engine/install/centos/#install-using-the-convenience-script
# RUN --mount=type=bind,source=get-docker.sh,ta...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `environment`

```

# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `epel`

```
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
    --mount=type=bind,source=scripts/epel8-chin...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `epel8`

```
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
    --mount=type=bind,source=scripts/epel8-chin...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `etc`

```
    --mount=type=bind,source=scripts/epel8-china-mirrors.repo,target=/tmp/epel8-china-mirrors.repo \
    rm -f /etc/yum.repos.d/* \
    && cp /tmp/roc...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `exec`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `expat`

```
RUN dnf config-manager --set-enabled powertools \
    && dnf -y install perl-core perl-IPC-Cmd expat libpcap-devel pcre-devel sqlite-devel \
    && dn...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `extra`

```
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="c...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## F

### `FROM`

```

FROM rockylinux:8

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Fix`

```

# Fix missing __config_site file for libc++
RUN echo '#ifndef _LIBCPP_CONFIG_SITE' > /usr/local/include/c++/v1/__config_site && \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `file`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `find`

```

# Set Python paths for CMake to find the correct Python installation
ENV Python3_EXECUTABLE=/usr/bin/python3.11
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `flex`

```

# Install flex-2.6.4
RUN --mount=type=bind,source=flex-2.6.4.tar.gz,target=/root/flex-2.6.4.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `for`

```

# Fix missing __config_site file for libc++
RUN echo '#ifndef _LIBCPP_CONFIG_SITE' > /usr/local/include/c++/v1/__config_site && \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `fsanitize`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## G

### `gcc`

```
    && cp /tmp/epel8-china-mirrors.repo /etc/yum.repos.d/epel-china.repo \
    && dnf -y install git make wget which vim file gcc-c++ \
        python...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `get`

```
# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
    --mo...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `gettext`

```
    && dnf -y install git make wget which vim file gcc-c++ \
        python3.11 python3.11-devel python3.11-pip gettext-devel openssl-devel \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `git`

```
    && cp /tmp/epel8-china-mirrors.repo /etc/yum.repos.d/epel-china.repo \
    && dnf -y install git make wget which vim file gcc-c++ \
        python...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `github`

```
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# Refers to https://github.c...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `global`

```

RUN /usr/bin/pip3.11 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/bin/pip3.11 config set global.trusted-host mirrors.al...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `gperftools`

```

# Install gperftools-2.15
RUN --mount=type=bind,source=gperftools-2.15.tar.gz,target=/root/gperftools-2.15.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `graphviz`

```
        python3.11 python3.11-devel python3.11-pip gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz \
 ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## H

### `host`

```

RUN /usr/bin/pip3.11 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/bin/pip3.11 config set global.trusted-host mirrors.al...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `https`

```
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# Refers to https://github.c...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## I

### `IPC`

```
RUN dnf config-manager --set-enabled powertools \
    && dnf -y install perl-core perl-IPC-Cmd expat libpcap-devel pcre-devel sqlite-devel \
    && dn...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Install`

```

# Install cmake-3.31.7
RUN --mount=type=bind,source=cmake-3.31.7-linux-x86_64.tar.gz,target=/root/cmake-3.31.7-linux-x86_64.tar.gz \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `ifndef`

```
# Fix missing __config_site file for libc++
RUN echo '#ifndef _LIBCPP_CONFIG_SITE' > /usr/local/include/c++/v1/__config_site && \
    echo '#define _L...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `include`

```
# Fix missing __config_site file for libc++
RUN echo '#ifndef _LIBCPP_CONFIG_SITE' > /usr/local/include/c++/v1/__config_site && \
    echo '#define _L...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `incompatible`

```
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-proje...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `index`

```

RUN /usr/bin/pip3.11 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/bin/pip3.11 config set global.trusted-host mirrors.al...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `infinity`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `initial`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `initialization`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `input`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `install`

```
    && cp /tmp/rocky8-china-mirrors.repo /etc/yum.repos.d/Rocky-China.repo \
    && dnf -y update && dnf -y install epel-release \
    && rm -f /etc/y...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `installation`

```

# Set Python paths for CMake to find the correct Python installation
ENV Python3_EXECUTABLE=/usr/bin/python3.11
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `iproute2`

```

# Install iproute2
RUN --mount=type=bind,source=iproute2-6.9.0.tar.gz,target=/root/iproute2-6.9.0.tar.gz \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `iptables`

```

RUN dnf install -y sudo bridge-utils iptables && dnf clean all

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `issue`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `issues`

```
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# Refers to https://github.c...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## J

### `jemalloc`

```

# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## K

### `Known`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `keeping`

```

# Create symlinks to make Python 3.11 the default python/python3 while keeping system python3.6
RUN ln -sf /usr/bin/python3.11 /usr/local/bin/python ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## L

### `LZ4_ROOT`

```

ENV CC=clang CXX=clang++ LZ4_ROOT=/usr/local PATH=/usr/local/bin:/usr/local/ragel/bin:$PATH

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `ldconfig`

```
    && ninja install/strip \
    && ldconfig && cd /root && rm -rf llvm-project-20.1.8.src

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `lib`

```
        python3.11 python3.11-devel python3.11-pip gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz \
 ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `lib64`

```
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib64' >> /etc/ld.so.conf.d/local.conf

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `libc`

```
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi;libunwind" \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `libcxx`

```
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi;libunwind" \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `libcxxabi`

```
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi;libunwind" \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `libdl`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `libevent`

```

# Install libevent-2.1.12
RUN --mount=type=bind,source=libevent-2.1.12-stable.tar.gz,target=/root/libevent-2.1.12-stable.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `libpcap`

```
# Install Perl dependencies for OpenSSL and enable PowerTools for additional packages
# Install pcre, libpcap and etc. for vectorscan.
RUN dnf config-...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `libpython3`

```
ENV Python3_INCLUDE_DIR=/usr/include/python3.11
ENV Python3_LIBRARY=/usr/lib64/libpython3.11.so

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `libtool`

```
        python3.11 python3.11-devel python3.11-pip gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz \
 ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `libunwind`

```
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi;libunwind" \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `link_pool`

```
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=link_pool=3 \
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `linked`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `linker`

```
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-proje...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `linux`

```

FROM rockylinux:8

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `lld`

```
# Install clang-20.1.8
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `lldb`

```
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="c...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `llvm`

```
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-project-20.1.8.src.tar.xz,target=/root/llvm-project-20.1.8.s...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `local`

```
    && dnf clean all \
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib64' >> /etc/ld.so.conf.d/local.conf
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `lz4`

```

# Install lz4-1.10.0
RUN --mount=type=bind,source=lz4-1.10.0.tar.gz,target=/root/lz4-1.10.0.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## M

### `make`

```
    && cp /tmp/epel8-china-mirrors.repo /etc/yum.repos.d/epel-china.repo \
    && dnf -y install git make wget which vim file gcc-c++ \
        python...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `mallctl`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `manager`

```
# Install pcre, libpcap and etc. for vectorscan.
RUN dnf config-manager --set-enabled powertools \
    && dnf -y install perl-core perl-IPC-Cmd expat ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `master`

```
# Install ragel
RUN --mount=type=bind,source=ragel-master.zip,target=/root/ragel-master.zip  \
    cd /root && unzip ragel-master.zip \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `mirrors`

```

# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `missing`

```

# Fix missing __config_site file for libc++
RUN echo '#ifndef _LIBCPP_CONFIG_SITE' > /usr/local/include/c++/v1/__config_site && \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `mkdir`

```
    cd /root && tar xf llvm-project-20.1.8.src.tar.xz \
    && cd llvm-project-20.1.8.src && mkdir build && cd build \
    && cmake -G Ninja -DCMAKE_B...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `mount`

```
# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
    --mo...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `musl`

```
# Install sqllogictest
RUN --mount=type=bind,source=sqllogictest-bin-v0.28.2-x86_64-unknown-linux-musl.tar.gz,target=/root/sqllogictest-bin-v0.28.2-x8...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## N

### `NOTICE`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Ninja`

```
    && cd llvm-project-20.1.8.src && mkdir build && cd build \
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=lin...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `ninja`

```

# Install ninja-1.12.1
RUN --mount=type=bind,source=ninja-linux.zip,target=/root/ninja-linux.zip \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## O

### `OFF`

```
        -DLIBCXX_ENABLE_EXPERIMENTAL_LIBRARY=ON \
        -DLIBCXX_INCLUDE_TESTS=OFF \
        -DLIBCXX_INCLUDE_BENCHMARKS=OFF \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Off`

```
    && cd build \
    && cmake -DCMAKE_BUILD_TYPE=Release -DFAT_RUNTIME=Off ..  \
    && make -j 12 install \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `OpenSSL`

```

# Install Perl dependencies for OpenSSL and enable PowerTools for additional packages
# Install pcre, libpcap and etc. for vectorscan.
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `openssl`

```
    && dnf -y install git make wget which vim file gcc-c++ \
        python3.11 python3.11-devel python3.11-pip gettext-devel openssl-devel \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `openssl30`

```
    cd /root && tar xzf openssl-3.0.15.tar.gz \
    && cd openssl-3.0.15 && ./config --prefix=/usr/local/openssl30 --openssldir=/usr/local/openssl30 s...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `openssldir`

```
    cd /root && tar xzf openssl-3.0.15.tar.gz \
    && cd openssl-3.0.15 && ./config --prefix=/usr/local/openssl30 --openssldir=/usr/local/openssl30 s...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `out`

```
    cd /root && tar xf v1.1.0.tar.gz \
    && cd brotli-1.1.0 && mkdir out && cd out && cmake -DCMAKE_BUILD_TYPE=Release .. && cmake --build . --confi...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## P

### `PATH`

```

ENV CC=clang CXX=clang++ LZ4_ROOT=/usr/local PATH=/usr/local/bin:/usr/local/ragel/bin:$PATH

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Perl`

```

# Install Perl dependencies for OpenSSL and enable PowerTools for additional packages
# Install pcre, libpcap and etc. for vectorscan.
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `PowerTools`

```

# Install Perl dependencies for OpenSSL and enable PowerTools for additional packages
# Install pcre, libpcap and etc. for vectorscan.
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Python`

```
        -DLLVM_TARGETS_TO_BUILD=X86 \
        -DPython3_EXECUTABLE=/usr/bin/python3.11 ../llvm \
    && ninja install/strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Python3_EXECUTABLE`

```
        -DLLVM_TARGETS_TO_BUILD=X86 \
        -DPython3_EXECUTABLE=/usr/bin/python3.11 ../llvm \
    && ninja install/strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Python3_INCLUDE_DIR`

```
ENV Python3_EXECUTABLE=/usr/bin/python3.11
ENV Python3_INCLUDE_DIR=/usr/include/python3.11
ENV Python3_LIBRARY=/usr/lib64/libpython3.11.so
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Python3_LIBRARY`

```
ENV Python3_INCLUDE_DIR=/usr/include/python3.11
ENV Python3_LIBRARY=/usr/lib64/libpython3.11.so

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `packages`

```

# Install Perl dependencies for OpenSSL and enable PowerTools for additional packages
# Install pcre, libpcap and etc. for vectorscan.
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `patchelf`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `paths`

```

# Set Python paths for CMake to find the correct Python installation
ENV Python3_EXECUTABLE=/usr/bin/python3.11
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `pcre`

```
# Install Perl dependencies for OpenSSL and enable PowerTools for additional packages
# Install pcre, libpcap and etc. for vectorscan.
RUN dnf config-...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `perl`

```
RUN dnf config-manager --set-enabled powertools \
    && dnf -y install perl-core perl-IPC-Cmd expat libpcap-devel pcre-devel sqlite-devel \
    && dn...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `pip`

```
    && dnf -y install git make wget which vim file gcc-c++ \
        python3.11 python3.11-devel python3.11-pip gettext-devel openssl-devel \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `pip3`

```
    ln -sf /usr/bin/python3.11 /usr/local/bin/python3 && \
    ln -sf /usr/bin/pip3.11 /usr/local/bin/pip && \
    ln -sf /usr/bin/pip3.11 /usr/local/...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `postgresql`

```
        python3.11 python3.11-devel python3.11-pip gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz \
 ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `powertools`

```
# Install pcre, libpcap and etc. for vectorscan.
RUN dnf config-manager --set-enabled powertools \
    && dnf -y install perl-core perl-IPC-Cmd expat ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `prefix`

```
    cd /root && tar xzf openssl-3.0.15.tar.gz \
    && cd openssl-3.0.15 && ./config --prefix=/usr/local/openssl30 --openssldir=/usr/local/openssl30 s...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `prof`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `project`

```
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-project-20.1.8.src.tar.xz,target=/root/llvm-project-20.1.8.s...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `pypi`

```

RUN /usr/bin/pip3.11 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/bin/pip3.11 config set global.trusted-host mirrors.al...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `python`

```
    && dnf -y install git make wget which vim file gcc-c++ \
        python3.11 python3.11-devel python3.11-pip gettext-devel openssl-devel \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `python3`

```
    && dnf -y install git make wget which vim file gcc-c++ \
        python3.11 python3.11-devel python3.11-pip gettext-devel openssl-devel \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## R

### `RUN`

```
# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
    --mo...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Refers`

```
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# Refers to https://github.c...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Release`

```
    && cd llvm-project-20.1.8.src && mkdir build && cd build \
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=lin...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Rocky`

```
    rm -f /etc/yum.repos.d/* \
    && cp /tmp/rocky8-china-mirrors.repo /etc/yum.repos.d/Rocky-China.repo \
    && dnf -y update && dnf -y install epe...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `ragel`

```

# Install ragel
RUN --mount=type=bind,source=ragel-master.zip,target=/root/ragel-master.zip  \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `release`

```
    && cp /tmp/rocky8-china-mirrors.repo /etc/yum.repos.d/Rocky-China.repo \
    && dnf -y update && dnf -y install epel-release \
    && rm -f /etc/y...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `repo`

```
# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
    --mo...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `repos`

```
    --mount=type=bind,source=scripts/epel8-china-mirrors.repo,target=/tmp/epel8-china-mirrors.repo \
    rm -f /etc/yum.repos.d/* \
    && cp /tmp/roc...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `requirements`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `requirements_1`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `requirements_2`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `requirements_3`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `requirements_4`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `restart_test`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `rocky8`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `rockylinux`

```

FROM rockylinux:8

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `root`

```
# Install cmake-3.31.7
RUN --mount=type=bind,source=cmake-3.31.7-linux-x86_64.tar.gz,target=/root/cmake-3.31.7-linux-x86_64.tar.gz \
    cd /root && t...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `rpm`

```
        python3.11 python3.11-devel python3.11-pip gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz \
 ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## S

### `STRING`

```
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=link_pool=3 \
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `Set`

```

# Set Python paths for CMake to find the correct Python installation
ENV Python3_EXECUTABLE=/usr/bin/python3.11
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `script`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `scripts`

```
# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
    --mo...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `seems`

```
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-proje...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `set`

```
# Install pcre, libpcap and etc. for vectorscan.
RUN dnf config-manager --set-enabled powertools \
    && dnf -y install perl-core perl-IPC-Cmd expat ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `share`

```
    && cp -rf cmake-3.31.7-linux-x86_64/bin/* /usr/local/bin \
    && cp -rf cmake-3.31.7-linux-x86_64/share/* /usr/local/share \
    && rm -rf cmake-...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `shared`

```
    cd /root && tar xzf openssl-3.0.15.tar.gz \
    && cd openssl-3.0.15 && ./config --prefix=/usr/local/openssl30 --openssldir=/usr/local/openssl30 s...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `simple`

```

RUN /usr/bin/pip3.11 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/bin/pip3.11 config set global.trusted-host mirrors.al...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `sleep`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `source`

```
# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
    --mo...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `sqlite`

```
RUN dnf config-manager --set-enabled powertools \
    && dnf -y install perl-core perl-IPC-Cmd expat libpcap-devel pcre-devel sqlite-devel \
    && dn...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `sqllogictest`

```

# Install sqllogictest
RUN --mount=type=bind,source=sqllogictest-bin-v0.28.2-x86_64-unknown-linux-musl.tar.gz,target=/root/sqllogictest-bin-v0.28.2-x...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `src`

```
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-project-20.1.8.src.tar.xz,target=/root/llvm-project-20.1.8.s...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `stable`

```
# Install libevent-2.1.12
RUN --mount=type=bind,source=libevent-2.1.12-stable.tar.gz,target=/root/libevent-2.1.12-stable.tar.gz  \
    cd /root && tar...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `static`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `staticly`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `strip`

```
        -DPython3_EXECUTABLE=/usr/bin/python3.11 ../llvm \
    && ninja install/strip \
    && ldconfig && cd /root && rm -rf llvm-project-20.1.8.src
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `sudo`

```

RUN dnf install -y sudo bridge-utils iptables && dnf clean all

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `symlinks`

```

# Create symlinks to make Python 3.11 the default python/python3 while keeping system python3.6
RUN ln -sf /usr/bin/python3.11 /usr/local/bin/python ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `system`

```

# Create symlinks to make Python 3.11 the default python/python3 while keeping system python3.6
RUN ln -sf /usr/bin/python3.11 /usr/local/bin/python ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## T

### `This`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `tar`

```
# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
    --mo...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `target`

```
# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
    --mo...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `test_cluster`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `tgz`

```
#     cd /root && sh get-docker.sh
RUN --mount=type=bind,source=docker-27.4.1.tgz,target=/root/docker-27.4.1.tgz \
    cd /root \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `the`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `thrift`

```

# Install thrift 0.22.0
RUN --mount=type=bind,source=thrift-0.22.0.tar.gz,target=/root/thrift-0.22.0.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `tls`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `tmp`

```
# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
    --mo...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `tools`

```
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="c...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `tree`

```
        python3.11 python3.11-devel python3.11-pip gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz \
 ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `true`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `trusted`

```

RUN /usr/bin/pip3.11 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/bin/pip3.11 config set global.trusted-host mirrors.al...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `twine`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `txt`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `type`

```
# Configure DNF to use Chinese mirrors
RUN --mount=type=bind,source=scripts/rocky8-china-mirrors.repo,target=/tmp/rocky8-china-mirrors.repo \
    --mo...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## U

### `unknown`

```
# Install sqllogictest
RUN --mount=type=bind,source=sqllogictest-bin-v0.28.2-x86_64-unknown-linux-musl.tar.gz,target=/root/sqllogictest-bin-v0.28.2-x8...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `unzip`

```
        python3.11 python3.11-devel python3.11-pip gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz \
 ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `update`

```
    && cp /tmp/rocky8-china-mirrors.repo /etc/yum.repos.d/Rocky-China.repo \
    && dnf -y update && dnf -y install epel-release \
    && rm -f /etc/y...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `url`

```

RUN /usr/bin/pip3.11 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/bin/pip3.11 config set global.trusted-host mirrors.al...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `use`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `using`

```
# Install Docker
# https://docs.docker.com/engine/install/centos/#install-using-the-convenience-script
# RUN --mount=type=bind,source=get-docker.sh,ta...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `usr`

```
    && dnf clean all \
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib64' >> /etc/ld.so.conf.d/local.conf
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `utils`

```

RUN dnf install -y sudo bridge-utils iptables && dnf clean all

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## V

### `vectorscan`

```
# Install Perl dependencies for OpenSSL and enable PowerTools for additional packages
# Install pcre, libpcap and etc. for vectorscan.
RUN dnf config-...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `venv`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `venv311`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `vim`

```
    && cp /tmp/epel8-china-mirrors.repo /etc/yum.repos.d/epel-china.repo \
    && dnf -y install git make wget which vim file gcc-c++ \
        python...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `virtual`

```

# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## W

### `wget`

```
    && cp /tmp/epel8-china-mirrors.repo /etc/yum.repos.d/epel-china.repo \
    && dnf -y install git make wget which vim file gcc-c++ \
        python...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `wheel`

```
# Create a python virtual environment for 3.11
RUN --mount=type=bind,source=python/requirements.txt,target=/root/requirements_1.txt --mount=type=bind,...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `which`

```
    && cp /tmp/epel8-china-mirrors.repo /etc/yum.repos.d/epel-china.repo \
    && dnf -y install git make wget which vim file gcc-c++ \
        python...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `while`

```

# Create symlinks to make Python 3.11 the default python/python3 while keeping system python3.6
RUN ln -sf /usr/bin/python3.11 /usr/local/bin/python ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `with`

```
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-proje...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## X

### `X86`

```
        -DLIBCXX_INCLUDE_BENCHMARKS=OFF \
        -DLLVM_TARGETS_TO_BUILD=X86 \
        -DPython3_EXECUTABLE=/usr/bin/python3.11 ../llvm \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `x86_64`

```
# Install cmake-3.31.7
RUN --mount=type=bind,source=cmake-3.31.7-linux-x86_64.tar.gz,target=/root/cmake-3.31.7-linux-x86_64.tar.gz \
    cd /root && t...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `xjf`

```
RUN --mount=type=bind,source=jemalloc-5.3.0.tar.bz2,target=/root/jemalloc-5.3.0.tar.bz2  \
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `xzf`

```
RUN --mount=type=bind,source=gperftools-2.15.tar.gz,target=/root/gperftools-2.15.tar.gz  \
    cd /root && tar xzf gperftools-2.15.tar.gz \
    && cd ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## Y

### `You`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_rocky8.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `yum`

```
    --mount=type=bind,source=scripts/epel8-china-mirrors.repo,target=/tmp/epel8-china-mirrors.repo \
    rm -f /etc/yum.repos.d/* \
    && cp /tmp/roc...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


## Z

### `zip`

```
        python3.11 python3.11-devel python3.11-pip gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz \
 ...
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `zlib`

```

# Install zlib-1.3.1
RUN --mount=type=bind,source=zlib-1.3.1.tar.gz,target=/root/zlib-1.3.1.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `zstd`

```

# Install zstd-1.5.7
RUN --mount=type=bind,source=zstd-1.5.7.tar.gz,target=/root/zstd-1.5.7.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)

### `zxf`

```
cd /root \
&& tar -zxf iproute2-6.9.0.tar.gz && cd iproute2-6.9.0 \
&& ./configure --prefix=/usr/local/iproute2 \
```

[↑ Back to docs](Dockerfile_infinity_builder_rocky8_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
