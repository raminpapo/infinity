# Keywords Index: slow_tests.yml

**Source:** `.github/workflows/slow_tests.yml`
**Total Keywords:** 251

---


## A

### `ARTIFACTS_DIR`

```
          tar --create --gzip --file=infinity.tgz .git $(git ls-files)
          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITHUB_REPOSITOR...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `ASAN_OPTIONS`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && ASAN...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `actions`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `always`

```
      - name: Remove build container
        if: always()
        run: |
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `and`

```
    - cron: '30 16 * * *' # utc-8: 16:30
  # The only difference between pull_request and pull_request_target is the context in which the workflow run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `are`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `artifacts`

```
          tar --create --gzip --file=infinity.tgz .git $(git ls-files)
          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITHUB_REPOSITOR...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `available`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `awk`

```
          echo "BUILDER_CONTAINER=${BUILDER_CONTAINER}" >> ${GITHUB_ENV}
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print...
```

[↑ Back to docs](slow_tests_yml_docs.md)


## B

### `BUILDER_CONTAINER`

```
        run: |
          BUILDER_CONTAINER=infinity_build_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
          echo "BUILDER_CONTAINER=${BUILDER_CONT...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `Backup`

```

      - name: Backup code
        run: |
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `Build`

```

      - name: Build debug version
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `bash`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `benchmark`

```
        run: |
          tar --directory=${RUNNER_WORKSPACE_PREFIX} --create --file=- benchmark/sift_1m/{sift_base.fvecs,sift_query.fvecs} benchmark/e...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `between`

```
    - cron: '30 16 * * *' # utc-8: 16:30
  # The only difference between pull_request and pull_request_target is the context in which the workflow run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `branch`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `build`

```

  debug_build:
    name: debug_build
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `builder`

```

      - name: Start builder container
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)


## C

### `Check`

```

      - name: Check out code
        uses: actions/checkout@v5
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `Collect`

```

      - name: Collect infinity log
        if: ${{ !cancelled() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `cancel`

```
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

```

[↑ Back to docs](slow_tests_yml_docs.md)

### `cancelled`

```
      - name: Ensure workspace ownership
        if: ${{ !cancelled() && !failure() }}
        run: |
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `checkout`

```
      - name: Check out code
        uses: actions/checkout@v5
        with:
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `choosing`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `chown`

```
          fi
          echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}

```

[↑ Back to docs](slow_tests_yml_docs.md)

### `clean`

```
          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ${GITHUB_ENV}
          tar --extract --gzip --file=${ARTIFACTS_DIR}/infinity.tgz && git reset --ha...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `cluster`

```

  debug_tsan_cluster_test:
    name: debug_tsan_cluster_test
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `cluster_test`

```

  debug_tsan_cluster_test:
    name: debug_tsan_cluster_test
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `cmake`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `code`

```
jobs:
  download_code:
    name: download_code
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `com`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `components`

```
          mkdir -p ${ARTIFACTS_DIR}/debug_tsan_cluster_test
          tar --directory=${ARTIFACTS_DIR}/debug_tsan_cluster_test --strip-components=2 --...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `concurrency`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `conf`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `config`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `container`

```

      - name: Start builder container
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `contains`

```
    name: download_code
    if: ${{ github.event_name != 'pull_request_target' || contains(github.event.pull_request.labels.*.name, 'slow-test') }}
  ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `context`

