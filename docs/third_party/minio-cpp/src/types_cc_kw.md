# Keywords Index: types.cc

**Source:** `third_party/minio-cpp/src/types.cc`
**Total Keywords:** 364

---


## A

### `ABORT`

```

  std::cerr << "ABORT: Unknown retention mode. This should not happen."
            << std::endl;
```

[↑ Back to docs](types_cc_docs.md)

### `AES256`

```
  SseConfig config;
  config.sse_algorithm = "AES256";
  return config;
```

[↑ Back to docs](types_cc_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_cc_docs.md)

### `AbortIncompleteMultipartUpload`

```
    return error::Error(
        "at least one of action (AbortIncompleteMultipartUpload, Expiration, "
        "NoncurrentVersionExpiration, Noncurre...
```

[↑ Back to docs](types_cc_docs.md)

### `AccessControlTranslation`

```
    if (rule.destination.access_control_translation) {
      ss << "<AccessControlTranslation><Owner>"
         << rule.destination.access_control_tra...
```

[↑ Back to docs](types_cc_docs.md)

### `Account`

```
    if (!rule.destination.account.empty()) {
      ss << "<Account>" << rule.destination.account << "</Account>";
    }
```

[↑ Back to docs](types_cc_docs.md)

### `AllowQuotedRecordDelimiter`

```
    if (csv_input->allow_quoted_record_delimiter) {
      ss << "<AllowQuotedRecordDelimiter>true</AllowQuotedRecordDelimiter>";
    }
```

[↑ Back to docs](types_cc_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](types_cc_docs.md)

### `And`

```
      if (rule.filter.and_operator) {
        ss << "<And>";
        if (rule.filter.and_operator.prefix) {
```

[↑ Back to docs](types_cc_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_cc_docs.md)

### `abort_incomplete_multipart_upload_days_after_initiation`

```
error::Error LifecycleRule::Validate() const {
  if (!abort_incomplete_multipart_upload_days_after_initiation &&
      !expiration_date && !expiration...
```

[↑ Back to docs](types_cc_docs.md)

### `access_control_translation`

```
    ss << "<Bucket>" << rule.destination.bucket_arn << "</Bucket>";
    if (rule.destination.access_control_translation) {
      ss << "<AccessControl...
```

[↑ Back to docs](types_cc_docs.md)

### `account`

```
    }
    if (!rule.destination.account.empty()) {
      ss << "<Account>" << rule.destination.account << "</Account>";
```

[↑ Back to docs](types_cc_docs.md)

### `action`

```
    return error::Error(
        "at least one of action (AbortIncompleteMultipartUpload, Expiration, "
        "NoncurrentVersionExpiration, Noncurre...
```

[↑ Back to docs](types_cc_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_cc_docs.md)

### `allow_quoted_record_delimiter`

```
    ss << "<CSV>";
    if (csv_input->allow_quoted_record_delimiter) {
      ss << "<AllowQuotedRecordDelimiter>true</AllowQuotedRecordDelimiter>";
```

[↑ Back to docs](types_cc_docs.md)

### `along`

```
      return error::Error(
          "ExpiredObjectDeleteMarker must not be provided along with Date and "
          "Days");
```

[↑ Back to docs](types_cc_docs.md)

### `amz`

```
    record.response_elements.content_length = j.value("content-length", "");
    record.response_elements.x_amz_request_id = j.value("x-amz-request-id...
```

[↑ Back to docs](types_cc_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](types_cc_docs.md)

### `and_operator`

```
      ss << "<Filter>";
      if (rule.filter.and_operator) {
        ss << "<And>";
```

[↑ Back to docs](types_cc_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](types_cc_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_cc_docs.md)

### `arn`

```
      record.s3.bucket.name = j_bucket.value("name", "");
      record.s3.bucket.arn = j_bucket.value("arn", "");
      if (j_bucket.contains("ownerId...
```

[↑ Back to docs](types_cc_docs.md)

### `auto`

```
  if (j_record.contains("requestParameters")) {
    auto& j = j_record["requestParameters"];
    record.request_parameters.principal_id = j.value("pri...
```

[↑ Back to docs](types_cc_docs.md)

### `aws`

```
  record.event_source = j_record.value("eventSource", "");
  record.aws_region = j_record.value("awsRegion", "");
  record.event_time = j_record.value...
```

[↑ Back to docs](types_cc_docs.md)

### `aws_region`

```
  record.event_source = j_record.value("eventSource", "");
  record.aws_region = j_record.value("awsRegion", "");
  record.event_time = j_record.value...
```

[↑ Back to docs](types_cc_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](types_cc_docs.md)

### `Bucket`

```
    ss << "<Destination>";
    ss << "<Bucket>" << rule.destination.bucket_arn << "</Bucket>";
    if (rule.destination.access_control_translation) {
```

[↑ Back to docs](types_cc_docs.md)

### `bool`

```
std::string ReplicationConfig::ToXML() const {
  auto status_xml = [](bool status) -> std::string {
    std::stringstream ss;
```

[↑ Back to docs](types_cc_docs.md)

### `bucket`

```
    record.s3.configuration_id = j_s3.value("configurationId", "");
    if (j_s3.contains("bucket")) {
      auto& j_bucket = j_s3["bucket"];
```

[↑ Back to docs](types_cc_docs.md)

### `bucket_arn`

```
    ss << "<Destination>";
    ss << "<Bucket>" << rule.destination.bucket_arn << "</Bucket>";
    if (rule.destination.access_control_translation) {
```

[↑ Back to docs](types_cc_docs.md)


## C

### `COMPLIANCE`

```
  if (str == "GOVERNANCE") return RetentionMode::kGovernance;
  if (str == "COMPLIANCE") return RetentionMode::kCompliance;

```

[↑ Back to docs](types_cc_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_cc_docs.md)

### `COPY`

```
Directive StringToDirective(std::string_view str) noexcept {
  if (str == "COPY") return Directive::kCopy;
  if (str == "REPLACE") return Directive::k...
```

[↑ Back to docs](types_cc_docs.md)

### `CSV`

```

    ss << "<CSV>";
    if (csv_input->allow_quoted_record_delimiter) {
```

[↑ Back to docs](types_cc_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](types_cc_docs.md)

### `CloudFunction`

```
  for (auto& config : cloud_func_config_list) {
    ss << "<CloudFunctionConfiguration>";
    ss << "<CloudFunction>" << config.cloud_func << "</Cloud...
```

[↑ Back to docs](types_cc_docs.md)

### `CloudFunctionConfiguration`

```
  for (auto& config : cloud_func_config_list) {
    ss << "<CloudFunctionConfiguration>";
    ss << "<CloudFunction>" << config.cloud_func << "</Cloud...
```

[↑ Back to docs](types_cc_docs.md)

### `Comments`

```
    if (csv_input->comments) {
      ss << "<Comments>" << csv_input->comments << "</Comments>";
    }
```

[↑ Back to docs](types_cc_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](types_cc_docs.md)

### `CompressionType`

```
    if (csv_input->compression_type != nullptr) {
      ss << "<CompressionType>"
         << CompressionTypeToString(*csv_input->compression_type)
```

[↑ Back to docs](types_cc_docs.md)

### `CompressionTypeToString`

```
      ss << "<CompressionType>"
         << CompressionTypeToString(*csv_input->compression_type)
         << "</CompressionType>";
```

[↑ Back to docs](types_cc_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](types_cc_docs.md)

### `cerr`

```

  std::cerr << "ABORT: Unknown retention mode. This should not happen."
            << std::endl;
```

[↑ Back to docs](types_cc_docs.md)

### `characters`

```
  if (id.length() > 255) {
    return error::Error("id must be exceed 255 characters");
  }
```

[↑ Back to docs](types_cc_docs.md)

### `cloud_func`

```

  for (auto& config : cloud_func_config_list) {
    ss << "<CloudFunctionConfiguration>";
```

[↑ Back to docs](types_cc_docs.md)

### `cloud_func_config_list`

```

  for (auto& config : cloud_func_config_list) {
    ss << "<CloudFunctionConfiguration>";
```

