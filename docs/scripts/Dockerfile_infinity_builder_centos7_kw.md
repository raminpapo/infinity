# Keywords Index: Dockerfile_infinity_builder_centos7

**Source:** `scripts/Dockerfile_infinity_builder_centos7`
**Total Keywords:** 312

---


## A

### `Add`

```
# Install clang-18.1.8
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `activate`

```

# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `address`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `after`

```
RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup/...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `aliyun`

```

RUN /usr/local/bin/pip3.10 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/local/bin/pip3.10 config set global.trusted-hos...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `all`

```

RUN yum -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `altinstall`

```
    cd /root && tar xJf Python-3.10.17.tar.xz \
    && cd Python-3.10.17 && ./configure --with-openssl=/usr/local/openssl11 --with-openssl-rpath=auto ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `and`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `app`

```
# "OpenSSL 1.1.x is not fully source compatible with OpenSSL 1.0.2." refers to https://github.com/openssl/openssl/issues/9772.
# This means installing...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `auditwheel`

```
# Install tools for building and uploading a python wheel.
RUN /usr/local/bin/pip3.10 install wheel auditwheel patchelf twine

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `auto`

```
    cd /root && tar xf flex-2.6.4.tar.gz \
    && cd flex-2.6.4 && ./autogen.sh && ./configure \
    && make -j && make install \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `autogen`

```
    cd /root && tar xf flex-2.6.4.tar.gz \
    && cd flex-2.6.4 && ./autogen.sh && ./configure \
    && make -j && make install \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `automatically`

```

# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## B

### `BuildKit`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `bash`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `bin`

```
# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
    cd /root && tar xf bison-3.8.2.tar.xz && c...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `bind`

```
# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
    cd /root && tar xf bison-3.8.2.tar.xz && c...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `binutils`

```

# Install binutils-2.41
# Failed to build binutils-2.42
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `bison`

```

# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `boost`

```

# Install boost-1.86.0
RUN --mount=type=bind,source=boost-1.86.0-cmake.tar.xz,target=/root/boost-1.86.0-cmake.tar.xz \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `break`

```
# "OpenSSL 1.1.x is not fully source compatible with OpenSSL 1.0.2." refers to https://github.com/openssl/openssl/issues/9772.
# This means installing...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `bridge`

```

RUN yum install -y sudo bridge-utils iptables

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `brotli`

```

# Install brotli-1.1.0
RUN --mount=type=bind,source=v1.1.0.tar.gz,target=/root/v1.1.0.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `build`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `building`

```

# Install tools for building and uploading a python wheel.
RUN /usr/local/bin/pip3.10 install wheel auditwheel patchelf twine
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `bz2`

```
# Refers to https://github.com/jemalloc/jemalloc/issues/2454
RUN --mount=type=bind,source=jemalloc-5.3.0.tar.bz2,target=/root/jemalloc-5.3.0.tar.bz2  ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `bzip2`

```
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz\
    && yum clean all \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## C

### `CFLAGS`

```
    cd /root && tar xf lz4-1.10.0.tar.gz \
    && cd lz4-1.10.0 && CFLAGS="-fPIC" make -j install \
    && ldconfig && cd /root && rm -rf lz4-1.10.0
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `COPY`

```
# https://www.getpagespeed.com/server-setup/how-to-fix-yum-after-centos-6-went-eol
COPY centos7-vault.repo /etc/yum.repos.d/

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `CXX`

```
        -DLLVM_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi;libunwind" \
        -DLIBCXXABI_USE_LLVM_UNWINDER=ON \
        -DLLVM_TARGETS_TO_BUILD=X...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `CXXFLAGS`

```
    cd /root && tar xf zstd-1.5.7.tar.gz \
    && cd zstd-1.5.7 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" make -j lib-mt && make install \
    && ldconfig &&...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `Composition`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `Create`

```

# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `can`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `cause`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `centos`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `centos7`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `clang`

```

# Install clang-18.1.8
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `clean`

```
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz\
    && yum clean all \
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `cmake`

```

# Install cmake-3.31.7
RUN --mount=type=bind,source=cmake-3.31.7-linux-x86_64.tar.gz,target=/root/cmake-3.31.7-linux-x86_64.tar.gz \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `colm`

```

# Install colm
RUN --mount=type=bind,source=colm-master.zip,target=/root/colm-master.zip  \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `com`

```
RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup/...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `compatible`

```
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-proje...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `compilation`

```
# "OpenSSL 1.1.x is not fully source compatible with OpenSSL 1.0.2." refers to https://github.com/openssl/openssl/issues/9772.
# This means installing...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `compiler`

