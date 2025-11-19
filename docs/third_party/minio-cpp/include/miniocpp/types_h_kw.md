# Keywords Index: types.h

**Source:** `third_party/minio-cpp/include/miniocpp/types.h`
**Total Keywords:** 345

---


## A

### `ABORT`

```
    default: {
      std::cerr << "ABORT: Unknown retention mode. This should not happen."
                << std::endl;
```

[↑ Back to docs](types_h_docs.md)

### `ALWAYS`

```
    case QuoteFields::kAlways:
      return "ALWAYS";
    case QuoteFields::kAsNeeded:
```

[↑ Back to docs](types_h_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_h_docs.md)

### `ASNEEDED`

```
    case QuoteFields::kAsNeeded:
      return "ASNEEDED";
    default: {
```

[↑ Back to docs](types_h_docs.md)

### `AccessControlTranslation`

```

struct AccessControlTranslation {
  std::string owner = "Destination";
```

[↑ Back to docs](types_h_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](types_h_docs.md)

### `AndOperator`

```

struct AndOperator {
  Prefix prefix;
```

[↑ Back to docs](types_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_h_docs.md)

### `abort_incomplete_multipart_upload_days_after_initiation`

```
struct LifecycleRule {
  Integer abort_incomplete_multipart_upload_days_after_initiation;
  utils::UtcTime expiration_date;
```

[↑ Back to docs](types_h_docs.md)

### `access_control_translation`

```
  std::string bucket_arn;
  AccessControlTranslation access_control_translation;
  std::string account;
```

[↑ Back to docs](types_h_docs.md)

### `account`

```
  AccessControlTranslation access_control_translation;
  std::string account;
  EncryptionConfig encryption_config;
```

[↑ Back to docs](types_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_h_docs.md)

### `allow_quoted_record_delimiter`

```
  CompressionType* compression_type = nullptr;
  bool allow_quoted_record_delimiter = false;
  char comments = 0;
```

[↑ Back to docs](types_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](types_h_docs.md)

### `and_operator`

```
struct Filter {
  AndOperator and_operator;
  Prefix prefix;
```

[↑ Back to docs](types_h_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](types_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_h_docs.md)

### `arn`

```
      std::string name;
      std::string arn;
      struct {
```

[↑ Back to docs](types_h_docs.md)

### `aws_region`

```
  std::string event_source;
  std::string aws_region;
  std::string event_time;
```

[↑ Back to docs](types_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](types_h_docs.md)

### `BZIP2`

```
    case CompressionType::kBZip2:
      return "BZIP2";
    default: {
```

[↑ Back to docs](types_h_docs.md)

### `BoolToString`

```
  friend std::ostream& operator<<(std::ostream& s, const Boolean& v) {
    return s << utils::BoolToString(v.value_);
  }
```

[↑ Back to docs](types_h_docs.md)

### `Boolean`

```

struct Boolean {
 private:
```

[↑ Back to docs](types_h_docs.md)

### `Bucket`

```

struct Bucket {
  std::string name;
```

[↑ Back to docs](types_h_docs.md)

### `bool`

```

constexpr bool IsRetentionModeValid(RetentionMode retention) {
  switch (retention) {
```

[↑ Back to docs](types_h_docs.md)

### `bucket`

```
      } owner_identity;
    } bucket;
    struct {
```

[↑ Back to docs](types_h_docs.md)

### `bucket_arn`

```
struct Destination {
  std::string bucket_arn;
  AccessControlTranslation access_control_translation;
```

[↑ Back to docs](types_h_docs.md)

### `bytes_processed`

```
  long int bytes_scanned = -1;
  long int bytes_processed = -1;
  long int bytes_returned = -1;
```

[↑ Back to docs](types_h_docs.md)

### `bytes_returned`

```
  long int bytes_processed = -1;
  long int bytes_returned = -1;
  std::string records;
```

[↑ Back to docs](types_h_docs.md)

### `bytes_scanned`

```
  bool ended = false;
  long int bytes_scanned = -1;
  long int bytes_processed = -1;
```

[↑ Back to docs](types_h_docs.md)


## C

### `COMPLIANCE`

```
    case RetentionMode::kCompliance:
      return "COMPLIANCE";
    default: {
```

[↑ Back to docs](types_h_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_h_docs.md)

### `COPY`

```
    case Directive::kCopy:
      return "COPY";
    case Directive::kReplace:
```

[↑ Back to docs](types_h_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](types_h_docs.md)

### `CloudFuncConfig`

```

struct CloudFuncConfig : public NotificationCommonConfig {
  std::string cloud_func;
```

[↑ Back to docs](types_h_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](types_h_docs.md)

### `CompressionType`

```

enum class CompressionType { kNone, kGZip, kBZip2 };

```

[↑ Back to docs](types_h_docs.md)

### `CompressionTypeToString`

```

// CompressionTypeToString converts compression type enum to string.
constexpr const char* CompressionTypeToString(CompressionType ctype) noexcept {
```

[↑ Back to docs](types_h_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](types_h_docs.md)

### `CsvInputSerialization`

```

struct CsvInputSerialization {
  CompressionType* compression_type = nullptr;
```

[↑ Back to docs](types_h_docs.md)

### `CsvOutputSerialization`

```

struct CsvOutputSerialization {
  char field_delimiter = 0;
```

[↑ Back to docs](types_h_docs.md)

### `case`

```
  switch (retention) {
    case RetentionMode::kGovernance:
    case RetentionMode::kCompliance:
```

[↑ Back to docs](types_h_docs.md)

### `cerr`

```
    default: {
      std::cerr << "ABORT: Unknown retention mode. This should not happen."
                << std::endl;
```

[↑ Back to docs](types_h_docs.md)

### `char`

```
// RetentionModeToString converts retention mode enum to string.
constexpr const char* RetentionModeToString(RetentionMode retention) noexcept {
  swi...
```

[↑ Back to docs](types_h_docs.md)

### `class`

```

enum class RetentionMode { kGovernance, kCompliance };

```

[↑ Back to docs](types_h_docs.md)

### `cloud_func`

