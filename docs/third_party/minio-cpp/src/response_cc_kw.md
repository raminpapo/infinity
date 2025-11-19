# Keywords Index: response.cc

**Source:** `third_party/minio-cpp/src/response.cc`
**Total Keywords:** 381

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_cc_docs.md)

### `AbortIncompleteMultipartUpload`

```

    if (rule.node().select_node("AbortIncompleteMultipartUpload")) {
      text = rule.node().select_node(
```

[↑ Back to docs](response_cc_docs.md)

### `AccessControlTranslation`

```

    if (destination.node().select_node("AccessControlTranslation")) {
      rrule.destination.access_control_translation.Enable();
```

[↑ Back to docs](response_cc_docs.md)

### `Account`

```

    text = destination.node().select_node("Account/text()");
    rrule.destination.account = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](response_cc_docs.md)

### `And`

```

      if (filter.node().select_node("And")) {
        if (filter.node().select_node("And/Prefix")) {
```

[↑ Back to docs](response_cc_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](response_cc_docs.md)

### `ApplyServerSideEncryptionByDefault`

```
      "/ServerSideEncryptionConfiguration/Rule"
      "/ApplyServerSideEncryptionByDefault");

```

[↑ Back to docs](response_cc_docs.md)

### `abort_incomplete_multipart_upload_days_after_initiation`

```
      value = text.node().value();
      lrule.abort_incomplete_multipart_upload_days_after_initiation =
          std::stoi(value);
```

[↑ Back to docs](response_cc_docs.md)

### `access_control_translation`

```
    if (destination.node().select_node("AccessControlTranslation")) {
      rrule.destination.access_control_translation.Enable();
      text = destin...
```

[↑ Back to docs](response_cc_docs.md)

### `account`

```
    text = destination.node().select_node("Account/text()");
    rrule.destination.account = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](response_cc_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](response_cc_docs.md)

### `and_operator`

```
          text = filter.node().select_node("And/Prefix/text()");
          rrule.filter.and_operator.prefix = Prefix(text.node().value());
        }
```

[↑ Back to docs](response_cc_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](response_cc_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](response_cc_docs.md)

### `auto`

```

  auto root = xdoc.select_node("/Error");
  pugi::xpath_node text;
```

[↑ Back to docs](response_cc_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](response_cc_docs.md)

### `BoolToString`

```
        lrule.expiration_expired_object_delete_marker =
            utils::BoolToString(text.node().value());
      }
```

[↑ Back to docs](response_cc_docs.md)

### `Bucket`

```

  text = root.node().select_node("BucketName/text()");
  resp.bucket_name = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `BucketName`

```

  text = root.node().select_node("BucketName/text()");
  resp.bucket_name = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `Buckets`

```

ListBucketsResponse ListBucketsResponse::ParseXML(std::string_view data) {
  std::list<Bucket> buckets;
```

[↑ Back to docs](response_cc_docs.md)

### `bool`

```
ListObjectsResponse ListObjectsResponse::ParseXML(std::string_view data,
                                                  bool version) {
  ListObjec...
```

[↑ Back to docs](response_cc_docs.md)

### `bucket_arn`

```
    text = destination.node().select_node("Bucket/text()");
    rrule.destination.bucket_arn = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `bucket_name`

```
  text = root.node().select_node("BucketName/text()");
  resp.bucket_name = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `buckets`

```
ListBucketsResponse ListBucketsResponse::ParseXML(std::string_view data) {
  std::list<Bucket> buckets;

```

[↑ Back to docs](response_cc_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_cc_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](response_cc_docs.md)

### `CloudFuncConfig`

```
  for (auto cloudfunc : cloudfuncs) {
    CloudFuncConfig cfg;

```

[↑ Back to docs](response_cc_docs.md)

### `CloudFunction`

```

  auto cloudfuncs = root.node().select_nodes("CloudFunctionConfiguration");
  for (auto cloudfunc : cloudfuncs) {
```

[↑ Back to docs](response_cc_docs.md)

### `CloudFunctionConfiguration`

```

  auto cloudfuncs = root.node().select_nodes("CloudFunctionConfiguration");
  for (auto cloudfunc : cloudfuncs) {
```

[↑ Back to docs](response_cc_docs.md)

### `Code`

```

  text = root.node().select_node("Code/text()");
  resp.code = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `CommonPrefixes`

```

  auto common_prefixes = root.node().select_nodes("CommonPrefixes");
  for (auto common_prefix : common_prefixes) {
```

[↑ Back to docs](response_cc_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](response_cc_docs.md)

### `CompleteMultipartUploadOutput`

```
  }
  auto root = xdoc.select_node("/CompleteMultipartUploadOutput");

```

[↑ Back to docs](response_cc_docs.md)

### `CompleteMultipartUploadResponse`

```

CompleteMultipartUploadResponse CompleteMultipartUploadResponse::ParseXML(
    std::string_view data, std::string version_id) {
```

[↑ Back to docs](response_cc_docs.md)

### `Contents`

```

  auto contents = root.node().select_nodes(version ? "Version" : "Contents");
  populate(resp.contents, contents, false);
```

[↑ Back to docs](response_cc_docs.md)

### `ContinuationToken`

```

    text = root.node().select_node("ContinuationToken/text()");
    resp.continuation_token = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](response_cc_docs.md)

### `CreationDate`

```
    }
    if (auto node = xnode.node().select_node("CreationDate/text()").node()) {
      std::string value = node.value();
```

[↑ Back to docs](response_cc_docs.md)

### `c_str`

```
      std::string value = node.value();
      creation_date = utils::UtcTime::FromISO8601UTC(value.c_str());
    }
```

[↑ Back to docs](response_cc_docs.md)

### `cfg`

```
  auto populate = [](pugi::xpath_node& common) -> NotificationCommonConfig {
    NotificationCommonConfig cfg;
    pugi::xpath_node text;
```

[↑ Back to docs](response_cc_docs.md)

### `child_value`

```
           metadata = metadata.next_sibling()) {
        item.user_metadata[metadata.name()] = metadata.child_value();
      }
```

[↑ Back to docs](response_cc_docs.md)

### `cloud_func`

```
    text = cloudfunc.node().select_node("CloudFunction/text()");
    cfg.cloud_func = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `cloud_func_config_list`

```

    config.cloud_func_config_list.push_back(cfg);
  }