```
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi;libunwind" \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `conf`

```

RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `config`

```
    cd /root && tar xf bison-3.8.2.tar.xz && cd bison-3.8.2 \
    && ./configure && make -j && make install \
    && ldconfig && cd /root && rm -rf bi...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `configure`

```
    cd /root && tar xf bison-3.8.2.tar.xz && cd bison-3.8.2 \
    && ./configure && make -j && make install \
    && ldconfig && cd /root && rm -rf bi...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `container`

```

# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `contrib`

```
    cd /root && tar xf gcc-13.2.0.tar.xz \
    && cd gcc-13.2.0 && ./contrib/download_prerequisites \
    && cd /root && mkdir build-gcc && cd build-g...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `convenience`

```
# Install Docker
# https://docs.docker.com/engine/install/centos/#install-using-the-convenience-script
# RUN --mount=type=bind,source=get-docker.sh,ta...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `core`

```

RUN yum -y install expat-static perl-core libpcap-devel \
    && yum clean all
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `cpp`

```
    && cd thrift-0.22.0/build && cmake -G Ninja .. && ninja thrift-compiler \
    && cp compiler/cpp/bin/thrift /usr/local/bin/thrift \
    && cd /roo...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `crash`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## D

### `DBOOST_ENABLE_PYTHON`

```
    && cd boost-1.86.0 && mkdir build && cd build \
    && cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DBUILD_SHARED_LIBS=OFF -DBOOST_ENABLE_PYTHON=OF...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `DBUILD_SHARED_LIBS`

```
    && cd boost-1.86.0 && mkdir build && cd build \
    && cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DBUILD_SHARED_LIBS=OFF -DBOOST_ENABLE_PYTHON=OF...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `DCLANG_DEFAULT_LINKER`

```
# Install clang-18.1.8
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `DCMAKE_BUILD_TYPE`

```
    && cd llvm-project-18.1.8.src && mkdir build && cd build \
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=lin...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `DCMAKE_C_FLAGS`

```
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_C_FLAGS="-fPIC" .. \
    && ninja install \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `DCMAKE_INSTALL_PREFIX`

```
    && cd boost-1.86.0 && mkdir build && cd build \
    && cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DBUILD_SHARED_LIBS=OFF -DBOOST_ENABLE_PYTHON=OF...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `DCMAKE_JOB_POOLS`

```
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=link_pool=3 \
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `DCMAKE_JOB_POOL_LINK`

```
        -DCMAKE_JOB_POOLS:STRING=link_pool=3 \
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
        -DGCC_INSTALL_PREFIX=/usr/local \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `DFAT_RUNTIME`

```
    && cd build \
    && cmake -DCMAKE_BUILD_TYPE=Release -DFAT_RUNTIME=Off ..  \
    && make -j 12 install \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `DGCC_INSTALL_PREFIX`

```
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
        -DGCC_INSTALL_PREFIX=/usr/local \
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `DLIBCXXABI_USE_LLVM_UNWINDER`

```
        -DLLVM_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi;libunwind" \
        -DLIBCXXABI_USE_LLVM_UNWINDER=ON \
        -DLLVM_TARGETS_TO_BUILD=X...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `DLLVM_ENABLE_PROJECTS`

```
        -DGCC_INSTALL_PREFIX=/usr/local \
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `DLLVM_ENABLE_RUNTIMES`

```
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi;libunwind" \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `DLLVM_TARGETS_TO_BUILD`

```
        -DLIBCXXABI_USE_LLVM_UNWINDER=ON \
        -DLLVM_TARGETS_TO_BUILD=X86 ../llvm \
    && ninja install/strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `Docker`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `Dockerfile`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `default`

```
# Install clang-18.1.8
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `dependencies`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `depends`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `devel`

```
RUN yum -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 t...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `disable`

```
    && ../gcc-13.2.0/configure --enable-languages=c,c++ \
        --disable-multilib --with-pic \
    && make -j16 && make install-strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `docker`

```
# Install Docker
# https://docs.docker.com/engine/install/centos/#install-using-the-convenience-script
# RUN --mount=type=bind,source=get-docker.sh,ta...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `docs`

```
# Install Docker
# https://docs.docker.com/engine/install/centos/#install-using-the-convenience-script
# RUN --mount=type=bind,source=get-docker.sh,ta...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `done`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `download`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `download_deps_infinity_builder_centos7`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `download_prerequisites`

```
    cd /root && tar xf gcc-13.2.0.tar.xz \
    && cd gcc-13.2.0 && ./contrib/download_prerequisites \
    && cd /root && mkdir build-gcc && cd build-g...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## E

### `ENTRYPOINT`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `ENV`

```