[↑ Back to docs](types_cc_docs.md)

### `comments`

```
    }
    if (csv_input->comments) {
      ss << "<Comments>" << csv_input->comments << "</Comments>";
```

[↑ Back to docs](types_cc_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_cc_docs.md)

### `compression_type`

```
  if (csv_input != nullptr) {
    if (csv_input->compression_type != nullptr) {
      ss << "<CompressionType>"
```

[↑ Back to docs](types_cc_docs.md)

### `config`

```
    record.s3.s3_schema_version = j_s3.value("s3SchemaVersion", "");
    record.s3.configuration_id = j_s3.value("configurationId", "");
    if (j_s3....
```

[↑ Back to docs](types_cc_docs.md)

### `configuration_id`

```
    record.s3.s3_schema_version = j_s3.value("s3SchemaVersion", "");
    record.s3.configuration_id = j_s3.value("configurationId", "");
    if (j_s3....
```

[↑ Back to docs](types_cc_docs.md)

### `const`

```

std::string SelectRequest::ToXML() const {
  std::stringstream ss;
```

[↑ Back to docs](types_cc_docs.md)

### `contains`

```
  record.event_name = j_record.value("eventName", "");
  if (j_record.contains("userIdentity")) {
    record.user_identity.principal_id =
```

[↑ Back to docs](types_cc_docs.md)

### `content`

```
    auto& j = j_record["responseElements"];
    record.response_elements.content_length = j.value("content-length", "");
    record.response_elements....
```

[↑ Back to docs](types_cc_docs.md)

### `content_length`

```
    auto& j = j_record["responseElements"];
    record.response_elements.content_length = j.value("content-length", "");
    record.response_elements....
```

[↑ Back to docs](types_cc_docs.md)

### `content_type`

```
      record.s3.object.etag = j_object.value("eTag", "");
      record.s3.object.content_type = j_object.value("contentType", "");
      record.s3.obj...
```

[↑ Back to docs](types_cc_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](types_cc_docs.md)

### `csv_input`

```

  if (csv_input != nullptr) {
    if (csv_input->compression_type != nullptr) {
```

[↑ Back to docs](types_cc_docs.md)

### `csv_output`

```

  if (csv_output != nullptr) {
    ss << "<CSV>";
```

[↑ Back to docs](types_cc_docs.md)


## D

### `Date`

```
      return error::Error(
          "ExpiredObjectDeleteMarker must not be provided along with Date and "
          "Days");
```

[↑ Back to docs](types_cc_docs.md)

### `Days`

```
          "ExpiredObjectDeleteMarker must not be provided along with Date and "
          "Days");
    }
```

[↑ Back to docs](types_cc_docs.md)

### `DaysAfterInitiation`

```
    if (rule.abort_incomplete_multipart_upload_days_after_initiation) {
      ss << "<AbortIncompleteMultipartUpload><DaysAfterInitiation>"
         <...
```

[↑ Back to docs](types_cc_docs.md)

### `DeleteMarkerReplication`

```
    if (rule.delete_marker_replication_status) {
      ss << "<DeleteMarkerReplication>"
         << status_xml(rule.delete_marker_replication_status....
```

[↑ Back to docs](types_cc_docs.md)

### `DeleteReplication`

```
    if (rule.delete_replication_status) {
      ss << "<DeleteReplication>"
         << status_xml(rule.delete_replication_status.Get())
```

[↑ Back to docs](types_cc_docs.md)

### `Destination`

```

    ss << "<Destination>";
    ss << "<Bucket>" << rule.destination.bucket_arn << "</Bucket>";
```

[↑ Back to docs](types_cc_docs.md)

### `Directive`

```

Directive StringToDirective(std::string_view str) noexcept {
  if (str == "COPY") return Directive::kCopy;
```

[↑ Back to docs](types_cc_docs.md)

### `Disabled`

```
    std::stringstream ss;
    ss << "<Status>" << (status ? "Enabled" : "Disabled") << "</Status>";
    return ss.str();
```

[↑ Back to docs](types_cc_docs.md)

### `date`

```

error::Error LifecycleRule::Validate() const {
  if (!abort_incomplete_multipart_upload_days_after_initiation &&
```

[↑ Back to docs](types_cc_docs.md)

### `days`

```
error::Error LifecycleRule::Validate() const {
  if (!abort_incomplete_multipart_upload_days_after_initiation &&
      !expiration_date && !expiration...
```

[↑ Back to docs](types_cc_docs.md)

### `delete_marker_replication_status`

```

    if (rule.delete_marker_replication_status) {
      ss << "<DeleteMarkerReplication>"
```

[↑ Back to docs](types_cc_docs.md)

### `delete_replication_status`

```

    if (rule.delete_replication_status) {
      ss << "<DeleteReplication>"
```

[↑ Back to docs](types_cc_docs.md)

### `deployment`

```
    record.response_elements.x_amz_request_id = j.value("x-amz-request-id", "");
    record.response_elements.x_minio_deployment_id =
        j.value(...
```

[↑ Back to docs](types_cc_docs.md)

### `destination`

```
    ss << "<Destination>";
    ss << "<Bucket>" << rule.destination.bucket_arn << "</Bucket>";
    if (rule.destination.access_control_translation) {
```

[↑ Back to docs](types_cc_docs.md)

### `directive`

```

  std::cerr << "ABORT: Unknown directive. This should not happen." << std::endl;
  std::terminate();
```

[↑ Back to docs](types_cc_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](types_cc_docs.md)

### `duration`

```
  if (IsRetentionModeValid(retention_mode)) {
    if (!(static_cast<bool>(retention_duration_days) ^
          static_cast<bool>(retention_duration_ye...
```

[↑ Back to docs](types_cc_docs.md)


## E

### `Enabled`

```
  if (request_progress) {
    ss << "<RequestProgress><Enabled>true</Enabled></RequestProgress>";
  }
```

[↑ Back to docs](types_cc_docs.md)

### `EncryptionConfiguration`

```
    if (rule.destination.encryption_config) {
      ss << "<EncryptionConfiguration>";
      if (!rule.destination.encryption_config.replica_kms_key_i...
```

[↑ Back to docs](types_cc_docs.md)

### `End`

```
    if (scan_end_range != nullptr) {
      ss << "<End>" << *scan_end_range << "</End>";
    }
```

[↑ Back to docs](types_cc_docs.md)

### `Error`

```

error::Error LifecycleRule::Validate() const {
  if (!abort_incomplete_multipart_upload_days_after_initiation &&
```

[↑ Back to docs](types_cc_docs.md)

### `Event`

```
    ss << "<CloudFunction>" << config.cloud_func << "</CloudFunction>";
    for (auto& event : config.events) ss << "<Event>" << event << "</Event>";
...
```

[↑ Back to docs](types_cc_docs.md)

### `EventThreshold`

```
    if (rule.destination.metrics) {
      ss << "<Metrics>" << "<EventThreshold>";
      if (rule.destination.metrics.event_threshold_minutes > 0) {
```

[↑ Back to docs](types_cc_docs.md)

### `ExistingObjectReplication`

```
    if (rule.existing_object_replication_status) {
      ss << "<ExistingObjectReplication>"
         << status_xml(rule.existing_object_replication_s...
```

[↑ Back to docs](types_cc_docs.md)

### `Expiration`

```
    return error::Error(
        "at least one of action (AbortIncompleteMultipartUpload, Expiration, "
        "NoncurrentVersionExpiration, Noncurre...
```

[↑ Back to docs](types_cc_docs.md)

### `ExpiredObjectDeleteMarker`

```
      return error::Error(
          "ExpiredObjectDeleteMarker must not be provided along with Date and "
          "Days");
```

[↑ Back to docs](types_cc_docs.md)

### `Expression`

```

  ss << "<Expression>" << expr << "</Expression>";
  ss << "<ExpressionType>SQL</ExpressionType>";
```

[↑ Back to docs](types_cc_docs.md)

### `ExpressionType`

```
  ss << "<Expression>" << expr << "</Expression>";
  ss << "<ExpressionType>SQL</ExpressionType>";

```

