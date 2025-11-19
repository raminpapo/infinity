# Keywords Index: Dockerfile_infinity_builder_opencloudos

**Source:** `scripts/Dockerfile_infinity_builder_opencloudos`
**Total Keywords:** 156

---


## A

### `Add`

```
# Install clang-17.0.6
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `address`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `and`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `autogen`

```
    cd /root && tar xf flex-2.6.4.tar.gz \
    && cd flex-2.6.4 && ./autogen.sh && ./configure \
    && make -j && make install \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## B

### `BuildKit`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You should prepare the following files
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `bash`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `bin`

```
# bison-3.8.2.tar.xz
# binutils-2.41.tar.xz
# gcc-13.2.0.tar.xz
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `bind`

```
# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
    cd /root && tar xf bison-3.8.2.tar.xz && c...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `binutils`

```
# bison-3.8.2.tar.xz
# binutils-2.41.tar.xz
# gcc-13.2.0.tar.xz
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `bison`

```
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download them
# bison-3.8.2.tar.xz
# binutils-2.41.tar.xz
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `boost`

```
# llvm-project-17.0.6.src.tar.xz
# boost_1_81_0.tar.bz2
# flex-2.6.4.tar.gz
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `boost_1_81_0`

```
# llvm-project-17.0.6.src.tar.xz
# boost_1_81_0.tar.bz2
# flex-2.6.4.tar.gz
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `bootstrap`

```
    cd /root && tar xf boost_1_81_0.tar.bz2 \
    && cd boost_1_81_0 && ./bootstrap.sh --with-python=python3 \
    && ./b2 -j12 install \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `build`

```
# NOTICE: You should prepare the following files
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download them
# bison-3...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `bz2`

```
# llvm-project-17.0.6.src.tar.xz
# boost_1_81_0.tar.bz2
# flex-2.6.4.tar.gz
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `bzip2`

```
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql \
    && echo '/usr/local/lib' >>...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## C

### `CFLAGS`

```
    cd /root && tar xf lz4-1.9.4.tar.gz \
    && cd lz4-1.9.4 && CFLAGS="-fPIC" make -j install \
    && ldconfig && cd /root && rm -rf lz4-1.9.4
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `CXX`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIE" CXXFLAGS="-fPIE" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `CXXFLAGS`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIE" CXXFLAGS="-fPIE" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `Composition`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `can`

```
# NOTICE: You should prepare the following files
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download them
# bison-3...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `cause`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `clang`

```

# Install clang-17.0.6
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `cmake`

```
# gcc-13.2.0.tar.xz
# cmake-3.29.0-linux-x86_64.tar.gz
# ninja-linux.zip
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `com`

```
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-proje...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `compiler`

```
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler-rt" \
        -DLLVM_INSTALL_TOOLCHAIN_ON...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `conf`

```
        unzip bzip2 libtool m4 tree rpm-build postgresql \
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib6...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `configure`

```
    cd /root && tar xf bison-3.8.2.tar.xz && cd bison-3.8.2 \
    && ./configure && make -j && make install \
    && ldconfig && cd /root && rm -rf bi...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `contrib`

```
    cd /root && tar xf gcc-13.2.0.tar.xz \
    && cd gcc-13.2.0 && ./contrib/download_prerequisites \
    && cd /root && mkdir build-gcc && cd build-g...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `crash`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## D

### `DCLANG_DEFAULT_LINKER`

```
# Install clang-17.0.6
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `DCMAKE_BUILD_TYPE`

```
    && cd llvm-project-17.0.6.src && mkdir build && cd build \
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=lin...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `DCMAKE_C_FLAGS`

```
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_C_FLAGS="-fPIC" .. \
    && ninja -j0 install \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `DCMAKE_JOB_POOLS`

```
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=link_pool=1 \
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `DCMAKE_JOB_POOL_LINK`

```
        -DCMAKE_JOB_POOLS:STRING=link_pool=1 \
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
        -DGCC_INSTALL_PREFIX=/usr/local \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `DGCC_INSTALL_PREFIX`