ENV LIBRARY_PATH=/usr/local/lib:/usr/local/lib64

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `each`

```

# We need build a wheel for each supported Python minor version. Refers to https://github.com/wjakob/nanobind/pull/561.
# Install Python 3.10
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `echo`

```
    && yum clean all \
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib64' >> /etc/ld.so.conf.d/local.conf
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `enable`

```

RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `enabled`

```

RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `engine`

```
# Install Docker
# https://docs.docker.com/engine/install/centos/#install-using-the-convenience-script
# RUN --mount=type=bind,source=get-docker.sh,ta...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `entering`

```

# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `environment`

```

# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `eol`

```
RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup/...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `etc`

```

RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `exec`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `expat`

```

RUN yum -y install expat-static perl-core libpcap-devel \
    && yum clean all
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `extra`

```
        -DGCC_INSTALL_PREFIX=/usr/local \
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## F

### `FROM`

```

FROM centos:7.9.2009

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `Failed`

```
# Install binutils-2.41
# Failed to build binutils-2.42
RUN --mount=type=bind,source=binutils-2.41.tar.xz,target=/root/binutils-2.41.tar.xz \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `failed`

```
# Too old: ncurses-devel sqlite-devel
# TODO: failed to build ncurses 5.4, 5.7, 5.9
RUN yum install -y gdbm-devel sqlite-devel xz-devel libffi-devel l...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `fastestmirror`

```

RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `file`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `fix`

```
RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup/...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `flex`

```

# Install flex-2.6.4
RUN --mount=type=bind,source=flex-2.6.4.tar.gz,target=/root/flex-2.6.4.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `for`

```

# We need build a wheel for each supported Python minor version. Refers to https://github.com/wjakob/nanobind/pull/561.
# Install Python 3.10
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `from`

```

# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `fsanitize`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `fully`

```
# pyhton 3.6+ ssl module requires openssl 1.1.1+
# "OpenSSL 1.1.x is not fully source compatible with OpenSSL 1.0.2." refers to https://github.com/ope...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## G

### `gcc`

```

RUN yum -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `gdbm`

```

# packages need by python optional modules: _dbm _gdbm _lzma _sqlite3 _tkinter _uuid
# Too old: ncurses-devel sqlite-devel
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `get`

```
RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup/...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `getpagespeed`

```
RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup/...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `gettext`

```
RUN yum -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 t...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `git`

```

RUN yum -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `github`

```
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# Refers to https://github.c...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `global`

```

RUN /usr/local/bin/pip3.10 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/local/bin/pip3.10 config set global.trusted-hos...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `gnu`

```
# https://github.com/llvm/llvm-project/issues/57276
RUN cp /usr/local/include/x86_64-unknown-linux-gnu/c++/v1/__config_site /usr/local/include/c++/v1

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `gold`

```
    cd /root && tar xf binutils-2.41.tar.xz && cd binutils-2.41 \
    && ./configure --enable-gold \
    && make -j && make install-strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `gperftools`

```

# Install gperftools-2.15
RUN --mount=type=bind,source=gperftools-2.15.tar.gz,target=/root/gperftools-2.15.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `graphviz`

```
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz\
    && yum clean all \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## H

### `host`

```

RUN /usr/local/bin/pip3.10 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/local/bin/pip3.10 config set global.trusted-hos...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `how`

```
RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup/...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `https`

```
RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup/...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## I

### `Install`

```

# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `image`

```

# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `include`

```
# https://github.com/llvm/llvm-project/issues/57276
RUN cp /usr/local/include/x86_64-unknown-linux-gnu/c++/v1/__config_site /usr/local/include/c++/v1

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `incompatible`

```
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-proje...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `index`

```

RUN /usr/local/bin/pip3.10 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/local/bin/pip3.10 config set global.trusted-hos...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `infinity`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `initial`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `initialization`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `input`

```
# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering a...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `install`

```

RUN yum -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `installing`

```
# "OpenSSL 1.1.x is not fully source compatible with OpenSSL 1.0.2." refers to https://github.com/openssl/openssl/issues/9772.
# This means installing...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `iproute2`

```

# Install iproute2
RUN --mount=type=bind,source=iproute2-6.9.0.tar.gz,target=/root/iproute2-6.9.0.tar.gz \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `iptables`

```

RUN yum install -y sudo bridge-utils iptables

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `issue`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `issues`

```
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# Refers to https://github.c...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## J

### `j16`

