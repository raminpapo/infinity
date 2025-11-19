# Keywords Index: release.yml

**Source:** `.github/workflows/release.yml`
**Total Keywords:** 219

---


## A

### `action`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](release_yml_docs.md)

### `actions`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](release_yml_docs.md)

### `activated`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `always`

```
    - name: Destroy builder container
      if: always()  # always run this step even if previous steps failed
      run: |
```

[↑ Back to docs](release_yml_docs.md)

### `amd64`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `and`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `are`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `asset`

```
    - name: Create or overwrite a release
      # https://github.com/actions/upload-release-asset has been replaced by https://github.com/softprops/ac...
```

[↑ Back to docs](release_yml_docs.md)

### `avx512`

```
    # https://github.com/actions/runner-images/discussions/5734
    # It's not possible to disable avx512 CPU hardware instruction of ubuntu-latest.
 ...
```

[↑ Back to docs](release_yml_docs.md)

### `awk`

```
        echo "BUILDER_CONTAINER=${BUILDER_CONTAINER}" >> ${GITHUB_ENV}
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
   ...
```

[↑ Back to docs](release_yml_docs.md)


## B

### `BUILDER_CONTAINER`

```
      run: |
        BUILDER_CONTAINER=infinity_build_$(od -An -N4 -t u8 < /dev/urandom | tr -d ' ')
        echo "BUILDER_CONTAINER=${BUILDER_CONTAIN...
```

[↑ Back to docs](release_yml_docs.md)

### `Build`

```

    - name: Build release version
      run: |
```

[↑ Back to docs](release_yml_docs.md)

### `bash`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `been`

```
    - name: Create or overwrite a release
      # https://github.com/actions/upload-release-asset has been replaced by https://github.com/softprops/ac...
```

[↑ Back to docs](release_yml_docs.md)

### `blob`

```
  release:
    # https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md
    # https://github.com/actions/runner-images/...
```

[↑ Back to docs](release_yml_docs.md)

### `body`

```

    - name: Prepare release body
      run: |
```

[↑ Back to docs](release_yml_docs.md)

### `body_path`

```
        # The body field does not support environment variable substitution directly.
        body_path: release_body.md
        files: |
```

[↑ Back to docs](release_yml_docs.md)

### `both`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `build`

```

    - name: Start builder container
      run: |
```

[↑ Back to docs](release_yml_docs.md)

### `builder`

```

    - name: Start builder container
      run: |
```

[↑ Back to docs](release_yml_docs.md)


## C

### `CPU`

```
    # https://github.com/actions/runner-images/discussions/5734
    # It's not possible to disable avx512 CPU hardware instruction of ubuntu-latest.
 ...
```

[↑ Back to docs](release_yml_docs.md)

### `Check`

```
    # https://github.com/actions/checkout/blob/v5/README.md
    - name: Check out code
      uses: actions/checkout@v5
```

[↑ Back to docs](release_yml_docs.md)

### `Create`

```

    - name: Create or overwrite a release
      # https://github.com/actions/upload-release-asset has been replaced by https://github.com/softprops/a...
```

[↑ Back to docs](release_yml_docs.md)

### `cancel`

```
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

```

[↑ Back to docs](release_yml_docs.md)

### `cat`

```
        RELEASE_DATETIME=$(date --rfc-3339=seconds)
        cat <<EOF > release_template.md
        Release ${RELEASE_TAG} created from ${GITHUB_SHA} ...
```

[↑ Back to docs](release_yml_docs.md)

### `checkout`

```

    # https://github.com/actions/checkout/blob/v5/README.md
    - name: Check out code
```

[↑ Back to docs](release_yml_docs.md)

### `chown`

```
    - name: Ensure workspace ownership
      run: echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}

```

[↑ Back to docs](release_yml_docs.md)

### `cmake`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `code`

```
    # https://github.com/actions/checkout/blob/v5/README.md
    - name: Check out code
      uses: actions/checkout@v5
```

[↑ Back to docs](release_yml_docs.md)

### `com`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](release_yml_docs.md)

### `commit`

```
        if [[ ${GITHUB_EVENT_NAME} == 'schedule' ]]; then
          # Determine if a given tag exists and matches a specific Git commit.
          # a...
```