```
struct CloudFuncConfig : public NotificationCommonConfig {
  std::string cloud_func;

```

[↑ Back to docs](types_h_docs.md)

### `cloud_func_config_list`

```
struct NotificationConfig {
  std::list<CloudFuncConfig> cloud_func_config_list;
  std::list<QueueConfig> queue_config_list;
```

[↑ Back to docs](types_h_docs.md)

### `comments`

```
  bool allow_quoted_record_delimiter = false;
  char comments = 0;
  char field_delimiter = 0;
```

[↑ Back to docs](types_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_h_docs.md)

### `compression`

```

// CompressionTypeToString converts compression type enum to string.
constexpr const char* CompressionTypeToString(CompressionType ctype) noexcept {
```

[↑ Back to docs](types_h_docs.md)

### `compression_type`

```
struct CsvInputSerialization {
  CompressionType* compression_type = nullptr;
  bool allow_quoted_record_delimiter = false;
```

[↑ Back to docs](types_h_docs.md)

### `configuration_id`

```
    std::string s3_schema_version;
    std::string configuration_id;
    struct {
```

[↑ Back to docs](types_h_docs.md)

### `const`

```

constexpr bool IsRetentionModeValid(RetentionMode retention) {
  switch (retention) {
```

[↑ Back to docs](types_h_docs.md)

### `constexpr`

```

constexpr bool IsRetentionModeValid(RetentionMode retention) {
  switch (retention) {
```

[↑ Back to docs](types_h_docs.md)

### `content_length`

```
  struct {
    std::string content_length;
    std::string x_amz_request_id;
```

[↑ Back to docs](types_h_docs.md)

### `content_type`

```
      std::string etag;
      std::string content_type;
      std::map<std::string, std::string> user_metadata;
```

[↑ Back to docs](types_h_docs.md)

### `converts`

```

// StringToRetentionMode converts string to retention mode enum.
RetentionMode StringToRetentionMode(std::string_view str) noexcept;
```

[↑ Back to docs](types_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](types_h_docs.md)

### `creation_date`

```
  std::string name;
  utils::UtcTime creation_date;

```

[↑ Back to docs](types_h_docs.md)

### `csv_input`

```
  std::string expr;
  CsvInputSerialization* csv_input = nullptr;
  JsonInputSerialization* json_input = nullptr;
```

[↑ Back to docs](types_h_docs.md)

### `csv_output`

```
  ParquetInputSerialization* parquet_input = nullptr;
  CsvOutputSerialization* csv_output = nullptr;
  JsonOutputSerialization* json_output = nullptr...
```

[↑ Back to docs](types_h_docs.md)

### `ctype`

```
// CompressionTypeToString converts compression type enum to string.
constexpr const char* CompressionTypeToString(CompressionType ctype) noexcept {
 ...
```

[↑ Back to docs](types_h_docs.md)


## D

### `DOCUMENT`

```
    case JsonType::kDocument:
      return "DOCUMENT";
    case JsonType::kLines:
```

[↑ Back to docs](types_h_docs.md)

### `DeleteObject`

```

struct DeleteObject {
  std::string name = {};
```

[↑ Back to docs](types_h_docs.md)

### `Destination`

```
struct AccessControlTranslation {
  std::string owner = "Destination";

```

[↑ Back to docs](types_h_docs.md)

### `Directive`

```

enum class Directive { kCopy, kReplace };

```

[↑ Back to docs](types_h_docs.md)

### `DirectiveToString`

```

// DirectiveToString converts directive enum to string.
constexpr const char* DirectiveToString(Directive directive) noexcept {
```

[↑ Back to docs](types_h_docs.md)

### `default`

```
      return "COMPLIANCE";
    default: {
      std::cerr << "ABORT: Unknown retention mode. This should not happen."
```

[↑ Back to docs](types_h_docs.md)

### `define`

```
#ifndef MINIO_CPP_TYPES_H_INCLUDED
#define MINIO_CPP_TYPES_H_INCLUDED

```

[↑ Back to docs](types_h_docs.md)

### `delete_marker_replication_status`

```
  Destination destination;
  Boolean delete_marker_replication_status;
  Boolean existing_object_replication_status;
```

[↑ Back to docs](types_h_docs.md)

### `delete_replication_status`

```
  SourceSelectionCriteria source_selection_criteria;
  Boolean delete_replication_status;
  bool status = false;
```

[↑ Back to docs](types_h_docs.md)

### `destination`

```
struct ReplicationRule {
  Destination destination;
  Boolean delete_marker_replication_status;
```

[↑ Back to docs](types_h_docs.md)

### `directive`

```

// StringToDirective converts string to directive enum.
Directive StringToDirective(std::string_view str) noexcept;
```

[↑ Back to docs](types_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](types_h_docs.md)


## E

### `Enable`

```

  void Enable() { enabled_ = true; }
  explicit operator bool() const { return enabled_; }
```

[↑ Back to docs](types_h_docs.md)

### `EncryptionConfig`

```

struct EncryptionConfig {
  std::string replica_kms_key_id;
```

[↑ Back to docs](types_h_docs.md)

### `Error`

```
struct SelectResult {
  error::Error err = error::SUCCESS;
  bool ended = false;
```

[↑ Back to docs](types_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_h_docs.md)

### `empty`

```

  explicit operator bool() const { return !sse_algorithm.empty(); }
};  //  struct SseConfig
```

[↑ Back to docs](types_h_docs.md)

### `enabled_`

```

  void Enable() { enabled_ = true; }
  explicit operator bool() const { return enabled_; }
```

[↑ Back to docs](types_h_docs.md)

### `encryption_config`

```
  std::string account;
  EncryptionConfig encryption_config;
  Metrics metrics;
```

[↑ Back to docs](types_h_docs.md)

### `ended`

```
  error::Error err = error::SUCCESS;
  bool ended = false;
  long int bytes_scanned = -1;
```

[↑ Back to docs](types_h_docs.md)

### `endif`

```

#endif  // MINIO_CPP_TYPES_H_INCLUDED

```

[↑ Back to docs](types_h_docs.md)

### `endl`