[↑ Back to docs](types_cc_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_cc_docs.md)

### `else`

```
    }
  } else if (expiration_date && expiration_days) {
    return error::Error("only one of date or days of expiration must be set");
```

[↑ Back to docs](types_cc_docs.md)

### `empty`

```
    for (auto& event : config.events) ss << "<Event>" << event << "</Event>";
    if (!config.id.empty()) ss << "<Id>" << config.id << "</Id>";
    if...
```

[↑ Back to docs](types_cc_docs.md)

### `encryption_config`

```
    }
    if (rule.destination.encryption_config) {
      ss << "<EncryptionConfiguration>";
```

[↑ Back to docs](types_cc_docs.md)

### `endl`

```
  std::cerr << "ABORT: Unknown retention mode. This should not happen."
            << std::endl;
  std::terminate();
```

[↑ Back to docs](types_cc_docs.md)

### `endpoint`

```
        j.value("x-minio-deployment-id", "");
    record.response_elements.x_minio_origin_endpoint =
        j.value("x-minio-origin-endpoint", "");
```

[↑ Back to docs](types_cc_docs.md)

### `error`

```

#include "miniocpp/error.h"

```

[↑ Back to docs](types_cc_docs.md)

### `etag`

```
      record.s3.object.size = j_object.value("size", size_t(0));
      record.s3.object.etag = j_object.value("eTag", "");
      record.s3.object.cont...
```

[↑ Back to docs](types_cc_docs.md)

### `event`

```

  record.event_version = j_record.value("eventVersion", "");
  record.event_source = j_record.value("eventSource", "");
```

[↑ Back to docs](types_cc_docs.md)

### `event_name`

```
  record.event_time = j_record.value("eventTime", "");
  record.event_name = j_record.value("eventName", "");
  if (j_record.contains("userIdentity"))...
```

[↑ Back to docs](types_cc_docs.md)

### `event_source`

```
  record.event_version = j_record.value("eventVersion", "");
  record.event_source = j_record.value("eventSource", "");
  record.aws_region = j_record...
```

[↑ Back to docs](types_cc_docs.md)

### `event_threshold_minutes`

```
      ss << "<Metrics>" << "<EventThreshold>";
      if (rule.destination.metrics.event_threshold_minutes > 0) {
        ss << minutes_xml(rule.destin...
```

[↑ Back to docs](types_cc_docs.md)

### `event_time`

```
  record.aws_region = j_record.value("awsRegion", "");
  record.event_time = j_record.value("eventTime", "");
  record.event_name = j_record.value("ev...
```

[↑ Back to docs](types_cc_docs.md)

### `event_version`

```

  record.event_version = j_record.value("eventVersion", "");
  record.event_source = j_record.value("eventSource", "");
```

[↑ Back to docs](types_cc_docs.md)

### `events`

```
    ss << "<CloudFunction>" << config.cloud_func << "</CloudFunction>";
    for (auto& event : config.events) ss << "<Event>" << event << "</Event>";
...
```

[↑ Back to docs](types_cc_docs.md)

### `exceed`

```
  if (id.length() > 255) {
    return error::Error("id must be exceed 255 characters");
  }
```

[↑ Back to docs](types_cc_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_cc_docs.md)

### `exception`

```

#include <exception>
#include <iosfwd>
```

[↑ Back to docs](types_cc_docs.md)

### `existing_object_replication_status`

```

    if (rule.existing_object_replication_status) {
      ss << "<ExistingObjectReplication>"
```

[↑ Back to docs](types_cc_docs.md)

### `expiration`

```
  if (!abort_incomplete_multipart_upload_days_after_initiation &&
      !expiration_date && !expiration_days &&
      !expiration_expired_object_delet...
```

[↑ Back to docs](types_cc_docs.md)

### `expiration_date`

```
  if (!abort_incomplete_multipart_upload_days_after_initiation &&
      !expiration_date && !expiration_days &&
      !expiration_expired_object_delet...
```

[↑ Back to docs](types_cc_docs.md)

### `expiration_days`

```
  if (!abort_incomplete_multipart_upload_days_after_initiation &&
      !expiration_date && !expiration_days &&
      !expiration_expired_object_delet...
```

[↑ Back to docs](types_cc_docs.md)

### `expiration_expired_object_delete_marker`

```
      !expiration_date && !expiration_days &&
      !expiration_expired_object_delete_marker &&
      !noncurrent_version_expiration_noncurrent_days &...
```

[↑ Back to docs](types_cc_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_cc_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_cc_docs.md)


## F

### `FieldDelimiter`

```
    if (csv_input->field_delimiter) {
      ss << "<FieldDelimiter>" << csv_input->field_delimiter
         << "</FieldDelimiter>";
```

[↑ Back to docs](types_cc_docs.md)

### `FileHeaderInfo`

```
    if (csv_input->file_header_info != nullptr) {
      ss << "<FileHeaderInfo>"
         << FileHeaderInfoToString(*csv_input->file_header_info)
```

[↑ Back to docs](types_cc_docs.md)

### `FileHeaderInfoToString`

```
      ss << "<FileHeaderInfo>"
         << FileHeaderInfoToString(*csv_input->file_header_info)
         << "</FileHeaderInfo>";
```

[↑ Back to docs](types_cc_docs.md)

### `Filter`

```
    if (config.prefix_filter_rule || config.suffix_filter_rule) {
      ss << "<Filter><S3Key>";
      if (config.prefix_filter_rule) {
```

[↑ Back to docs](types_cc_docs.md)

### `FilterRule`

```
      if (config.prefix_filter_rule) {
        ss << "<FilterRule><Name>prefix</Name>";
        ss << "<Value>" << config.prefix_filter_rule.Value()
```

[↑ Back to docs](types_cc_docs.md)

### `field_delimiter`

```
    }
    if (csv_input->field_delimiter) {
      ss << "<FieldDelimiter>" << csv_input->field_delimiter
```

[↑ Back to docs](types_cc_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_cc_docs.md)

### `file_header_info`

```
    }
    if (csv_input->file_header_info != nullptr) {
      ss << "<FileHeaderInfo>"
```

[↑ Back to docs](types_cc_docs.md)

### `filter`

```
    if (!config.id.empty()) ss << "<Id>" << config.id << "</Id>";
    if (config.prefix_filter_rule || config.suffix_filter_rule) {
      ss << "<Filt...
```

[↑ Back to docs](types_cc_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](types_cc_docs.md)


## G

### `GOVERNANCE`

```
RetentionMode StringToRetentionMode(std::string_view str) noexcept {
  if (str == "GOVERNANCE") return RetentionMode::kGovernance;
  if (str == "COMPL...
```

[↑ Back to docs](types_cc_docs.md)

### `Get`

```
      ss << "<DeleteMarkerReplication>"
         << status_xml(rule.delete_marker_replication_status.Get())
         << "</DeleteMarkerReplication>";
```

[↑ Back to docs](types_cc_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](types_cc_docs.md)


## H

### `happen`

```

  std::cerr << "ABORT: Unknown retention mode. This should not happen."
            << std::endl;
```

[↑ Back to docs](types_cc_docs.md)

### `here`

```

  return RetentionMode::kGovernance;  // never reaches here.
}
```

[↑ Back to docs](types_cc_docs.md)

### `hold`

```

  std::cerr << "ABORT: Unknown legal hold. This should not happen."
            << std::endl;
```

[↑ Back to docs](types_cc_docs.md)

### `host`

```
    auto& j_source = j_record["source"];
    record.source.host = j_source.value("host", "");
    record.source.port = j_source.value("port", "");
```

[↑ Back to docs](types_cc_docs.md)

### `hpp`

```
#include <iostream>
#include <nlohmann/json.hpp>
#include <ostream>
```

[↑ Back to docs](types_cc_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](types_cc_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](types_cc_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](types_cc_docs.md)

### `InputSerialization`

```

  ss << "<InputSerialization>";

```

[↑ Back to docs](types_cc_docs.md)

### `IsRetentionModeValid`

```
error::Error ObjectLockConfig::Validate() const {
  if (IsRetentionModeValid(retention_mode)) {
    if (!(static_cast<bool>(retention_duration_days) ^
```