```
        --disable-multilib --with-pic \
    && make -j16 && make install-strip \
    && cd /root && rm -rf build-gcc && rm -rf gcc-13.2.0 \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `jemalloc`

```

# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## K

### `Known`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## L

### `LIBRARY_PATH`

```

ENV LIBRARY_PATH=/usr/local/lib:/usr/local/lib64

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `LZ4_ROOT`

```

ENV CC=clang CXX=clang++ LZ4_ROOT=/usr/local

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `languages`

```
    && cd /root && mkdir build-gcc && cd build-gcc \
    && ../gcc-13.2.0/configure --enable-languages=c,c++ \
        --disable-multilib --with-pic \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `ldconfig`

```
    && ./configure && make -j && make install \
    && ldconfig && cd /root && rm -rf bison-3.8.2

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `lib`

```
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz\
    && yum clean all \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `lib64`

```
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib64' >> /etc/ld.so.conf.d/local.conf

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `libbacktrace`

```

# Install libbacktrace
RUN --mount=type=bind,source=libbacktrace-master.zip,target=/root/libbacktrace-master.zip \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `libcxx`

```
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi;libunwind" \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `libcxxabi`

```
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi;libunwind" \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `libdl`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `libevent`

```

# Install libevent-2.1.12
RUN --mount=type=bind,source=libevent-2.1.12-stable.tar.gz,target=/root/libevent-2.1.12-stable.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `libffi`

```
# TODO: failed to build ncurses 5.4, 5.7, 5.9
RUN yum install -y gdbm-devel sqlite-devel xz-devel libffi-devel libuuid-devel bzip2-devel readline-deve...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `libpcap`

```

RUN yum -y install expat-static perl-core libpcap-devel \
    && yum clean all
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `libtool`

```
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz\
    && yum clean all \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `libunwind`

```
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler-rt;libcxx;libcxxabi;libunwind" \
        ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `libuuid`

```
# TODO: failed to build ncurses 5.4, 5.7, 5.9
RUN yum install -y gdbm-devel sqlite-devel xz-devel libffi-devel libuuid-devel bzip2-devel readline-deve...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `link_pool`

```
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=link_pool=3 \
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `linked`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `linker`

```
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-proje...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `linux`

```
# Install cmake-3.31.7
RUN --mount=type=bind,source=cmake-3.31.7-linux-x86_64.tar.gz,target=/root/cmake-3.31.7-linux-x86_64.tar.gz \
    cd /root && t...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `lld`

```
# Install clang-18.1.8
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `lldb`

```
        -DGCC_INSTALL_PREFIX=/usr/local \
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `llvm`

```
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-project-18.1.8.src.tar.xz,target=/root/llvm-project-18.1.8.s...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `local`

```
    && yum clean all \
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib64' >> /etc/ld.so.conf.d/local.conf
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `lz4`

```

# Install lz4-1.10.0
RUN --mount=type=bind,source=lz4-1.10.0.tar.gz,target=/root/lz4-1.10.0.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## M

### `make`

```

RUN yum -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `mallctl`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `master`

```
# Install libbacktrace
RUN --mount=type=bind,source=libbacktrace-master.zip,target=/root/libbacktrace-master.zip \
    cd /root && unzip libbacktrace-...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `may`

```
# "OpenSSL 1.1.x is not fully source compatible with OpenSSL 1.0.2." refers to https://github.com/openssl/openssl/issues/9772.
# This means installing...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `means`

```
# "OpenSSL 1.1.x is not fully source compatible with OpenSSL 1.0.2." refers to https://github.com/openssl/openssl/issues/9772.
# This means installing...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `minor`

```

# We need build a wheel for each supported Python minor version. Refers to https://github.com/wjakob/nanobind/pull/561.
# Install Python 3.10
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `mirrors`

```

RUN /usr/local/bin/pip3.10 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/local/bin/pip3.10 config set global.trusted-hos...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `mkdir`

```
    && cd gcc-13.2.0 && ./contrib/download_prerequisites \
    && cd /root && mkdir build-gcc && cd build-gcc \
    && ../gcc-13.2.0/configure --enabl...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `module`

```
# OpenSSL
# pyhton 3.6+ ssl module requires openssl 1.1.1+
# "OpenSSL 1.1.x is not fully source compatible with OpenSSL 1.0.2." refers to https://gith...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `modules`

```

# packages need by python optional modules: _dbm _gdbm _lzma _sqlite3 _tkinter _uuid
# Too old: ncurses-devel sqlite-devel
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `mount`

```
# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
    cd /root && tar xf bison-3.8.2.tar.xz && c...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `multilib`

```
    && ../gcc-13.2.0/configure --enable-languages=c,c++ \
        --disable-multilib --with-pic \
    && make -j16 && make install-strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `musl`