```
      std::cerr << "ABORT: Unknown retention mode. This should not happen."
                << std::endl;
      std::terminate();
```

[↑ Back to docs](types_h_docs.md)

### `enum`

```

enum class RetentionMode { kGovernance, kCompliance };

```

[↑ Back to docs](types_h_docs.md)

### `err`

```

#include "error.h"
#include "utils.h"
```

[↑ Back to docs](types_h_docs.md)

### `error`

```

#include "error.h"
#include "utils.h"
```

[↑ Back to docs](types_h_docs.md)

### `etag`

```
  unsigned int number;
  std::string etag;
  utils::UtcTime last_modified = {};
```

[↑ Back to docs](types_h_docs.md)

### `event_name`

```
  std::string event_time;
  std::string event_name;
  struct {
```

[↑ Back to docs](types_h_docs.md)

### `event_source`

```
  std::string event_version;
  std::string event_source;
  std::string aws_region;
```

[↑ Back to docs](types_h_docs.md)

### `event_threshold_minutes`

```
struct Metrics {
  unsigned int event_threshold_minutes = 15;
  bool status = false;
```

[↑ Back to docs](types_h_docs.md)

### `event_time`

```
  std::string aws_region;
  std::string event_time;
  std::string event_name;
```

[↑ Back to docs](types_h_docs.md)

### `event_version`

```
struct NotificationRecord {
  std::string event_version;
  std::string event_source;
```

[↑ Back to docs](types_h_docs.md)

### `events`

```
struct NotificationCommonConfig {
  std::list<std::string> events;
  std::string id;
```

[↑ Back to docs](types_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_h_docs.md)

### `exception`

```

#include <exception>
#include <functional>
```

[↑ Back to docs](types_h_docs.md)

### `existing_object_replication_status`

```
  Boolean delete_marker_replication_status;
  Boolean existing_object_replication_status;
  Filter filter;
```

[↑ Back to docs](types_h_docs.md)

### `expiration_date`

```
  Integer abort_incomplete_multipart_upload_days_after_initiation;
  utils::UtcTime expiration_date;
  Integer expiration_days;
```

[↑ Back to docs](types_h_docs.md)

### `expiration_days`

```
  utils::UtcTime expiration_date;
  Integer expiration_days;
  Boolean expiration_expired_object_delete_marker;
```

[↑ Back to docs](types_h_docs.md)

### `expiration_expired_object_delete_marker`

```
  Integer expiration_days;
  Boolean expiration_expired_object_delete_marker;
  Filter filter;
```

[↑ Back to docs](types_h_docs.md)

### `explicit`

```

  explicit SelectResult(error::Error err) : err(std::move(err)), ended(true) {}

```

[↑ Back to docs](types_h_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_h_docs.md)

### `expression`

```

  SelectRequest(std::string expression, CsvInputSerialization* csv_input,
                CsvOutputSerialization* csv_output)
```

[↑ Back to docs](types_h_docs.md)


## F

### `FileHeaderInfo`

```

enum class FileHeaderInfo { kUse, kIgnore, kNone };

```

[↑ Back to docs](types_h_docs.md)

### `FileHeaderInfoToString`

```

// FileHeaderInfoToString converts file header info enum to string.
constexpr const char* FileHeaderInfoToString(FileHeaderInfo info) noexcept {
```

[↑ Back to docs](types_h_docs.md)

### `Filter`

```

struct FilterValue {
 private:
```

[↑ Back to docs](types_h_docs.md)

### `FilterValue`

```

struct FilterValue {
 private:
```

[↑ Back to docs](types_h_docs.md)

### `false`

```
  }
  return false;
}
```

[↑ Back to docs](types_h_docs.md)

### `field_delimiter`

```
  char comments = 0;
  char field_delimiter = 0;
  FileHeaderInfo* file_header_info = nullptr;
```

[↑ Back to docs](types_h_docs.md)

### `fields`

```

// QuoteFieldsToString converts quote fields enum to string.
constexpr const char* QuoteFieldsToString(QuoteFields qtype) noexcept {
```

[↑ Back to docs](types_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_h_docs.md)

### `file_header_info`

```
  char field_delimiter = 0;
  FileHeaderInfo* file_header_info = nullptr;
  char quote_character = 0;
```

[↑ Back to docs](types_h_docs.md)

### `filter`

```
  std::string id;
  PrefixFilterRule prefix_filter_rule;
  SuffixFilterRule suffix_filter_rule;
```

[↑ Back to docs](types_h_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](types_h_docs.md)

### `friend`

```

  friend std::ostream& operator<<(std::ostream& s, const Prefix& v) {
    return s << v.value_;
```

[↑ Back to docs](types_h_docs.md)

### `function`

```
#include <exception>
#include <functional>
#include <iostream>
```

[↑ Back to docs](types_h_docs.md)

### `functional`

```
#include <exception>
#include <functional>
#include <iostream>
```

[↑ Back to docs](types_h_docs.md)


## G

### `GOVERNANCE`

```
    case RetentionMode::kGovernance:
      return "GOVERNANCE";
    case RetentionMode::kCompliance:
```

[↑ Back to docs](types_h_docs.md)

### `GZIP`

```
    case CompressionType::kGZip:
      return "GZIP";
    case CompressionType::kBZip2:
```

[↑ Back to docs](types_h_docs.md)

### `Get`

```
  explicit operator bool() const { return is_set_; }
  std::string Get() const { return value_; }

```

[↑ Back to docs](types_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](types_h_docs.md)


## H

### `happen`

```
    default: {
      std::cerr << "ABORT: Unknown retention mode. This should not happen."
                << std::endl;
```

[↑ Back to docs](types_h_docs.md)

### `header`

```

// FileHeaderInfoToString converts file header info enum to string.
constexpr const char* FileHeaderInfoToString(FileHeaderInfo info) noexcept {
```

[↑ Back to docs](types_h_docs.md)

### `hold`

```

// StringToLegalHold converts string to legal hold enum.
LegalHold StringToLegalHold(std::string_view str) noexcept;
```

[↑ Back to docs](types_h_docs.md)

### `host`