[↑ Back to docs](types_cc_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_cc_docs.md)

### `include`

```

#include "miniocpp/types.h"

```

[↑ Back to docs](types_cc_docs.md)

### `int`

```
        j.value("x-minio-deployment-id", "");
    record.response_elements.x_minio_origin_endpoint =
        j.value("x-minio-origin-endpoint", "");
```

[↑ Back to docs](types_cc_docs.md)

### `iosfwd`

```
#include <exception>
#include <iosfwd>
#include <iostream>
```

[↑ Back to docs](types_cc_docs.md)

### `iostream`

```
#include <iosfwd>
#include <iostream>
#include <nlohmann/json.hpp>
```

[↑ Back to docs](types_cc_docs.md)

### `items`

```
      if (j_object.contains("userMetadata")) {
        for (auto& j : j_object["userMetadata"].items()) {
          record.s3.object.user_metadata[j.k...
```

[↑ Back to docs](types_cc_docs.md)


## J

### `JSON`

```

    ss << "<JSON>";
    if (json_input->json_type != nullptr) {
```

[↑ Back to docs](types_cc_docs.md)

### `JsonTypeToString`

```
    if (json_input->json_type != nullptr) {
      ss << "<Type>" << JsonTypeToString(*json_input->json_type) << "</Type>";
    }
```

[↑ Back to docs](types_cc_docs.md)

### `j_bucket`

```
    if (j_s3.contains("bucket")) {
      auto& j_bucket = j_s3["bucket"];
      record.s3.bucket.name = j_bucket.value("name", "");
```

[↑ Back to docs](types_cc_docs.md)

### `j_object`

```
    if (j_s3.contains("object")) {
      auto& j_object = j_s3["object"];
      record.s3.object.key = j_object.value("key", "");
```

[↑ Back to docs](types_cc_docs.md)

### `j_record`

```

NotificationRecord NotificationRecord::ParseJSON(nlohmann::json j_record) {
  NotificationRecord record;
```

[↑ Back to docs](types_cc_docs.md)

### `j_s3`

```
  if (j_record.contains("s3")) {
    auto& j_s3 = j_record["s3"];
    record.s3.s3_schema_version = j_s3.value("s3SchemaVersion", "");
```

[↑ Back to docs](types_cc_docs.md)

### `j_source`

```
  if (j_record.contains("source")) {
    auto& j_source = j_record["source"];
    record.source.host = j_source.value("host", "");
```

[↑ Back to docs](types_cc_docs.md)

### `json`

```
#include <iostream>
#include <nlohmann/json.hpp>
#include <ostream>
```

[↑ Back to docs](types_cc_docs.md)

### `json_input`

```

  if (json_input != nullptr) {
    if (json_input->compression_type != nullptr) {
```

[↑ Back to docs](types_cc_docs.md)

### `json_output`

```

  if (json_output != nullptr) {
    ss << "<JSON>";
```

[↑ Back to docs](types_cc_docs.md)

### `json_type`

```
    ss << "<JSON>";
    if (json_input->json_type != nullptr) {
      ss << "<Type>" << JsonTypeToString(*json_input->json_type) << "</Type>";
```

[↑ Back to docs](types_cc_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_cc_docs.md)

### `Key`

```
    if (config.prefix_filter_rule || config.suffix_filter_rule) {
      ss << "<Filter><S3Key>";
      if (config.prefix_filter_rule) {
```

[↑ Back to docs](types_cc_docs.md)

### `Kms`

```
      if (!rule.destination.encryption_config.replica_kms_key_id.empty()) {
        ss << "<ReplicaKmsKeyID>"
           << rule.destination.encryptio...
```

[↑ Back to docs](types_cc_docs.md)

### `key`

```
      auto& j_object = j_s3["object"];
      record.s3.object.key = j_object.value("key", "");
      record.s3.object.size = j_object.value("size", si...
```

[↑ Back to docs](types_cc_docs.md)

### `kms`

```
      ss << "<EncryptionConfiguration>";
      if (!rule.destination.encryption_config.replica_kms_key_id.empty()) {
        ss << "<ReplicaKmsKeyID>"
```

[↑ Back to docs](types_cc_docs.md)

### `kms_master_key_id`

```
  config.sse_algorithm = "aws:kms";
  config.kms_master_key_id = masterkeyid;
  return config;
```

[↑ Back to docs](types_cc_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](types_cc_docs.md)

### `LegalHold`

```

LegalHold StringToLegalHold(std::string_view str) noexcept {
  if (str == "ON") return LegalHold::kOn;
```

[↑ Back to docs](types_cc_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](types_cc_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_cc_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_cc_docs.md)

### `LifecycleConfig`

```

std::string LifecycleConfig::ToXML() const {
  std::stringstream ss;
```

[↑ Back to docs](types_cc_docs.md)

### `LifecycleConfiguration`

```

  ss << "<LifecycleConfiguration>";

```

[↑ Back to docs](types_cc_docs.md)

### `LifecycleRule`

```

error::Error LifecycleRule::Validate() const {
  if (!abort_incomplete_multipart_upload_days_after_initiation &&
```

[↑ Back to docs](types_cc_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](types_cc_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_cc_docs.md)

### `least`

```
    return error::Error(
        "at least one of action (AbortIncompleteMultipartUpload, Expiration, "
        "NoncurrentVersionExpiration, Noncurre...
```

[↑ Back to docs](types_cc_docs.md)

### `legal`

```

  std::cerr << "ABORT: Unknown legal hold. This should not happen."
            << std::endl;
```

[↑ Back to docs](types_cc_docs.md)

### `length`

```
    auto& j = j_record["responseElements"];
    record.response_elements.content_length = j.value("content-length", "");
    record.response_elements....
```

[↑ Back to docs](types_cc_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](types_cc_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](types_cc_docs.md)


## M

### `Metrics`

```
    if (rule.destination.metrics) {
      ss << "<Metrics>" << "<EventThreshold>";
      if (rule.destination.metrics.event_threshold_minutes > 0) {
```

[↑ Back to docs](types_cc_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](types_cc_docs.md)

### `Minutes`

```
    std::stringstream ss;
    ss << "<Minutes>" << std::to_string(minutes) << "</Minutes>";
    return ss.str();
```

[↑ Back to docs](types_cc_docs.md)

### `masterkeyid`

```

SseConfig SseConfig::Kms(std::string masterkeyid) {
  SseConfig config;
```

[↑ Back to docs](types_cc_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_cc_docs.md)

### `metrics`

```
    }
    if (rule.destination.metrics) {
      ss << "<Metrics>" << "<EventThreshold>";
```

[↑ Back to docs](types_cc_docs.md)

### `minio`

```

#include "miniocpp/types.h"

```

[↑ Back to docs](types_cc_docs.md)

### `miniocpp`

```

#include "miniocpp/types.h"

```

[↑ Back to docs](types_cc_docs.md)

### `minutes`

```

  auto minutes_xml = [](unsigned int minutes) -> std::string {
    std::stringstream ss;
```

[↑ Back to docs](types_cc_docs.md)

### `minutes_xml`

```

  auto minutes_xml = [](unsigned int minutes) -> std::string {
    std::stringstream ss;
```

[↑ Back to docs](types_cc_docs.md)

### `mode`

```

  std::cerr << "ABORT: Unknown retention mode. This should not happen."
            << std::endl;
```

[↑ Back to docs](types_cc_docs.md)

### `must`

```
        "NoncurrentVersionExpiration, NoncurrentVersionTransition or "
        "Transition) must be "
        "specified in a rule");
```

[↑ Back to docs](types_cc_docs.md)


## N

### `Name`

```
  record.event_time = j_record.value("eventTime", "");
  record.event_name = j_record.value("eventName", "");
  if (j_record.contains("userIdentity"))...
```

[↑ Back to docs](types_cc_docs.md)

### `NoncurrentDays`

```
    if (rule.noncurrent_version_expiration_noncurrent_days) {
      ss << "<NoncurrentVersionExpiration><NoncurrentDays>"
         << rule.noncurrent_...
```