[↑ Back to docs](release_yml_docs.md)

### `concurrency`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](release_yml_docs.md)

### `config`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `container`

```

    - name: Start builder container
      run: |
```

[↑ Back to docs](release_yml_docs.md)

### `cpack`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `create`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `created`

```
        cat <<EOF > release_template.md
        Release ${RELEASE_TAG} created from ${GITHUB_SHA} at ${RELEASE_DATETIME}
        EOF
```

[↑ Back to docs](release_yml_docs.md)

### `creation`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `creations`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `cron`

```
  schedule:
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on th...
```

[↑ Back to docs](release_yml_docs.md)


## D

### `DCMAKE_BUILD_TYPE`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `DCPACK_DEBIAN_PACKAGE_ARCHITECTURE`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `DCPACK_PACKAGE_VERSION`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `DOCKERHUB_TOKEN`

```
      run: |
        sudo docker login --username infiniflow --password-stdin <<< ${{ secrets.DOCKERHUB_TOKEN }}
        sudo docker build -t infinifl...
```

[↑ Back to docs](release_yml_docs.md)

### `Destroy`

```

    - name: Destroy builder container
      if: always()  # always run this step even if previous steps failed
```

[↑ Back to docs](release_yml_docs.md)

### `Determine`

```
        if [[ ${GITHUB_EVENT_NAME} == 'schedule' ]]; then
          # Determine if a given tag exists and matches a specific Git commit.
          # a...
```

[↑ Back to docs](release_yml_docs.md)

### `Dockerfile_infinity`

```
        sudo docker login --username infiniflow --password-stdin <<< ${{ secrets.DOCKERHUB_TOKEN }}
        sudo docker build -t infiniflow/infinity:$...
```

[↑ Back to docs](release_yml_docs.md)

### `date`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `deb`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `dev`

```
      run: |
        BUILDER_CONTAINER=infinity_build_$(od -An -N4 -t u8 < /dev/urandom | tr -d ' ')
        echo "BUILDER_CONTAINER=${BUILDER_CONTAIN...
```

[↑ Back to docs](release_yml_docs.md)

### `directly`

```
        tag_name: ${{ env.RELEASE_TAG }}
        # The body field does not support environment variable substitution directly.
        body_path: rele...
```

[↑ Back to docs](release_yml_docs.md)

### `directory`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `disable`

```
    # https://github.com/actions/runner-images/discussions/5734
    # It's not possible to disable avx512 CPU hardware instruction of ubuntu-latest.
 ...
```

[↑ Back to docs](release_yml_docs.md)

### `discussions`

```
    # https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md
    # https://github.com/actions/runner-images/discussions...
```

[↑ Back to docs](release_yml_docs.md)

### `docker`

```
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
        sudo docker rm -f ${BUILDER_CONTAINER} && sudo docker run -d --nam...
```

[↑ Back to docs](release_yml_docs.md)

### `docs`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](release_yml_docs.md)

### `does`

```
          # Determine if a given tag exists and matches a specific Git commit.
          # actions/checkout@v5 fetch-tags doesn't work when triggered ...
```

[↑ Back to docs](release_yml_docs.md)

### `doesn`

```
          # Determine if a given tag exists and matches a specific Git commit.
          # actions/checkout@v5 fetch-tags doesn't work when triggered ...
```

[↑ Back to docs](release_yml_docs.md)


## E

### `EOF`

```
        RELEASE_DATETIME=$(date --rfc-3339=seconds)
        cat <<EOF > release_template.md
        Release ${RELEASE_TAG} created from ${GITHUB_SHA} ...
```

[↑ Back to docs](release_yml_docs.md)

### `Ensure`

```
    steps:
    - name: Ensure workspace ownership
      run: echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}
```

[↑ Back to docs](release_yml_docs.md)

### `echo`

```
    - name: Ensure workspace ownership
      run: echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}

```

[↑ Back to docs](release_yml_docs.md)

### `else`

```
            PRERELEASE=true
          else
            PRERELEASE=false
```

[↑ Back to docs](release_yml_docs.md)

### `env`

```
        EOF
        envsubst < release_template.md > release_body.md

```

[↑ Back to docs](release_yml_docs.md)

### `environment`

