# Keywords Index: Dockerfile_infinity

**Source:** `scripts/Dockerfile_infinity`
**Total Keywords:** 71

---


## A

### `APT`

```
    rm -f /etc/apt/apt.conf.d/docker-clean && \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache && \
  ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `apt`

```

RUN --mount=type=cache,id=infinity_apt,target=/var/cache/apt,sharing=locked \
    if [ "$NEED_MIRROR" == "1" ]; then \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `archive`

```
    if [ "$NEED_MIRROR" == "1" ]; then \
        sed -i 's|http://archive.ubuntu.com|https://mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list; \
...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `are`

```
# https://docs.docker.com/reference/dockerfile/#copy
# If <src> is a directory, the entire contents of the directory are copied, including filesystem ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## B

### `Binary`

```
    rm -f /etc/apt/apt.conf.d/docker-clean && \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache && \
  ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `bin`

```
# The directory itself isn't copied, only its contents.
COPY cmake-build-reldeb/src/infinity /usr/bin

```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `build`

```
# The directory itself isn't copied, only its contents.
COPY cmake-build-reldeb/src/infinity /usr/bin

```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## C

### `COPY`

```
# The directory itself isn't copied, only its contents.
COPY cmake-build-reldeb/src/infinity /usr/bin

```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `cache`

```

RUN --mount=type=cache,id=infinity_apt,target=/var/cache/apt,sharing=locked \
    if [ "$NEED_MIRROR" == "1" ]; then \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `certificates`

```
    apt update && \
    apt --no-install-recommends install -y ca-certificates && \
    apt update && \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `chmod`

```
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache && \
    chmod 1777 /tmp && \
    apt update && \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `clean`

```
    fi; \
    rm -f /etc/apt/apt.conf.d/docker-clean && \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cac...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `cmake`

```
# The directory itself isn't copied, only its contents.
COPY cmake-build-reldeb/src/infinity /usr/bin

```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `com`

```
    if [ "$NEED_MIRROR" == "1" ]; then \
        sed -i 's|http://archive.ubuntu.com|https://mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list; \
...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `conf`

```
    fi; \
    rm -f /etc/apt/apt.conf.d/docker-clean && \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cac...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `contents`

```
# https://docs.docker.com/reference/dockerfile/#copy
# If <src> is a directory, the entire contents of the directory are copied, including filesystem ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `copied`

```
# https://docs.docker.com/reference/dockerfile/#copy
# If <src> is a directory, the entire contents of the directory are copied, including filesystem ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `copy`

```

# https://docs.docker.com/reference/dockerfile/#copy
# If <src> is a directory, the entire contents of the directory are copied, including filesystem...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `curl`

```
    apt update && \
    apt install -y curl

```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## D

### `Downloaded`

```
    rm -f /etc/apt/apt.conf.d/docker-clean && \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache && \
  ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `directory`

```
# https://docs.docker.com/reference/dockerfile/#copy
# If <src> is a directory, the entire contents of the directory are copied, including filesystem ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `docker`

```
    fi; \
    rm -f /etc/apt/apt.conf.d/docker-clean && \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cac...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `dockerfile`

```

# https://docs.docker.com/reference/dockerfile/#copy
# If <src> is a directory, the entire contents of the directory are copied, including filesystem...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `docs`

```

# https://docs.docker.com/reference/dockerfile/#copy
# If <src> is a directory, the entire contents of the directory are copied, including filesystem...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## E

### `ENTRYPOINT`

```

ENTRYPOINT ["/usr/bin/infinity"]

```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `echo`

```
    rm -f /etc/apt/apt.conf.d/docker-clean && \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache && \
  ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `edu`

```
    if [ "$NEED_MIRROR" == "1" ]; then \
        sed -i 's|http://archive.ubuntu.com|https://mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list; \
...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `entire`

```
# https://docs.docker.com/reference/dockerfile/#copy
# If <src> is a directory, the entire contents of the directory are copied, including filesystem ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `etc`

```
    if [ "$NEED_MIRROR" == "1" ]; then \
        sed -i 's|http://archive.ubuntu.com|https://mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list; \
...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## F

### `FROM`

```
FROM ubuntu:22.04

```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `filesystem`

```
# https://docs.docker.com/reference/dockerfile/#copy
# If <src> is a directory, the entire contents of the directory are copied, including filesystem ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## H

### `http`

```
    if [ "$NEED_MIRROR" == "1" ]; then \
        sed -i 's|http://archive.ubuntu.com|https://mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list; \
...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `https`

```
    if [ "$NEED_MIRROR" == "1" ]; then \
        sed -i 's|http://archive.ubuntu.com|https://mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list; \
...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## I

### `including`

```
# https://docs.docker.com/reference/dockerfile/#copy
# If <src> is a directory, the entire contents of the directory are copied, including filesystem ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `infinity`

```

RUN --mount=type=cache,id=infinity_apt,target=/var/cache/apt,sharing=locked \
    if [ "$NEED_MIRROR" == "1" ]; then \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `infinity_apt`

```

RUN --mount=type=cache,id=infinity_apt,target=/var/cache/apt,sharing=locked \
    if [ "$NEED_MIRROR" == "1" ]; then \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `install`

```
    apt update && \
    apt --no-install-recommends install -y ca-certificates && \
    apt update && \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `isn`