```

# download https://github.com/risinglightdb/sqllogictest-rs/releases/download/v0.28.2/sqllogictest-bin-v0.28.2-x86_64-unknown-linux-musl.tar.gz
RUN -...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## N

### `NOTICE`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `Ninja`

```
    && cd llvm-project-18.1.8.src && mkdir build && cd build \
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=lin...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `nanobind`

```

# We need build a wheel for each supported Python minor version. Refers to https://github.com/wjakob/nanobind/pull/561.
# Install Python 3.10
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `ncurses`

```
# packages need by python optional modules: _dbm _gdbm _lzma _sqlite3 _tkinter _uuid
# Too old: ncurses-devel sqlite-devel
# TODO: failed to build ncu...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `need`

```

# packages need by python optional modules: _dbm _gdbm _lzma _sqlite3 _tkinter _uuid
# Too old: ncurses-devel sqlite-devel
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `ninja`

```

# Install ninja-1.12.1
RUN --mount=type=bind,source=ninja-linux.zip,target=/root/ninja-linux.zip \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `not`

```
# pyhton 3.6+ ssl module requires openssl 1.1.1+
# "OpenSSL 1.1.x is not fully source compatible with OpenSSL 1.0.2." refers to https://github.com/ope...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## O

### `OFF`

```
    && cd boost-1.86.0 && mkdir build && cd build \
    && cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DBUILD_SHARED_LIBS=OFF -DBOOST_ENABLE_PYTHON=OF...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `Off`

```
    && cd build \
    && cmake -DCMAKE_BUILD_TYPE=Release -DFAT_RUNTIME=Off ..  \
    && make -j 12 install \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `OpenSSL`

```

# OpenSSL
# pyhton 3.6+ ssl module requires openssl 1.1.1+
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `old`

```
    cd /root && tar xf binutils-2.41.tar.xz && cd binutils-2.41 \
    && ./configure --enable-gold \
    && make -j && make install-strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `openssl`

```
RUN yum -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 t...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `openssl11`

```
    cd /root && tar xzf openssl-1.1.1w.tar.gz \
    && cd openssl-1.1.1w && ./config --prefix=/usr/local/openssl11 --openssldir=/usr/local/openssl11 s...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `openssl30`

```
    cd /root && tar xzf openssl-3.0.15.tar.gz \
    && cd openssl-3.0.15 && ./config --prefix=/usr/local/openssl30 --openssldir=/usr/local/openssl30 s...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `openssldir`

```
    cd /root && tar xzf openssl-1.1.1w.tar.gz \
    && cd openssl-1.1.1w && ./config --prefix=/usr/local/openssl11 --openssldir=/usr/local/openssl11 s...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `optional`

```

# packages need by python optional modules: _dbm _gdbm _lzma _sqlite3 _tkinter _uuid
# Too old: ncurses-devel sqlite-devel
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `out`

```
    cd /root && tar xf v1.1.0.tar.gz \
    && cd brotli-1.1.0 && mkdir out && cd out && cmake -DCMAKE_BUILD_TYPE=Release .. && cmake --build . --confi...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## P

### `PATH`

```

ENV LIBRARY_PATH=/usr/local/lib:/usr/local/lib64

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `Python`

```

# We need build a wheel for each supported Python minor version. Refers to https://github.com/wjakob/nanobind/pull/561.
# Install Python 3.10
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `packages`

```

# packages need by python optional modules: _dbm _gdbm _lzma _sqlite3 _tkinter _uuid
# Too old: ncurses-devel sqlite-devel
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `patchelf`

```
# Install tools for building and uploading a python wheel.
RUN /usr/local/bin/pip3.10 install wheel auditwheel patchelf twine

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `perl`

```

RUN yum -y install expat-static perl-core libpcap-devel \
    && yum clean all
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `pic`

```
    && ../gcc-13.2.0/configure --enable-languages=c,c++ \
        --disable-multilib --with-pic \
    && make -j16 && make install-strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `pip3`

```

RUN /usr/local/bin/pip3.10 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/local/bin/pip3.10 config set global.trusted-hos...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `pluginconf`

```

RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `postgresql`

```
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz\
    && yum clean all \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `prefix`

```
    cd /root && tar xzf openssl-1.1.1w.tar.gz \
    && cd openssl-1.1.1w && ./config --prefix=/usr/local/openssl11 --openssldir=/usr/local/openssl11 s...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `prof`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `project`

```
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-project-18.1.8.src.tar.xz,target=/root/llvm-project-18.1.8.s...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `pull`