```
    - cron: '30 16 * * *' # utc-8: 16:30
  # The only difference between pull_request and pull_request_target is the context in which the workflow run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `create`

```
        run: |
          tar --create --gzip --file=infinity.tgz .git $(git ls-files)
          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${G...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `cron`

```
  schedule:
    - cron: '30 16 * * *' # utc-8: 16:30
  # The only difference between pull_request and pull_request_target is the context in which the ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `csv`

```
        run: |
          tar --directory=${RUNNER_WORKSPACE_PREFIX} --create --file=- benchmark/sift_1m/{sift_base.fvecs,sift_query.fvecs} benchmark/e...
```

[↑ Back to docs](slow_tests_yml_docs.md)


## D

### `DCMAKE_BUILD_TYPE`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `DENABLE_SANITIZER_THREAD`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `Debug`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `data`

```

      - name: Prepare restart test data
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `day`

```
on:
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `debug`

```

  debug_build:
    name: debug_build
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `debug_build`

```

  debug_build:
    name: debug_build
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `debug_tsan_cluster_test`

```

  debug_tsan_cluster_test:
    name: debug_tsan_cluster_test
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `debug_tsan_parallel`

```

  debug_tsan_parallel_test:
    name: debug_tsan_parallel_test
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `debug_tsan_parallel_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && ASAN_OPTIONS=detect_leaks=0...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `debug_tsan_parallel_test`

```

  debug_tsan_parallel_test:
    name: debug_tsan_parallel_test
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `debug_tsan_parallel_tsan`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && ASAN_OPTIONS=detect_leaks=0...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `debug_tsan_restart_test`

```

  debug_tsan_restart_test:
    name: debug_tsan_restart_test
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `debug_unit_test`

```

  debug_unit_test:
    name: debug_unit_test
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `debug_unit_test_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && ASAN...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `debug_unit_test_stdout`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && ASAN...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `default`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `depth`

```
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target') && format('refs/pull/{0}/merge', github.event.p...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `detect_leaks`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && ASAN...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `dev`

```
        run: |
          BUILDER_CONTAINER=infinity_build_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
          echo "BUILDER_CONTAINER=${BUILDER_CONT...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `difference`

```
    - cron: '30 16 * * *' # utc-8: 16:30
  # The only difference between pull_request and pull_request_target is the context in which the workflow run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `directory`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `docker`

```
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')}
          sudo docker run --privileged -d --name ${BUILDER_CONTAI...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `docs`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `download_code`

```
jobs:
  download_code:
    name: download_code
```

[↑ Back to docs](slow_tests_yml_docs.md)


## E

### `Ensure`

```
    steps:
      - name: Ensure workspace ownership
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `echo`

```
        run: |
          echo "Workflow triggered by ${GITHUB_EVENT_NAME}"
          if [[ ${GITHUB_EVENT_NAME} == 'pull_request_target' ]]; then
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `edu`

```
on:
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `enwiki`

```
        run: |
          tar --directory=${RUNNER_WORKSPACE_PREFIX} --create --file=- benchmark/sift_1m/{sift_base.fvecs,sift_query.fvecs} benchmark/e...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `etc`

```
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target') && format('refs/pull/{0}/merge', github.event.p...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `event`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `event_name`

```
    name: download_code
    if: ${{ github.event_name != 'pull_request_target' || contains(github.event.pull_request.labels.*.name, 'slow-test') }}
  ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `events`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `every`

```
on:
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `exec`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `extract`

```
          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ${GITHUB_ENV}
          tar --extract --gzip --file=${ARTIFACTS_DIR}/infinity.tgz && git reset --ha...
```

[↑ Back to docs](slow_tests_yml_docs.md)


## F

### `failure`

```
      - name: Ensure workspace ownership
        if: ${{ !cancelled() && !failure() }}
        run: |
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `false`

```
          fetch-depth: 0
          fetch-tags: false

```

[↑ Back to docs](slow_tests_yml_docs.md)

### `fetch`

```
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target') && format('refs/pull/{0}/merge', github.event.p...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `ffdx`

```
          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ${GITHUB_ENV}
          tar --extract --gzip --file=${ARTIFACTS_DIR}/infinity.tgz && git reset --ha...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `file`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `files`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `find`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "find /var/infinity/ -name '*.log' -type f | tar --create --gzip --file=/infinity/...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `format`

```
        with:
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target') && format('refs/pull/{0}/merge', ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `from`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `fvecs`

```
        run: |
          tar --directory=${RUNNER_WORKSPACE_PREFIX} --create --file=- benchmark/sift_1m/{sift_base.fvecs,sift_query.fvecs} benchmark/e...
```

[↑ Back to docs](slow_tests_yml_docs.md)


## G

### `GITHUB_ENV`

```
          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITHUB_REPOSITORY}/${GITHUB_RUN_ID}
          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `GITHUB_EVENT_NAME`

```
        run: |
          echo "Workflow triggered by ${GITHUB_EVENT_NAME}"
          if [[ ${GITHUB_EVENT_NAME} == 'pull_request_target' ]]; then
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `GITHUB_REPOSITORY`

```
          tar --create --gzip --file=infinity.tgz .git $(git ls-files)
          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITHUB_REPOSITOR...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `GITHUB_RUN_ID`

```
          tar --create --gzip --file=infinity.tgz .git $(git ls-files)
          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITHUB_REPOSITOR...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `GITHUB_WORKSPACE`

```
          fi
          echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}

