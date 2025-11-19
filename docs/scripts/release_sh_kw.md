# Keywords Index: release.sh

**Source:** `scripts/release.sh`
**Total Keywords:** 148

---


## A

### `admin`

```
# - http/https proxy to speedup `docker push`
# - MY_GH_TOKEN (the github token shall be granted the admin permission)
# - DOCKERHUB_TOKEN (the hub.do...
```

[↑ Back to docs](release_sh_docs.md)

### `already`

```
    gh auth login --with-token <<< $MY_GH_TOKEN
    # Check if the release already exists
    if gh release view $RELEASE_TAG > /dev/null 2>&1; then
```

[↑ Back to docs](release_sh_docs.md)

### `amd64`

```
    fi
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelW...
```

[↑ Back to docs](release_sh_docs.md)

### `and`

```

# Publish a release onto github, docker hub and pypi.

```

[↑ Back to docs](release_sh_docs.md)

### `api`

```
# - DOCKERHUB_TOKEN (the hub.docker.com token shall be granted the read/write/delete permission)
# - PYPI_API_TOKEN (the pypi api token)

```

[↑ Back to docs](release_sh_docs.md)

### `argument`

```

# Required CLI argument:
# - RELEASE_TAG
```

[↑ Back to docs](release_sh_docs.md)

### `auth`

```
function publish_github() {
    gh auth login --with-token <<< $MY_GH_TOKEN
    # Check if the release already exists
```

[↑ Back to docs](release_sh_docs.md)

### `awk`

```
GITHUB_SHA=$(git rev-parse HEAD)
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
RELEAS...
```

[↑ Back to docs](release_sh_docs.md)


## B

### `BUILDER_CONTAINER`

```
RELEASE_DATETIME=$(date --rfc-3339=seconds)
BUILDER_CONTAINER=infinity_build_ubuntu20_clang20
BUILDER_IMAGE=infiniflow/infinity_builder:ubuntu20_clang...
```

[↑ Back to docs](release_sh_docs.md)

### `BUILDER_IMAGE`

```
BUILDER_CONTAINER=infinity_build_ubuntu20_clang20
BUILDER_IMAGE=infiniflow/infinity_builder:ubuntu20_clang20
WORKSPACE="$(git rev-parse --show-topleve...
```

[↑ Back to docs](release_sh_docs.md)

### `bash`

```
#!/usr/bin/bash

```

[↑ Back to docs](release_sh_docs.md)

### `because`

```
    else
        echo "Skipping twine upload because $RELEASE_TAG is a prerelease."
    fi
```

[↑ Back to docs](release_sh_docs.md)

### `before`

```

# You need prepare following before execute this script:
# - http/https proxy to speedup `docker push`
```

[↑ Back to docs](release_sh_docs.md)

### `bin`

```
#!/usr/bin/bash

```

[↑ Back to docs](release_sh_docs.md)

### `boot`

```
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
        docker run -d --privileged --name $BUILDER_CONTAINER -e TZ=$TZ -v ...
```

[↑ Back to docs](release_sh_docs.md)

### `build`

```
RELEASE_DATETIME=$(date --rfc-3339=seconds)
BUILDER_CONTAINER=infinity_build_ubuntu20_clang20
BUILDER_IMAGE=infiniflow/infinity_builder:ubuntu20_clang...
```

[↑ Back to docs](release_sh_docs.md)


## C

### `CLI`

```

# Required CLI argument:
# - RELEASE_TAG
```

[↑ Back to docs](release_sh_docs.md)

### `Check`

```
    gh auth login --with-token <<< $MY_GH_TOKEN
    # Check if the release already exists
    if gh release view $RELEASE_TAG > /dev/null 2>&1; then
```

[↑ Back to docs](release_sh_docs.md)

### `cmake`

```
    fi
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelW...
```

[↑ Back to docs](release_sh_docs.md)

### `com`

```
# - MY_GH_TOKEN (the github token shall be granted the admin permission)
# - DOCKERHUB_TOKEN (the hub.docker.com token shall be granted the read/write...
```

[↑ Back to docs](release_sh_docs.md)

### `config`

```
    fi
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelW...
```

