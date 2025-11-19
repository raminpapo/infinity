# Keywords Index: thrift_server.cppm

**Source:** `src/network/thrift_server.cppm`
**Total Keywords:** 107

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `atomic`

```

    atomic_bool started_{false};
};
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `atomic_bool`

```

    atomic_bool started_{false};
};
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `bool`

```

    atomic_bool started_{false};
};
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `class`

```

enum class ThriftServerStatus : u8 {
    kStopped,
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `concurrency`

```
    std::shared_ptr<InfinityThriftService> service_handler_{};
    std::shared_ptr<apache::thrift::concurrency::std::thread> server_thread_{};

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `const`

```
public:
    void Init(const std::string &server_address, i32 port_no);
    void Start();
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## D

### `define`

```

#define THRIFT_SERVER_TYPE 0

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `elif`

```

#elif THRIFT_SERVER_TYPE == 0

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `enum`

```

enum class ThriftServerStatus : u8 {
    kStopped,
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `export`

```

export module infinity_core:thrift_server;

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## F

### `false`

```

    atomic_bool started_{false};
};
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `InfinityThriftService`

```
    //    std::unique_ptr<TServer> server{nullptr};
    std::shared_ptr<InfinityThriftService> service_handler_{};
    std::shared_ptr<apache::thrift:...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `Init`

```
public:
    void Init(const std::string &server_address, i32 port_no);
    void Start();
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `i32`

```
public:
    void Init(const std::string &server_address, i32 port_no);
    void Start();
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `import`

```

import :infinity_thrift_service;

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `infinity`

```

export module infinity_core:thrift_server;

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:thrift_server;

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `infinity_thrift_service`

```

import :infinity_thrift_service;

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `initialized_`

```

    bool initialized_{false};
    std::atomic<ThriftServerStatus> status_ = ThriftServerStatus::kStopped;
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](thrift_server_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `module`

```

export module infinity_core:thrift_server;

```

[↑ Back to docs](thrift_server_cppm_docs.md)


## N

### `NonBlockPoolThriftServer`

```

export class NonBlockPoolThriftServer {
public:
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `namespace`

```

using namespace std;

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `nullptr`

```
private:
    std::unique_ptr<apache::thrift::server::TThreadedServer> server{nullptr};

```

[↑ Back to docs](thrift_server_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## P

### `PoolThriftServer`

```

export class PoolThriftServer {
public:
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `pool_size`

```
public:
    void Init(const std::string &server_address, i32 port_no, i32 pool_size);
    std::thread Start();
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `port_no`

```
public:
    void Init(const std::string &server_address, i32 port_no);
    void Start();
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `private`

```

private:
    std::unique_ptr<apache::thrift::server::TThreadedServer> server{nullptr};
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `public`

```
export class ThreadedThriftServer {
public:
    void Init(const std::string &server_address, i32 port_no);
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `Shutdown`

```
    void Start();
    void Shutdown();

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `Start`

```
    void Init(const std::string &server_address, i32 port_no);
    void Start();
    void Shutdown();
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `server`

```

export module infinity_core:thrift_server;

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `server_address`

```
public:
    void Init(const std::string &server_address, i32 port_no);
    void Start();
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `server_thread_`

```
    std::shared_ptr<InfinityThriftService> service_handler_{};
    std::shared_ptr<apache::thrift::concurrency::std::thread> server_thread_{};

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `service_handler_`

```
    //    std::unique_ptr<TServer> server{nullptr};
    std::shared_ptr<InfinityThriftService> service_handler_{};
    std::shared_ptr<apache::thrift:...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `shared_ptr`

```
    //    std::unique_ptr<TServer> server{nullptr};
    std::shared_ptr<InfinityThriftService> service_handler_{};
    std::shared_ptr<apache::thrift:...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `started_`

```

    atomic_bool started_{false};
};
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `status_`

```
    bool initialized_{false};
    std::atomic<ThriftServerStatus> status_ = ThriftServerStatus::kStopped;
};
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `std`

```

using namespace std;

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `string`

```
public:
    void Init(const std::string &server_address, i32 port_no);
    void Start();
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## T

### `THRIFT_SERVER_TYPE`

```

#define THRIFT_SERVER_TYPE 0

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `TServer`

```
private:
    std::unique_ptr<apache::thrift::server::TServer> server{nullptr};

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `TThreadedServer`

```
private:
    std::unique_ptr<apache::thrift::server::TThreadedServer> server{nullptr};

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `ThreadedThriftServer`

```

export class ThreadedThriftServer {
public:
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `ThriftServerStatus`

```

enum class ThriftServerStatus : u8 {
    kStopped,
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `thread`

```
    void Init(const std::string &server_address, i32 port_no, i32 pool_size);
    std::thread Start();

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `thrift`

```

export module infinity_core:thrift_server;

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `thrift_server`

```

export module infinity_core:thrift_server;

```

[↑ Back to docs](thrift_server_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `unique_ptr`

```
private:
    std::unique_ptr<apache::thrift::server::TThreadedServer> server{nullptr};

```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `using`

```

using namespace std;

```

[↑ Back to docs](thrift_server_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `void`

```
public:
    void Init(const std::string &server_address, i32 port_no);
    void Start();
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](thrift_server_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](thrift_server_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](thrift_server_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