```

[↑ Back to docs](slow_tests_yml_docs.md)

### `git`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `github`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `global`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `group`

```
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `gtest_also_run_disabled_tests`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && ASAN...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `gtest_filter`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && ASAN...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `gzip`

```
        run: |
          tar --create --gzip --file=infinity.tgz .git $(git ls-files)
          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${G...
```

[↑ Back to docs](slow_tests_yml_docs.md)


## H

### `HTTP`

```

      - name: Run HTTP infinity test debug version
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `hard`

```
          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ${GITHUB_ENV}
          tar --extract --gzip --file=${ARTIFACTS_DIR}/infinity.tgz && git reset --ha...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `host`

```
    if: ${{ github.event_name != 'pull_request_target' || contains(github.event.pull_request.labels.*.name, 'slow-test') }}
    runs-on: [ "self-hoste...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `hosted`

```
    if: ${{ github.event_name != 'pull_request_target' || contains(github.event.pull_request.labels.*.name, 'slow-test') }}
    runs-on: [ "self-hoste...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `https`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)


## I

### `Install`

```

      - name: Install pysdk
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `ignore`

```
    types: [ synchronize, ready_for_review ]
    paths-ignore:
      - 'docs/**'
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `infiniflow`

```
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')}
          sudo docker run --privileged -d --name ${BUILDER_CONTAI...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `infinity`

```
        run: |
          tar --create --gzip --file=infinity.tgz .git $(git ls-files)
          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${G...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `infinity_build_`

```
        run: |
          BUILDER_CONTAINER=infinity_build_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
          echo "BUILDER_CONTAINER=${BUILDER_CONT...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `infinity_builder`

```
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')}
          sudo docker run --privileged -d --name ${BUILDER_CONTAI...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `infinity_path`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && ASAN_OPTIONS=detect_leaks=0 TS...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `infinity_sdk`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `infinity_test_`

```
        run: |
          TEST_CONTAINER=infinity_test_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
          echo "TEST_CONTAINER=${TEST_CONTAINER}" >>...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `install`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](slow_tests_yml_docs.md)


## J

### `jobs`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `join`

```
          if [[ ${GITHUB_EVENT_NAME} == 'pull_request_target' ]]; then
            echo "PR labels: ${{ join(github.event.pull_request.labels.*.name, ...
```

[↑ Back to docs](slow_tests_yml_docs.md)


## L

### `labels`

```
    name: download_code
    if: ${{ github.event_name != 'pull_request_target' || contains(github.event.pull_request.labels.*.name, 'slow-test') }}
  ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `last`

```
          mkdir -p ${ARTIFACTS_DIR}/debug_tsan_restart_test && sudo chown -R ${USER} . && cp restart_test*.log* ${ARTIFACTS_DIR}/debug_tsan_restart_te...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `lines`

```
          mkdir -p ${ARTIFACTS_DIR}/debug_tsan_restart_test && sudo chown -R ${USER} . && cp restart_test*.log* ${ARTIFACTS_DIR}/debug_tsan_restart_te...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `localtime`

```
          echo "BUILDER_CONTAINER=${BUILDER_CONTAINER}" >> ${GITHUB_ENV}
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `log`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && ASAN...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `log_path`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && ASAN_OPTIONS=detect_leaks=0 TS...
```

[↑ Back to docs](slow_tests_yml_docs.md)


## M

### `MINIO_CONTAINER`

```
        run: |
          if [[ -n "${MINIO_CONTAINER}" ]]; then sudo docker rm -f -v "${MINIO_CONTAINER}"; fi
          if [[ -n "${TEST_CONTAINER}" ]...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `merge`

```
        with:
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target') && format('refs/pull/{0}/merge', ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `mkdir`

```
          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ${GITHUB_ENV}
          mkdir -p ${ARTIFACTS_DIR} && cp infinity.tgz ${ARTIFACTS_DIR}/

```

[↑ Back to docs](slow_tests_yml_docs.md)


## N

### `Ninja`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `name`

```
name: slow_tests

```

[↑ Back to docs](slow_tests_yml_docs.md)

### `needs`

```
    runs-on: [ "self-hosted", "slow-test" ]
    needs: download_code
    steps:
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `number`

```
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

[↑ Back to docs](slow_tests_yml_docs.md)


## O

### `only`

```
    - cron: '30 16 * * *' # utc-8: 16:30
  # The only difference between pull_request and pull_request_target is the context in which the workflow run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `out`

```

      - name: Check out code
        uses: actions/checkout@v5
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `ownership`

```
    steps:
      - name: Ensure workspace ownership
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)


## P

### `PWD`

```
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')}
          sudo docker run --privileged -d --name ${BUILDER_CONTAI...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `Prepare`

```
    steps:
      - name: Prepare code
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `parallel`

```

  debug_tsan_parallel_test:
    name: debug_tsan_parallel_test
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `paths`

```
    types: [ synchronize, ready_for_review ]
    paths-ignore:
      - 'docs/**'
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `pip`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `pip3`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `print`

```
          echo "BUILDER_CONTAINER=${BUILDER_CONTAINER}" >> ${GITHUB_ENV}
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `privileged`

```
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')}
          sudo docker run --privileged -d --name ${BUILDER_CONTAI...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `progress`

```
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

```

[↑ Back to docs](slow_tests_yml_docs.md)

### `pull`

```
    - cron: '30 16 * * *' # utc-8: 16:30
  # The only difference between pull_request and pull_request_target is the context in which the workflow run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `pull_request`

```
    - cron: '30 16 * * *' # utc-8: 16:30
  # The only difference between pull_request and pull_request_target is the context in which the workflow run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `pull_request_target`

```
    - cron: '30 16 * * *' # utc-8: 16:30
  # The only difference between pull_request and pull_request_target is the context in which the workflow run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `pypi`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `pysdk`

```

      - name: Install pysdk
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `pytest_parallel_infinity_conf`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && ASAN_OPTIONS=detect_leaks=0...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `python`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `python3`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && ASAN_OPTIONS=detect_leaks=0 TS...
```

[↑ Back to docs](slow_tests_yml_docs.md)


## R

### `RUNNER_WORKSPACE_PREFIX`

```
          tar --create --gzip --file=infinity.tgz .git $(git ls-files)
          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITHUB_REPOSITOR...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `RelWithDebInfo`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `Remove`

```

      - name: Remove build container
        if: always()
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `Run`

```

      - name: Run restart test
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `readlink`

```
          echo "BUILDER_CONTAINER=${BUILDER_CONTAINER}" >> ${GITHUB_ENV}
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `ready_for_review`

```
  pull_request_target:
    types: [ synchronize, ready_for_review ]
    paths-ignore:
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `ref`

```
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `refs`

```
        with:
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target') && format('refs/pull/{0}/merge', ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `reldeb`

```

  reldeb_build:
    name: reldeb_build
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `reldeb_build`

```

  reldeb_build:
    name: reldeb_build
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `reldeb_parallel`

```

  reldeb_parallel_test:
    name: reldeb_parallel_test
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `reldeb_parallel_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && cmake-build-reldeb/src/infi...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `reldeb_parallel_test`

```

  reldeb_parallel_test:
    name: reldeb_parallel_test
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `reldeb_restart_test`

```

  reldeb_restart_test:
    name: reldeb_restart_test
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `reldeb_unit_test`

```

  reldeb_unit_test:
    name: reldeb_unit_test
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `reldeb_unit_test_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && cmak...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `reldeb_unit_test_stdout`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && cmak...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `request`

```
    - cron: '30 16 * * *' # utc-8: 16:30
  # The only difference between pull_request and pull_request_target is the context in which the workflow run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `reset`

```
          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ${GITHUB_ENV}
          tar --extract --gzip --file=${ARTIFACTS_DIR}/infinity.tgz && git reset --ha...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `restart`

```

  debug_tsan_restart_test:
    name: debug_tsan_restart_test
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `restart_test`

```

  debug_tsan_restart_test:
    name: debug_tsan_restart_test
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `restart_test_tsan`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && ASAN_OPTIONS=detect_leaks=0 TS...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `root`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `run`

```
on:
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `run_cluster_test`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && rm -fr /var/infinity && python...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `run_parallel_test`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && python3 tools/run_parallel_test.py"
          sleep 1s
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `run_pytest_parallel_continuous`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && python3 tools/run_pytest_parallel_continuous.py"
          sleep...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `run_restart_test`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && ASAN_OPTIONS=detect_leaks=0 TS...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `run_restart_test_continuously`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && python3 tools/run_restart_test...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `runs`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)


## S

### `SLOW_`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && ASAN...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `Schedule`

```
on:
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `Start`

```

      - name: Start builder container
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `safe`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `schedule`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `sdk`

```

      - name: Install pysdk
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `secrets`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `self`

```
    if: ${{ github.event_name != 'pull_request_target' || contains(github.event.pull_request.labels.*.name, 'slow-test') }}
    runs-on: [ "self-hoste...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `sha`

```
        with:
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target') && format('refs/pull/{0}/merge', ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `sift_1m`

```
        run: |
          tar --directory=${RUNNER_WORKSPACE_PREFIX} --create --file=- benchmark/sift_1m/{sift_base.fvecs,sift_query.fvecs} benchmark/e...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `sift_base`

```
        run: |
          tar --directory=${RUNNER_WORKSPACE_PREFIX} --create --file=- benchmark/sift_1m/{sift_base.fvecs,sift_query.fvecs} benchmark/e...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `sift_query`

```
        run: |
          tar --directory=${RUNNER_WORKSPACE_PREFIX} --create --file=- benchmark/sift_1m/{sift_base.fvecs,sift_query.fvecs} benchmark/e...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `simple`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `sleep`

```
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && python3 tools/run_parallel_test.py"
          sleep 1s

```

[↑ Back to docs](slow_tests_yml_docs.md)

### `slow`

```
name: slow_tests

```

[↑ Back to docs](slow_tests_yml_docs.md)

### `slow_tests`

```
name: slow_tests

```

[↑ Back to docs](slow_tests_yml_docs.md)

### `src`

```
        if: ${{ !cancelled() && !failure() }}
        run: tar --create --file=- cmake-build-debug/src/{infinity,test_main} cmake-build-debug-tsan/src...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `steps`

```
    runs-on: [ "self-hosted", "slow-test" ]
    steps:
      - name: Ensure workspace ownership
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `strip`

```
          mkdir -p ${ARTIFACTS_DIR}/debug_tsan_cluster_test
          tar --directory=${ARTIFACTS_DIR}/debug_tsan_cluster_test --strip-components=2 --...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `sudo`

```
          fi
          echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}

```

[↑ Back to docs](slow_tests_yml_docs.md)

### `synchronize`

```
  pull_request_target:
    types: [ synchronize, ready_for_review ]
    paths-ignore:
```

[↑ Back to docs](slow_tests_yml_docs.md)


## T

### `TEST_CONTAINER`

```
        run: |
          TEST_CONTAINER=infinity_test_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
          echo "TEST_CONTAINER=${TEST_CONTAINER}" >>...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `TSAN_OPTIONS`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && ASAN_OPTIONS=detect_leaks=0 TS...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `The`

```
    - cron: '30 16 * * *' # utc-8: 16:30
  # The only difference between pull_request and pull_request_target is the context in which the workflow run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `tags`

```
          fetch-depth: 0
          fetch-tags: false

```

[↑ Back to docs](slow_tests_yml_docs.md)

### `tail`

```
          mkdir -p ${ARTIFACTS_DIR}/debug_unit_test && cp debug_unit_test*.log ${ARTIFACTS_DIR}/debug_unit_test/
          echo "debug unit test log" ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `tar`

```
    - cron: '30 16 * * *' # utc-8: 16:30
  # The only difference between pull_request and pull_request_target is the context in which the workflow run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `target`

```
    - cron: '30 16 * * *' # utc-8: 16:30
  # The only difference between pull_request and pull_request_target is the context in which the workflow run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `test`

```
name: slow_tests

```

[↑ Back to docs](slow_tests_yml_docs.md)

### `test_main`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `tgz`

```
        run: |
          tar --create --gzip --file=infinity.tgz .git $(git ls-files)
          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${G...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `that`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `the`

```
on:
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `then`

```
          echo "Workflow triggered by ${GITHUB_EVENT_NAME}"
          if [[ ${GITHUB_EVENT_NAME} == 'pull_request_target' ]]; then
            echo "P...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `toml`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && ASAN_OPTIONS=detect_leaks=0...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `tools`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && ASAN_OPTIONS=detect_leaks=0 TS...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `trigger`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `triggered`

```
        run: |
          echo "Workflow triggered by ${GITHUB_EVENT_NAME}"
          if [[ ${GITHUB_EVENT_NAME} == 'pull_request_target' ]]; then
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `true`

```
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

```

[↑ Back to docs](slow_tests_yml_docs.md)

### `trusted`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `tsan`

```

      - name: Build debug-tsan version
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `tsinghua`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `tuna`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `tx4`

```
        run: |
          BUILDER_CONTAINER=infinity_build_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
          echo "BUILDER_CONTAINER=${BUILDER_CONT...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `type`

```
  pull_request_target:
    types: [ synchronize, ready_for_review ]
    paths-ignore:
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `types`

```
  pull_request_target:
    types: [ synchronize, ready_for_review ]
    paths-ignore:
```

[↑ Back to docs](slow_tests_yml_docs.md)


## U

### `USER`

```
          fi
          echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}

```

[↑ Back to docs](slow_tests_yml_docs.md)

### `UTC`

```
on:
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `Unit`

```

      - name: Unit test debug version
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `Upload`

```

      - name: Upload artifacts
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `ubuntu20_clang20`

```
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')}
          sudo docker run --privileged -d --name ${BUILDER_CONTAI...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `unavailable`

```
  # — pull_request_target workflows use the workflow files from the default branch, and secrets are available.
  # — pull_request workflows use the wo...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `uninstall`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `unit`

```

  debug_unit_test:
    name: debug_unit_test
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `urandom`

```
        run: |
          BUILDER_CONTAINER=infinity_build_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
          echo "BUILDER_CONTAINER=${BUILDER_CONT...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `use`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `uses`

```
      - name: Check out code
        uses: actions/checkout@v5
        with:
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `using`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `utc`

```
  schedule:
    - cron: '30 16 * * *' # utc-8: 16:30
  # The only difference between pull_request and pull_request_target is the context in which the ...
```

[↑ Back to docs](slow_tests_yml_docs.md)


## V

### `var`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && ASAN...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `version`

```

      - name: Build debug version
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)


## W

### `Workflow`

```
        run: |
          echo "Workflow triggered by ${GITHUB_EVENT_NAME}"
          if [[ ${GITHUB_EVENT_NAME} == 'pull_request_target' ]]; then
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `when`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `which`

```
    - cron: '30 16 * * *' # utc-8: 16:30
  # The only difference between pull_request and pull_request_target is the context in which the workflow run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `with`

```
        uses: actions/checkout@v5
        with:
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target')...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `workflow`

```
on:
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-run...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `workflows`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `workspace`

```
    steps:
      - name: Ensure workspace ownership
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](slow_tests_yml_docs.md)

### `writing`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)


## X

### `xzf`

```
          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ${GITHUB_ENV}
          tar xzf ${ARTIFACTS_DIR}/infinity.tgz && git reset --hard && git clean -ffd...
```

[↑ Back to docs](slow_tests_yml_docs.md)


## Y

### `your`

```
  # Schedule the workflow to run at 00:30 UTC+8 every day
  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/ev...
```

[↑ Back to docs](slow_tests_yml_docs.md)


## Z

### `zoneinfo`

```
          echo "BUILDER_CONTAINER=${BUILDER_CONTAINER}" >> ${GITHUB_ENV}
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print...
```

[↑ Back to docs](slow_tests_yml_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