```
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
        -DGCC_INSTALL_PREFIX=/usr/local \
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `DLLVM_ENABLE_PROJECTS`

```
        -DGCC_INSTALL_PREFIX=/usr/local \
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `DLLVM_ENABLE_RUNTIMES`

```
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler-rt" \
        -DLLVM_INSTALL_TOOLCHAIN_ON...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `DLLVM_INSTALL_TOOLCHAIN_ONLY`

```
        -DLLVM_ENABLE_RUNTIMES="compiler-rt" \
        -DLLVM_INSTALL_TOOLCHAIN_ONLY=ON \
        -DLLVM_TARGETS_TO_BUILD=X86 ../llvm \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `DLLVM_TARGETS_TO_BUILD`

```
        -DLLVM_INSTALL_TOOLCHAIN_ONLY=ON \
        -DLLVM_TARGETS_TO_BUILD=X86 ../llvm \
    && ninja -j12 install/strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `Dockerfile`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You should prepare the following files
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `default`

```
# Install clang-17.0.6
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `depends`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You should prepare the following files
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `devel`

```
    && dnf -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `disable`

```
    && ../gcc-13.2.0/configure --enable-languages=c,c++ \
        --disable-multilib --with-pic \
    && make -j12 && make install-strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `dnf`

```

RUN dnf -y upgrade \
    && dnf -y install git make wget which vim file gcc-c++ \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `done`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `download`

```
# NOTICE: You should prepare the following files
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download them
# bison-3...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `download_deps_infinity_builder_centos7`

```
# NOTICE: You should prepare the following files
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download them
# bison-3...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `download_prerequisites`

```
    cd /root && tar xf gcc-13.2.0.tar.xz \
    && cd gcc-13.2.0 && ./contrib/download_prerequisites \
    && cd /root && mkdir build-gcc && cd build-g...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## E

### `ENTRYPOINT`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `ENV`

```

ENV LIBRARY_PATH=/usr/local/lib:/usr/local/lib64

```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `echo`

```
        unzip bzip2 libtool m4 tree rpm-build postgresql \
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib6...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `enable`

```
    cd /root && tar xf binutils-2.41.tar.xz && cd binutils-2.41 \
    && ./configure --enable-gold \
    && make -j && make install-strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `etc`

```
        unzip bzip2 libtool m4 tree rpm-build postgresql \
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib6...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `extra`

```
        -DGCC_INSTALL_PREFIX=/usr/local \
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## F

### `FROM`

```

FROM opencloudos/opencloudos:9.0

```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `file`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You should prepare the following files
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `files`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You should prepare the following files
# NOTICE: You can use the download_deps_infinity_builde...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `flex`

```
# boost_1_81_0.tar.bz2
# flex-2.6.4.tar.gz
# liburing-2.5.tar.gz
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `following`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You should prepare the following files
# NOTICE: You can use the download_deps_infinity_builde...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `fsanitize`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## G

### `gcc`

```
# binutils-2.41.tar.xz
# gcc-13.2.0.tar.xz
# cmake-3.29.0-linux-x86_64.tar.gz
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `gettext`

```
    && dnf -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `git`

```
RUN dnf -y upgrade \
    && dnf -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `github`

```
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# Refers to https://github.c...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `gold`

```
    cd /root && tar xf binutils-2.41.tar.xz && cd binutils-2.41 \
    && ./configure --enable-gold \
    && make -j && make install-strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## H

### `https`

```
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# Refers to https://github.c...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## I

### `Install`

```

# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `incompatible`

```
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-proje...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `infinity`

```
# NOTICE: You should prepare the following files
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download them
# bison-3...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `initialization`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `install`

```
RUN dnf -y upgrade \
    && dnf -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `issue`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `issues`

```
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# Refers to https://github.c...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## J

### `j12`

```
        --disable-multilib --with-pic \
    && make -j12 && make install-strip \
    && cd /root && rm -rf build-gcc && rm -rf gcc-13.2.0 \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `jemalloc`

```

# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## K

### `Known`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## L

### `LIBRARY_PATH`

```

ENV LIBRARY_PATH=/usr/local/lib:/usr/local/lib64

```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `LZ4_ROOT`

```

ENV CC=clang CXX=clang++ LZ4_ROOT=/usr/local

```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `languages`

```
    && cd /root && mkdir build-gcc && cd build-gcc \
    && ../gcc-13.2.0/configure --enable-languages=c,c++ \
        --disable-multilib --with-pic \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `ldconfig`

```
    && ./configure && make -j && make install \
    && ldconfig && cd /root && rm -rf bison-3.8.2

```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `lib`

```
# flex-2.6.4.tar.gz
# liburing-2.5.tar.gz
# libevent-2.1.12-stable.tar.gz
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `lib64`

```
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib64' >> /etc/ld.so.conf.d/local.conf

```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `libdl`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIE" CXXFLAGS="-fPIE" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `libevent`

```
# liburing-2.5.tar.gz
# libevent-2.1.12-stable.tar.gz
# lz4-1.9.4.tar.gz
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `libtool`

```
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql \
    && echo '/usr/local/lib' >>...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `libunwind`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIE" CXXFLAGS="-fPIE" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `liburing`

```
# flex-2.6.4.tar.gz
# liburing-2.5.tar.gz
# libevent-2.1.12-stable.tar.gz
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `link_pool`

```
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=link_pool=1 \
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `linked`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `linker`

```
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-proje...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `linux`

```
# gcc-13.2.0.tar.xz
# cmake-3.29.0-linux-x86_64.tar.gz
# ninja-linux.zip
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `lld`

```
# Install clang-17.0.6
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `lldb`

```
        -DGCC_INSTALL_PREFIX=/usr/local \
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `llvm`

```
# ninja-linux.zip
# llvm-project-17.0.6.src.tar.xz
# boost_1_81_0.tar.bz2
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `local`

```
        unzip bzip2 libtool m4 tree rpm-build postgresql \
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib6...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `lz4`

```
# libevent-2.1.12-stable.tar.gz
# lz4-1.9.4.tar.gz

```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## M

### `make`

```
# gcc-13.2.0.tar.xz
# cmake-3.29.0-linux-x86_64.tar.gz
# ninja-linux.zip
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `mallctl`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `mkdir`

```
    && cd gcc-13.2.0 && ./contrib/download_prerequisites \
    && cd /root && mkdir build-gcc && cd build-gcc \
    && ../gcc-13.2.0/configure --enabl...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `mount`

```
# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
    cd /root && tar xf bison-3.8.2.tar.xz && c...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `multilib`

```
    && ../gcc-13.2.0/configure --enable-languages=c,c++ \
        --disable-multilib --with-pic \
    && make -j12 && make install-strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## N

### `NOTICE`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You should prepare the following files
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `Ninja`

```
    && cd llvm-project-17.0.6.src && mkdir build && cd build \
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=lin...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `ninja`

```
# cmake-3.29.0-linux-x86_64.tar.gz
# ninja-linux.zip
# llvm-project-17.0.6.src.tar.xz
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## O

### `opencloudos`

```

FROM opencloudos/opencloudos:9.0

```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `openssl`

```
    && dnf -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## P

### `pic`

```
    && ../gcc-13.2.0/configure --enable-languages=c,c++ \
        --disable-multilib --with-pic \
    && make -j12 && make install-strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `postgresql`

```
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql \
    && echo '/usr/local/lib' >>...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `prepare`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You should prepare the following files
# NOTICE: You can use the download_deps_infinity_builde...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `prof`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIE" CXXFLAGS="-fPIE" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `project`

```
# ninja-linux.zip
# llvm-project-17.0.6.src.tar.xz
# boost_1_81_0.tar.bz2
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `python`

```
    && dnf -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `python3`

```
    && dnf -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## R

### `RUN`