```
      with:
        token: ${{ secrets.GITHUB_TOKEN }}  # Use the secret as an environment variable
        prerelease: ${{ env.PRERELEASE }}
```

[↑ Back to docs](release_yml_docs.md)

### `envsubst`

```
        EOF
        envsubst < release_template.md > release_body.md

```

[↑ Back to docs](release_yml_docs.md)

### `etc`

```
          # Determine if a given tag exists and matches a specific Git commit.
          # actions/checkout@v5 fetch-tags doesn't work when triggered ...
```

[↑ Back to docs](release_yml_docs.md)

### `even`

```
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

[↑ Back to docs](release_yml_docs.md)

### `event`

```
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

[↑ Back to docs](release_yml_docs.md)

### `every`

```
  schedule:
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on th...
```

[↑ Back to docs](release_yml_docs.md)

### `exec`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `existing`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `exists`

```
        if [[ ${GITHUB_EVENT_NAME} == 'schedule' ]]; then
          # Determine if a given tag exists and matches a specific Git commit.
          # a...
```

[↑ Back to docs](release_yml_docs.md)


## F

### `failed`

```
    - name: Destroy builder container
      if: always()  # always run this step even if previous steps failed
      run: |
```

[↑ Back to docs](release_yml_docs.md)

### `false`

```
          else
            PRERELEASE=false
          fi
```

[↑ Back to docs](release_yml_docs.md)

### `fetch`

```
          # Determine if a given tag exists and matches a specific Git commit.
          # actions/checkout@v5 fetch-tags doesn't work when triggered ...
```

[↑ Back to docs](release_yml_docs.md)

### `field`

```
        tag_name: ${{ env.RELEASE_TAG }}
        # The body field does not support environment variable substitution directly.
        body_path: rele...
```

[↑ Back to docs](release_yml_docs.md)

### `files`

```
        body_path: release_body.md
        files: |
          cmake-build-reldeb/infinity-*.deb
```

[↑ Back to docs](release_yml_docs.md)

### `focused`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `from`

```
        cat <<EOF > release_template.md
        Release ${RELEASE_TAG} created from ${GITHUB_SHA} at ${RELEASE_DATETIME}
        EOF
```

[↑ Back to docs](release_yml_docs.md)


## G

### `GITHUB_ENV`

```
        fi
        echo "RELEASE_TAG=${RELEASE_TAG}" >> ${GITHUB_ENV}
        echo "PRERELEASE=${PRERELEASE}" >> ${GITHUB_ENV}
```

[↑ Back to docs](release_yml_docs.md)

### `GITHUB_EVENT_NAME`

```
      run: |
        if [[ ${GITHUB_EVENT_NAME} != 'schedule' ]]; then
          RELEASE_TAG=${GITHUB_REF#refs/tags/}
```

[↑ Back to docs](release_yml_docs.md)

### `GITHUB_REF`

```
        if [[ ${GITHUB_EVENT_NAME} != 'schedule' ]]; then
          RELEASE_TAG=${GITHUB_REF#refs/tags/}
          if [[ ${RELEASE_TAG} == 'nightly' ]...
```

[↑ Back to docs](release_yml_docs.md)

### `GITHUB_SHA`

```
        cat <<EOF > release_template.md
        Release ${RELEASE_TAG} created from ${GITHUB_SHA} at ${RELEASE_DATETIME}
        EOF
```

[↑ Back to docs](release_yml_docs.md)

### `GITHUB_TOKEN`

```
      with:
        token: ${{ secrets.GITHUB_TOKEN }}  # Use the secret as an environment variable
        prerelease: ${{ env.PRERELEASE }}
```

[↑ Back to docs](release_yml_docs.md)

### `GITHUB_WORKSPACE`

```
    - name: Ensure workspace ownership
      run: echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}

```

[↑ Back to docs](release_yml_docs.md)

### `Git`

```
        if [[ ${GITHUB_EVENT_NAME} == 'schedule' ]]; then
          # Determine if a given tag exists and matches a specific Git commit.
          # a...
```

[↑ Back to docs](release_yml_docs.md)

### `git`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](release_yml_docs.md)

### `github`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](release_yml_docs.md)

### `given`

