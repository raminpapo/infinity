# Keywords Index: tests.yml

**Source:** `.github/workflows/tests.yml`
**Total Keywords:** 396

---


## A

### `ARTIFACTS_DIR`

```
                  echo "Upload coverage report of PR #${PR_NUMBER}"
                  export ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITH...
```

[↑ Back to docs](tests_yml_docs.md)

### `ASAN_OPTIONS`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && expo...
```

[↑ Back to docs](tests_yml_docs.md)

### `actions`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](tests_yml_docs.md)

### `add`

```
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')}
          sudo docker run --privileged --cap-add=NET_ADMIN -d --n...
```

[↑ Back to docs](tests_yml_docs.md)

### `address`

```
          rm -rf ${MINIO_CONTAINER} && mkdir -p ${MINIO_CONTAINER}
          sudo docker run -d --net=container:${TEST_CONTAINER} --name ${MINIO_CONTA...
```

[↑ Back to docs](tests_yml_docs.md)

### `after`

```
            done
          ' || echo "Warning: infinity*.profraw is still empty after 30s"
          ls -lh infinity*.profraw
```

[↑ Back to docs](tests_yml_docs.md)

### `already`

```
          if [[ -f "${RUNNER_WORKSPACE_PREFIX}/benchmark/golden_benchmark_sift_1_thread.log" ]]; then
              echo "golden benchmark result alre...
```

[↑ Back to docs](tests_yml_docs.md)

### `always`

```
      - name: Remove container
        if: always()
        run: |
```

[↑ Back to docs](tests_yml_docs.md)

### `and`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `api`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && python3 tools/run_http_api.py"
          sleep 1s
```

[↑ Back to docs](tests_yml_docs.md)

### `are`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](tests_yml_docs.md)

### `artifacts`

```
            if [[ -n ${PR_NUMBER} ]]; then
              PR_SHA_FP=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITHUB_REPOSITORY}/PR_${PR_NUMBER}
         ...
```

[↑ Back to docs](tests_yml_docs.md)

### `auth`

```
            # Find a PR that introduced a given commit
            gh auth login --with-token <<< "${{ secrets.GITHUB_TOKEN }}"
            PR_NUMBER=...
```

[↑ Back to docs](tests_yml_docs.md)

### `available`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](tests_yml_docs.md)

### `awk`

```
          echo "CHECK_CONTAINER=${CHECK_CONTAINER}" >> ${GITHUB_ENV}
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}...
```

[↑ Back to docs](tests_yml_docs.md)


## B

### `BUILDER_CONTAINER`

```
        run: |
          BUILDER_CONTAINER=infinity_build_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
          echo "BUILDER_CONTAINER=${BUILDER_CONT...
```

[↑ Back to docs](tests_yml_docs.md)

### `Backup`

```

      - name: Backup code
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `Build`

```

      - name: Build debug version
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `base`

```
          if [[ ${{ github.event_name }} == 'pull_request_target' ]]; then
            CHANGED_FILES=$(git diff --name-only ${{ github.event.pull_requ...
```

[↑ Back to docs](tests_yml_docs.md)

### `bash`

```
                if [ -f "$file" ]; then
                  if sudo docker exec ${CHECK_CONTAINER} bash -c "cd /infinity; clang-format-20 $file > ${file...
```

[↑ Back to docs](tests_yml_docs.md)

### `benchmark`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](tests_yml_docs.md)

### `benchmark_sift_1_thread`

```
        run: |
          if [[ -f "${RUNNER_WORKSPACE_PREFIX}/benchmark/golden_benchmark_sift_1_thread.log" ]]; then
              echo "golden benchm...
```

[↑ Back to docs](tests_yml_docs.md)

### `benchmark_sift_8_threads`

```
          echo "1 50" | ${RUNNER_WORKSPACE_PREFIX}/benchmark/knn_query_benchmark sift 200 false ${PWD}/test/data ${PWD}/db_tmp | sudo tee ${RUNNER_WOR...
```

[↑ Back to docs](tests_yml_docs.md)

### `between`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `branch`

```
  push:
    branches:
      - 'main'
```

[↑ Back to docs](tests_yml_docs.md)

### `branches`

```
  push:
    branches:
      - 'main'
```

[↑ Back to docs](tests_yml_docs.md)

### `break`

```
                    status=$(gh run view ${GITHUB_RUN_ID} --json status -q .status)
                    [ "$status" = "completed" ] && break
         ...
```

[↑ Back to docs](tests_yml_docs.md)

### `build`

```

      - name: Start builder container
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `builder`

```

      - name: Start builder container
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)


## C

### `CHANGED_FILES`

```
          if [[ ${{ github.event_name }} == 'pull_request_target' ]]; then
            CHANGED_FILES=$(git diff --name-only ${{ github.event.pull_requ...
```

[↑ Back to docs](tests_yml_docs.md)

### `CHECK_CONTAINER`

```
        run: |
          CHECK_CONTAINER=infinity_build_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
          echo "CHECK_CONTAINER=${CHECK_CONTAINER}...
```

[↑ Back to docs](tests_yml_docs.md)

### `CODECOV_COMMIT_SHA`

```
                  echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}"
                  export CODECOV_COMMIT_SHA=${{ (github.event_name == 'pull_request' || github...
```

[↑ Back to docs](tests_yml_docs.md)

### `Calculate`

```
                read -r PR_SHA PR_RUN_ID < "${PR_SHA_FP}"
                # Calculate the hash of the current workspace content
                HEAD_S...
```

[↑ Back to docs](tests_yml_docs.md)

### `Cancel`

```
                  ./scripts/upload_codecov.sh
                  echo "Cancel myself"
                  gh run cancel ${GITHUB_RUN_ID}
```

[↑ Back to docs](tests_yml_docs.md)

### `Check`

```

      - name: Check out code
        uses: actions/checkout@v5
```

[↑ Back to docs](tests_yml_docs.md)

### `Codecov`