```
  struct {
    std::string host;
    std::string port;
```

[↑ Back to docs](types_h_docs.md)

### `hpp`

```
#include <map>
#include <nlohmann/json_fwd.hpp>
#include <ostream>
```

[↑ Back to docs](types_h_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](types_h_docs.md)


## I

### `IGNORE`

```
    case FileHeaderInfo::kIgnore:
      return "IGNORE";
    case FileHeaderInfo::kNone:
```

[↑ Back to docs](types_h_docs.md)

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](types_h_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](types_h_docs.md)

### `Integer`

```

struct Integer {
 private:
```

[↑ Back to docs](types_h_docs.md)

### `IsLegalHoldValid`

```

constexpr bool IsLegalHoldValid(LegalHold legal_hold) {
  switch (legal_hold) {
```

[↑ Back to docs](types_h_docs.md)

### `IsRetentionModeValid`

```

constexpr bool IsRetentionModeValid(RetentionMode retention) {
  switch (retention) {
```

[↑ Back to docs](types_h_docs.md)

### `ifndef`

```

#ifndef MINIO_CPP_TYPES_H_INCLUDED
#define MINIO_CPP_TYPES_H_INCLUDED
```

[↑ Back to docs](types_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_h_docs.md)

### `include`

```

#include <exception>
#include <functional>
```

[↑ Back to docs](types_h_docs.md)

### `info`

```

// FileHeaderInfoToString converts file header info enum to string.
constexpr const char* FileHeaderInfoToString(FileHeaderInfo info) noexcept {
```

[↑ Back to docs](types_h_docs.md)

### `int`

```
  bool ended = false;
  long int bytes_scanned = -1;
  long int bytes_processed = -1;
```

[↑ Back to docs](types_h_docs.md)

### `iostream`

```
#include <functional>
#include <iostream>
#include <list>
```

[↑ Back to docs](types_h_docs.md)

### `is_set_`

```
  std::string value_;
  bool is_set_ = false;

```

[↑ Back to docs](types_h_docs.md)

### `is_value_set_`

```
  std::string value_;
  bool is_value_set_ = false;

```

[↑ Back to docs](types_h_docs.md)


## J

### `JSON`

```

// JsonTypeToString converts JSON type enum to string.
constexpr const char* JsonTypeToString(JsonType jtype) noexcept {
```

[↑ Back to docs](types_h_docs.md)

### `JsonInputSerialization`

```

struct JsonInputSerialization {
  CompressionType* compression_type = nullptr;
```

[↑ Back to docs](types_h_docs.md)

### `JsonOutputSerialization`

```

struct JsonOutputSerialization {
  char record_delimiter = 0;
```

[↑ Back to docs](types_h_docs.md)

### `JsonType`

```

enum class JsonType { kDocument, kLines };

```

[↑ Back to docs](types_h_docs.md)

### `JsonTypeToString`

```

// JsonTypeToString converts JSON type enum to string.
constexpr const char* JsonTypeToString(JsonType jtype) noexcept {
```

[↑ Back to docs](types_h_docs.md)

### `j_record`

```

  static NotificationRecord ParseJSON(nlohmann::json j_record);
};  // struct NotificationRecord
```

[↑ Back to docs](types_h_docs.md)

### `json`

```
#include <map>
#include <nlohmann/json_fwd.hpp>
#include <ostream>
```

[↑ Back to docs](types_h_docs.md)

### `json_fwd`

```
#include <map>
#include <nlohmann/json_fwd.hpp>
#include <ostream>
```

[↑ Back to docs](types_h_docs.md)

### `json_input`

```
  CsvInputSerialization* csv_input = nullptr;
  JsonInputSerialization* json_input = nullptr;
  ParquetInputSerialization* parquet_input = nullptr;
```

[↑ Back to docs](types_h_docs.md)

### `json_output`

```
  CsvOutputSerialization* csv_output = nullptr;
  JsonOutputSerialization* json_output = nullptr;
  bool request_progress = false;
```

[↑ Back to docs](types_h_docs.md)

### `json_type`

```
  CompressionType* compression_type = nullptr;
  JsonType* json_type = nullptr;

```

[↑ Back to docs](types_h_docs.md)

### `jtype`

```
// JsonTypeToString converts JSON type enum to string.
constexpr const char* JsonTypeToString(JsonType jtype) noexcept {
  switch (jtype) {
```

[↑ Back to docs](types_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_h_docs.md)

### `Kms`

```
  static SseConfig S3();
  static SseConfig Kms(std::string masterkeyid = {});

```

[↑ Back to docs](types_h_docs.md)

### `key`

```
    struct {
      std::string key;
      size_t size;
```

[↑ Back to docs](types_h_docs.md)

### `kms_master_key_id`

```
  std::string sse_algorithm;
  std::string kms_master_key_id;

```

[↑ Back to docs](types_h_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](types_h_docs.md)

### `LINES`

```
    case JsonType::kLines:
      return "LINES";
    default: {
```

[↑ Back to docs](types_h_docs.md)

### `LegalHold`

```

enum class LegalHold { kOn, kOff };

```

[↑ Back to docs](types_h_docs.md)

### `LegalHoldToString`

```

// LegalHoldToString converts legal hold enum to string.
constexpr const char* LegalHoldToString(LegalHold legal_hold) noexcept {
```

[↑ Back to docs](types_h_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](types_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_h_docs.md)

### `LifecycleConfig`

```

struct LifecycleConfig {
  std::list<LifecycleRule> rules;
```

[↑ Back to docs](types_h_docs.md)

### `LifecycleRule`

```

struct LifecycleRule {
  Integer abort_incomplete_multipart_upload_days_after_initiation;
```

[↑ Back to docs](types_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](types_h_docs.md)

### `last_modified`

```
  std::string etag;
  utils::UtcTime last_modified = {};
  size_t size = 0;
```

[↑ Back to docs](types_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_h_docs.md)

### `legal`

```

// StringToLegalHold converts string to legal hold enum.
LegalHold StringToLegalHold(std::string_view str) noexcept;
```

[↑ Back to docs](types_h_docs.md)

