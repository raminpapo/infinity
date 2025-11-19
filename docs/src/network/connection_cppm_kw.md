# Keywords Index: connection.cppm

**Source:** `src/network/connection.cppm`
**Total Keywords:** 112

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](connection_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](connection_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](connection_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_cppm_docs.md)

### `asio`

```
public:
    explicit Connection(boost::asio::io_context &io_context);

```

[↑ Back to docs](connection_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](connection_cppm_docs.md)

### `bool`

```

    bool terminate_connection_ = false;

```

[↑ Back to docs](connection_cppm_docs.md)

### `boost`

```

import :boost;
import :pg_protocol_handler;
```

[↑ Back to docs](connection_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_cppm_docs.md)

### `Connection`

```

export class Connection {
public:
```

[↑ Back to docs](connection_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](connection_cppm_docs.md)

### `char`

```

    void HandleError(const char *error_msg);

```

[↑ Back to docs](connection_cppm_docs.md)

### `class`

```
namespace infinity {
class QueryContext;

```

[↑ Back to docs](connection_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_cppm_docs.md)

### `connection`

```

export module infinity_core:connection;

```

[↑ Back to docs](connection_cppm_docs.md)

### `const`

```

    void SendTableDescription(const std::shared_ptr<DataTable> &result_table);

```

[↑ Back to docs](connection_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](connection_cppm_docs.md)


## D

### `DataTable`

```

    void SendTableDescription(const std::shared_ptr<DataTable> &result_table);

```

[↑ Back to docs](connection_cppm_docs.md)

### `data_table`

```
import :pg_protocol_handler;
import :data_table;
import :query_result;
```

[↑ Back to docs](connection_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](connection_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_cppm_docs.md)

### `else`

```
            session_->GetClientInfo(ip_address, port);
        } else {
            ip_address = "";
```

[↑ Back to docs](connection_cppm_docs.md)

### `error_msg`

```

    void HandleError(const char *error_msg);

```

[↑ Back to docs](connection_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_cppm_docs.md)

### `explicit`

```
public:
    explicit Connection(boost::asio::io_context &io_context);

```

[↑ Back to docs](connection_cppm_docs.md)

### `export`

```

export module infinity_core:connection;

```

[↑ Back to docs](connection_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_cppm_docs.md)


## F

### `false`

```

    bool terminate_connection_ = false;

```

[↑ Back to docs](connection_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](connection_cppm_docs.md)


## G

### `GetClientInfo`

```

    inline void GetClientInfo(std::string &ip_address, u16 &port) {
        if (session_.get() != nullptr) {
```

[↑ Back to docs](connection_cppm_docs.md)

### `get`

```
    inline void GetClientInfo(std::string &ip_address, u16 &port) {
        if (session_.get() != nullptr) {
            session_->GetClientInfo(ip_ad...
```

[↑ Back to docs](connection_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](connection_cppm_docs.md)


## H

### `HandleConnection`

```
private:
    void HandleConnection();

```

[↑ Back to docs](connection_cppm_docs.md)

### `HandleError`

```

    void HandleError(const char *error_msg);

```

[↑ Back to docs](connection_cppm_docs.md)

### `HandleRequest`

```

    void HandleRequest();

```

[↑ Back to docs](connection_cppm_docs.md)

### `HandlerSimpleQuery`

```

    void HandlerSimpleQuery(QueryContext *query_context);

```

[↑ Back to docs](connection_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](connection_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](connection_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](connection_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_cppm_docs.md)

### `import`

```

import :boost;
import :pg_protocol_handler;
```

[↑ Back to docs](connection_cppm_docs.md)

### `infinity`

```

export module infinity_core:connection;

```