[↑ Back to docs](types_cc_docs.md)

### `NoncurrentVersionExpiration`

```
        "at least one of action (AbortIncompleteMultipartUpload, Expiration, "
        "NoncurrentVersionExpiration, NoncurrentVersionTransition or "
...
```

[↑ Back to docs](types_cc_docs.md)

### `NoncurrentVersionTransition`

```
        "at least one of action (AbortIncompleteMultipartUpload, Expiration, "
        "NoncurrentVersionExpiration, NoncurrentVersionTransition or "
...
```

[↑ Back to docs](types_cc_docs.md)

### `NotificationConfig`

```

std::string NotificationConfig::ToXML() const {
  std::stringstream ss;
```

[↑ Back to docs](types_cc_docs.md)

### `NotificationConfiguration`

```
  std::stringstream ss;
  ss << "<NotificationConfiguration>";

```

[↑ Back to docs](types_cc_docs.md)

### `NotificationRecord`

```

NotificationRecord NotificationRecord::ParseJSON(nlohmann::json j_record) {
  NotificationRecord record;
```

[↑ Back to docs](types_cc_docs.md)

### `name`

```

namespace minio::s3 {

```

[↑ Back to docs](types_cc_docs.md)

### `namespace`

```

namespace minio::s3 {

```

[↑ Back to docs](types_cc_docs.md)

### `never`

```

  return RetentionMode::kGovernance;  // never reaches here.
}
```

[↑ Back to docs](types_cc_docs.md)

### `nlohmann`

```
#include <iostream>
#include <nlohmann/json.hpp>
#include <ostream>
```

[↑ Back to docs](types_cc_docs.md)

### `noexcept`

```

RetentionMode StringToRetentionMode(std::string_view str) noexcept {
  if (str == "GOVERNANCE") return RetentionMode::kGovernance;
```

[↑ Back to docs](types_cc_docs.md)

### `noncurrent_version_expiration_noncurrent_days`

```
      !expiration_expired_object_delete_marker &&
      !noncurrent_version_expiration_noncurrent_days &&
      noncurrent_version_transition_storage_...
```

[↑ Back to docs](types_cc_docs.md)

### `noncurrent_version_transition_noncurrent_days`

```

    if (rule.noncurrent_version_transition_noncurrent_days ||
        !rule.noncurrent_version_transition_storage_class.empty()) {
```

[↑ Back to docs](types_cc_docs.md)

### `noncurrent_version_transition_storage_class`

```
      !noncurrent_version_expiration_noncurrent_days &&
      noncurrent_version_transition_storage_class.empty() && !transition_date &&
      !transi...
```

[↑ Back to docs](types_cc_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_cc_docs.md)

### `nullptr`

```

  if (csv_input != nullptr) {
    if (csv_input->compression_type != nullptr) {
```

[↑ Back to docs](types_cc_docs.md)


## O

### `OFF`

```
  if (str == "ON") return LegalHold::kOn;
  if (str == "OFF") return LegalHold::kOff;

```

[↑ Back to docs](types_cc_docs.md)

### `ObjectLockConfig`

```

error::Error ObjectLockConfig::Validate() const {
  if (IsRetentionModeValid(retention_mode)) {
```

[↑ Back to docs](types_cc_docs.md)

### `OutputSerialization`

```

  ss << "<OutputSerialization>";

```

[↑ Back to docs](types_cc_docs.md)

### `Owner`

```
    if (rule.destination.access_control_translation) {
      ss << "<AccessControlTranslation><Owner>"
         << rule.destination.access_control_tra...
```

[↑ Back to docs](types_cc_docs.md)

### `object`

```
    }
    if (j_s3.contains("object")) {
      auto& j_object = j_s3["object"];
```

[↑ Back to docs](types_cc_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](types_cc_docs.md)

### `one`

```
    return error::Error(
        "at least one of action (AbortIncompleteMultipartUpload, Expiration, "
        "NoncurrentVersionExpiration, Noncurre...
```

[↑ Back to docs](types_cc_docs.md)

### `only`

```
  } else if (expiration_date && expiration_days) {
    return error::Error("only one of date or days of expiration must be set");
  }
```

[↑ Back to docs](types_cc_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](types_cc_docs.md)

### `origin`

```
        j.value("x-minio-deployment-id", "");
    record.response_elements.x_minio_origin_endpoint =
        j.value("x-minio-origin-endpoint", "");
```

[↑ Back to docs](types_cc_docs.md)

### `ostream`

```
#include <iosfwd>
#include <iostream>
#include <nlohmann/json.hpp>
```

[↑ Back to docs](types_cc_docs.md)

### `owner`

```
      record.s3.bucket.arn = j_bucket.value("arn", "");
      if (j_bucket.contains("ownerIdentity")) {
        record.s3.bucket.owner_identity.princi...
```

[↑ Back to docs](types_cc_docs.md)

### `owner_identity`

```
      if (j_bucket.contains("ownerIdentity")) {
        record.s3.bucket.owner_identity.principal_id =
            j_bucket["ownerIdentity"].value("pr...
```

[↑ Back to docs](types_cc_docs.md)


## P

### `Parquet`

```

  if (parquet_input != nullptr) ss << "<Parquet></Parquet>";

```

[↑ Back to docs](types_cc_docs.md)

### `ParseJSON`

```

NotificationRecord NotificationRecord::ParseJSON(nlohmann::json j_record) {
  NotificationRecord record;
```

[↑ Back to docs](types_cc_docs.md)

### `Prefix`

```
    std::stringstream ss;
    ss << "<Prefix>" << prefix << "</Prefix>";
    return ss.str();
```

[↑ Back to docs](types_cc_docs.md)

### `Priority`

```
    if (rule.priority) {
      ss << "<Priority>" << rule.priority << "</Priority>";
    }
```

[↑ Back to docs](types_cc_docs.md)

### `parquet_input`

```

  if (parquet_input != nullptr) ss << "<Parquet></Parquet>";

```

[↑ Back to docs](types_cc_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](types_cc_docs.md)

### `port`

```
    record.source.host = j_source.value("host", "");
    record.source.port = j_source.value("port", "");
    record.source.user_agent = j_source.valu...
```

[↑ Back to docs](types_cc_docs.md)

### `prefix`

```
    if (!config.id.empty()) ss << "<Id>" << config.id << "</Id>";
    if (config.prefix_filter_rule || config.suffix_filter_rule) {
      ss << "<Filt...
```

[↑ Back to docs](types_cc_docs.md)

### `prefix_filter_rule`

```
    if (!config.id.empty()) ss << "<Id>" << config.id << "</Id>";
    if (config.prefix_filter_rule || config.suffix_filter_rule) {
      ss << "<Filt...
```

[↑ Back to docs](types_cc_docs.md)

### `prefix_xml`

```

  auto prefix_xml = [](std::string prefix) -> std::string {
    std::stringstream ss;
```

[↑ Back to docs](types_cc_docs.md)

### `principal_id`

```
  if (j_record.contains("userIdentity")) {
    record.user_identity.principal_id =
        j_record["userIdentity"].value("principalId", "");
```

[↑ Back to docs](types_cc_docs.md)

### `priority`

```

    if (rule.priority) {
      ss << "<Priority>" << rule.priority << "</Priority>";
```

[↑ Back to docs](types_cc_docs.md)

### `provided`

```
  if (!filter) {
    return error::Error("valid filter must be provided");
  }
```

[↑ Back to docs](types_cc_docs.md)


## Q

### `Queue`

```
  for (auto& config : queue_config_list) {
    ss << "<QueueConfiguration>";
    ss << "<Queue>" << config.queue << "</Queue>";
```

[↑ Back to docs](types_cc_docs.md)

### `QueueConfiguration`

```
  for (auto& config : queue_config_list) {
    ss << "<QueueConfiguration>";
    ss << "<Queue>" << config.queue << "</Queue>";
```

[↑ Back to docs](types_cc_docs.md)

### `QuoteCharacter`

```
    if (csv_input->quote_character) {
      ss << "<QuoteCharacter>" << csv_input->quote_character
         << "</QuoteCharacter>";
```