### `legal_hold`

```

constexpr bool IsLegalHoldValid(LegalHold legal_hold) {
  switch (legal_hold) {
```

[↑ Back to docs](types_h_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](types_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](types_h_docs.md)

### `list`

```
#include <iostream>
#include <list>
#include <map>
```

[↑ Back to docs](types_h_docs.md)

### `long`

```
  bool ended = false;
  long int bytes_scanned = -1;
  long int bytes_processed = -1;
```

[↑ Back to docs](types_h_docs.md)


## M

### `MINIO_CPP_TYPES_H_INCLUDED`

```

#ifndef MINIO_CPP_TYPES_H_INCLUDED
#define MINIO_CPP_TYPES_H_INCLUDED
```

[↑ Back to docs](types_h_docs.md)

### `Metrics`

```

struct Metrics {
  unsigned int event_threshold_minutes = 15;
```

[↑ Back to docs](types_h_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](types_h_docs.md)

### `map`

```
#include <list>
#include <map>
#include <nlohmann/json_fwd.hpp>
```

[↑ Back to docs](types_h_docs.md)

### `masterkeyid`

```
  static SseConfig S3();
  static SseConfig Kms(std::string masterkeyid = {});

```

[↑ Back to docs](types_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_h_docs.md)

### `metrics`

```
  EncryptionConfig encryption_config;
  Metrics metrics;
  ReplicationTime replication_time;
```

[↑ Back to docs](types_h_docs.md)

### `minio`

```

namespace minio::s3 {

```

[↑ Back to docs](types_h_docs.md)

### `mode`

```

// StringToRetentionMode converts string to retention mode enum.
RetentionMode StringToRetentionMode(std::string_view str) noexcept;
```

[↑ Back to docs](types_h_docs.md)

### `move`

```
                CsvOutputSerialization* csv_output)
      : expr(std::move(expression)),
        csv_input(csv_input),
```

[↑ Back to docs](types_h_docs.md)


## N

### `NONE`

```
    case CompressionType::kNone:
      return "NONE";
    case CompressionType::kGZip:
```

[↑ Back to docs](types_h_docs.md)

### `NotificationCommonConfig`

```

struct NotificationCommonConfig {
  std::list<std::string> events;
```

[↑ Back to docs](types_h_docs.md)

### `NotificationConfig`

```

struct NotificationConfig {
  std::list<CloudFuncConfig> cloud_func_config_list;
```

[↑ Back to docs](types_h_docs.md)

### `NotificationRecord`

```

struct NotificationRecord {
  std::string event_version;
```

[↑ Back to docs](types_h_docs.md)

### `NotificationRecordsFunction`

```

using NotificationRecordsFunction =
    std::function<bool(std::list<NotificationRecord>)>;
```

[↑ Back to docs](types_h_docs.md)

### `name`

```

namespace minio::s3 {

```

[↑ Back to docs](types_h_docs.md)

### `namespace`

```

namespace minio::s3 {

```

[↑ Back to docs](types_h_docs.md)

### `nlohmann`

```
#include <map>
#include <nlohmann/json_fwd.hpp>
#include <ostream>
```

[↑ Back to docs](types_h_docs.md)

### `noexcept`

```
// StringToRetentionMode converts string to retention mode enum.
RetentionMode StringToRetentionMode(std::string_view str) noexcept;

```

[↑ Back to docs](types_h_docs.md)

### `noncurrent_version_expiration_noncurrent_days`

```
  std::string id;
  Integer noncurrent_version_expiration_noncurrent_days;
  Integer noncurrent_version_transition_noncurrent_days;
```

[↑ Back to docs](types_h_docs.md)

### `noncurrent_version_transition_noncurrent_days`

```
  Integer noncurrent_version_expiration_noncurrent_days;
  Integer noncurrent_version_transition_noncurrent_days;
  std::string noncurrent_version_tra...
```

[↑ Back to docs](types_h_docs.md)

### `noncurrent_version_transition_storage_class`

```
  Integer noncurrent_version_transition_noncurrent_days;
  std::string noncurrent_version_transition_storage_class;
  bool status = false;
```

[↑ Back to docs](types_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_h_docs.md)

### `nullptr`

```
  }
  return nullptr;
}
```

[↑ Back to docs](types_h_docs.md)

### `number`

```
struct Part {
  unsigned int number;
  std::string etag;
```

[↑ Back to docs](types_h_docs.md)


## O

### `OFF`

```
    case LegalHold::kOff:
      return "OFF";
    default: {
```

[↑ Back to docs](types_h_docs.md)

### `ObjectLockConfig`

```

struct ObjectLockConfig {
  RetentionMode retention_mode;
```

[↑ Back to docs](types_h_docs.md)

### `object`

```
      std::string sequencer;
    } object;
  } s3;
```

[↑ Back to docs](types_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](types_h_docs.md)

### `operator`

```

  explicit operator bool() const { return is_value_set_; }
  std::string Value() const { return value_; }
```

[↑ Back to docs](types_h_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](types_h_docs.md)

### `ostream`

```
#include <functional>
#include <iostream>
#include <list>
```

[↑ Back to docs](types_h_docs.md)

### `owner`

```
        std::string principal_id;
      } owner_identity;
    } bucket;
```

[↑ Back to docs](types_h_docs.md)

### `owner_identity`

```
        std::string principal_id;
      } owner_identity;
    } bucket;
```

[↑ Back to docs](types_h_docs.md)


## P

### `ParquetInputSerialization`

```

struct ParquetInputSerialization {
  ParquetInputSerialization() = default;
```

[↑ Back to docs](types_h_docs.md)

### `ParseJSON`

```

  static NotificationRecord ParseJSON(nlohmann::json j_record);
};  // struct NotificationRecord
```

[↑ Back to docs](types_h_docs.md)

### `Part`

```

struct Part {
  unsigned int number;
```

[↑ Back to docs](types_h_docs.md)

### `Prefix`

```

struct PrefixFilterRule : public FilterValue {
  static constexpr const char* name = "prefix";
```

[↑ Back to docs](types_h_docs.md)

### `PrefixFilterRule`

