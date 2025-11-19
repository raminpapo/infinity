# Keywords Index: user_defined_analyzer_impl.cpp

**Source:** `src/common/analyzer/user_defined_analyzer_impl.cpp`
**Total Keywords:** 147

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `Analyze`

```

std::tuple<std::vector<std::string>, Status> UserDefinedAnalyzer::Analyze(const std::string &text) {
    std::vector<std::string> return_list;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `analyze`

```

module infinity_core:user_defined_analyzer.impl;

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `analyzer`

```

module infinity_core:user_defined_analyzer.impl;

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `analyzer_path_`

```

    std::filesystem::path path = analyzer_path_;

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `append`

```
    PyRun_SimpleString("import sys");
    std::string import_str = fmt::format("sys.path.append('{}')", file_dir);
    PyRun_SimpleString(import_str.c...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `args`

```

    PyObject *args = Py_BuildValue("(s)", text.c_str());
    DeferFn defer_fn4([&]() { Py_XDECREF(args); });
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `Can`

```
    if (function == nullptr || !PyCallable_Check(function)) {
        return {return_list, Status::FailToRunPython(fmt::format("Can't to load function...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `c_str`

```
    std::string import_str = fmt::format("sys.path.append('{}')", file_dir);
    PyRun_SimpleString(import_str.c_str());

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `char`

```

        char *result_ptr{nullptr};
        PyArg_Parse(python_list, "s", &result_ptr);
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `const`

```

std::tuple<std::vector<std::string>, Status> UserDefinedAnalyzer::Analyze(const std::string &text) {
    std::vector<std::string> return_list;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## D

### `DeferFn`

```
    PyGILState_STATE gil_state = PyGILState_Ensure();
    DeferFn defer_fn1([&]() { PyGILState_Release(gil_state); });

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `defer_fn1`

```
    PyGILState_STATE gil_state = PyGILState_Ensure();
    DeferFn defer_fn1([&]() { PyGILState_Release(gil_state); });

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `defer_fn2`

```
    PyObject *module = PyImport_ImportModule(main_filename.c_str());
    DeferFn defer_fn2([&]() { Py_XDECREF(module); });

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `defer_fn3`

```
    PyObject *function = PyObject_GetAttrString(module, "analyze");
    DeferFn defer_fn3([&]() { Py_XDECREF(function); });

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `defer_fn4`

```
    PyObject *args = Py_BuildValue("(s)", text.c_str());
    DeferFn defer_fn4([&]() { Py_XDECREF(args); });

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `defer_fn5`

```
    PyObject *result = PyObject_CallObject(function, args);
    DeferFn defer_fn5([&]() { Py_XDECREF(result); });

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `defer_op`

```
import third_party;
import :defer_op;

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `directory`

```

    // Set module directory
    PyRun_SimpleString("import sys");
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `doesn`

```
    if (!std::filesystem::exists(path)) {
        return {return_list, Status::FailToRunPython(fmt::format("{} doesn't exist!", analyzer_path_))};
   ...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `endif`

```
} // namespace infinity
#endif
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `exist`