```

      - name: Upload coverage reports to Codecov
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `Collect`

```

      - name: Collect infinity log
        if: ${{ !cancelled() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `cancel`

```
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

```

[↑ Back to docs](tests_yml_docs.md)

### `cancelled`

```
      - name: Ensure workspace ownership
        if: ${{ !cancelled() && !failure() }}
        run: |
```

[↑ Back to docs](tests_yml_docs.md)

### `cap`

```
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')}
          sudo docker run --privileged --cap-add=NET_ADMIN -d --n...
```

[↑ Back to docs](tests_yml_docs.md)

### `cat`

```
          fi
          rm -rf ${PWD}/db_tmp && mkdir -p ${PWD}/db_tmp && cat ${RUNNER_WORKSPACE_PREFIX}/benchmark/infinity_conf.toml | sed -e "s|/var/...
```

[↑ Back to docs](tests_yml_docs.md)

### `changed`

```

      - name: Check format of changed C/C++ files
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `check_benchmark_result`

```
          echo "RUNNER_WORKSPACE_PREFIX=${RUNNER_WORKSPACE_PREFIX}" >> ${GITHUB_ENV}
          chmod +x ./tools/ci_tools/check_benchmark_result.py
   ...
```

[↑ Back to docs](tests_yml_docs.md)

### `checkout`

```
      - name: Check out code
        uses: actions/checkout@v5
        with:
```

[↑ Back to docs](tests_yml_docs.md)

### `chmod`

```
          echo "RUNNER_WORKSPACE_PREFIX=${RUNNER_WORKSPACE_PREFIX}" >> ${GITHUB_ENV}
          chmod +x ./tools/ci_tools/check_benchmark_result.py
   ...
```

[↑ Back to docs](tests_yml_docs.md)

### `chown`

```
          fi
          echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}

```

[↑ Back to docs](tests_yml_docs.md)

### `ci_tools`

```
          echo "RUNNER_WORKSPACE_PREFIX=${RUNNER_WORKSPACE_PREFIX}" >> ${GITHUB_ENV}
          chmod +x ./tools/ci_tools/check_benchmark_result.py
   ...
```

[↑ Back to docs](tests_yml_docs.md)

### `clang`

```
          sudo docker run --privileged --cap-add=NET_ADMIN -d --name ${CHECK_CONTAINER} -e TZ=${TZ} \
            -v ${PWD}:/infinity infiniflow/infin...
```

[↑ Back to docs](tests_yml_docs.md)

### `clean`

```
          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ${GITHUB_ENV}
          tar --extract --gzip --file=${ARTIFACTS_DIR}/infinity.tgz && git reset --ha...
```

[↑ Back to docs](tests_yml_docs.md)

### `cmake`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](tests_yml_docs.md)

### `code`

```
jobs:
  code_static_check:
    name: code_static_check
```

[↑ Back to docs](tests_yml_docs.md)

### `code_static_check`

```
jobs:
  code_static_check:
    name: code_static_check
```

[↑ Back to docs](tests_yml_docs.md)

### `com`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](tests_yml_docs.md)

### `commit`

```
            HEAD=$(git rev-parse HEAD)
            # Find a PR that introduced a given commit
            gh auth login --with-token <<< "${{ secrets....
```

[↑ Back to docs](tests_yml_docs.md)

### `completed`

```
                    status=$(gh run view ${GITHUB_RUN_ID} --json status -q .status)
                    [ "$status" = "completed" ] && break
         ...
```

[↑ Back to docs](tests_yml_docs.md)

### `concurrency`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](tests_yml_docs.md)

### `conf`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](tests_yml_docs.md)

### `config`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](tests_yml_docs.md)

### `config_path`

```
          rm -rf ${PWD}/db_tmp && mkdir -p ${PWD}/db_tmp && cat conf/infinity_conf.toml | sed -e "s|/var/infinity|${PWD}/db_tmp|g" > ${PWD}/db_tmp/inf...
```

[↑ Back to docs](tests_yml_docs.md)

### `console`

```
          rm -rf ${MINIO_CONTAINER} && mkdir -p ${MINIO_CONTAINER}
          sudo docker run -d --net=container:${TEST_CONTAINER} --name ${MINIO_CONTA...
```

[↑ Back to docs](tests_yml_docs.md)

### `container`

```

      - name: Start builder container
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `contains`

```
    name: code_static_check
    if: ${{ github.event_name != 'pull_request_target' || contains(github.event.pull_request.labels.*.name, 'ci') }}
    r...
```

[↑ Back to docs](tests_yml_docs.md)

### `content`

```
                read -r PR_SHA PR_RUN_ID < "${PR_SHA_FP}"
                # Calculate the hash of the current workspace content
                HEAD_S...
```

[↑ Back to docs](tests_yml_docs.md)

### `context`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `cov`

```
                  echo "The workspace content hash is the same with PR #${PR_NUMBER} merged. See ${GITHUB_SERVER_URL}/${GITHUB_REPOSITORY}/actions/run...
```

[↑ Back to docs](tests_yml_docs.md)

### `coverage`

```
                  echo "The workspace content hash is the same with PR #${PR_NUMBER} merged. See ${GITHUB_SERVER_URL}/${GITHUB_REPOSITORY}/actions/run...
```

[↑ Back to docs](tests_yml_docs.md)

### `cpp`

```
            CHANGED_FILES=$(git diff --name-only ${{ github.event.pull_request.base.sha }}...${{ github.event.pull_request.head.sha }} \
             ...
```

[↑ Back to docs](tests_yml_docs.md)

### `cppm`

```
            CHANGED_FILES=$(git diff --name-only ${{ github.event.pull_request.base.sha }}...${{ github.event.pull_request.head.sha }} \
             ...
```

[↑ Back to docs](tests_yml_docs.md)

### `create`

```
          fi
          tar --create --gzip --file=infinity.tgz .git $(git ls-files)
          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GIT...
```

[↑ Back to docs](tests_yml_docs.md)

### `current`

```
                read -r PR_SHA PR_RUN_ID < "${PR_SHA_FP}"
                # Calculate the hash of the current workspace content
                HEAD_S...
```

[↑ Back to docs](tests_yml_docs.md)


## D

### `DCMAKE_BUILD_TYPE`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](tests_yml_docs.md)

### `DCODE_COVERAGE`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](tests_yml_docs.md)

### `Debug`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](tests_yml_docs.md)

### `data`

```
          rm -rf ${MINIO_CONTAINER} && mkdir -p ${MINIO_CONTAINER}
          sudo docker run -d --net=container:${TEST_CONTAINER} --name ${MINIO_CONTA...
```

[↑ Back to docs](tests_yml_docs.md)

### `dataset`

```

      - name: Prepare sift dataset
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `dataset_dir`

```
          rm -rf ${PWD}/db_tmp && mkdir -p ${PWD}/db_tmp && cat ${RUNNER_WORKSPACE_PREFIX}/benchmark/infinity_conf.toml | sed -e "s|/var/infinity|${PW...
```

[↑ Back to docs](tests_yml_docs.md)

### `db_tmp`

```
          fi
          rm -rf ${PWD}/db_tmp && mkdir -p ${PWD}/db_tmp && cat ${RUNNER_WORKSPACE_PREFIX}/benchmark/infinity_conf.toml | sed -e "s|/var/...
```

[↑ Back to docs](tests_yml_docs.md)

### `debug`

```

  debug_build:
    name: debug_build
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_build`

```

  debug_build:
    name: debug_build
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_http`

```

  debug_http_test:
    name: debug_http_test
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_http_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && export LLVM_PROFILE_FILE="i...
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_http_test`

```

  debug_http_test:
    name: debug_http_test
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_parallel`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && export LLVM_PROFILE_FILE="i...
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_parallel_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && export LLVM_PROFILE_FILE="i...
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_parallel_test`

```
        run: |
          mkdir -p ${ARTIFACTS_DIR}/debug_parallel_test && cp debug_parallel_stderr.log ${ARTIFACTS_DIR}/debug_parallel_test/
         ...
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_pysdk`

```

  debug_pysdk_test:
    name: debug_pysdk_test
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_pysdk_parallel_test`

```

  debug_pysdk_parallel_test:
    name: debug_pysdk_parallel_test
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_pysdk_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && export LLVM_PROFILE_FILE="i...
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_pysdk_test`

```

  debug_pysdk_test:
    name: debug_pysdk_test
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_restart_test`

```

  debug_restart_test:
    name: debug_restart_test
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_sqllogic_test`

```
        run: |
          mkdir -p ${ARTIFACTS_DIR}/debug_sqllogic_test/ && cp debug_sqllogictest*.log ${ARTIFACTS_DIR}/debug_sqllogic_test/
          ...
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_sqllogical_test`

```

  debug_sqllogical_test:
    name: debug_sqllogical_test
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_sqllogictest`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && export LLVM_PROFILE_FILE="i...
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_sqllogictest_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && export LLVM_PROFILE_FILE="i...
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_unit_test`

```

  debug_unit_test:
    name: debug_unit_test
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_unit_test_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && expo...
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_unit_test_stdout`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && expo...
```

[↑ Back to docs](tests_yml_docs.md)

### `debug_upload_codecov`

```

  debug_upload_codecov:
    name: debug_upload_codecov
```

[↑ Back to docs](tests_yml_docs.md)

### `default`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](tests_yml_docs.md)

### `depth`

```
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target') && format('refs/pull/{0}/merge', github.event.p...
```

[↑ Back to docs](tests_yml_docs.md)

### `details`

```
                if [[ ${HEAD_SHA} == ${PR_SHA} ]]; then
                  echo "The workspace content hash is the same with PR #${PR_NUMBER} merged. S...
```

[↑ Back to docs](tests_yml_docs.md)

### `detect_leaks`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && expo...
```

[↑ Back to docs](tests_yml_docs.md)

### `dev`

```
        run: |
          CHECK_CONTAINER=infinity_build_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
          echo "CHECK_CONTAINER=${CHECK_CONTAINER}...
```

[↑ Back to docs](tests_yml_docs.md)

### `diff`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `difference`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `directory`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](tests_yml_docs.md)

### `docker`

```
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')}
          sudo docker run --privileged --cap-add=NET_ADMIN -d --n...
```

[↑ Back to docs](tests_yml_docs.md)

### `docs`

```
    paths-ignore:
      - 'docs/**'
      - '*.md'
```

[↑ Back to docs](tests_yml_docs.md)

### `done`

```
                    sleep 5
                  done
                  exit 1
```

[↑ Back to docs](tests_yml_docs.md)


## E

### `Ensure`

```
    steps:
      - name: Ensure workspace ownership
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `echo`

```
        run: |
          echo "Workflow triggered by ${GITHUB_EVENT_NAME}"
          if [[ ${GITHUB_EVENT_NAME} == 'pull_request_target' ]]; then
```

[↑ Back to docs](tests_yml_docs.md)

### `edu`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](tests_yml_docs.md)

### `else`

```
            fi
          else
            PR_NUMBER=${{ github.event.pull_request.number }}
```

[↑ Back to docs](tests_yml_docs.md)

### `empty`

```
            done
          ' || echo "Warning: infinity*.profraw is still empty after 30s"
          ls -lh infinity*.profraw
```

[↑ Back to docs](tests_yml_docs.md)

### `etc`

```
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target') && format('refs/pull/{0}/merge', github.event.p...
```

[↑ Back to docs](tests_yml_docs.md)

### `event`

```
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

[↑ Back to docs](tests_yml_docs.md)

### `event_name`

```
    name: code_static_check
    if: ${{ github.event_name != 'pull_request_target' || contains(github.event.pull_request.labels.*.name, 'ci') }}
    r...
```

[↑ Back to docs](tests_yml_docs.md)

### `exec`

```
                if [ -f "$file" ]; then
                  if sudo docker exec ${CHECK_CONTAINER} bash -c "cd /infinity; clang-format-20 $file > ${file...
```

[↑ Back to docs](tests_yml_docs.md)

### `exists`

```
          if [[ -f "${RUNNER_WORKSPACE_PREFIX}/benchmark/golden_benchmark_sift_1_thread.log" ]]; then
              echo "golden benchmark result alre...
```

[↑ Back to docs](tests_yml_docs.md)

### `exit`

```
                  done
                  exit 1
                fi
```

[↑ Back to docs](tests_yml_docs.md)

### `export`

```
                  echo "Upload coverage report of PR #${PR_NUMBER}"
                  export ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITH...
```

[↑ Back to docs](tests_yml_docs.md)

### `extract`

```
          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ${GITHUB_ENV}
          tar --extract --gzip --file=${ARTIFACTS_DIR}/infinity.tgz && git reset --ha...
```

[↑ Back to docs](tests_yml_docs.md)


## F

### `Find`

```
            HEAD=$(git rev-parse HEAD)
            # Find a PR that introduced a given commit
            gh auth login --with-token <<< "${{ secrets....
```

[↑ Back to docs](tests_yml_docs.md)

### `failure`

```
      - name: Ensure workspace ownership
        if: ${{ !cancelled() && !failure() }}
        run: |
```

[↑ Back to docs](tests_yml_docs.md)

### `false`

```
          fetch-depth: 0
          fetch-tags: false

```

[↑ Back to docs](tests_yml_docs.md)

### `fetch`

```
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target') && format('refs/pull/{0}/merge', github.event.p...
```

[↑ Back to docs](tests_yml_docs.md)

### `ffdx`

```
          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ${GITHUB_ENV}
          tar --extract --gzip --file=${ARTIFACTS_DIR}/infinity.tgz && git reset --ha...
```

[↑ Back to docs](tests_yml_docs.md)

### `file`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](tests_yml_docs.md)

### `filename`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && llvm-profdata-20 merge -sparse infinity-*.profraw -o coverage.pr...
```

[↑ Back to docs](tests_yml_docs.md)

### `files`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](tests_yml_docs.md)

### `filter`

```
          sleep 5s
          if ! sudo docker ps --filter "name=${MINIO_CONTAINER}" --filter "status=running" | grep -q ${MINIO_CONTAINER}; then
     ...
```

[↑ Back to docs](tests_yml_docs.md)

### `find`

```
          timeout 30s bash -c '
            until find . -name "infinity*.profraw" -size +0 | grep -q .; do
              sleep 1s
```

[↑ Back to docs](tests_yml_docs.md)

### `for`

```
  pull_request_target:
    types: [ synchronize, ready_for_review ]
    paths-ignore:
```

[↑ Back to docs](tests_yml_docs.md)

### `format`

```
        with:
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target') && format('refs/pull/{0}/merge', ...
```

[↑ Back to docs](tests_yml_docs.md)

### `formatted`

```
                if [ -f "$file" ]; then
                  if sudo docker exec ${CHECK_CONTAINER} bash -c "cd /infinity; clang-format-20 $file > ${file...
```

[↑ Back to docs](tests_yml_docs.md)

### `from`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](tests_yml_docs.md)


## G

### `GITHUB_ENV`

```
          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITHUB_REPOSITORY}/${GITHUB_RUN_ID}
          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ...
```

[↑ Back to docs](tests_yml_docs.md)

### `GITHUB_EVENT_NAME`

```
        run: |
          echo "Workflow triggered by ${GITHUB_EVENT_NAME}"
          if [[ ${GITHUB_EVENT_NAME} == 'pull_request_target' ]]; then
```

[↑ Back to docs](tests_yml_docs.md)

### `GITHUB_REF_NAME`

```
          echo "CODECOV_COMMIT_SHA=${CODECOV_COMMIT_SHA}"
          export GITHUB_REF_NAME=${{ github.ref_name }}
          echo "GITHUB_REF_NAME=${GI...
```

[↑ Back to docs](tests_yml_docs.md)

### `GITHUB_REPOSITORY`

```
            if [[ -n ${PR_NUMBER} ]]; then
              PR_SHA_FP=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITHUB_REPOSITORY}/PR_${PR_NUMBER}
         ...
```

[↑ Back to docs](tests_yml_docs.md)

### `GITHUB_RUN_ID`

```
                  echo "Cancel myself"
                  gh run cancel ${GITHUB_RUN_ID}
                  while true; do
```

[↑ Back to docs](tests_yml_docs.md)

### `GITHUB_SERVER_URL`

```
                if [[ ${HEAD_SHA} == ${PR_SHA} ]]; then
                  echo "The workspace content hash is the same with PR #${PR_NUMBER} merged. S...
```

[↑ Back to docs](tests_yml_docs.md)

### `GITHUB_TOKEN`

```
            # Find a PR that introduced a given commit
            gh auth login --with-token <<< "${{ secrets.GITHUB_TOKEN }}"
            PR_NUMBER=...
```

[↑ Back to docs](tests_yml_docs.md)

### `GITHUB_WORKSPACE`

```
          fi
          echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}

```

[↑ Back to docs](tests_yml_docs.md)

### `Generate`

```

      - name: Generate LCOV report
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `Golden`

```

      - name: Golden benchmark sift
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `git`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](tests_yml_docs.md)

### `github`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](tests_yml_docs.md)

### `given`

```
            HEAD=$(git rev-parse HEAD)
            # Find a PR that introduced a given commit
            gh auth login --with-token <<< "${{ secrets....
```

[↑ Back to docs](tests_yml_docs.md)

### `global`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](tests_yml_docs.md)

### `golden`

```
        run: |
          if [[ -f "${RUNNER_WORKSPACE_PREFIX}/benchmark/golden_benchmark_sift_1_thread.log" ]]; then
              echo "golden benchm...
```

[↑ Back to docs](tests_yml_docs.md)

### `golden_benchmark_sift_1_thread`

```
        run: |
          if [[ -f "${RUNNER_WORKSPACE_PREFIX}/benchmark/golden_benchmark_sift_1_thread.log" ]]; then
              echo "golden benchm...
```

[↑ Back to docs](tests_yml_docs.md)

### `golden_benchmark_sift_8_threads`

```
          echo "1 50" | ${RUNNER_WORKSPACE_PREFIX}/benchmark/knn_query_benchmark sift 200 false ${PWD}/test/data ${PWD}/db_tmp | sudo tee ${RUNNER_WOR...
```

[↑ Back to docs](tests_yml_docs.md)

### `grep`

```
            CHANGED_FILES=$(git diff --name-only ${{ github.event.pull_request.base.sha }}...${{ github.event.pull_request.head.sha }} \
             ...
```

[↑ Back to docs](tests_yml_docs.md)

### `group`

```
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

[↑ Back to docs](tests_yml_docs.md)

### `gtest_also_run_disabled_tests`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && expo...
```

[↑ Back to docs](tests_yml_docs.md)

### `gtest_filter`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && expo...
```

[↑ Back to docs](tests_yml_docs.md)

### `gzip`

```
          fi
          tar --create --gzip --file=infinity.tgz .git $(git ls-files)
          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GIT...
```

[↑ Back to docs](tests_yml_docs.md)


## H

### `HAS_ERROR`

```
              readarray -t files <<< "$CHANGED_FILES"
              HAS_ERROR=0

```

[↑ Back to docs](tests_yml_docs.md)

### `HEAD`

```
          if [[ ${GITHUB_EVENT_NAME} != 'pull_request_target' ]]; then
            HEAD=$(git rev-parse HEAD)
            # Find a PR that introduced ...
```

[↑ Back to docs](tests_yml_docs.md)

### `HEAD_SHA`

```
                # Calculate the hash of the current workspace content
                HEAD_SHA=$(git rev-parse HEAD^{tree})
                if [[ ${HE...
```

[↑ Back to docs](tests_yml_docs.md)

### `HOME`

```
        run: |
          RUNNER_WORKSPACE_PREFIX=${RUNNER_WORKSPACE_PREFIX:-${HOME}}
          echo "RUNNER_WORKSPACE_PREFIX=${RUNNER_WORKSPACE_PREFIX...
```

[↑ Back to docs](tests_yml_docs.md)

### `HTTP`

```

      - name: Run HTTP infinity test debug version
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `hard`

```
          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ${GITHUB_ENV}
          tar --extract --gzip --file=${ARTIFACTS_DIR}/infinity.tgz && git reset --ha...
```

[↑ Back to docs](tests_yml_docs.md)

### `hash`

```
                read -r PR_SHA PR_RUN_ID < "${PR_SHA_FP}"
                # Calculate the hash of the current workspace content
                HEAD_S...
```

[↑ Back to docs](tests_yml_docs.md)

### `head`

```
                  echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}"
                  export CODECOV_COMMIT_SHA=${{ (github.event_name == 'pull_request' || github...
```

[↑ Back to docs](tests_yml_docs.md)

### `host`

```
    if: ${{ github.event_name != 'pull_request_target' || contains(github.event.pull_request.labels.*.name, 'ci') }}
    runs-on: [ "self-hosted", "in...
```

[↑ Back to docs](tests_yml_docs.md)

### `hosted`

```
    if: ${{ github.event_name != 'pull_request_target' || contains(github.event.pull_request.labels.*.name, 'ci') }}
    runs-on: [ "self-hosted", "in...
```

[↑ Back to docs](tests_yml_docs.md)

### `hpp`

```
            CHANGED_FILES=$(git diff --name-only ${{ github.event.pull_request.base.sha }}...${{ github.event.pull_request.head.sha }} \
             ...
```

[↑ Back to docs](tests_yml_docs.md)

### `http`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](tests_yml_docs.md)

### `https`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](tests_yml_docs.md)


## I

### `Install`

```

      - name: Install pysdk
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `ignore`

```
      - '*.*.*'
    paths-ignore:
      - 'docs/**'
```

[↑ Back to docs](tests_yml_docs.md)

### `infiniflow`

```
          sudo docker run --privileged --cap-add=NET_ADMIN -d --name ${CHECK_CONTAINER} -e TZ=${TZ} \
            -v ${PWD}:/infinity infiniflow/infin...
```

[↑ Back to docs](tests_yml_docs.md)

### `infinity`

```
    if: ${{ github.event_name != 'pull_request_target' || contains(github.event.pull_request.labels.*.name, 'ci') }}
    runs-on: [ "self-hosted", "in...
```

[↑ Back to docs](tests_yml_docs.md)

### `infinity_build_`

```
        run: |
          CHECK_CONTAINER=infinity_build_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
          echo "CHECK_CONTAINER=${CHECK_CONTAINER}...
```

[↑ Back to docs](tests_yml_docs.md)

### `infinity_builder`

```
          sudo docker run --privileged --cap-add=NET_ADMIN -d --name ${CHECK_CONTAINER} -e TZ=${TZ} \
            -v ${PWD}:/infinity infiniflow/infin...
```

[↑ Back to docs](tests_yml_docs.md)

### `infinity_conf`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && export LLVM_PROFILE_FILE="i...
```

[↑ Back to docs](tests_yml_docs.md)

### `infinity_dir`

```
          rm -rf ${PWD}/db_tmp && mkdir -p ${PWD}/db_tmp && cat ${RUNNER_WORKSPACE_PREFIX}/benchmark/infinity_conf.toml | sed -e "s|/var/infinity|${PW...
```

[↑ Back to docs](tests_yml_docs.md)

### `infinity_path`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && python3 tools/run_restart_test...
```

[↑ Back to docs](tests_yml_docs.md)

### `infinity_sdk`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](tests_yml_docs.md)

### `infinity_test_`

```
        run: |
          TEST_CONTAINER=infinity_test_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
          echo "TEST_CONTAINER=${TEST_CONTAINER}" >>...
```

[↑ Back to docs](tests_yml_docs.md)

### `install`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](tests_yml_docs.md)

### `instr`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && llvm-profdata-20 merge -sparse infinity-*.profraw -o coverage.pr...
```

[↑ Back to docs](tests_yml_docs.md)

### `introduced`

```
            HEAD=$(git rev-parse HEAD)
            # Find a PR that introduced a given commit
            gh auth login --with-token <<< "${{ secrets....
```

[↑ Back to docs](tests_yml_docs.md)


## J

### `jobs`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](tests_yml_docs.md)

### `join`

```
          if [[ ${GITHUB_EVENT_NAME} == 'pull_request_target' ]]; then
            echo "PR labels: ${{ join(github.event.pull_request.labels.*.name, ...
```

[↑ Back to docs](tests_yml_docs.md)

### `json`

```
            gh auth login --with-token <<< "${{ secrets.GITHUB_TOKEN }}"
            PR_NUMBER=$(gh pr list --search ${HEAD} --state merged --json num...
```

[↑ Back to docs](tests_yml_docs.md)


## K

### `knn_import_benchmark`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](tests_yml_docs.md)

### `knn_query_benchmark`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](tests_yml_docs.md)


## L

### `LCOV`

```

      - name: Generate LCOV report
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `LLVM_PROFILE_DUMP_ON_EXIT`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && export LLVM_PROFILE_FILE="i...
```

[↑ Back to docs](tests_yml_docs.md)

### `LLVM_PROFILE_FILE`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && expo...
```

[↑ Back to docs](tests_yml_docs.md)

### `Latest`

```

      - name: Latest benchmark sift
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `labels`

```
    name: code_static_check
    if: ${{ github.event_name != 'pull_request_target' || contains(github.event.pull_request.labels.*.name, 'ci') }}
    r...
```

[↑ Back to docs](tests_yml_docs.md)

### `last`

```
          mkdir -p ${ARTIFACTS_DIR}/debug_restart_test && cp restart_test*.log* ${ARTIFACTS_DIR}/debug_restart_test/
          echo "debug_restart_tes...
```

[↑ Back to docs](tests_yml_docs.md)

### `lcov`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && llvm-profdata-20 merge -sparse infinity-*.profraw -o coverage.pr...
```

[↑ Back to docs](tests_yml_docs.md)

### `lines`

```
          head -10 coverage.lcov
          echo "LCOV file lines: $(wc -l < coverage.lcov)"
          mkdir -p ${ARTIFACTS_DIR}/coverage/debug_unit_te...
```

[↑ Back to docs](tests_yml_docs.md)

### `list`

```
            gh auth login --with-token <<< "${{ secrets.GITHUB_TOKEN }}"
            PR_NUMBER=$(gh pr list --search ${HEAD} --state merged --json num...
```

[↑ Back to docs](tests_yml_docs.md)

### `llvm`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && llvm-profdata-20 merge -sparse infinity-*.profraw -o coverage.pr...
```

[↑ Back to docs](tests_yml_docs.md)

### `local_infinity`

```
        if: ${{ !cancelled() && !failure() }}
        run: tar -cf - cmake-build-reldeb/src/{infinity,test_main} cmake-build-reldeb/benchmark/local_in...
```

[↑ Back to docs](tests_yml_docs.md)

### `localtime`

```
          echo "CHECK_CONTAINER=${CHECK_CONTAINER}" >> ${GITHUB_ENV}
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}...
```

[↑ Back to docs](tests_yml_docs.md)

### `log`

```
            # Find a PR that introduced a given commit
            gh auth login --with-token <<< "${{ secrets.GITHUB_TOKEN }}"
            PR_NUMBER=...
```

[↑ Back to docs](tests_yml_docs.md)

### `login`

```
            # Find a PR that introduced a given commit
            gh auth login --with-token <<< "${{ secrets.GITHUB_TOKEN }}"
            PR_NUMBER=...
```

[↑ Back to docs](tests_yml_docs.md)


## M

### `MINIO_CONTAINER`

```
        run: |
          MINIO_CONTAINER=minio_${TEST_CONTAINER}
          echo "MINIO_CONTAINER=${MINIO_CONTAINER}" >> ${GITHUB_ENV}
```

[↑ Back to docs](tests_yml_docs.md)

### `MINIO_ROOT_PASSWORD`

```
          rm -rf ${MINIO_CONTAINER} && mkdir -p ${MINIO_CONTAINER}
          sudo docker run -d --net=container:${TEST_CONTAINER} --name ${MINIO_CONTA...
```

[↑ Back to docs](tests_yml_docs.md)

### `MINIO_ROOT_USER`

```
          rm -rf ${MINIO_CONTAINER} && mkdir -p ${MINIO_CONTAINER}
          sudo docker run -d --net=container:${TEST_CONTAINER} --name ${MINIO_CONTA...
```

[↑ Back to docs](tests_yml_docs.md)

### `Minio`

```
          if ! sudo docker ps --filter "name=${MINIO_CONTAINER}" --filter "status=running" | grep -q ${MINIO_CONTAINER}; then
              echo "Mini...
```

[↑ Back to docs](tests_yml_docs.md)

### `main`

```
    branches:
      - 'main'
      - '*.*.*'
```

[↑ Back to docs](tests_yml_docs.md)

### `merge`

```
        with:
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target') && format('refs/pull/{0}/merge', ...
```

[↑ Back to docs](tests_yml_docs.md)

### `merged`

```
            gh auth login --with-token <<< "${{ secrets.GITHUB_TOKEN }}"
            PR_NUMBER=$(gh pr list --search ${HEAD} --state merged --json num...
```

[↑ Back to docs](tests_yml_docs.md)

### `minio`

```

      - name: Start minio container
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `minio_`

```
        run: |
          MINIO_CONTAINER=minio_${TEST_CONTAINER}
          echo "MINIO_CONTAINER=${MINIO_CONTAINER}" >> ${GITHUB_ENV}
```

[↑ Back to docs](tests_yml_docs.md)

### `minioadmin`

```
          rm -rf ${MINIO_CONTAINER} && mkdir -p ${MINIO_CONTAINER}
          sudo docker run -d --net=container:${TEST_CONTAINER} --name ${MINIO_CONTA...
```

[↑ Back to docs](tests_yml_docs.md)

### `mkdir`

```
            echo "PR #${PR_NUMBER} workspace content hash: ${PR_SHA}"
            mkdir -p ${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITHUB_REPOSITORY}
 ...
```

[↑ Back to docs](tests_yml_docs.md)

### `myself`

```
                  ./scripts/upload_codecov.sh
                  echo "Cancel myself"
                  gh run cancel ${GITHUB_RUN_ID}
```

[↑ Back to docs](tests_yml_docs.md)


## N

### `NET_ADMIN`

```
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')}
          sudo docker run --privileged --cap-add=NET_ADMIN -d --n...
```

[↑ Back to docs](tests_yml_docs.md)

### `Ninja`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](tests_yml_docs.md)

### `name`

```
name: tests

```

[↑ Back to docs](tests_yml_docs.md)

### `needs`

```
    runs-on: [ "self-hosted", "infinity-build" ]
    needs: code_static_check
    steps:
```

[↑ Back to docs](tests_yml_docs.md)

### `net`

```
              | grep -v 'third_party/' \
              | grep -v 'network/' \
              | grep -v 'parser/' || true)
```

[↑ Back to docs](tests_yml_docs.md)

### `network`

```
              | grep -v 'third_party/' \
              | grep -v 'network/' \
              | grep -v 'parser/' || true)
```

[↑ Back to docs](tests_yml_docs.md)

### `not`

```
          if ! sudo docker ps --filter "name=${MINIO_CONTAINER}" --filter "status=running" | grep -q ${MINIO_CONTAINER}; then
              echo "Mini...
```

[↑ Back to docs](tests_yml_docs.md)

### `null`

```
                if [ -f "$file" ]; then
                  if sudo docker exec ${CHECK_CONTAINER} bash -c "cd /infinity; clang-format-20 $file > ${file...
```

[↑ Back to docs](tests_yml_docs.md)

### `number`

```
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

[↑ Back to docs](tests_yml_docs.md)


## O

### `only`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `out`

```

      - name: Check out code
        uses: actions/checkout@v5
```

[↑ Back to docs](tests_yml_docs.md)

### `ownership`

```
    steps:
      - name: Ensure workspace ownership
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)


## P

### `PR_`

```
            gh auth login --with-token <<< "${{ secrets.GITHUB_TOKEN }}"
            PR_NUMBER=$(gh pr list --search ${HEAD} --state merged --json num...
```

[↑ Back to docs](tests_yml_docs.md)

### `PR_NUMBER`

```
            gh auth login --with-token <<< "${{ secrets.GITHUB_TOKEN }}"
            PR_NUMBER=$(gh pr list --search ${HEAD} --state merged --json num...
```

[↑ Back to docs](tests_yml_docs.md)

### `PR_RUN_ID`

```
              if [[ -f ${PR_SHA_FP} ]]; then
                read -r PR_SHA PR_RUN_ID < "${PR_SHA_FP}"
                # Calculate the hash of the cur...
```

[↑ Back to docs](tests_yml_docs.md)

### `PR_SHA`

```
            if [[ -n ${PR_NUMBER} ]]; then
              PR_SHA_FP=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITHUB_REPOSITORY}/PR_${PR_NUMBER}
         ...
```

[↑ Back to docs](tests_yml_docs.md)

### `PR_SHA_FP`

```
            if [[ -n ${PR_NUMBER} ]]; then
              PR_SHA_FP=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITHUB_REPOSITORY}/PR_${PR_NUMBER}
         ...
```

[↑ Back to docs](tests_yml_docs.md)

### `PWD`

```
          sudo docker run --privileged --cap-add=NET_ADMIN -d --name ${CHECK_CONTAINER} -e TZ=${TZ} \
            -v ${PWD}:/infinity infiniflow/infin...
```

[↑ Back to docs](tests_yml_docs.md)

### `Prepare`

```
    steps:
      - name: Prepare code
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `parallel`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && export LLVM_PROFILE_FILE="i...
```

[↑ Back to docs](tests_yml_docs.md)

### `parse`

```
          if [[ ${GITHUB_EVENT_NAME} != 'pull_request_target' ]]; then
            HEAD=$(git rev-parse HEAD)
            # Find a PR that introduced ...
```

[↑ Back to docs](tests_yml_docs.md)

### `parser`

```
              | grep -v 'network/' \
              | grep -v 'parser/' || true)

```

[↑ Back to docs](tests_yml_docs.md)

### `paths`

```
      - '*.*.*'
    paths-ignore:
      - 'docs/**'
```

[↑ Back to docs](tests_yml_docs.md)

### `pip`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](tests_yml_docs.md)

### `pip3`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](tests_yml_docs.md)

### `pkill`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "pkill infinity"

```

[↑ Back to docs](tests_yml_docs.md)

### `print`

```
          echo "CHECK_CONTAINER=${CHECK_CONTAINER}" >> ${GITHUB_ENV}
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}...
```

[↑ Back to docs](tests_yml_docs.md)

### `privileged`

```
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')}
          sudo docker run --privileged --cap-add=NET_ADMIN -d --n...
```

[↑ Back to docs](tests_yml_docs.md)

### `profdata`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && llvm-profdata-20 merge -sparse infinity-*.profraw -o coverage.pr...
```

[↑ Back to docs](tests_yml_docs.md)

### `profile`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && llvm-profdata-20 merge -sparse infinity-*.profraw -o coverage.pr...
```

[↑ Back to docs](tests_yml_docs.md)

### `profraw`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && expo...
```

[↑ Back to docs](tests_yml_docs.md)

### `progress`

```
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

```

[↑ Back to docs](tests_yml_docs.md)

### `pull`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `pull_request`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `pull_request_target`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `push`

```
on:
  push:
    branches:
```

[↑ Back to docs](tests_yml_docs.md)

### `pypi`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](tests_yml_docs.md)

### `pysdk`

```

      - name: Install pysdk
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `pytest_parallel_infinity_conf`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && export LLVM_PROFILE_FILE="i...
```

[↑ Back to docs](tests_yml_docs.md)

### `pytest_parallel_infinity_minio`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && cmake-build-reldeb/src/infi...
```

[↑ Back to docs](tests_yml_docs.md)

### `python`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](tests_yml_docs.md)

### `python3`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && python3 tools/sqllogictest.py"
          sleep 1s
```

[↑ Back to docs](tests_yml_docs.md)


## Q

### `quay`

```
          rm -rf ${MINIO_CONTAINER} && mkdir -p ${MINIO_CONTAINER}
          sudo docker run -d --net=container:${TEST_CONTAINER} --name ${MINIO_CONTA...
```

[↑ Back to docs](tests_yml_docs.md)


## R

### `RUNNER_WORKSPACE_PREFIX`

```
            if [[ -n ${PR_NUMBER} ]]; then
              PR_SHA_FP=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITHUB_REPOSITORY}/PR_${PR_NUMBER}
         ...
```

[↑ Back to docs](tests_yml_docs.md)

### `RelWithDebInfo`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](tests_yml_docs.md)

### `Remove`

```

      - name: Remove container
        if: always()
```

[↑ Back to docs](tests_yml_docs.md)

### `Run`

```

      - name: Run sqllogictest debug version
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `read`

```
  pull_request_target:
    types: [ synchronize, ready_for_review ]
    paths-ignore:
```

[↑ Back to docs](tests_yml_docs.md)

### `readarray`

```

              readarray -t files <<< "$CHANGED_FILES"
              HAS_ERROR=0
```

[↑ Back to docs](tests_yml_docs.md)

### `readlink`

```
          echo "CHECK_CONTAINER=${CHECK_CONTAINER}" >> ${GITHUB_ENV}
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}...
```

[↑ Back to docs](tests_yml_docs.md)

### `ready_for_review`

```
  pull_request_target:
    types: [ synchronize, ready_for_review ]
    paths-ignore:
```

[↑ Back to docs](tests_yml_docs.md)

### `ref`

```
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

[↑ Back to docs](tests_yml_docs.md)

### `ref_name`

```
          echo "CODECOV_COMMIT_SHA=${CODECOV_COMMIT_SHA}"
          export GITHUB_REF_NAME=${{ github.ref_name }}
          echo "GITHUB_REF_NAME=${GI...
```

[↑ Back to docs](tests_yml_docs.md)

### `refs`

```
        with:
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target') && format('refs/pull/{0}/merge', ...
```

[↑ Back to docs](tests_yml_docs.md)

### `regex`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && llvm-profdata-20 merge -sparse infinity-*.profraw -o coverage.pr...
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb`

```

  reldeb_build:
    name: reldeb_build
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_benchmark`

```

  reldeb_benchmark:
    name: reldeb_benchmark
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_build`

```

  reldeb_build:
    name: reldeb_build
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_http`

```

  reldeb_http_test:
    name: reldeb_http_test
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_http_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && cmake-build-reldeb/src/infi...
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_http_test`

```

  reldeb_http_test:
    name: reldeb_http_test
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_minio_parallel`

```

  reldeb_minio_parallel_test:
    name: reldeb_minio_parallel_test
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_minio_parallel_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && cmake-build-reldeb/src/infi...
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_minio_parallel_test`

```

  reldeb_minio_parallel_test:
    name: reldeb_minio_parallel_test
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_minio_pysdk`

```

  reldeb_minio_pysdk_test:
    name: reldeb_minio_pysdk_test
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_minio_pysdk_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && cmake-build-reldeb/src/infi...
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_minio_pysdk_test`

```

  reldeb_minio_pysdk_test:
    name: reldeb_minio_pysdk_test
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_pysdk`

```

  reldeb_pysdk_test:
    name: reldeb_pysdk_test
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_pysdk_parallel`

```

  reldeb_pysdk_parallel_test:
    name: reldeb_pysdk_parallel_test
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_pysdk_parallel_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && cmake-build-reldeb/src/infi...
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_pysdk_parallel_test`

```

  reldeb_pysdk_parallel_test:
    name: reldeb_pysdk_parallel_test
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_pysdk_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && cmake-build-reldeb/src/infi...
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_pysdk_test`

```

  reldeb_pysdk_test:
    name: reldeb_pysdk_test
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_sqllogic_test`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && cmake-build-reldeb/src/infi...
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_sqllogic_test_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && cmake-build-reldeb/src/infi...
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_sqllogical_test`

```

  reldeb_sqllogical_test:
    name: reldeb_sqllogical_test
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_unit_test`

```

  reldeb_unit_test:
    name: reldeb_unit_test
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_unit_test_stderr`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && cmak...
```

[↑ Back to docs](tests_yml_docs.md)

### `reldeb_unit_test_stdout`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && cmak...
```

[↑ Back to docs](tests_yml_docs.md)

### `remote`

```

      - name: Run pysdk remote infinity test debug version
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `report`

```
                  echo "The workspace content hash is the same with PR #${PR_NUMBER} merged. See ${GITHUB_SERVER_URL}/${GITHUB_REPOSITORY}/actions/run...
```

[↑ Back to docs](tests_yml_docs.md)

### `reports`

```

      - name: Upload coverage reports to Codecov
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `request`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `reset`

```
          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ${GITHUB_ENV}
          tar --extract --gzip --file=${ARTIFACTS_DIR}/infinity.tgz && git reset --ha...
```

[↑ Back to docs](tests_yml_docs.md)

### `restart`

```

  debug_restart_test:
    name: debug_restart_test
```

[↑ Back to docs](tests_yml_docs.md)

### `restart_test`

```

  debug_restart_test:
    name: debug_restart_test
```

[↑ Back to docs](tests_yml_docs.md)

### `result`

```
          echo "RUNNER_WORKSPACE_PREFIX=${RUNNER_WORKSPACE_PREFIX}" >> ${GITHUB_ENV}
          chmod +x ./tools/ci_tools/check_benchmark_result.py
   ...
```

[↑ Back to docs](tests_yml_docs.md)

### `rev`

```
  pull_request_target:
    types: [ synchronize, ready_for_review ]
    paths-ignore:
```

[↑ Back to docs](tests_yml_docs.md)

### `root`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](tests_yml_docs.md)

### `run`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `run_http_api`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && python3 tools/run_http_api.py"
          sleep 1s
```

[↑ Back to docs](tests_yml_docs.md)

### `run_parallel_test`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && python3 tools/run_parallel_test.py"
          sleep 1s
```

[↑ Back to docs](tests_yml_docs.md)

### `run_pysdk_remote_infinity_test`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && python3 tools/run_pysdk_remote_infinity_test.py"
          sleep...
```

[↑ Back to docs](tests_yml_docs.md)

### `run_restart_test`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && python3 tools/run_restart_test...
```

[↑ Back to docs](tests_yml_docs.md)

### `running`

```
          sleep 5s
          if ! sudo docker ps --filter "name=${MINIO_CONTAINER}" --filter "status=running" | grep -q ${MINIO_CONTAINER}; then
     ...
```

[↑ Back to docs](tests_yml_docs.md)

### `runs`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)


## S

### `SLOW_`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "mkdir -p /var/infinity && cd /infinity/ && expo...
```

[↑ Back to docs](tests_yml_docs.md)

### `See`

```
                if [[ ${HEAD_SHA} == ${PR_SHA} ]]; then
                  echo "The workspace content hash is the same with PR #${PR_NUMBER} merged. S...
```

[↑ Back to docs](tests_yml_docs.md)

### `Start`

```

      - name: Start builder container
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `Stop`

```

      - name: Stop infinity debug version
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `safe`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](tests_yml_docs.md)

### `same`

```
                if [[ ${HEAD_SHA} == ${PR_SHA} ]]; then
                  echo "The workspace content hash is the same with PR #${PR_NUMBER} merged. S...
```

[↑ Back to docs](tests_yml_docs.md)

### `scripts`

```
                  echo "CODECOV_COMMIT_SHA=${CODECOV_COMMIT_SHA}"
                  ./scripts/upload_codecov.sh
                  echo "Cancel myself"
```

[↑ Back to docs](tests_yml_docs.md)

### `sdk`

```

      - name: Install pysdk
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `search`

```
            gh auth login --with-token <<< "${{ secrets.GITHUB_TOKEN }}"
            PR_NUMBER=$(gh pr list --search ${HEAD} --state merged --json num...
```

[↑ Back to docs](tests_yml_docs.md)

### `secrets`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](tests_yml_docs.md)

### `sed`

```
          fi
          rm -rf ${PWD}/db_tmp && mkdir -p ${PWD}/db_tmp && cat ${RUNNER_WORKSPACE_PREFIX}/benchmark/infinity_conf.toml | sed -e "s|/var/...
```

[↑ Back to docs](tests_yml_docs.md)

### `self`

```
    if: ${{ github.event_name != 'pull_request_target' || contains(github.event.pull_request.labels.*.name, 'ci') }}
    runs-on: [ "self-hosted", "in...
```

[↑ Back to docs](tests_yml_docs.md)

### `server`

```
          rm -rf ${MINIO_CONTAINER} && mkdir -p ${MINIO_CONTAINER}
          sudo docker run -d --net=container:${TEST_CONTAINER} --name ${MINIO_CONTA...
```

[↑ Back to docs](tests_yml_docs.md)

### `sha`

```
        with:
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target') && format('refs/pull/{0}/merge', ...
```

[↑ Back to docs](tests_yml_docs.md)

### `sift`

```

      - name: Prepare sift dataset
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `simple`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](tests_yml_docs.md)

### `size`

```
          timeout 30s bash -c '
            until find . -name "infinity*.profraw" -size +0 | grep -q .; do
              sleep 1s
```

[↑ Back to docs](tests_yml_docs.md)

### `sleep`

```
                    [ "$status" = "completed" ] && break
                    sleep 5
                  done
```

[↑ Back to docs](tests_yml_docs.md)

### `sparse`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && llvm-profdata-20 merge -sparse infinity-*.profraw -o coverage.pr...
```

[↑ Back to docs](tests_yml_docs.md)

### `sqllogic`

```

  debug_sqllogical_test:
    name: debug_sqllogical_test
```

[↑ Back to docs](tests_yml_docs.md)

### `sqllogictest`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && export LLVM_PROFILE_FILE="i...
```

[↑ Back to docs](tests_yml_docs.md)

### `src`

```
        if: ${{ !cancelled() && !failure() }}
        run: tar --create --file=- cmake-build-debug/src/{infinity,test_main} | tar --extract --director...
```

[↑ Back to docs](tests_yml_docs.md)

### `state`

```
            gh auth login --with-token <<< "${{ secrets.GITHUB_TOKEN }}"
            PR_NUMBER=$(gh pr list --search ${HEAD} --state merged --json num...
```

[↑ Back to docs](tests_yml_docs.md)

### `status`

```
                  while true; do
                    status=$(gh run view ${GITHUB_RUN_ID} --json status -q .status)
                    [ "$status" =...
```

[↑ Back to docs](tests_yml_docs.md)

### `steps`

```
    runs-on: [ "self-hosted", "infinity-test" ]
    steps:
      - name: Ensure workspace ownership
```

[↑ Back to docs](tests_yml_docs.md)

### `still`

```
            done
          ' || echo "Warning: infinity*.profraw is still empty after 30s"
          ls -lh infinity*.profraw
```

[↑ Back to docs](tests_yml_docs.md)

### `sudo`

```
          fi
          echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}

```

[↑ Back to docs](tests_yml_docs.md)

### `synchronize`

```
  pull_request_target:
    types: [ synchronize, ready_for_review ]
    paths-ignore:
```

[↑ Back to docs](tests_yml_docs.md)


## T

### `TEST_CONTAINER`

```
        run: |
          TEST_CONTAINER=infinity_test_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
          echo "TEST_CONTAINER=${TEST_CONTAINER}" >>...
```

[↑ Back to docs](tests_yml_docs.md)

### `The`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `tags`

```
          fetch-depth: 0
          fetch-tags: false

```

[↑ Back to docs](tests_yml_docs.md)

### `tail`

```
                if [[ ${HEAD_SHA} == ${PR_SHA} ]]; then
                  echo "The workspace content hash is the same with PR #${PR_NUMBER} merged. S...
```

[↑ Back to docs](tests_yml_docs.md)

### `tar`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `target`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `tee`

```
           ${RUNNER_WORKSPACE_PREFIX}/benchmark/knn_import_benchmark --dataset=sift --dataset_dir=${PWD}/test/data --infinity_dir=${PWD}/db_tmp
      ...
```

[↑ Back to docs](tests_yml_docs.md)

### `test`

```
name: tests

```

[↑ Back to docs](tests_yml_docs.md)

### `test_main`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && ...
```

[↑ Back to docs](tests_yml_docs.md)

### `tests`

```
name: tests

```

[↑ Back to docs](tests_yml_docs.md)

### `tgz`

```
          fi
          tar --create --gzip --file=infinity.tgz .git $(git ls-files)
          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GIT...
```

[↑ Back to docs](tests_yml_docs.md)

### `that`

```
            HEAD=$(git rev-parse HEAD)
            # Find a PR that introduced a given commit
            gh auth login --with-token <<< "${{ secrets....
```

[↑ Back to docs](tests_yml_docs.md)

### `the`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `then`

```
          echo "Workflow triggered by ${GITHUB_EVENT_NAME}"
          if [[ ${GITHUB_EVENT_NAME} == 'pull_request_target' ]]; then
            echo "P...
```

[↑ Back to docs](tests_yml_docs.md)

### `third_party`

```
              | grep -E '\.(cpp|h|hpp|cppm)$' \
              | grep -v 'third_party/' \
              | grep -v 'network/' \
```

[↑ Back to docs](tests_yml_docs.md)

### `timeout`

```
        run: |
          timeout 30s bash -c '
            until find . -name "infinity*.profraw" -size +0 | grep -q .; do
```

[↑ Back to docs](tests_yml_docs.md)

### `token`

```
            # Find a PR that introduced a given commit
            gh auth login --with-token <<< "${{ secrets.GITHUB_TOKEN }}"
            PR_NUMBER=...
```

[↑ Back to docs](tests_yml_docs.md)

### `toml`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec -d ${TEST_CONTAINER} bash -c "cd /infinity/ && export LLVM_PROFILE_FILE="i...
```

[↑ Back to docs](tests_yml_docs.md)

### `tools`

```
        run: |
          sudo docker exec ${TEST_CONTAINER} bash -c "cd /infinity/ && python3 tools/sqllogictest.py"
          sleep 1s
```

[↑ Back to docs](tests_yml_docs.md)

### `tree`

```
                # Calculate the hash of the current workspace content
                HEAD_SHA=$(git rev-parse HEAD^{tree})
                if [[ ${HE...
```

[↑ Back to docs](tests_yml_docs.md)

### `triggered`

```
        run: |
          echo "Workflow triggered by ${GITHUB_EVENT_NAME}"
          if [[ ${GITHUB_EVENT_NAME} == 'pull_request_target' ]]; then
```

[↑ Back to docs](tests_yml_docs.md)

### `true`

```
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

```

[↑ Back to docs](tests_yml_docs.md)

### `trusted`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](tests_yml_docs.md)

### `tsinghua`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](tests_yml_docs.md)

### `tuna`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](tests_yml_docs.md)

### `tx4`

```
        run: |
          CHECK_CONTAINER=infinity_build_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
          echo "CHECK_CONTAINER=${CHECK_CONTAINER}...
```

[↑ Back to docs](tests_yml_docs.md)

### `types`

```
  pull_request_target:
    types: [ synchronize, ready_for_review ]
    paths-ignore:
```

[↑ Back to docs](tests_yml_docs.md)


## U

### `USER`

```
          fi
          echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}

```

[↑ Back to docs](tests_yml_docs.md)

### `Unit`

```

      - name: Unit test debug version
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `Upload`

```
                  echo "The workspace content hash is the same with PR #${PR_NUMBER} merged. See ${GITHUB_SERVER_URL}/${GITHUB_REPOSITORY}/actions/run...
```

[↑ Back to docs](tests_yml_docs.md)

### `ubuntu20_clang20`

```
          sudo docker run --privileged --cap-add=NET_ADMIN -d --name ${CHECK_CONTAINER} -e TZ=${TZ} \
            -v ${PWD}:/infinity infiniflow/infin...
```

[↑ Back to docs](tests_yml_docs.md)

### `unavailable`

```
  # — pull_request_target workflows use the workflow files from the default branch, and secrets are available.
  # — pull_request workflows use the wo...
```

[↑ Back to docs](tests_yml_docs.md)

### `uninstall`

```
        if: ${{ !cancelled() && !failure() }}
        run: sudo docker exec ${TEST_CONTAINER} bash -c "rm -rf /root/.config/pip/pip.conf && cd /infini...
```

[↑ Back to docs](tests_yml_docs.md)

### `unit`

```

  debug_unit_test:
    name: debug_unit_test
```

[↑ Back to docs](tests_yml_docs.md)

### `unit_test`

```

  debug_unit_test:
    name: debug_unit_test
```

[↑ Back to docs](tests_yml_docs.md)

### `until`

```
          timeout 30s bash -c '
            until find . -name "infinity*.profraw" -size +0 | grep -q .; do
              sleep 1s
```

[↑ Back to docs](tests_yml_docs.md)

### `upload_codecov`

```
                  echo "CODECOV_COMMIT_SHA=${CODECOV_COMMIT_SHA}"
                  ./scripts/upload_codecov.sh
                  echo "Cancel myself"
```

[↑ Back to docs](tests_yml_docs.md)

### `urandom`

```
        run: |
          CHECK_CONTAINER=infinity_build_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
          echo "CHECK_CONTAINER=${CHECK_CONTAINER}...
```

[↑ Back to docs](tests_yml_docs.md)

### `use`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](tests_yml_docs.md)

### `uses`

```
      - name: Check out code
        uses: actions/checkout@v5
        with:
```

[↑ Back to docs](tests_yml_docs.md)

### `using`

```

# https://docs.github.com/en/actions/using-jobs/using-concurrency
concurrency:
```

[↑ Back to docs](tests_yml_docs.md)


## V

### `var`

```
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')}
          sudo docker run --privileged -d --name ${TEST_CONTAINER...
```

[↑ Back to docs](tests_yml_docs.md)

### `var_infinity`

```
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')}
          sudo docker run --privileged -d --name ${TEST_CONTAINER...
```

[↑ Back to docs](tests_yml_docs.md)

### `version`

```

      - name: Build debug version
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)

### `view`

```
  pull_request_target:
    types: [ synchronize, ready_for_review ]
    paths-ignore:
```

[↑ Back to docs](tests_yml_docs.md)


## W

### `Warning`

```
            done
          ' || echo "Warning: infinity*.profraw is still empty after 30s"
          ls -lh infinity*.profraw
```

[↑ Back to docs](tests_yml_docs.md)

### `Workflow`

```
        run: |
          echo "Workflow triggered by ${GITHUB_EVENT_NAME}"
          if [[ ${GITHUB_EVENT_NAME} == 'pull_request_target' ]]; then
```

[↑ Back to docs](tests_yml_docs.md)

### `wal`

```
          mkdir -p ${ARTIFACTS_DIR}/debug_unit_test/ && cp debug_unit_test*.log ${ARTIFACTS_DIR}/debug_unit_test/
          cp var_infinity/wal/wal.lo...
```

[↑ Back to docs](tests_yml_docs.md)

### `which`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `while`

```
                  gh run cancel ${GITHUB_RUN_ID}
                  while true; do
                    status=$(gh run view ${GITHUB_RUN_ID} --json sta...
```

[↑ Back to docs](tests_yml_docs.md)

### `with`

```
        uses: actions/checkout@v5
        with:
          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target')...
```

[↑ Back to docs](tests_yml_docs.md)

### `workflow`

```
      - '*.md'
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_targ...
```

[↑ Back to docs](tests_yml_docs.md)

### `workflows`

```
  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
  # — pull_request_target workflows us...
```

[↑ Back to docs](tests_yml_docs.md)

### `workspace`

```
    steps:
      - name: Ensure workspace ownership
        if: ${{ !cancelled() && !failure() }}
```

[↑ Back to docs](tests_yml_docs.md)


## X

### `xzf`

```
          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ${GITHUB_ENV}
          tar xzf ${ARTIFACTS_DIR}/infinity.tgz && git reset --hard && git clean -ffd...
```

[↑ Back to docs](tests_yml_docs.md)


## Z

### `zoneinfo`

```
          echo "CHECK_CONTAINER=${CHECK_CONTAINER}" >> ${GITHUB_ENV}
          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}...
```

[↑ Back to docs](tests_yml_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