```

struct PrefixFilterRule : public FilterValue {
  static constexpr const char* name = "prefix";
```

[↑ Back to docs](types_h_docs.md)

### `parquet_input`

```
  JsonInputSerialization* json_input = nullptr;
  ParquetInputSerialization* parquet_input = nullptr;
  CsvOutputSerialization* csv_output = nullptr;
```

[↑ Back to docs](types_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](types_h_docs.md)

### `port`

```
    std::string host;
    std::string port;
    std::string user_agent;
```

[↑ Back to docs](types_h_docs.md)

### `prefix`

```
struct PrefixFilterRule : public FilterValue {
  static constexpr const char* name = "prefix";

```

[↑ Back to docs](types_h_docs.md)

### `prefix_filter_rule`

```
  std::string id;
  PrefixFilterRule prefix_filter_rule;
  SuffixFilterRule suffix_filter_rule;
```

[↑ Back to docs](types_h_docs.md)

### `principal_id`

```
  struct {
    std::string principal_id;
  } user_identity;
```

[↑ Back to docs](types_h_docs.md)

### `priority`

```
  Prefix prefix;
  Integer priority;
  SourceSelectionCriteria source_selection_criteria;
```

[↑ Back to docs](types_h_docs.md)

### `private`

```
struct FilterValue {
 private:
  std::string value_;
```

[↑ Back to docs](types_h_docs.md)

### `public`

```

 public:
  FilterValue() = default;
```

[↑ Back to docs](types_h_docs.md)


## Q

### `QueueConfig`

```

struct QueueConfig : public NotificationCommonConfig {
  std::string queue;
```

[↑ Back to docs](types_h_docs.md)

### `QuoteFields`

```

enum class QuoteFields { kAlways, kAsNeeded };

```

[↑ Back to docs](types_h_docs.md)

### `QuoteFieldsToString`

```

// QuoteFieldsToString converts quote fields enum to string.
constexpr const char* QuoteFieldsToString(QuoteFields qtype) noexcept {
```

[↑ Back to docs](types_h_docs.md)

### `qtype`

```
// QuoteFieldsToString converts quote fields enum to string.
constexpr const char* QuoteFieldsToString(QuoteFields qtype) noexcept {
  switch (qtype) ...
```

[↑ Back to docs](types_h_docs.md)

### `queue`

```
struct QueueConfig : public NotificationCommonConfig {
  std::string queue;

```

[↑ Back to docs](types_h_docs.md)

### `queue_config_list`

```
  std::list<CloudFuncConfig> cloud_func_config_list;
  std::list<QueueConfig> queue_config_list;
  std::list<TopicConfig> topic_config_list;
```

[↑ Back to docs](types_h_docs.md)

### `quote`

```

// QuoteFieldsToString converts quote fields enum to string.
constexpr const char* QuoteFieldsToString(QuoteFields qtype) noexcept {
```

[↑ Back to docs](types_h_docs.md)

### `quote_character`

```
  FileHeaderInfo* file_header_info = nullptr;
  char quote_character = 0;
  char quote_escape_character = 0;
```

[↑ Back to docs](types_h_docs.md)

### `quote_escape_character`

```
  char quote_character = 0;
  char quote_escape_character = 0;
  char record_delimiter = 0;
```

[↑ Back to docs](types_h_docs.md)

### `quote_fields`

```
  char quote_escape_character = 0;
  QuoteFields* quote_fields = nullptr;
  char record_delimiter = 0;
```

[↑ Back to docs](types_h_docs.md)


## R

### `REPLACE`

```
    case Directive::kReplace:
      return "REPLACE";
    default: {
```

[↑ Back to docs](types_h_docs.md)

### `ReplicationConfig`

```

struct ReplicationConfig {
  std::string role;
```

[↑ Back to docs](types_h_docs.md)

### `ReplicationRule`

```

struct ReplicationRule {
  Destination destination;
```

[↑ Back to docs](types_h_docs.md)

### `ReplicationTime`

```

struct ReplicationTime {
  unsigned int time_minutes = 15;
```

[↑ Back to docs](types_h_docs.md)

### `Retention`

```

enum class RetentionMode { kGovernance, kCompliance };

```

[↑ Back to docs](types_h_docs.md)

### `RetentionMode`

```

enum class RetentionMode { kGovernance, kCompliance };

```

[↑ Back to docs](types_h_docs.md)

### `RetentionModeToString`

```

// RetentionModeToString converts retention mode enum to string.
constexpr const char* RetentionModeToString(RetentionMode retention) noexcept {
```

[↑ Back to docs](types_h_docs.md)

### `record_delimiter`

```
  CompressionType* compression_type = nullptr;
  bool allow_quoted_record_delimiter = false;
  char comments = 0;
```

[↑ Back to docs](types_h_docs.md)

### `records`

```
  long int bytes_returned = -1;
  std::string records;

```

[↑ Back to docs](types_h_docs.md)

### `region`

```
  std::string event_source;
  std::string aws_region;
  std::string event_time;
```

[↑ Back to docs](types_h_docs.md)

### `replica_kms_key_id`

```
struct EncryptionConfig {
  std::string replica_kms_key_id;

```

[↑ Back to docs](types_h_docs.md)

### `replication_time`

```
  Metrics metrics;
  ReplicationTime replication_time;
  std::string storage_class;
```

[↑ Back to docs](types_h_docs.md)

### `request_parameters`

```
    std::string source_ip_address;
  } request_parameters;
  struct {
```

[↑ Back to docs](types_h_docs.md)

### `request_progress`

```
  JsonOutputSerialization* json_output = nullptr;
  bool request_progress = false;
  size_t* scan_start_range = nullptr;
```

[↑ Back to docs](types_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_h_docs.md)

### `response_elements`

```
    std::string x_minio_origin_endpoint;
  } response_elements;
  struct {
```

[↑ Back to docs](types_h_docs.md)

### `retain_until_date`

```
  RetentionMode mode;
  utils::UtcTime retain_until_date;

```

[↑ Back to docs](types_h_docs.md)

### `retention`