```
# If <src> is a directory, the entire contents of the directory are copied, including filesystem metadata.
# The directory itself isn't copied, only i...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `its`

```
# If <src> is a directory, the entire contents of the directory are copied, including filesystem metadata.
# The directory itself isn't copied, only i...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `itself`

```
# If <src> is a directory, the entire contents of the directory are copied, including filesystem metadata.
# The directory itself isn't copied, only i...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## K

### `Keep`

```
    rm -f /etc/apt/apt.conf.d/docker-clean && \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache && \
  ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `keep`

```
    rm -f /etc/apt/apt.conf.d/docker-clean && \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache && \
  ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## L

### `list`

```
    if [ "$NEED_MIRROR" == "1" ]; then \
        sed -i 's|http://archive.ubuntu.com|https://mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list; \
...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `locked`

```

RUN --mount=type=cache,id=infinity_apt,target=/var/cache/apt,sharing=locked \
    if [ "$NEED_MIRROR" == "1" ]; then \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## M

### `metadata`

```
# https://docs.docker.com/reference/dockerfile/#copy
# If <src> is a directory, the entire contents of the directory are copied, including filesystem ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `mirrors`

```
    if [ "$NEED_MIRROR" == "1" ]; then \
        sed -i 's|http://archive.ubuntu.com|https://mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list; \
...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `mount`

```

RUN --mount=type=cache,id=infinity_apt,target=/var/cache/apt,sharing=locked \
    if [ "$NEED_MIRROR" == "1" ]; then \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## N

### `NEED_MIRROR`

```
RUN --mount=type=cache,id=infinity_apt,target=/var/cache/apt,sharing=locked \
    if [ "$NEED_MIRROR" == "1" ]; then \
        sed -i 's|http://archiv...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## O

### `only`

```
# If <src> is a directory, the entire contents of the directory are copied, including filesystem metadata.
# The directory itself isn't copied, only i...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## P

### `Packages`

```
    rm -f /etc/apt/apt.conf.d/docker-clean && \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache && \
  ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## R

### `RUN`

```

RUN --mount=type=cache,id=infinity_apt,target=/var/cache/apt,sharing=locked \
    if [ "$NEED_MIRROR" == "1" ]; then \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `recommends`

```
    apt update && \
    apt --no-install-recommends install -y ca-certificates && \
    apt update && \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `reference`

```

# https://docs.docker.com/reference/dockerfile/#copy
# If <src> is a directory, the entire contents of the directory are copied, including filesystem...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `reldeb`

```
# The directory itself isn't copied, only its contents.
COPY cmake-build-reldeb/src/infinity /usr/bin

```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## S

### `sed`

```
    if [ "$NEED_MIRROR" == "1" ]; then \
        sed -i 's|http://archive.ubuntu.com|https://mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list; \
...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `sharing`

```

RUN --mount=type=cache,id=infinity_apt,target=/var/cache/apt,sharing=locked \
    if [ "$NEED_MIRROR" == "1" ]; then \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `sources`

```
    if [ "$NEED_MIRROR" == "1" ]; then \
        sed -i 's|http://archive.ubuntu.com|https://mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list; \
...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `src`

```
# https://docs.docker.com/reference/dockerfile/#copy
# If <src> is a directory, the entire contents of the directory are copied, including filesystem ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## T

### `The`

```
# If <src> is a directory, the entire contents of the directory are copied, including filesystem metadata.
# The directory itself isn't copied, only i...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `target`

```

RUN --mount=type=cache,id=infinity_apt,target=/var/cache/apt,sharing=locked \
    if [ "$NEED_MIRROR" == "1" ]; then \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `the`

```
RUN --mount=type=cache,id=infinity_apt,target=/var/cache/apt,sharing=locked \
    if [ "$NEED_MIRROR" == "1" ]; then \
        sed -i 's|http://archiv...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `then`

```
RUN --mount=type=cache,id=infinity_apt,target=/var/cache/apt,sharing=locked \
    if [ "$NEED_MIRROR" == "1" ]; then \
        sed -i 's|http://archiv...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `tmp`

```
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache && \
    chmod 1777 /tmp && \
    apt update && \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `true`

```
    rm -f /etc/apt/apt.conf.d/docker-clean && \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache && \
  ...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `tsinghua`

```
    if [ "$NEED_MIRROR" == "1" ]; then \
        sed -i 's|http://archive.ubuntu.com|https://mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list; \
...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `tuna`

```
    if [ "$NEED_MIRROR" == "1" ]; then \
        sed -i 's|http://archive.ubuntu.com|https://mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list; \
...
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `type`

```

RUN --mount=type=cache,id=infinity_apt,target=/var/cache/apt,sharing=locked \
    if [ "$NEED_MIRROR" == "1" ]; then \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## U

### `ubuntu`

```
FROM ubuntu:22.04

```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `update`

```
    chmod 1777 /tmp && \
    apt update && \
    apt --no-install-recommends install -y ca-certificates && \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)

### `usr`

```
# The directory itself isn't copied, only its contents.
COPY cmake-build-reldeb/src/infinity /usr/bin

```

[↑ Back to docs](Dockerfile_infinity_docs.md)


## V

### `var`

```

RUN --mount=type=cache,id=infinity_apt,target=/var/cache/apt,sharing=locked \
    if [ "$NEED_MIRROR" == "1" ]; then \
```

[↑ Back to docs](Dockerfile_infinity_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