[↑ Back to docs](types_cc_docs.md)

### `QuoteEscapeCharacter`

```
    if (csv_output->quote_escape_character) {
      ss << "<QuoteEscapeCharacter>" << csv_output->quote_escape_character
         << "</QuoteEscapeCha...
```

[↑ Back to docs](types_cc_docs.md)

### `QuoteFields`

```
    if (csv_output->quote_fields != nullptr) {
      ss << "<QuoteFields>" << QuoteFieldsToString(*csv_output->quote_fields)
         << "</QuoteField...
```

[↑ Back to docs](types_cc_docs.md)

### `QuoteFieldsToString`

```
    if (csv_output->quote_fields != nullptr) {
      ss << "<QuoteFields>" << QuoteFieldsToString(*csv_output->quote_fields)
         << "</QuoteField...
```

[↑ Back to docs](types_cc_docs.md)

### `queue`

```

  for (auto& config : queue_config_list) {
    ss << "<QueueConfiguration>";
```

[↑ Back to docs](types_cc_docs.md)

### `queue_config_list`

```

  for (auto& config : queue_config_list) {
    ss << "<QueueConfiguration>";
```

[↑ Back to docs](types_cc_docs.md)

### `quote_character`

```
    }
    if (csv_input->quote_character) {
      ss << "<QuoteCharacter>" << csv_input->quote_character
```

[↑ Back to docs](types_cc_docs.md)

### `quote_escape_character`

```
    }
    if (csv_output->quote_escape_character) {
      ss << "<QuoteEscapeCharacter>" << csv_output->quote_escape_character
```

[↑ Back to docs](types_cc_docs.md)

### `quote_fields`

```
    }
    if (csv_output->quote_fields != nullptr) {
      ss << "<QuoteFields>" << QuoteFieldsToString(*csv_output->quote_fields)
```

[↑ Back to docs](types_cc_docs.md)


## R

### `REPLACE`

```
  if (str == "COPY") return Directive::kCopy;
  if (str == "REPLACE") return Directive::kReplace;

```

[↑ Back to docs](types_cc_docs.md)

### `RecordDelimiter`

```
    if (csv_input->allow_quoted_record_delimiter) {
      ss << "<AllowQuotedRecordDelimiter>true</AllowQuotedRecordDelimiter>";
    }
```

[↑ Back to docs](types_cc_docs.md)

### `ReplicaKmsKeyID`

```
      if (!rule.destination.encryption_config.replica_kms_key_id.empty()) {
        ss << "<ReplicaKmsKeyID>"
           << rule.destination.encryptio...
```

[↑ Back to docs](types_cc_docs.md)

### `ReplicationConfig`

```

std::string ReplicationConfig::ToXML() const {
  auto status_xml = [](bool status) -> std::string {
```

[↑ Back to docs](types_cc_docs.md)

### `ReplicationConfiguration`

```
  std::stringstream ss;
  ss << "<ReplicationConfiguration>";
  if (!role.empty()) ss << "<Role>" << role << "</Role>";
```

[↑ Back to docs](types_cc_docs.md)

### `ReplicationTime`

```
    if (rule.destination.replication_time) {
      ss << "<ReplicationTime>" << "<Time>";
      if (rule.destination.replication_time.time_minutes > 0...
```

[↑ Back to docs](types_cc_docs.md)

### `RequestProgress`

```
  if (request_progress) {
    ss << "<RequestProgress><Enabled>true</Enabled></RequestProgress>";
  }
```

[↑ Back to docs](types_cc_docs.md)

### `RetentionMode`

```

RetentionMode StringToRetentionMode(std::string_view str) noexcept {
  if (str == "GOVERNANCE") return RetentionMode::kGovernance;
```

[↑ Back to docs](types_cc_docs.md)

### `Role`

```
  ss << "<ReplicationConfiguration>";
  if (!role.empty()) ss << "<Role>" << role << "</Role>";
  for (auto& rule : rules) {
```

[↑ Back to docs](types_cc_docs.md)

### `Rule`

```
      if (config.prefix_filter_rule) {
        ss << "<FilterRule><Name>prefix</Name>";
        ss << "<Value>" << config.prefix_filter_rule.Value()
```

[↑ Back to docs](types_cc_docs.md)

### `reaches`

```

  return RetentionMode::kGovernance;  // never reaches here.
}
```

[↑ Back to docs](types_cc_docs.md)

### `record`

```
    ss << "<CSV>";
    if (csv_input->allow_quoted_record_delimiter) {
      ss << "<AllowQuotedRecordDelimiter>true</AllowQuotedRecordDelimiter>";
```

[↑ Back to docs](types_cc_docs.md)

### `record_delimiter`

```
    ss << "<CSV>";
    if (csv_input->allow_quoted_record_delimiter) {
      ss << "<AllowQuotedRecordDelimiter>true</AllowQuotedRecordDelimiter>";
```

[↑ Back to docs](types_cc_docs.md)

### `region`

```
  record.event_source = j_record.value("eventSource", "");
  record.aws_region = j_record.value("awsRegion", "");
  record.event_time = j_record.value...
```

[↑ Back to docs](types_cc_docs.md)

### `replica_kms_key_id`

```
      ss << "<EncryptionConfiguration>";
      if (!rule.destination.encryption_config.replica_kms_key_id.empty()) {
        ss << "<ReplicaKmsKeyID>"
```

[↑ Back to docs](types_cc_docs.md)

### `replication_time`

```
    }
    if (rule.destination.replication_time) {
      ss << "<ReplicationTime>" << "<Time>";
```

[↑ Back to docs](types_cc_docs.md)

### `request`

```

  if (request_progress) {
    ss << "<RequestProgress><Enabled>true</Enabled></RequestProgress>";
```

[↑ Back to docs](types_cc_docs.md)

### `request_parameters`

```
    auto& j = j_record["requestParameters"];
    record.request_parameters.principal_id = j.value("principalId", "");
    record.request_parameters.re...
```

[↑ Back to docs](types_cc_docs.md)

### `request_progress`

```

  if (request_progress) {
    ss << "<RequestProgress><Enabled>true</Enabled></RequestProgress>";
```

[↑ Back to docs](types_cc_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_cc_docs.md)

### `response_elements`

```
    auto& j = j_record["responseElements"];
    record.response_elements.content_length = j.value("content-length", "");
    record.response_elements....
```

[↑ Back to docs](types_cc_docs.md)

### `retention`

```

  std::cerr << "ABORT: Unknown retention mode. This should not happen."
            << std::endl;
```

[↑ Back to docs](types_cc_docs.md)

### `retention_duration_days`

```
  if (IsRetentionModeValid(retention_mode)) {
    if (!(static_cast<bool>(retention_duration_days) ^
          static_cast<bool>(retention_duration_ye...
```

[↑ Back to docs](types_cc_docs.md)

### `retention_duration_years`

```
    if (!(static_cast<bool>(retention_duration_days) ^
          static_cast<bool>(retention_duration_years))) {
      return error::Error(
```

[↑ Back to docs](types_cc_docs.md)

### `retention_mode`

```
error::Error ObjectLockConfig::Validate() const {
  if (IsRetentionModeValid(retention_mode)) {
    if (!(static_cast<bool>(retention_duration_days) ^
```

[↑ Back to docs](types_cc_docs.md)

### `return`

```
RetentionMode StringToRetentionMode(std::string_view str) noexcept {
  if (str == "GOVERNANCE") return RetentionMode::kGovernance;
  if (str == "COMPL...
```

[↑ Back to docs](types_cc_docs.md)

### `role`

```
  ss << "<ReplicationConfiguration>";
  if (!role.empty()) ss << "<Role>" << role << "</Role>";
  for (auto& rule : rules) {
```

[↑ Back to docs](types_cc_docs.md)

### `rule`

```
    if (!config.id.empty()) ss << "<Id>" << config.id << "</Id>";
    if (config.prefix_filter_rule || config.suffix_filter_rule) {
      ss << "<Filt...
```

[↑ Back to docs](types_cc_docs.md)

### `rules`

