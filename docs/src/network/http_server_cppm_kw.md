# Keywords Index: http_server.cppm

**Source:** `src/network/http_server.cppm`
**Total Keywords:** 92

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_server_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_server_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_server_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_server_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_server_cppm_docs.md)

### `atomic`

```
private:
    std::atomic<HTTPServerStatus> status_{HTTPServerStatus::kStopped};
    std::shared_ptr<HttpRouter> router_{};
```

[↑ Back to docs](http_server_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](http_server_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_server_cppm_docs.md)

### `class`

```

export class HTTPServer {
public:
```

[↑ Back to docs](http_server_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `connection_handler_`

```
    std::shared_ptr<HttpConnectionProvider> connection_provider_{};
    std::shared_ptr<HttpConnectionHandler> connection_handler_{};
};
```

[↑ Back to docs](http_server_cppm_docs.md)

### `connection_provider_`

```

    std::shared_ptr<HttpConnectionProvider> connection_provider_{};
    std::shared_ptr<HttpConnectionHandler> connection_handler_{};
```

[↑ Back to docs](http_server_cppm_docs.md)

### `const`

```
public:
    std::thread Start(const std::string &server_address, u16 port);
    void Shutdown();
```

[↑ Back to docs](http_server_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](http_server_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](http_server_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `enum`

```

enum struct HTTPServerStatus : u8 {
    kStopped = 0,
```

[↑ Back to docs](http_server_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `export`

```

export module infinity_core:http_server;

```

[↑ Back to docs](http_server_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_server_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_server_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_server_cppm_docs.md)


## H

### `HTTPServer`

```

enum struct HTTPServerStatus : u8 {
    kStopped = 0,
```

[↑ Back to docs](http_server_cppm_docs.md)

### `HTTPServerStatus`

```

enum struct HTTPServerStatus : u8 {
    kStopped = 0,
```

[↑ Back to docs](http_server_cppm_docs.md)

### `HttpConnectionHandler`

```
    std::shared_ptr<HttpConnectionProvider> connection_provider_{};
    std::shared_ptr<HttpConnectionHandler> connection_handler_{};
};
```

[↑ Back to docs](http_server_cppm_docs.md)

### `HttpConnectionProvider`

```

    std::shared_ptr<HttpConnectionProvider> connection_provider_{};
    std::shared_ptr<HttpConnectionHandler> connection_handler_{};
```

[↑ Back to docs](http_server_cppm_docs.md)

### `HttpRouter`

```
    std::atomic<HTTPServerStatus> status_{HTTPServerStatus::kStopped};
    std::shared_ptr<HttpRouter> router_{};
    std::shared_ptr<WebServer> serve...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `http_server`

```

export module infinity_core:http_server;

```

[↑ Back to docs](http_server_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_server_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_server_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_server_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](http_server_cppm_docs.md)

### `infinity`

```

export module infinity_core:http_server;

```

[↑ Back to docs](http_server_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:http_server;

```

[↑ Back to docs](http_server_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](http_server_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_server_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_server_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_server_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_server_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_server_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_server_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](http_server_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](http_server_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](http_server_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_server_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](http_server_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_server_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `port`

```

export module infinity_core:http_server;

```

[↑ Back to docs](http_server_cppm_docs.md)

### `private`

```

private:
    std::atomic<HTTPServerStatus> status_{HTTPServerStatus::kStopped};
```

[↑ Back to docs](http_server_cppm_docs.md)

### `public`

```
export class HTTPServer {
public:
    std::thread Start(const std::string &server_address, u16 port);
```

[↑ Back to docs](http_server_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_server_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_server_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_server_cppm_docs.md)

### `router_`

```
    std::atomic<HTTPServerStatus> status_{HTTPServerStatus::kStopped};
    std::shared_ptr<HttpRouter> router_{};
    std::shared_ptr<WebServer> serve...
```

[↑ Back to docs](http_server_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `Shutdown`

```
    std::thread Start(const std::string &server_address, u16 port);
    void Shutdown();

```

[↑ Back to docs](http_server_cppm_docs.md)

### `Start`

```
    kStopped = 0,
    kStarting,
    kRunning,
```

[↑ Back to docs](http_server_cppm_docs.md)

### `server_`

```
public:
    std::thread Start(const std::string &server_address, u16 port);
    void Shutdown();
```

[↑ Back to docs](http_server_cppm_docs.md)

### `server_address`

```
public:
    std::thread Start(const std::string &server_address, u16 port);
    void Shutdown();
```

[↑ Back to docs](http_server_cppm_docs.md)

### `shared_ptr`

```
    std::atomic<HTTPServerStatus> status_{HTTPServerStatus::kStopped};
    std::shared_ptr<HttpRouter> router_{};
    std::shared_ptr<WebServer> serve...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_server_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `status_`

```
private:
    std::atomic<HTTPServerStatus> status_{HTTPServerStatus::kStopped};
    std::shared_ptr<HttpRouter> router_{};
```

[↑ Back to docs](http_server_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](http_server_cppm_docs.md)

### `string`

```
public:
    std::thread Start(const std::string &server_address, u16 port);
    void Shutdown();
```

[↑ Back to docs](http_server_cppm_docs.md)

### `struct`

```

enum struct HTTPServerStatus : u8 {
    kStopped = 0,
```

[↑ Back to docs](http_server_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_server_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](http_server_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `thread`

```
public:
    std::thread Start(const std::string &server_address, u16 port);
    void Shutdown();
```

[↑ Back to docs](http_server_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_server_cppm_docs.md)

### `u16`

```
public:
    std::thread Start(const std::string &server_address, u16 port);
    void Shutdown();
```

[↑ Back to docs](http_server_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_server_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_server_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_server_cppm_docs.md)

### `void`

```
    std::thread Start(const std::string &server_address, u16 port);
    void Shutdown();

```

[↑ Back to docs](http_server_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `WebServer`

```
    std::shared_ptr<HttpRouter> router_{};
    std::shared_ptr<WebServer> server_{};

```

[↑ Back to docs](http_server_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_server_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_server_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_server_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](http_server_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_server_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
