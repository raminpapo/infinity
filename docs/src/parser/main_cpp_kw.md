# Keywords Index: main.cpp

**Source:** `src/parser/main.cpp`
**Total Keywords:** 105

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](main_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](main_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](main_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](main_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](main_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](main_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](main_cpp_docs.md)

### `auto`

```

auto main() -> int {
    using namespace infinity;
```

[↑ Back to docs](main_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](main_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](main_cpp_docs.md)

### `CTOR`

```
public:
    test() { std::cout << "CTOR" << std::endl; }
    ~test() { std::cout << "DTOR" << std::endl; }
```

[↑ Back to docs](main_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](main_cpp_docs.md)

### `class`

```

class test {
public:
```

[↑ Back to docs](main_cpp_docs.md)

### `collection`

```
    std::vector<std::string> inputs;
    inputs.emplace_back("create collection c1;");
    inputs.emplace_back("create schema s1;");
```

[↑ Back to docs](main_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](main_cpp_docs.md)

### `const`

```

    for (const std::string &input : inputs) {
        parser->Parse(input, result.get());
```

[↑ Back to docs](main_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](main_cpp_docs.md)

### `cout`

```
public:
    test() { std::cout << "CTOR" << std::endl; }
    ~test() { std::cout << "DTOR" << std::endl; }
```

[↑ Back to docs](main_cpp_docs.md)

### `create`

```
    std::vector<std::string> inputs;
    inputs.emplace_back("create collection c1;");
    inputs.emplace_back("create schema s1;");
```

[↑ Back to docs](main_cpp_docs.md)

### `csv`

```
    inputs.emplace_back("drop schema if exists s2;");
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv);");
    inputs.emplace_bac...
```

[↑ Back to docs](main_cpp_docs.md)


## D

### `DTOR`

```
    test() { std::cout << "CTOR" << std::endl; }
    ~test() { std::cout << "DTOR" << std::endl; }
};
```

[↑ Back to docs](main_cpp_docs.md)

### `delimiter`

```
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv, header);");
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv...
```

[↑ Back to docs](main_cpp_docs.md)

### `describe`

```
    inputs.emplace_back("show tables;");
    inputs.emplace_back("describe t1;");
    inputs.emplace_back("describe s1.t1;");
```

[↑ Back to docs](main_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](main_cpp_docs.md)

### `drop`

```

    inputs.emplace_back("drop collection c1;");
    inputs.emplace_back("drop schema s1;");
```

[↑ Back to docs](main_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](main_cpp_docs.md)

### `emplace_back`

```
    std::vector<std::string> inputs;
    inputs.emplace_back("create collection c1;");
    inputs.emplace_back("create schema s1;");
```

[↑ Back to docs](main_cpp_docs.md)

### `endl`

```
public:
    test() { std::cout << "CTOR" << std::endl; }
    ~test() { std::cout << "DTOR" << std::endl; }
```

[↑ Back to docs](main_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](main_cpp_docs.md)

### `exists`

```
    inputs.emplace_back("create schema s1;");
    inputs.emplace_back("create collection if not exists c2;");
    inputs.emplace_back("create schema i...
```

[↑ Back to docs](main_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](main_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](main_cpp_docs.md)

### `filename`

```
    inputs.emplace_back("drop schema if exists s2;");
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv);");
    inputs.emplace_bac...
```

[↑ Back to docs](main_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](main_cpp_docs.md)

### `format`

```
    inputs.emplace_back("drop schema if exists s2;");
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv);");
    inputs.emplace_bac...
```

[↑ Back to docs](main_cpp_docs.md)

### `from`

```
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv, header, delimiter '|');");
    inputs.emplace_back("copy t2 from '/usr/filename'...
```

[↑ Back to docs](main_cpp_docs.md)


## G

### `get`

```
    for (const std::string &input : inputs) {
        parser->Parse(input, result.get());
        std::cout << result->ToString() << std::endl;
```

[↑ Back to docs](main_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](main_cpp_docs.md)


## H

### `header`

```
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv);");
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv, header...
```

[↑ Back to docs](main_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](main_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](main_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](main_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](main_cpp_docs.md)

### `include`

```

#include "sql_parser.h"
#include <iostream>
```

[↑ Back to docs](main_cpp_docs.md)

### `infinity`

```
auto main() -> int {
    using namespace infinity;
    std::vector<std::string> inputs;
```

[↑ Back to docs](main_cpp_docs.md)

### `input`

```
    using namespace infinity;
    std::vector<std::string> inputs;
    inputs.emplace_back("create collection c1;");
```

