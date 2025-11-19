# Keywords Index: third_party.cppm

**Source:** `src/common/third_party.cppm`
**Total Keywords:** 418

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Address`

```
export using WebEnvironment = oatpp::base::Environment;
export using WebAddress = oatpp::network::Address;
export using HTTPStatus = oatpp::web::proto...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Alloc`

```
export template <class T>
using PHAlloc = phmap::priv::Allocator<T>;
export template <class K,
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Allocator`

```
export template <class T>
using PHAlloc = phmap::priv::Allocator<T>;
export template <class K,
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](third_party_cppm_docs.md)

### `App`

```

#include <thrift/TApplicationException.h>
#include <thrift/TBase.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ArgumentMismatch`

```
export using CLI::OptionNotFound;
export using CLI::ArgumentMismatch;
export using CLI::CheckedTransformer;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Array`

```

export using ChunkedArray = arrow::ChunkedArray;
export using ArrayBuilder = arrow::ArrayBuilder;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ArrayBuilder`

```
export using ChunkedArray = arrow::ChunkedArray;
export using ArrayBuilder = arrow::ArrayBuilder;
export using Array = arrow::Array;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ArrowReaderProperties`

```
export using ParquetReaderProperties = parquet::ReaderProperties;
export using ParquetArrowReaderProperties = parquet::ArrowReaderProperties;
export u...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ArrowResult`

```
export template <class T>
using ArrowResult = arrow::Result<T>;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `ArrowWriterProperties`

```
export using ParquetFileReaderBuilder = parquet::arrow::FileReaderBuilder;
export using ArrowWriterProperties = parquet::ArrowWriterProperties;
export...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `AssociativeMergeOperator`

```
using Slice = ::ROCKSDB_NAMESPACE::Slice;
using AssociativeMergeOperator = ::ROCKSDB_NAMESPACE::AssociativeMergeOperator;
using MergeOperator = ::ROCK...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](third_party_cppm_docs.md)

### `alias`

```
                 class Eq = HashDefaultEQ<K>,
                 class Alloc = PHAlloc<PHPair<const K, V>>> // alias for std::allocator
using FlatHashMa...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `allocator`

```
                 class Eq = HashDefaultEQ<K>,
                 class Alloc = PHAlloc<PHPair<const K, V>>> // alias for std::allocator
using FlatHashMa...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](third_party_cppm_docs.md)

### `api`

```
#include "miniocpp/client.h"
#include <arrow/api.h>
#include <arrow/io/file.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](third_party_cppm_docs.md)

### `array`

```
export using ondemand::object;
export using ondemand::array;
export using ondemand::field;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `arrow`

```
#include "miniocpp/client.h"
#include <arrow/api.h>
#include <arrow/io/file.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `async`

```
#include <thrift/Thrift.h>
#include <thrift/async/TConcurrentClientSyncInfo.h>
#include <thrift/concurrency/ThreadFactory.h>
```

[↑ Back to docs](third_party_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `BackupEngine`

```
using Iterator = ::ROCKSDB_NAMESPACE::Iterator;
using BackupEngine = ::ROCKSDB_NAMESPACE::BackupEngine;
using BackupInfo = ::ROCKSDB_NAMESPACE::Backup...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `BackupEngineOptions`

```
using BackupEngineReadOnly = ::ROCKSDB_NAMESPACE::BackupEngineReadOnly;
using BackupEngineOptions = ::ROCKSDB_NAMESPACE::BackupEngineOptions;
using En...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `BackupEngineReadOnly`

```
using BackupInfo = ::ROCKSDB_NAMESPACE::BackupInfo;
using BackupEngineReadOnly = ::ROCKSDB_NAMESPACE::BackupEngineReadOnly;
using BackupEngineOptions ...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `BackupInfo`

```
using BackupEngine = ::ROCKSDB_NAMESPACE::BackupEngine;
using BackupInfo = ::ROCKSDB_NAMESPACE::BackupInfo;
using BackupEngineReadOnly = ::ROCKSDB_NAM...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `BaseUrl`

```
namespace s3 {
export using minio::s3::BaseUrl;
export using minio::s3::Client;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `BinaryArray`

```
export using FixedSizeListArray = arrow::FixedSizeListArray;
export using BinaryArray = arrow::BinaryArray;
export using StructArray = arrow::StructAr...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `BooleanArray`

```
export using Array = arrow::Array;
export using BooleanArray = arrow::BooleanArray;
export using UInt8Array = arrow::UInt8Array;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `BooleanBuilder`

```

export using BooleanBuilder = arrow::BooleanBuilder;
export using UInt8Builder = arrow::UInt8Builder;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `BucketExistsArgs`

```
export using minio::s3::PutObjectResponse;
export using minio::s3::BucketExistsArgs;
export using minio::s3::BucketExistsResponse;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `BucketExistsResponse`

```
export using minio::s3::BucketExistsArgs;
export using minio::s3::BucketExistsResponse;
export using minio::s3::MakeBucketArgs;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `backup_engine`

```
#include <rocksdb/slice.h>
#include <rocksdb/utilities/backup_engine.h>
#include <rocksdb/utilities/transaction.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `base`

```
export using WebServer = oatpp::network::Server;
export using WebEnvironment = oatpp::base::Environment;
export using WebAddress = oatpp::network::Add...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `boolean`

```
export using ::arrow::schema;
export using ::arrow::boolean;
export using ::arrow::uint8;
```

[↑ Back to docs](third_party_cppm_docs.md)


## C

### `CBLAS_TRANSPOSE`

```
// mlas
// export using CBLAS_TRANSPOSE

```

[↑ Back to docs](third_party_cppm_docs.md)

### `CLI`

```

#include <CLI/CLI.hpp>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `CheckedTransformer`

```
export using CLI::ArgumentMismatch;
export using CLI::CheckedTransformer;
export using CLI::ignore_case;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ChunkedArray`

```

export using ChunkedArray = arrow::ChunkedArray;
export using ArrayBuilder = arrow::ArrayBuilder;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Client`

```
#include <thrift/Thrift.h>
#include <thrift/async/TConcurrentClientSyncInfo.h>
#include <thrift/concurrency/ThreadFactory.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `CompactionJobInfo`

```
export using ::rocksdb::FlushJobInfo;
export using ::rocksdb::CompactionJobInfo;
}
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ConfigError`

```
export using CLI::ExtrasError;
export using CLI::ConfigError;
export using CLI::InvalidError;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ConnectionProvider`

```
#include <oatpp/network/Server.hpp>
#include <oatpp/network/tcp/server/ConnectionProvider.hpp>
#include <oatpp/web/server/HttpConnectionHandler.hpp>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ConversionError`

```
export using CLI::FileError;
export using CLI::ConversionError;
export using CLI::ValidationError;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `CopyObjectArgs`

```
export using minio::s3::RemoveObjectResponse;
export using minio::s3::CopyObjectArgs;
export using minio::s3::CopySource;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `CopyObjectResponse`

```
export using minio::s3::CopySource;
export using minio::s3::CopyObjectResponse;
export using minio::s3::DownloadObjectArgs;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `CopySource`

```
export using minio::s3::CopyObjectArgs;
export using minio::s3::CopySource;
export using minio::s3::CopyObjectResponse;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Critical`

```
    kError,
    kCritical,
    kOff,
```

[↑ Back to docs](third_party_cppm_docs.md)

### `case`

```
export using CLI::CheckedTransformer;
export using CLI::ignore_case;
} // namespace CLI
```

[↑ Back to docs](third_party_cppm_docs.md)

### `cerrno`

```