[↑ Back to docs](release_sh_docs.md)

### `cpack`

```
    docker exec $BUILDER_CONTAINER bash -c "cmake --build $WORKSPACE/cmake-build-reldeb --target infinity"
    docker exec $BUILDER_CONTAINER bash -c ...
```

[↑ Back to docs](release_sh_docs.md)

### `create`

```
    else
        gh release create $RELEASE_TAG --prerelease=$PRERELEASE
    fi
```

[↑ Back to docs](release_sh_docs.md)

### `created`

```
    fi
    gh release edit $RELEASE_TAG --notes "Release $RELEASE_TAG created from $GITHUB_SHA at $RELEASE_DATETIME"
    gh release upload $RELEASE_TA...
```

[↑ Back to docs](release_sh_docs.md)

### `creation`

```
    if gh release view $RELEASE_TAG > /dev/null 2>&1; then
        echo "Release $RELEASE_TAG already exists. Skipping creation."
    else
```

[↑ Back to docs](release_sh_docs.md)


## D

### `DCMAKE_BUILD_TYPE`

```
    fi
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelW...
```

[↑ Back to docs](release_sh_docs.md)

### `DCMAKE_VERBOSE_MAKEFILE`

```
    fi
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelW...
```

[↑ Back to docs](release_sh_docs.md)

### `DCPACK_DEBIAN_PACKAGE_ARCHITECTURE`

```
    fi
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelW...
```

[↑ Back to docs](release_sh_docs.md)

### `DCPACK_PACKAGE_VERSION`

```
    fi
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelW...
```

[↑ Back to docs](release_sh_docs.md)

### `DOCKERHUB_TOKEN`

```
# - MY_GH_TOKEN (the github token shall be granted the admin permission)
# - DOCKERHUB_TOKEN (the hub.docker.com token shall be granted the read/write...
```

[↑ Back to docs](release_sh_docs.md)

### `Dockerfile_infinity`

```
    docker exec $BUILDER_CONTAINER bash -c "cd $WORKSPACE/python/infinity_sdk && uv build"
    docker build -t infiniflow/infinity:${RELEASE_TAG} -f s...
```

[↑ Back to docs](release_sh_docs.md)

### `date`

```
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
RELEASE_DATETIME=$(date --rfc-3339=seco...
```

[↑ Back to docs](release_sh_docs.md)

### `deb`

```
    fi
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelW...
```

[↑ Back to docs](release_sh_docs.md)

### `delete`

```
# - MY_GH_TOKEN (the github token shall be granted the admin permission)
# - DOCKERHUB_TOKEN (the hub.docker.com token shall be granted the read/write...
```

[↑ Back to docs](release_sh_docs.md)

### `dev`

```
    # Check if the release already exists
    if gh release view $RELEASE_TAG > /dev/null 2>&1; then
        echo "Release $RELEASE_TAG already exists...
```

[↑ Back to docs](release_sh_docs.md)

### `directory`

```
    fi
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelW...
```

[↑ Back to docs](release_sh_docs.md)

### `docker`

```

# Publish a release onto github, docker hub and pypi.

```

[↑ Back to docs](release_sh_docs.md)


## E

### `echo`

```
    else
        echo "Skipping twine upload because $RELEASE_TAG is a prerelease."
    fi
```

[↑ Back to docs](release_sh_docs.md)

### `edit`

```
    fi
    gh release edit $RELEASE_TAG --notes "Release $RELEASE_TAG created from $GITHUB_SHA at $RELEASE_DATETIME"
    gh release upload $RELEASE_TA...
```

[↑ Back to docs](release_sh_docs.md)

### `else`

```
    PRERELEASE=false
else
    PRERELEASE=true
```

[↑ Back to docs](release_sh_docs.md)

### `etc`

```
GITHUB_SHA=$(git rev-parse HEAD)
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
RELEAS...
```

[↑ Back to docs](release_sh_docs.md)

### `euo`

```

set -euo pipefail
set -x
```

[↑ Back to docs](release_sh_docs.md)

### `exec`

```

# You need prepare following before execute this script:
# - http/https proxy to speedup `docker push`
```

[↑ Back to docs](release_sh_docs.md)

