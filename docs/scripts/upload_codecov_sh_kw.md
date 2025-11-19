# Keywords Index: upload_codecov.sh

**Source:** `scripts/upload_codecov.sh`
**Total Keywords:** 65

---


## A

### `ARTIFACTS_DIR`

```
success=true
upload_file "debug_unit_test_coverage" "debug unit test" "${ARTIFACTS_DIR}/coverage/debug_unit_test/coverage.lcov" || success=false
uploa...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `All`

```

echo "All uploads successful!"
```

[↑ Back to docs](upload_codecov_sh_docs.md)


## B

### `bash`

```
#!/bin/bash

```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `bin`

```
#!/bin/bash

```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `branch`

```

  upload_cmd="codecov upload-process --disable-search --fail-on-error -t '$CODECOV_TOKEN' -n '$name' -F '$flag' -f '$file' -C '$CODECOV_COMMIT_SHA' -...
```

[↑ Back to docs](upload_codecov_sh_docs.md)


## C

### `CODECOV_COMMIT_SHA`

```

  upload_cmd="codecov upload-process --disable-search --fail-on-error -t '$CODECOV_TOKEN' -n '$name' -F '$flag' -f '$file' -C '$CODECOV_COMMIT_SHA' -...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `CODECOV_TOKEN`

```

  upload_cmd="codecov upload-process --disable-search --fail-on-error -t '$CODECOV_TOKEN' -n '$name' -F '$flag' -f '$file' -C '$CODECOV_COMMIT_SHA' -...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `codecov`

```

  upload_cmd="codecov upload-process --disable-search --fail-on-error -t '$CODECOV_TOKEN' -n '$name' -F '$flag' -f '$file' -C '$CODECOV_COMMIT_SHA' -...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `coverage`

```
success=true
upload_file "debug_unit_test_coverage" "debug unit test" "${ARTIFACTS_DIR}/coverage/debug_unit_test/coverage.lcov" || success=false
uploa...
```

[↑ Back to docs](upload_codecov_sh_docs.md)


## D

### `debug`

```
success=true
upload_file "debug_unit_test_coverage" "debug unit test" "${ARTIFACTS_DIR}/coverage/debug_unit_test/coverage.lcov" || success=false
uploa...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `debug_http_test`

```
upload_file "debug_pysdk_test_coverage" "debug pysdk test" "${ARTIFACTS_DIR}/coverage/debug_pysdk_test/coverage.lcov" || success=false
upload_file "de...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `debug_http_test_coverage`

```
upload_file "debug_pysdk_test_coverage" "debug pysdk test" "${ARTIFACTS_DIR}/coverage/debug_pysdk_test/coverage.lcov" || success=false
upload_file "de...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `debug_parallel_test`

```
upload_file "debug_http_test_coverage" "debug http test" "${ARTIFACTS_DIR}/coverage/debug_http_test/coverage.lcov" || success=false
upload_file "debug...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `debug_parallel_test_coverage`

```
upload_file "debug_http_test_coverage" "debug http test" "${ARTIFACTS_DIR}/coverage/debug_http_test/coverage.lcov" || success=false
upload_file "debug...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `debug_pysdk_test`

```
upload_file "debug_sqllogical_test_coverage" "debug sqllogical test" "${ARTIFACTS_DIR}/coverage/debug_sqllogical_test/coverage.lcov" || success=false
...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `debug_pysdk_test_coverage`

```
upload_file "debug_sqllogical_test_coverage" "debug sqllogical test" "${ARTIFACTS_DIR}/coverage/debug_sqllogical_test/coverage.lcov" || success=false
...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `debug_sqllogical_test`

```
upload_file "debug_unit_test_coverage" "debug unit test" "${ARTIFACTS_DIR}/coverage/debug_unit_test/coverage.lcov" || success=false
upload_file "debug...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `debug_sqllogical_test_coverage`