[↑ Back to docs](connection_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:connection;

```

[↑ Back to docs](connection_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<boost::asio::ip::tcp::socket> socket() { return socket_; }

```

[↑ Back to docs](connection_cppm_docs.md)

### `io_context`

```
public:
    explicit Connection(boost::asio::io_context &io_context);

```

[↑ Back to docs](connection_cppm_docs.md)

### `ip_address`

```

    inline void GetClientInfo(std::string &ip_address, u16 &port) {
        if (session_.get() != nullptr) {
```

[↑ Back to docs](connection_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](connection_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](connection_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](connection_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](connection_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](connection_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
class QueryContext;
```

[↑ Back to docs](connection_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_cppm_docs.md)

### `nullptr`

```
    inline void GetClientInfo(std::string &ip_address, u16 &port) {
        if (session_.get() != nullptr) {
            session_->GetClientInfo(ip_ad...
```

[↑ Back to docs](connection_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](connection_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](connection_cppm_docs.md)


## P

### `PGProtocolHandler`

```

    const std::shared_ptr<PGProtocolHandler> pg_handler_{};

```

[↑ Back to docs](connection_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](connection_cppm_docs.md)

### `pg_handler_`

```

    const std::shared_ptr<PGProtocolHandler> pg_handler_{};

```

[↑ Back to docs](connection_cppm_docs.md)

### `pg_protocol_handler`

```
import :boost;
import :pg_protocol_handler;
import :data_table;
```

[↑ Back to docs](connection_cppm_docs.md)

### `port`

```

export module infinity_core:connection;

```

[↑ Back to docs](connection_cppm_docs.md)

### `private`

```

private:
    void HandleConnection();
```

[↑ Back to docs](connection_cppm_docs.md)

### `public`

```
export class Connection {
public:
    explicit Connection(boost::asio::io_context &io_context);
```

[↑ Back to docs](connection_cppm_docs.md)


## Q

### `QueryContext`

```
namespace infinity {
class QueryContext;

```

[↑ Back to docs](connection_cppm_docs.md)

### `QueryResult`

```

    void SendQueryResponse(const QueryResult &query_result);

```

[↑ Back to docs](connection_cppm_docs.md)

### `query_context`

```

    void HandlerSimpleQuery(QueryContext *query_context);

```

[↑ Back to docs](connection_cppm_docs.md)

### `query_result`

```
import :data_table;
import :query_result;
import :session;
```

[↑ Back to docs](connection_cppm_docs.md)


## R

### `RemoteSession`

```

    std::shared_ptr<RemoteSession> session_{};
};
```

[↑ Back to docs](connection_cppm_docs.md)

### `Run`

```

    void Run();

```

[↑ Back to docs](connection_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](connection_cppm_docs.md)

### `result_table`

```

    void SendTableDescription(const std::shared_ptr<DataTable> &result_table);

```

[↑ Back to docs](connection_cppm_docs.md)

### `return`

```

    inline std::shared_ptr<boost::asio::ip::tcp::socket> socket() { return socket_; }

```

[↑ Back to docs](connection_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](connection_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](connection_cppm_docs.md)

### `SendQueryResponse`

```

    void SendQueryResponse(const QueryResult &query_result);

```

[↑ Back to docs](connection_cppm_docs.md)

### `SendTableDescription`

```

    void SendTableDescription(const std::shared_ptr<DataTable> &result_table);

```

[↑ Back to docs](connection_cppm_docs.md)

### `session`

```
import :query_result;
import :session;

```

[↑ Back to docs](connection_cppm_docs.md)

### `session_`

```
    inline void GetClientInfo(std::string &ip_address, u16 &port) {
        if (session_.get() != nullptr) {
            session_->GetClientInfo(ip_ad...
```

[↑ Back to docs](connection_cppm_docs.md)

### `shared_ptr`

```

    inline std::shared_ptr<boost::asio::ip::tcp::socket> socket() { return socket_; }

```

[↑ Back to docs](connection_cppm_docs.md)

### `socket`

```

    inline std::shared_ptr<boost::asio::ip::tcp::socket> socket() { return socket_; }

```

[↑ Back to docs](connection_cppm_docs.md)

### `socket_`

```

    inline std::shared_ptr<boost::asio::ip::tcp::socket> socket() { return socket_; }

```

[↑ Back to docs](connection_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](connection_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](connection_cppm_docs.md)

### `string`

```

    inline void GetClientInfo(std::string &ip_address, u16 &port) {
        if (session_.get() != nullptr) {
```

[↑ Back to docs](connection_cppm_docs.md)


## T

### `tcp`

```

    inline std::shared_ptr<boost::asio::ip::tcp::socket> socket() { return socket_; }

```

[↑ Back to docs](connection_cppm_docs.md)

### `terminate_connection_`

```

    bool terminate_connection_ = false;

```

[↑ Back to docs](connection_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_cppm_docs.md)

### `u16`

```

    inline void GetClientInfo(std::string &ip_address, u16 &port) {
        if (session_.get() != nullptr) {
```

[↑ Back to docs](connection_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_cppm_docs.md)

### `void`

```

    void Run();

```

[↑ Back to docs](connection_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](connection_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](connection_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](connection_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](connection_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
