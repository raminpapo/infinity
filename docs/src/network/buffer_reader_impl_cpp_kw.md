# Keywords Index: buffer_reader_impl.cpp

**Source:** `src/network/buffer_reader_impl.cpp`
**Total Keywords:** 169

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `array`

```
            *socket_,
            std::array<boost::asio::mutable_buffer, 2>{boost::asio::buffer(current_pos_.position_addr(), PG_MSG_BUFFER_SIZE - cu...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `asio`

```
    if ((RingBufferIterator::Distance(start_pos_, current_pos_) < 0) || (start_pos_.position_ == 0)) {
        bytes_read = boost::asio::read(*socket_...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `auto`

```
size_t BufferReader::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `available`

```

    // Get the available size of the buffer;
    const auto available_size = max_capacity() - size();
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `available_size`

```
    // Get the available size of the buffer;
    const auto available_size = max_capacity() - size();

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `BufferReader`

```

size_t BufferReader::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `back`

```
    if (null_terminator == NullTerminator::kYes) {
        if (result.back() != NULL_END) {
            RecoverableError(Status::IOError("Last charact...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `boost`

```

    boost::system::error_code boost_error;

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `boost_error`

```

    boost::system::error_code boost_error;

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `broken_pipe`

```

    if (boost_error == boost::asio::error::broken_pipe || boost_error == boost::asio::error::connection_reset) {
        std::string error_msg = fmt:...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `buffer`

```

module infinity_core:buffer_reader.impl;

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `buffer_reader`

```

module infinity_core:buffer_reader.impl;

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `bytes`

```

void BufferReader::receive_more(size_t bytes) {
    if (size() >= bytes) {
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `bytes_read`

```

    size_t bytes_read{0};

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `Client`

```
    if (boost_error == boost::asio::error::broken_pipe || boost_error == boost::asio::error::connection_reset) {
        std::string error_msg = fmt::...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `ClientClose`

```
        std::string error_msg = fmt::format("Client close the connection: {}", boost_error.message());
        RecoverableError(Status::ClientClose())...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `Copy`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `CopyN`

```

    RingBufferIterator::CopyN(start_pos_, sizeof(i8), reinterpret_cast<char *>(&network_value));
    start_pos_.increment(sizeof(i8));
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `Current`

```
    if (size() >= bytes) {
        // Current data in buffer is enough for reading.
        return;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `char`

```

    RingBufferIterator::CopyN(start_pos_, sizeof(i8), reinterpret_cast<char *>(&network_value));
    start_pos_.increment(sizeof(i8));
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `character`

```
        if (result.back() != NULL_END) {
            RecoverableError(Status::IOError("Last character isn't null."));
        }
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `close`

```
    if (boost_error == boost::asio::error::broken_pipe || boost_error == boost::asio::error::connection_reset) {
        std::string error_msg = fmt::...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `connection`

```

    if (boost_error == boost::asio::error::broken_pipe || boost_error == boost::asio::error::connection_reset) {
        std::string error_msg = fmt:...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `connection_reset`

```

    if (boost_error == boost::asio::error::broken_pipe || boost_error == boost::asio::error::connection_reset) {
        std::string error_msg = fmt:...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `const`

```

size_t BufferReader::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `current_pos_`

```
size_t BufferReader::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `current_size`

```
size_t BufferReader::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## D

### `Distance`

```
size_t BufferReader::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `data`

```
std::string BufferReader::read_string() {
    auto end_pos = RingBufferIterator(data_);
    std::string result;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `data_`

```
std::string BufferReader::read_string() {
    auto end_pos = RingBufferIterator(data_);
    std::string result;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `default_values`

```
import :infinity_exception;
import :default_values;
import :status;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `dereference`

```

    while (end_pos.dereference() != NULL_END) {
        receive_more();
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `disconnected`

```
    if (bytes_read == 0) {
        LOG_TRACE("Client is disconnected.");
        RecoverableError(Status::ClientClose());
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `else`

```
                                       boost_error);
    } else {
        bytes_read = boost::asio::read(
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `end_pos`

```
std::string BufferReader::read_string() {
    auto end_pos = RingBufferIterator(data_);
    std::string result;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `enough`

```
    if (size() >= bytes) {
        // Current data in buffer is enough for reading.
        return;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `error`

```

    boost::system::error_code boost_error;

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `error_code`

```

    boost::system::error_code boost_error;

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `error_msg`

```
    if (boost_error == boost::asio::error::broken_pipe || boost_error == boost::asio::error::connection_reset) {
        std::string error_msg = fmt::...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## F

### `Find`

```
    if (size() != 0) {
        end_pos = RingBufferIterator::Find(start_pos_, current_pos_, NULL_END);
        RingBufferIterator::Copy(start_pos_, cu...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `fmt`

```
    if (boost_error == boost::asio::error::broken_pipe || boost_error == boost::asio::error::connection_reset) {
        std::string error_msg = fmt::...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `format`

```
    if (boost_error == boost::asio::error::broken_pipe || boost_error == boost::asio::error::connection_reset) {
        std::string error_msg = fmt::...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## G

### `Get`

```

    // Get the available size of the buffer;
    const auto available_size = max_capacity() - size();
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## I

### `IOError`

```
        if (result.back() != NULL_END) {
            RecoverableError(Status::IOError("Last character isn't null."));
        }
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `i16`

```

i16 BufferReader::read_value_i16() {
    receive_more(sizeof(i16));
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `i32`

```

i32 BufferReader::read_value_i32() {
    receive_more(sizeof(i32));
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `import`

```

import :buffer_reader;
import :pg_message;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `include`

```

#include <netinet/in.h>

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `increment`

```
        RingBufferIterator::Copy(start_pos_, current_pos_, result);
        start_pos_.increment(result.size());
    }
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:buffer_reader.impl;

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:buffer_reader.impl;

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `infinity_exception`

```
import :ring_buffer_iterator;
import :infinity_exception;
import :default_values;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `isn`

```
        if (result.back() != NULL_END) {
            RecoverableError(Status::IOError("Last character isn't null."));
        }
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `LOG_TRACE`

```
    if (bytes_read == 0) {
        LOG_TRACE("Client is disconnected.");
        RecoverableError(Status::ClientClose());
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `Last`

```
        if (result.back() != NULL_END) {
            RecoverableError(Status::IOError("Last character isn't null."));
        }
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## M

### `marker`

```

    // Skip the terminator marker
    start_pos_.increment();
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `max_capacity`

```
    while (result.size() < string_length) {
        const auto substring_length = std::min(string_length - result.size(), max_capacity());
        rec...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `message`

```
import :buffer_reader;
import :pg_message;
import :ring_buffer_iterator;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `min`

```

    // Skip the terminator marker
    start_pos_.increment();
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `mutable_buffer`

```
            *socket_,
            std::array<boost::asio::mutable_buffer, 2>{boost::asio::buffer(current_pos_.position_addr(), PG_MSG_BUFFER_SIZE - cu...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## N

### `NULL_END`

```
    if (size() != 0) {
        end_pos = RingBufferIterator::Find(start_pos_, current_pos_, NULL_END);
        RingBufferIterator::Copy(start_pos_, cu...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `NullTerminator`

```

std::string BufferReader::read_string(const size_t string_length, NullTerminator null_terminator) {
    std::string result;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `netinet`

```

#include <netinet/in.h>

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `network_value`

```
    receive_more(sizeof(i8));
    i8 network_value{0};

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `ntohl`

```
    start_pos_.increment(sizeof(i32));
    return ntohl(network_value);
}
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `ntohs`

```

    return ntohs(network_value);
}
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `null`

```

std::string BufferReader::read_string(const size_t string_length, NullTerminator null_terminator) {
    std::string result;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `null_terminator`

```

std::string BufferReader::read_string(const size_t string_length, NullTerminator null_terminator) {
    std::string result;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## P

### `PG_MSG_BUFFER_SIZE`

```
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0) ? (current_size + PG_MSG_BUFFER_SI...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `pg_message`

```
import :buffer_reader;
import :pg_message;
import :ring_buffer_iterator;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `pop_back`

```
        }
        result.pop_back();
    }
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `position_`

```

    if ((RingBufferIterator::Distance(start_pos_, current_pos_) < 0) || (start_pos_.position_ == 0)) {
        bytes_read = boost::asio::read(*socket...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `position_addr`

```
        bytes_read = boost::asio::read(*socket_,
                                       boost::asio::buffer(current_pos_.position_addr(), available_si...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        if (result.back() != NULL_END) {
            RecoverableError(Status::IOError("Last character isn't null."));
        }
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `RingBufferIterator`

```
size_t BufferReader::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `read`

```

module infinity_core:buffer_reader.impl;

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `read_string`

```

std::string BufferReader::read_string() {
    auto end_pos = RingBufferIterator(data_);
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `read_value_i16`

```

i16 BufferReader::read_value_i16() {
    receive_more(sizeof(i16));
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `read_value_i32`

```

i32 BufferReader::read_value_i32() {
    receive_more(sizeof(i32));
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `read_value_i8`

```

i8 BufferReader::read_value_i8() {
    receive_more(sizeof(i8));
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `read_value_u16`

```

u16 BufferReader::read_value_u16() {
    receive_more(sizeof(u16));
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `read_value_u32`

```

u32 BufferReader::read_value_u32() {
    receive_more(sizeof(u32));
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `read_value_u8`

```

u8 BufferReader::read_value_u8() {
    receive_more(sizeof(u8));
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `reading`

```
    if (size() >= bytes) {
        // Current data in buffer is enough for reading.
        return;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `receive_more`

```
    while (end_pos.dereference() != NULL_END) {
        receive_more();
        end_pos = RingBufferIterator::Find(start_pos_, current_pos_, NULL_END)...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `reinterpret_cast`

```

    RingBufferIterator::CopyN(start_pos_, sizeof(i8), reinterpret_cast<char *>(&network_value));
    start_pos_.increment(sizeof(i8));
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `result`

```
    auto end_pos = RingBufferIterator(data_);
    std::string result;

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `return`

```
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0) ? (current_size + PG_MSG_BUFFER_SI...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `ring_buffer_iterator`

```
import :pg_message;
import :ring_buffer_iterator;
import :infinity_exception;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `Skip`

```

    // Skip the terminator marker
    start_pos_.increment();
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `Status`

```
        if (result.back() != NULL_END) {
            RecoverableError(Status::IOError("Last character isn't null."));
        }
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `size`

```

size_t BufferReader::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `size_t`

```

size_t BufferReader::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `sizeof`

```
i8 BufferReader::read_value_i8() {
    receive_more(sizeof(i8));
    i8 network_value{0};
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `socket_`

```
    if ((RingBufferIterator::Distance(start_pos_, current_pos_) < 0) || (start_pos_.position_ == 0)) {
        bytes_read = boost::asio::read(*socket_...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `start_pos_`

```
size_t BufferReader::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `status`

```
import :default_values;
import :status;
import :logger;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `string`

```

std::string BufferReader::read_string() {
    auto end_pos = RingBufferIterator(data_);
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `string_length`

```

std::string BufferReader::read_string(const size_t string_length, NullTerminator null_terminator) {
    std::string result;
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `substring_length`

```
    while (result.size() < string_length) {
        const auto substring_length = std::min(string_length - result.size(), max_capacity());
        rec...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `system`

```

    boost::system::error_code boost_error;

```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## T

### `terminator`

```

    // Skip the terminator marker
    start_pos_.increment();
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `transfer_at_least`

```
                                       boost::asio::buffer(current_pos_.position_addr(), available_size),
                                       boost...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `u16`

```

u16 BufferReader::read_value_u16() {
    receive_more(sizeof(u16));
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `u32`

```

u32 BufferReader::read_value_u32() {
    receive_more(sizeof(u32));
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `void`

```

void BufferReader::receive_more(size_t bytes) {
    if (size() >= bytes) {
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `while`

```

    while (end_pos.dereference() != NULL_END) {
        receive_more();
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_reader_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
