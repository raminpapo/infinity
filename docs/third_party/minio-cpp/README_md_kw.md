# Keywords Index: README.md

**Source:** `third_party/minio-cpp/README.md`
**Total Keywords:** 270

---


## A

### `API`

```

For a complete list of APIs and examples, please take a look at the [MinIO C++ Client API Reference](https://minio-cpp.min.io/)

```

[↑ Back to docs](README_md_docs.md)

### `APIs`

```

For a complete list of APIs and examples, please take a look at the [MinIO C++ Client API Reference](https://minio-cpp.min.io/)

```

[↑ Back to docs](README_md_docs.md)

### `Amazon`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `Apache`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `above`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `add_executable`

```
# Create an executable called miniocpp-example:
add_executable(miniocpp-example example.cpp)

```

[↑ Back to docs](README_md_docs.md)

### `aka`

```

MinIO C++ SDK is Simple Storage Service (aka S3) client to perform bucket and object operations to any Amazon S3 compatible object storage service.

```

[↑ Back to docs](README_md_docs.md)

### `all`

```

## Installation via `vcpkg`

```

[↑ Back to docs](README_md_docs.md)

### `already`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `also`

```

Note that cmake also supports multi-configuration generators. Multi-configuration generators don't use `CMAKE_BUILD_TYPE` during configure time. For ...
```

[↑ Back to docs](README_md_docs.md)

### `and`

```

MinIO C++ SDK is Simple Storage Service (aka S3) client to perform bucket and object operations to any Amazon S3 compatible object storage service.

```

[↑ Back to docs](README_md_docs.md)

### `any`

```

MinIO C++ SDK is Simple Storage Service (aka S3) client to perform bucket and object operations to any Amazon S3 compatible object storage service.

```

[↑ Back to docs](README_md_docs.md)

### `apache`

```

This SDK is distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0), see [LICENSE](https://github.com/minio/...
```

[↑ Back to docs](README_md_docs.md)

### `are`

```

# Make sure you are using at least C++17:
target_compile_features(miniocpp-example PUBLIC cxx_std_17)
```

[↑ Back to docs](README_md_docs.md)

### `argc`

```

int main(int argc, char* argv[]) {
  // Create S3 base URL.
```

[↑ Back to docs](README_md_docs.md)

### `args`

```
  {
    minio::s3::BucketExistsArgs args;
    args.bucket = bucket_name;
```

[↑ Back to docs](README_md_docs.md)

### `argv`

```

int main(int argc, char* argv[]) {
  // Create S3 base URL.
```

[↑ Back to docs](README_md_docs.md)

### `asiaphotos`

```

  // Upload '/home/user/Photos/asiaphotos.zip' as object name
  // 'asiaphotos-2015.zip' to bucket 'asiatrip'.
```

[↑ Back to docs](README_md_docs.md)

### `asiatrip`

```
  minio::s3::Client client(base_url, &provider);
  std::string bucket_name = "asiatrip";

```

[↑ Back to docs](README_md_docs.md)

### `assumed`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `assuming`

```

In order to run minio-cpp tests and examples, you can do the following assuming `VCPKG_ROOT` points to a valid `vcpkg` installation:

```

[↑ Back to docs](README_md_docs.md)


## B

### `BaseUrl`

```
  // Create S3 base URL.
  minio::s3::BaseUrl base_url("play.min.io");

```

[↑ Back to docs](README_md_docs.md)

### `BucketExists`

```
  {
    minio::s3::BucketExistsArgs args;
    args.bucket = bucket_name;
```

[↑ Back to docs](README_md_docs.md)

### `BucketExistsArgs`

```
  {
    minio::s3::BucketExistsArgs args;
    args.bucket = bucket_name;
```

[↑ Back to docs](README_md_docs.md)

### `BucketExistsResponse`

```

    minio::s3::BucketExistsResponse resp = client.BucketExists(args);
    if (!resp) {
```

[↑ Back to docs](README_md_docs.md)

### `Build`

```

## Build Requirements

```

[↑ Back to docs](README_md_docs.md)

### `badge`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `base`

```
int main(int argc, char* argv[]) {
  // Create S3 base URL.
  minio::s3::BaseUrl base_url("play.min.io");
```

[↑ Back to docs](README_md_docs.md)

### `base_url`

```
  // Create S3 base URL.
  minio::s3::BaseUrl base_url("play.min.io");

```

[↑ Back to docs](README_md_docs.md)

### `bash`

