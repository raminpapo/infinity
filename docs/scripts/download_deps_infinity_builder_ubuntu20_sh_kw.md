# Keywords Index: download_deps_infinity_builder_ubuntu20.sh

**Source:** `scripts/download_deps_infinity_builder_ubuntu20.sh`
**Total Keywords:** 108

---


## A

### `and`

```
        # Get the filename from the URL
        # https://stackoverflow.com/questions/3162385/how-to-split-a-string-in-shell-and-get-the-last-field
  ...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `archive`

```
https://www.python.org/ftp/python/3.10.18/Python-3.10.18.tar.xz
https://github.com/gcc-mirror/gcc/archive/refs/tags/releases/gcc-15.2.0.tar.gz
https:/...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `argument`

```
    if [ $# -ge 2 ]; then
        # Get the filename from the second argument
        fn="$2"
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `array`

```

# https://stackoverflow.com/questions/24628076/convert-multiline-string-to-array
names="https://github.com/Kitware/CMake/releases/download/v4.1.0/cma...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `astral`

```
https://download.docker.com/linux/static/stable/x86_64/docker-28.3.3.tgz
https://github.com/astral-sh/uv/releases/download/0.9.7/uv-x86_64-unknown-lin...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## B

### `bash`

```
#!/usr/bin/env bash

```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `bin`

```
#!/usr/bin/env bash

```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `build`

```
# This script should be run from the infinity project root directory
# Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh

```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `bz2`

```
https://github.com/gcc-mirror/gcc/archive/refs/tags/releases/gcc-15.2.0.tar.gz
https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## C

### `CMake`

```
# https://stackoverflow.com/questions/24628076/convert-multiline-string-to-array
names="https://github.com/Kitware/CMake/releases/download/v4.1.0/cmak...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `Change`

```
SAVEIFS=$IFS   # Save current IFS (Internal Field Separator)
IFS=$'\n'      # Change IFS to newline char
names=($names) # split the `names` string int...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `Check`

```

# Check if we're in the correct directory
if [ ! -d ".git" ] || [ ! -d "scripts" ]; then
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `char`

```
SAVEIFS=$IFS   # Save current IFS (Internal Field Separator)
IFS=$'\n'      # Change IFS to newline char
names=($names) # split the `names` string int...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `cmake`

```
# https://stackoverflow.com/questions/24628076/convert-multiline-string-to-array
names="https://github.com/Kitware/CMake/releases/download/v4.1.0/cmak...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `com`

```
        # Get the filename from the URL
        # https://stackoverflow.com/questions/3162385/how-to-split-a-string-in-shell-and-get-the-last-field
  ...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `convert`

```

# https://stackoverflow.com/questions/24628076/convert-multiline-string-to-array
names="https://github.com/Kitware/CMake/releases/download/v4.1.0/cma...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `correct`

```

# Check if we're in the correct directory
if [ ! -d ".git" ] || [ ! -d "scripts" ]; then
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `curl`

```
    if [ ! -f $fn ] || [ ! -s $fn ] ; then
        curl --insecure --location --output "$fn" "$1"
    fi
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `current`

```

SAVEIFS=$IFS   # Save current IFS (Internal Field Separator)
IFS=$'\n'      # Change IFS to newline char
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## D

### `directory`

```

# This script should be run from the infinity project root directory
# Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `docker`

```
https://github.com/rui314/mold/releases/download/v2.40.3/mold-2.40.3-x86_64-linux.tar.gz
https://download.docker.com/linux/static/stable/x86_64/docker...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `done`

```
    fi
done

```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `download`

```
# This script should be run from the infinity project root directory
# Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh

```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `download_deps_infinity_builder_ubuntu20`

```
# This script should be run from the infinity project root directory
# Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh

```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## E

### `Error`

```
if [ ! -d ".git" ] || [ ! -d "scripts" ]; then
    echo "Error: This script must be run from the infinity project root directory"
    echo "Usage: ./s...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `echo`

```
if [ ! -d ".git" ] || [ ! -d "scripts" ]; then
    echo "Error: This script must be run from the infinity project root directory"
    echo "Usage: ./s...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `else`

```
        fn="$2"
    else
        # Get the filename from the URL
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `env`

```
#!/usr/bin/env bash

```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `exit`

```
    echo "Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh"
    exit 1
fi
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## F

### `Field`