### `execute`

```

# You need prepare following before execute this script:
# - http/https proxy to speedup `docker push`
```

[↑ Back to docs](release_sh_docs.md)

### `exists`

```
    gh auth login --with-token <<< $MY_GH_TOKEN
    # Check if the release already exists
    if gh release view $RELEASE_TAG > /dev/null 2>&1; then
```

[↑ Back to docs](release_sh_docs.md)

### `exit`

```
GITHUB_SHA=$(git rev-parse HEAD)
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
RELEAS...
```

[↑ Back to docs](release_sh_docs.md)


## F

### `false`

```
if [[ "$RELEASE_TAG" =~ ^v ]]; then
    PRERELEASE=false
else
```

[↑ Back to docs](release_sh_docs.md)

### `fetch`

```
GITHUB_SHA=$(git rev-parse HEAD)
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
RELEAS...
```

[↑ Back to docs](release_sh_docs.md)

### `following`

```

# You need prepare following before execute this script:
# - http/https proxy to speedup `docker push`
```

[↑ Back to docs](release_sh_docs.md)

### `format`

```
function build() {
    if ! docker ps --format '{{.Names}}' | grep -qw "^$BUILDER_CONTAINER$"; then
        TZ=$(readlink -f /etc/localtime | awk -F '...
```

[↑ Back to docs](release_sh_docs.md)

### `from`

```
    fi
    gh release edit $RELEASE_TAG --notes "Release $RELEASE_TAG created from $GITHUB_SHA at $RELEASE_DATETIME"
    gh release upload $RELEASE_TA...
```

[↑ Back to docs](release_sh_docs.md)

### `function`

```

function git_retag() {
    git push $REMOTE_NAME :refs/tags/$RELEASE_TAG
```

[↑ Back to docs](release_sh_docs.md)


## G

### `GITHUB_SHA`

```
fi
GITHUB_SHA=$(git rev-parse HEAD)
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
```

[↑ Back to docs](release_sh_docs.md)

### `git`

```

# Publish a release onto github, docker hub and pypi.

```

[↑ Back to docs](release_sh_docs.md)

### `git_retag`

```

function git_retag() {
    git push $REMOTE_NAME :refs/tags/$RELEASE_TAG
```

[↑ Back to docs](release_sh_docs.md)

### `github`

```

# Publish a release onto github, docker hub and pypi.

```

[↑ Back to docs](release_sh_docs.md)

### `global`

```
    fi
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelW...
```

[↑ Back to docs](release_sh_docs.md)

### `granted`

```
# - http/https proxy to speedup `docker push`
# - MY_GH_TOKEN (the github token shall be granted the admin permission)
# - DOCKERHUB_TOKEN (the hub.do...
```

[↑ Back to docs](release_sh_docs.md)

### `grep`

```
function build() {
    if ! docker ps --format '{{.Names}}' | grep -qw "^$BUILDER_CONTAINER$"; then
        TZ=$(readlink -f /etc/localtime | awk -F '...
```

[↑ Back to docs](release_sh_docs.md)


## H

### `HEAD`

```
fi
GITHUB_SHA=$(git rev-parse HEAD)
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
```

[↑ Back to docs](release_sh_docs.md)

### `HOME`

```
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
        docker run -d --privileged --name $BUILDER_CONTAINER -e TZ=$TZ -v ...
```

[↑ Back to docs](release_sh_docs.md)

### `host`

```
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
        docker run -d --privileged --name $BUILDER_CONTAINER -e TZ=$TZ -v ...
```

[↑ Back to docs](release_sh_docs.md)

### `hostname`

```
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
        docker run -d --privileged --name $BUILDER_CONTAINER -e TZ=$TZ -v ...
```

[↑ Back to docs](release_sh_docs.md)

### `http`

```
# You need prepare following before execute this script:
# - http/https proxy to speedup `docker push`
# - MY_GH_TOKEN (the github token shall be gran...
```

[↑ Back to docs](release_sh_docs.md)

### `https`

```
# You need prepare following before execute this script:
# - http/https proxy to speedup `docker push`
# - MY_GH_TOKEN (the github token shall be gran...
```