```
        if [[ ${GITHUB_EVENT_NAME} == 'schedule' ]]; then
          # Determine if a given tag exists and matches a specific Git commit.
          # a...
```

[↑ Back to docs](release_yml_docs.md)

### `global`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `group`

```
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

[↑ Back to docs](release_yml_docs.md)


## H

### `hardware`

```
    # https://github.com/actions/runner-images/discussions/5734
    # It's not possible to disable avx512 CPU hardware instruction of ubuntu-latest.
 ...
```

[↑ Back to docs](release_yml_docs.md)

### `has`

```
    - name: Create or overwrite a release
      # https://github.com/actions/upload-release-asset has been replaced by https://github.com/softprops/ac...
```

[↑ Back to docs](release_yml_docs.md)

### `hosted`

```
    # It's not possible to disable avx512 CPU hardware instruction of ubuntu-latest.
    runs-on: [ "self-hosted", "infinity-test" ]
    steps:
```

[↑ Back to docs](release_yml_docs.md)

### `https`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](release_yml_docs.md)


## I

### `image`

```
  release:
    # https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md
    # https://github.com/actions/runner-images/...
```

[↑ Back to docs](release_yml_docs.md)

### `images`

```
  release:
    # https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md
    # https://github.com/actions/runner-images/...
```

[↑ Back to docs](release_yml_docs.md)

### `including`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `infiniflow`

```
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
        sudo docker rm -f ${BUILDER_CONTAINER} && sudo docker run -d --nam...
```

[↑ Back to docs](release_yml_docs.md)

### `infinity`

```
    # It's not possible to disable avx512 CPU hardware instruction of ubuntu-latest.
    runs-on: [ "self-hosted", "infinity-test" ]
    steps:
```

[↑ Back to docs](release_yml_docs.md)

### `infinity_build_`

```
      run: |
        BUILDER_CONTAINER=infinity_build_$(od -An -N4 -t u8 < /dev/urandom | tr -d ' ')
        echo "BUILDER_CONTAINER=${BUILDER_CONTAIN...
```

[↑ Back to docs](release_yml_docs.md)

### `infinity_builder`

```
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
        sudo docker rm -f ${BUILDER_CONTAINER} && sudo docker run -d --nam...
```

[↑ Back to docs](release_yml_docs.md)

### `infinity_sdk`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "cd /infinity/python/infinity_sdk && uv build && uv publish --token ${{ secrets.PYP...
```

[↑ Back to docs](release_yml_docs.md)

### `instead`

```
    tags:
      - 'v*.*.*'                  # normal release, use release.sh instead
      - 'nightly'                 # mutable tag
```

[↑ Back to docs](release_yml_docs.md)

### `instruction`

```
    # https://github.com/actions/runner-images/discussions/5734
    # It's not possible to disable avx512 CPU hardware instruction of ubuntu-latest.
 ...
```

[↑ Back to docs](release_yml_docs.md)

### `issues`

```
    - name: Move the existing mutable tag
      # https://github.com/softprops/action-gh-release/issues/171
      run: |
```

[↑ Back to docs](release_yml_docs.md)


## J

### `jobs`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](release_yml_docs.md)


## L

### `latest`

```
    # https://github.com/actions/runner-images/discussions/5734
    # It's not possible to disable avx512 CPU hardware instruction of ubuntu-latest.
 ...
```

[↑ Back to docs](release_yml_docs.md)

### `localtime`

```
        echo "BUILDER_CONTAINER=${BUILDER_CONTAINER}" >> ${GITHUB_ENV}
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
   ...
```

[↑ Back to docs](release_yml_docs.md)

### `login`

```
      run: |
        sudo docker login --username infiniflow --password-stdin <<< ${{ secrets.DOCKERHUB_TOKEN }}
        sudo docker build -t infinifl...
```

[↑ Back to docs](release_yml_docs.md)


## M

### `Move`

```

    - name: Move the existing mutable tag
      # https://github.com/softprops/action-gh-release/issues/171
```

[↑ Back to docs](release_yml_docs.md)

### `main`

```
  release:
    # https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md
    # https://github.com/actions/runner-images/...
```

[↑ Back to docs](release_yml_docs.md)

### `matches`

```
        if [[ ${GITHUB_EVENT_NAME} == 'schedule' ]]; then
          # Determine if a given tag exists and matches a specific Git commit.
          # a...
```