```

# We need build a wheel for each supported Python minor version. Refers to https://github.com/wjakob/nanobind/pull/561.
# Install Python 3.10
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `pyhton`

```
# OpenSSL
# pyhton 3.6+ ssl module requires openssl 1.1.1+
# "OpenSSL 1.1.x is not fully source compatible with OpenSSL 1.0.2." refers to https://gith...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `pypi`

```

RUN /usr/local/bin/pip3.10 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/local/bin/pip3.10 config set global.trusted-hos...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `python`

```
RUN yum -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 t...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `python3`

```
RUN yum -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 t...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## R

### `RUN`

```

RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `Refers`

```
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# Refers to https://github.c...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `Release`

```
    && cd llvm-project-18.1.8.src && mkdir build && cd build \
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=lin...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `ragel`

```

# Install ragel
RUN --mount=type=bind,source=ragel-master.zip,target=/root/ragel-master.zip  \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `readline`

```
# TODO: failed to build ncurses 5.4, 5.7, 5.9
RUN yum install -y gdbm-devel sqlite-devel xz-devel libffi-devel libuuid-devel bzip2-devel readline-deve...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `refers`

```
# pyhton 3.6+ ssl module requires openssl 1.1.1+
# "OpenSSL 1.1.x is not fully source compatible with OpenSSL 1.0.2." refers to https://github.com/ope...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `releases`

```

# download https://github.com/risinglightdb/sqllogictest-rs/releases/download/v0.28.2/sqllogictest-bin-v0.28.2-x86_64-unknown-linux-musl.tar.gz
RUN -...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `repo`

```

RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `repos`

```

RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `requirements`

```
# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering a...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `requirements1`

```
# test requirements
RUN --mount=type=bind,source=python/test_cluster/requirements.txt,target=/root/requirements1.txt \
    cd /root \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `requires`

```
# OpenSSL
# pyhton 3.6+ ssl module requires openssl 1.1.1+
# "OpenSSL 1.1.x is not fully source compatible with OpenSSL 1.0.2." refers to https://gith...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `risinglightdb`

```

# download https://github.com/risinglightdb/sqllogictest-rs/releases/download/v0.28.2/sqllogictest-bin-v0.28.2-x86_64-unknown-linux-musl.tar.gz
RUN -...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `root`

```
# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
    cd /root && tar xf bison-3.8.2.tar.xz && c...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `rpath`

```
    cd /root && tar xJf Python-3.10.17.tar.xz \
    && cd Python-3.10.17 && ./configure --with-openssl=/usr/local/openssl11 --with-openssl-rpath=auto ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `rpm`

```
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz\
    && yum clean all \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## S

### `STRING`

```
    && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_JOB_POOLS:STRING=link_pool=3 \
        -DCMAKE_JOB_POOL_LINK:STRING=link_pool \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `Set`

```

# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `script`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `sed`

```

RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `seems`

```
# Add -DCLANG_DEFAULT_LINKER=lld to use lld by default
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-proje...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `server`

```
RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup/...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `set`

```
RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup/...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `setup`

```
RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup/...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `share`

```
    && cp -rf cmake-3.31.7-linux-x86_64/bin/* /usr/local/bin \
    && cp -rf cmake-3.31.7-linux-x86_64/share/* /usr/local/share \
    && rm -rf cmake-...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `shared`

```
    cd /root && tar xzf openssl-1.1.1w.tar.gz \
    && cd openssl-1.1.1w && ./config --prefix=/usr/local/openssl11 --openssldir=/usr/local/openssl11 s...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `shell`

```

# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `simple`

```

RUN /usr/local/bin/pip3.10 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/local/bin/pip3.10 config set global.trusted-hos...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `sleep`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `source`

```
# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
    cd /root && tar xf bison-3.8.2.tar.xz && c...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `sqlite`

```

# packages need by python optional modules: _dbm _gdbm _lzma _sqlite3 _tkinter _uuid
# Too old: ncurses-devel sqlite-devel
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `sqllogictest`

```

# download https://github.com/risinglightdb/sqllogictest-rs/releases/download/v0.28.2/sqllogictest-bin-v0.28.2-x86_64-unknown-linux-musl.tar.gz
RUN -...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `src`

```
# infinity seems to be incompatible with the lld linker
RUN --mount=type=bind,source=llvm-project-18.1.8.src.tar.xz,target=/root/llvm-project-18.1.8.s...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `ssl`

```
RUN yum -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 t...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `stable`

```
# Install libevent-2.1.12
RUN --mount=type=bind,source=libevent-2.1.12-stable.tar.gz,target=/root/libevent-2.1.12-stable.tar.gz  \
    cd /root && tar...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `static`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `staticly`

