# Keywords Index: buffer_writer_impl.cpp

**Source:** `src/network/buffer_writer_impl.cpp`
**Total Keywords:** 148

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `array`

```
            *socket_,
            std::array<boost::asio::mutable_buffer, 2>{boost::asio::buffer(start_pos_.position_addr(), PG_MSG_BUFFER_SIZE - star...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `asio`

```
    if ((RingBufferIterator::Distance(start_pos_, current_pos_) < 0)) {
        bytes_sent = boost::asio::write(
            *socket_,
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `auto`

```
size_t BufferWriter::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `available`

```
    if (bytes > size()) {
        UnrecoverableError("Can't flush more bytes than available");
    }
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `BufferWriter`

```

size_t BufferWriter::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `begin`

```
            std::array<boost::asio::mutable_buffer, 2>{boost::asio::buffer(start_pos_.position_addr(), PG_MSG_BUFFER_SIZE - start_pos_.position_),
   ...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `boost`

```

    boost::system::error_code boost_error;
    if ((RingBufferIterator::Distance(start_pos_, current_pos_) < 0)) {
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `boost_error`

```

    boost::system::error_code boost_error;
    if ((RingBufferIterator::Distance(start_pos_, current_pos_) < 0)) {
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `broken_pipe`

```

    if (boost_error == boost::asio::error::broken_pipe || boost_error == boost::asio::error::connection_reset || bytes_sent == 0) {
        Unrecover...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `buffer`

```

module infinity_core:buffer_writer.impl;

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `buffer_writer`

```

module infinity_core:buffer_writer.impl;

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `bytes`

```
    while (position_in_string < value.size()) {
        const auto bytes_to_transfer = std::min(max_capacity(), value.size() - position_in_string);
  ...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `bytes_sent`

```
    const auto bytes_to_send = bytes ? bytes : size();
    size_t bytes_sent{0};

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `bytes_to_send`

```
    }
    const auto bytes_to_send = bytes ? bytes : size();
    size_t bytes_sent{0};
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `bytes_to_transfer`

```
    while (position_in_string < value.size()) {
        const auto bytes_to_transfer = std::min(max_capacity(), value.size() - position_in_string);
  ...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `Can`

```
    if (bytes > size()) {
        UnrecoverableError("Can't flush more bytes than available");
    }
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `CopyN`

```
        position_in_string = static_cast<u32>(std::min(max_capacity() - size(), value.size()));
        RingBufferIterator::CopyN(value.c_str(), posit...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `c_str`

```
        position_in_string = static_cast<u32>(std::min(max_capacity() - size(), value.size()));
        RingBufferIterator::CopyN(value.c_str(), posit...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `char`

```
    if (null_terminator == NullTerminator::kYes) {
        try_flush(sizeof(char));
        current_pos_.data_[current_pos_.position_] = NULL_END;
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `connection_reset`

```

    if (boost_error == boost::asio::error::broken_pipe || boost_error == boost::asio::error::connection_reset || bytes_sent == 0) {
        Unrecover...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `const`

```

size_t BufferWriter::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `current_pos_`

```
size_t BufferWriter::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `current_size`

```
size_t BufferWriter::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## D

### `Distance`

```
size_t BufferWriter::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `data_`

```
        try_flush(sizeof(char));
        current_pos_.data_[current_pos_.position_] = NULL_END;
        current_pos_.increment();
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `default_values`

```
import :infinity_exception;
import :default_values;

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `else`

```
            boost_error);
    } else {
        bytes_sent = boost::asio::write(*socket_,
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `error`

```

    boost::system::error_code boost_error;
    if ((RingBufferIterator::Distance(start_pos_, current_pos_) < 0)) {
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `error_code`

```

    boost::system::error_code boost_error;
    if ((RingBufferIterator::Distance(start_pos_, current_pos_) < 0)) {
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `flush`

```
        const auto bytes_to_transfer = std::min(max_capacity(), value.size() - position_in_string);
        try_flush(bytes_to_transfer);
        Ring...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `fmt`

```
    if (boost_error == boost::asio::error::broken_pipe || boost_error == boost::asio::error::connection_reset || bytes_sent == 0) {
        Unrecovera...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `format`

```
    if (boost_error == boost::asio::error::broken_pipe || boost_error == boost::asio::error::connection_reset || bytes_sent == 0) {
        Unrecovera...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `full`

```

    if (!full()) {
        position_in_string = static_cast<u32>(std::min(max_capacity() - size(), value.size()));
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## H

### `host_value`

```

void BufferWriter::send_value_i8(i8 host_value) {
    try_flush(sizeof(i8));
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `htonl`

```
    try_flush(sizeof(i32));
    i32 network_value = htonl(host_value);

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `htons`

```
    try_flush(sizeof(i16));
    i16 network_value = htons(host_value);

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `i16`

```

void BufferWriter::send_value_i16(i16 host_value) {
    try_flush(sizeof(i16));
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `i32`

```

void BufferWriter::send_value_i32(i32 host_value) {
    try_flush(sizeof(i32));
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `import`

```

import :buffer_writer;
import :pg_message;
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `include`

```

#include <netinet/in.h>

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `increment`

```
        RingBufferIterator::CopyN(value.c_str(), position_in_string, current_pos_);
        current_pos_.increment(position_in_string);
    }
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:buffer_writer.impl;

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:buffer_writer.impl;

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `infinity_exception`

```
import :ring_buffer_iterator;
import :infinity_exception;
import :default_values;
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## M

### `max_capacity`

```
    if (!full()) {
        position_in_string = static_cast<u32>(std::min(max_capacity() - size(), value.size()));
        RingBufferIterator::CopyN(v...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `message`

```
import :buffer_writer;
import :pg_message;
import :ring_buffer_iterator;
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `min`

```

void BufferWriter::send_string(const std::string &value, NullTerminator null_terminator) {
    auto position_in_string = 0u;
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `more`

```
    if (bytes > size()) {
        UnrecoverableError("Can't flush more bytes than available");
    }
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `mutable_buffer`

```
            *socket_,
            std::array<boost::asio::mutable_buffer, 2>{boost::asio::buffer(start_pos_.position_addr(), PG_MSG_BUFFER_SIZE - star...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## N

### `NULL_END`

```
        try_flush(sizeof(char));
        current_pos_.data_[current_pos_.position_] = NULL_END;
        current_pos_.increment();
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `NullTerminator`

```

void BufferWriter::send_string(const std::string &value, NullTerminator null_terminator) {
    auto position_in_string = 0u;
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `netinet`

```

#include <netinet/in.h>

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `network_value`

```
    try_flush(sizeof(i16));
    i16 network_value = htons(host_value);

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `null_terminator`

```

void BufferWriter::send_string(const std::string &value, NullTerminator null_terminator) {
    auto position_in_string = 0u;
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## P

### `PG_MSG_BUFFER_SIZE`

```
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0) ? (current_size + PG_MSG_BUFFER_SI...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `pg_message`

```
import :buffer_writer;
import :pg_message;
import :ring_buffer_iterator;
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `position_`

```
void BufferWriter::send_string(const std::string &value, NullTerminator null_terminator) {
    auto position_in_string = 0u;

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `position_addr`

```
            *socket_,
            std::array<boost::asio::mutable_buffer, 2>{boost::asio::buffer(start_pos_.position_addr(), PG_MSG_BUFFER_SIZE - star...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `position_in_string`

```
void BufferWriter::send_string(const std::string &value, NullTerminator null_terminator) {
    auto position_in_string = 0u;

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## R

### `RingBufferIterator`

```
size_t BufferWriter::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `reinterpret_cast`

```

    RingBufferIterator::CopyN(reinterpret_cast<const char *>(&host_value), sizeof(i8), current_pos_);
    current_pos_.increment(sizeof(i8));
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `return`

```
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0) ? (current_size + PG_MSG_BUFFER_SI...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `ring_buffer_iterator`

```
import :pg_message;
import :ring_buffer_iterator;
import :infinity_exception;
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `send_string`

```

void BufferWriter::send_string(const std::string &value, NullTerminator null_terminator) {
    auto position_in_string = 0u;
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `send_value_i16`

```

void BufferWriter::send_value_i16(i16 host_value) {
    try_flush(sizeof(i16));
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `send_value_i32`

```

void BufferWriter::send_value_i32(i32 host_value) {
    try_flush(sizeof(i32));
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `send_value_i8`

```

void BufferWriter::send_value_i8(i8 host_value) {
    try_flush(sizeof(i8));
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `send_value_u16`

```

void BufferWriter::send_value_u16(u16 host_value) {
    try_flush(sizeof(u16));
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `send_value_u32`

```

void BufferWriter::send_value_u32(u32 host_value) {
    try_flush(sizeof(u32));
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `send_value_u8`

```

void BufferWriter::send_value_u8(u8 host_value) {
    try_flush(sizeof(u8));
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `size`

```

size_t BufferWriter::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `size_t`

```

size_t BufferWriter::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `sizeof`

```
    if (null_terminator == NullTerminator::kYes) {
        try_flush(sizeof(char));
        current_pos_.data_[current_pos_.position_] = NULL_END;
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `socket_`

```
        bytes_sent = boost::asio::write(
            *socket_,
            std::array<boost::asio::mutable_buffer, 2>{boost::asio::buffer(start_pos_.p...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `start_pos_`

```
size_t BufferWriter::size() const {
    const auto current_size = RingBufferIterator::Distance(start_pos_, current_pos_);
    return (current_size < 0...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `static_cast`

```
    if (!full()) {
        position_in_string = static_cast<u32>(std::min(max_capacity() - size(), value.size()));
        RingBufferIterator::CopyN(v...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `string`

```

void BufferWriter::send_string(const std::string &value, NullTerminator null_terminator) {
    auto position_in_string = 0u;
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `system`

```

    boost::system::error_code boost_error;
    if ((RingBufferIterator::Distance(start_pos_, current_pos_) < 0)) {
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## T

### `than`

```
    if (bytes > size()) {
        UnrecoverableError("Can't flush more bytes than available");
    }
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `transfer_at_least`

```
                                                       boost::asio::buffer(data_.begin(), current_pos_.position_)},
            boost::asio::transfer_...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `try_flush`

```
        const auto bytes_to_transfer = std::min(max_capacity(), value.size() - position_in_string);
        try_flush(bytes_to_transfer);
        Ring...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (bytes > size()) {
        UnrecoverableError("Can't flush more bytes than available");
    }
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `u16`

```

void BufferWriter::send_value_u16(u16 host_value) {
    try_flush(sizeof(u16));
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `u32`

```
    if (!full()) {
        position_in_string = static_cast<u32>(std::min(max_capacity() - size(), value.size()));
        RingBufferIterator::CopyN(v...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `value`

```
import :infinity_exception;
import :default_values;

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `void`

```

void BufferWriter::send_string(const std::string &value, NullTerminator null_terminator) {
    auto position_in_string = 0u;
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `while`

```

    while (position_in_string < value.size()) {
        const auto bytes_to_transfer = std::min(max_capacity(), value.size() - position_in_string);
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `write`

```

module infinity_core:buffer_writer.impl;

```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
