# Keywords Index: buffer_manager_ut.cpp

**Source:** `src/unit_test/storage/buffer/buffer_manager_ut.cpp`
**Total Keywords:** 302

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `ASSERT_EQ`

```

        ASSERT_EQ(file_info.buffer_obj_->GetBufferSize(), file_info.file_size_);
        LOG_DEBUG(fmt::format("Write file {} size {}", file_info.fil...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `AddObjRc`

```
            BufferObj *buffer_obj = buffer_mgr.AllocateBufferObject(std::move(file_worker));
            buffer_obj->AddObjRc();
            buffer_ob...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `AllocateBufferObject`

```
                                                                buffer_mgr.persistence_manager());
            BufferObj *buffer_obj = buffer_mgr.Allo...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Append`

```
        auto *buffer1 = reinterpret_cast<VarBuffer *>(handle1.GetDataMut());
        buffer1->Append(data.get(), data_size);

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `alloc_new`

```

    virtual void Init(bool alloc_new, FileInfo &file_info) = 0;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `async`

```
            for (size_t thread_i = 0; thread_i < thread_n; ++thread_i) {
                auto f = std::async(std::launch::async, [&, thread_i]() {
   ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `atomic`

```

    void TestRoutine(std::vector<FileInfo> &file_infos, size_t test_i, size_t thread_i, TestObj *test_obj, std::atomic<size_t> &finished_n) {
       ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `auto`

```
        std::function<void(const std::string &)> f = [&](const std::string &path) {
            auto [entries, status] = VirtualStore::ListDirectory(p...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `avg_file_size`

```
    const size_t file_n = 100;
    const size_t avg_file_size = 100;
    const size_t max_file_size = avg_file_size + avg_file_size / 2;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `BaseTest`

```

class BufferManagerTest : public BaseTest {
private:
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `BufferManager`

```

class BufferManagerTest : public BaseTest {
private:
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `BufferManagerParallelTest`

```

class BufferManagerParallelTest : public BufferManagerTest {
protected:
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `BufferManagerTest`

```

class BufferManagerTest : public BaseTest {
private:
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `BufferObj`

```
        BufferManager buffer_mgr(buffer_size, data_dir_, temp_dir_, nullptr);
        std::vector<BufferObj *> buffer_objs;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `BufferObjectInfo`

```
            for (const auto &info : infos) {
                LOG_INFO(fmt::format("BufferObjectInfo: path: {}, status: {}, type: {}, size: {}",
      ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `BufferStatusToString`

```
                                     info.object_path_,
                                     BufferStatusToString(info.buffered_status_),
            ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `BufferTypeToString`

```
                                     BufferStatusToString(info.buffered_status_),
                                     BufferTypeToString(info.buffere...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `because`

```
    const size_t max_file_size = avg_file_size + avg_file_size / 2;
    // *2 because BufferManager::RequestSpace may scan buffer obj that is loading/...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `bool`

```
                auto *buffer_obj = buffer_objs[i];
                bool write = buffer_obj->Save();
                if (write) {
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `break`

```
            if (!success) {
                break;
            }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `buffer`

```

module infinity_core:ut.buffer_manager;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `buffer1`

```
        auto handle1 = buffer_objs[0]->Load();
        auto *buffer1 = reinterpret_cast<VarBuffer *>(handle1.GetDataMut());
        buffer1->Append(da...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `buffer2`

```
        auto handle2 = buffer_objs[1]->Load();
        auto *buffer2 = reinterpret_cast<VarBuffer *>(handle2.GetDataMut());
        buffer2->Append(da...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `buffer3`

```
        auto handle3 = buffer_objs[2]->Load();
        auto *buffer3 = reinterpret_cast<VarBuffer *>(handle3.GetDataMut());
        bool free_success ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `buffer_handle`

```
import third_party;
import :buffer_handle;
import :infinity_context;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `buffer_manager`

```

module infinity_core:ut.buffer_manager;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `buffer_mgr`

```
    {
        BufferManager buffer_mgr(buffer_size, data_dir_, temp_dir_, nullptr);
        std::vector<BufferObj *> buffer_objs;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `buffer_mgr_`

```
    Test1Obj(size_t avg_file_size, BufferManager *buffer_mgr, std::shared_ptr<std::string> data_dir, std::shared_ptr<std::string> temp_dir)
        : ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `buffer_obj`

```
import :buffer_manager;
import :buffer_obj;
import :data_file_worker;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `buffer_obj_`

```
        file_id_ = std::exchange(other.file_id_, -1);
        buffer_obj_ = std::exchange(other.buffer_obj_, nullptr);
        file_size_ = other.file...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `buffer_objs`

```
        BufferManager buffer_mgr(buffer_size, data_dir_, temp_dir_, nullptr);
        std::vector<BufferObj *> buffer_objs;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `buffer_size`

```
    const size_t file_size = 100;
    const size_t buffer_size = k * file_size;
    const size_t file_num = 100;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `buffered_status_`

```
                                     info.object_path_,
                                     BufferStatusToString(info.buffered_status_),
            ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `buffered_type_`

```
                                     BufferStatusToString(info.buffered_status_),
                                     BufferTypeToString(info.buffere...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Check`

```

    auto CheckFileNum = [&](size_t data_num, size_t temp_num) {
        auto datas = ListAllData();
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `CheckFileNum`

```

    auto CheckFileNum = [&](size_t data_num, size_t temp_num) {
        auto datas = ListAllData();
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Config`

```
    void SetUp() override {
        Config config;
        config.Init(nullptr, nullptr);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `catch`

```
                        return true;
                    } catch (const UnrecoverableException &e) {
                        return false;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `char`

```
                auto buffer_handle = buffer_obj->Load();
                auto *data = reinterpret_cast<char *>(buffer_handle.GetDataMut());
          ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `class`

```

class BufferManagerTest : public BaseTest {
private:
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `clean`

```

TEST_F(BufferManagerTest, cleanup_test) {
    const size_t k = 2;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `cleaning`

```
    const size_t max_file_size = avg_file_size + avg_file_size / 2;
    // *2 because BufferManager::RequestSpace may scan buffer obj that is loading/...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `cleanup_test`

```

TEST_F(BufferManagerTest, cleanup_test) {
    const size_t k = 2;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `compilation_config`

```

import compilation_config;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `config`

```
import :logger;
import :config;
import :infinity_exception;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `const`

```
private:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllFile(const std::string &path) {
        std::vector<std::shared_ptr...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `continue`

```
                    }
                    continue;
                }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `cur_mem`

```

        size_t cur_mem = buffer_mgr.memory_usage();
        EXPECT_EQ(cur_mem, 3 * data_size);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## D

### `DEFAULT_PERSISTENCE_OBJECT_SIZE_LIMIT`

```
                                                                     *data_dir_,
                                                                     ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `DataFileWorker`

```
            auto file_name = std::make_shared<std::string>(fmt::format("file_{}", i));
            auto file_worker = std::make_unique<DataFileWorker>...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `data`

```
import :buffer_obj;
import :data_file_worker;
import :var_file_worker;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `data_dir`

```
protected:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllData() { return ListAllFile(*data_dir_); }

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `data_dir_`

```
protected:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllData() { return ListAllFile(*data_dir_); }

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `data_file_worker`

```
import :buffer_obj;
import :data_file_worker;
import :var_file_worker;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `data_num`

```

    auto CheckFileNum = [&](size_t data_num, size_t temp_num) {
        auto datas = ListAllData();
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `data_size`

```

    size_t data_size = 25;
    auto data = std::make_unique<char[]>(data_size);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `datas`

```
    auto CheckFileNum = [&](size_t data_num, size_t temp_num) {
        auto datas = ListAllData();
        auto temps = ListAllTemp();
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `default`

```
import :persistence_manager;
import :default_values;
import :kv_store;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `default_values`

```
import :persistence_manager;
import :default_values;
import :kv_store;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `directory_entry`

```
private:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllFile(const std::string &path) {
        std::vector<std::shared_ptr...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        auto temps = ListAllTemp();
        EXPECT_EQ(datas.size(), data_num);
        EXPECT_EQ(temps.size(), temp_num);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        buffer3->Append(data.get(), data_size, &free_success);
        EXPECT_FALSE(free_success);

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `EXPECT_GE`

```
            }
            EXPECT_GE(write_n, 0ull);
            EXPECT_LE(write_n, k);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `EXPECT_GT`

```
    const size_t file_num1 = file_num / 2;
    EXPECT_GT(file_num, k + file_num1);

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `EXPECT_LE`

```
            EXPECT_GE(write_n, 0ull);
            EXPECT_LE(write_n, k);

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        buffer3->Append(data.get(), data_size, &free_success);
        EXPECT_TRUE(free_success);

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `else`

```
                    f(entry->path());
                } else {
                    res.push_back(entry);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `emplace_back`

```
        for (size_t i = 0; i < file_n; ++i) {
            file_infos.emplace_back(i);
        }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `entries`

```
        std::function<void(const std::string &)> f = [&](const std::string &path) {
            auto [entries, status] = VirtualStore::ListDirectory(p...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `entry`

```
private:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllFile(const std::string &path) {
        std::vector<std::shared_ptr...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `exchange`

```
    FileInfo(FileInfo &&other) {
        file_id_ = std::exchange(other.file_id_, -1);
        buffer_obj_ = std::exchange(other.buffer_obj_, nullptr)...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## F

### `FileInfo`

```

struct FileInfo {
    FileInfo(int file_id) : file_id_(file_id) {}
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Finished`

```

        //        LOG_INFO(fmt::format("Finished parallel test1 {}", i));
        ResetDir();
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `false`

```
                    } catch (const UnrecoverableException &e) {
                        return false;
                    }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `fetch_add`

```
                    }
                    finished_n.fetch_add(1);
                }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `file_`

```
import :buffer_obj;
import :data_file_worker;
import :var_file_worker;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `file_id`

```
struct FileInfo {
    FileInfo(int file_id) : file_id_(file_id) {}

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `file_id_`

```
struct FileInfo {
    FileInfo(int file_id) : file_id_(file_id) {}

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `file_info`

```

    virtual void Init(bool alloc_new, FileInfo &file_info) = 0;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `file_infos`

```

    void TestRoutine(std::vector<FileInfo> &file_infos, size_t test_i, size_t thread_i, TestObj *test_obj, std::atomic<size_t> &finished_n) {
       ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `file_n`

```
    const size_t buffer_size = k * file_size;
    const size_t file_num = 100;
    const size_t file_num1 = file_num / 2;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `file_name`

```
        for (size_t i = 0; i < file_num; ++i) {
            auto file_name = std::make_shared<std::string>(fmt::format("file_{}", i));
            aut...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `file_num`

```
    const size_t buffer_size = k * file_size;
    const size_t file_num = 100;
    const size_t file_num1 = file_num / 2;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `file_num1`

```
    const size_t file_num = 100;
    const size_t file_num1 = file_num / 2;
    EXPECT_GT(file_num, k + file_num1);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `file_size`

```
    const size_t k = 2;
    const size_t file_size = 100;
    const size_t buffer_size = k * file_size;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `file_size_`

```
        buffer_obj_ = std::exchange(other.buffer_obj_, nullptr);
        file_size_ = other.file_size_;
        visit_cnt_ = other.visit_cnt_;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `file_worker`

```
import :buffer_obj;
import :data_file_worker;
import :var_file_worker;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `filesystem`

```
private:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllFile(const std::string &path) {
        std::vector<std::shared_ptr...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `finished`

```

    void TestRoutine(std::vector<FileInfo> &file_infos, size_t test_i, size_t thread_i, TestObj *test_obj, std::atomic<size_t> &finished_n) {
       ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `finished_n`

```

    void TestRoutine(std::vector<FileInfo> &file_infos, size_t test_i, size_t thread_i, TestObj *test_obj, std::atomic<size_t> &finished_n) {
       ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `fmt`

```
        for (size_t i = 0; i < file_num; ++i) {
            auto file_name = std::make_shared<std::string>(fmt::format("file_{}", i));
            aut...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `format`

```
        for (size_t i = 0; i < file_num; ++i) {
            auto file_name = std::make_shared<std::string>(fmt::format("file_{}", i));
            aut...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `free_success`

```
        auto *buffer3 = reinterpret_cast<VarBuffer *>(handle3.GetDataMut());
        bool free_success = true;
        buffer3->Append(data.get(), dat...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `function`

```
        std::vector<std::shared_ptr<std::filesystem::directory_entry>> res;
        std::function<void(const std::string &)> f = [&](const std::string...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `future`

```

            std::vector<std::future<bool>> futures;
            for (size_t thread_i = 0; thread_i < thread_n; ++thread_i) {
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `futures`

```

            std::vector<std::future<bool>> futures;
            for (size_t thread_i = 0; thread_i < thread_n; ++thread_i) {
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## G

### `Get`

```
                auto buffer_handle = buffer_obj->Load();
                auto *data = reinterpret_cast<char *>(buffer_handle.GetDataMut());
          ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `GetBufferObject`

```
                std::make_unique<DataFileWorker>(data_dir_, temp_dir_, std::make_shared<std::string>(""), file_name, file_info.file_size_, nullptr);
 ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `GetBufferObjectsInfo`

```
        if (buffer_mgr->memory_usage() != 0) {
            auto infos = buffer_mgr->GetBufferObjectsInfo();
            for (const auto &info : infos)...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `GetBufferSize`

```

        ASSERT_EQ(file_info.buffer_obj_->GetBufferSize(), file_info.file_size_);
        LOG_DEBUG(fmt::format("Write file {} size {}", file_info.fil...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `GetData`

```
                auto buffer_handle = buffer_obj->Load();
                auto *data = reinterpret_cast<char *>(buffer_handle.GetDataMut());
          ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `GetDataMut`

```
                auto buffer_handle = buffer_obj->Load();
                auto *data = reinterpret_cast<char *>(buffer_handle.GetDataMut());
          ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `get`

```
                                                                     DEFAULT_PERSISTENCE_OBJECT_SIZE_LIMIT);
    BufferManager buffer_mgr(buffer_size,...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## H

### `handle1`

```
    {
        auto handle1 = buffer_objs[0]->Load();
        auto *buffer1 = reinterpret_cast<VarBuffer *>(handle1.GetDataMut());
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `handle2`

```

        auto handle2 = buffer_objs[1]->Load();
        auto *buffer2 = reinterpret_cast<VarBuffer *>(handle2.GetDataMut());
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `handle3`

```

        auto handle3 = buffer_objs[2]->Load();
        auto *buffer3 = reinterpret_cast<VarBuffer *>(handle3.GetDataMut());
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `InfinityContext`

```

    auto persistence_manager_ = std::make_shared<PersistenceManager>(infinity::InfinityContext::instance().storage(),
                               ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Init`

```
        Config config;
        config.Init(nullptr, nullptr);
        // config.SetLogToStdout(true);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Initialize`

```

        Logger::Initialize(&config);

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.buffer_manager;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `infinity_context`

```
import :buffer_handle;
import :infinity_context;
import :virtual_store;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.buffer_manager;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `infinity_exception`

```
import :config;
import :infinity_exception;
import :persistence_manager;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `info`

```

    virtual void Init(bool alloc_new, FileInfo &file_info) = 0;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `infos`

```

    void TestRoutine(std::vector<FileInfo> &file_infos, size_t test_i, size_t thread_i, TestObj *test_obj, std::atomic<size_t> &finished_n) {
       ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `instance`

```

    auto persistence_manager_ = std::make_shared<PersistenceManager>(infinity::InfinityContext::instance().storage(),
                               ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `int`

```
                auto buffer_handle = buffer_obj->Load();
                auto *data = reinterpret_cast<char *>(buffer_handle.GetDataMut());
          ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `is_directory`

```
            for (auto &entry : entries) {
                if (entry->is_directory()) {
                    f(entry->path());
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## J

### `join`

```
            for (auto &thread : threads) {
                thread.join();
            }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `kv_store`

```
import :default_values;
import :kv_store;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `LOG_DEBUG`

```
        ASSERT_EQ(file_info.buffer_obj_->GetBufferSize(), file_info.file_size_);
        LOG_DEBUG(fmt::format("Write file {} size {}", file_info.file...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `LOG_INFO`

```
        }
        //        LOG_INFO(fmt::format("Test {} thread {} finished", test_i, thread_i));
    }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `ListAllData`

```
protected:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllData() { return ListAllFile(*data_dir_); }

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `ListAllFile`

```
private:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllFile(const std::string &path) {
        std::vector<std::shared_ptr...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `ListAllTemp`

```

    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllTemp() { return ListAllFile(*temp_dir_); }

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `ListDirectory`

```
        std::function<void(const std::string &)> f = [&](const std::string &path) {
            auto [entries, status] = VirtualStore::ListDirectory(p...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Load`

```
            {
                auto buffer_handle = buffer_obj->Load();
                auto *data = reinterpret_cast<char *>(buffer_handle.GetDataMut(...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Logger`

```

        Logger::Initialize(&config);

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `launch`

```
            for (size_t thread_i = 0; thread_i < thread_n; ++thread_i) {
                auto f = std::async(std::launch::async, [&, thread_i]() {
   ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `lck`

```
            if (op < 2) { // write
                std::unique_lock lck(file_info.mtx_);
                size_t &visit_cnt = file_info.visit_cnt_;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `load`

```
    const size_t max_file_size = avg_file_size + avg_file_size / 2;
    // *2 because BufferManager::RequestSpace may scan buffer obj that is loading/...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `loading`

```
    const size_t max_file_size = avg_file_size + avg_file_size / 2;
    // *2 because BufferManager::RequestSpace may scan buffer obj that is loading/...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `logger`

```
import :virtual_store;
import :logger;
import :config;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `loop_n`

```
    const size_t buffer_size = max_file_size * thread_n * 2;
    const size_t loop_n = 10;
    const size_t test_n_ = 2;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## M

### `MakeDirectory`

```
        VirtualStore::RemoveDirectory(*persistence_dir_);
        VirtualStore::MakeDirectory(*data_dir_);
        VirtualStore::MakeDirectory(*temp_d...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `make_shared`

```

        data_dir_ = std::make_shared<std::string>(std::string(tmp_data_path()) + "/buffer/data");
        temp_dir_ = std::make_shared<std::string>(s...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `make_unique`

```
            auto file_name = std::make_shared<std::string>(fmt::format("file_{}", i));
            auto file_worker = std::make_unique<DataFileWorker>...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `max_file_size`

```
    const size_t avg_file_size = 100;
    const size_t max_file_size = avg_file_size + avg_file_size / 2;
    // *2 because BufferManager::RequestSpac...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `memory_usage`

```

        size_t cur_mem = buffer_mgr.memory_usage();
        EXPECT_EQ(cur_mem, 3 * data_size);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `move`

```
    void ResetDir() {
        VirtualStore::RemoveDirectory(*data_dir_);
        VirtualStore::RemoveDirectory(*temp_dir_);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `mtx_`

```
    size_t visit_cnt_ = 0;
    std::shared_mutex mtx_{};
};
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `nullptr`

```
        Config config;
        config.Init(nullptr, nullptr);
        // config.SetLogToStdout(true);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## O

### `obj`

```
import :buffer_manager;
import :buffer_obj;
import :data_file_worker;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `object_path_`

```
                LOG_INFO(fmt::format("BufferObjectInfo: path: {}, status: {}, type: {}, size: {}",
                                     info.object_pa...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `object_size_`

```
                                     BufferTypeToString(info.buffered_type_),
                                     info.object_size_));
            }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `other`

```

    FileInfo(FileInfo &&other) {
        file_id_ = std::exchange(other.file_id_, -1);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `override`

```

    void SetUp() override {
        Config config;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## P

### `PersistenceManager`

```

    auto persistence_manager_ = std::make_shared<PersistenceManager>(infinity::InfinityContext::instance().storage(),
                               ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `PickForCleanup`

```
        for (auto *buffer_obj : buffer_objs) {
            buffer_obj->PickForCleanup();
        }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `parallel`

```

TEST_F(BufferManagerParallelTest, parallel_test1) {
    for (int i = 0; i < 1; ++i) {
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `parallel_test1`

```

TEST_F(BufferManagerParallelTest, parallel_test1) {
    for (int i = 0; i < 1; ++i) {
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `parallel_test2`

```

TEST_F(BufferManagerParallelTest, parallel_test2) {
    for (int i = 0; i < 1; ++i) {
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `path`

```
private:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllFile(const std::string &path) {
        std::vector<std::shared_ptr...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `persistence`

```
import :infinity_exception;
import :persistence_manager;
import :default_values;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `persistence_dir_`

```
    std::shared_ptr<std::string> temp_dir_;
    std::shared_ptr<std::string> persistence_dir_;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `persistence_manager`

```
import :infinity_exception;
import :persistence_manager;
import :default_values;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `persistence_manager_`

```

    auto persistence_manager_ = std::make_shared<PersistenceManager>(infinity::InfinityContext::instance().storage(),
                               ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `private`

```
class BufferManagerTest : public BaseTest {
private:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllFile(const std::string ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `protected`

```

protected:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllData() { return ListAllFile(*data_dir_); }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `public`

```

class BufferManagerTest : public BaseTest {
private:
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `push_back`

```
                } else {
                    res.push_back(entry);
                }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## R

### `RemoveClean`

```

            buffer_mgr.RemoveClean(nullptr);
            CheckFileNum(file_num, file_num - k - file_num1);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `RemoveDirectory`

```
    void ResetDir() {
        VirtualStore::RemoveDirectory(*data_dir_);
        VirtualStore::RemoveDirectory(*temp_dir_);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `RequestSpace`

```
    const size_t max_file_size = avg_file_size + avg_file_size / 2;
    // *2 because BufferManager::RequestSpace may scan buffer obj that is loading/...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `ResetDir`

```
        persistence_dir_ = std::make_shared<std::string>(std::string(tmp_data_path()) + "/buffer/persistence");
        ResetDir();
    }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `rand`

```
        while (finished_n.load() < file_n) {
            int op = rand() % 5;
            if (op > 2) {
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `read`

```

    const size_t thread_n = 2;
    const size_t file_n = 100;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `reinterpret_cast`

```
                auto buffer_handle = buffer_obj->Load();
                auto *data = reinterpret_cast<char *>(buffer_handle.GetDataMut());
          ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `res1`

```
        const auto *buffer1 = reinterpret_cast<const VarBuffer *>(handle1.GetData());
        const char *res1 = buffer1->Get(0, data_size);
        E...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `res2`

```

        const char *res2 = buffer1->Get(data_size, data_size);
        EXPECT_EQ(std::string_view(res2, data_size), std::string_view(data.get(), data...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `return`

```
        f(path);
        return res;
    }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## S

### `Save`

```
            for (auto *buffer_obj : buffer_objs) {
                if (buffer_obj->Save()) {
                    ++write_n;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `SetDataSize`

```
                }
                buffer_obj->SetDataSize(file_size);
            }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `SetLogToStdout`

```
        config.Init(nullptr, nullptr);
        // config.SetLogToStdout(true);

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `SetUp`

```

    void SetUp() override {
        Config config;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Shutdown`

```

        Logger::Shutdown();
    }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Start`

```
        }
        //        LOG_INFO(fmt::format("Start parallel test1 {}", i));
        for (size_t test_i = 0; test_i < test_n_; test_i++) {
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `scan`

```
    const size_t max_file_size = avg_file_size + avg_file_size / 2;
    // *2 because BufferManager::RequestSpace may scan buffer obj that is loading/...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `shared_lock`

```
            } else {
                std::shared_lock lck(file_info.mtx_);
                size_t visit_cnt = file_info.visit_cnt_;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `shared_mutex`

```
    size_t visit_cnt_ = 0;
    std::shared_mutex mtx_{};
};
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `shared_ptr`

```
private:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllFile(const std::string &path) {
        std::vector<std::shared_ptr...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `size`

```
TEST_F(BufferManagerTest, cleanup_test) {
    const size_t k = 2;
    const size_t file_size = 100;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `size_t`

```
TEST_F(BufferManagerTest, cleanup_test) {
    const size_t k = 2;
    const size_t file_size = 100;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `status`

```
        std::function<void(const std::string &)> f = [&](const std::string &path) {
            auto [entries, status] = VirtualStore::ListDirectory(p...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `std`

```
private:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllFile(const std::string &path) {
        std::vector<std::shared_ptr...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `storage`

```

    auto persistence_manager_ = std::make_shared<PersistenceManager>(infinity::InfinityContext::instance().storage(),
                               ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `string`

```
private:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllFile(const std::string &path) {
        std::vector<std::shared_ptr...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `string_view`

```
        const char *res1 = buffer1->Get(0, data_size);
        EXPECT_EQ(std::string_view(res1, data_size), std::string_view(data.get(), data_size));

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `struct`

```

struct FileInfo {
    FileInfo(int file_id) : file_id_(file_id) {}
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `success`

```
        auto *buffer3 = reinterpret_cast<VarBuffer *>(handle3.GetDataMut());
        bool free_success = true;
        buffer3->Append(data.get(), dat...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(BufferManagerTest, cleanup_test) {
    const size_t k = 2;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {
        VirtualStore::RemoveDirectory(*data_dir_);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Test`

```

class BufferManagerTest : public BaseTest {
private:
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Test1Obj`

```

class Test1Obj : public TestObj {
public:
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Test2Obj`

```

class Test2Obj : public TestObj {
public:
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `TestObj`

```

class TestObj {
public:
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `TestRoutine`

```

    void TestRoutine(std::vector<FileInfo> &file_infos, size_t test_i, size_t thread_i, TestObj *test_obj, std::atomic<size_t> &finished_n) {
       ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `temp`

```

    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllTemp() { return ListAllFile(*temp_dir_); }

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `temp_dir`

```

    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllTemp() { return ListAllFile(*temp_dir_); }

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `temp_dir_`

```

    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllTemp() { return ListAllFile(*temp_dir_); }

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `temp_num`

```

    auto CheckFileNum = [&](size_t data_num, size_t temp_num) {
        auto datas = ListAllData();
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `temps`

```
        auto datas = ListAllData();
        auto temps = ListAllTemp();
        EXPECT_EQ(datas.size(), data_num);
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `test1`

```

TEST_F(BufferManagerParallelTest, parallel_test1) {
    for (int i = 0; i < 1; ++i) {
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `test1_obj`

```
        auto buffer_mgr = std::make_unique<BufferManager>(buffer_size, data_dir_, temp_dir_, persistence_manager_.get());
        auto test1_obj = std...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `test2`

```

TEST_F(BufferManagerParallelTest, parallel_test2) {
    for (int i = 0; i < 1; ++i) {
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `test2_obj`

```
        auto buffer_mgr = std::make_unique<BufferManager>(buffer_size, data_dir_, temp_dir_, nullptr);
        auto test2_obj = std::make_unique<Test2...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `test_i`

```

    void TestRoutine(std::vector<FileInfo> &file_infos, size_t test_i, size_t thread_i, TestObj *test_obj, std::atomic<size_t> &finished_n) {
       ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `test_n_`

```
    const size_t loop_n = 10;
    const size_t test_n_ = 2;
    const size_t var_file_step = max_file_size / loop_n / test_n_;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `test_obj`

```

    void TestRoutine(std::vector<FileInfo> &file_infos, size_t test_i, size_t thread_i, TestObj *test_obj, std::atomic<size_t> &finished_n) {
       ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `that`

```
    const size_t max_file_size = avg_file_size + avg_file_size / 2;
    // *2 because BufferManager::RequestSpace may scan buffer obj that is loading/...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `third_party`

```
import :var_buffer;
import third_party;
import :buffer_handle;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `thread`

```

    const size_t thread_n = 2;
    const size_t file_n = 100;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `thread_i`

```

    void TestRoutine(std::vector<FileInfo> &file_infos, size_t test_i, size_t thread_i, TestObj *test_obj, std::atomic<size_t> &finished_n) {
       ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `thread_n`

```

    const size_t thread_n = 2;
    const size_t file_n = 100;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `threads`

```

            std::vector<std::thread> threads;
            for (size_t thread_i = 0; thread_i < thread_n; ++thread_i) {
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `tmp_data_path`

```

        data_dir_ = std::make_shared<std::string>(std::string(tmp_data_path()) + "/buffer/data");
        temp_dir_ = std::make_shared<std::string>(s...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `true`

```
        config.Init(nullptr, nullptr);
        // config.SetLogToStdout(true);

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `try`

```
private:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllFile(const std::string &path) {
        std::vector<std::shared_ptr...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `type`

```
            for (const auto &info : infos) {
                LOG_INFO(fmt::format("BufferObjectInfo: path: {}, status: {}, type: {}, size: {}",
      ...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `UnrecoverableException`

```
                        return true;
                    } catch (const UnrecoverableException &e) {
                        return false;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `unique_lock`

```
            if (op < 2) { // write
                std::unique_lock lck(file_info.mtx_);
                size_t &visit_cnt = file_info.visit_cnt_;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## V

### `VarBuffer`

```
        auto handle1 = buffer_objs[0]->Load();
        auto *buffer1 = reinterpret_cast<VarBuffer *>(handle1.GetDataMut());
        buffer1->Append(da...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `VarFileWorker`

```
        auto file_worker =
            std::make_unique<VarFileWorker>(data_dir_, temp_dir_, std::make_shared<std::string>(), file_name, 0, buffer_mgr...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `VirtualStore`

```
        std::function<void(const std::string &)> f = [&](const std::string &path) {
            auto [entries, status] = VirtualStore::ListDirectory(p...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `var_buffer`

```
import :var_file_worker;
import :var_buffer;
import third_party;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `var_file_step`

```
    const size_t test_n_ = 2;
    const size_t var_file_step = max_file_size / loop_n / test_n_;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `var_file_worker`

```
import :data_file_worker;
import :var_file_worker;
import :var_buffer;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `varfile_test`

```

TEST_F(BufferManagerTest, varfile_test) {
    size_t buffer_size = 100;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `vector`

```
private:
    std::vector<std::shared_ptr<std::filesystem::directory_entry>> ListAllFile(const std::string &path) {
        std::vector<std::shared_ptr...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `virtual`

```
import :infinity_context;
import :virtual_store;
import :logger;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `virtual_store`

```
import :infinity_context;
import :virtual_store;
import :logger;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `visit_cnt`

```
        file_size_ = other.file_size_;
        visit_cnt_ = other.visit_cnt_;
    }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `visit_cnt_`

```
        file_size_ = other.file_size_;
        visit_cnt_ = other.visit_cnt_;
    }
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `void`

```
        std::vector<std::shared_ptr<std::filesystem::directory_entry>> res;
        std::function<void(const std::string &)> f = [&](const std::string...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `Write`

```

    virtual void Write(FileInfo &file_info) = 0;

```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `while`

```
        bool clean = test_i == test_n_ - 1;
        while (finished_n.load() < file_n) {
            int op = rand() % 5;
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `write`

```
        {
            size_t write_n = 0;
            for (auto *buffer_obj : buffer_objs) {
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `write_n`

```
        {
            size_t write_n = 0;
            for (auto *buffer_obj : buffer_objs) {
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