[↑ Back to docs](release_sh_docs.md)

### `hub`

```

# Publish a release onto github, docker hub and pypi.

```

[↑ Back to docs](release_sh_docs.md)


## I

### `infiniflow`

```
GITHUB_SHA=$(git rev-parse HEAD)
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
RELEAS...
```

[↑ Back to docs](release_sh_docs.md)

### `infinity`

```
GITHUB_SHA=$(git rev-parse HEAD)
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
RELEAS...
```

[↑ Back to docs](release_sh_docs.md)

### `infinity_build_ubuntu20_clang20`

```
RELEASE_DATETIME=$(date --rfc-3339=seconds)
BUILDER_CONTAINER=infinity_build_ubuntu20_clang20
BUILDER_IMAGE=infiniflow/infinity_builder:ubuntu20_clang...
```

[↑ Back to docs](release_sh_docs.md)

### `infinity_builder`

```
BUILDER_CONTAINER=infinity_build_ubuntu20_clang20
BUILDER_IMAGE=infiniflow/infinity_builder:ubuntu20_clang20
WORKSPACE="$(git rev-parse --show-topleve...
```

[↑ Back to docs](release_sh_docs.md)

### `infinity_sdk`

```
    docker exec $BUILDER_CONTAINER bash -c "cd $WORKSPACE/cmake-build-reldeb && rm -f *.deb *.rpm *.gz && cpack"
    docker exec $BUILDER_CONTAINER ba...
```

[↑ Back to docs](release_sh_docs.md)


## L

### `localtime`

```
    if ! docker ps --format '{{.Names}}' | grep -qw "^$BUILDER_CONTAINER$"; then
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print...
```

[↑ Back to docs](release_sh_docs.md)

### `login`

```
function publish_github() {
    gh auth login --with-token <<< $MY_GH_TOKEN
    # Check if the release already exists
```

[↑ Back to docs](release_sh_docs.md)


## M

### `MY_GH_TOKEN`

```
# - http/https proxy to speedup `docker push`
# - MY_GH_TOKEN (the github token shall be granted the admin permission)
# - DOCKERHUB_TOKEN (the hub.do...
```

[↑ Back to docs](release_sh_docs.md)


## N

### `Names`

```
function build() {
    if ! docker ps --format '{{.Names}}' | grep -qw "^$BUILDER_CONTAINER$"; then
        TZ=$(readlink -f /etc/localtime | awk -F '...
```

[↑ Back to docs](release_sh_docs.md)

### `Ninja`

```
    fi
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelW...
```

[↑ Back to docs](release_sh_docs.md)

### `name`

```
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
        docker run -d --privileged --name $BUILDER_CONTAINER -e TZ=$TZ -v ...
```

[↑ Back to docs](release_sh_docs.md)

### `need`

```

# You need prepare following before execute this script:
# - http/https proxy to speedup `docker push`
```

[↑ Back to docs](release_sh_docs.md)

### `network`

```
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
        docker run -d --privileged --name $BUILDER_CONTAINER -e TZ=$TZ -v ...
```

[↑ Back to docs](release_sh_docs.md)

### `notes`

```
    fi
    gh release edit $RELEASE_TAG --notes "Release $RELEASE_TAG created from $GITHUB_SHA at $RELEASE_DATETIME"
    gh release upload $RELEASE_TA...
```

[↑ Back to docs](release_sh_docs.md)

### `null`

```
    # Check if the release already exists
    if gh release view $RELEASE_TAG > /dev/null 2>&1; then
        echo "Release $RELEASE_TAG already exists...
```

[↑ Back to docs](release_sh_docs.md)


## O

### `onto`

```

# Publish a release onto github, docker hub and pypi.

```

[↑ Back to docs](release_sh_docs.md)


## P

### `PRERELEASE`

```
if [[ "$RELEASE_TAG" =~ ^v ]]; then
    PRERELEASE=false
else
```

[↑ Back to docs](release_sh_docs.md)

### `PYPI_API_TOKEN`

```
# - DOCKERHUB_TOKEN (the hub.docker.com token shall be granted the read/write/delete permission)
# - PYPI_API_TOKEN (the pypi api token)

```