```
upload_file "debug_unit_test_coverage" "debug unit test" "${ARTIFACTS_DIR}/coverage/debug_unit_test/coverage.lcov" || success=false
upload_file "debug...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `debug_unit_test`

```
success=true
upload_file "debug_unit_test_coverage" "debug unit test" "${ARTIFACTS_DIR}/coverage/debug_unit_test/coverage.lcov" || success=false
uploa...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `debug_unit_test_coverage`

```
success=true
upload_file "debug_unit_test_coverage" "debug unit test" "${ARTIFACTS_DIR}/coverage/debug_unit_test/coverage.lcov" || success=false
uploa...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `disable`

```

  upload_cmd="codecov upload-process --disable-search --fail-on-error -t '$CODECOV_TOKEN' -n '$name' -F '$flag' -f '$file' -C '$CODECOV_COMMIT_SHA' -...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `does`

```
  if [ ! -f "$file" ]; then
    echo "$file does not exist"
    return 1
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `done`

```
    sleep 10
  done
  if [ $RETRY_COUNT -eq 5 ]; then
```

[↑ Back to docs](upload_codecov_sh_docs.md)


## E

### `Executing`

```
  while [ $RETRY_COUNT -lt 5 ]; do
    echo "Executing: $upload_cmd"
    if eval $upload_cmd; then
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `echo`

```
  local file="$3"
  echo "Uploading report with flag $flag..."

```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `error`

```

  upload_cmd="codecov upload-process --disable-search --fail-on-error -t '$CODECOV_TOKEN' -n '$name' -F '$flag' -f '$file' -C '$CODECOV_COMMIT_SHA' -...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `eval`

```
    echo "Executing: $upload_cmd"
    if eval $upload_cmd; then
      echo "Upload successful for $flag"
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `exist`

```
  if [ ! -f "$file" ]; then
    echo "$file does not exist"
    return 1
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `exit`

```
if [ "$success" = false ]; then
  exit 1
fi
```

[↑ Back to docs](upload_codecov_sh_docs.md)


## F

### `fail`

```

  upload_cmd="codecov upload-process --disable-search --fail-on-error -t '$CODECOV_TOKEN' -n '$name' -F '$flag' -f '$file' -C '$CODECOV_COMMIT_SHA' -...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `failed`

```
  if [ $RETRY_COUNT -eq 5 ]; then
    echo "Upload failed for $flag"
    return 1
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `false`

```
success=true
upload_file "debug_unit_test_coverage" "debug unit test" "${ARTIFACTS_DIR}/coverage/debug_unit_test/coverage.lcov" || success=false
uploa...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `file`

```

upload_file() {
  local name="$1"
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `flag`

```
  local name="$1"
  local flag="$2"
  local file="$3"
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `for`

```
    if eval $upload_cmd; then
      echo "Upload successful for $flag"
      return 0
```

[↑ Back to docs](upload_codecov_sh_docs.md)


## G

### `GITHUB_REF_NAME`

```

  upload_cmd="codecov upload-process --disable-search --fail-on-error -t '$CODECOV_TOKEN' -n '$name' -F '$flag' -f '$file' -C '$CODECOV_COMMIT_SHA' -...
```

[↑ Back to docs](upload_codecov_sh_docs.md)


## H

### `http`

```
upload_file "debug_pysdk_test_coverage" "debug pysdk test" "${ARTIFACTS_DIR}/coverage/debug_pysdk_test/coverage.lcov" || success=false
upload_file "de...
```

[↑ Back to docs](upload_codecov_sh_docs.md)


## L

### `lcov`

