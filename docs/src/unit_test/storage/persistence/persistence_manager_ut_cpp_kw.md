# Keywords Index: persistence_manager_ut.cpp

**Source:** `src/unit_test/storage/persistence/persistence_manager_ut.cpp`
**Total Keywords:** 147

---


## A

### `ASSERT_EQ`

```
    ASSERT_TRUE(fs::exists(obj_fp));
    ASSERT_EQ(obj_addr.part_size_, data.size());
    size_t obj_file_size = fs::file_size(obj_fp);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `ASSERT_FALSE`

```
    for (const auto &obj_path : obj_paths) {
        ASSERT_FALSE(fs::exists(obj_path));
    }
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `ASSERT_LE`

```
    size_t obj_file_size = fs::file_size(obj_fp);
    ASSERT_LE(obj_file_size, ObjSizeLimit);

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `ASSERT_TRUE`

```
    fs::path obj_fp(obj_path);
    ASSERT_TRUE(fs::exists(obj_fp));
    ASSERT_EQ(obj_addr.part_size_, data.size());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `auto`

```

    auto [pm_file_handle, status] = VirtualStore::Open(obj_path, FileAccessMode::kRead);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## B

### `BaseTest`

```

class PersistenceManagerTest : public BaseTest {
public:
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `begin`

```
    std::mt19937 g(rd());
    std::shuffle(file_paths.begin(), file_paths.end(), g);

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `buffer`

```
    auto file_size = obj_addr.part_size_;
    auto buffer = std::make_unique<char[]>(file_size);
    auto [nread, read_status] = pm_file_handle->Read(...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## C

### `CheckObjData`

```

    void CheckObjData(const std::string &obj_addr, const std::string &data);

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `Cleanup`

```

TEST_F(PersistenceManagerTest, CleanupBasic) {
    std::string file_path_base = file_dir_ + "/persist_file";
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `CleanupBasic`

```

TEST_F(PersistenceManagerTest, CleanupBasic) {
    std::string file_path_base = file_dir_ + "/persist_file";
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `CurrentObjFinalize`

```
    ASSERT_EQ(obj_addr.part_size_, persist_str.size());
    PersistWriteResult result2 = pm_->CurrentObjFinalize();
    handler_->HandleWriteResult(re...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `c_str`

```

        system(("mkdir -p " + workspace_).c_str());
        system(("mkdir -p " + file_dir_).c_str());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `catalog`

```
        file_dir_ = std::string(GetFullTmpDir()) + "/persistence_src";
        catalog_dir_ = std::string(GetFullTmpDir()) + "/catalog";

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `catalog_dir_`

```
        file_dir_ = std::string(GetFullTmpDir()) + "/persistence_src";
        catalog_dir_ = std::string(GetFullTmpDir()) + "/catalog";

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `char`

```
    auto file_size = obj_addr.part_size_;
    auto buffer = std::make_unique<char[]>(file_size);
    auto [nread, read_status] = pm_file_handle->Read(...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `class`

```

class PersistenceManagerTest : public BaseTest {
public:
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `close`

```
    out_file << persist_str;
    out_file.close();
    PersistWriteResult result = pm_->Persist(file_path, file_path);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `const`

```

    void CheckObjData(const std::string &obj_addr, const std::string &data);

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `constexpr`

```
    std::unique_ptr<PersistenceManager> pm_{};
    static constexpr int ObjSizeLimit = 128;
    std::unique_ptr<PersistResultHandler> handler_;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## D

### `data`

```

    void CheckObjData(const std::string &obj_addr, const std::string &data);

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## E

### `EXPECT_TRUE`

```
        Status status = kv_store_->Init(catalog_dir_);
        EXPECT_TRUE(status.ok());
        pm_ = std::make_unique<PersistenceManager>(infinity::...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `emplace_back`

```

        threads.emplace_back([this, file_path, persist_str, &obj_addrs, &obj_mutex]() {
            PersistWriteResult result = pm_->Persist(file_pat...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `end`

```
    std::mt19937 g(rd());
    std::shuffle(file_paths.begin(), file_paths.end(), g);

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `exists`

```
    fs::path obj_fp(obj_path);
    ASSERT_TRUE(fs::exists(obj_fp));
    ASSERT_EQ(obj_addr.part_size_, data.size());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## F

### `FileAccessMode`

```

    auto [pm_file_handle, status] = VirtualStore::Open(obj_path, FileAccessMode::kRead);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `file_dir_`

```
        workspace_ = std::string(GetFullTmpDir()) + "/persistence";
        file_dir_ = std::string(GetFullTmpDir()) + "/persistence_src";
        cat...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `file_path`

```

void PersistenceManagerTest::CheckObjData(const std::string &local_file_path, const std::string &data) {
    PersistReadResult result = pm_->GetObjCa...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `file_path_base`

```
TEST_F(PersistenceManagerTest, PersistMultiFile) {
    std::string file_path_base = file_dir_ + "/persist_file";
    std::vector<std::string> file_pat...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `file_paths`

```
    std::string file_path_base = file_dir_ + "/persist_file";
    std::vector<std::string> file_paths;
    std::vector<std::string> persist_strs;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `file_size`

```
    ASSERT_EQ(obj_addr.part_size_, data.size());
    size_t obj_file_size = fs::file_size(obj_fp);
    ASSERT_LE(obj_file_size, ObjSizeLimit);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `filesystem`

```
using namespace infinity;
namespace fs = std::filesystem;

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `for`

```
    std::vector<ObjAddr> obj_addrs;
    for (size_t i = 0; i < 10; ++i) {
        std::string file_path = file_path_base + std::to_string(i);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `fs`

```
using namespace infinity;
namespace fs = std::filesystem;

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## G

### `GetFullTmpDir`

```
        BaseTest::RemoveDbDirs();
        workspace_ = std::string(GetFullTmpDir()) + "/persistence";
        file_dir_ = std::string(GetFullTmpDir())...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `GetObjCache`

```
void PersistenceManagerTest::CheckObjData(const std::string &local_file_path, const std::string &data) {
    PersistReadResult result = pm_->GetObjCac...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `GetObjPath`

```
    const ObjAddr &obj_addr = handler_->HandleReadResult(result);
    std::string obj_path = pm_->GetObjPath(obj_addr.obj_key_);
    fs::path obj_fp(o...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `get`

```
        pm_ = std::make_unique<PersistenceManager>(infinity::InfinityContext::instance().storage(), workspace_, file_dir_, ObjSizeLimit);
        pm_-...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## H

### `HandleReadResult`

```
    PersistReadResult result = pm_->GetObjCache(local_file_path);
    const ObjAddr &obj_addr = handler_->HandleReadResult(result);
    std::string ob...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `HandleWriteResult`

```
    PersistWriteResult res = pm_->PutObjCache(local_file_path);
    handler_->HandleWriteResult(res);
}
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `handler_`

```
        pm_->SetKvStore(kv_store_.get());
        handler_ = std::make_unique<PersistResultHandler>(pm_.get());
    }
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## I

### `InfinityContext`

```
        EXPECT_TRUE(status.ok());
        pm_ = std::make_unique<PersistenceManager>(infinity::InfinityContext::instance().storage(), workspace_, file...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `Init`

```
        kv_store_ = std::make_unique<KVStore>();
        Status status = kv_store_->Init(catalog_dir_);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.persistence_manager;

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.persistence_manager;

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `insert`

```
        obj_addrs.push_back(obj_addr);
        obj_paths.insert(workspace_ + "/" + obj_addr.obj_key_);
    }
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `instance`

```
        EXPECT_TRUE(status.ok());
        pm_ = std::make_unique<PersistenceManager>(infinity::InfinityContext::instance().storage(), workspace_, file...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `int`

```
    std::unique_ptr<PersistenceManager> pm_{};
    static constexpr int ObjSizeLimit = 128;
    std::unique_ptr<PersistResultHandler> handler_;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## J

### `join`

```
    for (auto &thread : threads) {
        thread.join();
    }
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## K

### `KVStore`

```

        kv_store_ = std::make_unique<KVStore>();
        Status status = kv_store_->Init(catalog_dir_);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `kv_store`

```
import :local_file_handle;
import :kv_store;
import :status;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `kv_store_`

```

        kv_store_ = std::make_unique<KVStore>();
        Status status = kv_store_->Init(catalog_dir_);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## L

### `local_file_handle`

```
import :persist_result_handler;
import :local_file_handle;
import :kv_store;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `local_file_path`

```

void PersistenceManagerTest::CheckObjData(const std::string &local_file_path, const std::string &data) {
    PersistReadResult result = pm_->GetObjCa...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `lock`

```
            ASSERT_EQ(obj_addr.part_size_, persist_str.size());
            std::unique_lock<std::mutex> lock(obj_mutex);
            obj_addrs[file_p...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## M

### `Manager`

```

class PersistenceManagerTest : public BaseTest {
public:
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `make_unique`

```

        kv_store_ = std::make_unique<KVStore>();
        Status status = kv_store_->Init(catalog_dir_);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `mkdir`

```

        system(("mkdir -p " + workspace_).c_str());
        system(("mkdir -p " + file_dir_).c_str());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `mt19937`

```
    std::random_device rd;
    std::mt19937 g(rd());
    std::shuffle(file_paths.begin(), file_paths.end(), g);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `mutex`

```
    std::vector<std::thread> threads;
    std::mutex obj_mutex;

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
namespace fs = std::filesystem;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `nread`

```
    auto buffer = std::make_unique<char[]>(file_size);
    auto [nread, read_status] = pm_file_handle->Read(buffer.get(), file_size);
    EXPECT_TRUE(...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## O

### `ObjAddr`

```
    PersistReadResult result = pm_->GetObjCache(local_file_path);
    const ObjAddr &obj_addr = handler_->HandleReadResult(result);
    std::string ob...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `ObjSizeLimit`

```
        EXPECT_TRUE(status.ok());
        pm_ = std::make_unique<PersistenceManager>(infinity::InfinityContext::instance().storage(), workspace_, file...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `Open`

```

    auto [pm_file_handle, status] = VirtualStore::Open(obj_path, FileAccessMode::kRead);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `obj_addr`

```

    void CheckObjData(const std::string &obj_addr, const std::string &data);

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `obj_addr_`

```
    handler_->HandleWriteResult(result);
    const ObjAddr &obj_addr = result.obj_addr_;
    ASSERT_TRUE(obj_addr.Valid());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `obj_addrs`

```
    std::vector<std::string> persist_strs;
    std::vector<ObjAddr> obj_addrs;
    for (size_t i = 0; i < 10; ++i) {
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `obj_file_size`

```
    ASSERT_EQ(obj_addr.part_size_, data.size());
    size_t obj_file_size = fs::file_size(obj_fp);
    ASSERT_LE(obj_file_size, ObjSizeLimit);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `obj_fp`

```
    std::string obj_path = pm_->GetObjPath(obj_addr.obj_key_);
    fs::path obj_fp(obj_path);
    ASSERT_TRUE(fs::exists(obj_fp));
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `obj_key_`

```
    const ObjAddr &obj_addr = handler_->HandleReadResult(result);
    std::string obj_path = pm_->GetObjPath(obj_addr.obj_key_);
    fs::path obj_fp(o...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `obj_mutex`

```
    std::vector<std::thread> threads;
    std::mutex obj_mutex;

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `obj_path`

```
    const ObjAddr &obj_addr = handler_->HandleReadResult(result);
    std::string obj_path = pm_->GetObjPath(obj_addr.obj_key_);
    fs::path obj_fp(o...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `obj_paths`

```
    std::vector<ObjAddr> obj_addrs;
    std::set<std::string> obj_paths;

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `ofstream`

```
    std::string file_path = file_dir_ + "/persist_file";
    std::ofstream out_file(file_path);
    std::string persist_str = "Persistence Manager Tes...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `out_file`

```
    std::string file_path = file_dir_ + "/persist_file";
    std::ofstream out_file(file_path);
    std::string persist_str = "Persistence Manager Tes...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `override`

```
public:
    void SetUp() override {
        BaseTest::RemoveDbDirs();
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## P

### `Persist`

```

class PersistenceManagerTest : public BaseTest {
public:
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `PersistFileBasic`

```

TEST_F(PersistenceManagerTest, PersistFileBasic) {
    std::string file_path = file_dir_ + "/persist_file";
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `PersistFileMultiThread`

```

TEST_F(PersistenceManagerTest, PersistFileMultiThread) {
    std::string file_path_base = file_dir_ + "/persist_file";
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `PersistMultiFile`

```

TEST_F(PersistenceManagerTest, PersistMultiFile) {
    std::string file_path_base = file_dir_ + "/persist_file";
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `PersistReadResult`

```
void PersistenceManagerTest::CheckObjData(const std::string &local_file_path, const std::string &data) {
    PersistReadResult result = pm_->GetObjCac...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `PersistResultHandler`

```
        pm_->SetKvStore(kv_store_.get());
        handler_ = std::make_unique<PersistResultHandler>(pm_.get());
    }
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `PersistWriteResult`

```

    PersistWriteResult res = pm_->PutObjCache(local_file_path);
    handler_->HandleWriteResult(res);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `Persistence`

```

class PersistenceManagerTest : public BaseTest {
public:
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `PersistenceManager`

```

class PersistenceManagerTest : public BaseTest {
public:
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `PersistenceManagerTest`

```

class PersistenceManagerTest : public BaseTest {
public:
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `PutObjCache`

```

    PersistWriteResult res = pm_->PutObjCache(local_file_path);
    handler_->HandleWriteResult(res);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `part_offset_`

```
    EXPECT_TRUE(status.ok());
    status = pm_file_handle->Seek(obj_addr.part_offset_);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `part_size_`

```
    ASSERT_TRUE(fs::exists(obj_fp));
    ASSERT_EQ(obj_addr.part_size_, data.size());
    size_t obj_file_size = fs::file_size(obj_fp);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `path`

```

void PersistenceManagerTest::CheckObjData(const std::string &local_file_path, const std::string &data) {
    PersistReadResult result = pm_->GetObjCa...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `persist_file`

```
TEST_F(PersistenceManagerTest, PersistFileBasic) {
    std::string file_path = file_dir_ + "/persist_file";
    std::ofstream out_file(file_path);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `persist_result_handler`

```
import third_party;
import :persist_result_handler;
import :local_file_handle;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `persist_str`

```
    std::ofstream out_file(file_path);
    std::string persist_str = "Persistence Manager Test";
    out_file << persist_str;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `persist_strs`

```
    std::vector<std::string> file_paths;
    std::vector<std::string> persist_strs;
    std::vector<ObjAddr> obj_addrs;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `persistence`

```

module infinity_core:ut.persistence_manager;

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `persistence_manager`

```

module infinity_core:ut.persistence_manager;

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `persistence_src`

```
        workspace_ = std::string(GetFullTmpDir()) + "/persistence";
        file_dir_ = std::string(GetFullTmpDir()) + "/persistence_src";
        cat...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `pm_`

```
        EXPECT_TRUE(status.ok());
        pm_ = std::make_unique<PersistenceManager>(infinity::InfinityContext::instance().storage(), workspace_, file...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `pm_file_handle`

```

    auto [pm_file_handle, status] = VirtualStore::Open(obj_path, FileAccessMode::kRead);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `protected`

```

protected:
    std::string workspace_{};
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `public`

```

class PersistenceManagerTest : public BaseTest {
public:
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `push_back`

```
        out_file.close();
        file_paths.push_back(file_path);
        persist_strs.push_back(persist_str);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## R

### `Read`

```
void PersistenceManagerTest::CheckObjData(const std::string &local_file_path, const std::string &data) {
    PersistReadResult result = pm_->GetObjCac...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `RemoveDbDirs`

```
    void SetUp() override {
        BaseTest::RemoveDbDirs();
        workspace_ = std::string(GetFullTmpDir()) + "/persistence";
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `random_device`

```

    std::random_device rd;
    std::mt19937 g(rd());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `read_status`

```
    auto buffer = std::make_unique<char[]>(file_size);
    auto [nread, read_status] = pm_file_handle->Read(buffer.get(), file_size);
    EXPECT_TRUE(...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `res`

```
import third_party;
import :persist_result_handler;
import :local_file_handle;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `result`

```
import third_party;
import :persist_result_handler;
import :local_file_handle;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `result2`

```
    ASSERT_EQ(obj_addr.part_size_, persist_str.size());
    PersistWriteResult result2 = pm_->CurrentObjFinalize();
    handler_->HandleWriteResult(re...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## S

### `Seek`

```
    EXPECT_TRUE(status.ok());
    status = pm_file_handle->Seek(obj_addr.part_offset_);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `SetKvStore`

```
        pm_ = std::make_unique<PersistenceManager>(infinity::InfinityContext::instance().storage(), workspace_, file_dir_, ObjSizeLimit);
        pm_-...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `SetUp`

```
public:
    void SetUp() override {
        BaseTest::RemoveDbDirs();
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `Status`

```
        kv_store_ = std::make_unique<KVStore>();
        Status status = kv_store_->Init(catalog_dir_);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `set`

```
    EXPECT_TRUE(status.ok());
    status = pm_file_handle->Seek(obj_addr.part_offset_);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `shuffle`

```
    std::mt19937 g(rd());
    std::shuffle(file_paths.begin(), file_paths.end(), g);

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `size`

```
    ASSERT_TRUE(fs::exists(obj_fp));
    ASSERT_EQ(obj_addr.part_size_, data.size());
    size_t obj_file_size = fs::file_size(obj_fp);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `size_t`

```
    ASSERT_EQ(obj_addr.part_size_, data.size());
    size_t obj_file_size = fs::file_size(obj_fp);
    ASSERT_LE(obj_file_size, ObjSizeLimit);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `static`

```
    std::unique_ptr<PersistenceManager> pm_{};
    static constexpr int ObjSizeLimit = 128;
    std::unique_ptr<PersistResultHandler> handler_;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `status`

```
import :kv_store;
import :status;

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `std`

```
using namespace infinity;
namespace fs = std::filesystem;

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `storage`

```
        EXPECT_TRUE(status.ok());
        pm_ = std::make_unique<PersistenceManager>(infinity::InfinityContext::instance().storage(), workspace_, file...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `string`

```
        BaseTest::RemoveDbDirs();
        workspace_ = std::string(GetFullTmpDir()) + "/persistence";
        file_dir_ = std::string(GetFullTmpDir())...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `system`

```
using namespace infinity;
namespace fs = std::filesystem;

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(PersistenceManagerTest, PersistFileBasic) {
    std::string file_path = file_dir_ + "/persist_file";
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `Test`

```

class PersistenceManagerTest : public BaseTest {
public:
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `third_party`

```
import :virtual_store;
import third_party;
import :persist_result_handler;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `this`

```

        threads.emplace_back([this, file_path, persist_str, &obj_addrs, &obj_mutex]() {
            PersistWriteResult result = pm_->Persist(file_pat...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `thread`

```
    std::unordered_map<std::string, ObjAddr> obj_addrs;
    std::vector<std::thread> threads;
    std::mutex obj_mutex;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `threads`

```
    std::unordered_map<std::string, ObjAddr> obj_addrs;
    std::vector<std::thread> threads;
    std::mutex obj_mutex;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `to_string`

```
    for (size_t i = 0; i < 10; ++i) {
        std::string file_path = file_path_base + std::to_string(i);
        std::ofstream out_file(file_path);
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## U

### `unique_lock`

```
            ASSERT_EQ(obj_addr.part_size_, persist_str.size());
            std::unique_lock<std::mutex> lock(obj_mutex);
            obj_addrs[file_p...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `unique_ptr`

```
    std::string catalog_dir_{};
    std::unique_ptr<KVStore> kv_store_{};
    std::unique_ptr<PersistenceManager> pm_{};
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `unordered_map`

```
    std::vector<std::string> persist_strs;
    std::unordered_map<std::string, ObjAddr> obj_addrs;
    std::vector<std::thread> threads;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
namespace fs = std::filesystem;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## V

### `Valid`

```
    const ObjAddr &obj_addr = result.obj_addr_;
    ASSERT_TRUE(obj_addr.Valid());
    ASSERT_EQ(obj_addr.part_size_, persist_str.size());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `VirtualStore`

```

    auto [pm_file_handle, status] = VirtualStore::Open(obj_path, FileAccessMode::kRead);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `vector`

```
    std::string file_path_base = file_dir_ + "/persist_file";
    std::vector<std::string> file_paths;
    std::vector<std::string> persist_strs;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `virtual_store`

```
import :persistence_manager;
import :virtual_store;
import third_party;
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)

### `void`

```
public:
    void SetUp() override {
        BaseTest::RemoveDbDirs();
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


## W

### `workspace_`

```
        BaseTest::RemoveDbDirs();
        workspace_ = std::string(GetFullTmpDir()) + "/persistence";
        file_dir_ = std::string(GetFullTmpDir())...
```

[↑ Back to docs](persistence_manager_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
