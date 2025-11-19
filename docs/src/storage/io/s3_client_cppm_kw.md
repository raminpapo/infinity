# Keywords Index: s3_client.cppm

**Source:** `src/storage/io/s3_client.cppm`
**Total Keywords:** 52

---


## A

### `access_key`

```
             bool _https = false,
             std::string _access_key = "minioadmin",
             std::string _secret_key = "minioadmin")
```

[↑ Back to docs](s3_client_cppm_docs.md)


## B

### `BucketExists`

```

    virtual Status BucketExists(const std::string &bucket_name) = 0;
    virtual Status MakeBucket(const std::string &bucket_name) = 0;
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `bool`

```
    S3Client(std::string _url = "http://localhost:9000",
             bool _https = false,
             std::string _access_key = "minioadmin",
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `bucket_name`

```

    virtual Status DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) = 0;

```

[↑ Back to docs](s3_client_cppm_docs.md)


## C

### `CopyObject`

```

    virtual Status CopyObject(const std::string &src_bucket_name,
                              const std::string &src_object_name,
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `class`

```

export class S3Client {
public:
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `const`

```

    virtual Status DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) = 0;

```

[↑ Back to docs](s3_client_cppm_docs.md)


## D

### `DownloadObject`

```

    virtual Status DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) = 0;

```

[↑ Back to docs](s3_client_cppm_docs.md)

### `default`

```

    virtual ~S3Client() = default;

```

[↑ Back to docs](s3_client_cppm_docs.md)

### `dst_bucket_name`

```
                              const std::string &src_object_name,
                              const std::string &dst_bucket_name,
                  ...
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `dst_object_name`

```
                              const std::string &dst_bucket_name,
                              const std::string &dst_object_name) = 0;

```

[↑ Back to docs](s3_client_cppm_docs.md)


## E

### `export`

```
export module infinity_core:s3_client;

```

[↑ Back to docs](s3_client_cppm_docs.md)


## F

### `false`

```
    S3Client(std::string _url = "http://localhost:9000",
             bool _https = false,
             std::string _access_key = "minioadmin",
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `file_path`

```

    virtual Status DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) = 0;

```

[↑ Back to docs](s3_client_cppm_docs.md)


## H

### `http`

```
public:
    S3Client(std::string _url = "http://localhost:9000",
             bool _https = false,
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `https`

```
    S3Client(std::string _url = "http://localhost:9000",
             bool _https = false,
             std::string _access_key = "minioadmin",
```

[↑ Back to docs](s3_client_cppm_docs.md)


## I

### `Init`

```

    virtual Status Init() = 0;
    virtual Status UnInit() = 0;
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `import`

```

import :status;

```

[↑ Back to docs](s3_client_cppm_docs.md)

### `infinity`

```
export module infinity_core:s3_client;

```

[↑ Back to docs](s3_client_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:s3_client;

```

[↑ Back to docs](s3_client_cppm_docs.md)


## L

### `ListObjects`

```

    virtual Status ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) = 0;

```

[↑ Back to docs](s3_client_cppm_docs.md)

### `localhost`

```
public:
    S3Client(std::string _url = "http://localhost:9000",
             bool _https = false,
```

[↑ Back to docs](s3_client_cppm_docs.md)


## M

### `MakeBucket`

```
    virtual Status BucketExists(const std::string &bucket_name) = 0;
    virtual Status MakeBucket(const std::string &bucket_name) = 0;

```

[↑ Back to docs](s3_client_cppm_docs.md)

### `minioadmin`

```
             bool _https = false,
             std::string _access_key = "minioadmin",
             std::string _secret_key = "minioadmin")
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `module`

```
export module infinity_core:s3_client;

```

[↑ Back to docs](s3_client_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](s3_client_cppm_docs.md)


## O

### `object_name`

```

    virtual Status DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) = 0;

```

[↑ Back to docs](s3_client_cppm_docs.md)

### `object_names`

```

    virtual Status ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) = 0;

```

[↑ Back to docs](s3_client_cppm_docs.md)


## P

### `prefix`

```

    virtual Status ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) = 0;

```

[↑ Back to docs](s3_client_cppm_docs.md)

### `protected`

```

protected:
    std::string url;
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `public`

```
export class S3Client {
public:
    S3Client(std::string _url = "http://localhost:9000",
```

[↑ Back to docs](s3_client_cppm_docs.md)


## R

### `RemoveObject`

```

    virtual Status RemoveObject(const std::string &bucket_name, const std::string &object_name) = 0;

```

[↑ Back to docs](s3_client_cppm_docs.md)


## S

### `S3Client`

```

export class S3Client {
public:
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `Status`

```

    virtual Status Init() = 0;
    virtual Status UnInit() = 0;
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `s3_client`

```
export module infinity_core:s3_client;

```

[↑ Back to docs](s3_client_cppm_docs.md)

### `secret_key`

```
             std::string _access_key = "minioadmin",
             std::string _secret_key = "minioadmin")
        : url(_url), https(_https), access_k...
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `src_bucket_name`

```

    virtual Status CopyObject(const std::string &src_bucket_name,
                              const std::string &src_object_name,
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `src_object_name`

```
    virtual Status CopyObject(const std::string &src_bucket_name,
                              const std::string &src_object_name,
                  ...
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `status`

```

import :status;

```

[↑ Back to docs](s3_client_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](s3_client_cppm_docs.md)

### `string`

```
public:
    S3Client(std::string _url = "http://localhost:9000",
             bool _https = false,
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `string_view`

```

    virtual Status ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) = 0;

```

[↑ Back to docs](s3_client_cppm_docs.md)


## T

### `third_party`

```

import third_party;

```

[↑ Back to docs](s3_client_cppm_docs.md)


## U

### `UnInit`

```
    virtual Status Init() = 0;
    virtual Status UnInit() = 0;

```

[↑ Back to docs](s3_client_cppm_docs.md)

### `UploadObject`

```

    virtual Status UploadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) = 0;

```

[↑ Back to docs](s3_client_cppm_docs.md)

### `url`

```
public:
    S3Client(std::string _url = "http://localhost:9000",
             bool _https = false,
```

[↑ Back to docs](s3_client_cppm_docs.md)


## V

### `vector`

```

    virtual Status ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) = 0;

```

[↑ Back to docs](s3_client_cppm_docs.md)

### `virtual`

```

    virtual ~S3Client() = default;

```

[↑ Back to docs](s3_client_cppm_docs.md)


## _

### `_access_key`

```
             bool _https = false,
             std::string _access_key = "minioadmin",
             std::string _secret_key = "minioadmin")
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `_https`

```
    S3Client(std::string _url = "http://localhost:9000",
             bool _https = false,
             std::string _access_key = "minioadmin",
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `_secret_key`

```
             std::string _access_key = "minioadmin",
             std::string _secret_key = "minioadmin")
        : url(_url), https(_https), access_k...
```

[↑ Back to docs](s3_client_cppm_docs.md)

### `_url`

```
public:
    S3Client(std::string _url = "http://localhost:9000",
             bool _https = false,
```

[↑ Back to docs](s3_client_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
