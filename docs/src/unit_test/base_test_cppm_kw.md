# Keywords Index: base_test.cppm

**Source:** `src/unit_test/base_test.cppm`
**Total Keywords:** 260

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_test_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_test_cppm_docs.md)

### `abort`

```
            std::cerr << "Please create directory " << infinity_home_ << " and ensure current user has RWX permission of it." << std::endl;
          ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `absolute`

```
        if (config_path_str != BaseTestParamStr::NULL_CONFIG_PATH) {
            config_path = std::make_shared<std::string>(std::filesystem::absolute...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_test_cppm_docs.md)

### `all`

```
private:
    // Validate if given path satisfy all of following:
    // - The path is a directory or symlink to a directory.
```

[↑ Back to docs](base_test_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_test_cppm_docs.md)

### `app`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_test_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_test_cppm_docs.md)

### `auto`

```
        const char *infinity_db_dirs[] = {GetFullDataDir(), GetFullWalDir(), GetFullLogDir(), GetFullTmpDir(), GetFullPersistDir(), GetCatalogDir()};
...
```

[↑ Back to docs](base_test_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `BaseTest`

```
export template <typename T>
class BaseTestWithParam : public std::conditional_t<std::is_same_v<T, void>, ::testing::Test, ::testing::TestWithParam<T>...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `BaseTestNoParam`

```

export class BaseTestNoParam : public BaseTestWithParam<void> {
public:
```

[↑ Back to docs](base_test_cppm_docs.md)

### `BaseTestParamStr`

```

export class BaseTestParamStr : public BaseTestWithParam<std::string> {
public:
```

[↑ Back to docs](base_test_cppm_docs.md)

### `BaseTestWithParam`

```
export template <typename T>
class BaseTestWithParam : public std::conditional_t<std::is_same_v<T, void>, ::testing::Test, ::testing::TestWithParam<T>...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `base_test`

```

export module infinity_core:ut.base_test;

```

[↑ Back to docs](base_test_cppm_docs.md)

### `block`

```

    // Create a data block with two columns, each with the specified row count.
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `bool`

```
        const char *infinity_home_ = GetHomeDir();
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
            std::cerr << "Pleas...
```

[↑ Back to docs](base_test_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `CONFIG_PATH`

```
public:
    static constexpr const char *NULL_CONFIG_PATH = "";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `Check`

```

    // Check if the file paths exist or not.
    void CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_fil...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `CheckFilePaths`

```
    // Check if the file paths exist or not.
    void CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `CleanupDbDirs`

```

    void CleanupDbDirs() {
        const char *infinity_db_dirs[] = {GetFullDataDir(), GetFullWalDir(), GetFullLogDir(), GetFullTmpDir(), GetFullPers...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `CleanupDirectory`

```
        for (auto &dir : infinity_db_dirs) {
            CleanupDirectory(dir);
        }
```

[↑ Back to docs](base_test_cppm_docs.md)

### `CleanupTmpDir`

```
        }
        CleanupTmpDir();
    }
```

[↑ Back to docs](base_test_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_test_cppm_docs.md)

### `Create`

```

    // Create a data block with two columns, each with the specified row count.
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `Current`

```
    // - The path is a directory or symlink to a directory.
    // - Current user has read, write, and execute permission of the path.
    bool Valida...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `cases`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `catalog`

```

    const char *GetCatalogDir() { return "/var/infinity/catalog"; }

```

[↑ Back to docs](base_test_cppm_docs.md)

### `catch`

```
            };
        } catch (const std::filesystem::filesystem_error &e) {
            UnrecoverableError(fmt::format("Failed to cleanup {}, except...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `cerr`

```
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
            std::cerr << "Please create directory " << infinity_home_ << " and ens...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `char`

```
    BaseTestWithParam() {
        const char *infinity_home_ = GetHomeDir();
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
```

[↑ Back to docs](base_test_cppm_docs.md)

### `class`

```
export template <typename T>
class BaseTestWithParam : public std::conditional_t<std::is_same_v<T, void>, ::testing::Test, ::testing::TestWithParam<T>...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `cleanup`

```
        } catch (const std::filesystem::filesystem_error &e) {
            UnrecoverableError(fmt::format("Failed to cleanup {}, exception: {}", dir, ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `close`

```
            return false;
        ofs.close();
        fs::remove(temp_file, ec);
```

[↑ Back to docs](base_test_cppm_docs.md)

### `columns`

```

    // Create a data block with two columns, each with the specified row count.
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `conditional_t`

```
export template <typename T>
class BaseTestWithParam : public std::conditional_t<std::is_same_v<T, void>, ::testing::Test, ::testing::TestWithParam<T>...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `config`

```

    static constexpr const char *CONFIG_PATH = "test/data/config/test.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `config_path`

```
#endif
        auto config_path = std::make_shared<std::string>(BaseTestNoParam::NULL_CONFIG_PATH);
        infinity::InfinityContext::instance().Init...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `config_path_str`

```
#endif
        std::string config_path_str = GetParam();
        config_path = nullptr;
```

[↑ Back to docs](base_test_cppm_docs.md)

### `const`

```
    BaseTestWithParam() {
        const char *infinity_home_ = GetHomeDir();
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
```

[↑ Back to docs](base_test_cppm_docs.md)

### `constexpr`

```
public:
    static constexpr const char *NULL_CONFIG_PATH = "";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_test_cppm_docs.md)

### `count`

```

    // Create a data block with two columns, each with the specified row count.
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `create`

```
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
            std::cerr << "Please create directory " << infinity_home_ << " and ens...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `create_directories`

```
        if (!fs::exists(dir)) {
            std::filesystem::create_directories(p, error_code);
            if (error_code.value() != 0) {
```

[↑ Back to docs](base_test_cppm_docs.md)

### `current`

```
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
            std::cerr << "Please create directory " << infinity_home_ << " and ens...
```

[↑ Back to docs](base_test_cppm_docs.md)


## D

### `DataBlock`

```
    // Create a data block with two columns, each with the specified row count.
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const V...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `Destroy`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `data`

```

    static constexpr const char *CONFIG_PATH = "test/data/config/test.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `default`

```

    ~BaseTestWithParam() override = default;

```

[↑ Back to docs](base_test_cppm_docs.md)

### `delete_file_paths`

```
    // Check if the file paths exist or not.
    void CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `dir`

```
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
            std::cerr << "Please create directory " << infinity_home_ << " and ens...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `dir_entry`

```
        try {
            for (const auto &dir_entry : std::filesystem::directory_iterator{dir}) {
                std::filesystem::remove_all(dir_ent...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `directory`

```
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
            std::cerr << "Please create directory " << infinity_home_ << " and ens...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `directory_iterator`

```
        // Check read and execute permission
        fs::directory_iterator it(path, fs::directory_options::skip_permission_denied, ec);
        if (e...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `directory_options`

```
        // Check read and execute permission
        fs::directory_iterator it(path, fs::directory_options::skip_permission_denied, ec);
        if (e...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `dirty`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_test_cppm_docs.md)


## E

### `EXPECT_EQ`

```
#ifdef INFINITY_DEBUG
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMe...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `Earlier`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `each`

```

    // Create a data block with two columns, each with the specified row count.
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `endif`

```
        infinity::GlobalResourceUsage::Init();
#endif
        auto config_path = std::make_shared<std::string>(BaseTestNoParam::NULL_CONFIG_PATH);
```

[↑ Back to docs](base_test_cppm_docs.md)

### `endl`

```
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
            std::cerr << "Please create directory " << infinity_home_ << " and ens...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `ensure`

```
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
            std::cerr << "Please create directory " << infinity_home_ << " and ens...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `error_code`

```
        fs::path path(path_str);
        std::error_code ec;

```

[↑ Back to docs](base_test_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `exception`

```
import :infinity_context;
import :infinity_exception;

```

[↑ Back to docs](base_test_cppm_docs.md)

### `execute`

```
    // - The path is a directory or symlink to a directory.
    // - Current user has read, write, and execute permission of the path.
    bool Valida...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `exist`

```

    // Check if the file paths exist or not.
    void CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_fil...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `exist_file_paths`

```
    // Check if the file paths exist or not.
    void CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `exists`

```

        // Check if the path exists and is a directory or symlink to a directory
        if (!fs::exists(path, ec) || ec)
```

[↑ Back to docs](base_test_cppm_docs.md)

### `export`

```

export module infinity_core:ut.base_test;

```

[↑ Back to docs](base_test_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_cppm_docs.md)


## F

### `Failed`

```
            if (error_code.value() != 0) {
                UnrecoverableError(fmt::format("Failed to create directory {}", dir));
            }
```

[↑ Back to docs](base_test_cppm_docs.md)

### `false`

```
    void SetUp() override {
        // SetPrintStacktrace(false);
    }
```

[↑ Back to docs](base_test_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `filesystem`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](base_test_cppm_docs.md)

### `filesystem_error`

```
            };
        } catch (const std::filesystem::filesystem_error &e) {
            UnrecoverableError(fmt::format("Failed to cleanup {}, except...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `first`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `fmt`

```
            if (error_code.value() != 0) {
                UnrecoverableError(fmt::format("Failed to create directory {}", dir));
            }
```

[↑ Back to docs](base_test_cppm_docs.md)

### `following`

```
private:
    // Validate if given path satisfy all of following:
    // - The path is a directory or symlink to a directory.
```

[↑ Back to docs](base_test_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `format`

```
            if (error_code.value() != 0) {
                UnrecoverableError(fmt::format("Failed to create directory {}", dir));
            }
```

[↑ Back to docs](base_test_cppm_docs.md)

### `fs`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](base_test_cppm_docs.md)

### `function`

```
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt);
    // Create a data block with two columns, each wit...
```

[↑ Back to docs](base_test_cppm_docs.md)


## G

### `GetCatalogDir`

```

    const char *GetCatalogDir() { return "/var/infinity/catalog"; }

```

[↑ Back to docs](base_test_cppm_docs.md)

### `GetFullDataDir`

```

    const char *GetFullDataDir() { return "/var/infinity/data"; }

```

[↑ Back to docs](base_test_cppm_docs.md)

### `GetFullLogDir`

```

    const char *GetFullLogDir() { return "/var/infinity/log"; }

```

[↑ Back to docs](base_test_cppm_docs.md)

### `GetFullPersistDir`

```

    const char *GetFullPersistDir() { return "/var/infinity/persistence"; }

```

[↑ Back to docs](base_test_cppm_docs.md)

### `GetFullTmpDir`

```

    const char *GetFullTmpDir() { return "/var/infinity/tmp"; }

```

[↑ Back to docs](base_test_cppm_docs.md)

### `GetFullWalDir`

```

    const char *GetFullWalDir() { return "/var/infinity/wal"; }

```

[↑ Back to docs](base_test_cppm_docs.md)

### `GetHomeDir`

```
    BaseTestWithParam() {
        const char *infinity_home_ = GetHomeDir();
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
```

[↑ Back to docs](base_test_cppm_docs.md)

### `GetObjectCount`

```
#ifdef INFINITY_DEBUG
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMe...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `GetParam`

```
#endif
        std::string config_path_str = GetParam();
        config_path = nullptr;
```

[↑ Back to docs](base_test_cppm_docs.md)

### `GetRawMemoryCount`

```
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMemoryCount(), 0);
     ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `GetTmpDir`

```

    const char *GetTmpDir() { return "tmp"; }

```

[↑ Back to docs](base_test_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
#endif
```

[↑ Back to docs](base_test_cppm_docs.md)

### `given`

```
private:
    // Validate if given path satisfy all of following:
    // - The path is a directory or symlink to a directory.
```

[↑ Back to docs](base_test_cppm_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](base_test_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](base_test_cppm_docs.md)


## H

### `has`

```
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
            std::cerr << "Please create directory " << infinity_home_ << " and ens...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_test_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
        CleanupDbDirs();
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](base_test_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_test_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_test_cppm_docs.md)

### `InfinityContext`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        Cleanu...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `Init`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        Cleanu...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `InitPhase1`

```
        auto config_path = std::make_shared<std::string>(BaseTestNoParam::NULL_CONFIG_PATH);
        infinity::InfinityContext::instance().InitPhase1(...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `InitPhase2`

```
        infinity::InfinityContext::instance().InitPhase1(config_path);
        infinity::InfinityContext::instance().InitPhase2();
    }
```

[↑ Back to docs](base_test_cppm_docs.md)

### `ifdef`

```
        CleanupDbDirs();
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](base_test_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `import`

```

import :infinity_context;
import :infinity_exception;
```

[↑ Back to docs](base_test_cppm_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](base_test_cppm_docs.md)

### `infinity`

```

export module infinity_core:ut.base_test;

```

[↑ Back to docs](base_test_cppm_docs.md)

### `infinity_context`

```

import :infinity_context;
import :infinity_exception;
```

[↑ Back to docs](base_test_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:ut.base_test;

```

[↑ Back to docs](base_test_cppm_docs.md)

### `infinity_db_dirs`

```
    void CleanupDbDirs() {
        const char *infinity_db_dirs[] = {GetFullDataDir(), GetFullWalDir(), GetFullLogDir(), GetFullTmpDir(), GetFullPersi...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `infinity_exception`

```
import :infinity_context;
import :infinity_exception;

```

[↑ Back to docs](base_test_cppm_docs.md)

### `infinity_home_`

```
    BaseTestWithParam() {
        const char *infinity_home_ = GetHomeDir();
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
```

[↑ Back to docs](base_test_cppm_docs.md)

### `instance`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `ios`

```
        fs::path temp_file = path / "temp_file.txt";
        std::ofstream ofs(temp_file, std::ios::out | std::ios::app);
        if (!ofs)
```

[↑ Back to docs](base_test_cppm_docs.md)

### `is_directory`

```
            return false;
        if (!fs::is_directory(path, ec) && !(fs::is_symlink(path, ec) && fs::is_directory(fs::read_symlink(path), ec)))
    ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `is_same_v`

```
export template <typename T>
class BaseTestWithParam : public std::conditional_t<std::is_same_v<T, void>, ::testing::Test, ::testing::TestWithParam<T>...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `is_symlink`

```
            return false;
        if (!fs::is_directory(path, ec) && !(fs::is_symlink(path, ec) && fs::is_directory(fs::read_symlink(path), ec)))
    ...
```

[↑ Back to docs](base_test_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_test_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_test_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_test_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_test_cppm_docs.md)

### `leave`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_test_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
module;
```

[↑ Back to docs](base_test_cppm_docs.md)

### `log`

```

    const char *GetFullLogDir() { return "/var/infinity/log"; }

```

[↑ Back to docs](base_test_cppm_docs.md)


## M

### `MakeInputBlock`

```
    // Create a data block with two columns, each with the specified row count.
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const V...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `MakeInputBlock1`

```
    // Create a data block with two columns, each with the specified row count (data is specified in the function).
    std::shared_ptr<DataBlock> Mak...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `MakeInputBlock2`

```
    // Create a data block with two columns, each with the specified row count (data is specified in the function).
    std::shared_ptr<DataBlock> Mak...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `make_shared`

```
#endif
        auto config_path = std::make_shared<std::string>(BaseTestNoParam::NULL_CONFIG_PATH);
        infinity::InfinityContext::instance().Init...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `module`

```
// limitations under the License.
module;

```

[↑ Back to docs](base_test_cppm_docs.md)


## N

### `NEW_BG_ON_CONFIG_PATH`

```

    static constexpr const char *NEW_BG_ON_CONFIG_PATH = "test/data/config/test_new_bg_on.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `NEW_BG_ON_CONFIG_PATH2`

```

    static constexpr const char *NEW_BG_ON_CONFIG_PATH2 = "test/data/config/test_new_bg_on_2.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `NEW_CONFIG_NOWAL_PATH`

```

    static constexpr const char *NEW_CONFIG_NOWAL_PATH = "test/data/config/test_new_nowal.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `NEW_CONFIG_PATH`

```

    static constexpr const char *NEW_CONFIG_PATH = "test/data/config/test_new.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `NEW_VFS_OFF_BG_OFF_PATH`

```

    static constexpr const char *NEW_VFS_OFF_BG_OFF_PATH = "test/data/config/test_vfs_off_bg_off.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `NEW_VFS_OFF_BG_ON_CONFIG_PATH`

```

    static constexpr const char *NEW_VFS_OFF_BG_ON_CONFIG_PATH = "test/data/config/test_new_vfs_off_bg_on.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `NEW_VFS_OFF_BG_ON_CONFIG_PATH2`

```

    static constexpr const char *NEW_VFS_OFF_BG_ON_CONFIG_PATH2 = "test/data/config/test_new_vfs_off_bg_on_2.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `NEW_VFS_OFF_CONFIG_NOWAL_PATH`

```

    static constexpr const char *NEW_VFS_OFF_CONFIG_NOWAL_PATH = "test/data/config/test_vfs_off_nowal.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```

    static constexpr const char *NEW_VFS_OFF_CONFIG_PATH = "test/data/config/test_new_vfs_off.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `NULL_CONFIG_PATH`

```
public:
    static constexpr const char *NULL_CONFIG_PATH = "";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `NewBaseTestNoParam`

```

export class NewBaseTestNoParam : public BaseTestWithParam<void> {
public:
```

[↑ Back to docs](base_test_cppm_docs.md)

### `namespace`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](base_test_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `nullptr`

```
        std::string config_path_str = GetParam();
        config_path = nullptr;
        if (config_path_str != BaseTestParamStr::NULL_CONFIG_PATH) {
```

[↑ Back to docs](base_test_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_test_cppm_docs.md)

### `ofs`

```
        fs::path temp_file = path / "temp_file.txt";
        std::ofstream ofs(temp_file, std::ios::out | std::ios::app);
        if (!ofs)
```

[↑ Back to docs](base_test_cppm_docs.md)

### `ofstream`

```
        fs::path temp_file = path / "temp_file.txt";
        std::ofstream ofs(temp_file, std::ios::out | std::ios::app);
        if (!ofs)
```

[↑ Back to docs](base_test_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_test_cppm_docs.md)

### `out`

```
        fs::path temp_file = path / "temp_file.txt";
        std::ofstream ofs(temp_file, std::ios::out | std::ios::app);
        if (!ofs)
```

[↑ Back to docs](base_test_cppm_docs.md)

### `override`

```

    ~BaseTestWithParam() override = default;

```

[↑ Back to docs](base_test_cppm_docs.md)


## P

### `Please`

```
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
            std::cerr << "Please create directory " << infinity_home_ << " and ens...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `path`

```

    // Check if the file paths exist or not.
    void CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_fil...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `path_str`

```
    // - Current user has read, write, and execute permission of the path.
    bool ValidateDirPermission(const char *path_str) {
        fs::path pat...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `paths`

```

    // Check if the file paths exist or not.
    void CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_fil...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `permission`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `persistence`

```

    const char *GetFullPersistDir() { return "/var/infinity/persistence"; }

```

[↑ Back to docs](base_test_cppm_docs.md)

### `private`

```

private:
    // Validate if given path satisfy all of following:
```

[↑ Back to docs](base_test_cppm_docs.md)

### `protected`

```

protected:
    const char *GetHomeDir() { return "/var/infinity"; }
```

[↑ Back to docs](base_test_cppm_docs.md)

### `public`

```
export template <typename T>
class BaseTestWithParam : public std::conditional_t<std::is_same_v<T, void>, ::testing::Test, ::testing::TestWithParam<T>...
```

[↑ Back to docs](base_test_cppm_docs.md)


## R

### `RWX`

```
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
            std::cerr << "Please create directory " << infinity_home_ << " and ens...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `RemoveDbDirs`

```

    void RemoveDbDirs() {
        const char *infinity_db_dirs[] = {GetFullDataDir(), GetFullWalDir(), GetFullLogDir(), GetFullTmpDir(), GetFullPersi...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `RemoveDirectory`

```
        for (auto &dir : infinity_db_dirs) {
            RemoveDirectory(dir);
        }
```

[↑ Back to docs](base_test_cppm_docs.md)

### `read`

```
    // - The path is a directory or symlink to a directory.
    // - Current user has read, write, and execute permission of the path.
    bool Valida...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `read_symlink`

```
            return false;
        if (!fs::is_directory(path, ec) && !(fs::is_symlink(path, ec) && fs::is_directory(fs::read_symlink(path), ec)))
    ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `remove`

```
        ofs.close();
        fs::remove(temp_file, ec);
        if (ec)
```

[↑ Back to docs](base_test_cppm_docs.md)

### `remove_all`

```
            for (const auto &dir_entry : std::filesystem::directory_iterator{dir}) {
                std::filesystem::remove_all(dir_entry.path());
  ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_test_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_test_cppm_docs.md)

### `return`

```
protected:
    const char *GetHomeDir() { return "/var/infinity"; }

```

[↑ Back to docs](base_test_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_test_cppm_docs.md)

### `row`

```

    // Create a data block with two columns, each with the specified row count.
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `row_cnt`

```
    // Create a data block with two columns, each with the specified row count.
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const V...
```

[↑ Back to docs](base_test_cppm_docs.md)


## S

### `S3_STORAGE`

```

    static constexpr const char *S3_STORAGE = "test/data/config/test_minio_s3_storage.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `SetPrintStacktrace`

```
    void SetUp() override {
        // SetPrintStacktrace(false);
    }
```

[↑ Back to docs](base_test_cppm_docs.md)

### `SetUp`

```

    void SetUp() override {
        // SetPrintStacktrace(false);
```

[↑ Back to docs](base_test_cppm_docs.md)

### `satisfy`

```
private:
    // Validate if given path satisfy all of following:
    // - The path is a directory or symlink to a directory.
```

[↑ Back to docs](base_test_cppm_docs.md)

### `shared_ptr`

```
    // Create a data block with two columns, each with the specified row count.
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const V...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `size_t`

```
    // Create a data block with two columns, each with the specified row count.
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const V...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `skip_permission_denied`

```
        // Check read and execute permission
        fs::directory_iterator it(path, fs::directory_options::skip_permission_denied, ec);
        if (e...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_test_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `specified`

```

    // Create a data block with two columns, each with the specified row count.
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `static`

```
public:
    static constexpr const char *NULL_CONFIG_PATH = "";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `std`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](base_test_cppm_docs.md)

### `string`

```
    // Check if the file paths exist or not.
    void CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `symlink`

```
    // Validate if given path satisfy all of following:
    // - The path is a directory or symlink to a directory.
    // - Current user has read, wr...
```

[↑ Back to docs](base_test_cppm_docs.md)


## T

### `TearDown`

```
    }
    void TearDown() override {}

```

[↑ Back to docs](base_test_cppm_docs.md)

### `Test`

```
export template <typename T>
class BaseTestWithParam : public std::conditional_t<std::is_same_v<T, void>, ::testing::Test, ::testing::TestWithParam<T>...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `TestWithParam`

```
export template <typename T>
class BaseTestWithParam : public std::conditional_t<std::is_same_v<T, void>, ::testing::Test, ::testing::TestWithParam<T>...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `The`

```
    // Validate if given path satisfy all of following:
    // - The path is a directory or symlink to a directory.
    // - Current user has read, wr...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `temp_file`

```
        // Check write permission
        fs::path temp_file = path / "temp_file.txt";
        std::ofstream ofs(temp_file, std::ios::out | std::ios::...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `template`

```

export template <typename T>
class BaseTestWithParam : public std::conditional_t<std::is_same_v<T, void>, ::testing::Test, ::testing::TestWithParam<T...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](base_test_cppm_docs.md)

### `test_minio_s3_storage`

```

    static constexpr const char *S3_STORAGE = "test/data/config/test_minio_s3_storage.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `test_new`

```

    static constexpr const char *NEW_CONFIG_PATH = "test/data/config/test_new.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `test_new_bg_on`

```

    static constexpr const char *NEW_BG_ON_CONFIG_PATH = "test/data/config/test_new_bg_on.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `test_new_bg_on_2`

```

    static constexpr const char *NEW_BG_ON_CONFIG_PATH2 = "test/data/config/test_new_bg_on_2.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `test_new_nowal`

```

    static constexpr const char *NEW_CONFIG_NOWAL_PATH = "test/data/config/test_new_nowal.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `test_new_vfs_off`

```

    static constexpr const char *NEW_VFS_OFF_CONFIG_PATH = "test/data/config/test_new_vfs_off.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `test_new_vfs_off_bg_on`

```

    static constexpr const char *NEW_VFS_OFF_BG_ON_CONFIG_PATH = "test/data/config/test_new_vfs_off_bg_on.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `test_new_vfs_off_bg_on_2`

```

    static constexpr const char *NEW_VFS_OFF_BG_ON_CONFIG_PATH2 = "test/data/config/test_new_vfs_off_bg_on_2.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `test_vfs_off`

```

    static constexpr const char *VFS_OFF_CONFIG_PATH = "test/data/config/test_vfs_off.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `test_vfs_off_bg_off`

```

    static constexpr const char *NEW_VFS_OFF_BG_OFF_PATH = "test/data/config/test_vfs_off_bg_off.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `test_vfs_off_nowal`

```

    static constexpr const char *NEW_VFS_OFF_CONFIG_NOWAL_PATH = "test/data/config/test_vfs_off_nowal.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `testing`

```
export template <typename T>
class BaseTestWithParam : public std::conditional_t<std::is_same_v<T, void>, ::testing::Test, ::testing::TestWithParam<T>...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_test_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `tmp`

```

    const char *GetFullTmpDir() { return "/var/infinity/tmp"; }

```

[↑ Back to docs](base_test_cppm_docs.md)

### `toml`

```

    static constexpr const char *CONFIG_PATH = "test/data/config/test.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `true`

```

        return true;
    }
```

[↑ Back to docs](base_test_cppm_docs.md)

### `try`

```
        }
        try {
            for (const auto &dir_entry : std::filesystem::directory_iterator{dir}) {
```

[↑ Back to docs](base_test_cppm_docs.md)

### `two`

```

    // Create a data block with two columns, each with the specified row count.
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `txt`

```
        // Check write permission
        fs::path temp_file = path / "temp_file.txt";
        std::ofstream ofs(temp_file, std::ios::out | std::ios::...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `typename`

```

export template <typename T>
class BaseTestWithParam : public std::conditional_t<std::is_same_v<T, void>, ::testing::Test, ::testing::TestWithParam<T...
```

[↑ Back to docs](base_test_cppm_docs.md)


## U

### `UnInit`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        Cleanu...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_test_cppm_docs.md)

### `UnrecoverableError`

```
            if (error_code.value() != 0) {
                UnrecoverableError(fmt::format("Failed to create directory {}", dir));
            }
```

[↑ Back to docs](base_test_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_test_cppm_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](base_test_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `user`

```
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
            std::cerr << "Please create directory " << infinity_home_ << " and ens...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `using`

```

export using BaseTest = BaseTestWithParam<void>;

```

[↑ Back to docs](base_test_cppm_docs.md)


## V

### `VFS_OFF_CONFIG_PATH`

```

    static constexpr const char *VFS_OFF_CONFIG_PATH = "test/data/config/test_vfs_off.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `Validate`

```
        const char *infinity_home_ = GetHomeDir();
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
            std::cerr << "Pleas...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `ValidateDirPermission`

```
        const char *infinity_home_ = GetHomeDir();
        if (bool ok = ValidateDirPermission(infinity_home_); !ok) {
            std::cerr << "Pleas...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `Value`

```
    // Create a data block with two columns, each with the specified row count.
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const V...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_test_cppm_docs.md)

### `value`

```
            std::filesystem::create_directories(p, error_code);
            if (error_code.value() != 0) {
                UnrecoverableError(fmt::for...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `var`

```
protected:
    const char *GetHomeDir() { return "/var/infinity"; }

```

[↑ Back to docs](base_test_cppm_docs.md)

### `vector`

```
    // Check if the file paths exist or not.
    void CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `void`

```
export template <typename T>
class BaseTestWithParam : public std::conditional_t<std::is_same_v<T, void>, ::testing::Test, ::testing::TestWithParam<T>...
```

[↑ Back to docs](base_test_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `wal`

```

    static constexpr const char *NEW_CONFIG_NOWAL_PATH = "test/data/config/test_new_nowal.toml";

```

[↑ Back to docs](base_test_cppm_docs.md)

### `what`

```
        } catch (const std::filesystem::filesystem_error &e) {
            UnrecoverableError(fmt::format("Failed to cleanup {}, exception: {}", dir, ...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `write`

```
    // - The path is a directory or symlink to a directory.
    // - Current user has read, write, and execute permission of the path.
    bool Valida...
```

[↑ Back to docs](base_test_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_test_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_test_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_test_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