#include <cerrno>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `clang`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-W#pragma-messages"
```

[↑ Back to docs](third_party_cppm_docs.md)

### `class`

```
export using Table = arrow::Table;
export template <class T>
using ArrowResult = arrow::Result<T>;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `client`

```
#include "Python.h"
#include "miniocpp/client.h"
#include <arrow/api.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `compat`

```
// wait for clang fix
import std.compat;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `concurrency`

```
#include <thrift/async/TConcurrentClientSyncInfo.h>
#include <thrift/concurrency/ThreadFactory.h>
#include <thrift/concurrency/ThreadManager.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `const`

```
export template <typename K, typename V>
using PHPair = phmap::priv::Pair<const K, V>;
export template <class T>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](third_party_cppm_docs.md)

### `creds`

```

namespace creds {
export using minio::creds::StaticProvider;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `critical`

```
        case LogLevel::kCritical:
            return spdlog::details::registry::instance().set_level(spdlog::level::level_enum::critical);
        cas...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ctpl`

```

#include <ctpl_stl.h>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `ctpl_stl`

```

#include <ctpl_stl.h>

```

[↑ Back to docs](third_party_cppm_docs.md)


## D

### `DataType`

```

export using DataType = arrow::DataType;
export using Field = arrow::Field;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Date32Array`

```
export using Decimal128Array = arrow::Decimal128Array;
export using Date32Array = arrow::Date32Array;
export using Time32Array = arrow::Time32Array;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Date32Builder`

```
export using Decimal128Builder = arrow::Decimal128Builder;
export using Date32Builder = arrow::Date32Builder;
export using Time32Builder = arrow::Time...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Debug`

```
    kTrace,
    kDebug,
    kInfo,
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Decimal128Array`

```
export using DoubleArray = arrow::DoubleArray;
export using Decimal128Array = arrow::Decimal128Array;
export using Date32Array = arrow::Date32Array;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Decimal128Builder`

```
export using DoubleBuilder = arrow::DoubleBuilder;
export using Decimal128Builder = arrow::Decimal128Builder;
export using Date32Builder = arrow::Date...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `DefaultMemoryPool`

```
export using MemoryPool = arrow::MemoryPool;
export MemoryPool *DefaultMemoryPool() { return arrow::default_memory_pool(); }