```

[↑ Back to docs](response_cc_docs.md)

### `cloudfunc`

```

  auto cloudfuncs = root.node().select_nodes("CloudFunctionConfiguration");
  for (auto cloudfunc : cloudfuncs) {
```

[↑ Back to docs](response_cc_docs.md)

### `cloudfuncs`

```

  auto cloudfuncs = root.node().select_nodes("CloudFunctionConfiguration");
  for (auto cloudfunc : cloudfuncs) {
```

[↑ Back to docs](response_cc_docs.md)

### `code`

```
  if (err_) return err_;
  if (!code.empty()) {
    return error::Error(code + ": " + message);
```

[↑ Back to docs](response_cc_docs.md)

### `common`

```

  auto common_prefixes = root.node().select_nodes("CommonPrefixes");
  for (auto common_prefix : common_prefixes) {
```

[↑ Back to docs](response_cc_docs.md)

### `common_prefix`

```

  auto common_prefixes = root.node().select_nodes("CommonPrefixes");
  for (auto common_prefix : common_prefixes) {
```

[↑ Back to docs](response_cc_docs.md)

### `common_prefixes`

```

  auto common_prefixes = root.node().select_nodes("CommonPrefixes");
  for (auto common_prefix : common_prefixes) {
```

[↑ Back to docs](response_cc_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_cc_docs.md)

### `config`

```
    std::string_view data) {
  NotificationConfig config;

```

[↑ Back to docs](response_cc_docs.md)

### `const`

```

error::Error Response::Error() const {
  if (err_) return err_;
```

[↑ Back to docs](response_cc_docs.md)

### `content`

```
  auto populate = [&resp = resp, &last_item = last_item](
                      std::list<Item>& items, pugi::xpath_node_set& contents,
              ...
```

[↑ Back to docs](response_cc_docs.md)

### `contents`

```
  auto populate = [&resp = resp, &last_item = last_item](
                      std::list<Item>& items, pugi::xpath_node_set& contents,
              ...
```

[↑ Back to docs](response_cc_docs.md)

### `continuation_token`

```
    text = root.node().select_node("ContinuationToken/text()");
    resp.continuation_token = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](response_cc_docs.md)

### `creation_date`

```
    std::string name;
    utils::UtcTime creation_date;
    if (auto node = xnode.node().select_node("Name/text()").node()) {
```

[↑ Back to docs](response_cc_docs.md)

### `cstring`

```

#include <cstring>
#include <curlpp/cURLpp.hpp>
```

[↑ Back to docs](response_cc_docs.md)

### `curlpp`

```
#include <cstring>
#include <curlpp/cURLpp.hpp>
#include <list>
```

[↑ Back to docs](response_cc_docs.md)


## D

### `Date`

```
    }
    if (auto node = xnode.node().select_node("CreationDate/text()").node()) {
      std::string value = node.value();
```

[↑ Back to docs](response_cc_docs.md)

### `Days`

```
      text = rule.node().select_node(
          "AbortIncompleteMultipartUpload/DaysAfterInitiation/text()");
      value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `DaysAfterInitiation`

```
      text = rule.node().select_node(
          "AbortIncompleteMultipartUpload/DaysAfterInitiation/text()");
      value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `DeleteError`

```
    std::string value;
    DeleteError err;

```

[↑ Back to docs](response_cc_docs.md)

### `DeleteMarker`

```

  auto delete_markers = root.node().select_nodes("DeleteMarker");
  populate(resp.contents, delete_markers, true);
```

[↑ Back to docs](response_cc_docs.md)

### `DeleteMarkerReplication`

```

    if (rule.node().select_node("DeleteMarkerReplication")) {
      text = rule.node().select_node("DeleteMarkerReplication/Status/text()");
```

[↑ Back to docs](response_cc_docs.md)

### `DeleteMarkerVersionId`

```

    text = deleted.node().select_node("DeleteMarkerVersionId/text()");
    object.delete_marker_version_id = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `DeleteReplication`

```

    if (rule.node().select_node("DeleteReplication")) {
      text = rule.node().select_node("DeleteReplication/Status/text()");
```

[↑ Back to docs](response_cc_docs.md)

### `DeleteResult`

```
  }
  auto root = xdoc.select_node("/DeleteResult");

```

[↑ Back to docs](response_cc_docs.md)

### `Deleted`

```

  auto deletedList = root.node().select_nodes("Deleted");
  for (auto deleted : deletedList) {
```

[↑ Back to docs](response_cc_docs.md)

### `DeletedObject`

```
    std::string value;
    DeletedObject object;

```

[↑ Back to docs](response_cc_docs.md)

### `Delimiter`

```

  text = root.node().select_node("Delimiter/text()");
  resp.delimiter = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `Destination`

```

    auto destination = rule.node().select_node("Destination");

```

[↑ Back to docs](response_cc_docs.md)

### `DisplayName`

```

      text = content.node().select_node("Owner/DisplayName/text()");
      item.owner_name = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `data`

```

Response Response::ParseXML(std::string_view data, int status_code,
                            utils::Multimap headers) {
```

[↑ Back to docs](response_cc_docs.md)

### `delete_marker`

```
                      std::list<Item>& items, pugi::xpath_node_set& contents,
                      bool is_delete_marker) -> void {
    for (auto con...
```

[↑ Back to docs](response_cc_docs.md)

### `delete_marker_replication_status`

```
      value = text.node().value();
      rrule.delete_marker_replication_status = (value == "Enabled");
    }
```

[↑ Back to docs](response_cc_docs.md)

### `delete_marker_version_id`

```
    text = deleted.node().select_node("DeleteMarkerVersionId/text()");
    object.delete_marker_version_id = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `delete_markers`

```

  auto delete_markers = root.node().select_nodes("DeleteMarker");
  populate(resp.contents, delete_markers, true);
```

[↑ Back to docs](response_cc_docs.md)

### `delete_replication_status`

```
      value = text.node().value();
      rrule.delete_replication_status = (value == "Enabled");
    }
```

[↑ Back to docs](response_cc_docs.md)

### `deleted`

```

  auto deletedList = root.node().select_nodes("Deleted");
  for (auto deleted : deletedList) {
```

[↑ Back to docs](response_cc_docs.md)

### `delimiter`

```
  text = root.node().select_node("Delimiter/text()");
  resp.delimiter = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `destination`

```

    auto destination = rule.node().select_node("Destination");

```

[↑ Back to docs](response_cc_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](response_cc_docs.md)


## E

### `ETag`

```

  text = root.node().select_node("ETag/text()");
  resp.etag = utils::Trim(text.node().value(), '"');
```

[↑ Back to docs](response_cc_docs.md)

### `Enable`

```
    value = text.node().value();
    rrule.status = (value == "Enabled");

```

[↑ Back to docs](response_cc_docs.md)

### `Enabled`

```
    value = text.node().value();
    rrule.status = (value == "Enabled");

```

[↑ Back to docs](response_cc_docs.md)

### `EncodingType`

```

  text = root.node().select_node("EncodingType/text()");
  resp.encoding_type = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `EncryptionConfiguration`

```
  auto root = xdoc.select_node(
      "/ServerSideEncryptionConfiguration/Rule"
      "/ApplyServerSideEncryptionByDefault");
```

[↑ Back to docs](response_cc_docs.md)

### `Error`

```

error::Error Response::Error() const {
  if (err_) return err_;
```

[↑ Back to docs](response_cc_docs.md)

### `Event`

```

    auto events = common.node().select_nodes("Event");
    for (auto event : events) cfg.events.push_back(event.node().value());
```

[↑ Back to docs](response_cc_docs.md)

### `EventThreshold`

```
      text = destination.node().select_node(
          "Metrics/EventThreshold/Minutes/text()");
      value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `ExistingObjectReplication`

```

    if (rule.node().select_node("ExistingObjectReplication")) {
      text = rule.node().select_node("ExistingObjectReplication/Status/text()");
```

[↑ Back to docs](response_cc_docs.md)

### `Expiration`

```

    if (rule.node().select_node("Expiration")) {
      if (rule.node().select_node("Expiration/Date")) {
```

[↑ Back to docs](response_cc_docs.md)

### `ExpiredObjectDeleteMarker`

```

      if (rule.node().select_node("Expiration/ExpiredObjectDeleteMarker")) {
        text = rule.node().select_node(
```

[↑ Back to docs](response_cc_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_cc_docs.md)

### `else`

```
          cfg.prefix_filter_rule = PrefixFilterRule(value);
        } else {
          cfg.suffix_filter_rule = SuffixFilterRule(value);
```

[↑ Back to docs](response_cc_docs.md)

### `empty`

```
  if (err_) return err_;
  if (!code.empty()) {
    return error::Error(code + ": " + message);
```

[↑ Back to docs](response_cc_docs.md)

### `encoding_type`

```
  text = root.node().select_node("EncodingType/text()");
  resp.encoding_type = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `encryption_config`

```
    if (destination.node().select_node("EncryptionConfiguration")) {
      rrule.destination.encryption_config.Enable();
      text = destination.node...
```

[↑ Back to docs](response_cc_docs.md)

### `err`

```

#include "miniocpp/error.h"
#include "miniocpp/types.h"
```

[↑ Back to docs](response_cc_docs.md)

### `err_`

```
error::Error Response::Error() const {
  if (err_) return err_;
  if (!code.empty()) {
```

[↑ Back to docs](response_cc_docs.md)

### `error`

```

#include "miniocpp/error.h"
#include "miniocpp/types.h"
```

[↑ Back to docs](response_cc_docs.md)

### `errors`

```

    resp.errors.push_back(err);
  }
```

[↑ Back to docs](response_cc_docs.md)

### `etag`

```
  text = root.node().select_node("ETag/text()");
  resp.etag = utils::Trim(text.node().value(), '"');

```

[↑ Back to docs](response_cc_docs.md)

### `event`

```

    auto events = common.node().select_nodes("Event");
    for (auto event : events) cfg.events.push_back(event.node().value());
```

[↑ Back to docs](response_cc_docs.md)

### `event_threshold_minutes`

```
      value = text.node().value();
      rrule.destination.metrics.event_threshold_minutes =
          static_cast<unsigned>(std::stoul(value));
```

[↑ Back to docs](response_cc_docs.md)

### `events`

```

    auto events = common.node().select_nodes("Event");
    for (auto event : events) cfg.events.push_back(event.node().value());
```

[↑ Back to docs](response_cc_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_cc_docs.md)

### `existing_object_replication_status`

```
      value = text.node().value();
      rrule.existing_object_replication_status = (value == "Enabled");
    }
```

[↑ Back to docs](response_cc_docs.md)

### `expiration_date`

```
        text = rule.node().select_node("Expiration/Date/text()");
        lrule.expiration_date =
            utils::UtcTime::FromISO8601UTC(text.node...
```

[↑ Back to docs](response_cc_docs.md)

### `expiration_days`

```
        value = text.node().value();
        lrule.expiration_days = std::stoi(value);
      }
```

[↑ Back to docs](response_cc_docs.md)

### `expiration_expired_object_delete_marker`

```
            "Expiration/ExpiredObjectDeleteMarker/text()");
        lrule.expiration_expired_object_delete_marker =
            utils::BoolToString(te...
```

[↑ Back to docs](response_cc_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_cc_docs.md)


## F

### `Filter`

```

    if (common.node().select_node("Filter")) {
      auto filters = common.node().select_nodes("Filter/S3Key/FilterRule");
```

[↑ Back to docs](response_cc_docs.md)

### `FilterRule`

```
    if (common.node().select_node("Filter")) {
      auto filters = common.node().select_nodes("Filter/S3Key/FilterRule");
      for (auto filter : fi...
```

[↑ Back to docs](response_cc_docs.md)

### `FromISO8601UTC`

```
      std::string value = node.value();
      creation_date = utils::UtcTime::FromISO8601UTC(value.c_str());
    }
```

[↑ Back to docs](response_cc_docs.md)

### `failed`

```
  if (status_code && (status_code < 200 || status_code > 299)) {
    return error::Error("failed with HTTP status code " +
                        std...
```

[↑ Back to docs](response_cc_docs.md)

### `false`

```
  auto contents = root.node().select_nodes(version ? "Version" : "Contents");
  populate(resp.contents, contents, false);
  // Only for ListObjectsV1.
```

[↑ Back to docs](response_cc_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_cc_docs.md)

### `filter`

```
    if (common.node().select_node("Filter")) {
      auto filters = common.node().select_nodes("Filter/S3Key/FilterRule");
      for (auto filter : fi...
```

[↑ Back to docs](response_cc_docs.md)

### `filters`

```
    if (common.node().select_node("Filter")) {
      auto filters = common.node().select_nodes("Filter/S3Key/FilterRule");
      for (auto filter : fi...
```

[↑ Back to docs](response_cc_docs.md)

### `first_child`

```
      auto user_metadata = content.node().select_node("UserMetadata");
      for (auto metadata = user_metadata.node().first_child(); metadata;
      ...
```

[↑ Back to docs](response_cc_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](response_cc_docs.md)


## G

### `GetBucketEncryptionResponse`

```

GetBucketEncryptionResponse GetBucketEncryptionResponse::ParseXML(
    std::string_view data) {
```

[↑ Back to docs](response_cc_docs.md)

### `GetBucketLifecycleResponse`

```

GetBucketLifecycleResponse GetBucketLifecycleResponse::ParseXML(
    std::string_view data) {
```

[↑ Back to docs](response_cc_docs.md)

### `GetBucketNotificationResponse`

```

GetBucketNotificationResponse GetBucketNotificationResponse::ParseXML(
    std::string_view data) {
```

[↑ Back to docs](response_cc_docs.md)

### `GetBucketReplicationResponse`

```

GetBucketReplicationResponse GetBucketReplicationResponse::ParseXML(
    std::string_view data) {
```

[↑ Back to docs](response_cc_docs.md)

### `GetBucketTagsResponse`

```

GetBucketTagsResponse GetBucketTagsResponse::ParseXML(std::string_view data) {
  std::map<std::string, std::string> map;
```

[↑ Back to docs](response_cc_docs.md)

### `GetObjectTagsResponse`

```

GetObjectTagsResponse GetObjectTagsResponse::ParseXML(std::string_view data) {
  std::map<std::string, std::string> map;
```

[↑ Back to docs](response_cc_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](response_cc_docs.md)


## H

### `HTTP`

```
  if (status_code && (status_code < 200 || status_code > 299)) {
    return error::Error("failed with HTTP status code " +
                        std...
```

[↑ Back to docs](response_cc_docs.md)

### `HostId`

```

  text = root.node().select_node("HostId/text()");
  resp.host_id = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `headers`

```
Response Response::ParseXML(std::string_view data, int status_code,
                            utils::Multimap headers) {
  Response resp;
```

[↑ Back to docs](response_cc_docs.md)

### `host_id`

```
  text = root.node().select_node("HostId/text()");
  resp.host_id = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `hpp`

```
#include <cstring>
#include <curlpp/cURLpp.hpp>
#include <list>
```

[↑ Back to docs](response_cc_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](response_cc_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](response_cc_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](response_cc_docs.md)

### `Integer`

```
      value = text.node().value();
      rrule.priority = Integer(std::stoi(value));
    }
```

[↑ Back to docs](response_cc_docs.md)

### `IsLatest`

```

      text = content.node().select_node("IsLatest/text()");
      value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `IsTruncated`

```

  text = root.node().select_node("IsTruncated/text()");
  value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `Item`

```

  Item last_item;

```

[↑ Back to docs](response_cc_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_cc_docs.md)

### `include`

```

#include "miniocpp/response.h"

```

[↑ Back to docs](response_cc_docs.md)

### `int`

```

Response Response::ParseXML(std::string_view data, int status_code,
                            utils::Multimap headers) {
```

[↑ Back to docs](response_cc_docs.md)

### `is_delete_marker`

```
                      std::list<Item>& items, pugi::xpath_node_set& contents,
                      bool is_delete_marker) -> void {
    for (auto con...
```

[↑ Back to docs](response_cc_docs.md)

### `is_latest`

```
      value = text.node().value();
      if (!value.empty()) item.is_latest = utils::StringToBool(value);

```

[↑ Back to docs](response_cc_docs.md)

### `is_prefix`

```

    item.is_prefix = true;

```

[↑ Back to docs](response_cc_docs.md)

### `is_truncated`

```
  value = text.node().value();
  if (!value.empty()) resp.is_truncated = utils::StringToBool(value);

```

[↑ Back to docs](response_cc_docs.md)

### `item`

```

  Item last_item;

```

[↑ Back to docs](response_cc_docs.md)

### `items`

```
  auto populate = [&resp = resp, &last_item = last_item](
                      std::list<Item>& items, pugi::xpath_node_set& contents,
              ...
```

[↑ Back to docs](response_cc_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_cc_docs.md)

### `KMSMasterKeyID`

```

  text = root.node().select_node("KMSMasterKeyID/text()");
  config.kms_master_key_id = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `Key`

```

  text = root.node().select_node("Key/text()");
  resp.object_name = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `KeyCount`

```
  {
    text = root.node().select_node("KeyCount/text()");
    value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `KeyMarker`

```
  {
    text = root.node().select_node("KeyMarker/text()");
    value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `key`

```
  value = text.node().value();
  if (!value.empty()) resp.max_keys = static_cast<unsigned>(std::stoul(value));

```

[↑ Back to docs](response_cc_docs.md)

### `key_count`

```
    if (!value.empty())
      resp.key_count = static_cast<unsigned>(std::stoul(value));

```

[↑ Back to docs](response_cc_docs.md)

### `key_marker`

```
    value = text.node().value();
    resp.key_marker =
        (resp.encoding_type == "url") ? curlpp::unescape(value) : value;
```

[↑ Back to docs](response_cc_docs.md)

### `kms_master_key_id`

```
  text = root.node().select_node("KMSMasterKeyID/text()");
  config.kms_master_key_id = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](response_cc_docs.md)

### `LastModified`

```

      text = content.node().select_node("LastModified/text()");
      value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](response_cc_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](response_cc_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](response_cc_docs.md)

### `LifecycleConfig`

```
    std::string_view data) {
  LifecycleConfig config;

```

[↑ Back to docs](response_cc_docs.md)

### `LifecycleConfiguration`

```
  }
  auto root = xdoc.select_node("/LifecycleConfiguration");

```

[↑ Back to docs](response_cc_docs.md)

### `LifecycleRule`

```
  for (auto& rule : rules) {
    LifecycleRule lrule;

```

[↑ Back to docs](response_cc_docs.md)

### `ListAllMyBucketsResult`

```
  pugi::xpath_node_set xnodes =
      xdoc.select_nodes("/ListAllMyBucketsResult/Buckets/Bucket");
  for (auto xnode : xnodes) {
```

[↑ Back to docs](response_cc_docs.md)

### `ListBucketResult`

```
  }
  std::string xpath = version ? "/ListVersionsResult" : "/ListBucketResult";

```

[↑ Back to docs](response_cc_docs.md)

### `ListBucketsResponse`

```

ListBucketsResponse ListBucketsResponse::ParseXML(std::string_view data) {
  std::list<Bucket> buckets;
```

[↑ Back to docs](response_cc_docs.md)

### `ListObjectsResponse`

```

ListObjectsResponse ListObjectsResponse::ParseXML(std::string_view data,
                                                  bool version) {
```

[↑ Back to docs](response_cc_docs.md)

### `ListObjectsV1`

```
  populate(resp.contents, contents, false);
  // Only for ListObjectsV1.
  if (resp.is_truncated && resp.next_marker.empty()) {
```

[↑ Back to docs](response_cc_docs.md)

### `ListVersionsResult`

```
  }
  std::string xpath = version ? "/ListVersionsResult" : "/ListBucketResult";

```

[↑ Back to docs](response_cc_docs.md)

### `Location`

```

  text = root.node().select_node("Location/text()");
  resp.location = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](response_cc_docs.md)

### `last_item`

```

  Item last_item;

```

[↑ Back to docs](response_cc_docs.md)

### `last_modified`

```
      value = text.node().value();
      item.last_modified = utils::UtcTime::FromISO8601UTC(value.c_str());

```

[↑ Back to docs](response_cc_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](response_cc_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](response_cc_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](response_cc_docs.md)

### `list`

```
#include <curlpp/cURLpp.hpp>
#include <list>
#include <map>
```

[↑ Back to docs](response_cc_docs.md)

### `load_string`

```
  pugi::xml_document xdoc;
  pugi::xml_parse_result result = xdoc.load_string(data.data());
  if (!result) {
```

[↑ Back to docs](response_cc_docs.md)

### `location`

```
  text = root.node().select_node("Location/text()");
  resp.location = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `lrule`

```
  for (auto& rule : rules) {
    LifecycleRule lrule;

```

[↑ Back to docs](response_cc_docs.md)


## M

### `Marker`

```
  {
    text = root.node().select_node("Marker/text()");
    value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `MaxKeys`

```

  text = root.node().select_node("MaxKeys/text()");
  value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `Message`

```

  text = root.node().select_node("Message/text()");
  resp.message = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `Metrics`

```
    }
    if (destination.node().select_node("Metrics")) {
      rrule.destination.metrics.Enable();
```

[↑ Back to docs](response_cc_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](response_cc_docs.md)

### `Minutes`

```
      text = destination.node().select_node(
          "Metrics/EventThreshold/Minutes/text()");
      value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `Multimap`

```
Response Response::ParseXML(std::string_view data, int status_code,
                            utils::Multimap headers) {
  Response resp;
```

[↑ Back to docs](response_cc_docs.md)

### `make`

```
  if (!result) {
    return error::make<ListBucketsResponse>("unable to parse XML");
  }
```

[↑ Back to docs](response_cc_docs.md)

### `map`

```
#include <list>
#include <map>
#include <pugixml.hpp>
```

[↑ Back to docs](response_cc_docs.md)

### `marker`

```
    value = text.node().value();
    resp.marker =
        (resp.encoding_type == "url") ? curlpp::unescape(value) : value;
```

[↑ Back to docs](response_cc_docs.md)

### `max_keys`

```
  value = text.node().value();
  if (!value.empty()) resp.max_keys = static_cast<unsigned>(std::stoul(value));

```

[↑ Back to docs](response_cc_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_cc_docs.md)

### `message`

```
  if (!code.empty()) {
    return error::Error(code + ": " + message);
  }
```

[↑ Back to docs](response_cc_docs.md)

### `metadata`

```

      auto user_metadata = content.node().select_node("UserMetadata");
      for (auto metadata = user_metadata.node().first_child(); metadata;
```

[↑ Back to docs](response_cc_docs.md)

### `metrics`

```
    if (destination.node().select_node("Metrics")) {
      rrule.destination.metrics.Enable();

```

[↑ Back to docs](response_cc_docs.md)

### `minio`

```

#include "miniocpp/response.h"

```

[↑ Back to docs](response_cc_docs.md)

### `miniocpp`

```

#include "miniocpp/response.h"

```

[↑ Back to docs](response_cc_docs.md)

### `move`

```

    buckets.push_back(Bucket(std::move(name), std::move(creation_date)));
  }
```

[↑ Back to docs](response_cc_docs.md)


## N

### `Name`

```

  text = root.node().select_node("BucketName/text()");
  resp.bucket_name = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `NextContinuationToken`

```

    text = root.node().select_node("NextContinuationToken/text()");
    resp.next_continuation_token = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `NextKeyMarker`

```

    text = root.node().select_node("NextKeyMarker/text()");
    value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `NextMarker`

```

    text = root.node().select_node("NextMarker/text()");
    value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `NextVersionIdMarker`

```

    text = root.node().select_node("NextVersionIdMarker/text()");
    resp.next_version_id_marker = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `NoncurrentDays`

```
      text = rule.node().select_node(
          "NoncurrentVersionExpiration/NoncurrentDays/text()");
      value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `NoncurrentVersionExpiration`

```

    if (rule.node().select_node("NoncurrentVersionExpiration")) {
      text = rule.node().select_node(
```

[↑ Back to docs](response_cc_docs.md)

### `NoncurrentVersionTransition`

```

    if (rule.node().select_node("NoncurrentVersionTransition")) {
      text = rule.node().select_node(
```

[↑ Back to docs](response_cc_docs.md)

### `NotificationCommonConfig`

```

  auto populate = [](pugi::xpath_node& common) -> NotificationCommonConfig {
    NotificationCommonConfig cfg;
```

[↑ Back to docs](response_cc_docs.md)

### `NotificationConfig`

```
    std::string_view data) {
  NotificationConfig config;

```

[↑ Back to docs](response_cc_docs.md)

### `NotificationConfiguration`

```
  }
  auto root = xdoc.select_node("/NotificationConfiguration");

```

[↑ Back to docs](response_cc_docs.md)

### `name`

```

namespace minio::s3 {

```

[↑ Back to docs](response_cc_docs.md)

### `namespace`

```

namespace minio::s3 {

```

[↑ Back to docs](response_cc_docs.md)

### `next_continuation_token`

```
    text = root.node().select_node("NextContinuationToken/text()");
    resp.next_continuation_token = text.node().value();
  }
```

[↑ Back to docs](response_cc_docs.md)

### `next_key_marker`

```
    value = text.node().value();
    resp.next_key_marker =
        (resp.encoding_type == "url") ? curlpp::unescape(value) : value;
```

[↑ Back to docs](response_cc_docs.md)

### `next_marker`

```
    value = text.node().value();
    resp.next_marker =
        (resp.encoding_type == "url") ? curlpp::unescape(value) : value;
```

[↑ Back to docs](response_cc_docs.md)

### `next_sibling`

```
      for (auto metadata = user_metadata.node().first_child(); metadata;
           metadata = metadata.next_sibling()) {
        item.user_metadata[m...
```

[↑ Back to docs](response_cc_docs.md)

### `next_version_id_marker`

```
    text = root.node().select_node("NextVersionIdMarker/text()");
    resp.next_version_id_marker = text.node().value();
  }
```

[↑ Back to docs](response_cc_docs.md)

### `node`

```

  auto root = xdoc.select_node("/Error");
  pugi::xpath_node text;
```

[↑ Back to docs](response_cc_docs.md)

### `noncurrent_version_expiration_noncurrent_days`

```
      value = text.node().value();
      lrule.noncurrent_version_expiration_noncurrent_days = std::stoi(value);
    }
```

[↑ Back to docs](response_cc_docs.md)

### `noncurrent_version_transition_noncurrent_days`

```
      value = text.node().value();
      lrule.noncurrent_version_transition_noncurrent_days = std::stoi(value);

```

[↑ Back to docs](response_cc_docs.md)

### `noncurrent_version_transition_storage_class`

```
          "NoncurrentVersionTransition/StorageClass/text()");
      lrule.noncurrent_version_transition_storage_class = text.node().value();
    }
```

[↑ Back to docs](response_cc_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_cc_docs.md)


## O

### `Only`

```
  populate(resp.contents, contents, false);
  // Only for ListObjectsV1.
  if (resp.is_truncated && resp.next_marker.empty()) {
```

[↑ Back to docs](response_cc_docs.md)

### `Owner`

```

      text = content.node().select_node("Owner/ID/text()");
      item.owner_id = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `object`

```
  text = root.node().select_node("Key/text()");
  resp.object_name = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `object_name`

```
  text = root.node().select_node("Key/text()");
  resp.object_name = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `objects`

```

    resp.objects.push_back(object);
  }
```

[↑ Back to docs](response_cc_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](response_cc_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](response_cc_docs.md)

### `owner`

```
      text = content.node().select_node("Owner/ID/text()");
      item.owner_id = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `owner_id`

```
      text = content.node().select_node("Owner/ID/text()");
      item.owner_id = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `owner_name`

```
      text = content.node().select_node("Owner/DisplayName/text()");
      item.owner_name = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)


## P

### `ParseXML`

```

Response Response::ParseXML(std::string_view data, int status_code,
                            utils::Multimap headers) {
```

[↑ Back to docs](response_cc_docs.md)

### `Prefix`

```

  text = root.node().select_node("Prefix/text()");
  value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `PrefixFilterRule`

```
        if (strcmp(name, "prefix") == 0) {
          cfg.prefix_filter_rule = PrefixFilterRule(value);
        } else {
```

[↑ Back to docs](response_cc_docs.md)

### `Priority`

```

    if (rule.node().select_node("Priority")) {
      text = rule.node().select_node("Priority/text()");
```

[↑ Back to docs](response_cc_docs.md)

### `parse`

```
  pugi::xml_document xdoc;
  pugi::xml_parse_result result = xdoc.load_string(data.data());
  if (!result) {
```

[↑ Back to docs](response_cc_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](response_cc_docs.md)

### `populate`

```

  auto populate = [&resp = resp, &last_item = last_item](
                      std::list<Item>& items, pugi::xpath_node_set& contents,
```

[↑ Back to docs](response_cc_docs.md)

### `prefix`

```
  value = text.node().value();
  resp.prefix = (resp.encoding_type == "url") ? curlpp::unescape(value) : value;

```

[↑ Back to docs](response_cc_docs.md)

### `prefix_filter_rule`

```
        if (strcmp(name, "prefix") == 0) {
          cfg.prefix_filter_rule = PrefixFilterRule(value);
        } else {
```

[↑ Back to docs](response_cc_docs.md)

### `priority`

```
      value = text.node().value();
      rrule.priority = Integer(std::stoi(value));
    }
```

[↑ Back to docs](response_cc_docs.md)

### `pugi`

```
#include <map>
#include <pugixml.hpp>
#include <string>
```

[↑ Back to docs](response_cc_docs.md)

### `pugixml`

```
#include <map>
#include <pugixml.hpp>
#include <string>
```

[↑ Back to docs](response_cc_docs.md)

### `push_back`

```

    buckets.push_back(Bucket(std::move(name), std::move(creation_date)));
  }
```

[↑ Back to docs](response_cc_docs.md)


## Q

### `Queue`

```

  auto queues = root.node().select_nodes("QueueConfiguration");
  for (auto queue : queues) {
```

[↑ Back to docs](response_cc_docs.md)

### `QueueConfig`

```

  auto queues = root.node().select_nodes("QueueConfiguration");
  for (auto queue : queues) {
```

[↑ Back to docs](response_cc_docs.md)

### `QueueConfiguration`

```

  auto queues = root.node().select_nodes("QueueConfiguration");
  for (auto queue : queues) {
```

[↑ Back to docs](response_cc_docs.md)

### `queue`

```

  auto queues = root.node().select_nodes("QueueConfiguration");
  for (auto queue : queues) {
```

[↑ Back to docs](response_cc_docs.md)

### `queue_config_list`

```

    config.queue_config_list.push_back(cfg);
  }
```

[↑ Back to docs](response_cc_docs.md)

### `queues`

```

  auto queues = root.node().select_nodes("QueueConfiguration");
  for (auto queue : queues) {
```

[↑ Back to docs](response_cc_docs.md)


## R

### `RemoveObjectsResponse`

```

RemoveObjectsResponse RemoveObjectsResponse::ParseXML(std::string_view data) {
  RemoveObjectsResponse resp;
```

[↑ Back to docs](response_cc_docs.md)

### `ReplicaKmsKeyID`

```
      text = destination.node().select_node(
          "EncryptionConfiguration/ReplicaKmsKeyID/text()");
      rrule.destination.encryption_config.re...
```

[↑ Back to docs](response_cc_docs.md)

### `ReplicationConfig`

```
    std::string_view data) {
  ReplicationConfig config;

```

[↑ Back to docs](response_cc_docs.md)

### `ReplicationConfiguration`

```
  }
  auto root = xdoc.select_node("/ReplicationConfiguration");

```

[↑ Back to docs](response_cc_docs.md)

### `ReplicationRule`

```
  for (auto& rule : rules) {
    ReplicationRule rrule;

```

[↑ Back to docs](response_cc_docs.md)

### `ReplicationTime`

```
    }
    if (destination.node().select_node("ReplicationTime")) {
      rrule.destination.replication_time.Enable();
```

[↑ Back to docs](response_cc_docs.md)

### `RequestId`

```

  text = root.node().select_node("RequestId/text()");
  resp.request_id = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `Resource`

```

  text = root.node().select_node("Resource/text()");
  resp.resource = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `Response`

```

Response::Response() {}

```

[↑ Back to docs](response_cc_docs.md)

### `Role`

```

  if (root.node().select_node("Role")) {
    text = root.node().select_node("Role/text()");
```

[↑ Back to docs](response_cc_docs.md)

### `Rule`

```
    if (common.node().select_node("Filter")) {
      auto filters = common.node().select_nodes("Filter/S3Key/FilterRule");
      for (auto filter : fi...
```

[↑ Back to docs](response_cc_docs.md)

### `replica_kms_key_id`

```
          "EncryptionConfiguration/ReplicaKmsKeyID/text()");
      rrule.destination.encryption_config.replica_kms_key_id =
          text.node().valu...
```

[↑ Back to docs](response_cc_docs.md)

### `replication_time`

```
    if (destination.node().select_node("ReplicationTime")) {
      rrule.destination.replication_time.Enable();

```

[↑ Back to docs](response_cc_docs.md)

### `request_id`

```
  text = root.node().select_node("RequestId/text()");
  resp.request_id = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](response_cc_docs.md)

### `resource`

```
  text = root.node().select_node("Resource/text()");
  resp.resource = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `resp`

```

#include "miniocpp/response.h"

```

[↑ Back to docs](response_cc_docs.md)

### `response`

```

#include "miniocpp/response.h"

```

[↑ Back to docs](response_cc_docs.md)

### `result`

```
  pugi::xml_document xdoc;
  pugi::xml_parse_result result = xdoc.load_string(data.data());
  if (!result) {
```

[↑ Back to docs](response_cc_docs.md)

### `return`

```
error::Error Response::Error() const {
  if (err_) return err_;
  if (!code.empty()) {
```

[↑ Back to docs](response_cc_docs.md)

### `role`

```
    text = root.node().select_node("Role/text()");
    config.role = text.node().value();
  }
```

[↑ Back to docs](response_cc_docs.md)

### `root`

```

  auto root = xdoc.select_node("/Error");
  pugi::xpath_node text;
```

[↑ Back to docs](response_cc_docs.md)

### `rrule`

```
  for (auto& rule : rules) {
    ReplicationRule rrule;

```

[↑ Back to docs](response_cc_docs.md)

### `rule`

```
        if (strcmp(name, "prefix") == 0) {
          cfg.prefix_filter_rule = PrefixFilterRule(value);
        } else {
```

[↑ Back to docs](response_cc_docs.md)

### `rules`

```

  auto rules = root.node().select_nodes("Rule");
  for (auto& rule : rules) {
```

[↑ Back to docs](response_cc_docs.md)


## S

### `S3Key`

```
    if (common.node().select_node("Filter")) {
      auto filters = common.node().select_nodes("Filter/S3Key/FilterRule");
      for (auto filter : fi...
```

[↑ Back to docs](response_cc_docs.md)

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](response_cc_docs.md)

### `SSEAlgorithm`

```

  pugi::xpath_node text = root.node().select_node("SSEAlgorithm/text()");
  config.sse_algorithm = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `SUCCESS`

```
  }
  return error::SUCCESS;
}
```

[↑ Back to docs](response_cc_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](response_cc_docs.md)

### `ServerSideEncryptionConfiguration`

```
  auto root = xdoc.select_node(
      "/ServerSideEncryptionConfiguration/Rule"
      "/ApplyServerSideEncryptionByDefault");
```

[↑ Back to docs](response_cc_docs.md)

### `Size`

```

      text = content.node().select_node("Size/text()");
      value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `SourceSelectionCriteria`

```

    if (rule.node().select_node("SourceSelectionCriteria")) {
      rrule.source_selection_criteria.Enable();
```

[↑ Back to docs](response_cc_docs.md)

### `SseConfig`

```
    std::string_view data) {
  SseConfig config;

```

[↑ Back to docs](response_cc_docs.md)

### `SseKmsEncryptedObjects`

```
      if (rule.node().select_node(
              "SourceSelectionCriteria/SseKmsEncryptedObjects")) {
        text = rule.node().select_node(
```

[↑ Back to docs](response_cc_docs.md)

### `StartAfter`

```

    text = root.node().select_node("StartAfter/text()");
    value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `Status`

```

    text = rule.node().select_node("Status/text()");
    value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](response_cc_docs.md)

### `StorageClass`

```

      text = content.node().select_node("StorageClass/text()");
      item.storage_class = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `StringToBool`

```
  value = text.node().value();
  if (!value.empty()) resp.is_truncated = utils::StringToBool(value);

```

[↑ Back to docs](response_cc_docs.md)

### `SuffixFilterRule`

```
        } else {
          cfg.suffix_filter_rule = SuffixFilterRule(value);
        }
```

[↑ Back to docs](response_cc_docs.md)

### `select_node`

```

  auto root = xdoc.select_node("/Error");
  pugi::xpath_node text;
```

[↑ Back to docs](response_cc_docs.md)

### `select_nodes`

```
  pugi::xpath_node_set xnodes =
      xdoc.select_nodes("/ListAllMyBucketsResult/Buckets/Bucket");
  for (auto xnode : xnodes) {
```

[↑ Back to docs](response_cc_docs.md)

### `size`

```
      value = text.node().value();
      if (!value.empty()) item.size = static_cast<size_t>(std::stoull(value));

```

[↑ Back to docs](response_cc_docs.md)

### `size_t`

```
      value = text.node().value();
      if (!value.empty()) item.size = static_cast<size_t>(std::stoull(value));

```

[↑ Back to docs](response_cc_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](response_cc_docs.md)

### `source_selection_criteria`

```
    if (rule.node().select_node("SourceSelectionCriteria")) {
      rrule.source_selection_criteria.Enable();
      if (rule.node().select_node(
```

[↑ Back to docs](response_cc_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](response_cc_docs.md)

### `sse_algorithm`

```
  pugi::xpath_node text = root.node().select_node("SSEAlgorithm/text()");
  config.sse_algorithm = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `sse_kms_encrypted_objects_status`

```
        value = text.node().value();
        rrule.source_selection_criteria.sse_kms_encrypted_objects_status =
            (value == "Enabled");
```

[↑ Back to docs](response_cc_docs.md)

### `start_after`

```
    value = text.node().value();
    resp.start_after =
        (resp.encoding_type == "url") ? curlpp::unescape(value) : value;
```

[↑ Back to docs](response_cc_docs.md)

### `static_cast`

```
  value = text.node().value();
  if (!value.empty()) resp.max_keys = static_cast<unsigned>(std::stoul(value));

```

[↑ Back to docs](response_cc_docs.md)

### `status`

```
  }
  if (status_code && (status_code < 200 || status_code > 299)) {
    return error::Error("failed with HTTP status code " +
```

[↑ Back to docs](response_cc_docs.md)

### `status_code`

```
  }
  if (status_code && (status_code < 200 || status_code > 299)) {
    return error::Error("failed with HTTP status code " +
```

[↑ Back to docs](response_cc_docs.md)

### `std`

```
    return error::Error("failed with HTTP status code " +
                        std::to_string(status_code));
  }
```

[↑ Back to docs](response_cc_docs.md)

### `stoi`

```
      value = text.node().value();
      rrule.priority = Integer(std::stoi(value));
    }
```

[↑ Back to docs](response_cc_docs.md)

### `storage_class`

```
      text = content.node().select_node("StorageClass/text()");
      item.storage_class = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `stoul`

```
  value = text.node().value();
  if (!value.empty()) resp.max_keys = static_cast<unsigned>(std::stoul(value));

```

[↑ Back to docs](response_cc_docs.md)

### `stoull`

```
      value = text.node().value();
      if (!value.empty()) item.size = static_cast<size_t>(std::stoull(value));

```

[↑ Back to docs](response_cc_docs.md)

### `strcmp`

```

        if (strcmp(name, "prefix") == 0) {
          cfg.prefix_filter_rule = PrefixFilterRule(value);
```

[↑ Back to docs](response_cc_docs.md)

### `string`

```

#include <cstring>
#include <curlpp/cURLpp.hpp>
```

[↑ Back to docs](response_cc_docs.md)

### `string_view`

```

Response Response::ParseXML(std::string_view data, int status_code,
                            utils::Multimap headers) {
```

[↑ Back to docs](response_cc_docs.md)

### `suffix_filter_rule`

```
        } else {
          cfg.suffix_filter_rule = SuffixFilterRule(value);
        }
```

[↑ Back to docs](response_cc_docs.md)


## T

### `Tag`

```

  text = root.node().select_node("ETag/text()");
  resp.etag = utils::Trim(text.node().value(), '"');
```

[↑ Back to docs](response_cc_docs.md)

### `TagSet`

```
  }
  auto tags = xdoc.select_nodes("/Tagging/TagSet/Tag");

```

[↑ Back to docs](response_cc_docs.md)

### `Tagging`

```
  }
  auto tags = xdoc.select_nodes("/Tagging/TagSet/Tag");

```

[↑ Back to docs](response_cc_docs.md)

### `Time`

```
    std::string name;
    utils::UtcTime creation_date;
    if (auto node = xnode.node().select_node("Name/text()").node()) {
```

[↑ Back to docs](response_cc_docs.md)

### `Topic`

```

  auto topics = root.node().select_nodes("TopicConfiguration");
  for (auto topic : topics) {
```

[↑ Back to docs](response_cc_docs.md)

### `TopicConfig`

```

  auto topics = root.node().select_nodes("TopicConfiguration");
  for (auto topic : topics) {
```

[↑ Back to docs](response_cc_docs.md)

### `TopicConfiguration`

```

  auto topics = root.node().select_nodes("TopicConfiguration");
  for (auto topic : topics) {
```

[↑ Back to docs](response_cc_docs.md)

### `Transition`

```

    if (rule.node().select_node("NoncurrentVersionTransition")) {
      text = rule.node().select_node(
```

[↑ Back to docs](response_cc_docs.md)

### `Trim`

```
  text = root.node().select_node("ETag/text()");
  resp.etag = utils::Trim(text.node().value(), '"');

```

[↑ Back to docs](response_cc_docs.md)

### `tag`

```
  text = root.node().select_node("ETag/text()");
  resp.etag = utils::Trim(text.node().value(), '"');

```

[↑ Back to docs](response_cc_docs.md)

### `tags`

```
        if (filter.node().select_node("And/Tag")) {
          auto tags = root.node().select_nodes("And/Tag");
          for (auto& tag : tags) {
```

[↑ Back to docs](response_cc_docs.md)

### `text`

```
  auto root = xdoc.select_node("/Error");
  pugi::xpath_node text;

```

[↑ Back to docs](response_cc_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](response_cc_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_cc_docs.md)

### `time_minutes`

```
      value = text.node().value();
      rrule.destination.replication_time.time_minutes =
          static_cast<unsigned>(std::stoul(value));
```

[↑ Back to docs](response_cc_docs.md)

### `to_string`

```
    return error::Error("failed with HTTP status code " +
                        std::to_string(status_code));
  }
```

[↑ Back to docs](response_cc_docs.md)

### `topic`

```

  auto topics = root.node().select_nodes("TopicConfiguration");
  for (auto topic : topics) {
```

[↑ Back to docs](response_cc_docs.md)

### `topic_config_list`

```

    config.topic_config_list.push_back(cfg);
  }
```

[↑ Back to docs](response_cc_docs.md)

### `topics`

```

  auto topics = root.node().select_nodes("TopicConfiguration");
  for (auto topic : topics) {
```

[↑ Back to docs](response_cc_docs.md)

### `transition_date`

```
        text = rule.node().select_node("Transition/Date/text()");
        lrule.transition_date =
            utils::UtcTime::FromISO8601UTC(text.node...
```

[↑ Back to docs](response_cc_docs.md)

### `transition_days`

```
        value = text.node().value();
        lrule.transition_days = std::stoi(value);
      }
```

[↑ Back to docs](response_cc_docs.md)

### `transition_storage_class`

```
          "NoncurrentVersionTransition/StorageClass/text()");
      lrule.noncurrent_version_transition_storage_class = text.node().value();
    }
```

[↑ Back to docs](response_cc_docs.md)

### `true`

```

    item.is_prefix = true;

```

[↑ Back to docs](response_cc_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](response_cc_docs.md)

### `types`

```
#include "miniocpp/error.h"
#include "miniocpp/types.h"
#include "miniocpp/utils.h"
```

[↑ Back to docs](response_cc_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](response_cc_docs.md)

### `UserMetadata`

```

      auto user_metadata = content.node().select_node("UserMetadata");
      for (auto metadata = user_metadata.node().first_child(); metadata;
```

[↑ Back to docs](response_cc_docs.md)

### `UtcTime`

```
    std::string name;
    utils::UtcTime creation_date;
    if (auto node = xnode.node().select_node("Name/text()").node()) {
```

[↑ Back to docs](response_cc_docs.md)

### `unable`

```
  if (!result) {
    resp.err_ = error::Error("unable to parse XML; " + std::string(data));
    return resp;
```

[↑ Back to docs](response_cc_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](response_cc_docs.md)

### `unescape`

```
  value = text.node().value();
  resp.prefix = (resp.encoding_type == "url") ? curlpp::unescape(value) : value;

```

[↑ Back to docs](response_cc_docs.md)

### `unsigned`

```
  value = text.node().value();
  if (!value.empty()) resp.max_keys = static_cast<unsigned>(std::stoul(value));

```

[↑ Back to docs](response_cc_docs.md)

### `url`

```
#include <cstring>
#include <curlpp/cURLpp.hpp>
#include <list>
```

[↑ Back to docs](response_cc_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_cc_docs.md)

### `user_metadata`

```

      auto user_metadata = content.node().select_node("UserMetadata");
      for (auto metadata = user_metadata.node().first_child(); metadata;
```

[↑ Back to docs](response_cc_docs.md)

### `utils`

```
#include "miniocpp/types.h"
#include "miniocpp/utils.h"

```

[↑ Back to docs](response_cc_docs.md)


## V

### `Value`

```

        text = filter.node().select_node("Value/text()");
        auto value = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](response_cc_docs.md)

### `VersionId`

```

    text = root.node().select_node("VersionIdMarker/text()");
    resp.version_id_marker = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `VersionIdMarker`

```

    text = root.node().select_node("VersionIdMarker/text()");
    resp.version_id_marker = text.node().value();
```

[↑ Back to docs](response_cc_docs.md)

### `value`

```
  text = root.node().select_node("Code/text()");
  resp.code = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `version`

```
CompleteMultipartUploadResponse CompleteMultipartUploadResponse::ParseXML(
    std::string_view data, std::string version_id) {
  CompleteMultipartUpl...
```

[↑ Back to docs](response_cc_docs.md)

### `version_id`

```
CompleteMultipartUploadResponse CompleteMultipartUploadResponse::ParseXML(
    std::string_view data, std::string version_id) {
  CompleteMultipartUpl...
```

[↑ Back to docs](response_cc_docs.md)

### `version_id_marker`

```
    text = root.node().select_node("VersionIdMarker/text()");
    resp.version_id_marker = text.node().value();

```

[↑ Back to docs](response_cc_docs.md)

### `void`

```
                      std::list<Item>& items, pugi::xpath_node_set& contents,
                      bool is_delete_marker) -> void {
    for (auto con...
```

[↑ Back to docs](response_cc_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_cc_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_cc_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_cc_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](response_cc_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](response_cc_docs.md)


## X

### `XML`

```

Response Response::ParseXML(std::string_view data, int status_code,
                            utils::Multimap headers) {
```

[↑ Back to docs](response_cc_docs.md)

### `xdoc`

```

  pugi::xml_document xdoc;
  pugi::xml_parse_result result = xdoc.load_string(data.data());
```

[↑ Back to docs](response_cc_docs.md)

### `xml_document`

```

  pugi::xml_document xdoc;
  pugi::xml_parse_result result = xdoc.load_string(data.data());
```

[↑ Back to docs](response_cc_docs.md)

### `xml_parse_result`

```
  pugi::xml_document xdoc;
  pugi::xml_parse_result result = xdoc.load_string(data.data());
  if (!result) {
```

[↑ Back to docs](response_cc_docs.md)

### `xnode`

```
  }
  pugi::xpath_node_set xnodes =
      xdoc.select_nodes("/ListAllMyBucketsResult/Buckets/Bucket");
```

[↑ Back to docs](response_cc_docs.md)

### `xnodes`

```
  }
  pugi::xpath_node_set xnodes =
      xdoc.select_nodes("/ListAllMyBucketsResult/Buckets/Bucket");
```

[↑ Back to docs](response_cc_docs.md)

### `xpath`

```
  auto root = xdoc.select_node("/Error");
  pugi::xpath_node text;

```

[↑ Back to docs](response_cc_docs.md)

### `xpath_node`

```
  auto root = xdoc.select_node("/Error");
  pugi::xpath_node text;

```

[↑ Back to docs](response_cc_docs.md)

### `xpath_node_set`

```
  }
  pugi::xpath_node_set xnodes =
      xdoc.select_nodes("/ListAllMyBucketsResult/Buckets/Bucket");
```

[↑ Back to docs](response_cc_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](response_cc_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_cc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