```
# Install jemalloc-5.3.0
# Known issue: Composition of `-fsanitize=address`, staticly linked jemalloc and `mallctl` cause crash at initialization.
# R...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `strip`

```
    && ./configure --enable-gold \
    && make -j && make install-strip \
    && ldconfig && cd /root && rm -rf binutils-2.41
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `sudo`

```

RUN yum install -y sudo bridge-utils iptables

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `supported`

```

# We need build a wheel for each supported Python minor version. Refers to https://github.com/wjakob/nanobind/pull/561.
# Install Python 3.10
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## T

### `TODO`

```
# Too old: ncurses-devel sqlite-devel
# TODO: failed to build ncurses 5.4, 5.7, 5.9
RUN yum install -y gdbm-devel sqlite-devel xz-devel libffi-devel l...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `This`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `Too`

```
# packages need by python optional modules: _dbm _gdbm _lzma _sqlite3 _tkinter _uuid
# Too old: ncurses-devel sqlite-devel
# TODO: failed to build ncu...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `tar`

```
# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
    cd /root && tar xf bison-3.8.2.tar.xz && c...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `target`

```
# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
    cd /root && tar xf bison-3.8.2.tar.xz && c...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `test`

```

RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `test_cluster`

```
# test requirements
RUN --mount=type=bind,source=python/test_cluster/requirements.txt,target=/root/requirements1.txt \
    cd /root \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `tgz`

```
#     cd /root && sh get-docker.sh
RUN --mount=type=bind,source=docker-27.3.1.tgz,target=/root/docker-27.3.1.tgz \
    cd /root \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `that`

```

# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `the`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `this`

```

# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `thrift`

```

# Install thrift 0.22.0
RUN --mount=type=bind,source=thrift-0.22.0.tar.gz,target=/root/thrift-0.22.0.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `tls`

```
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd jemalloc-5.3.0 && CFLAGS="-fPIC" CXXFLAGS="-fPIC" ./configure --enable-static --disable-lib...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `tmp`

```
RUN --mount=type=bind,source=sqllogictest-bin-v0.28.2-x86_64-unknown-linux-musl.tar.gz,target=/root/sqllogictest-bin-v0.28.2-x86_64-unknown-linux-musl...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `tools`

```
        -DGCC_INSTALL_PREFIX=/usr/local \
        -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld;lldb" \
        -DLLVM_ENABLE_RUNTIMES="compiler...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `tree`

```
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz\
    && yum clean all \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `true`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `trusted`

```

RUN /usr/local/bin/pip3.10 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/local/bin/pip3.10 config set global.trusted-hos...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `twine`

```
# Install tools for building and uploading a python wheel.
RUN /usr/local/bin/pip3.10 install wheel auditwheel patchelf twine

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `txt`

```
# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering a...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `type`

```
# Install bison-3.8.2
RUN --mount=type=bind,source=bison-3.8.2.tar.xz,target=/root/bison-3.8.2.tar.xz \
    cd /root && tar xf bison-3.8.2.tar.xz && c...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## U

### `unknown`

```

# download https://github.com/risinglightdb/sqllogictest-rs/releases/download/v0.28.2/sqllogictest-bin-v0.28.2-x86_64-unknown-linux-musl.tar.gz
RUN -...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `unzip`

```
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz\
    && yum clean all \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `uploading`

```

# Install tools for building and uploading a python wheel.
RUN /usr/local/bin/pip3.10 install wheel auditwheel patchelf twine
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `url`

```

RUN /usr/local/bin/pip3.10 config set global.index-url https://mirrors.aliyun.com/pypi/simple && /usr/local/bin/pip3.10 config set global.trusted-hos...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `use`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `using`

```
# Install Docker
# https://docs.docker.com/engine/install/centos/#install-using-the-convenience-script
# RUN --mount=type=bind,source=get-docker.sh,ta...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `usr`

```
    && yum clean all \
    && echo '/usr/local/lib' >> /etc/ld.so.conf.d/local.conf \
    && echo '/usr/local/lib64' >> /etc/ld.so.conf.d/local.conf
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `utils`

```

# Install binutils-2.41
# Failed to build binutils-2.42
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## V

### `vault`

```
# https://www.getpagespeed.com/server-setup/how-to-fix-yum-after-centos-6-went-eol
COPY centos7-vault.repo /etc/yum.repos.d/

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `vectorscan`