[↑ Back to docs](main_cpp_docs.md)

### `inputs`

```
    using namespace infinity;
    std::vector<std::string> inputs;
    inputs.emplace_back("create collection c1;");
```

[↑ Back to docs](main_cpp_docs.md)

### `int`

```

auto main() -> int {
    using namespace infinity;
```

[↑ Back to docs](main_cpp_docs.md)

### `iostream`

```
#include "sql_parser.h"
#include <iostream>

```

[↑ Back to docs](main_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](main_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](main_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](main_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](main_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](main_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](main_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](main_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](main_cpp_docs.md)


## M

### `main`

```

auto main() -> int {
    using namespace infinity;
```

[↑ Back to docs](main_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();
```

[↑ Back to docs](main_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](main_cpp_docs.md)


## N

### `namespace`

```
auto main() -> int {
    using namespace infinity;
    std::vector<std::string> inputs;
```

[↑ Back to docs](main_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](main_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](main_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](main_cpp_docs.md)


## P

### `Parse`

```

    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();
```

[↑ Back to docs](main_cpp_docs.md)

### `ParserResult`

```
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();

```

[↑ Back to docs](main_cpp_docs.md)

### `parser`

```

#include "sql_parser.h"
#include <iostream>
```

[↑ Back to docs](main_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](main_cpp_docs.md)

### `public`

```
class test {
public:
    test() { std::cout << "CTOR" << std::endl; }
```

[↑ Back to docs](main_cpp_docs.md)


## R

### `Reset`

```
        std::cout << result->ToString() << std::endl;
        result->Reset();
    }
```

[↑ Back to docs](main_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](main_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](main_cpp_docs.md)

### `result`

```
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();

```

[↑ Back to docs](main_cpp_docs.md)

### `return`

```
    }
    return 0;
}
```

[↑ Back to docs](main_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](main_cpp_docs.md)


## S

### `SQLParser`

```

    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();
```

[↑ Back to docs](main_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](main_cpp_docs.md)

### `schema`

```
    inputs.emplace_back("create collection c1;");
    inputs.emplace_back("create schema s1;");
    inputs.emplace_back("create collection if not exis...
```

[↑ Back to docs](main_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();
```

[↑ Back to docs](main_cpp_docs.md)

### `show`

```
    inputs.emplace_back("copy t2 to '/usr/filename' with (format xml);");
    inputs.emplace_back("show tables;");
    inputs.emplace_back("describe t...
```

[↑ Back to docs](main_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](main_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](main_cpp_docs.md)

### `sql_parser`

```

#include "sql_parser.h"
#include <iostream>
```

[↑ Back to docs](main_cpp_docs.md)

### `std`

```
public:
    test() { std::cout << "CTOR" << std::endl; }
    ~test() { std::cout << "DTOR" << std::endl; }
```

[↑ Back to docs](main_cpp_docs.md)

### `string`

```
    using namespace infinity;
    std::vector<std::string> inputs;
    inputs.emplace_back("create collection c1;");
```

[↑ Back to docs](main_cpp_docs.md)


## T

### `ToString`

```
        parser->Parse(input, result.get());
        std::cout << result->ToString() << std::endl;
        result->Reset();
```

[↑ Back to docs](main_cpp_docs.md)

### `tables`

```
    inputs.emplace_back("copy t2 to '/usr/filename' with (format xml);");
    inputs.emplace_back("show tables;");
    inputs.emplace_back("describe t...
```

[↑ Back to docs](main_cpp_docs.md)

### `test`

```

class test {
public:
```

[↑ Back to docs](main_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](main_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](main_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](main_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](main_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](main_cpp_docs.md)

### `using`

```
auto main() -> int {
    using namespace infinity;
    std::vector<std::string> inputs;
```

[↑ Back to docs](main_cpp_docs.md)

### `usr`

```
    inputs.emplace_back("drop schema if exists s2;");
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv);");
    inputs.emplace_bac...
```

[↑ Back to docs](main_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](main_cpp_docs.md)

### `vector`

```
    using namespace infinity;
    std::vector<std::string> inputs;
    inputs.emplace_back("create collection c1;");
```

[↑ Back to docs](main_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](main_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](main_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](main_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](main_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](main_cpp_docs.md)


## X

### `xml`

```

    inputs.emplace_back("copy t2 from '/usr/filename' with (format xml);");
    inputs.emplace_back("copy t2 to '/usr/filename' with (format xml);");
```

[↑ Back to docs](main_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](main_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](main_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