[↑ Back to docs](release_sh_docs.md)

### `Publish`

```

# Publish a release onto github, docker hub and pypi.

```

[↑ Back to docs](release_sh_docs.md)

### `parse`

```
fi
GITHUB_SHA=$(git rev-parse HEAD)
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
```

[↑ Back to docs](release_sh_docs.md)

### `password`

```
function publish_image() {
    docker login --username infiniflow --password-stdin <<< $DOCKERHUB_TOKEN
    docker push infiniflow/infinity:${RELEASE_...
```

[↑ Back to docs](release_sh_docs.md)

### `permission`

```
# - http/https proxy to speedup `docker push`
# - MY_GH_TOKEN (the github token shall be granted the admin permission)
# - DOCKERHUB_TOKEN (the hub.do...
```

[↑ Back to docs](release_sh_docs.md)

### `pipefail`

```

set -euo pipefail
set -x
```

[↑ Back to docs](release_sh_docs.md)

### `prepare`

```

# You need prepare following before execute this script:
# - http/https proxy to speedup `docker push`
```

[↑ Back to docs](release_sh_docs.md)

### `prerelease`

```
    else
        echo "Skipping twine upload because $RELEASE_TAG is a prerelease."
    fi
```

[↑ Back to docs](release_sh_docs.md)

### `print`

```
GITHUB_SHA=$(git rev-parse HEAD)
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
RELEAS...
```

[↑ Back to docs](release_sh_docs.md)

### `privileged`

```
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
        docker run -d --privileged --name $BUILDER_CONTAINER -e TZ=$TZ -v ...
```

[↑ Back to docs](release_sh_docs.md)

### `proxy`

```
# You need prepare following before execute this script:
# - http/https proxy to speedup `docker push`
# - MY_GH_TOKEN (the github token shall be gran...
```

[↑ Back to docs](release_sh_docs.md)

### `publish`

```

function publish_sdk() {
    if [[ "$PRERELEASE" == "false" ]]; then
```

[↑ Back to docs](release_sh_docs.md)

### `publish_github`

```

function publish_github() {
    gh auth login --with-token <<< $MY_GH_TOKEN
```

[↑ Back to docs](release_sh_docs.md)

### `publish_image`

```

function publish_image() {
    docker login --username infiniflow --password-stdin <<< $DOCKERHUB_TOKEN
```

[↑ Back to docs](release_sh_docs.md)

### `publish_sdk`

```

function publish_sdk() {
    if [[ "$PRERELEASE" == "false" ]]; then
```

[↑ Back to docs](release_sh_docs.md)

### `push`

```
# You need prepare following before execute this script:
# - http/https proxy to speedup `docker push`
# - MY_GH_TOKEN (the github token shall be gran...
```

[↑ Back to docs](release_sh_docs.md)

### `pypi`

```

# Publish a release onto github, docker hub and pypi.

```

[↑ Back to docs](release_sh_docs.md)

### `python`

```
    docker exec $BUILDER_CONTAINER bash -c "cd $WORKSPACE/cmake-build-reldeb && rm -f *.deb *.rpm *.gz && cpack"
    docker exec $BUILDER_CONTAINER ba...
```

[↑ Back to docs](release_sh_docs.md)


## R

### `RELEASE_DATETIME`

```
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
RELEASE_DATETIME=$(date --rfc-3339=seco...
```

[↑ Back to docs](release_sh_docs.md)

### `RELEASE_TAG`

```
# Required CLI argument:
# - RELEASE_TAG

```

[↑ Back to docs](release_sh_docs.md)

### `REMOTE_NAME`

```
GITHUB_SHA=$(git rev-parse HEAD)
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
RELEAS...
```

[↑ Back to docs](release_sh_docs.md)

### `RelWithDebInfo`

```
    fi
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelW...
```

[↑ Back to docs](release_sh_docs.md)

### `Release`

```
    if gh release view $RELEASE_TAG > /dev/null 2>&1; then
        echo "Release $RELEASE_TAG already exists. Skipping creation."
    else
```

[↑ Back to docs](release_sh_docs.md)

### `Required`

```

# Required CLI argument:
# - RELEASE_TAG
```