```
  if (!role.empty()) ss << "<Role>" << role << "</Role>";
  for (auto& rule : rules) {
    ss << "<Rule>";
```

[↑ Back to docs](types_cc_docs.md)


## S

### `S3Key`

```
    if (config.prefix_filter_rule || config.suffix_filter_rule) {
      ss << "<Filter><S3Key>";
      if (config.prefix_filter_rule) {
```

[↑ Back to docs](types_cc_docs.md)

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](types_cc_docs.md)

### `SQL`

```
  ss << "<Expression>" << expr << "</Expression>";
  ss << "<ExpressionType>SQL</ExpressionType>";

```

[↑ Back to docs](types_cc_docs.md)

### `SUCCESS`

```

  return error::SUCCESS;
}
```

[↑ Back to docs](types_cc_docs.md)

### `ScanRange`

```
  if (scan_start_range != nullptr || scan_end_range != nullptr) {
    ss << "<ScanRange>";
    if (scan_start_range != nullptr) {
```

[↑ Back to docs](types_cc_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](types_cc_docs.md)

### `SelectObjectContentRequest`

```
  std::stringstream ss;
  ss << "<SelectObjectContentRequest>";

```

[↑ Back to docs](types_cc_docs.md)

### `SelectRequest`

```

std::string SelectRequest::ToXML() const {
  std::stringstream ss;
```

[↑ Back to docs](types_cc_docs.md)

### `SourceSelectionCriteria`

```
    if (rule.source_selection_criteria) {
      ss << "<SourceSelectionCriteria>";
      if (rule.source_selection_criteria.sse_kms_encrypted_objects_...
```

[↑ Back to docs](types_cc_docs.md)

### `SseConfig`

```

SseConfig SseConfig::S3() {
  SseConfig config;
```

[↑ Back to docs](types_cc_docs.md)

### `SseKmsEncryptedObjects`

```
      if (rule.source_selection_criteria.sse_kms_encrypted_objects_status) {
        ss << "<SseKmsEncryptedObjects>"
           << status_xml(rule.so...
```

[↑ Back to docs](types_cc_docs.md)

### `Start`

```
    if (scan_start_range != nullptr) {
      ss << "<Start>" << *scan_start_range << "</Start>";
    }
```

[↑ Back to docs](types_cc_docs.md)

### `Status`

```
    std::stringstream ss;
    ss << "<Status>" << (status ? "Enabled" : "Disabled") << "</Status>";
    return ss.str();
```

[↑ Back to docs](types_cc_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](types_cc_docs.md)

### `StorageClass`

```
    if (!rule.destination.storage_class.empty()) {
      ss << "<StorageClass>" << rule.destination.storage_class
         << "</StorageClass>";
```

[↑ Back to docs](types_cc_docs.md)

### `StringToDirective`

```

Directive StringToDirective(std::string_view str) noexcept {
  if (str == "COPY") return Directive::kCopy;
```

[↑ Back to docs](types_cc_docs.md)

### `StringToLegalHold`

```

LegalHold StringToLegalHold(std::string_view str) noexcept {
  if (str == "ON") return LegalHold::kOn;
```

[↑ Back to docs](types_cc_docs.md)

### `StringToRetentionMode`

```

RetentionMode StringToRetentionMode(std::string_view str) noexcept {
  if (str == "GOVERNANCE") return RetentionMode::kGovernance;
```

[↑ Back to docs](types_cc_docs.md)

### `s3_schema_version`

```
    auto& j_s3 = j_record["s3"];
    record.s3.s3_schema_version = j_s3.value("s3SchemaVersion", "");
    record.s3.configuration_id = j_s3.value("con...
```

[↑ Back to docs](types_cc_docs.md)

### `scan_end_range`

```
  }
  if (scan_start_range != nullptr || scan_end_range != nullptr) {
    ss << "<ScanRange>";
```

[↑ Back to docs](types_cc_docs.md)

### `scan_start_range`

```
  }
  if (scan_start_range != nullptr || scan_end_range != nullptr) {
    ss << "<ScanRange>";
```

[↑ Back to docs](types_cc_docs.md)

### `sequencer`

```
      record.s3.object.content_type = j_object.value("contentType", "");
      record.s3.object.sequencer = j_object.value("sequencer", "");
      if ...
```

[↑ Back to docs](types_cc_docs.md)

### `set`

```
  } else if (expiration_date && expiration_days) {
    return error::Error("only one of date or days of expiration must be set");
  }
```

[↑ Back to docs](types_cc_docs.md)

### `should`

```

  std::cerr << "ABORT: Unknown retention mode. This should not happen."
            << std::endl;
```

[↑ Back to docs](types_cc_docs.md)

### `size`

```
      record.s3.object.key = j_object.value("key", "");
      record.s3.object.size = j_object.value("size", size_t(0));
      record.s3.object.etag =...
```

[↑ Back to docs](types_cc_docs.md)

### `size_t`

```
      record.s3.object.key = j_object.value("key", "");
      record.s3.object.size = j_object.value("size", size_t(0));
      record.s3.object.etag =...
```

[↑ Back to docs](types_cc_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_cc_docs.md)

### `source`

```
  record.event_version = j_record.value("eventVersion", "");
  record.event_source = j_record.value("eventSource", "");
  record.aws_region = j_record...
```

[↑ Back to docs](types_cc_docs.md)

### `source_ip_address`

```
    record.request_parameters.region = j.value("region", "");
    record.request_parameters.source_ip_address =
        j.value("sourceIPAddress", "")...
```

[↑ Back to docs](types_cc_docs.md)

### `source_selection_criteria`

```

    if (rule.source_selection_criteria) {
      ss << "<SourceSelectionCriteria>";
```

[↑ Back to docs](types_cc_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](types_cc_docs.md)

### `specified`

```
        "Transition) must be "
        "specified in a rule");
  }
```

[↑ Back to docs](types_cc_docs.md)

### `sse_algorithm`

```
  SseConfig config;
  config.sse_algorithm = "AES256";
  return config;
```

[↑ Back to docs](types_cc_docs.md)

### `sse_kms_encrypted_objects_status`

```
      ss << "<SourceSelectionCriteria>";
      if (rule.source_selection_criteria.sse_kms_encrypted_objects_status) {
        ss << "<SseKmsEncryptedO...
```

[↑ Back to docs](types_cc_docs.md)

### `sstream`

```
#include <ostream>
#include <sstream>
#include <string>
```

[↑ Back to docs](types_cc_docs.md)

### `static_cast`

```
  if (IsRetentionModeValid(retention_mode)) {
    if (!(static_cast<bool>(retention_duration_days) ^
          static_cast<bool>(retention_duration_ye...
```

[↑ Back to docs](types_cc_docs.md)

### `status`

```
std::string ReplicationConfig::ToXML() const {
  auto status_xml = [](bool status) -> std::string {
    std::stringstream ss;
```

[↑ Back to docs](types_cc_docs.md)

### `status_xml`

```
std::string ReplicationConfig::ToXML() const {
  auto status_xml = [](bool status) -> std::string {
    std::stringstream ss;
```

[↑ Back to docs](types_cc_docs.md)

### `std`

```

RetentionMode StringToRetentionMode(std::string_view str) noexcept {
  if (str == "GOVERNANCE") return RetentionMode::kGovernance;
```

[↑ Back to docs](types_cc_docs.md)

### `storage_class`

```
    }
    if (!rule.destination.storage_class.empty()) {
      ss << "<StorageClass>" << rule.destination.storage_class
```

[↑ Back to docs](types_cc_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](types_cc_docs.md)

### `string`

```
#include <sstream>
#include <string>

```

[↑ Back to docs](types_cc_docs.md)

### `string_view`

```

RetentionMode StringToRetentionMode(std::string_view str) noexcept {
  if (str == "GOVERNANCE") return RetentionMode::kGovernance;
```

[↑ Back to docs](types_cc_docs.md)

### `stringstream`

```
std::string SelectRequest::ToXML() const {
  std::stringstream ss;
  ss << "<SelectObjectContentRequest>";
```

[↑ Back to docs](types_cc_docs.md)

### `suffix`