```

# Install vectorscan
RUN --mount=type=bind,source=vectorscan-master.zip,target=/root/vectorscan-master.zip \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `venv`

```
# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering a...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `venv310`

```
# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering a...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `version`

```

# We need build a wheel for each supported Python minor version. Refers to https://github.com/wjakob/nanobind/pull/561.
# Install Python 3.10
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `vim`

```

RUN yum -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `virtual`

```

# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## W

### `went`

```
RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup/...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `wget`

```

RUN yum -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `wheel`

```

# We need build a wheel for each supported Python minor version. Refers to https://github.com/wjakob/nanobind/pull/561.
# Install Python 3.10
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `when`

```

# Create a python virtual environment for each python version. Set PATH so that the shell activate a virtual environment automatically when entering ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `which`

```

RUN yum -y install git make wget which vim file gcc-c++ \
        python3 python3-devel gettext-devel openssl-devel \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `while`

```

ENTRYPOINT [ "bash", "-c", "while true; do sleep 60; done"]

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `with`

```
    && ../gcc-13.2.0/configure --enable-languages=c,c++ \
        --disable-multilib --with-pic \
    && make -j16 && make install-strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `wjakob`

```

# We need build a wheel for each supported Python minor version. Refers to https://github.com/wjakob/nanobind/pull/561.
# Install Python 3.10
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `www`

```
RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup/...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## X

### `X86`

```
        -DLIBCXXABI_USE_LLVM_UNWINDER=ON \
        -DLLVM_TARGETS_TO_BUILD=X86 ../llvm \
    && ninja install/strip \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `x86_64`

```
# Install cmake-3.31.7
RUN --mount=type=bind,source=cmake-3.31.7-linux-x86_64.tar.gz,target=/root/cmake-3.31.7-linux-x86_64.tar.gz \
    cd /root && t...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `xjf`

```
RUN --mount=type=bind,source=jemalloc-5.3.0.tar.bz2,target=/root/jemalloc-5.3.0.tar.bz2  \
    cd /root && tar xjf jemalloc-5.3.0.tar.bz2 \
    && cd ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `xzf`

```
RUN --mount=type=bind,source=gperftools-2.15.tar.gz,target=/root/gperftools-2.15.tar.gz  \
    cd /root && tar xzf gperftools-2.15.tar.gz \
    && cd ...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## Y

### `You`

```
# NOTICE: This Dockerfile depends on BuildKit
# NOTICE: You can use the download_deps_infinity_builder_centos7.sh script to download dependencies.

```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `yum`

```

RUN rm -f /etc/yum.repos.d/* && sed -i 's/^enabled=1/enabled=0/' /etc/yum/pluginconf.d/fastestmirror.conf
# https://www.getpagespeed.com/server-setup...
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## Z

### `zip`

```
        python3 python3-devel gettext-devel openssl-devel \
        unzip bzip2 libtool m4 tree rpm-build postgresql graphviz\
    && yum clean all \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `zlib`

```

# Install zlib-1.3.1
RUN --mount=type=bind,source=zlib-1.3.1.tar.gz,target=/root/zlib-1.3.1.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `zstd`

```

# Install zstd-1.5.7
RUN --mount=type=bind,source=zstd-1.5.7.tar.gz,target=/root/zstd-1.5.7.tar.gz  \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `zxf`

```
cd /root \
&& tar -zxf iproute2-6.9.0.tar.gz && cd iproute2-6.9.0 \
&& ./configure --prefix=/usr/local/iproute2 \
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


## _

### `_dbm`

```

# packages need by python optional modules: _dbm _gdbm _lzma _sqlite3 _tkinter _uuid
# Too old: ncurses-devel sqlite-devel
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `_gdbm`

```

# packages need by python optional modules: _dbm _gdbm _lzma _sqlite3 _tkinter _uuid
# Too old: ncurses-devel sqlite-devel
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `_lzma`

```

# packages need by python optional modules: _dbm _gdbm _lzma _sqlite3 _tkinter _uuid
# Too old: ncurses-devel sqlite-devel
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `_sqlite3`

```

# packages need by python optional modules: _dbm _gdbm _lzma _sqlite3 _tkinter _uuid
# Too old: ncurses-devel sqlite-devel
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `_tkinter`

```

# packages need by python optional modules: _dbm _gdbm _lzma _sqlite3 _tkinter _uuid
# Too old: ncurses-devel sqlite-devel
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)

### `_uuid`

```

# packages need by python optional modules: _dbm _gdbm _lzma _sqlite3 _tkinter _uuid
# Too old: ncurses-devel sqlite-devel
```

[↑ Back to docs](Dockerfile_infinity_builder_centos7_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