```

    if (!std::filesystem::exists(path)) {
        return {return_list, Status::FailToRunPython(fmt::format("{} doesn't exist!", analyzer_path_))};
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `exists`

```

    if (!std::filesystem::exists(path)) {
        return {return_list, Status::FailToRunPython(fmt::format("{} doesn't exist!", analyzer_path_))};
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## F

### `Fail`

```
    if (!std::filesystem::exists(path)) {
        return {return_list, Status::FailToRunPython(fmt::format("{} doesn't exist!", analyzer_path_))};
   ...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `FailToRunPython`

```
    if (!std::filesystem::exists(path)) {
        return {return_list, Status::FailToRunPython(fmt::format("{} doesn't exist!", analyzer_path_))};
   ...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `Failed`

```
    if (result == nullptr || !PyList_Check(result)) {
        return {return_list, Status::FailToRunPython(fmt::format("Failed to use {} to parse: {}"...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `file_dir`

```

    std::string file_dir = path.parent_path();
    std::string file_name = path.filename();
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `file_name`

```
    std::string file_dir = path.parent_path();
    std::string file_name = path.filename();

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `filename`

```
    std::string file_dir = path.parent_path();
    std::string file_name = path.filename();

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `filesystem`

```

    std::filesystem::path path = analyzer_path_;

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `fmt`

```
    if (!std::filesystem::exists(path)) {
        return {return_list, Status::FailToRunPython(fmt::format("{} doesn't exist!", analyzer_path_))};
   ...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `format`

```
    if (!std::filesystem::exists(path)) {
        return {return_list, Status::FailToRunPython(fmt::format("{} doesn't exist!", analyzer_path_))};
   ...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `function`

```

    // Load function: analyze
    PyObject *function = PyObject_GetAttrString(module, "analyze");
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## G

### `gil_state`

```

    PyGILState_STATE gil_state = PyGILState_Ensure();
    DeferFn defer_fn1([&]() { PyGILState_Release(gil_state); });
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## I

### `Import`

```

    // Import the module
    std::filesystem::path filePath(file_name);
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `import`

```

import :user_defined_analyzer;

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `import_str`

```
    PyRun_SimpleString("import sys");
    std::string import_str = fmt::format("sys.path.append('{}')", file_dir);
    PyRun_SimpleString(import_str.c...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `include`

```
#if 0
#include "Python.h"

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:user_defined_analyzer.impl;

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:user_defined_analyzer.impl;

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `Load`

```

    // Load function: analyze
    PyObject *function = PyObject_GetAttrString(module, "analyze");
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `len`

```
    std::string file_dir = path.parent_path();
    std::string file_name = path.filename();

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `load`

```
    if (module == nullptr) {
        return {return_list, Status::FailToRunPython(fmt::format("Fail to load python module: {}", main_filename))};
    ...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## M

### `main_filename`

```
    std::filesystem::path filePath(file_name);
    std::string main_filename = filePath.stem().string();
    PyObject *module = PyImport_ImportModule(...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `nullptr`

```

    if (module == nullptr) {
        return {return_list, Status::FailToRunPython(fmt::format("Fail to load python module: {}", main_filename))};
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## P

### `PyArg_Parse`

```
        char *result_ptr{nullptr};
        PyArg_Parse(python_list, "s", &result_ptr);
        return_list.push_back(result_ptr);
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `PyCallable_Check`

```

    if (function == nullptr || !PyCallable_Check(function)) {
        return {return_list, Status::FailToRunPython(fmt::format("Can't to load functio...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `PyGILState_Ensure`

```

    PyGILState_STATE gil_state = PyGILState_Ensure();
    DeferFn defer_fn1([&]() { PyGILState_Release(gil_state); });
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `PyGILState_Release`

```
    PyGILState_STATE gil_state = PyGILState_Ensure();
    DeferFn defer_fn1([&]() { PyGILState_Release(gil_state); });

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `PyGILState_STATE`

```

    PyGILState_STATE gil_state = PyGILState_Ensure();
    DeferFn defer_fn1([&]() { PyGILState_Release(gil_state); });
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `PyImport_ImportModule`

```
    std::string main_filename = filePath.stem().string();
    PyObject *module = PyImport_ImportModule(main_filename.c_str());
    DeferFn defer_fn2([...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `PyList_Check`

```

    if (result == nullptr || !PyList_Check(result)) {
        return {return_list, Status::FailToRunPython(fmt::format("Failed to use {} to parse: {}...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `PyList_GET_SIZE`

```
    PyObject *python_list = nullptr;
    size_t len = PyList_GET_SIZE(result);
    return_list.reserve(len);
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `PyList_GetItem`

```
    for (size_t i = 0; i < len; ++i) {
        python_list = PyList_GetItem(result, i);

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `PyObject`

```
    std::string main_filename = filePath.stem().string();
    PyObject *module = PyImport_ImportModule(main_filename.c_str());
    DeferFn defer_fn2([...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `PyObject_CallObject`

```

    PyObject *result = PyObject_CallObject(function, args);
    DeferFn defer_fn5([&]() { Py_XDECREF(result); });
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `PyObject_GetAttrString`

```
    // Load function: analyze
    PyObject *function = PyObject_GetAttrString(module, "analyze");
    DeferFn defer_fn3([&]() { Py_XDECREF(function); ...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `PyRun_SimpleString`

```
    // Set module directory
    PyRun_SimpleString("import sys");
    std::string import_str = fmt::format("sys.path.append('{}')", file_dir);
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `Py_BuildValue`

```

    PyObject *args = Py_BuildValue("(s)", text.c_str());
    DeferFn defer_fn4([&]() { Py_XDECREF(args); });
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `Py_DECREF`

```

//        Py_DECREF(python_list);
//        python_list = nullptr;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `Py_XDECREF`

```
    PyObject *module = PyImport_ImportModule(main_filename.c_str());
    DeferFn defer_fn2([&]() { Py_XDECREF(module); });

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `Python`

```
#if 0
#include "Python.h"

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `parent_path`

```

    std::string file_dir = path.parent_path();
    std::string file_name = path.filename();
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `parse`

```
    if (result == nullptr || !PyList_Check(result)) {
        return {return_list, Status::FailToRunPython(fmt::format("Failed to use {} to parse: {}"...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `path`

```

    std::filesystem::path path = analyzer_path_;

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `push_back`

```
        PyArg_Parse(python_list, "s", &result_ptr);
        return_list.push_back(result_ptr);

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `python`

```
    if (module == nullptr) {
        return {return_list, Status::FailToRunPython(fmt::format("Fail to load python module: {}", main_filename))};
    ...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `python_list`

```

    PyObject *python_list = nullptr;
    size_t len = PyList_GET_SIZE(result);
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `result`

```

    PyObject *result = PyObject_CallObject(function, args);
    DeferFn defer_fn5([&]() { Py_XDECREF(result); });
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `result_ptr`

```

        char *result_ptr{nullptr};
        PyArg_Parse(python_list, "s", &result_ptr);
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `return`

```
std::tuple<std::vector<std::string>, Status> UserDefinedAnalyzer::Analyze(const std::string &text) {
    std::vector<std::string> return_list;

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `return_list`

```
std::tuple<std::vector<std::string>, Status> UserDefinedAnalyzer::Analyze(const std::string &text) {
    std::vector<std::string> return_list;

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `Set`

```

    // Set module directory
    PyRun_SimpleString("import sys");
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `Status`

```

std::tuple<std::vector<std::string>, Status> UserDefinedAnalyzer::Analyze(const std::string &text) {
    std::vector<std::string> return_list;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `size_t`

```
    PyObject *python_list = nullptr;
    size_t len = PyList_GET_SIZE(result);
    return_list.reserve(len);
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `status`

```
import :tokenizer;
import :status;
import third_party;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `std`

```

std::tuple<std::vector<std::string>, Status> UserDefinedAnalyzer::Analyze(const std::string &text) {
    std::vector<std::string> return_list;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `stem`

```
import :term;
import :stemmer;
import :analyzer;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `stemmer`

```
import :term;
import :stemmer;
import :analyzer;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `string`

```

std::tuple<std::vector<std::string>, Status> UserDefinedAnalyzer::Analyze(const std::string &text) {
    std::vector<std::string> return_list;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `sys`

```

    std::filesystem::path path = analyzer_path_;

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## T

### `term`

```

import :term;
import :stemmer;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `text`

```

std::tuple<std::vector<std::string>, Status> UserDefinedAnalyzer::Analyze(const std::string &text) {
    std::vector<std::string> return_list;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `third_party`

```
import :status;
import third_party;
import :defer_op;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `tokenizer`

```
import :analyzer;
import :tokenizer;
import :status;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `tuple`

```

std::tuple<std::vector<std::string>, Status> UserDefinedAnalyzer::Analyze(const std::string &text) {
    std::vector<std::string> return_list;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `UserDefinedAnalyzer`

```

std::tuple<std::vector<std::string>, Status> UserDefinedAnalyzer::Analyze(const std::string &text) {
    std::vector<std::string> return_list;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `user_defined_analyzer`

```

module infinity_core:user_defined_analyzer.impl;

```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `vector`

```

std::tuple<std::vector<std::string>, Status> UserDefinedAnalyzer::Analyze(const std::string &text) {
    std::vector<std::string> return_list;
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