[↑ Back to docs](release_yml_docs.md)

### `mkdir`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `moved`

```
            git push -f origin ${RELEASE_TAG}:refs/tags/${RELEASE_TAG}
            echo "created/moved mutable tag ${RELEASE_TAG} to ${GITHUB_SHA}"
  ...
```

[↑ Back to docs](release_yml_docs.md)

### `mutable`

```
      - 'v*.*.*'                  # normal release, use release.sh instead
      - 'nightly'                 # mutable tag

```

[↑ Back to docs](release_yml_docs.md)


## N

### `Ninja`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `name`

```
name: release

```

[↑ Back to docs](release_yml_docs.md)

### `new`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `nightly`

```
      - 'v*.*.*'                  # normal release, use release.sh instead
      - 'nightly'                 # mutable tag

```

[↑ Back to docs](release_yml_docs.md)

### `normal`

```
    tags:
      - 'v*.*.*'                  # normal release, use release.sh instead
      - 'nightly'                 # mutable tag
```

[↑ Back to docs](release_yml_docs.md)

### `not`

```
    # https://github.com/actions/runner-images/discussions/5734
    # It's not possible to disable avx512 CPU hardware instruction of ubuntu-latest.
 ...
```

[↑ Back to docs](release_yml_docs.md)

### `number`

```
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

[↑ Back to docs](release_yml_docs.md)


## O

### `origin`

```
            git tag -f ${RELEASE_TAG} ${GITHUB_SHA}
            git push -f origin ${RELEASE_TAG}:refs/tags/${RELEASE_TAG}
            echo "created/m...
```

[↑ Back to docs](release_yml_docs.md)

### `out`

```

    # https://github.com/actions/checkout/blob/v5/README.md
    - name: Check out code
```

[↑ Back to docs](release_yml_docs.md)

### `overwrite`

```

    - name: Create or overwrite a release
      # https://github.com/actions/upload-release-asset has been replaced by https://github.com/softprops/a...
```

[↑ Back to docs](release_yml_docs.md)

### `ownership`

```
    steps:
    - name: Ensure workspace ownership
      run: echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}
```

[↑ Back to docs](release_yml_docs.md)


## P

### `PRERELEASE`

```
          if [[ ${RELEASE_TAG} == 'nightly' ]]; then
            PRERELEASE=true
          else
```

[↑ Back to docs](release_yml_docs.md)

### `PWD`

```
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
        sudo docker rm -f ${BUILDER_CONTAINER} && sudo docker run -d --nam...
```

[↑ Back to docs](release_yml_docs.md)

### `PYPI_API_TOKEN`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "cd /infinity/python/infinity_sdk && uv build && uv publish --token ${{ secrets.PYP...
```

[↑ Back to docs](release_yml_docs.md)

### `Prepare`

```

    - name: Prepare release body
      run: |
```

[↑ Back to docs](release_yml_docs.md)

### `parse`

```
          git fetch --tags
          if [ "$(git rev-parse -q --verify "refs/tags/${RELEASE_TAG}")" = "${GITHUB_SHA}" ]; then
            echo "mutabl...
```

[↑ Back to docs](release_yml_docs.md)

### `password`

```
      run: |
        sudo docker login --username infiniflow --password-stdin <<< ${{ secrets.DOCKERHUB_TOKEN }}
        sudo docker build -t infinifl...
```

[↑ Back to docs](release_yml_docs.md)

### `possible`

```
    # https://github.com/actions/runner-images/discussions/5734
    # It's not possible to disable avx512 CPU hardware instruction of ubuntu-latest.
 ...
```

[↑ Back to docs](release_yml_docs.md)

### `prerelease`

```
        token: ${{ secrets.GITHUB_TOKEN }}  # Use the secret as an environment variable
        prerelease: ${{ env.PRERELEASE }}
        tag_name: ${...
```

[↑ Back to docs](release_yml_docs.md)

### `previous`

```
    - name: Destroy builder container
      if: always()  # always run this step even if previous steps failed
      run: |
```

[↑ Back to docs](release_yml_docs.md)

### `print`

```
        echo "BUILDER_CONTAINER=${BUILDER_CONTAINER}" >> ${GITHUB_ENV}
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
   ...
```

