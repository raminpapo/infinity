# Keywords Index: buffer_writer.cppm

**Source:** `src/network/buffer_writer.cppm`
**Total Keywords:** 119

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `array`

```

    std::array<char, PG_MSG_BUFFER_SIZE> data_{};
    RingBufferIterator start_pos_{data_};
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `asio`

```
public:
    explicit BufferWriter(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : socket_(socket) {}
    ~BufferWriter() = default;
```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `BufferWriter`

```

export class BufferWriter {
public:
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `bool`

```

    inline bool full() const { return size() == max_capacity(); }

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `boost`

```

import :boost;
import :pg_message;
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `buffer`

```

export module infinity_core:buffer_writer;

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `buffer_writer`

```

export module infinity_core:buffer_writer;

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `bytes`

```
    // 0 means flush whole buffer.
    void flush(size_t bytes = 0);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `char`

```

    std::array<char, PG_MSG_BUFFER_SIZE> data_{};
    RingBufferIterator start_pos_{data_};
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `class`

```

export class BufferWriter {
public:
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `const`

```
public:
    explicit BufferWriter(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : socket_(socket) {}
    ~BufferWriter() = default;
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `current_pos_`

```
    RingBufferIterator start_pos_{data_};
    RingBufferIterator current_pos_{data_};
    std::shared_ptr<boost::asio::ip::tcp::socket> socket_{};
```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## D

### `data_`

```

    std::array<char, PG_MSG_BUFFER_SIZE> data_{};
    RingBufferIterator start_pos_{data_};
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `default`

```
import :ring_buffer_iterator;
import :default_values;

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `default_values`

```
import :ring_buffer_iterator;
import :default_values;

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `explicit`

```
public:
    explicit BufferWriter(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : socket_(socket) {}
    ~BufferWriter() = default;
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `export`

```

export module infinity_core:buffer_writer;

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `flush`

```

    // 0 means flush whole buffer.
    void flush(size_t bytes = 0);
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `full`

```

    inline bool full() const { return size() == max_capacity(); }

```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## G

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## H

### `host_value`

```

    void send_value_i8(i8 host_value);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `i16`

```

    void send_value_i16(i16 host_value);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `i32`

```

    void send_value_i32(i32 host_value);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `import`

```

import :boost;
import :pg_message;
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `infinity`

```

export module infinity_core:buffer_writer;

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:buffer_writer;

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `inline`

```

    inline static size_t max_capacity() { return PG_MSG_BUFFER_SIZE - 1; }

```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## M

### `max_capacity`

```

    inline static size_t max_capacity() { return PG_MSG_BUFFER_SIZE - 1; }

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `means`

```

    // 0 means flush whole buffer.
    void flush(size_t bytes = 0);
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## N

### `NullTerminator`

```

    void send_string(const std::string &value, NullTerminator null_terminator = NullTerminator::kYes);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `nodiscard`

```
    ~BufferWriter() = default;
    [[nodiscard]] size_t size() const;

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `null_terminator`

```

    void send_string(const std::string &value, NullTerminator null_terminator = NullTerminator::kYes);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## P

### `PG_MSG_BUFFER_SIZE`

```

    inline static size_t max_capacity() { return PG_MSG_BUFFER_SIZE - 1; }

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `pg_message`

```
import :boost;
import :pg_message;
import :ring_buffer_iterator;
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `private`

```

private:
    void try_flush(size_t bytes);
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `public`

```
export class BufferWriter {
public:
    explicit BufferWriter(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : socket_(socket) {}
```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## R

### `RingBufferIterator`

```
    std::array<char, PG_MSG_BUFFER_SIZE> data_{};
    RingBufferIterator start_pos_{data_};
    RingBufferIterator current_pos_{data_};
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `return`

```

    inline static size_t max_capacity() { return PG_MSG_BUFFER_SIZE - 1; }

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `ring_buffer_iterator`

```
import :pg_message;
import :ring_buffer_iterator;
import :default_values;
```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `send_string`

```

    void send_string(const std::string &value, NullTerminator null_terminator = NullTerminator::kYes);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `send_value_i16`

```

    void send_value_i16(i16 host_value);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `send_value_i32`

```

    void send_value_i32(i32 host_value);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `send_value_i8`

```

    void send_value_i8(i8 host_value);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `send_value_u16`

```

    void send_value_u16(u16 host_value);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `send_value_u32`

```

    void send_value_u32(u32 host_value);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `send_value_u8`

```

    void send_value_u8(u8 host_value);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit BufferWriter(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : socket_(socket) {}
    ~BufferWriter() = default;
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `size`

```
    ~BufferWriter() = default;
    [[nodiscard]] size_t size() const;

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `size_t`

```
    ~BufferWriter() = default;
    [[nodiscard]] size_t size() const;

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `socket`

```
public:
    explicit BufferWriter(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : socket_(socket) {}
    ~BufferWriter() = default;
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `socket_`

```
public:
    explicit BufferWriter(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : socket_(socket) {}
    ~BufferWriter() = default;
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `start_pos_`

```
    std::array<char, PG_MSG_BUFFER_SIZE> data_{};
    RingBufferIterator start_pos_{data_};
    RingBufferIterator current_pos_{data_};
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `static`

```

    inline static size_t max_capacity() { return PG_MSG_BUFFER_SIZE - 1; }

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `string`

```

    void send_string(const std::string &value, NullTerminator null_terminator = NullTerminator::kYes);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## T

### `tcp`

```
public:
    explicit BufferWriter(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket) : socket_(socket) {}
    ~BufferWriter() = default;
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `try_flush`

```
private:
    void try_flush(size_t bytes);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `u16`

```

    void send_value_u16(u16 host_value);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `u32`

```

    void send_value_u32(u32 host_value);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `value`

```
import :ring_buffer_iterator;
import :default_values;

```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `void`

```

    void send_value_i8(i8 host_value);

```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `whole`

```

    // 0 means flush whole buffer.
    void flush(size_t bytes = 0);
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_writer_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_writer_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_writer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
