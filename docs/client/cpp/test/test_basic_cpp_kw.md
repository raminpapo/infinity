# Keywords Index: test_basic.cpp

**Source:** `client/cpp/test/test_basic.cpp`
**Total Keywords:** 85

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `auto`

```
    std::vector<std::string> db_names = infinity_client.ListDatabases();
    for (auto &db_name : db_names) {
        std::cout << db_name << std::end...
```

[↑ Back to docs](test_basic_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_basic_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `Client`

```
int main() {
    infinity::client::Client infinity_client = infinity::client::Client::Connect("127.0.0.1", 23817);

```

[↑ Back to docs](test_basic_cpp_docs.md)

### `ClientStatus`

```

    infinity::client::ClientStatus status = infinity_client.CreateDatabase("db1");
    if (!status.IsOK()) {
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `Connect`

```
int main() {
    infinity::client::Client infinity_client = infinity::client::Client::Connect("127.0.0.1", 23817);

```

[↑ Back to docs](test_basic_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `CreateDatabase`

```

    infinity::client::ClientStatus status = infinity_client.CreateDatabase("db1");
    if (!status.IsOK()) {
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `cerr`

```
    if (!status.IsOK()) {
        std::cerr << status.ErrorMessage() << std::endl;
        return static_cast<int>(status.ErrorCode());
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `client`

```

#include "infinity_client.h"
#include "iostream"
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `cout`

```
    for (auto &db_name : db_names) {
        std::cout << db_name << std::endl;
    }
```

[↑ Back to docs](test_basic_cpp_docs.md)


## D

### `Disconnect`

```

    infinity_client.Disconnect();
    return 0;
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `DropDatabase`

```

    status = infinity_client.DropDatabase("db1");
    if (!status.IsOK()) {
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `db1`

```

    infinity::client::ClientStatus status = infinity_client.CreateDatabase("db1");
    if (!status.IsOK()) {
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `db_name`

```

    std::vector<std::string> db_names = infinity_client.ListDatabases();
    for (auto &db_name : db_names) {
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `db_names`

```

    std::vector<std::string> db_names = infinity_client.ListDatabases();
    for (auto &db_name : db_names) {
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_basic_cpp_docs.md)


## E

### `ErrorCode`

```
        std::cerr << status.ErrorMessage() << std::endl;
        return static_cast<int>(status.ErrorCode());
    }
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `ErrorMessage`

```
    if (!status.IsOK()) {
        std::cerr << status.ErrorMessage() << std::endl;
        return static_cast<int>(status.ErrorCode());
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `endl`

```
    if (!status.IsOK()) {
        std::cerr << status.ErrorMessage() << std::endl;
        return static_cast<int>(status.ErrorCode());
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_basic_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_basic_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_basic_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_basic_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `IsOK`

```
    infinity::client::ClientStatus status = infinity_client.CreateDatabase("db1");
    if (!status.IsOK()) {
        std::cerr << status.ErrorMessage(...
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `include`

```

#include "infinity_client.h"
#include "iostream"
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `infinity`

```

#include "infinity_client.h"
#include "iostream"
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `infinity_client`

```

#include "infinity_client.h"
#include "iostream"
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `int`

```

int main() {
    infinity::client::Client infinity_client = infinity::client::Client::Connect("127.0.0.1", 23817);
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `iostream`

```
#include "infinity_client.h"
#include "iostream"

```

[↑ Back to docs](test_basic_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_basic_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `ListDatabases`

```

    std::vector<std::string> db_names = infinity_client.ListDatabases();
    for (auto &db_name : db_names) {
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_basic_cpp_docs.md)


## M

### `main`

```

int main() {
    infinity::client::Client infinity_client = infinity::client::Client::Connect("127.0.0.1", 23817);
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_basic_cpp_docs.md)


## N

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_basic_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_basic_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_basic_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `return`

```
        std::cerr << status.ErrorMessage() << std::endl;
        return static_cast<int>(status.ErrorCode());
    }
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_basic_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `static_cast`

```
        std::cerr << status.ErrorMessage() << std::endl;
        return static_cast<int>(status.ErrorCode());
    }
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `status`

```

    infinity::client::ClientStatus status = infinity_client.CreateDatabase("db1");
    if (!status.IsOK()) {
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `std`

```
    if (!status.IsOK()) {
        std::cerr << status.ErrorMessage() << std::endl;
        return static_cast<int>(status.ErrorCode());
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `string`

```

    std::vector<std::string> db_names = infinity_client.ListDatabases();
    for (auto &db_name : db_names) {
```

[↑ Back to docs](test_basic_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_basic_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_basic_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `vector`

```

    std::vector<std::string> db_names = infinity_client.ListDatabases();
    for (auto &db_name : db_names) {
```

[↑ Back to docs](test_basic_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_basic_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_basic_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_basic_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