[↑ Back to docs](release_yml_docs.md)

### `progress`

```
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

```

[↑ Back to docs](release_yml_docs.md)

### `publish`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "cd /infinity/python/infinity_sdk && uv build && uv publish --token ${{ secrets.PYP...
```

[↑ Back to docs](release_yml_docs.md)

### `pull_request`

```
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

[↑ Back to docs](release_yml_docs.md)

### `push`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `pushed`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `python`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "cd /infinity/python/infinity_sdk && uv build && uv publish --token ${{ secrets.PYP...
```

[↑ Back to docs](release_yml_docs.md)


## R

### `README`

```

    # https://github.com/actions/checkout/blob/v5/README.md
    - name: Check out code
```

[↑ Back to docs](release_yml_docs.md)

### `RELEASE_DATETIME`

```
        echo "PRERELEASE=${PRERELEASE}" >> ${GITHUB_ENV}
        RELEASE_DATETIME=$(date --rfc-3339=seconds)
        cat <<EOF > release_template.md
```

[↑ Back to docs](release_yml_docs.md)

### `RELEASE_TAG`

```
        if [[ ${GITHUB_EVENT_NAME} != 'schedule' ]]; then
          RELEASE_TAG=${GITHUB_REF#refs/tags/}
          if [[ ${RELEASE_TAG} == 'nightly' ]...
```

[↑ Back to docs](release_yml_docs.md)

### `Readme`

```
  release:
    # https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md
    # https://github.com/actions/runner-images/...
```

[↑ Back to docs](release_yml_docs.md)

### `RelWithDebInfo`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `Release`

```
        cat <<EOF > release_template.md
        Release ${RELEASE_TAG} created from ${GITHUB_SHA} at ${RELEASE_DATETIME}
        EOF
```

[↑ Back to docs](release_yml_docs.md)

### `readlink`

```
        echo "BUILDER_CONTAINER=${BUILDER_CONTAINER}" >> ${GITHUB_ENV}
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
   ...
```

[↑ Back to docs](release_yml_docs.md)

### `ref`

```
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

[↑ Back to docs](release_yml_docs.md)

### `refs`

```
        if [[ ${GITHUB_EVENT_NAME} != 'schedule' ]]; then
          RELEASE_TAG=${GITHUB_REF#refs/tags/}
          if [[ ${RELEASE_TAG} == 'nightly' ]...
```

[↑ Back to docs](release_yml_docs.md)

### `reldeb`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `release`

```
name: release

```

[↑ Back to docs](release_yml_docs.md)

### `release_body`

```
        EOF
        envsubst < release_template.md > release_body.md

```

[↑ Back to docs](release_yml_docs.md)

### `release_template`

```
        RELEASE_DATETIME=$(date --rfc-3339=seconds)
        cat <<EOF > release_template.md
        Release ${RELEASE_TAG} created from ${GITHUB_SHA} ...
```

[↑ Back to docs](release_yml_docs.md)

### `replaced`

```
    - name: Create or overwrite a release
      # https://github.com/actions/upload-release-asset has been replaced by https://github.com/softprops/ac...
```

[↑ Back to docs](release_yml_docs.md)

### `rev`

```
          git fetch --tags
          if [ "$(git rev-parse -q --verify "refs/tags/${RELEASE_TAG}")" = "${GITHUB_SHA}" ]; then
            echo "mutabl...
```

[↑ Back to docs](release_yml_docs.md)

### `rfc`

```
        echo "PRERELEASE=${PRERELEASE}" >> ${GITHUB_ENV}
        RELEASE_DATETIME=$(date --rfc-3339=seconds)
        cat <<EOF > release_template.md
```

[↑ Back to docs](release_yml_docs.md)

### `rpm`

```
          cmake-build-reldeb/infinity-*.deb
          cmake-build-reldeb/infinity-*.rpm
          cmake-build-reldeb/infinity-*.tar.gz
```

[↑ Back to docs](release_yml_docs.md)

### `run`

```
  schedule:
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on th...
```

[↑ Back to docs](release_yml_docs.md)

### `runner`

```
  release:
    # https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md
    # https://github.com/actions/runner-images/...
```

[↑ Back to docs](release_yml_docs.md)

### `runs`

```
  schedule:
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on th...
```

[↑ Back to docs](release_yml_docs.md)


## S

### `Start`

```

    - name: Start builder container
      run: |
```

[↑ Back to docs](release_yml_docs.md)

### `safe`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `schedule`

```
on:
  schedule:
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
```

[↑ Back to docs](release_yml_docs.md)

### `scripts`

```
        sudo docker login --username infiniflow --password-stdin <<< ${{ secrets.DOCKERHUB_TOKEN }}
        sudo docker build -t infiniflow/infinity:$...
```

[↑ Back to docs](release_yml_docs.md)

### `sdk`

```

    - name: Build and push infinity-sdk
      if: startsWith(github.ref, 'refs/tags/v')
```

[↑ Back to docs](release_yml_docs.md)

### `seconds`

```
        echo "PRERELEASE=${PRERELEASE}" >> ${GITHUB_ENV}
        RELEASE_DATETIME=$(date --rfc-3339=seconds)
        cat <<EOF > release_template.md
```

[↑ Back to docs](release_yml_docs.md)

### `secret`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "cd /infinity/python/infinity_sdk && uv build && uv publish --token ${{ secrets.PYP...
```

[↑ Back to docs](release_yml_docs.md)

### `secrets`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "cd /infinity/python/infinity_sdk && uv build && uv publish --token ${{ secrets.PYP...
```

[↑ Back to docs](release_yml_docs.md)

### `self`

```
    # It's not possible to disable avx512 CPU hardware instruction of ubuntu-latest.
    runs-on: [ "self-hosted", "infinity-test" ]
    steps:
```

[↑ Back to docs](release_yml_docs.md)

### `softprops`

```
    - name: Move the existing mutable tag
      # https://github.com/softprops/action-gh-release/issues/171
      run: |
```

[↑ Back to docs](release_yml_docs.md)

### `specific`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `specifically`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `stdin`

```
      run: |
        sudo docker login --username infiniflow --password-stdin <<< ${{ secrets.DOCKERHUB_TOKEN }}
        sudo docker build -t infinifl...
```

[↑ Back to docs](release_yml_docs.md)

### `step`

```
    runs-on: [ "self-hosted", "infinity-test" ]
    steps:
    - name: Ensure workspace ownership
```

[↑ Back to docs](release_yml_docs.md)

### `steps`

```
    runs-on: [ "self-hosted", "infinity-test" ]
    steps:
    - name: Ensure workspace ownership
```

[↑ Back to docs](release_yml_docs.md)

### `substitution`

```
        tag_name: ${{ env.RELEASE_TAG }}
        # The body field does not support environment variable substitution directly.
        body_path: rele...
```

[↑ Back to docs](release_yml_docs.md)

### `sudo`

```
    - name: Ensure workspace ownership
      run: echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}

```

[↑ Back to docs](release_yml_docs.md)

### `support`

```
        tag_name: ${{ env.RELEASE_TAG }}
        # The body field does not support environment variable substitution directly.
        body_path: rele...
```

[↑ Back to docs](release_yml_docs.md)


## T

### `The`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `This`

```
  schedule:
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on th...
```

[↑ Back to docs](release_yml_docs.md)

### `tag`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `tag_name`

```
        prerelease: ${{ env.PRERELEASE }}
        tag_name: ${{ env.RELEASE_TAG }}
        # The body field does not support environment variable subs...
```

[↑ Back to docs](release_yml_docs.md)

### `tags`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `tar`

```

    - name: Start builder container
      run: |
```

[↑ Back to docs](release_yml_docs.md)

### `target`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -fr cmake-build-rel...
```

[↑ Back to docs](release_yml_docs.md)

### `test`

```
    # https://github.com/actions/runner-images/discussions/5734
    # It's not possible to disable avx512 CPU hardware instruction of ubuntu-latest.
 ...
```

[↑ Back to docs](release_yml_docs.md)

### `the`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `then`

```
      run: |
        if [[ ${GITHUB_EVENT_NAME} != 'schedule' ]]; then
          RELEASE_TAG=${GITHUB_REF#refs/tags/}
```

[↑ Back to docs](release_yml_docs.md)

### `this`

```
    - name: Destroy builder container
      if: always()  # always run this step even if previous steps failed
      run: |
```

[↑ Back to docs](release_yml_docs.md)

### `token`

```
      run: |
        sudo docker exec ${BUILDER_CONTAINER} bash -c "cd /infinity/python/infinity_sdk && uv build && uv publish --token ${{ secrets.PYP...
```

[↑ Back to docs](release_yml_docs.md)

### `trigger`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `triggered`

```
          fi
          echo "Workflow triggered by create tag: ${RELEASE_TAG}"
        else
```

[↑ Back to docs](release_yml_docs.md)

### `true`

```
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

```

[↑ Back to docs](release_yml_docs.md)


## U

### `USER`

```
    - name: Ensure workspace ownership
      run: echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}

```

[↑ Back to docs](release_yml_docs.md)

### `Ubuntu2404`

```
  release:
    # https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md
    # https://github.com/actions/runner-images/...
```

[↑ Back to docs](release_yml_docs.md)

### `Use`

```
      with:
        token: ${{ secrets.GITHUB_TOKEN }}  # Use the secret as an environment variable
        prerelease: ${{ env.PRERELEASE }}
```

[↑ Back to docs](release_yml_docs.md)

### `ubuntu`

```
  release:
    # https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md
    # https://github.com/actions/runner-images/...
```

[↑ Back to docs](release_yml_docs.md)

### `ubuntu20_clang20`

```
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
        sudo docker rm -f ${BUILDER_CONTAINER} && sudo docker run -d --nam...
```

[↑ Back to docs](release_yml_docs.md)

### `updates`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `upload`

```
    - name: Create or overwrite a release
      # https://github.com/actions/upload-release-asset has been replaced by https://github.com/softprops/ac...
```

[↑ Back to docs](release_yml_docs.md)

### `urandom`

```
      run: |
        BUILDER_CONTAINER=infinity_build_$(od -An -N4 -t u8 < /dev/urandom | tr -d ' ')
        echo "BUILDER_CONTAINER=${BUILDER_CONTAIN...
```

[↑ Back to docs](release_yml_docs.md)

### `use`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `username`

```
      run: |
        sudo docker login --username infiniflow --password-stdin <<< ${{ secrets.DOCKERHUB_TOKEN }}
        sudo docker build -t infinifl...
```

[↑ Back to docs](release_yml_docs.md)

### `uses`

```
    - name: Check out code
      uses: actions/checkout@v5

```

[↑ Back to docs](release_yml_docs.md)

### `using`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](release_yml_docs.md)


## V

### `variable`

```
      with:
        token: ${{ secrets.GITHUB_TOKEN }}  # Use the secret as an environment variable
        prerelease: ${{ env.PRERELEASE }}
```

[↑ Back to docs](release_yml_docs.md)

### `verify`

```
          git fetch --tags
          if [ "$(git rev-parse -q --verify "refs/tags/${RELEASE_TAG}")" = "${GITHUB_SHA}" ]; then
            echo "mutabl...
```

[↑ Back to docs](release_yml_docs.md)

### `version`

```

    - name: Build release version
      run: |
```

[↑ Back to docs](release_yml_docs.md)


## W

### `Workflow`

```
          fi
          echo "Workflow triggered by create tag: ${RELEASE_TAG}"
        else
```

[↑ Back to docs](release_yml_docs.md)

### `when`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `while`

```
    - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
  # The "create tags" trigger is specifically focused on the creation o...
```

[↑ Back to docs](release_yml_docs.md)

### `with`

```
      uses: softprops/action-gh-release@v2
      with:
        token: ${{ secrets.GITHUB_TOKEN }}  # Use the secret as an environment variable
```

[↑ Back to docs](release_yml_docs.md)

### `work`

```
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

[↑ Back to docs](release_yml_docs.md)

### `workflow`

```
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

[↑ Back to docs](release_yml_docs.md)

### `workspace`

```
    steps:
    - name: Ensure workspace ownership
      run: echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}
```

[↑ Back to docs](release_yml_docs.md)


## Z

### `zoneinfo`

```
        echo "BUILDER_CONTAINER=${BUILDER_CONTAINER}" >> ${GITHUB_ENV}
        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
   ...
```

[↑ Back to docs](release_yml_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