```

// StringToRetentionMode converts string to retention mode enum.
RetentionMode StringToRetentionMode(std::string_view str) noexcept;
```

[↑ Back to docs](types_h_docs.md)

### `retention_duration_days`

```
  RetentionMode retention_mode;
  Integer retention_duration_days;
  Integer retention_duration_years;
```

[↑ Back to docs](types_h_docs.md)

### `retention_duration_years`

```
  Integer retention_duration_days;
  Integer retention_duration_years;

```

[↑ Back to docs](types_h_docs.md)

### `retention_mode`

```
struct ObjectLockConfig {
  RetentionMode retention_mode;
  Integer retention_duration_days;
```

[↑ Back to docs](types_h_docs.md)

### `return`

```
    case RetentionMode::kCompliance:
      return true;
  }
```

[↑ Back to docs](types_h_docs.md)

### `role`

```
struct ReplicationConfig {
  std::string role;
  std::list<ReplicationRule> rules;
```

[↑ Back to docs](types_h_docs.md)

### `rules`

```
  std::string role;
  std::list<ReplicationRule> rules;

```

[↑ Back to docs](types_h_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](types_h_docs.md)

### `SUCCESS`

```
struct SelectResult {
  error::Error err = error::SUCCESS;
  bool ended = false;
```

[↑ Back to docs](types_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](types_h_docs.md)

### `SelectRequest`

```

struct SelectRequest {
  std::string expr;
```

[↑ Back to docs](types_h_docs.md)

### `SelectResult`

```

struct SelectResult {
  error::Error err = error::SUCCESS;
```

[↑ Back to docs](types_h_docs.md)

### `SelectResultFunction`

```

using SelectResultFunction = std::function<bool(SelectResult)>;

```

[↑ Back to docs](types_h_docs.md)

### `SourceSelectionCriteria`

```

struct SourceSelectionCriteria {
  Boolean sse_kms_encrypted_objects_status;
```

[↑ Back to docs](types_h_docs.md)

### `SseConfig`

```

struct SseConfig {
  std::string sse_algorithm;
```

[↑ Back to docs](types_h_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](types_h_docs.md)

### `StringToDirective`

```

// StringToDirective converts string to directive enum.
Directive StringToDirective(std::string_view str) noexcept;
```

[↑ Back to docs](types_h_docs.md)

### `StringToLegalHold`

```

// StringToLegalHold converts string to legal hold enum.
LegalHold StringToLegalHold(std::string_view str) noexcept;
```

[↑ Back to docs](types_h_docs.md)

### `StringToRetentionMode`

```

// StringToRetentionMode converts string to retention mode enum.
RetentionMode StringToRetentionMode(std::string_view str) noexcept;
```

[↑ Back to docs](types_h_docs.md)

### `SuffixFilterRule`

```

struct SuffixFilterRule : public FilterValue {
  static constexpr const char* name = "suffix";
```

[↑ Back to docs](types_h_docs.md)

### `s3_schema_version`

```
  struct {
    std::string s3_schema_version;
    std::string configuration_id;
```

[↑ Back to docs](types_h_docs.md)

### `scan_end_range`

```
  size_t* scan_start_range = nullptr;
  size_t* scan_end_range = nullptr;

```

[↑ Back to docs](types_h_docs.md)

### `scan_start_range`

```
  bool request_progress = false;
  size_t* scan_start_range = nullptr;
  size_t* scan_end_range = nullptr;
```

[↑ Back to docs](types_h_docs.md)

### `sequencer`

```
      std::map<std::string, std::string> user_metadata;
      std::string sequencer;
    } object;
```

[↑ Back to docs](types_h_docs.md)

### `should`

```
    default: {
      std::cerr << "ABORT: Unknown retention mode. This should not happen."
                << std::endl;
```

[↑ Back to docs](types_h_docs.md)

### `size`

```
  bool request_progress = false;
  size_t* scan_start_range = nullptr;
  size_t* scan_end_range = nullptr;
```

[↑ Back to docs](types_h_docs.md)

### `size_t`

```
  bool request_progress = false;
  size_t* scan_start_range = nullptr;
  size_t* scan_end_range = nullptr;
```

[↑ Back to docs](types_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_h_docs.md)

### `source`

```
  std::string event_version;
  std::string event_source;
  std::string aws_region;
```

[↑ Back to docs](types_h_docs.md)

### `source_ip_address`

```
    std::string region;
    std::string source_ip_address;
  } request_parameters;
```

[↑ Back to docs](types_h_docs.md)

### `source_selection_criteria`

```
  Integer priority;
  SourceSelectionCriteria source_selection_criteria;
  Boolean delete_replication_status;
```

[↑ Back to docs](types_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](types_h_docs.md)

### `sse_algorithm`

```
struct SseConfig {
  std::string sse_algorithm;
  std::string kms_master_key_id;
```

[↑ Back to docs](types_h_docs.md)

### `sse_kms_encrypted_objects_status`

```
struct SourceSelectionCriteria {
  Boolean sse_kms_encrypted_objects_status;

```

[↑ Back to docs](types_h_docs.md)

### `static`

```

  static NotificationRecord ParseJSON(nlohmann::json j_record);
};  // struct NotificationRecord
```

[↑ Back to docs](types_h_docs.md)

### `static_cast`

```
  explicit operator bool() const {
    return static_cast<bool>(and_operator) ^ static_cast<bool>(prefix) ^
           static_cast<bool>(tag);
```

[↑ Back to docs](types_h_docs.md)

### `status`

```
  unsigned int event_threshold_minutes = 15;
  bool status = false;

```

[↑ Back to docs](types_h_docs.md)

### `std`

```
// StringToRetentionMode converts string to retention mode enum.
RetentionMode StringToRetentionMode(std::string_view str) noexcept;

```

[↑ Back to docs](types_h_docs.md)

### `storage_class`

```
  ReplicationTime replication_time;
  std::string storage_class;

```

[↑ Back to docs](types_h_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](types_h_docs.md)

### `string`

```
#include <ostream>
#include <string>
#include <type_traits>
```

[↑ Back to docs](types_h_docs.md)