```

```bash
$ vcpkg install minio-cpp
```

[↑ Back to docs](README_md_docs.md)

### `blob`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `blue`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `bool`

```
  // Check 'asiatrip' bucket exist or not.
  bool exist;
  {
```

[↑ Back to docs](README_md_docs.md)

### `bootstrap`

```
$ git clone https://github.com/microsoft/vcpkg.git
$ ./vcpkg/bootstrap-vcpkg.sh
$ ./vcpkg/vcpkg install
```

[↑ Back to docs](README_md_docs.md)

### `both`

```

We recommend the setup with `VCPKG_ROOT` for development. In that case there is a `configure.sh` script, that can be used to create both Debug and Re...
```

[↑ Back to docs](README_md_docs.md)

### `bucket`

```

MinIO C++ SDK is Simple Storage Service (aka S3) client to perform bucket and object operations to any Amazon S3 compatible object storage service.

```

[↑ Back to docs](README_md_docs.md)

### `bucket_name`

```
  minio::s3::Client client(base_url, &provider);
  std::string bucket_name = "asiatrip";

```

[↑ Back to docs](README_md_docs.md)

### `build`

```
$ ${VCPKG_ROOT}/vcpkg install
$ cmake . -B build/Debug -DCMAKE_BUILD_TYPE=Debug -DMINIO_CPP_TEST=ON -DCMAKE_TOOLCHAIN_FILE=${VCPKG_ROOT}/scripts/build...
```

[↑ Back to docs](README_md_docs.md)

### `buildsystems`

```
$ ${VCPKG_ROOT}/vcpkg install
$ cmake . -B build/Debug -DCMAKE_BUILD_TYPE=Debug -DMINIO_CPP_TEST=ON -DCMAKE_TOOLCHAIN_FILE=${VCPKG_ROOT}/scripts/build...
```

[↑ Back to docs](README_md_docs.md)


## C

### `CMAKE_BUILD_TYPE`

```
$ ${VCPKG_ROOT}/vcpkg install
$ cmake . -B build/Debug -DCMAKE_BUILD_TYPE=Debug -DMINIO_CPP_TEST=ON -DCMAKE_TOOLCHAIN_FILE=${VCPKG_ROOT}/scripts/build...
```

[↑ Back to docs](README_md_docs.md)

### `CMakeLists`

```

MinIO C++ cliend SDK can be consumed as a dependency in CMakeLists.txt, the following can be used as an example:

```

[↑ Back to docs](README_md_docs.md)

### `CXX`

```

project(miniocpp_example LANGUAGES C CXX)

```

[↑ Back to docs](README_md_docs.md)

### `Check`

```

  // Check 'asiatrip' bucket exist or not.
  bool exist;
```

[↑ Back to docs](README_md_docs.md)

### `Client`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `Cloud`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `Compatible`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `Create`

```

# Create an executable called miniocpp-example:
add_executable(miniocpp-example example.cpp)
```

[↑ Back to docs](README_md_docs.md)

### `called`

```

# Create an executable called miniocpp-example:
add_executable(miniocpp-example example.cpp)
```

[↑ Back to docs](README_md_docs.md)

### `can`

```

MinIO C++ client SDK can be installed via `vcpkg` package manager:

```

[↑ Back to docs](README_md_docs.md)

### `case`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `char`

```

int main(int argc, char* argv[]) {
  // Create S3 base URL.
```

[↑ Back to docs](README_md_docs.md)

### `check`

```
    if (!resp) {
      std::cout << "unable to do bucket existence check; " << resp.Error()
                << std::endl;
```

[↑ Back to docs](README_md_docs.md)

### `cliend`

```

MinIO C++ cliend SDK can be consumed as a dependency in CMakeLists.txt, the following can be used as an example:

```

[↑ Back to docs](README_md_docs.md)

### `client`

```

MinIO C++ SDK is Simple Storage Service (aka S3) client to perform bucket and object operations to any Amazon S3 compatible object storage service.

```

[↑ Back to docs](README_md_docs.md)

### `clone`

```
```bash
$ git clone https://github.com/minio/minio-cpp
$ cd minio-cpp
```

[↑ Back to docs](README_md_docs.md)

### `cmake`

```

* [cmake](https://cmake.org/) 3.10 or higher.
* [vcpkg](https://vcpkg.io/en/index.html) package manager.
```

[↑ Back to docs](README_md_docs.md)

### `cmake_minimum_required`

```
```cmake
cmake_minimum_required(VERSION 3.10)

```

[↑ Back to docs](README_md_docs.md)

### `com`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `common`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `compatible`

```

MinIO C++ SDK is Simple Storage Service (aka S3) client to perform bucket and object operations to any Amazon S3 compatible object storage service.

```

[↑ Back to docs](README_md_docs.md)

### `compiler`

```
* [vcpkg](https://vcpkg.io/en/index.html) package manager.
* A working C++ compiler that supports at least C++17.

```

[↑ Back to docs](README_md_docs.md)

### `complete`

```

For a complete list of APIs and examples, please take a look at the [MinIO C++ Client API Reference](https://minio-cpp.min.io/)

```

[↑ Back to docs](README_md_docs.md)

### `config`

```

Note that cmake also supports multi-configuration generators. Multi-configuration generators don't use `CMAKE_BUILD_TYPE` during configure time. For ...
```

[↑ Back to docs](README_md_docs.md)

### `configuration`

```

Note that cmake also supports multi-configuration generators. Multi-configuration generators don't use `CMAKE_BUILD_TYPE` during configure time. For ...
```

[↑ Back to docs](README_md_docs.md)

### `configure`

```

Note that cmake also supports multi-configuration generators. Multi-configuration generators don't use `CMAKE_BUILD_TYPE` during configure time. For ...
```

[↑ Back to docs](README_md_docs.md)

### `consumed`

```

MinIO C++ cliend SDK can be consumed as a dependency in CMakeLists.txt, the following can be used as an example:

```

[↑ Back to docs](README_md_docs.md)

### `contains`

```

Note that `miniocpp::miniocpp` is a cmake imported target, which contains all the instructions necessary to use `minio-cpp` library from your cmake p...
```

[↑ Back to docs](README_md_docs.md)

### `cout`

```
    if (!resp) {
      std::cout << "unable to do bucket existence check; " << resp.Error()
                << std::endl;
```

[↑ Back to docs](README_md_docs.md)

### `cpp`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `create`

```

We recommend the setup with `VCPKG_ROOT` for development. In that case there is a `configure.sh` script, that can be used to create both Debug and Re...
```

[↑ Back to docs](README_md_docs.md)

### `credential`

```

  // Create credential provider.
  minio::creds::StaticProvider provider(
```

[↑ Back to docs](README_md_docs.md)

### `creds`

```
  // Create credential provider.
  minio::creds::StaticProvider provider(
      "Q3AM3UQ867SPQQA43P2F", "zuf+tfteSlswRu7BJ86wekitnifILbZam1KYY3TG");
```

[↑ Back to docs](README_md_docs.md)

### `cxx_std_17`

```
# Make sure you are using at least C++17:
target_compile_features(miniocpp-example PUBLIC cxx_std_17)
```
```

[↑ Back to docs](README_md_docs.md)


## D

### `DCMAKE_BUILD_TYPE`

```
$ ${VCPKG_ROOT}/vcpkg install
$ cmake . -B build/Debug -DCMAKE_BUILD_TYPE=Debug -DMINIO_CPP_TEST=ON -DCMAKE_TOOLCHAIN_FILE=${VCPKG_ROOT}/scripts/build...
```

[↑ Back to docs](README_md_docs.md)

### `DCMAKE_TOOLCHAIN_FILE`

```
$ ${VCPKG_ROOT}/vcpkg install
$ cmake . -B build/Debug -DCMAKE_BUILD_TYPE=Debug -DMINIO_CPP_TEST=ON -DCMAKE_TOOLCHAIN_FILE=${VCPKG_ROOT}/scripts/build...
```

[↑ Back to docs](README_md_docs.md)

### `DMINIO_CPP_TEST`

```
$ ${VCPKG_ROOT}/vcpkg install
$ cmake . -B build/Debug -DCMAKE_BUILD_TYPE=Debug -DMINIO_CPP_TEST=ON -DCMAKE_TOOLCHAIN_FILE=${VCPKG_ROOT}/scripts/build...
```

[↑ Back to docs](README_md_docs.md)

### `Debug`

```
$ ${VCPKG_ROOT}/vcpkg install
$ cmake . -B build/Debug -DCMAKE_BUILD_TYPE=Debug -DMINIO_CPP_TEST=ON -DCMAKE_TOOLCHAIN_FILE=${VCPKG_ROOT}/scripts/build...
```

[↑ Back to docs](README_md_docs.md)

### `dependencies`

```

Typically `minio-cpp` will be part of dependencies specified in `vcpkg.json` file:

```

[↑ Back to docs](README_md_docs.md)

### `dependency`

```

MinIO C++ cliend SDK can be consumed as a dependency in CMakeLists.txt, the following can be used as an example:

```

[↑ Back to docs](README_md_docs.md)

### `development`

```

We recommend the setup with `VCPKG_ROOT` for development. In that case there is a `configure.sh` script, that can be used to create both Debug and Re...
```

[↑ Back to docs](README_md_docs.md)

### `distributed`

```

This SDK is distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0), see [LICENSE](https://github.com/minio/...
```

[↑ Back to docs](README_md_docs.md)

### `docs`

```
{
  "$schema": "https://raw.githubusercontent.com/microsoft/vcpkg-tool/main/docs/vcpkg.schema.json",
  "name": "your-project",
```

[↑ Back to docs](README_md_docs.md)

### `don`

```

Note that cmake also supports multi-configuration generators. Multi-configuration generators don't use `CMAKE_BUILD_TYPE` during configure time. For ...
```

[↑ Back to docs](README_md_docs.md)

### `during`

```

Note that cmake also supports multi-configuration generators. Multi-configuration generators don't use `CMAKE_BUILD_TYPE` during configure time. For ...
```

[↑ Back to docs](README_md_docs.md)


## E

### `EXIT_FAILURE`

```
                << std::endl;
      return EXIT_FAILURE;
    }
```

[↑ Back to docs](README_md_docs.md)

### `EXIT_SUCCESS`

```

  return EXIT_SUCCESS;
}
```

[↑ Back to docs](README_md_docs.md)

### `Error`

```
    if (!resp) {
      std::cout << "unable to do bucket existence check; " << resp.Error()
                << std::endl;
```

[↑ Back to docs](README_md_docs.md)

### `Example`

```

## Example:: file-uploader.cc

```

[↑ Back to docs](README_md_docs.md)

### `endl`

```
      std::cout << "unable to do bucket existence check; " << resp.Error()
                << std::endl;
      return EXIT_FAILURE;
```

[↑ Back to docs](README_md_docs.md)

### `environment`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `example`

```

For a complete list of APIs and examples, please take a look at the [MinIO C++ Client API Reference](https://minio-cpp.min.io/)

```

[↑ Back to docs](README_md_docs.md)

### `examples`

```

For a complete list of APIs and examples, please take a look at the [MinIO C++ Client API Reference](https://minio-cpp.min.io/)

```

[↑ Back to docs](README_md_docs.md)

### `executable`

```

# Create an executable called miniocpp-example:
add_executable(miniocpp-example example.cpp)
```

[↑ Back to docs](README_md_docs.md)

### `exist`

```

  // Check 'asiatrip' bucket exist or not.
  bool exist;
```

[↑ Back to docs](README_md_docs.md)

### `existence`

```
    if (!resp) {
      std::cout << "unable to do bucket existence check; " << resp.Error()
                << std::endl;
```

[↑ Back to docs](README_md_docs.md)


## F

### `For`

```

For a complete list of APIs and examples, please take a look at the [MinIO C++ Client API Reference](https://minio-cpp.min.io/)

```

[↑ Back to docs](README_md_docs.md)

### `file`

```

Typically `minio-cpp` will be part of dependencies specified in `vcpkg.json` file:

```

[↑ Back to docs](README_md_docs.md)

### `filename`

```
  args.object = "asiaphotos-2015.zip";
  args.filename = "/home/user/Photos/asiaphotos.zip";

```

[↑ Back to docs](README_md_docs.md)

### `find`

```

# This will try to find miniocpp package and all its dependencies.
find_package(miniocpp REQUIRED)
```

[↑ Back to docs](README_md_docs.md)

### `find_package`

```
# This will try to find miniocpp package and all its dependencies.
find_package(miniocpp REQUIRED)

```

[↑ Back to docs](README_md_docs.md)

### `following`

```

MinIO C++ cliend SDK can be consumed as a dependency in CMakeLists.txt, the following can be used as an example:

```

[↑ Back to docs](README_md_docs.md)

### `for`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `from`

```

Note that `miniocpp::miniocpp` is a cmake imported target, which contains all the instructions necessary to use `minio-cpp` library from your cmake p...
```

[↑ Back to docs](README_md_docs.md)


## G

### `generators`

```

Note that cmake also supports multi-configuration generators. Multi-configuration generators don't use `CMAKE_BUILD_TYPE` during configure time. For ...
```

[↑ Back to docs](README_md_docs.md)

### `git`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `github`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `githubusercontent`

```
{
  "$schema": "https://raw.githubusercontent.com/microsoft/vcpkg-tool/main/docs/vcpkg.schema.json",
  "name": "your-project",
```

[↑ Back to docs](README_md_docs.md)


## H

### `Hacking`

```

## Hacking minio-cpp

```

[↑ Back to docs](README_md_docs.md)

### `handle`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `have`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `higher`

```

* [cmake](https://cmake.org/) 3.10 or higher.
* [vcpkg](https://vcpkg.io/en/index.html) package manager.
```

[↑ Back to docs](README_md_docs.md)

### `home`

```

  // Upload '/home/user/Photos/asiaphotos.zip' as object name
  // 'asiaphotos-2015.zip' to bucket 'asiatrip'.
```

[↑ Back to docs](README_md_docs.md)

### `html`

```
* [cmake](https://cmake.org/) 3.10 or higher.
* [vcpkg](https://vcpkg.io/en/index.html) package manager.
* A working C++ compiler that supports at lea...
```

[↑ Back to docs](README_md_docs.md)

### `https`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)


## I

### `Installation`

```

## Installation via `vcpkg`

```

[↑ Back to docs](README_md_docs.md)

### `img`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `imported`

```

Note that `miniocpp::miniocpp` is a cmake imported target, which contains all the instructions necessary to use `minio-cpp` library from your cmake p...
```

[↑ Back to docs](README_md_docs.md)

### `include`

```
```c++
#include <miniocpp/client.h>

```

[↑ Back to docs](README_md_docs.md)

### `index`

```
* [cmake](https://cmake.org/) 3.10 or higher.
* [vcpkg](https://vcpkg.io/en/index.html) package manager.
* A working C++ compiler that supports at lea...
```

[↑ Back to docs](README_md_docs.md)

### `information`

```

This SDK is distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0), see [LICENSE](https://github.com/minio/...
```

[↑ Back to docs](README_md_docs.md)

### `install`

```

MinIO C++ client SDK can be installed via `vcpkg` package manager:

```

[↑ Back to docs](README_md_docs.md)

### `installation`

```

In order to run minio-cpp tests and examples, you can do the following assuming `VCPKG_ROOT` points to a valid `vcpkg` installation:

```

[↑ Back to docs](README_md_docs.md)

### `installed`

```

MinIO C++ client SDK can be installed via `vcpkg` package manager:

```

[↑ Back to docs](README_md_docs.md)

### `instructions`

```

Note that `miniocpp::miniocpp` is a cmake imported target, which contains all the instructions necessary to use `minio-cpp` library from your cmake p...
```

[↑ Back to docs](README_md_docs.md)

### `int`

```

In order to run minio-cpp tests and examples, you can do the following assuming `VCPKG_ROOT` points to a valid `vcpkg` installation:

```

[↑ Back to docs](README_md_docs.md)

### `its`

```

# This will try to find miniocpp package and all its dependencies.
find_package(miniocpp REQUIRED)
```

[↑ Back to docs](README_md_docs.md)


## J

### `json`

```

Typically `minio-cpp` will be part of dependencies specified in `vcpkg.json` file:

```

[↑ Back to docs](README_md_docs.md)


## L

### `LANGUAGES`

```

project(miniocpp_example LANGUAGES C CXX)

```

[↑ Back to docs](README_md_docs.md)

### `LICENSE`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `License`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `Link`

```

# Link the executable to miniocpp and all its dependencies:
target_link_libraries(miniocpp-example PRIVATE miniocpp::miniocpp)
```

[↑ Back to docs](README_md_docs.md)

### `least`

```
* [vcpkg](https://vcpkg.io/en/index.html) package manager.
* A working C++ compiler that supports at least C++17.

```

[↑ Back to docs](README_md_docs.md)

### `library`

```

Note that `miniocpp::miniocpp` is a cmake imported target, which contains all the instructions necessary to use `minio-cpp` library from your cmake p...
```

[↑ Back to docs](README_md_docs.md)

### `license`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `licenses`

```

This SDK is distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0), see [LICENSE](https://github.com/minio/...
```

[↑ Back to docs](README_md_docs.md)

### `like`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `list`

```

For a complete list of APIs and examples, please take a look at the [MinIO C++ Client API Reference](https://minio-cpp.min.io/)

```

[↑ Back to docs](README_md_docs.md)

### `locally`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `look`

```

For a complete list of APIs and examples, please take a look at the [MinIO C++ Client API Reference](https://minio-cpp.min.io/)

```

[↑ Back to docs](README_md_docs.md)


## M

### `Make`

```

MinIO C++ cliend SDK can be consumed as a dependency in CMakeLists.txt, the following can be used as an example:

```

[↑ Back to docs](README_md_docs.md)

### `MakeBucket`

```
  if (!exist) {
    minio::s3::MakeBucketArgs args;
    args.bucket = bucket_name;
```

[↑ Back to docs](README_md_docs.md)

### `MakeBucketArgs`

```
  if (!exist) {
    minio::s3::MakeBucketArgs args;
    args.bucket = bucket_name;
```

[↑ Back to docs](README_md_docs.md)

### `MakeBucketResponse`

```

    minio::s3::MakeBucketResponse resp = client.MakeBucket(args);
    if (!resp) {
```

[↑ Back to docs](README_md_docs.md)

### `MinIO`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `Multi`

```

Note that cmake also supports multi-configuration generators. Multi-configuration generators don't use `CMAKE_BUILD_TYPE` during configure time. For ...
```

[↑ Back to docs](README_md_docs.md)

### `main`

```
{
  "$schema": "https://raw.githubusercontent.com/microsoft/vcpkg-tool/main/docs/vcpkg.schema.json",
  "name": "your-project",
```

[↑ Back to docs](README_md_docs.md)

### `manager`

```
* [cmake](https://cmake.org/) 3.10 or higher.
* [vcpkg](https://vcpkg.io/en/index.html) package manager.
* A working C++ compiler that supports at lea...
```

[↑ Back to docs](README_md_docs.md)

### `master`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `microsoft`

```
{
  "$schema": "https://raw.githubusercontent.com/microsoft/vcpkg-tool/main/docs/vcpkg.schema.json",
  "name": "your-project",
```

[↑ Back to docs](README_md_docs.md)

### `min`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `minio`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `miniocpp`

```

project(miniocpp_example LANGUAGES C CXX)

```

[↑ Back to docs](README_md_docs.md)

### `miniocpp_example`

```

project(miniocpp_example LANGUAGES C CXX)

```

[↑ Back to docs](README_md_docs.md)

### `more`

```

This SDK is distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0), see [LICENSE](https://github.com/minio/...
```

[↑ Back to docs](README_md_docs.md)

### `multi`

```

Note that cmake also supports multi-configuration generators. Multi-configuration generators don't use `CMAKE_BUILD_TYPE` during configure time. For ...
```

[↑ Back to docs](README_md_docs.md)

### `multiple`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)


## N

### `Note`

```

Note that `miniocpp::miniocpp` is a cmake imported target, which contains all the instructions necessary to use `minio-cpp` library from your cmake p...
```

[↑ Back to docs](README_md_docs.md)

### `name`

```
  "$schema": "https://raw.githubusercontent.com/microsoft/vcpkg-tool/main/docs/vcpkg.schema.json",
  "name": "your-project",
  "version": "0.0.1",
```

[↑ Back to docs](README_md_docs.md)

### `necessary`

```

Note that `miniocpp::miniocpp` is a cmake imported target, which contains all the instructions necessary to use `minio-cpp` library from your cmake p...
```

[↑ Back to docs](README_md_docs.md)

### `not`

```

  // Check 'asiatrip' bucket exist or not.
  bool exist;
```

[↑ Back to docs](README_md_docs.md)


## O

### `object`

```

MinIO C++ SDK is Simple Storage Service (aka S3) client to perform bucket and object operations to any Amazon S3 compatible object storage service.

```

[↑ Back to docs](README_md_docs.md)

### `only`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `operations`

```

MinIO C++ SDK is Simple Storage Service (aka S3) client to perform bucket and object operations to any Amazon S3 compatible object storage service.

```

[↑ Back to docs](README_md_docs.md)

### `order`

```

In order to run minio-cpp tests and examples, you can do the following assuming `VCPKG_ROOT` points to a valid `vcpkg` installation:

```

[↑ Back to docs](README_md_docs.md)

### `org`

```

* [cmake](https://cmake.org/) 3.10 or higher.
* [vcpkg](https://vcpkg.io/en/index.html) package manager.
```

[↑ Back to docs](README_md_docs.md)


## P

### `PRIVATE`

```
# Link the executable to miniocpp and all its dependencies:
target_link_libraries(miniocpp-example PRIVATE miniocpp::miniocpp)

```

[↑ Back to docs](README_md_docs.md)

### `PUBLIC`

```
# Make sure you are using at least C++17:
target_compile_features(miniocpp-example PUBLIC cxx_std_17)
```
```

[↑ Back to docs](README_md_docs.md)

### `Photos`

```

  // Upload '/home/user/Photos/asiaphotos.zip' as object name
  // 'asiaphotos-2015.zip' to bucket 'asiatrip'.
```

[↑ Back to docs](README_md_docs.md)

### `package`

```
* [cmake](https://cmake.org/) 3.10 or higher.
* [vcpkg](https://vcpkg.io/en/index.html) package manager.
* A working C++ compiler that supports at lea...
```

[↑ Back to docs](README_md_docs.md)

### `part`

```

Typically `minio-cpp` will be part of dependencies specified in `vcpkg.json` file:

```

[↑ Back to docs](README_md_docs.md)

### `perform`

```

MinIO C++ SDK is Simple Storage Service (aka S3) client to perform bucket and object operations to any Amazon S3 compatible object storage service.

```

[↑ Back to docs](README_md_docs.md)

### `play`

```
  // Create S3 base URL.
  minio::s3::BaseUrl base_url("play.min.io");

```

[↑ Back to docs](README_md_docs.md)

### `please`

```

For a complete list of APIs and examples, please take a look at the [MinIO C++ Client API Reference](https://minio-cpp.min.io/)

```

[↑ Back to docs](README_md_docs.md)

### `points`

```

In order to run minio-cpp tests and examples, you can do the following assuming `VCPKG_ROOT` points to a valid `vcpkg` installation:

```

[↑ Back to docs](README_md_docs.md)

### `possible`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `project`

```
  "$schema": "https://raw.githubusercontent.com/microsoft/vcpkg-tool/main/docs/vcpkg.schema.json",
  "name": "your-project",
  "version": "0.0.1",
```

[↑ Back to docs](README_md_docs.md)

### `projects`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `projet`

```

Note that `miniocpp::miniocpp` is a cmake imported target, which contains all the instructions necessary to use `minio-cpp` library from your cmake p...
```

[↑ Back to docs](README_md_docs.md)

### `provider`

```

  // Create credential provider.
  minio::creds::StaticProvider provider(
```

[↑ Back to docs](README_md_docs.md)


## Q

### `Q3AM3UQ867SPQQA43P2F`

```
  minio::creds::StaticProvider provider(
      "Q3AM3UQ867SPQQA43P2F", "zuf+tfteSlswRu7BJ86wekitnifILbZam1KYY3TG");

```

[↑ Back to docs](README_md_docs.md)


## R

### `REQUIRED`

```
# This will try to find miniocpp package and all its dependencies.
find_package(miniocpp REQUIRED)

```

[↑ Back to docs](README_md_docs.md)

### `Reference`

```

For a complete list of APIs and examples, please take a look at the [MinIO C++ Client API Reference](https://minio-cpp.min.io/)

```

[↑ Back to docs](README_md_docs.md)

### `Release`

```

We recommend the setup with `VCPKG_ROOT` for development. In that case there is a `configure.sh` script, that can be used to create both Debug and Re...
```

[↑ Back to docs](README_md_docs.md)

### `Requirements`

```

## Build Requirements

```

[↑ Back to docs](README_md_docs.md)

### `raw`

```
{
  "$schema": "https://raw.githubusercontent.com/microsoft/vcpkg-tool/main/docs/vcpkg.schema.json",
  "name": "your-project",
```

[↑ Back to docs](README_md_docs.md)

### `recommend`

```

We recommend the setup with `VCPKG_ROOT` for development. In that case there is a `configure.sh` script, that can be used to create both Debug and Re...
```

[↑ Back to docs](README_md_docs.md)

### `required`

```
```cmake
cmake_minimum_required(VERSION 3.10)

```

[↑ Back to docs](README_md_docs.md)

### `resp`

```

    minio::s3::BucketExistsResponse resp = client.BucketExists(args);
    if (!resp) {
```

[↑ Back to docs](README_md_docs.md)

### `return`

```
                << std::endl;
      return EXIT_FAILURE;
    }
```

[↑ Back to docs](README_md_docs.md)

### `run`

```

In order to run minio-cpp tests and examples, you can do the following assuming `VCPKG_ROOT` points to a valid `vcpkg` installation:

```

[↑ Back to docs](README_md_docs.md)


## S

### `SDK`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `Service`

```

MinIO C++ SDK is Simple Storage Service (aka S3) client to perform bucket and object operations to any Amazon S3 compatible object storage service.

```

[↑ Back to docs](README_md_docs.md)

### `Simple`

```

MinIO C++ SDK is Simple Storage Service (aka S3) client to perform bucket and object operations to any Amazon S3 compatible object storage service.

```

[↑ Back to docs](README_md_docs.md)

### `Slack`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `Sourcegraph`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `StaticProvider`

```
  // Create credential provider.
  minio::creds::StaticProvider provider(
      "Q3AM3UQ867SPQQA43P2F", "zuf+tfteSlswRu7BJ86wekitnifILbZam1KYY3TG");
```

[↑ Back to docs](README_md_docs.md)

### `Storage`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `Studio`

```

Note that cmake also supports multi-configuration generators. Multi-configuration generators don't use `CMAKE_BUILD_TYPE` during configure time. For ...
```

[↑ Back to docs](README_md_docs.md)

### `schema`

```
{
  "$schema": "https://raw.githubusercontent.com/microsoft/vcpkg-tool/main/docs/vcpkg.schema.json",
  "name": "your-project",
```

[↑ Back to docs](README_md_docs.md)

### `script`

```
$ ${VCPKG_ROOT}/vcpkg install
$ cmake . -B build/Debug -DCMAKE_BUILD_TYPE=Debug -DMINIO_CPP_TEST=ON -DCMAKE_TOOLCHAIN_FILE=${VCPKG_ROOT}/scripts/build...
```

[↑ Back to docs](README_md_docs.md)

### `scripts`

```
$ ${VCPKG_ROOT}/vcpkg install
$ cmake . -B build/Debug -DCMAKE_BUILD_TYPE=Debug -DMINIO_CPP_TEST=ON -DCMAKE_TOOLCHAIN_FILE=${VCPKG_ROOT}/scripts/build...
```

[↑ Back to docs](README_md_docs.md)

### `see`

```

This SDK is distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0), see [LICENSE](https://github.com/minio/...
```

[↑ Back to docs](README_md_docs.md)

### `service`

```

MinIO C++ SDK is Simple Storage Service (aka S3) client to perform bucket and object operations to any Amazon S3 compatible object storage service.

```

[↑ Back to docs](README_md_docs.md)

### `set`

```

Note that cmake also supports multi-configuration generators. Multi-configuration generators don't use `CMAKE_BUILD_TYPE` during configure time. For ...
```

[↑ Back to docs](README_md_docs.md)

### `setup`

```

Note that cmake also supports multi-configuration generators. Multi-configuration generators don't use `CMAKE_BUILD_TYPE` during configure time. For ...
```

[↑ Back to docs](README_md_docs.md)

### `shields`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `single`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `slack`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `sourcegraph`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)

### `specified`

```

Typically `minio-cpp` will be part of dependencies specified in `vcpkg.json` file:

```

[↑ Back to docs](README_md_docs.md)

### `std`

```
# Make sure you are using at least C++17:
target_compile_features(miniocpp-example PUBLIC cxx_std_17)
```
```

[↑ Back to docs](README_md_docs.md)

### `storage`

```

MinIO C++ SDK is Simple Storage Service (aka S3) client to perform bucket and object operations to any Amazon S3 compatible object storage service.

```

[↑ Back to docs](README_md_docs.md)

### `string`

```
  minio::s3::Client client(base_url, &provider);
  std::string bucket_name = "asiatrip";

```

[↑ Back to docs](README_md_docs.md)

### `successfully`

```

  std::cout << "'/home/user/Photos/asiaphotos.zip' is successfully uploaded as "
            << "object 'asiaphotos-2015.zip' to bucket 'asiatrip'."
```

[↑ Back to docs](README_md_docs.md)

### `supports`

```
* [vcpkg](https://vcpkg.io/en/index.html) package manager.
* A working C++ compiler that supports at least C++17.

```

[↑ Back to docs](README_md_docs.md)

### `sure`

```

# Make sure you are using at least C++17:
target_compile_features(miniocpp-example PUBLIC cxx_std_17)
```

[↑ Back to docs](README_md_docs.md)

### `svg`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)


## T

### `The`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `This`

```

# This will try to find miniocpp package and all its dependencies.
find_package(miniocpp REQUIRED)
```

[↑ Back to docs](README_md_docs.md)

### `Typically`

```

Typically `minio-cpp` will be part of dependencies specified in `vcpkg.json` file:

```

[↑ Back to docs](README_md_docs.md)

### `take`

```

For a complete list of APIs and examples, please take a look at the [MinIO C++ Client API Reference](https://minio-cpp.min.io/)

```

[↑ Back to docs](README_md_docs.md)

### `target`

```
# Link the executable to miniocpp and all its dependencies:
target_link_libraries(miniocpp-example PRIVATE miniocpp::miniocpp)

```

[↑ Back to docs](README_md_docs.md)

### `target_compile_features`

```
# Make sure you are using at least C++17:
target_compile_features(miniocpp-example PUBLIC cxx_std_17)
```
```

[↑ Back to docs](README_md_docs.md)

### `target_link_libraries`

```
# Link the executable to miniocpp and all its dependencies:
target_link_libraries(miniocpp-example PRIVATE miniocpp::miniocpp)

```

[↑ Back to docs](README_md_docs.md)

### `test`

```

In order to run minio-cpp tests and examples, you can do the following assuming `VCPKG_ROOT` points to a valid `vcpkg` installation:

```

[↑ Back to docs](README_md_docs.md)

### `tests`

```

In order to run minio-cpp tests and examples, you can do the following assuming `VCPKG_ROOT` points to a valid `vcpkg` installation:

```

[↑ Back to docs](README_md_docs.md)

### `that`

```
* [vcpkg](https://vcpkg.io/en/index.html) package manager.
* A working C++ compiler that supports at least C++17.

```

[↑ Back to docs](README_md_docs.md)

### `the`

```

For a complete list of APIs and examples, please take a look at the [MinIO C++ Client API Reference](https://minio-cpp.min.io/)

```

[↑ Back to docs](README_md_docs.md)

### `there`

```

We recommend the setup with `VCPKG_ROOT` for development. In that case there is a `configure.sh` script, that can be used to create both Debug and Re...
```

[↑ Back to docs](README_md_docs.md)

### `this`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `time`

```

Note that cmake also supports multi-configuration generators. Multi-configuration generators don't use `CMAKE_BUILD_TYPE` during configure time. For ...
```

[↑ Back to docs](README_md_docs.md)

### `tool`

```
{
  "$schema": "https://raw.githubusercontent.com/microsoft/vcpkg-tool/main/docs/vcpkg.schema.json",
  "name": "your-project",
```

[↑ Back to docs](README_md_docs.md)

### `try`

```

# This will try to find miniocpp package and all its dependencies.
find_package(miniocpp REQUIRED)
```

[↑ Back to docs](README_md_docs.md)

### `txt`

```

MinIO C++ cliend SDK can be consumed as a dependency in CMakeLists.txt, the following can be used as an example:

```

[↑ Back to docs](README_md_docs.md)

### `type`

```
# MinIO C++ Client SDK for Amazon S3 Compatible Cloud Storage [![Slack](https://slack.min.io/slack?type=svg)](https://slack.min.io) [![Sourcegraph](ht...
```

[↑ Back to docs](README_md_docs.md)


## U

### `URL`

```
int main(int argc, char* argv[]) {
  // Create S3 base URL.
  minio::s3::BaseUrl base_url("play.min.io");
```

[↑ Back to docs](README_md_docs.md)

### `Upload`

```

  // Upload '/home/user/Photos/asiaphotos.zip' as object name
  // 'asiaphotos-2015.zip' to bucket 'asiatrip'.
```

[↑ Back to docs](README_md_docs.md)

### `UploadObject`

```
  // 'asiaphotos-2015.zip' to bucket 'asiatrip'.
  minio::s3::UploadObjectArgs args;
  args.bucket = bucket_name;
```

[↑ Back to docs](README_md_docs.md)

### `UploadObjectArgs`

```
  // 'asiaphotos-2015.zip' to bucket 'asiatrip'.
  minio::s3::UploadObjectArgs args;
  args.bucket = bucket_name;
```

[↑ Back to docs](README_md_docs.md)

### `UploadObjectResponse`

```

  minio::s3::UploadObjectResponse resp = client.UploadObject(args);
  if (!resp) {
```

[↑ Back to docs](README_md_docs.md)

### `Using`

```

## Using `minio-cpp` with cmake

```

[↑ Back to docs](README_md_docs.md)

### `unable`

```
    if (!resp) {
      std::cout << "unable to do bucket existence check; " << resp.Error()
                << std::endl;
```

[↑ Back to docs](README_md_docs.md)

### `under`

```

This SDK is distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0), see [LICENSE](https://github.com/minio/...
```

[↑ Back to docs](README_md_docs.md)

### `upload`

```

## Example:: file-uploader.cc

```

[↑ Back to docs](README_md_docs.md)

### `uploaded`

```

  std::cout << "'/home/user/Photos/asiaphotos.zip' is successfully uploaded as "
            << "object 'asiaphotos-2015.zip' to bucket 'asiatrip'."
```

[↑ Back to docs](README_md_docs.md)

### `uploader`

```

## Example:: file-uploader.cc

```

[↑ Back to docs](README_md_docs.md)

### `use`

```
{
  "$schema": "https://raw.githubusercontent.com/microsoft/vcpkg-tool/main/docs/vcpkg.schema.json",
  "name": "your-project",
```

[↑ Back to docs](README_md_docs.md)

### `used`

```

MinIO C++ cliend SDK can be consumed as a dependency in CMakeLists.txt, the following can be used as an example:

```

[↑ Back to docs](README_md_docs.md)

### `user`

```
{
  "$schema": "https://raw.githubusercontent.com/microsoft/vcpkg-tool/main/docs/vcpkg.schema.json",
  "name": "your-project",
```

[↑ Back to docs](README_md_docs.md)

### `using`

```

# Make sure you are using at least C++17:
target_compile_features(miniocpp-example PUBLIC cxx_std_17)
```

[↑ Back to docs](README_md_docs.md)


## V

### `VCPKG_ROOT`

```

In order to run minio-cpp tests and examples, you can do the following assuming `VCPKG_ROOT` points to a valid `vcpkg` installation:

```

[↑ Back to docs](README_md_docs.md)

### `VERSION`

```
```cmake
cmake_minimum_required(VERSION 3.10)

```

[↑ Back to docs](README_md_docs.md)

### `Version`

```

This SDK is distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0), see [LICENSE](https://github.com/minio/...
```

[↑ Back to docs](README_md_docs.md)

### `Visual`

```

Note that cmake also supports multi-configuration generators. Multi-configuration generators don't use `CMAKE_BUILD_TYPE` during configure time. For ...
```

[↑ Back to docs](README_md_docs.md)

### `valid`

```

In order to run minio-cpp tests and examples, you can do the following assuming `VCPKG_ROOT` points to a valid `vcpkg` installation:

```

[↑ Back to docs](README_md_docs.md)

### `variable`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `vcpkg`

```
* [cmake](https://cmake.org/) 3.10 or higher.
* [vcpkg](https://vcpkg.io/en/index.html) package manager.
* A working C++ compiler that supports at lea...
```

[↑ Back to docs](README_md_docs.md)

### `version`

```
  "name": "your-project",
  "version": "0.0.1",
  "dependencies": [
```

[↑ Back to docs](README_md_docs.md)

### `via`

```

## Installation via `vcpkg`

```

[↑ Back to docs](README_md_docs.md)


## W

### `want`

```

The examples above assumed that you have `vcpkg` already installed and you have a `VCPKG_ROOT` environment variable set. This is common if you use `v...
```

[↑ Back to docs](README_md_docs.md)

### `way`

```

Note that cmake also supports multi-configuration generators. Multi-configuration generators don't use `CMAKE_BUILD_TYPE` during configure time. For ...
```

[↑ Back to docs](README_md_docs.md)

### `which`

```

Note that `miniocpp::miniocpp` is a cmake imported target, which contains all the instructions necessary to use `minio-cpp` library from your cmake p...
```

[↑ Back to docs](README_md_docs.md)

### `will`

```

Typically `minio-cpp` will be part of dependencies specified in `vcpkg.json` file:

```

[↑ Back to docs](README_md_docs.md)

### `with`

```

## Using `minio-cpp` with cmake

```

[↑ Back to docs](README_md_docs.md)

### `working`

```
* [vcpkg](https://vcpkg.io/en/index.html) package manager.
* A working C++ compiler that supports at least C++17.

```

[↑ Back to docs](README_md_docs.md)

### `www`

```

This SDK is distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0), see [LICENSE](https://github.com/minio/...
```

[↑ Back to docs](README_md_docs.md)


## Y

### `you`

```
  "$schema": "https://raw.githubusercontent.com/microsoft/vcpkg-tool/main/docs/vcpkg.schema.json",
  "name": "your-project",
  "version": "0.0.1",
```

[↑ Back to docs](README_md_docs.md)

### `your`

```
  "$schema": "https://raw.githubusercontent.com/microsoft/vcpkg-tool/main/docs/vcpkg.schema.json",
  "name": "your-project",
  "version": "0.0.1",
```

[↑ Back to docs](README_md_docs.md)


## Z

### `zip`

```

  // Upload '/home/user/Photos/asiaphotos.zip' as object name
  // 'asiaphotos-2015.zip' to bucket 'asiatrip'.
```

[↑ Back to docs](README_md_docs.md)

### `zuf`

```
  minio::creds::StaticProvider provider(
      "Q3AM3UQ867SPQQA43P2F", "zuf+tfteSlswRu7BJ86wekitnifILbZam1KYY3TG");

```

[↑ Back to docs](README_md_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
