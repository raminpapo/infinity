# Keywords Index: pg_protocol_handler_impl.cpp

**Source:** `src/network/pg_protocol_handler_impl.cpp`
**Total Keywords:** 208

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `AUTHENTICATION_ERROR_CODE`

```
    // length = LENGTH FIELD + Authentication response code
    constexpr u32 AUTHENTICATION_ERROR_CODE = 0;
    buffer_writer_.send_value_u32(LENGTH_...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `Add`

```
    // Always successful
    // TODO: Add real authentication workflow.
    buffer_writer_.send_value_u32(AUTHENTICATION_ERROR_CODE);
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `Always`

```

    // Always successful
    // TODO: Add real authentication workflow.
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `Authentication`

```
void PGProtocolHandler::send_authentication() {
    buffer_writer_.send_value_u8(static_cast<u8>(PGMessageType::kAuthentication));

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `asio`

```

PGProtocolHandler::PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : buffer_reader_(socket), buffer_writer_(socket) {}...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `attribute`

```
    buffer_writer_.send_value_u32(0); // No OID for the table;
    buffer_writer_.send_value_u16(0); // No attribute number;

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `authentication`

```

void PGProtocolHandler::send_authentication() {
    buffer_writer_.send_value_u8(static_cast<u8>(PGMessageType::kAuthentication));
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `auto`

```
    constexpr u32 SSL_MESSAGE_VERSION = 80877103u;
    const auto length = buffer_reader_.read_value_u32();
    const auto version = buffer_reader_.re...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `body`

```

void PGProtocolHandler::read_startup_body(const u32 body_size) {
    // TODO: Need to check the startup message which contains information from the c...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `body_size`

```

void PGProtocolHandler::read_startup_body(const u32 body_size) {
    // TODO: Need to check the startup message which contains information from the c...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `boost`

```
import :pg_protocol_handler;
import :boost;
import :pg_message;
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `buffer_reader_`

```

PGProtocolHandler::PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : buffer_reader_(socket), buffer_writer_(socket) {}...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `buffer_writer_`

```

PGProtocolHandler::PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : buffer_reader_(socket), buffer_writer_(socket) {}...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `char`

```
        // Now we said not support ssl
        buffer_writer_.send_value_u8(static_cast<unsigned char>(PGMessageType::kSSLNo));
        buffer_writer_...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `check`

```
void PGProtocolHandler::read_startup_body(const u32 body_size) {
    // TODO: Need to check the startup message which contains information from the cm...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `cmd`

```
void PGProtocolHandler::read_startup_body(const u32 body_size) {
    // TODO: Need to check the startup message which contains information from the cm...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `code`

```

    // length = LENGTH FIELD + Authentication response code
    constexpr u32 AUTHENTICATION_ERROR_CODE = 0;
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `column`

```

void PGProtocolHandler::SendDescriptionHeader(u32 total_column_name_length, u32 column_count) {
    // https://www.postgresql.org/docs/14/static/prot...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `column_count`

```

void PGProtocolHandler::SendDescriptionHeader(u32 total_column_name_length, u32 column_count) {
    // https://www.postgresql.org/docs/14/static/prot...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `column_name`

```

void PGProtocolHandler::SendDescriptionHeader(u32 total_column_name_length, u32 column_count) {
    // https://www.postgresql.org/docs/14/static/prot...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `columns`

```

    // Length + column count + values for each columns
    u32 message_size = LENGTH_FIELD_SIZE + sizeof(u16) + column_count * (sizeof('\0') + 3 * si...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `command_length`

```
std::string PGProtocolHandler::read_command_body() {
    const auto command_length = buffer_reader_.read_value_u32() - LENGTH_FIELD_SIZE;
    return b...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `complete_message`

```

void PGProtocolHandler::SendComplete(const std::string &complete_message) {
    // Field length + message size + null terminator
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `const`

```

PGProtocolHandler::PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : buffer_reader_(socket), buffer_writer_(socket) {}...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `constexpr`

```
u32 PGProtocolHandler::read_startup_header() {
    constexpr u32 SSL_MESSAGE_VERSION = 80877103u;
    const auto length = buffer_reader_.read_value_u3...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `contains`

```
void PGProtocolHandler::read_startup_body(const u32 body_size) {
    // TODO: Need to check the startup message which contains information from the cm...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `count`

```

void PGProtocolHandler::SendDescriptionHeader(u32 total_column_name_length, u32 column_count) {
    // https://www.postgresql.org/docs/14/static/prot...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## D

### `default`

```

PGProtocolHandler::~PGProtocolHandler() = default;

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `docs`

```
void PGProtocolHandler::SendDescriptionHeader(u32 total_column_name_length, u32 column_count) {
    // https://www.postgresql.org/docs/14/static/proto...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## E

### `Error`

```
    // message header
    buffer_writer_.send_value_u8(static_cast<u8>(PGMessageType::kError));

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `each`

```

    // Length + column count + values for each columns
    u32 message_size = LENGTH_FIELD_SIZE + sizeof(u16) + column_count * (sizeof('\0') + 3 * si...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `else`

```
        return read_startup_header();
    } else {
        return length - 2 * LENGTH_FIELD_SIZE;
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `ending`

```

    // message ending terminator
    buffer_writer_.send_value_u8(NULL_END);
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `error`

```

void PGProtocolHandler::send_error_response(const std::unordered_map<PGMessageType, std::string> &error_response_map) {
    // message header
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `error_response_map`

```

void PGProtocolHandler::send_error_response(const std::unordered_map<PGMessageType, std::string> &error_response_map) {
    // message header
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## F

### `FIELD`

```
    } else {
        return length - 2 * LENGTH_FIELD_SIZE;
    }
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `Field`

```
void PGProtocolHandler::SendComplete(const std::string &complete_message) {
    // Field length + message size + null terminator
    u32 message_size ...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `field`

```
    buffer_writer_.send_value_u8(static_cast<u8>(PGMessageType::kParameterStatus));
    // length field size + key size + 1 null terminator + value si...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `first`

```
    for (const auto &error : error_response_map) {
        buffer_writer_.send_value_u8(static_cast<u8>(error.first));
        buffer_writer_.send_str...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `flush`

```
        buffer_writer_.send_value_u8(static_cast<unsigned char>(PGMessageType::kSSLNo));
        buffer_writer_.flush();
        return read_startup_h...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `format`

```
void PGProtocolHandler::read_startup_body(const u32 body_size) {
    // TODO: Need to check the startup message which contains information from the cm...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `formats`

```
void PGProtocolHandler::SendDescriptionHeader(u32 total_column_name_length, u32 column_count) {
    // https://www.postgresql.org/docs/14/static/proto...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `from`

```
void PGProtocolHandler::read_startup_body(const u32 body_size) {
    // TODO: Need to check the startup message which contains information from the cm...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## G

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## H

### `has_value`

```
        const std::optional<std::string> &value_string = values_as_strings[idx];
        if (value_string.has_value()) {
            const std::string...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `header`

```

u32 PGProtocolHandler::read_startup_header() {
    constexpr u32 SSL_MESSAGE_VERSION = 80877103u;
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `html`

```
void PGProtocolHandler::SendDescriptionHeader(u32 total_column_name_length, u32 column_count) {
    // https://www.postgresql.org/docs/14/static/proto...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `idx`

```

    for (u16 idx = 0; idx < column_count; ++idx) {
        const std::optional<std::string> &value_string = values_as_strings[idx];
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `import`

```

import :pg_protocol_handler;
import :boost;
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:pg_protocol_handler.impl;

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:pg_protocol_handler.impl;

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `information`

```
void PGProtocolHandler::read_startup_body(const u32 body_size) {
    // TODO: Need to check the startup message which contains information from the cm...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `key`

```

void PGProtocolHandler::send_parameter(const std::string &key, const std::string &value) {
    buffer_writer_.send_value_u8(static_cast<u8>(PGMessage...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## L

### `LENGTH`

```
    } else {
        return length - 2 * LENGTH_FIELD_SIZE;
    }
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `LENGTH_FIELD_SIZE`

```
    } else {
        return length - 2 * LENGTH_FIELD_SIZE;
    }
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `Length`

```

    message_size += LENGTH_FIELD_SIZE + 1; // Length field and last null terminator

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `last`

```

    message_size += LENGTH_FIELD_SIZE + 1; // Length field and last null terminator

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `length`

```
    constexpr u32 SSL_MESSAGE_VERSION = 80877103u;
    const auto length = buffer_reader_.read_value_u32();
    const auto version = buffer_reader_.re...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## M

### `Message`

```
        // Now we said not support ssl
        buffer_writer_.send_value_u8(static_cast<unsigned char>(PGMessageType::kSSLNo));
        buffer_writer_...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `message`

```
import :boost;
import :pg_message;

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `message_size`

```

    u32 message_size = 0;
    for (const auto &error : error_response_map) {
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `modifier`

```
    buffer_writer_.send_value_u16(width);     // Type width
    buffer_writer_.send_value_i32(-1);        // No modifier
    buffer_writer_.send_value...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `module`

```

module infinity_core:pg_protocol_handler.impl;

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## N

### `NULL_END`

```
    // message ending terminator
    buffer_writer_.send_value_u8(NULL_END);
    buffer_writer_.flush();
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `Need`

```
void PGProtocolHandler::read_startup_body(const u32 body_size) {
    // TODO: Need to check the startup message which contains information from the cm...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `Now`

```
        // TODO: support SSL
        // Now we said not support ssl
        buffer_writer_.send_value_u8(static_cast<unsigned char>(PGMessageType::kSS...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `Null`

```
    // TODO: Need to check the startup message which contains information from the cmd by user.
    buffer_reader_.read_string(body_size, NullTerminat...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `NullTerminator`

```
    // TODO: Need to check the startup message which contains information from the cmd by user.
    buffer_reader_.read_string(body_size, NullTerminat...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `Number`

```

    // Number of columns in row
    buffer_writer_.send_value_u16(column_count);
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `null`

```
    buffer_writer_.send_value_u8(static_cast<u8>(PGMessageType::kParameterStatus));
    // length field size + key size + 1 null terminator + value si...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `number`

```
    buffer_writer_.send_value_u32(0); // No OID for the table;
    buffer_writer_.send_value_u16(0); // No attribute number;

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## O

### `OID`

```

    buffer_writer_.send_value_u32(0); // No OID for the table;
    buffer_writer_.send_value_u16(0); // No attribute number;
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `object_id`

```

void PGProtocolHandler::SendDescription(const std::string &column_name, u32 object_id, u16 width) {
    buffer_writer_.send_string(column_name);
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `optional`

```

void PGProtocolHandler::SendData(const std::vector<std::optional<std::string>> &values_as_strings, u64 string_length_sum) {
    // https://www.postgr...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## P

### `PGMessageType`

```
        // Now we said not support ssl
        buffer_writer_.send_value_u8(static_cast<unsigned char>(PGMessageType::kSSLNo));
        buffer_writer_...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `PGProtocolHandler`

```

PGProtocolHandler::PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : buffer_reader_(socket), buffer_writer_(socket) {}...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `pg_message`

```
import :boost;
import :pg_message;

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `pg_protocol_handler`

```

module infinity_core:pg_protocol_handler.impl;

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `postgresql`

```
void PGProtocolHandler::SendDescriptionHeader(u32 total_column_name_length, u32 column_count) {
    // https://www.postgresql.org/docs/14/static/proto...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `protocol`

```

module infinity_core:pg_protocol_handler.impl;

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## R

### `read_command_body`

```

std::string PGProtocolHandler::read_command_body() {
    const auto command_length = buffer_reader_.read_value_u32() - LENGTH_FIELD_SIZE;
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `read_command_type`

```

PGMessageType PGProtocolHandler::read_command_type() { return static_cast<PGMessageType>(buffer_reader_.read_value_i8()); }

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `read_startup_body`

```

void PGProtocolHandler::read_startup_body(const u32 body_size) {
    // TODO: Need to check the startup message which contains information from the c...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `read_startup_header`

```

u32 PGProtocolHandler::read_startup_header() {
    constexpr u32 SSL_MESSAGE_VERSION = 80877103u;
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `read_string`

```
    // TODO: Need to check the startup message which contains information from the cmd by user.
    buffer_reader_.read_string(body_size, NullTerminat...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `read_value_i8`

```

PGMessageType PGProtocolHandler::read_command_type() { return static_cast<PGMessageType>(buffer_reader_.read_value_i8()); }

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `read_value_u32`

```
    constexpr u32 SSL_MESSAGE_VERSION = 80877103u;
    const auto length = buffer_reader_.read_value_u32();
    const auto version = buffer_reader_.re...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `real`

```
    // Always successful
    // TODO: Add real authentication workflow.
    buffer_writer_.send_value_u32(AUTHENTICATION_ERROR_CODE);
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `response`

```

    // length = LENGTH FIELD + Authentication response code
    constexpr u32 AUTHENTICATION_ERROR_CODE = 0;
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `return`

```
        buffer_writer_.flush();
        return read_startup_header();
    } else {
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `row`

```

    // Number of columns in row
    buffer_writer_.send_value_u16(column_count);
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## S

### `SSL`

```
u32 PGProtocolHandler::read_startup_header() {
    constexpr u32 SSL_MESSAGE_VERSION = 80877103u;
    const auto length = buffer_reader_.read_value_u3...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `SSL_MESSAGE_VERSION`

```
u32 PGProtocolHandler::read_startup_header() {
    constexpr u32 SSL_MESSAGE_VERSION = 80877103u;
    const auto length = buffer_reader_.read_value_u3...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `SendComplete`

```

void PGProtocolHandler::SendComplete(const std::string &complete_message) {
    // Field length + message size + null terminator
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `SendData`

```

void PGProtocolHandler::SendData(const std::vector<std::optional<std::string>> &values_as_strings, u64 string_length_sum) {
    // https://www.postgr...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `SendDescription`

```

void PGProtocolHandler::SendDescriptionHeader(u32 total_column_name_length, u32 column_count) {
    // https://www.postgresql.org/docs/14/static/prot...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `SendDescriptionHeader`

```

void PGProtocolHandler::SendDescriptionHeader(u32 total_column_name_length, u32 column_count) {
    // https://www.postgresql.org/docs/14/static/prot...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `said`

```
        // TODO: support SSL
        // Now we said not support ssl
        buffer_writer_.send_value_u8(static_cast<unsigned char>(PGMessageType::kSS...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `second`

```
    for (const auto &error : error_response_map) {
        message_size += error.second.size() + 1u + sizeof(PGMessageType); // Error message string +...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `send_authentication`

```

void PGProtocolHandler::send_authentication() {
    buffer_writer_.send_value_u8(static_cast<u8>(PGMessageType::kAuthentication));
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `send_error_response`

```

void PGProtocolHandler::send_error_response(const std::unordered_map<PGMessageType, std::string> &error_response_map) {
    // message header
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `send_parameter`

```

void PGProtocolHandler::send_parameter(const std::string &key, const std::string &value) {
    buffer_writer_.send_value_u8(static_cast<u8>(PGMessage...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `send_ready_for_query`

```

void PGProtocolHandler::send_ready_for_query() {
    buffer_writer_.send_value_i8(static_cast<char>(PGMessageType::kReadyForQuery));
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `send_string`

```
    buffer_writer_.send_value_u32(static_cast<u32>(LENGTH_FIELD_SIZE + key.size() + value.size() + 2u));
    buffer_writer_.send_string(key, NullTermi...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `send_value_i16`

```
    buffer_writer_.send_value_i32(-1);        // No modifier
    buffer_writer_.send_value_i16(0);         // Text format
}
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `send_value_i32`

```
    buffer_writer_.send_value_u16(width);     // Type width
    buffer_writer_.send_value_i32(-1);        // No modifier
    buffer_writer_.send_value...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `send_value_i8`

```
void PGProtocolHandler::send_ready_for_query() {
    buffer_writer_.send_value_i8(static_cast<char>(PGMessageType::kReadyForQuery));
    buffer_writer...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `send_value_u16`

```
    buffer_writer_.send_value_u32(message_size);
    buffer_writer_.send_value_u16(column_count);
}
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `send_value_u32`

```
    constexpr u32 AUTHENTICATION_ERROR_CODE = 0;
    buffer_writer_.send_value_u32(LENGTH_FIELD_SIZE + sizeof(AUTHENTICATION_ERROR_CODE));

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `send_value_u8`

```
        // Now we said not support ssl
        buffer_writer_.send_value_u8(static_cast<unsigned char>(PGMessageType::kSSLNo));
        buffer_writer_...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `shared_ptr`

```

PGProtocolHandler::PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : buffer_reader_(socket), buffer_writer_(socket) {}...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `size`

```

void PGProtocolHandler::read_startup_body(const u32 body_size) {
    // TODO: Need to check the startup message which contains information from the c...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `sizeof`

```
    constexpr u32 AUTHENTICATION_ERROR_CODE = 0;
    buffer_writer_.send_value_u32(LENGTH_FIELD_SIZE + sizeof(AUTHENTICATION_ERROR_CODE));

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `socket`

```

PGProtocolHandler::PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : buffer_reader_(socket), buffer_writer_(socket) {}...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `ssl`

```
        // TODO: support SSL
        // Now we said not support ssl
        buffer_writer_.send_value_u8(static_cast<unsigned char>(PGMessageType::kSS...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `startup`

```

u32 PGProtocolHandler::read_startup_header() {
    constexpr u32 SSL_MESSAGE_VERSION = 80877103u;
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `static`

```
        // Now we said not support ssl
        buffer_writer_.send_value_u8(static_cast<unsigned char>(PGMessageType::kSSLNo));
        buffer_writer_...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `static_cast`

```
        // Now we said not support ssl
        buffer_writer_.send_value_u8(static_cast<unsigned char>(PGMessageType::kSSLNo));
        buffer_writer_...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `std`

```

PGProtocolHandler::PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : buffer_reader_(socket), buffer_writer_(socket) {}...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `string`

```
    // TODO: Need to check the startup message which contains information from the cmd by user.
    buffer_reader_.read_string(body_size, NullTerminat...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `string_length_sum`

```

void PGProtocolHandler::SendData(const std::vector<std::optional<std::string>> &values_as_strings, u64 string_length_sum) {
    // https://www.postgr...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `successful`

```

    // Always successful
    // TODO: Add real authentication workflow.
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `support`

```
    if (version == SSL_MESSAGE_VERSION) {
        // TODO: support SSL
        // Now we said not support ssl
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## T

### `TODO`

```
    if (version == SSL_MESSAGE_VERSION) {
        // TODO: support SSL
        // Now we said not support ssl
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `Text`

```
    buffer_writer_.send_value_i32(-1);        // No modifier
    buffer_writer_.send_value_i16(0);         // Text format
}
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `TransactionStateType`

```
    buffer_writer_.send_value_i8(static_cast<char>(PGMessageType::kReadyForQuery));
    buffer_writer_.send_value_u32(LENGTH_FIELD_SIZE + sizeof(Trans...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `Type`

```
        // Now we said not support ssl
        buffer_writer_.send_value_u8(static_cast<unsigned char>(PGMessageType::kSSLNo));
        buffer_writer_...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `table`

```

    buffer_writer_.send_value_u32(0); // No OID for the table;
    buffer_writer_.send_value_u16(0); // No attribute number;
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `tcp`

```

PGProtocolHandler::PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : buffer_reader_(socket), buffer_writer_(socket) {}...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `terminator`

```
    buffer_writer_.send_value_u8(static_cast<u8>(PGMessageType::kParameterStatus));
    // length field size + key size + 1 null terminator + value si...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `total_column_name_length`

```

void PGProtocolHandler::SendDescriptionHeader(u32 total_column_name_length, u32 column_count) {
    // https://www.postgresql.org/docs/14/static/prot...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `type`

```

PGMessageType PGProtocolHandler::read_command_type() { return static_cast<PGMessageType>(buffer_reader_.read_value_i8()); }

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `u16`

```
    // Length + column count + values for each columns
    u32 message_size = LENGTH_FIELD_SIZE + sizeof(u16) + column_count * (sizeof('\0') + 3 * siz...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `u32`

```

u32 PGProtocolHandler::read_startup_header() {
    constexpr u32 SSL_MESSAGE_VERSION = 80877103u;
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `u64`

```

void PGProtocolHandler::SendData(const std::vector<std::optional<std::string>> &values_as_strings, u64 string_length_sum) {
    // https://www.postgr...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `unordered_map`

```

void PGProtocolHandler::send_error_response(const std::unordered_map<PGMessageType, std::string> &error_response_map) {
    // message header
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `unsigned`

```
        // Now we said not support ssl
        buffer_writer_.send_value_u8(static_cast<unsigned char>(PGMessageType::kSSLNo));
        buffer_writer_...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `user`

```
void PGProtocolHandler::read_startup_body(const u32 body_size) {
    // TODO: Need to check the startup message which contains information from the cm...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## V

### `Value`

```

            // Value string size
            buffer_writer_.send_value_u32(value_ref.size());
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `value`

```
    constexpr u32 SSL_MESSAGE_VERSION = 80877103u;
    const auto length = buffer_reader_.read_value_u32();
    const auto version = buffer_reader_.re...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `value_ref`

```
        if (value_string.has_value()) {
            const std::string &value_ref = value_string.value();

```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `value_string`

```
    for (u16 idx = 0; idx < column_count; ++idx) {
        const std::optional<std::string> &value_string = values_as_strings[idx];
        if (value_...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `values`

```

    // Length + column count + values for each columns
    u32 message_size = LENGTH_FIELD_SIZE + sizeof(u16) + column_count * (sizeof('\0') + 3 * si...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `values_as_strings`

```

void PGProtocolHandler::SendData(const std::vector<std::optional<std::string>> &values_as_strings, u64 string_length_sum) {
    // https://www.postgr...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `vector`

```

void PGProtocolHandler::SendData(const std::vector<std::optional<std::string>> &values_as_strings, u64 string_length_sum) {
    // https://www.postgr...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `version`

```
    const auto length = buffer_reader_.read_value_u32();
    const auto version = buffer_reader_.read_value_u32();
    if (version == SSL_MESSAGE_VERS...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `void`

```

void PGProtocolHandler::read_startup_body(const u32 body_size) {
    // TODO: Need to check the startup message which contains information from the c...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `which`

```
void PGProtocolHandler::read_startup_body(const u32 body_size) {
    // TODO: Need to check the startup message which contains information from the cm...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `width`

```

void PGProtocolHandler::SendDescription(const std::string &column_name, u32 object_id, u16 width) {
    buffer_writer_.send_string(column_name);
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `without`

```

            // Value without terminator
            buffer_writer_.send_string(value_ref, NullTerminator::kNo);
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `workflow`

```
    // Always successful
    // TODO: Add real authentication workflow.
    buffer_writer_.send_value_u32(AUTHENTICATION_ERROR_CODE);
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