[↑ Back to docs](release_sh_docs.md)

### `read`

```
# - MY_GH_TOKEN (the github token shall be granted the admin permission)
# - DOCKERHUB_TOKEN (the hub.docker.com token shall be granted the read/write...
```

[↑ Back to docs](release_sh_docs.md)

### `readlink`

```
    if ! docker ps --format '{{.Names}}' | grep -qw "^$BUILDER_CONTAINER$"; then
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print...
```

[↑ Back to docs](release_sh_docs.md)

### `refs`

```
function git_retag() {
    git push $REMOTE_NAME :refs/tags/$RELEASE_TAG
    git tag -f $RELEASE_TAG HEAD
```

[↑ Back to docs](release_sh_docs.md)

### `reldeb`

```
    fi
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelW...
```

[↑ Back to docs](release_sh_docs.md)

### `release`

```

# Publish a release onto github, docker hub and pypi.

```

[↑ Back to docs](release_sh_docs.md)

### `remote`

```
GITHUB_SHA=$(git rev-parse HEAD)
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
RELEAS...
```

[↑ Back to docs](release_sh_docs.md)

### `rev`

```
fi
GITHUB_SHA=$(git rev-parse HEAD)
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
```

[↑ Back to docs](release_sh_docs.md)

### `rfc`

```
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
RELEASE_DATETIME=$(date --rfc-3339=seco...
```

[↑ Back to docs](release_sh_docs.md)

### `rpm`

```
    docker exec $BUILDER_CONTAINER bash -c "cmake --build $WORKSPACE/cmake-build-reldeb --target infinity"
    docker exec $BUILDER_CONTAINER bash -c ...
```

[↑ Back to docs](release_sh_docs.md)

### `run`

```
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
        docker run -d --privileged --name $BUILDER_CONTAINER -e TZ=$TZ -v ...
```

[↑ Back to docs](release_sh_docs.md)


## S

### `Skipping`

```
    else
        echo "Skipping twine upload because $RELEASE_TAG is a prerelease."
    fi
```

[↑ Back to docs](release_sh_docs.md)

### `safe`

```
    fi
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelW...
```

[↑ Back to docs](release_sh_docs.md)

### `script`

```

# You need prepare following before execute this script:
# - http/https proxy to speedup `docker push`
```

[↑ Back to docs](release_sh_docs.md)

### `scripts`

```
    docker exec $BUILDER_CONTAINER bash -c "cd $WORKSPACE/python/infinity_sdk && uv build"
    docker build -t infiniflow/infinity:${RELEASE_TAG} -f s...
```

[↑ Back to docs](release_sh_docs.md)

### `seconds`

```
REMOTE_NAME=$(git remote -v | awk '/github\.com[/:]infiniflow\/infinity/ && $3 == "(fetch)" {print $1; exit}')
RELEASE_DATETIME=$(date --rfc-3339=seco...
```

[↑ Back to docs](release_sh_docs.md)

### `set`

```

set -euo pipefail
set -x
```

[↑ Back to docs](release_sh_docs.md)

### `shall`

```
# - http/https proxy to speedup `docker push`
# - MY_GH_TOKEN (the github token shall be granted the admin permission)
# - DOCKERHUB_TOKEN (the hub.do...
```

[↑ Back to docs](release_sh_docs.md)

### `show`

```
BUILDER_IMAGE=infiniflow/infinity_builder:ubuntu20_clang20
WORKSPACE="$(git rev-parse --show-toplevel)"

```

[↑ Back to docs](release_sh_docs.md)

### `speedup`

```
# You need prepare following before execute this script:
# - http/https proxy to speedup `docker push`
# - MY_GH_TOKEN (the github token shall be gran...
```

[↑ Back to docs](release_sh_docs.md)

### `stdin`

```
function publish_image() {
    docker login --username infiniflow --password-stdin <<< $DOCKERHUB_TOKEN
    docker push infiniflow/infinity:${RELEASE_...
```

[↑ Back to docs](release_sh_docs.md)


## T

### `tag`

```

function git_retag() {
    git push $REMOTE_NAME :refs/tags/$RELEASE_TAG
```