```

RUN dnf -y upgrade \
    && dnf -y install git make wget which vim file gcc-c++ \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `Refers`

```
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# Refers to https://github.c...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `Release`

```
    && cd llvm-project-17.0.6.src && mkdir build && cd build \
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=lin...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `root`

```
# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
    cd /root && tar xf bison-3.8.2.tar.xz && c...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `rpm`

```
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql \
    && echo '/usr/local/lib' >>...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## S

### `STRING`

```
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=link_pool=1 \
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `script`

```
# NOTICE: You should prepare the following files
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download them
# bison-3...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `seems`

```
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-proje...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `share`

```
    && cp -rf cmake-3.29.0-linux-x86_64/bin/* /usr/local/bin \
    && cp -rf cmake-3.29.0-linux-x86_64/share/* /usr/local/share \
    && rm -rf cmake-...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `should`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You should prepare the following files
# NOTICE: You can use the download_deps_infinity_builde...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `sleep`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `source`

```
# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
    cd /root && tar xf bison-3.8.2.tar.xz && c...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `src`

```
# ninja-linux.zip
# llvm-project-17.0.6.src.tar.xz
# boost_1_81_0.tar.bz2
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `stable`

```
# liburing-2.5.tar.gz
# libevent-2.1.12-stable.tar.gz
# lz4-1.9.4.tar.gz
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `static`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `staticly`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `strip`

```
    && ./configure --enable-gold \
    && make -j && make install-strip \
    && ldconfig && cd /root && rm -rf binutils-2.41
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## T

### `This`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You should prepare the following files
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `tar`

```
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download them
# bison-3.8.2.tar.xz
# binutils-2.41.tar.xz
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `target`

```
# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
    cd /root && tar xf bison-3.8.2.tar.xz && c...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `the`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You should prepare the following files
# NOTICE: You can use the download_deps_infinity_builde...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `them`

```
# NOTICE: You should prepare the following files
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download them
# bison-3...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `tools`

```
        -DGCC_INSTALL_PREFIX=/usr/local \
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `tree`

```
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql \
    && echo '/usr/local/lib' >>...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `true`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `type`

```
# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
    cd /root && tar xf bison-3.8.2.tar.xz && c...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## U

### `unzip`

```
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql \
    && echo '/usr/local/lib' >>...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `upgrade`

```

RUN dnf -y upgrade \
    && dnf -y install git make wget which vim file gcc-c++ \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `use`

```
# NOTICE: You should prepare the following files
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download them
# bison-3...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `usr`

```
        unzip bzip2 libtool m4 tree rpm-build postgresql \
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib6...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## V

### `vim`

```
RUN dnf -y upgrade \
    && dnf -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## W

### `wget`

```
RUN dnf -y upgrade \
    && dnf -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `which`

```
RUN dnf -y upgrade \
    && dnf -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `while`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `with`

```
    && ../gcc-13.2.0/configure --enable-languages=c,c++ \
        --disable-multilib --with-pic \
    && make -j12 && make install-strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## X

### `X86`

```
        -DLLVM_INSTALL_TOOLCHAIN_ONLY=ON \
        -DLLVM_TARGETS_TO_BUILD=X86 ../llvm \
    && ninja -j12 install/strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `x86_64`

```
# gcc-13.2.0.tar.xz
# cmake-3.29.0-linux-x86_64.tar.gz
# ninja-linux.zip
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `xjf`

```
RUN --mount=type=bind,source=jemalloc-5.3.0.tar.bz2,target=/root/jemalloc-5.3.0.tar.bz2  \
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd ...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## Y

### `You`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You should prepare the following files
# NOTICE: You can use the download_deps_infinity_builde...
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


## Z

### `zip`

```
# cmake-3.29.0-linux-x86_64.tar.gz
# ninja-linux.zip
# llvm-project-17.0.6.src.tar.xz
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)

### `zlib`

```

# Install zlib-1.3.1
RUN --mount=type=bind,source=zlib-1.3.1.tar.gz,target=/root/zlib-1.3.1.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_opencloudos_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