```

[↑ Back to docs](third_party_cppm_docs.md)

### `DestroyDB`

```
namespace rocksdb {
export using ::rocksdb::DestroyDB;
export using ::rocksdb::EventListener;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `DoubleArray`

```
export using FloatArray = arrow::FloatArray;
export using DoubleArray = arrow::DoubleArray;
export using Decimal128Array = arrow::Decimal128Array;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `DoubleBuilder`

```
export using FloatBuilder = arrow::FloatBuilder;
export using DoubleBuilder = arrow::DoubleBuilder;
export using Decimal128Builder = arrow::Decimal128...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `DownloadObjectArgs`

```
export using minio::s3::CopyObjectResponse;
export using minio::s3::DownloadObjectArgs;
export using minio::s3::DownloadObjectResponse;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `DownloadObjectResponse`

```
export using minio::s3::DownloadObjectArgs;
export using minio::s3::DownloadObjectResponse;
export using minio::s3::UploadObjectArgs;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `DurationArray`

```
export using TimestampArray = arrow::TimestampArray;
export using DurationArray = arrow::DurationArray;
export using StringArray = arrow::StringArray;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `DurationBuilder`

```
export using TimestampBuilder = arrow::TimestampBuilder;
export using DurationBuilder = arrow::DurationBuilder;
export using StringBuilder = arrow::St...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `date32`

```
export using ::arrow::float64;
export using ::arrow::date32;
export using ::arrow::time32;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `debug`

```
        case LogLevel::kDebug:
            return spdlog::details::registry::instance().set_level(spdlog::level::level_enum::debug);
        case LogL...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `default_memory_pool`

```
export using MemoryPool = arrow::MemoryPool;
export MemoryPool *DefaultMemoryPool() { return arrow::default_memory_pool(); }

```

[↑ Back to docs](third_party_cppm_docs.md)

### `default_writer_properties`

```
namespace parquet {
export using ::parquet::default_writer_properties;
namespace arrow {
```

[↑ Back to docs](third_party_cppm_docs.md)

### `define`

```

#define _GLIBCXX_FILESYSTEM 1
#define _GLIBCXX_CODECVT 1
```

[↑ Back to docs](third_party_cppm_docs.md)

### `deserialize_tag`

```
export using ::simdjson::simdjson_result;
export using ::simdjson::deserialize_tag;
export using ::simdjson::error_code;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `detail`

```

#include "spdlog/details/registry.h"
#include "spdlog/fmt/fmt.h"
```

[↑ Back to docs](third_party_cppm_docs.md)

### `details`

```

#include "spdlog/details/registry.h"
#include "spdlog/fmt/fmt.h"
```

[↑ Back to docs](third_party_cppm_docs.md)

### `diagnostic`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-W#pragma-messages"
```

[↑ Back to docs](third_party_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `document`

```
export using ondemand::parser;
export using ondemand::document;
export using ondemand::object;
```

[↑ Back to docs](third_party_cppm_docs.md)


## E

### `Env`

```
export using WebServer = oatpp::network::Server;
export using WebEnvironment = oatpp::base::Environment;
export using WebAddress = oatpp::network::Add...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Environment`

```
export using WebServer = oatpp::network::Server;
export using WebEnvironment = oatpp::base::Environment;
export using WebAddress = oatpp::network::Add...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Epsilon`

```

export template <typename K, size_t Epsilon = 64, size_t EpsilonRecursive = 4, typename Floating = float>
using PGMIndex = pgm::PGMIndex<K, Epsilon, ...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `EpsilonRecursive`

```

export template <typename K, size_t Epsilon = 64, size_t EpsilonRecursive = 4, typename Floating = float>
using PGMIndex = pgm::PGMIndex<K, Epsilon, ...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Eq`

```
                 class Hash = HashDefaultHash<K>,
                 class Eq = HashDefaultEQ<K>,
                 class Alloc = PHAlloc<PHPair<const K,...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Error`

```
export using CLI::App;
export using CLI::ParseError;
export using CLI::FileError;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `EventListener`

```
export using ::rocksdb::DestroyDB;
export using ::rocksdb::EventListener;
export using ::rocksdb::DB;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ExcludesError`

```
export using CLI::RequiresError;
export using CLI::ExcludesError;
export using CLI::ExtrasError;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ExtrasError`

```
export using CLI::ExcludesError;
export using CLI::ExtrasError;
export using CLI::ConfigError;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `enable_if_t`

```
namespace detail {
export using ::nlohmann::detail::enable_if_t;
export using ::nlohmann::detail::is_basic_json;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `enum`

```

#include <magic_enum/magic_enum.hpp>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `env`

```
#include <rocksdb/db.h>
#include <rocksdb/env.h>
#include <rocksdb/io_status.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `err`

```

#include <cerrno>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `error_code`

```
export using ::simdjson::deserialize_tag;
export using ::simdjson::error_code;
export using ::simdjson::simdjson_error;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `export`

```

export module third_party;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](third_party_cppm_docs.md)


## F

### `Field`

```
export using DataType = arrow::DataType;
export using Field = arrow::Field;
export using FieldVector = arrow::FieldVector;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `FieldVector`

```
export using Field = arrow::Field;
export using FieldVector = arrow::FieldVector;
export using Schema = arrow::Schema;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `FileError`

```
export using CLI::ParseError;
export using CLI::FileError;
export using CLI::ConversionError;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `FileOutputStream`

```
namespace io {
export using ::arrow::io::FileOutputStream;
}
```

[↑ Back to docs](third_party_cppm_docs.md)

### `FileReader`

```
export using Schema = arrow::Schema;
export using ParquetFileReader = parquet::arrow::FileReader;
export using ParquetFileWriter = parquet::arrow::Fil...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `FileReaderBuilder`

```
export using ParquetFileWriter = parquet::arrow::FileWriter;
export using ParquetFileReaderBuilder = parquet::arrow::FileReaderBuilder;
export using A...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `FileWriter`

```
export using ParquetFileReader = parquet::arrow::FileReader;
export using ParquetFileWriter = parquet::arrow::FileWriter;
export using ParquetFileRead...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `FixedSizeListArray`

```
export using ListArray = arrow::ListArray;
export using FixedSizeListArray = arrow::FixedSizeListArray;
export using BinaryArray = arrow::BinaryArray;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `FixedSizeListBuilder`

```
export using ListBuilder = arrow::ListBuilder;
export using FixedSizeListBuilder = arrow::FixedSizeListBuilder;
export using StructBuilder = arrow::St...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `FlatHashMap`

```
                 class Alloc = PHAlloc<PHPair<const K, V>>> // alias for std::allocator
using FlatHashMap = phmap::flat_hash_map<K, V, Hash, Eq, Alloc...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `FlatHashSet`

```
                 class Alloc = PHAlloc<T>> // alias for std::allocator
using FlatHashSet = phmap::flat_hash_set<T, Hash, Eq, Alloc>;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `FloatArray`

```
export using Int64Array = arrow::Int64Array;
export using HalfFloatArray = arrow::HalfFloatArray;
export using FloatArray = arrow::FloatArray;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `FloatBuilder`

```
export using Int64Builder = arrow::Int64Builder;
export using HalfFloatBuilder = arrow::HalfFloatBuilder;
export using FloatBuilder = arrow::FloatBuil...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Floating`

```

export template <typename K, size_t Epsilon = 64, size_t EpsilonRecursive = 4, typename Floating = float>
using PGMIndex = pgm::PGMIndex<K, Epsilon, ...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `FlushJobInfo`

```
export using ::rocksdb::DB;
export using ::rocksdb::FlushJobInfo;
export using ::rocksdb::CompactionJobInfo;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `FlushOptions`

```
using WriteOptions = ::ROCKSDB_NAMESPACE::WriteOptions;
using FlushOptions = ::ROCKSDB_NAMESPACE::FlushOptions;
using Iterator = ::ROCKSDB_NAMESPACE::...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `field`

```
export using ondemand::array;
export using ondemand::field;
export using ondemand::value;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `fix`

```

// wait for clang fix
import std.compat;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `fixed_size_list`

```
export using ::arrow::list;
export using ::arrow::fixed_size_list;
export using ::arrow::struct_;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `flat_hash_map`

```
                 class Alloc = PHAlloc<PHPair<const K, V>>> // alias for std::allocator
using FlatHashMap = phmap::flat_hash_map<K, V, Hash, Eq, Alloc...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `flat_hash_set`

```
                 class Alloc = PHAlloc<T>> // alias for std::allocator
using FlatHashSet = phmap::flat_hash_set<T, Hash, Eq, Alloc>;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `float`

```
export using ::arrow::int64;
export using ::arrow::float16;
export using ::arrow::float32;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `float16`

```
export using ::arrow::int64;
export using ::arrow::float16;
export using ::arrow::float32;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `float32`

```
export using ::arrow::float16;
export using ::arrow::float32;
export using ::arrow::float64;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `float64`

```
export using ::arrow::float32;
export using ::arrow::float64;
export using ::arrow::date32;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `flush_every`

```
export using spdlog::sink_ptr;
export using spdlog::flush_every;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `fmt`

```
#include "spdlog/details/registry.h"
#include "spdlog/fmt/fmt.h"
#include "spdlog/fmt/ranges.h"
```

[↑ Back to docs](third_party_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `format`

```

export using fmt::format;
export using fmt::print;
```

[↑ Back to docs](third_party_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](third_party_cppm_docs.md)


## H

### `HTTPStatus`

```
export using WebAddress = oatpp::network::Address;
export using HTTPStatus = oatpp::web::protocol::http::Status;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `HalfFloatArray`

```
export using Int64Array = arrow::Int64Array;
export using HalfFloatArray = arrow::HalfFloatArray;
export using FloatArray = arrow::FloatArray;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `HalfFloatBuilder`

```
export using Int64Builder = arrow::Int64Builder;
export using HalfFloatBuilder = arrow::HalfFloatBuilder;
export using FloatBuilder = arrow::FloatBuil...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Hash`

```
export template <class T>
using HashDefaultHash = phmap::priv::hash_default_hash<T>;
export template <class T>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `HashDefaultEQ`

```
export template <class T>
using HashDefaultEQ = phmap::priv::hash_default_eq<T>;
export template <typename K, typename V>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `HashDefaultHash`

```
export template <class T>
using HashDefaultHash = phmap::priv::hash_default_hash<T>;
export template <class T>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `HorribleError`

```
export using CLI::InvalidError;
export using CLI::HorribleError;
export using CLI::OptionNotFound;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Http`

```
#include <oatpp/network/tcp/server/ConnectionProvider.hpp>
#include <oatpp/web/server/HttpConnectionHandler.hpp>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `HttpConnectionHandler`

```
#include <oatpp/network/tcp/server/ConnectionProvider.hpp>
#include <oatpp/web/server/HttpConnectionHandler.hpp>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `HttpConnectionProvider`

```
export using HttpConnectionHandler = oatpp::web::server::HttpConnectionHandler;
export using HttpConnectionProvider = oatpp::network::tcp::server::Con...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `HttpRequestHandler`

```
// Http
export using HttpRequestHandler = oatpp::web::server::HttpRequestHandler;
export using HttpRouter = oatpp::web::server::HttpRouter;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `HttpRouter`

```
export using HttpRequestHandler = oatpp::web::server::HttpRequestHandler;
export using HttpRouter = oatpp::web::server::HttpRouter;
export using HttpC...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `hash_default_eq`

```
export template <class T>
using HashDefaultEQ = phmap::priv::hash_default_eq<T>;
export template <typename K, typename V>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `hash_default_hash`

```
export template <class T>
using HashDefaultHash = phmap::priv::hash_default_hash<T>;
export template <class T>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `hpp`

```

#include <CLI/CLI.hpp>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `http`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](third_party_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](third_party_cppm_docs.md)


## I

### `IOStatus`

```
using Env = ::ROCKSDB_NAMESPACE::Env;
using IOStatus = ::ROCKSDB_NAMESPACE::IOStatus;
using Slice = ::ROCKSDB_NAMESPACE::Slice;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](third_party_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Info`

```
#include <thrift/Thrift.h>
#include <thrift/async/TConcurrentClientSyncInfo.h>
#include <thrift/concurrency/ThreadFactory.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Int16Array`

```
export using Int8Array = arrow::Int8Array;
export using Int16Array = arrow::Int16Array;
export using Int32Array = arrow::Int32Array;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Int16Builder`

```
export using Int8Builder = arrow::Int8Builder;
export using Int16Builder = arrow::Int16Builder;
export using Int32Builder = arrow::Int32Builder;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Int32Array`

```
export using Int16Array = arrow::Int16Array;
export using Int32Array = arrow::Int32Array;
export using Int64Array = arrow::Int64Array;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Int32Builder`

```
export using Int16Builder = arrow::Int16Builder;
export using Int32Builder = arrow::Int32Builder;
export using Int64Builder = arrow::Int64Builder;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Int64Array`

```
export using Int32Array = arrow::Int32Array;
export using Int64Array = arrow::Int64Array;
export using HalfFloatArray = arrow::HalfFloatArray;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Int64Builder`

```
export using Int32Builder = arrow::Int32Builder;
export using Int64Builder = arrow::Int64Builder;
export using HalfFloatBuilder = arrow::HalfFloatBuil...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Int8Array`

```
export using BooleanArray = arrow::BooleanArray;
export using UInt8Array = arrow::UInt8Array;
export using Int8Array = arrow::Int8Array;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Int8Builder`

```
export using BooleanBuilder = arrow::BooleanBuilder;
export using UInt8Builder = arrow::UInt8Builder;
export using Int8Builder = arrow::Int8Builder;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `InvalidError`

```
export using CLI::ConfigError;
export using CLI::InvalidError;
export using CLI::HorribleError;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Iterator`

```
using FlushOptions = ::ROCKSDB_NAMESPACE::FlushOptions;
using Iterator = ::ROCKSDB_NAMESPACE::Iterator;
using BackupEngine = ::ROCKSDB_NAMESPACE::Back...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ignore_case`

```
export using CLI::CheckedTransformer;
export using CLI::ignore_case;
} // namespace CLI
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ignored`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-W#pragma-messages"
#pragma clang diagnostic ignored "-Wall"
```

[↑ Back to docs](third_party_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `import`

```
// wait for clang fix
import std.compat;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `inc`

```

#include <cerrno>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `include`

```

#include <cerrno>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `indexlib`

```

export using NewPForDeltaCompressor = indexlib::NewPForDeltaCompressor;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](third_party_cppm_docs.md)

### `info`

```
        case LogLevel::kInfo:
            return spdlog::details::registry::instance().set_level(spdlog::level::level_enum::info);
        case LogLev...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `instance`

```
        case LogLevel::kTrace:
            return spdlog::details::registry::instance().set_level(spdlog::level::level_enum::trace);
        case LogL...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `int16`

```
export using ::arrow::int8;
export using ::arrow::int16;
export using ::arrow::int32;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `int32`

```
export using ::arrow::int16;
export using ::arrow::int32;
export using ::arrow::int64;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `int64`

```
export using ::arrow::int32;
export using ::arrow::int64;
export using ::arrow::float16;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `int8`

```
export using ::arrow::boolean;
export using ::arrow::uint8;
export using ::arrow::int8;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `io`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](third_party_cppm_docs.md)

### `io_status`

```
#include <rocksdb/env.h>
#include <rocksdb/io_status.h>
#include <rocksdb/merge_operator.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `is_basic_json`

```
export using ::nlohmann::detail::enable_if_t;
export using ::nlohmann::detail::is_basic_json;
export using ::nlohmann::detail::value_t;
```

[↑ Back to docs](third_party_cppm_docs.md)


## J

### `join`

```
export using fmt::print;
export using fmt::join;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `json`

```

#include <nlohmann/json.hpp>
#include <simdjson.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `json_type`

```
export using ondemand::number;
export using ondemand::json_type;
export using ondemand::number_type;
```

[↑ Back to docs](third_party_cppm_docs.md)


## K

### `K`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](third_party_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](third_party_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ListArray`

```
export using StringArray = arrow::StringArray;
export using ListArray = arrow::ListArray;
export using FixedSizeListArray = arrow::FixedSizeListArray;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ListBuilder`

```
export using StringBuilder = arrow::StringBuilder;
export using ListBuilder = arrow::ListBuilder;
export using FixedSizeListBuilder = arrow::FixedSize...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ListObjectsArgs`

```
export using minio::s3::MakeBucketResponse;
export using minio::s3::ListObjectsArgs;
} // namespace s3
```

[↑ Back to docs](third_party_cppm_docs.md)

### `LogLevel`

```
// spdlog
export enum class LogLevel {
    kTrace,
```

[↑ Back to docs](third_party_cppm_docs.md)

### `LogLevel2Str`

```

export std::string LogLevel2Str(LogLevel log_level) {
    switch (log_level) {
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Logger`

```
// using MergeOperators = ::ROCKSDB_NAMESPACE::MergeOperators;
using Logger = ::ROCKSDB_NAMESPACE::Logger;
} // namespace rocksdb
```

[↑ Back to docs](third_party_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](third_party_cppm_docs.md)

### `level`

```

namespace level {
export using spdlog::level::level_enum;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `level_enum`

```
namespace level {
export using spdlog::level::level_enum;
}
```

[↑ Back to docs](third_party_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](third_party_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](third_party_cppm_docs.md)

### `list`

```
export using ::arrow::TimeUnit;
export using ::arrow::list;
export using ::arrow::fixed_size_list;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `log_level`

```

export std::string LogLevel2Str(LogLevel log_level) {
    switch (log_level) {
```

[↑ Back to docs](third_party_cppm_docs.md)

### `logger`

```
export using spdlog::shutdown;
export using spdlog::logger;
export using spdlog::sink_ptr;
```

[↑ Back to docs](third_party_cppm_docs.md)


## M

### `MakeBucketArgs`

```
export using minio::s3::BucketExistsResponse;
export using minio::s3::MakeBucketArgs;
export using minio::s3::MakeBucketResponse;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `MakeBucketResponse`

```
export using minio::s3::MakeBucketArgs;
export using minio::s3::MakeBucketResponse;
export using minio::s3::ListObjectsArgs;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `MemoryPool`

```
export using RecordBatch = arrow::RecordBatch;
export using MemoryPool = arrow::MemoryPool;
export MemoryPool *DefaultMemoryPool() { return arrow::def...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `MergeOperator`

```
using Slice = ::ROCKSDB_NAMESPACE::Slice;
using AssociativeMergeOperator = ::ROCKSDB_NAMESPACE::AssociativeMergeOperator;
using MergeOperator = ::ROCK...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `MergeOperators`

```
using MergeOperator = ::ROCKSDB_NAMESPACE::MergeOperator;
// using MergeOperators = ::ROCKSDB_NAMESPACE::MergeOperators;
using Logger = ::ROCKSDB_NAME...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `magic_enum`

```

#include <magic_enum/magic_enum.hpp>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `merge_operator`

```
#include <rocksdb/io_status.h>
#include <rocksdb/merge_operator.h>
#include <rocksdb/options.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `messages`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-W#pragma-messages"
#pragma clang diagnostic ignored "-Wall"
```

[↑ Back to docs](third_party_cppm_docs.md)

### `minio`

```
#include "Python.h"
#include "miniocpp/client.h"
#include <arrow/api.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `miniocpp`

```
#include "Python.h"
#include "miniocpp/client.h"
#include <arrow/api.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `mlas`

```

// #include "inc/mlas.h"

```

[↑ Back to docs](third_party_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](third_party_cppm_docs.md)


## N

### `NewPForDeltaCompressor`

```

export using NewPForDeltaCompressor = indexlib::NewPForDeltaCompressor;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `namespace`

```

namespace minio {
namespace s3 {
```

[↑ Back to docs](third_party_cppm_docs.md)

### `network`

```

#include <oatpp/network/Server.hpp>
#include <oatpp/network/tcp/server/ConnectionProvider.hpp>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `new_pfordelta_compressor`

```

#include "new_pfordelta_compressor.h"

```

[↑ Back to docs](third_party_cppm_docs.md)

### `nlohmann`

```

#include <nlohmann/json.hpp>
#include <simdjson.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `number`

```
export using ondemand::value;
export using ondemand::number;
export using ondemand::json_type;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `number_type`

```
export using ondemand::json_type;
export using ondemand::number_type;
} // namespace simdjson
```

[↑ Back to docs](third_party_cppm_docs.md)


## O

### `Off`

```
    kCritical,
    kOff,
};
```

[↑ Back to docs](third_party_cppm_docs.md)

### `OptionNotFound`

```
export using CLI::HorribleError;
export using CLI::OptionNotFound;
export using CLI::ArgumentMismatch;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Options`

```
export namespace rocksdb {
using Options = ::ROCKSDB_NAMESPACE::Options;
using ReadOptions = ::ROCKSDB_NAMESPACE::ReadOptions;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `oatpp`

```

#include <oatpp/network/Server.hpp>
#include <oatpp/network/tcp/server/ConnectionProvider.hpp>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `object`

```
export using ondemand::document;
export using ondemand::object;
export using ondemand::array;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](third_party_cppm_docs.md)

### `off`

```
        case LogLevel::kOff:
            return spdlog::details::registry::instance().set_level(spdlog::level::level_enum::off);
    }
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ondemand`

```
export using ::simdjson::simdjson_error;
export using ondemand::parser;
export using ondemand::document;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `options`

```
#include <rocksdb/merge_operator.h>
#include <rocksdb/options.h>
#include <rocksdb/slice.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](third_party_cppm_docs.md)


## P

### `PGMIndex`

```
export template <typename K, size_t Epsilon = 64, size_t EpsilonRecursive = 4, typename Floating = float>
using PGMIndex = pgm::PGMIndex<K, Epsilon, E...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `PHAlloc`

```
export template <class T>
using PHAlloc = phmap::priv::Allocator<T>;
export template <class K,
```

[↑ Back to docs](third_party_cppm_docs.md)

### `PHPair`

```
export template <typename K, typename V>
using PHPair = phmap::priv::Pair<const K, V>;
export template <class T>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Pair`

```
export template <typename K, typename V>
using PHPair = phmap::priv::Pair<const K, V>;
export template <class T>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ParquetArrowReaderProperties`

```
export using ParquetReaderProperties = parquet::ReaderProperties;
export using ParquetArrowReaderProperties = parquet::ArrowReaderProperties;
export u...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ParquetFileReader`

```
export using Schema = arrow::Schema;
export using ParquetFileReader = parquet::arrow::FileReader;
export using ParquetFileWriter = parquet::arrow::Fil...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ParquetFileReaderBuilder`

```
export using ParquetFileWriter = parquet::arrow::FileWriter;
export using ParquetFileReaderBuilder = parquet::arrow::FileReaderBuilder;
export using A...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ParquetFileWriter`

```
export using ParquetFileReader = parquet::arrow::FileReader;
export using ParquetFileWriter = parquet::arrow::FileWriter;
export using ParquetFileRead...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ParquetReaderProperties`

```
export using ArrowWriterProperties = parquet::ArrowWriterProperties;
export using ParquetReaderProperties = parquet::ReaderProperties;
export using Pa...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ParseError`

```
export using CLI::App;
export using CLI::ParseError;
export using CLI::FileError;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `PutObjectArgs`

```
export using minio::s3::UploadObjectResponse;
export using minio::s3::PutObjectArgs;
export using minio::s3::PutObjectResponse;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `PutObjectResponse`

```
export using minio::s3::PutObjectArgs;
export using minio::s3::PutObjectResponse;
export using minio::s3::BucketExistsArgs;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `PyObject`

```
// Python
export using PyObject = PyObject;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `Python`

```

#include "Python.h"
#include "miniocpp/client.h"
```

[↑ Back to docs](third_party_cppm_docs.md)

### `padded_string`

```
namespace simdjson {
export using ::simdjson::padded_string;
export using ::simdjson::simdjson_result;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `parallel_hashmap`

```
#include "pgm/pgm_index.hpp"
#include <parallel_hashmap/phmap.h>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `parquet`

```
#include <arrow/io/file.h>
#include <parquet/arrow/writer.h>
#include <parquet/properties.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `parse_file`

```
export using toml::table;
export using toml::parse_file;
} // namespace toml
```

[↑ Back to docs](third_party_cppm_docs.md)

### `parser`

```
namespace toml {
// Toml parser
export using toml::table;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `pgm`

```

#include "pgm/pgm_index.hpp"
#include <parallel_hashmap/phmap.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `pgm_index`

```

#include "pgm/pgm_index.hpp"
#include <parallel_hashmap/phmap.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `phmap`

```
#include "pgm/pgm_index.hpp"
#include <parallel_hashmap/phmap.h>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `pop`

```

#pragma clang diagnostic pop

```

[↑ Back to docs](third_party_cppm_docs.md)

### `pragma`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-W#pragma-messages"
```

[↑ Back to docs](third_party_cppm_docs.md)

### `print`

```
export using fmt::format;
export using fmt::print;
export using fmt::join;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `priv`

```
export template <class T>
using HashDefaultHash = phmap::priv::hash_default_hash<T>;
export template <class T>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `properties`

```
#include <parquet/arrow/writer.h>
#include <parquet/properties.h>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `protocol`

```
#include <thrift/concurrency/ThreadManager.h>
#include <thrift/protocol/TBinaryProtocol.h>
#include <thrift/protocol/TProtocol.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `push`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-W#pragma-messages"
```

[↑ Back to docs](third_party_cppm_docs.md)


## R

### `RE2`

```
namespace re2 {
export using ::re2::RE2;
};
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ROCKSDB_NAMESPACE`

```
export namespace rocksdb {
using Options = ::ROCKSDB_NAMESPACE::Options;
using ReadOptions = ::ROCKSDB_NAMESPACE::ReadOptions;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `RandomAccessFile`

```
export using ReadableFile = arrow::io::ReadableFile;
export using RandomAccessFile = arrow::io::RandomAccessFile;
export using Table = arrow::Table;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ReadOptions`

```
using Options = ::ROCKSDB_NAMESPACE::Options;
using ReadOptions = ::ROCKSDB_NAMESPACE::ReadOptions;
using Snapshot = ::ROCKSDB_NAMESPACE::Snapshot;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ReadableFile`

```
export using Status = arrow::Status;
export using ReadableFile = arrow::io::ReadableFile;
export using RandomAccessFile = arrow::io::RandomAccessFile;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ReaderProperties`

```
export using ArrowWriterProperties = parquet::ArrowWriterProperties;
export using ParquetReaderProperties = parquet::ReaderProperties;
export using Pa...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `RecordBatch`

```

export using RecordBatchReader = arrow::RecordBatchReader;
export using RecordBatch = arrow::RecordBatch;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `RecordBatchReader`

```

export using RecordBatchReader = arrow::RecordBatchReader;
export using RecordBatch = arrow::RecordBatch;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `RemoveObjectArgs`

```
export using minio::s3::Client;
export using minio::s3::RemoveObjectArgs;
export using minio::s3::RemoveObjectResponse;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `RemoveObjectResponse`

```
export using minio::s3::RemoveObjectArgs;
export using minio::s3::RemoveObjectResponse;
export using minio::s3::CopyObjectArgs;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `RequiredError`

```
export using CLI::ValidationError;
export using CLI::RequiredError;
export using CLI::RequiresError;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `RequiresError`

```
export using CLI::RequiredError;
export using CLI::RequiresError;
export using CLI::ExcludesError;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Result`

```
export template <class T>
using ArrowResult = arrow::Result<T>;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `ranges`

```
#include "spdlog/fmt/fmt.h"
#include "spdlog/fmt/ranges.h"
#include "spdlog/sinks/rotating_file_sink.h"
```

[↑ Back to docs](third_party_cppm_docs.md)

### `re2`

```

#include <re2/re2.h>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `reader`

```

#include <parquet/arrow/reader.h>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `registry`

```

#include "spdlog/details/registry.h"
#include "spdlog/fmt/fmt.h"
```

[↑ Back to docs](third_party_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](third_party_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](third_party_cppm_docs.md)

### `return`

```
export using MemoryPool = arrow::MemoryPool;
export MemoryPool *DefaultMemoryPool() { return arrow::default_memory_pool(); }

```

[↑ Back to docs](third_party_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](third_party_cppm_docs.md)

### `rocksdb`

```

#include <rocksdb/db.h>
#include <rocksdb/env.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `rotating_file_sink`

```
#include "spdlog/fmt/ranges.h"
#include "spdlog/sinks/rotating_file_sink.h"
#include "spdlog/sinks/stdout_color_sinks.h"
```

[↑ Back to docs](third_party_cppm_docs.md)

### `rotating_file_sink_mt`

```
export using spdlog::sinks::stdout_color_sink_mt;
export using spdlog::sinks::rotating_file_sink_mt;
} // namespace sinks
```

[↑ Back to docs](third_party_cppm_docs.md)


## S

### `Schema`

```
export using FieldVector = arrow::FieldVector;
export using Schema = arrow::Schema;
export using ParquetFileReader = parquet::arrow::FileReader;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Server`

```

#include <oatpp/network/Server.hpp>
#include <oatpp/network/tcp/server/ConnectionProvider.hpp>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `SetLogLevel`

```

export void SetLogLevel(LogLevel log_level) {
    switch (log_level) {
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Slice`

```
using IOStatus = ::ROCKSDB_NAMESPACE::IOStatus;
using Slice = ::ROCKSDB_NAMESPACE::Slice;
using AssociativeMergeOperator = ::ROCKSDB_NAMESPACE::Associ...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Snapshot`

```
using ReadOptions = ::ROCKSDB_NAMESPACE::ReadOptions;
using Snapshot = ::ROCKSDB_NAMESPACE::Snapshot;
using Status = ::ROCKSDB_NAMESPACE::Status;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `StaticProvider`

```
namespace creds {
export using minio::creds::StaticProvider;
} // namespace creds
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Status`

```
namespace arrow {
export using Status = arrow::Status;
export using ReadableFile = arrow::io::ReadableFile;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `StringArray`

```
export using DurationArray = arrow::DurationArray;
export using StringArray = arrow::StringArray;
export using ListArray = arrow::ListArray;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `StringBuilder`

```
export using DurationBuilder = arrow::DurationBuilder;
export using StringBuilder = arrow::StringBuilder;
export using ListBuilder = arrow::ListBuilde...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `StructArray`

```
export using BinaryArray = arrow::BinaryArray;
export using StructArray = arrow::StructArray;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `StructBuilder`

```
export using FixedSizeListBuilder = arrow::FixedSizeListBuilder;
export using StructBuilder = arrow::StructBuilder;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `s3`

```
namespace minio {
namespace s3 {
export using minio::s3::BaseUrl;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `schema`

```
export using ::arrow::field;
export using ::arrow::schema;
export using ::arrow::boolean;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `server`

```
#include <oatpp/network/Server.hpp>
#include <oatpp/network/tcp/server/ConnectionProvider.hpp>
#include <oatpp/web/server/HttpConnectionHandler.hpp>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `set_level`

```
        case LogLevel::kTrace:
            return spdlog::details::registry::instance().set_level(spdlog::level::level_enum::trace);
        case LogL...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `shutdown`

```
namespace spdlog {
export using spdlog::shutdown;
export using spdlog::logger;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `simdjson`

```
#include <nlohmann/json.hpp>
#include <simdjson.h>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `simdjson_error`

```
export using ::simdjson::error_code;
export using ::simdjson::simdjson_error;
export using ondemand::parser;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `simdjson_result`

```
export using ::simdjson::padded_string;
export using ::simdjson::simdjson_result;
export using ::simdjson::deserialize_tag;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `sink_ptr`

```
export using spdlog::logger;
export using spdlog::sink_ptr;
export using spdlog::flush_every;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `sinks`

```
#include "spdlog/fmt/ranges.h"
#include "spdlog/sinks/rotating_file_sink.h"
#include "spdlog/sinks/stdout_color_sinks.h"
```

[↑ Back to docs](third_party_cppm_docs.md)

### `size_t`

```

export template <typename K, size_t Epsilon = 64, size_t EpsilonRecursive = 4, typename Floating = float>
using PGMIndex = pgm::PGMIndex<K, Epsilon, ...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `slice`

```
#include <rocksdb/options.h>
#include <rocksdb/slice.h>
#include <rocksdb/utilities/backup_engine.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](third_party_cppm_docs.md)

### `spdlog`

```

#include "spdlog/details/registry.h"
#include "spdlog/fmt/fmt.h"
```

[↑ Back to docs](third_party_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `std`

```
// wait for clang fix
import std.compat;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `stdout_color_sink_mt`

```
namespace sinks {
export using spdlog::sinks::stdout_color_sink_mt;
export using spdlog::sinks::rotating_file_sink_mt;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `stdout_color_sinks`

```
#include "spdlog/sinks/rotating_file_sink.h"
#include "spdlog/sinks/stdout_color_sinks.h"
#include "spdlog/spdlog.h"
```

[↑ Back to docs](third_party_cppm_docs.md)

### `string`

```
namespace simdjson {
export using ::simdjson::padded_string;
export using ::simdjson::simdjson_result;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `struct_`

```
export using ::arrow::fixed_size_list;
export using ::arrow::struct_;
export using ::arrow::Type;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `switch`

```
export std::string LogLevel2Str(LogLevel log_level) {
    switch (log_level) {

```

[↑ Back to docs](third_party_cppm_docs.md)


## T

### `T`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TApplicationException`

```

#include <thrift/TApplicationException.h>
#include <thrift/TBase.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TBase`

```
#include <thrift/TApplicationException.h>
#include <thrift/TBase.h>
#include <thrift/TDispatchProcessor.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TBinaryProtocol`

```
#include <thrift/concurrency/ThreadManager.h>
#include <thrift/protocol/TBinaryProtocol.h>
#include <thrift/protocol/TProtocol.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TBinaryProtocolFactory`

```
export using ::apache::thrift::protocol::TTransport;
export using ::apache::thrift::protocol::TBinaryProtocolFactory;
export using ::apache::thrift::p...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TBufferTransports`

```
#include <thrift/server/TThreadedServer.h>
#include <thrift/transport/TBufferTransports.h>
#include <thrift/transport/TServerSocket.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TBufferedTransport`

```
export using ::apache::thrift::transport::TServerSocket;
export using ::apache::thrift::transport::TBufferedTransportFactory;
export using ::apache::t...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TBufferedTransportFactory`

```
export using ::apache::thrift::transport::TServerSocket;
export using ::apache::thrift::transport::TBufferedTransportFactory;
export using ::apache::t...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TConcurrentClientSyncInfo`

```
#include <thrift/Thrift.h>
#include <thrift/async/TConcurrentClientSyncInfo.h>
#include <thrift/concurrency/ThreadFactory.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TConnectionInfo`

```
namespace thrift {
export using ::apache::thrift::TConnectionInfo;
export using ::apache::thrift::TDispatchProcessor;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TDispatchProcessor`

```
#include <thrift/TBase.h>
#include <thrift/TDispatchProcessor.h>
#include <thrift/Thrift.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TOutputRecursionTracker`

```
export using ::apache::thrift::protocol::TProtocol;
export using ::apache::thrift::protocol::TOutputRecursionTracker;
export using ::apache::thrift::p...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TProcessorContextFreer`

```
export using ::apache::thrift::TDispatchProcessor;
export using ::apache::thrift::TProcessorContextFreer;
export using ::apache::thrift::TBase;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TProtocol`

```
#include <thrift/protocol/TBinaryProtocol.h>
#include <thrift/protocol/TProtocol.h>
#include <thrift/server/TThreadPoolServer.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TServer`

```
#include <thrift/transport/TBufferTransports.h>
#include <thrift/transport/TServerSocket.h>
#include <thrift/transport/TSocket.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TServerSocket`

```
#include <thrift/transport/TBufferTransports.h>
#include <thrift/transport/TServerSocket.h>
#include <thrift/transport/TSocket.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TSocket`

```
#include <thrift/transport/TServerSocket.h>
#include <thrift/transport/TSocket.h>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `TThreadPoolServer`

```
#include <thrift/protocol/TProtocol.h>
#include <thrift/server/TThreadPoolServer.h>
#include <thrift/server/TThreadedServer.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TThreadedServer`

```
#include <thrift/server/TThreadPoolServer.h>
#include <thrift/server/TThreadedServer.h>
#include <thrift/transport/TBufferTransports.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TTransport`

```
export using ::apache::thrift::protocol::TOutputRecursionTracker;
export using ::apache::thrift::protocol::TTransport;
export using ::apache::thrift::...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TTransportException`

```
export using ::apache::thrift::transport::TBufferedTransport;
export using ::apache::thrift::transport::TTransportException;
} // namespace transport
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Table`

```
export using RandomAccessFile = arrow::io::RandomAccessFile;
export using Table = arrow::Table;
export template <class T>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ThreadFactory`

```
#include <thrift/async/TConcurrentClientSyncInfo.h>
#include <thrift/concurrency/ThreadFactory.h>
#include <thrift/concurrency/ThreadManager.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ThreadManager`

```
#include <thrift/concurrency/ThreadFactory.h>
#include <thrift/concurrency/ThreadManager.h>
#include <thrift/protocol/TBinaryProtocol.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Thrift`

```
#include <thrift/TDispatchProcessor.h>
#include <thrift/Thrift.h>
#include <thrift/async/TConcurrentClientSyncInfo.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Time32Array`

```
export using Date32Array = arrow::Date32Array;
export using Time32Array = arrow::Time32Array;
export using TimestampArray = arrow::TimestampArray;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Time32Builder`

```
export using Date32Builder = arrow::Date32Builder;
export using Time32Builder = arrow::Time32Builder;
export using TimestampBuilder = arrow::Timestamp...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TimeUnit`

```
export using ::arrow::utf8;
export using ::arrow::TimeUnit;
export using ::arrow::list;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TimestampArray`

```
export using Time32Array = arrow::Time32Array;
export using TimestampArray = arrow::TimestampArray;
export using DurationArray = arrow::DurationArray;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TimestampBuilder`

```
export using Time32Builder = arrow::Time32Builder;
export using TimestampBuilder = arrow::TimestampBuilder;
export using DurationBuilder = arrow::Dura...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Toml`

```
namespace toml {
// Toml parser
export using toml::table;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Trace`

```
export enum class LogLevel {
    kTrace,
    kDebug,
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Transaction`

```
using Status = ::ROCKSDB_NAMESPACE::Status;
using Transaction = ::ROCKSDB_NAMESPACE::Transaction;
using TransactionDB = ::ROCKSDB_NAMESPACE::Transacti...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TransactionDB`

```
using Transaction = ::ROCKSDB_NAMESPACE::Transaction;
using TransactionDB = ::ROCKSDB_NAMESPACE::TransactionDB;
using TransactionDBOptions = ::ROCKSDB...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TransactionDBOptions`

```
using TransactionDB = ::ROCKSDB_NAMESPACE::TransactionDB;
using TransactionDBOptions = ::ROCKSDB_NAMESPACE::TransactionDBOptions;
using TransactionOpt...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `TransactionOptions`

```
using TransactionDBOptions = ::ROCKSDB_NAMESPACE::TransactionDBOptions;
using TransactionOptions = ::ROCKSDB_NAMESPACE::TransactionOptions;
using Writ...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Type`

```

export using DataType = arrow::DataType;
export using Field = arrow::Field;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `table`

```
// Toml parser
export using toml::table;
export using toml::parse_file;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `tcp`

```
#include <oatpp/network/Server.hpp>
#include <oatpp/network/tcp/server/ConnectionProvider.hpp>
#include <oatpp/web/server/HttpConnectionHandler.hpp>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `template`

```
export using Table = arrow::Table;
export template <class T>
using ArrowResult = arrow::Result<T>;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](third_party_cppm_docs.md)

### `third_party`

```

export module third_party;

```

[↑ Back to docs](third_party_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `thread_pool`

```
namespace ctpl {
export using ::ctpl::thread_pool;
}
```

[↑ Back to docs](third_party_cppm_docs.md)

### `thrift`

```

#include <thrift/TApplicationException.h>
#include <thrift/TBase.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `time32`

```
export using ::arrow::date32;
export using ::arrow::time32;
export using ::arrow::timestamp;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `timestamp`

```
export using ::arrow::time32;
export using ::arrow::timestamp;
export using ::arrow::utf8;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `toml`

```

#include "toml.hpp"

```

[↑ Back to docs](third_party_cppm_docs.md)

### `trace`

```
        case LogLevel::kTrace:
            return spdlog::details::registry::instance().set_level(spdlog::level::level_enum::trace);
        case LogL...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `transaction`

```
#include <rocksdb/utilities/backup_engine.h>
#include <rocksdb/utilities/transaction.h>
#include <rocksdb/utilities/transaction_db.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `transaction_db`

```
#include <rocksdb/utilities/transaction.h>
#include <rocksdb/utilities/transaction_db.h>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `transport`

```
#include <thrift/server/TThreadedServer.h>
#include <thrift/transport/TBufferTransports.h>
#include <thrift/transport/TServerSocket.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `typename`

```
using HashDefaultEQ = phmap::priv::hash_default_eq<T>;
export template <typename K, typename V>
using PHPair = phmap::priv::Pair<const K, V>;
```

[↑ Back to docs](third_party_cppm_docs.md)


## U

### `UInt8Array`

```
export using BooleanArray = arrow::BooleanArray;
export using UInt8Array = arrow::UInt8Array;
export using Int8Array = arrow::Int8Array;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `UInt8Builder`

```
export using BooleanBuilder = arrow::BooleanBuilder;
export using UInt8Builder = arrow::UInt8Builder;
export using Int8Builder = arrow::Int8Builder;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](third_party_cppm_docs.md)

### `UploadObjectArgs`

```
export using minio::s3::DownloadObjectResponse;
export using minio::s3::UploadObjectArgs;
export using minio::s3::UploadObjectResponse;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `UploadObjectResponse`

```
export using minio::s3::UploadObjectArgs;
export using minio::s3::UploadObjectResponse;
export using minio::s3::PutObjectArgs;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `uint8`

```
export using ::arrow::boolean;
export using ::arrow::uint8;
export using ::arrow::int8;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](third_party_cppm_docs.md)

### `underlying_type_t`

```
namespace magic_enum {
export using magic_enum::underlying_type_t;
}
```

[↑ Back to docs](third_party_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `using`

```
namespace s3 {
export using minio::s3::BaseUrl;
export using minio::s3::Client;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `utf8`

```
export using ::arrow::timestamp;
export using ::arrow::utf8;
export using ::arrow::TimeUnit;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `utilities`

```
#include <rocksdb/slice.h>
#include <rocksdb/utilities/backup_engine.h>
#include <rocksdb/utilities/transaction.h>
```

[↑ Back to docs](third_party_cppm_docs.md)


## V

### `V`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](third_party_cppm_docs.md)

### `ValidationError`

```
export using CLI::ConversionError;
export using CLI::ValidationError;
export using CLI::RequiredError;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](third_party_cppm_docs.md)

### `value`

```
export using ::nlohmann::detail::is_basic_json;
export using ::nlohmann::detail::value_t;
} // namespace detail
```

[↑ Back to docs](third_party_cppm_docs.md)

### `value_t`

```
export using ::nlohmann::detail::is_basic_json;
export using ::nlohmann::detail::value_t;
} // namespace detail
```

[↑ Back to docs](third_party_cppm_docs.md)

### `void`

```

export void SetLogLevel(LogLevel log_level) {
    switch (log_level) {
```

[↑ Back to docs](third_party_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `Wall`

```
#pragma clang diagnostic ignored "-W#pragma-messages"
#pragma clang diagnostic ignored "-Wall"

```

[↑ Back to docs](third_party_cppm_docs.md)

### `Warning`

```
    kInfo,
    kWarning,
    kError,
```

[↑ Back to docs](third_party_cppm_docs.md)

### `WebAddress`

```
export using WebEnvironment = oatpp::base::Environment;
export using WebAddress = oatpp::network::Address;
export using HTTPStatus = oatpp::web::proto...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `WebEnvironment`

```
export using WebServer = oatpp::network::Server;
export using WebEnvironment = oatpp::base::Environment;
export using WebAddress = oatpp::network::Add...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `WebServer`

```
export using HttpConnectionProvider = oatpp::network::tcp::server::ConnectionProvider;
export using WebServer = oatpp::network::Server;
export using W...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `WriteOptions`

```
using TransactionOptions = ::ROCKSDB_NAMESPACE::TransactionOptions;
using WriteOptions = ::ROCKSDB_NAMESPACE::WriteOptions;
using FlushOptions = ::ROC...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `wait`

```

// wait for clang fix
import std.compat;
```

[↑ Back to docs](third_party_cppm_docs.md)

### `warn`

```
        case LogLevel::kWarning:
            return spdlog::details::registry::instance().set_level(spdlog::level::level_enum::warn);
        case Log...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `web`

```
#include <oatpp/network/tcp/server/ConnectionProvider.hpp>
#include <oatpp/web/server/HttpConnectionHandler.hpp>

```

[↑ Back to docs](third_party_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](third_party_cppm_docs.md)

### `writer`

```
#include <arrow/io/file.h>
#include <parquet/arrow/writer.h>
#include <parquet/properties.h>
```

[↑ Back to docs](third_party_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](third_party_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](third_party_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](third_party_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](third_party_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