[↑ Back to docs](release_sh_docs.md)

### `tags`

```
function git_retag() {
    git push $REMOTE_NAME :refs/tags/$RELEASE_TAG
    git tag -f $RELEASE_TAG HEAD
```

[↑ Back to docs](release_sh_docs.md)

### `tar`

```
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebI...
```

[↑ Back to docs](release_sh_docs.md)

### `target`

```
    docker exec $BUILDER_CONTAINER bash -c "git config --global safe.directory \"*\" && cd $WORKSPACE && cmake -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebI...
```

[↑ Back to docs](release_sh_docs.md)

### `the`

```
# - http/https proxy to speedup `docker push`
# - MY_GH_TOKEN (the github token shall be granted the admin permission)
# - DOCKERHUB_TOKEN (the hub.do...
```

[↑ Back to docs](release_sh_docs.md)

### `then`

```
RELEASE_TAG=$1
if [[ "$RELEASE_TAG" =~ ^v ]]; then
    PRERELEASE=false
```

[↑ Back to docs](release_sh_docs.md)

### `this`

```

# You need prepare following before execute this script:
# - http/https proxy to speedup `docker push`
```

[↑ Back to docs](release_sh_docs.md)

### `token`

```
# - http/https proxy to speedup `docker push`
# - MY_GH_TOKEN (the github token shall be granted the admin permission)
# - DOCKERHUB_TOKEN (the hub.do...
```

[↑ Back to docs](release_sh_docs.md)

### `toplevel`

```
BUILDER_IMAGE=infiniflow/infinity_builder:ubuntu20_clang20
WORKSPACE="$(git rev-parse --show-toplevel)"

```

[↑ Back to docs](release_sh_docs.md)

### `true`

```
else
    PRERELEASE=true
fi
```

[↑ Back to docs](release_sh_docs.md)

### `twine`

```
    else
        echo "Skipping twine upload because $RELEASE_TAG is a prerelease."
    fi
```

[↑ Back to docs](release_sh_docs.md)


## U

### `ubuntu20_clang20`

```
RELEASE_DATETIME=$(date --rfc-3339=seconds)
BUILDER_CONTAINER=infinity_build_ubuntu20_clang20
BUILDER_IMAGE=infiniflow/infinity_builder:ubuntu20_clang...
```

[↑ Back to docs](release_sh_docs.md)

### `upload`

```
    else
        echo "Skipping twine upload because $RELEASE_TAG is a prerelease."
    fi
```

[↑ Back to docs](release_sh_docs.md)

### `username`

```
function publish_image() {
    docker login --username infiniflow --password-stdin <<< $DOCKERHUB_TOKEN
    docker push infiniflow/infinity:${RELEASE_...
```

[↑ Back to docs](release_sh_docs.md)

### `usr`

```
#!/usr/bin/bash

```

[↑ Back to docs](release_sh_docs.md)


## V

### `view`

```
    # Check if the release already exists
    if gh release view $RELEASE_TAG > /dev/null 2>&1; then
        echo "Release $RELEASE_TAG already exists...
```

[↑ Back to docs](release_sh_docs.md)


## W

### `WORKSPACE`

```
BUILDER_IMAGE=infiniflow/infinity_builder:ubuntu20_clang20
WORKSPACE="$(git rev-parse --show-toplevel)"

```

[↑ Back to docs](release_sh_docs.md)

### `with`

```
function publish_github() {
    gh auth login --with-token <<< $MY_GH_TOKEN
    # Check if the release already exists
```

[↑ Back to docs](release_sh_docs.md)

### `write`

```
# - MY_GH_TOKEN (the github token shall be granted the admin permission)
# - DOCKERHUB_TOKEN (the hub.docker.com token shall be granted the read/write...
```

[↑ Back to docs](release_sh_docs.md)


## Y

### `You`

```

# You need prepare following before execute this script:
# - http/https proxy to speedup `docker push`
```

[↑ Back to docs](release_sh_docs.md)


## Z

### `zoneinfo`

```
    if ! docker ps --format '{{.Names}}' | grep -qw "^$BUILDER_CONTAINER$"; then
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print...
```

[↑ Back to docs](release_sh_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