```
success=true
upload_file "debug_unit_test_coverage" "debug unit test" "${ARTIFACTS_DIR}/coverage/debug_unit_test/coverage.lcov" || success=false
uploa...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `local`

```
upload_file() {
  local name="$1"
  local flag="$2"
```

[↑ Back to docs](upload_codecov_sh_docs.md)


## N

### `name`

```
upload_file() {
  local name="$1"
  local flag="$2"
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `not`

```
  if [ ! -f "$file" ]; then
    echo "$file does not exist"
    return 1
```

[↑ Back to docs](upload_codecov_sh_docs.md)


## P

### `PR_NUMBER`

```
  upload_cmd="codecov upload-process --disable-search --fail-on-error -t '$CODECOV_TOKEN' -n '$name' -F '$flag' -f '$file' -C '$CODECOV_COMMIT_SHA' --...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `parallel`

```
upload_file "debug_http_test_coverage" "debug http test" "${ARTIFACTS_DIR}/coverage/debug_http_test/coverage.lcov" || success=false
upload_file "debug...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `process`

```

  upload_cmd="codecov upload-process --disable-search --fail-on-error -t '$CODECOV_TOKEN' -n '$name' -F '$flag' -f '$file' -C '$CODECOV_COMMIT_SHA' -...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `pysdk`

```
upload_file "debug_sqllogical_test_coverage" "debug sqllogical test" "${ARTIFACTS_DIR}/coverage/debug_sqllogical_test/coverage.lcov" || success=false
...
```

[↑ Back to docs](upload_codecov_sh_docs.md)


## R

### `RETRY_COUNT`

```

  RETRY_COUNT=0
  while [ $RETRY_COUNT -lt 5 ]; do
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `report`

```
  local file="$3"
  echo "Uploading report with flag $flag..."

```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `return`

```
    echo "$file does not exist"
    return 1
  fi
```

[↑ Back to docs](upload_codecov_sh_docs.md)


## S

### `search`

```

  upload_cmd="codecov upload-process --disable-search --fail-on-error -t '$CODECOV_TOKEN' -n '$name' -F '$flag' -f '$file' -C '$CODECOV_COMMIT_SHA' -...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `sleep`

```
    RETRY_COUNT=$((RETRY_COUNT+1))
    sleep 10
  done
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `sqllogical`

```
upload_file "debug_unit_test_coverage" "debug unit test" "${ARTIFACTS_DIR}/coverage/debug_unit_test/coverage.lcov" || success=false
upload_file "debug...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `success`

```
    if eval $upload_cmd; then
      echo "Upload successful for $flag"
      return 0
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `successful`

```
    if eval $upload_cmd; then
      echo "Upload successful for $flag"
      return 0
```

[↑ Back to docs](upload_codecov_sh_docs.md)


## T

### `test`

```
success=true
upload_file "debug_unit_test_coverage" "debug unit test" "${ARTIFACTS_DIR}/coverage/debug_unit_test/coverage.lcov" || success=false
uploa...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `then`

```

  if [ ! -f "$file" ]; then
    echo "$file does not exist"
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `true`

```

success=true
upload_file "debug_unit_test_coverage" "debug unit test" "${ARTIFACTS_DIR}/coverage/debug_unit_test/coverage.lcov" || success=false
```

[↑ Back to docs](upload_codecov_sh_docs.md)


## U

### `Upload`

```
  local file="$3"
  echo "Uploading report with flag $flag..."

```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `Uploading`

```
  local file="$3"
  echo "Uploading report with flag $flag..."

```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `unit`

```
success=true
upload_file "debug_unit_test_coverage" "debug unit test" "${ARTIFACTS_DIR}/coverage/debug_unit_test/coverage.lcov" || success=false
uploa...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `upload`

```

upload_file() {
  local name="$1"
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `upload_cmd`

```

  upload_cmd="codecov upload-process --disable-search --fail-on-error -t '$CODECOV_TOKEN' -n '$name' -F '$flag' -f '$file' -C '$CODECOV_COMMIT_SHA' -...
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `upload_file`

```

upload_file() {
  local name="$1"
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `uploads`

```

echo "All uploads successful!"
```

[↑ Back to docs](upload_codecov_sh_docs.md)


## W

### `while`

```
  RETRY_COUNT=0
  while [ $RETRY_COUNT -lt 5 ]; do
    echo "Executing: $upload_cmd"
```

[↑ Back to docs](upload_codecov_sh_docs.md)

### `with`

```
  local file="$3"
  echo "Uploading report with flag $flag..."

```

[↑ Back to docs](upload_codecov_sh_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
