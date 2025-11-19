# Keywords Index: stream_reader_ut.cpp

**Source:** `src/unit_test/storage/io/stream_reader_ut.cpp`
**Total Keywords:** 55

---


## A

### `abc`

```
TEST_F(StreamReaderTest, TestBasicStreamIO) {
    std::string path = std::string(GetFullTmpDir()) + "/test_streamio.abc";
    FileWriter file_writer(p...
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## B

### `BaseTest`

```

class StreamReaderTest : public BaseTest {};

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## C

### `c_str`

```
    for (i64 i = 0; i < 5; i++) {
        file_writer.Write(lines[i].c_str(), lines[i].size());
        file_writer.Write("\n", 1);
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `class`

```

class StreamReaderTest : public BaseTest {};

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## D

### `ddddd`

```
    lines[3] = "xuxuxuxuxxu";
    lines[4] = "ddddd";

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    }
    EXPECT_EQ(i, 5);
}
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
    while (stream->ReadLine(line)) {
        EXPECT_STREQ(line.c_str(), lines[i].c_str());
        i++;
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## F

### `FileWriter`

```
    std::string path = std::string(GetFullTmpDir()) + "/test_streamio.abc";
    FileWriter file_writer(path, 128);

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :infinity_context;
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `file_writer`

```
import :logger;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `for`

```

    for (i64 i = 0; i < 5; i++) {
        file_writer.Write(lines[i].c_str(), lines[i].size());
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## G

### `GetFullTmpDir`

```
TEST_F(StreamReaderTest, TestBasicStreamIO) {
    std::string path = std::string(GetFullTmpDir()) + "/test_streamio.abc";
    FileWriter file_writer(p...
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## H

### `hahahahha`

```
    std::string lines[5];
    lines[0] = "hahahahha";
    lines[1] = "xixixixiix";
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `huhuhuhu`

```
    lines[1] = "xixixixiix";
    lines[2] = "huhuhuhu";
    lines[3] = "xuxuxuxuxxu";
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## I

### `i32`

```
    std::unique_ptr<StreamReader> stream = VirtualStore::OpenStreamReader(path);
    i32 i = 0;
    std::string line;
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `i64`

```

    for (i64 i = 0; i < 5; i++) {
        file_writer.Write(lines[i].c_str(), lines[i].size());
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.stream_reader;

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `infinity_context`

```
import :file_reader;
import :infinity_context;
import :stream_reader;
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.stream_reader;

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## L

### `line`

```

    std::string lines[5];
    lines[0] = "hahahahha";
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `lines`

```

    std::string lines[5];
    lines[0] = "hahahahha";
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :file_writer;
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## M

### `module`

```
module;

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## O

### `OpenStreamReader`

```

    std::unique_ptr<StreamReader> stream = VirtualStore::OpenStreamReader(path);
    i32 i = 0;
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## P

### `path`

```
TEST_F(StreamReaderTest, TestBasicStreamIO) {
    std::string path = std::string(GetFullTmpDir()) + "/test_streamio.abc";
    FileWriter file_writer(p...
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `public`

```

class StreamReaderTest : public BaseTest {};

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## R

### `ReadLine`

```
    std::string line;
    while (stream->ReadLine(line)) {
        EXPECT_STREQ(line.c_str(), lines[i].c_str());
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## S

### `StreamReader`

```

class StreamReaderTest : public BaseTest {};

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `StreamReaderTest`

```

class StreamReaderTest : public BaseTest {};

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `Sync`

```
    }
    file_writer.Sync();

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `size`

```
    for (i64 i = 0; i < 5; i++) {
        file_writer.Write(lines[i].c_str(), lines[i].size());
        file_writer.Write("\n", 1);
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `std`

```
TEST_F(StreamReaderTest, TestBasicStreamIO) {
    std::string path = std::string(GetFullTmpDir()) + "/test_streamio.abc";
    FileWriter file_writer(p...
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `stream`

```

module infinity_core:ut.stream_reader;

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `stream_reader`

```

module infinity_core:ut.stream_reader;

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `string`

```
TEST_F(StreamReaderTest, TestBasicStreamIO) {
    std::string path = std::string(GetFullTmpDir()) + "/test_streamio.abc";
    FileWriter file_writer(p...
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(StreamReaderTest, TestBasicStreamIO) {
    std::string path = std::string(GetFullTmpDir()) + "/test_streamio.abc";
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `TestBasicStreamIO`

```

TEST_F(StreamReaderTest, TestBasicStreamIO) {
    std::string path = std::string(GetFullTmpDir()) + "/test_streamio.abc";
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `test_streamio`

```
TEST_F(StreamReaderTest, TestBasicStreamIO) {
    std::string path = std::string(GetFullTmpDir()) + "/test_streamio.abc";
    FileWriter file_writer(p...
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## U

### `unique_ptr`

```

    std::unique_ptr<StreamReader> stream = VirtualStore::OpenStreamReader(path);
    i32 i = 0;
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## V

### `VirtualStore`

```

    std::unique_ptr<StreamReader> stream = VirtualStore::OpenStreamReader(path);
    i32 i = 0;
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `virtual_store`

```
import :stream_reader;
import :virtual_store;

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## W

### `Write`

```
    std::string path = std::string(GetFullTmpDir()) + "/test_streamio.abc";
    FileWriter file_writer(path, 128);

```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `while`

```
    std::string line;
    while (stream->ReadLine(line)) {
        EXPECT_STREQ(line.c_str(), lines[i].c_str());
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


## X

### `xixixixiix`

```
    lines[0] = "hahahahha";
    lines[1] = "xixixixiix";
    lines[2] = "huhuhuhu";
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)

### `xuxuxuxuxxu`

```
    lines[2] = "huhuhuhu";
    lines[3] = "xuxuxuxuxxu";
    lines[4] = "ddddd";
```

[↑ Back to docs](stream_reader_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