### `string_view`

```
// StringToRetentionMode converts string to retention mode enum.
RetentionMode StringToRetentionMode(std::string_view str) noexcept;

```

[↑ Back to docs](types_h_docs.md)

### `struct`

```

struct CsvInputSerialization {
  CompressionType* compression_type = nullptr;
```

[↑ Back to docs](types_h_docs.md)

### `suffix`

```
struct SuffixFilterRule : public FilterValue {
  static constexpr const char* name = "suffix";

```

[↑ Back to docs](types_h_docs.md)

### `suffix_filter_rule`

```
  PrefixFilterRule prefix_filter_rule;
  SuffixFilterRule suffix_filter_rule;

```

[↑ Back to docs](types_h_docs.md)

### `switch`

```
constexpr bool IsRetentionModeValid(RetentionMode retention) {
  switch (retention) {
    case RetentionMode::kGovernance:
```

[↑ Back to docs](types_h_docs.md)


## T

### `Tag`

```

struct Tag {
  std::string key;
```

[↑ Back to docs](types_h_docs.md)

### `This`

```
    default: {
      std::cerr << "ABORT: Unknown retention mode. This should not happen."
                << std::endl;
```

[↑ Back to docs](types_h_docs.md)

### `ToXML`

```

  std::string ToXML() const;
};  // struct SelectRequest
```

[↑ Back to docs](types_h_docs.md)

### `TopicConfig`

```

struct TopicConfig : public NotificationCommonConfig {
  std::string topic;
```

[↑ Back to docs](types_h_docs.md)

### `tag`

```
  unsigned int number;
  std::string etag;
  utils::UtcTime last_modified = {};
```

[↑ Back to docs](types_h_docs.md)

### `tags`

```
  Prefix prefix;
  std::map<std::string, std::string> tags;

```

[↑ Back to docs](types_h_docs.md)

### `terminate`

```
                << std::endl;
      std::terminate();
    }
```

[↑ Back to docs](types_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_h_docs.md)

### `time_minutes`

```
struct ReplicationTime {
  unsigned int time_minutes = 15;
  bool status = false;
```

[↑ Back to docs](types_h_docs.md)

### `to`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](types_h_docs.md)

### `topic`

```
struct TopicConfig : public NotificationCommonConfig {
  std::string topic;

```

[↑ Back to docs](types_h_docs.md)

### `topic_config_list`

```
  std::list<QueueConfig> queue_config_list;
  std::list<TopicConfig> topic_config_list;

```

[↑ Back to docs](types_h_docs.md)

### `transition_date`

```
  bool status = false;
  utils::UtcTime transition_date;
  Integer transition_days;
```

[↑ Back to docs](types_h_docs.md)

### `transition_days`

```
  utils::UtcTime transition_date;
  Integer transition_days;
  std::string transition_storage_class;
```

[↑ Back to docs](types_h_docs.md)

### `transition_storage_class`

```
  Integer noncurrent_version_transition_noncurrent_days;
  std::string noncurrent_version_transition_storage_class;
  bool status = false;
```

[↑ Back to docs](types_h_docs.md)

### `true`

```
    case RetentionMode::kCompliance:
      return true;
  }
```

[↑ Back to docs](types_h_docs.md)

### `type`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](types_h_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](types_h_docs.md)


## U

### `USE`

```
    case FileHeaderInfo::kUse:
      return "USE";
    case FileHeaderInfo::kIgnore:
```

[↑ Back to docs](types_h_docs.md)

### `Unknown`

```
    default: {
      std::cerr << "ABORT: Unknown retention mode. This should not happen."
                << std::endl;
```

[↑ Back to docs](types_h_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_h_docs.md)

### `UtcTime`

```
  std::string name;
  utils::UtcTime creation_date;

```

[↑ Back to docs](types_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_h_docs.md)

### `unsigned`

```
struct Part {
  unsigned int number;
  std::string etag;
```

[↑ Back to docs](types_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_h_docs.md)

### `user_agent`

```
    std::string port;
    std::string user_agent;
  } source;
```

[↑ Back to docs](types_h_docs.md)

### `user_identity`

```
    std::string principal_id;
  } user_identity;
  struct {
```

[↑ Back to docs](types_h_docs.md)

### `user_metadata`

```
      std::string content_type;
      std::map<std::string, std::string> user_metadata;
      std::string sequencer;
```

[↑ Back to docs](types_h_docs.md)

### `using`

```

using SelectResultFunction = std::function<bool(SelectResult)>;

```

[↑ Back to docs](types_h_docs.md)

### `utils`

```
#include "error.h"
#include "utils.h"

```

[↑ Back to docs](types_h_docs.md)


## V

### `Validate`

```

  error::Error Validate() const;
};  // struct LifecycleRule
```

[↑ Back to docs](types_h_docs.md)

### `Value`

```

struct FilterValue {
 private:
```

[↑ Back to docs](types_h_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_h_docs.md)

### `value`

```
 private:
  std::string value_;
  bool is_value_set_ = false;
```

[↑ Back to docs](types_h_docs.md)

### `value_`

```
 private:
  std::string value_;
  bool is_value_set_ = false;
```

[↑ Back to docs](types_h_docs.md)

### `version_id`

```
  std::string name = {};
  std::string version_id = {};

```

[↑ Back to docs](types_h_docs.md)

### `void`

```

  void Enable() { enabled_ = true; }
  explicit operator bool() const { return enabled_; }
```

[↑ Back to docs](types_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_h_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](types_h_docs.md)


## X

### `x_amz_request_id`

```
    std::string content_length;
    std::string x_amz_request_id;
    std::string x_minio_deployment_id;
```

[↑ Back to docs](types_h_docs.md)

### `x_minio_deployment_id`

```
    std::string x_amz_request_id;
    std::string x_minio_deployment_id;
    std::string x_minio_origin_endpoint;
```

[↑ Back to docs](types_h_docs.md)

### `x_minio_origin_endpoint`

```
    std::string x_minio_deployment_id;
    std::string x_minio_origin_endpoint;
  } response_elements;
```

[↑ Back to docs](types_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](types_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
