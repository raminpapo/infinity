# Keywords Index: s3_client_minio.cppm

**Source:** `src/storage/io/s3_client_minio.cppm`
**Total Keywords:** 65

---


## A

### `access_key`

```
                  bool https = false,
                  const std::string &access_key = "minioadmin",
                  const std::string &secret_key ...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## B

### `BaseUrl`

```
private:
    minio::s3::BaseUrl base_url;
    minio::creds::StaticProvider provider;
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `BucketExists`

```
                      const std::string &dst_object_name) final;
    Status BucketExists(const std::string &bucket_name) final;
    Status MakeBucket(...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `base_url`

```
                  const std::string &secret_key = "minioadmin")
        : S3Client(url, https, access_key, secret_key), base_url(url, https), provider...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `bool`

```
    S3ClientMinio(const std::string &url = "http://localhost:9000",
                  bool https = false,
                  const std::string &access_...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `bucket_name`

```

    Status DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) final;
    Status UploadObjec...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## C

### `Client`

```

export class S3ClientMinio final : public S3Client {
public:
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `CopyObject`

```
    Status RemoveObject(const std::string &bucket_name, const std::string &object_name) final;
    Status CopyObject(const std::string &src_bucket_nam...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `class`

```

export class S3ClientMinio final : public S3Client {
public:
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `client_`

```
export module infinity_core:s3_client_minio;

```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `const`

```
public:
    S3ClientMinio(const std::string &url = "http://localhost:9000",
                  bool https = false,
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `creds`

```
    minio::s3::BaseUrl base_url;
    minio::creds::StaticProvider provider;
    std::unique_ptr<minio::s3::Client> client_{};
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("S3ClientMinio");
#endif
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `DownloadObject`

```

    Status DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) final;
    Status UploadObjec...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `dst_bucket_name`

```
                      const std::string &src_object_name,
                      const std::string &dst_bucket_name,
                      const std::s...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `dst_object_name`

```
                      const std::string &dst_bucket_name,
                      const std::string &dst_object_name) final;
    Status BucketExists(con...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## E

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("S3ClientMinio");
#endif
    }
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `export`

```
export module infinity_core:s3_client_minio;

```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## F

### `false`

```
    S3ClientMinio(const std::string &url = "http://localhost:9000",
                  bool https = false,
                  const std::string &access_...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `file_path`

```

    Status DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) final;
    Status UploadObjec...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `final`

```

export class S3ClientMinio final : public S3Client {
public:
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("S3ClientMinio");
#endif
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `global_resource_usage`

```
import third_party;
import global_resource_usage;

```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## H

### `http`

```
public:
    S3ClientMinio(const std::string &url = "http://localhost:9000",
                  bool https = false,
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `https`

```
    S3ClientMinio(const std::string &url = "http://localhost:9000",
                  bool https = false,
                  const std::string &access_...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```

#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("S3ClientMinio");
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("S3ClientMinio");
#endif
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `Init`

```

    Status Init() final;
    Status UnInit() final;
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `ifdef`

```

#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("S3ClientMinio");
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `import`

```

import :s3_client;

```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `infinity`

```
export module infinity_core:s3_client_minio;

```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:s3_client_minio;

```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## L

### `ListObjects`

```
    Status MakeBucket(const std::string &bucket_name) final;
    Status ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `localhost`

```
public:
    S3ClientMinio(const std::string &url = "http://localhost:9000",
                  bool https = false,
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## M

### `MakeBucket`

```
    Status BucketExists(const std::string &bucket_name) final;
    Status MakeBucket(const std::string &bucket_name) final;
    Status ListObjects(std...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `make_unique`

```
        : S3Client(url, https, access_key, secret_key), base_url(url, https), provider(access_key, secret_key) {
        client_ = std::make_unique<mi...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `minio`

```
export module infinity_core:s3_client_minio;

```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `minioadmin`

```
                  bool https = false,
                  const std::string &access_key = "minioadmin",
                  const std::string &secret_key ...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `module`

```
export module infinity_core:s3_client_minio;

```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## O

### `object_name`

```

    Status DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) final;
    Status UploadObjec...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `object_names`

```
    Status MakeBucket(const std::string &bucket_name) final;
    Status ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## P

### `prefix`

```
    Status MakeBucket(const std::string &bucket_name) final;
    Status ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `private`

```

private:
    minio::s3::BaseUrl base_url;
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `provider`

```
                  const std::string &secret_key = "minioadmin")
        : S3Client(url, https, access_key, secret_key), base_url(url, https), provider...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `public`

```

export class S3ClientMinio final : public S3Client {
public:
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## R

### `RemoveObject`

```
    Status UploadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) final;
    Status RemoveObject(c...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## S

### `S3Client`

```

export class S3ClientMinio final : public S3Client {
public:
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `S3ClientMinio`

```

export class S3ClientMinio final : public S3Client {
public:
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `StaticProvider`

```
    minio::s3::BaseUrl base_url;
    minio::creds::StaticProvider provider;
    std::unique_ptr<minio::s3::Client> client_{};
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `Status`

```

    Status Init() final;
    Status UnInit() final;
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `s3_client`

```
export module infinity_core:s3_client_minio;

```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `s3_client_minio`

```
export module infinity_core:s3_client_minio;

```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `secret_key`

```
                  const std::string &access_key = "minioadmin",
                  const std::string &secret_key = "minioadmin")
        : S3Client(url...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `src_bucket_name`

```
    Status RemoveObject(const std::string &bucket_name, const std::string &object_name) final;
    Status CopyObject(const std::string &src_bucket_nam...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `src_object_name`

```
    Status CopyObject(const std::string &src_bucket_name,
                      const std::string &src_object_name,
                      const std::s...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `std`

```
public:
    S3ClientMinio(const std::string &url = "http://localhost:9000",
                  bool https = false,
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `string`

```
public:
    S3ClientMinio(const std::string &url = "http://localhost:9000",
                  bool https = false,
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `string_view`

```
    Status MakeBucket(const std::string &bucket_name) final;
    Status ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## T

### `third_party`

```

import third_party;
import global_resource_usage;
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## U

### `UnInit`

```
    Status Init() final;
    Status UnInit() final;

```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `UploadObject`

```
    Status DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) final;
    Status UploadObject...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `unique_ptr`

```
    minio::creds::StaticProvider provider;
    std::unique_ptr<minio::s3::Client> client_{};
};
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)

### `url`

```
public:
    S3ClientMinio(const std::string &url = "http://localhost:9000",
                  bool https = false,
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


## V

### `vector`

```
    Status MakeBucket(const std::string &bucket_name) final;
    Status ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector...
```

[↑ Back to docs](s3_client_minio_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
