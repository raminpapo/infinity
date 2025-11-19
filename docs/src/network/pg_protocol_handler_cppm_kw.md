# Keywords Index: pg_protocol_handler.cppm

**Source:** `src/network/pg_protocol_handler.cppm`
**Total Keywords:** 122

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `asio`

```
public:
    explicit PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket);
    ~PGProtocolHandler();
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `BufferReader`

```
private:
    BufferReader buffer_reader_;
    BufferWriter buffer_writer_;
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `BufferWriter`

```
    BufferReader buffer_reader_;
    BufferWriter buffer_writer_;
};
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `body_size`

```

    void read_startup_body(u32 body_size);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `boost`

```

import :boost;
import :pg_message;
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `buffer_reader`

```
import :pg_message;
import :buffer_reader;
import :buffer_writer;
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `buffer_reader_`

```
private:
    BufferReader buffer_reader_;
    BufferWriter buffer_writer_;
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `buffer_writer`

```
import :buffer_reader;
import :buffer_writer;

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `buffer_writer_`

```

    //    void force_flush() { buffer_writer_.flush(); }

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `class`

```

export class PGProtocolHandler {
public:
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `column_count`

```

    void SendDescriptionHeader(u32 total_column_name_length, u32 column_count);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `column_name`

```

    void SendDescriptionHeader(u32 total_column_name_length, u32 column_count);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `complete_message`

```

    void SendComplete(const std::string &complete_message);
    //
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `const`

```
public:
    explicit PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket);
    ~PGProtocolHandler();
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `error_response_map`

```

    void send_error_response(const std::unordered_map<PGMessageType, std::string> &error_response_map);
    //
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `explicit`

```
public:
    explicit PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket);
    ~PGProtocolHandler();
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `export`

```

export module infinity_core:pg_protocol_handler;

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `flush`

```

    //    void force_flush() { buffer_writer_.flush(); }

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `force_flush`

```

    //    void force_flush() { buffer_writer_.flush(); }

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `import`

```

import :boost;
import :pg_message;
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `infinity`

```

export module infinity_core:pg_protocol_handler;

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:pg_protocol_handler;

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `key`

```

    void send_parameter(const std::string &key, const std::string &value);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `message_type`

```
    //
    //    void send_status_message(const PGMessageType message_type);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `module`

```

export module infinity_core:pg_protocol_handler;

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## O

### `object_id`

```

    void SendDescription(const std::string &column_name, u32 object_id, u16 width);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `optional`

```

    void SendData(const std::vector<std::optional<std::string>> &values_as_strings, u64 string_length_sum);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## P

### `PGMessageType`

```

    PGMessageType read_command_type();

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `PGProtocolHandler`

```

export class PGProtocolHandler {
public:
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `pair`

```
    //
    //    pair<std::string, std::string> read_parse_packet();
    //    void read_sync_packet();
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `pg_message`

```
import :boost;
import :pg_message;
import :buffer_reader;
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `pg_protocol_handler`

```

export module infinity_core:pg_protocol_handler;

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `private`

```

private:
    BufferReader buffer_reader_;
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `public`

```
export class PGProtocolHandler {
public:
    explicit PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket);
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## R

### `read_command_body`

```

    std::string read_command_body();

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `read_command_type`

```

    PGMessageType read_command_type();

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `read_parse_packet`

```
    //
    //    pair<std::string, std::string> read_parse_packet();
    //    void read_sync_packet();
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `read_query_packet`

```
    //
    //    std::string read_query_packet();

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `read_startup_body`

```

    void read_startup_body(u32 body_size);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `read_startup_header`

```

    u32 read_startup_header();

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `read_sync_packet`

```
    //    pair<std::string, std::string> read_parse_packet();
    //    void read_sync_packet();
    //
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `SendComplete`

```

    void SendComplete(const std::string &complete_message);
    //
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `SendData`

```

    void SendData(const std::vector<std::optional<std::string>> &values_as_strings, u64 string_length_sum);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `SendDescription`

```

    void SendDescriptionHeader(u32 total_column_name_length, u32 column_count);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `SendDescriptionHeader`

```

    void SendDescriptionHeader(u32 total_column_name_length, u32 column_count);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `send_authentication`

```

    void send_authentication();

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `send_error_response`

```

    void send_error_response(const std::unordered_map<PGMessageType, std::string> &error_response_map);
    //
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `send_parameter`

```

    void send_parameter(const std::string &key, const std::string &value);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `send_ready_for_query`

```

    void send_ready_for_query();

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `send_status_message`

```
    //
    //    void send_status_message(const PGMessageType message_type);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket);
    ~PGProtocolHandler();
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `socket`

```
public:
    explicit PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket);
    ~PGProtocolHandler();
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `string`

```

    void send_parameter(const std::string &key, const std::string &value);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `string_length_sum`

```

    void SendData(const std::vector<std::optional<std::string>> &values_as_strings, u64 string_length_sum);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## T

### `tcp`

```
public:
    explicit PGProtocolHandler(const std::shared_ptr<boost::asio::ip::tcp::socket> &socket);
    ~PGProtocolHandler();
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `total_column_name_length`

```

    void SendDescriptionHeader(u32 total_column_name_length, u32 column_count);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `u16`

```

    void SendDescription(const std::string &column_name, u32 object_id, u16 width);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `u32`

```

    u32 read_startup_header();

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `u64`

```

    void SendData(const std::vector<std::optional<std::string>> &values_as_strings, u64 string_length_sum);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `unordered_map`

```

    void send_error_response(const std::unordered_map<PGMessageType, std::string> &error_response_map);
    //
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `value`

```

    void send_parameter(const std::string &key, const std::string &value);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `values_as_strings`

```

    void SendData(const std::vector<std::optional<std::string>> &values_as_strings, u64 string_length_sum);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `vector`

```

    void SendData(const std::vector<std::optional<std::string>> &values_as_strings, u64 string_length_sum);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `void`

```

    void read_startup_body(u32 body_size);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `width`

```

    void SendDescription(const std::string &column_name, u32 object_id, u16 width);

```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pg_protocol_handler_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