```

SAVEIFS=$IFS   # Save current IFS (Internal Field Separator)
IFS=$'\n'      # Change IFS to newline char
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `field`

```
        # Get the filename from the URL
        # https://stackoverflow.com/questions/3162385/how-to-split-a-string-in-shell-and-get-the-last-field
  ...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `filename`

```
    if [ $# -ge 2 ]; then
        # Get the filename from the second argument
        fn="$2"
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `for`

```
# https://stackoverflow.com/questions/15466808/shell-iterate-over-array
for ((i=0; i<${#names[@]}; i+=1)); do
    url="${names[$i]}"
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `from`

```

# This script should be run from the infinity project root directory
# Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `ftp`

```
https://github.com/ninja-build/ninja/releases/download/v1.13.1/ninja-linux.zip
https://www.python.org/ftp/python/3.10.18/Python-3.10.18.tar.xz
https:/...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## G

### `Get`

```
    if [ $# -ge 2 ]; then
        # Get the filename from the second argument
        fn="$2"
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `gcc`

```
https://www.python.org/ftp/python/3.10.18/Python-3.10.18.tar.xz
https://github.com/gcc-mirror/gcc/archive/refs/tags/releases/gcc-15.2.0.tar.gz
https:/...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `get`

```
        # Get the filename from the URL
        # https://stackoverflow.com/questions/3162385/how-to-split-a-string-in-shell-and-get-the-last-field
  ...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `git`

```
# Check if we're in the correct directory
if [ ! -d ".git" ] || [ ! -d "scripts" ]; then
    echo "Error: This script must be run from the infinity pr...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `github`

```
# https://stackoverflow.com/questions/24628076/convert-multiline-string-to-array
names="https://github.com/Kitware/CMake/releases/download/v4.1.0/cmak...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `gnu`

```
https://download.docker.com/linux/static/stable/x86_64/docker-28.3.3.tgz
https://github.com/astral-sh/uv/releases/download/0.9.7/uv-x86_64-unknown-lin...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `gperftools`

```
https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2
https://github.com/gperftools/gperftools/releases/download/gperfto...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## H

### `how`

```
        # Get the filename from the URL
        # https://stackoverflow.com/questions/3162385/how-to-split-a-string-in-shell-and-get-the-last-field
  ...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `https`

```
        # Get the filename from the URL
        # https://stackoverflow.com/questions/3162385/how-to-split-a-string-in-shell-and-get-the-last-field
  ...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## I

### `IFS`

```

SAVEIFS=$IFS   # Save current IFS (Internal Field Separator)
IFS=$'\n'      # Change IFS to newline char
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `Internal`

```

SAVEIFS=$IFS   # Save current IFS (Internal Field Separator)
IFS=$'\n'      # Change IFS to newline char
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `infinity`

```

# This script should be run from the infinity project root directory
# Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `insecure`

```
    if [ ! -f $fn ] || [ ! -s $fn ] ; then
        curl --insecure --location --output "$fn" "$1"
    fi
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `into`

```
IFS=$'\n'      # Change IFS to newline char
names=($names) # split the `names` string into an array by the same name
IFS=$SAVEIFS   # Restore original...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `iterate`

```

# https://stackoverflow.com/questions/15466808/shell-iterate-over-array
for ((i=0; i<${#names[@]}; i+=1)); do
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## J

### `jemalloc`

```
https://github.com/gcc-mirror/gcc/archive/refs/tags/releases/gcc-15.2.0.tar.gz
https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## K

### `Kitware`

```
# https://stackoverflow.com/questions/24628076/convert-multiline-string-to-array
names="https://github.com/Kitware/CMake/releases/download/v4.1.0/cmak...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## L

### `last`

```
        # Get the filename from the URL
        # https://stackoverflow.com/questions/3162385/how-to-split-a-string-in-shell-and-get-the-last-field
  ...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `linux`

```
# https://stackoverflow.com/questions/24628076/convert-multiline-string-to-array
names="https://github.com/Kitware/CMake/releases/download/v4.1.0/cmak...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `location`

```
    if [ ! -f $fn ] || [ ! -s $fn ] ; then
        curl --insecure --location --output "$fn" "$1"
    fi
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## M

### `mirror`

```
https://www.python.org/ftp/python/3.10.18/Python-3.10.18.tar.xz
https://github.com/gcc-mirror/gcc/archive/refs/tags/releases/gcc-15.2.0.tar.gz
https:/...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `mold`

```
https://github.com/risinglightdb/sqllogictest-rs/releases/download/v0.28.3/sqllogictest-bin-v0.28.3-x86_64-unknown-linux-musl.tar.gz
https://github.co...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `multiline`

```

# https://stackoverflow.com/questions/24628076/convert-multiline-string-to-array
names="https://github.com/Kitware/CMake/releases/download/v4.1.0/cma...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `musl`

```
https://github.com/gperftools/gperftools/releases/download/gperftools-2.17/gperftools-2.17.tar.gz
https://github.com/risinglightdb/sqllogictest-rs/rel...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `must`

```
if [ ! -d ".git" ] || [ ! -d "scripts" ]; then
    echo "Error: This script must be run from the infinity project root directory"
    echo "Usage: ./s...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## N

### `name`

```
    if [ $# -ge 2 ]; then
        # Get the filename from the second argument
        fn="$2"
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `names`

```
# https://stackoverflow.com/questions/24628076/convert-multiline-string-to-array
names="https://github.com/Kitware/CMake/releases/download/v4.1.0/cmak...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `newline`

```
SAVEIFS=$IFS   # Save current IFS (Internal Field Separator)
IFS=$'\n'      # Change IFS to newline char
names=($names) # split the `names` string int...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `ninja`

```
names="https://github.com/Kitware/CMake/releases/download/v4.1.0/cmake-4.1.0-linux-x86_64.tar.gz
https://github.com/ninja-build/ninja/releases/downloa...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## O

### `org`

```
https://github.com/ninja-build/ninja/releases/download/v1.13.1/ninja-linux.zip
https://www.python.org/ftp/python/3.10.18/Python-3.10.18.tar.xz
https:/...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `original`

```
names=($names) # split the `names` string into an array by the same name
IFS=$SAVEIFS   # Restore original IFS

```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `output`

```
    if [ ! -f $fn ] || [ ! -s $fn ] ; then
        curl --insecure --location --output "$fn" "$1"
    fi
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `over`

```
        # Get the filename from the URL
        # https://stackoverflow.com/questions/3162385/how-to-split-a-string-in-shell-and-get-the-last-field
  ...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## P

### `Python`

```
https://github.com/ninja-build/ninja/releases/download/v1.13.1/ninja-linux.zip
https://www.python.org/ftp/python/3.10.18/Python-3.10.18.tar.xz
https:/...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `project`

```

# This script should be run from the infinity project root directory
# Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `python`

```
https://github.com/ninja-build/ninja/releases/download/v1.13.1/ninja-linux.zip
https://www.python.org/ftp/python/3.10.18/Python-3.10.18.tar.xz
https:/...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## Q

### `questions`

```
        # Get the filename from the URL
        # https://stackoverflow.com/questions/3162385/how-to-split-a-string-in-shell-and-get-the-last-field
  ...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## R

### `Restore`

```
names=($names) # split the `names` string into an array by the same name
IFS=$SAVEIFS   # Restore original IFS

```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `refs`

```
https://www.python.org/ftp/python/3.10.18/Python-3.10.18.tar.xz
https://github.com/gcc-mirror/gcc/archive/refs/tags/releases/gcc-15.2.0.tar.gz
https:/...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `releases`

```
# https://stackoverflow.com/questions/24628076/convert-multiline-string-to-array
names="https://github.com/Kitware/CMake/releases/download/v4.1.0/cmak...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `risinglightdb`

```
https://github.com/gperftools/gperftools/releases/download/gperftools-2.17/gperftools-2.17.tar.gz
https://github.com/risinglightdb/sqllogictest-rs/rel...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `root`

```

# This script should be run from the infinity project root directory
# Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `rui314`

```
https://github.com/risinglightdb/sqllogictest-rs/releases/download/v0.28.3/sqllogictest-bin-v0.28.3-x86_64-unknown-linux-musl.tar.gz
https://github.co...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `run`

```

# This script should be run from the infinity project root directory
# Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## S

### `SAVEIFS`

```

SAVEIFS=$IFS   # Save current IFS (Internal Field Separator)
IFS=$'\n'      # Change IFS to newline char
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `Save`

```

SAVEIFS=$IFS   # Save current IFS (Internal Field Separator)
IFS=$'\n'      # Change IFS to newline char
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `Separator`

```

SAVEIFS=$IFS   # Save current IFS (Internal Field Separator)
IFS=$'\n'      # Change IFS to newline char
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `same`

```
IFS=$'\n'      # Change IFS to newline char
names=($names) # split the `names` string into an array by the same name
IFS=$SAVEIFS   # Restore original...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `script`

```

# This script should be run from the infinity project root directory
# Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `scripts`

```
# This script should be run from the infinity project root directory
# Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh

```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `second`

```
    if [ $# -ge 2 ]; then
        # Get the filename from the second argument
        fn="$2"
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `shell`

```
        # Get the filename from the URL
        # https://stackoverflow.com/questions/3162385/how-to-split-a-string-in-shell-and-get-the-last-field
  ...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `should`

```

# This script should be run from the infinity project root directory
# Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `split`

```
        # Get the filename from the URL
        # https://stackoverflow.com/questions/3162385/how-to-split-a-string-in-shell-and-get-the-last-field
  ...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `sqllogictest`

```
https://github.com/gperftools/gperftools/releases/download/gperftools-2.17/gperftools-2.17.tar.gz
https://github.com/risinglightdb/sqllogictest-rs/rel...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `stable`

```
https://github.com/rui314/mold/releases/download/v2.40.3/mold-2.40.3-x86_64-linux.tar.gz
https://download.docker.com/linux/static/stable/x86_64/docker...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `stackoverflow`

```
        # Get the filename from the URL
        # https://stackoverflow.com/questions/3162385/how-to-split-a-string-in-shell-and-get-the-last-field
  ...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `static`

```
https://github.com/rui314/mold/releases/download/v2.40.3/mold-2.40.3-x86_64-linux.tar.gz
https://download.docker.com/linux/static/stable/x86_64/docker...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `string`

```
        # Get the filename from the URL
        # https://stackoverflow.com/questions/3162385/how-to-split-a-string-in-shell-and-get-the-last-field
  ...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## T

### `This`

```

# This script should be run from the infinity project root directory
# Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `tags`

```
https://www.python.org/ftp/python/3.10.18/Python-3.10.18.tar.xz
https://github.com/gcc-mirror/gcc/archive/refs/tags/releases/gcc-15.2.0.tar.gz
https:/...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `tar`

```
# https://stackoverflow.com/questions/24628076/convert-multiline-string-to-array
names="https://github.com/Kitware/CMake/releases/download/v4.1.0/cmak...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `tgz`

```
https://github.com/rui314/mold/releases/download/v2.40.3/mold-2.40.3-x86_64-linux.tar.gz
https://download.docker.com/linux/static/stable/x86_64/docker...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `the`

```

# This script should be run from the infinity project root directory
# Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `then`

```
# Check if we're in the correct directory
if [ ! -d ".git" ] || [ ! -d "scripts" ]; then
    echo "Error: This script must be run from the infinity pr...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## U

### `URL`

```
    else
        # Get the filename from the URL
        # https://stackoverflow.com/questions/3162385/how-to-split-a-string-in-shell-and-get-the-last...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `Usage`

```
# This script should be run from the infinity project root directory
# Usage: ./scripts/download_deps_infinity_builder_ubuntu20.sh

```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `unknown`

```
https://github.com/gperftools/gperftools/releases/download/gperftools-2.17/gperftools-2.17.tar.gz
https://github.com/risinglightdb/sqllogictest-rs/rel...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `url`

```
    if [ ! -f $fn ] || [ ! -s $fn ] ; then
        curl --insecure --location --output "$fn" "$1"
    fi
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)

### `usr`

```
#!/usr/bin/env bash

```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## W

### `www`

```
https://github.com/ninja-build/ninja/releases/download/v1.13.1/ninja-linux.zip
https://www.python.org/ftp/python/3.10.18/Python-3.10.18.tar.xz
https:/...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## X

### `x86_64`

```
# https://stackoverflow.com/questions/24628076/convert-multiline-string-to-array
names="https://github.com/Kitware/CMake/releases/download/v4.1.0/cmak...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


## Z

### `zip`

```
names="https://github.com/Kitware/CMake/releases/download/v4.1.0/cmake-4.1.0-linux-x86_64.tar.gz
https://github.com/ninja-build/ninja/releases/downloa...
```

[↑ Back to docs](download_deps_infinity_builder_ubuntu20_sh_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