```
    if (!config.id.empty()) ss << "<Id>" << config.id << "</Id>";
    if (config.prefix_filter_rule || config.suffix_filter_rule) {
      ss << "<Filt...
```

[↑ Back to docs](types_cc_docs.md)

### `suffix_filter_rule`

```
    if (!config.id.empty()) ss << "<Id>" << config.id << "</Id>";
    if (config.prefix_filter_rule || config.suffix_filter_rule) {
      ss << "<Filt...
```

[↑ Back to docs](types_cc_docs.md)


## T

### `Tag`

```
      record.s3.object.size = j_object.value("size", size_t(0));
      record.s3.object.etag = j_object.value("eTag", "");
      record.s3.object.cont...
```

[↑ Back to docs](types_cc_docs.md)

### `This`

```

  std::cerr << "ABORT: Unknown retention mode. This should not happen."
            << std::endl;
```

[↑ Back to docs](types_cc_docs.md)

### `Time`

```
  record.aws_region = j_record.value("awsRegion", "");
  record.event_time = j_record.value("eventTime", "");
  record.event_name = j_record.value("ev...
```

[↑ Back to docs](types_cc_docs.md)

### `ToISO8601UTC`

```
      if (rule.expiration_date) {
        ss << "<Date>" << rule.expiration_date.ToISO8601UTC() << "</Date>";
      }
```

[↑ Back to docs](types_cc_docs.md)

### `ToXML`

```

std::string SelectRequest::ToXML() const {
  std::stringstream ss;
```

[↑ Back to docs](types_cc_docs.md)

### `Topic`

```
  for (auto& config : topic_config_list) {
    ss << "<TopicConfiguration>";
    ss << "<Topic>" << config.topic << "</Topic>";
```

[↑ Back to docs](types_cc_docs.md)

### `TopicConfiguration`

```
  for (auto& config : topic_config_list) {
    ss << "<TopicConfiguration>";
    ss << "<Topic>" << config.topic << "</Topic>";
```

[↑ Back to docs](types_cc_docs.md)

### `Transition`

```
        "at least one of action (AbortIncompleteMultipartUpload, Expiration, "
        "NoncurrentVersionExpiration, NoncurrentVersionTransition or "
...
```

[↑ Back to docs](types_cc_docs.md)

### `Type`

```
  ss << "<Expression>" << expr << "</Expression>";
  ss << "<ExpressionType>SQL</ExpressionType>";

```

[↑ Back to docs](types_cc_docs.md)

### `tag`

```
      record.s3.object.size = j_object.value("size", size_t(0));
      record.s3.object.etag = j_object.value("eTag", "");
      record.s3.object.cont...
```

[↑ Back to docs](types_cc_docs.md)

### `tag_xml`

```

  auto tag_xml = [](std::string key, std::string value) -> std::string {
    std::stringstream ss;
```

[↑ Back to docs](types_cc_docs.md)

### `tags`

```
        }
        if (!rule.filter.and_operator.tags.empty()) {
          for (auto& [key, value] : rule.filter.and_operator.tags) {
```

[↑ Back to docs](types_cc_docs.md)

### `terminate`

```
            << std::endl;
  std::terminate();

```

[↑ Back to docs](types_cc_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_cc_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_cc_docs.md)

### `time_minutes`

```
      ss << "<ReplicationTime>" << "<Time>";
      if (rule.destination.replication_time.time_minutes > 0) {
        ss << minutes_xml(rule.destinatio...
```

[↑ Back to docs](types_cc_docs.md)

### `to_string`

```
    std::stringstream ss;
    ss << "<Minutes>" << std::to_string(minutes) << "</Minutes>";
    return ss.str();
```

[↑ Back to docs](types_cc_docs.md)

### `topic`

```

  for (auto& config : topic_config_list) {
    ss << "<TopicConfiguration>";
```

[↑ Back to docs](types_cc_docs.md)

### `topic_config_list`

```

  for (auto& config : topic_config_list) {
    ss << "<TopicConfiguration>";
```

[↑ Back to docs](types_cc_docs.md)

### `transition`

```
      !noncurrent_version_expiration_noncurrent_days &&
      noncurrent_version_transition_storage_class.empty() && !transition_date &&
      !transi...
```

[↑ Back to docs](types_cc_docs.md)

### `transition_date`

```
      !noncurrent_version_expiration_noncurrent_days &&
      noncurrent_version_transition_storage_class.empty() && !transition_date &&
      !transi...
```

[↑ Back to docs](types_cc_docs.md)

### `transition_days`

```
      noncurrent_version_transition_storage_class.empty() && !transition_date &&
      !transition_days && transition_storage_class.empty()) {
    ret...
```

[↑ Back to docs](types_cc_docs.md)

### `transition_storage_class`

```
      !noncurrent_version_expiration_noncurrent_days &&
      noncurrent_version_transition_storage_class.empty() && !transition_date &&
      !transi...
```

[↑ Back to docs](types_cc_docs.md)

### `true`

```
    if (csv_input->allow_quoted_record_delimiter) {
      ss << "<AllowQuotedRecordDelimiter>true</AllowQuotedRecordDelimiter>";
    }
```

[↑ Back to docs](types_cc_docs.md)

### `types`

```

#include "miniocpp/types.h"

```

[↑ Back to docs](types_cc_docs.md)


## U

### `Unknown`

```

  std::cerr << "ABORT: Unknown retention mode. This should not happen."
            << std::endl;
```

[↑ Back to docs](types_cc_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_cc_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_cc_docs.md)

### `unsigned`

```

  auto minutes_xml = [](unsigned int minutes) -> std::string {
    std::stringstream ss;
```

[↑ Back to docs](types_cc_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_cc_docs.md)

### `user_agent`

```
    record.source.port = j_source.value("port", "");
    record.source.user_agent = j_source.value("userAgent", "");
  }
```

[↑ Back to docs](types_cc_docs.md)

### `user_identity`

```
  if (j_record.contains("userIdentity")) {
    record.user_identity.principal_id =
        j_record["userIdentity"].value("principalId", "");
```

[↑ Back to docs](types_cc_docs.md)

### `user_metadata`

```
        for (auto& j : j_object["userMetadata"].items()) {
          record.s3.object.user_metadata[j.key()] = j.value();
        }
```

[↑ Back to docs](types_cc_docs.md)


## V

### `Validate`

```

error::Error LifecycleRule::Validate() const {
  if (!abort_incomplete_multipart_upload_days_after_initiation &&
```

[↑ Back to docs](types_cc_docs.md)

### `Value`

```
        ss << "<FilterRule><Name>prefix</Name>";
        ss << "<Value>" << config.prefix_filter_rule.Value()
           << "</Value></FilterRule>";
```

[↑ Back to docs](types_cc_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_cc_docs.md)

### `valid`

```
  if (!filter) {
    return error::Error("valid filter must be provided");
  }
```

[↑ Back to docs](types_cc_docs.md)

### `value`

```

  record.event_version = j_record.value("eventVersion", "");
  record.event_source = j_record.value("eventSource", "");
```

[↑ Back to docs](types_cc_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_cc_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](types_cc_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_cc_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_cc_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](types_cc_docs.md)


## X

### `x_amz_request_id`

```
    record.response_elements.content_length = j.value("content-length", "");
    record.response_elements.x_amz_request_id = j.value("x-amz-request-id...
```

[↑ Back to docs](types_cc_docs.md)

### `x_minio_deployment_id`

```
    record.response_elements.x_amz_request_id = j.value("x-amz-request-id", "");
    record.response_elements.x_minio_deployment_id =
        j.value(...
```

[↑ Back to docs](types_cc_docs.md)

### `x_minio_origin_endpoint`

```
        j.value("x-minio-deployment-id", "");
    record.response_elements.x_minio_origin_endpoint =
        j.value("x-minio-origin-endpoint", "");
```

[↑ Back to docs](types_cc_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](types_cc_docs.md)

### `years`

```
    if (!(static_cast<bool>(retention_duration_days) ^
          static_cast<bool>(retention_duration_years))) {
      return error::Error(
```

[↑ Back to docs](types_cc_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](types_cc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
