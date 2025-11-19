# Keywords Index: writer.cppm

**Source:** `src/storage/invertedindex/fst/writer.cppm`
**Total Keywords:** 152

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](writer_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](writer_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](writer_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](writer_cppm_docs.md)

### `all`

```
    ///
    /// The count returned is the sum of all counts resulting from a call
    /// to `write`.
```

[↑ Back to docs](writer_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](writer_cppm_docs.md)

### `any`

```

/// Wraps any writer and counts the number of bytes written.
class CountingWriter : public Writer {
```

[↑ Back to docs](writer_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](writer_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](writer_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](writer_cppm_docs.md)

### `buf`

```
    virtual ~Writer() = default;
    virtual void Write(const u8 *buf, size_t size) = 0;
    virtual void Flush() = 0;
```

[↑ Back to docs](writer_cppm_docs.md)

### `buffer`

```
public:
    std::vector<u8> &buffer_;

```

[↑ Back to docs](writer_cppm_docs.md)

### `buffer_`

```
public:
    std::vector<u8> &buffer_;

```

[↑ Back to docs](writer_cppm_docs.md)

### `bytes`

```

/// Wraps any writer and counts the number of bytes written.
class CountingWriter : public Writer {
```

[↑ Back to docs](writer_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](writer_cppm_docs.md)

### `CRC32`

```
    u64 count_ = 0;
    CRC32IEEE summer_ = {};

```

[↑ Back to docs](writer_cppm_docs.md)

### `CRC32IEEE`

```
    u64 count_ = 0;
    CRC32IEEE summer_ = {};

```

[↑ Back to docs](writer_cppm_docs.md)

### `Castagnoli`

```
    /// Returns the "masked" CRC32 checksum of the data so far using the
    /// Castagnoli polynomial. This "masked" checksum is the same one used
  ...
```

[↑ Back to docs](writer_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](writer_cppm_docs.md)

### `Count`

```
/// Wraps any writer and counts the number of bytes written.
class CountingWriter : public Writer {
private:
```

[↑ Back to docs](writer_cppm_docs.md)

### `CountingWriter`

```
/// Wraps any writer and counts the number of bytes written.
class CountingWriter : public Writer {
private:
```

[↑ Back to docs](writer_cppm_docs.md)

### `call`

```
    ///
    /// The count returned is the sum of all counts resulting from a call
    /// to `write`.
```

[↑ Back to docs](writer_cppm_docs.md)

### `char`

```

    void Write(const u8 *buf, size_t size) override { ostream_.write((const char *)buf, size); }

```

[↑ Back to docs](writer_cppm_docs.md)

### `checksum`

```

    /// Returns the "masked" CRC32 checksum of the data so far using the
    /// Castagnoli polynomial. This "masked" checksum is the same one used
```

[↑ Back to docs](writer_cppm_docs.md)

### `class`

```

class Writer {
public:
```

[↑ Back to docs](writer_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](writer_cppm_docs.md)

### `const`

```
    virtual ~Writer() = default;
    virtual void Write(const u8 *buf, size_t size) = 0;
    virtual void Flush() = 0;
```

[↑ Back to docs](writer_cppm_docs.md)

### `contains`

```
    /// by the Snappy frame format. Masking is supposed to make the checksum
    /// robust with respect to data that contains the checksum itself.
  ...
```

[↑ Back to docs](writer_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](writer_cppm_docs.md)

### `count`

```

/// Wraps any writer and counts the number of bytes written.
class CountingWriter : public Writer {
```

[↑ Back to docs](writer_cppm_docs.md)

### `count_`

```
    Writer &wtr_;
    u64 count_ = 0;
    CRC32IEEE summer_ = {};
```

[↑ Back to docs](writer_cppm_docs.md)

### `counts`

```

/// Wraps any writer and counts the number of bytes written.
class CountingWriter : public Writer {
```

[↑ Back to docs](writer_cppm_docs.md)

### `crc`

```

import :crc;

```

[↑ Back to docs](writer_cppm_docs.md)


## D

### `data`

```

    void Write(const u8 *data_ptr, size_t data_size) override { buffer_.insert(buffer_.end(), data_ptr, data_ptr + data_size); }

```

[↑ Back to docs](writer_cppm_docs.md)

### `data_ptr`

```

    void Write(const u8 *data_ptr, size_t data_size) override { buffer_.insert(buffer_.end(), data_ptr, data_ptr + data_size); }

```

[↑ Back to docs](writer_cppm_docs.md)

### `data_size`

```

    void Write(const u8 *data_ptr, size_t data_size) override { buffer_.insert(buffer_.end(), data_ptr, data_ptr + data_size); }

```

[↑ Back to docs](writer_cppm_docs.md)

### `default`

```
public:
    virtual ~Writer() = default;
    virtual void Write(const u8 *buf, size_t size) = 0;
```

[↑ Back to docs](writer_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](writer_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](writer_cppm_docs.md)

### `end`

```

    void Write(const u8 *data_ptr, size_t data_size) override { buffer_.insert(buffer_.end(), data_ptr, data_ptr + data_size); }

```

[↑ Back to docs](writer_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](writer_cppm_docs.md)

### `explicit`

```
public:
    explicit OstreamWriter(std::ostream &os) : ostream_(os) {}

```

[↑ Back to docs](writer_cppm_docs.md)

### `export`

```

export module infinity_core:fst.writer;

```

[↑ Back to docs](writer_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](writer_cppm_docs.md)


## F

### `Flush`

```
    virtual void Write(const u8 *buf, size_t size) = 0;
    virtual void Flush() = 0;
};
```

[↑ Back to docs](writer_cppm_docs.md)

### `FstBufferWriter`

```

class FstBufferWriter : public Writer {
public:
```

[↑ Back to docs](writer_cppm_docs.md)

### `far`

```

    /// Returns the "masked" CRC32 checksum of the data so far using the
    /// Castagnoli polynomial. This "masked" checksum is the same one used
```

[↑ Back to docs](writer_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](writer_cppm_docs.md)

### `finalize`

```
    u32 MaskedChecksum() {
        u32 sum = summer_.finalize();
        return ((sum >> 15) | (sum << 17)) + 0xa282ead8ul;
```

[↑ Back to docs](writer_cppm_docs.md)

### `flush`

```

    void Flush() override { ostream_.flush(); }
};
```

[↑ Back to docs](writer_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](writer_cppm_docs.md)

### `format`

```
    /// Castagnoli polynomial. This "masked" checksum is the same one used
    /// by the Snappy frame format. Masking is supposed to make the checksu...
```

[↑ Back to docs](writer_cppm_docs.md)

### `frame`

```
    /// Castagnoli polynomial. This "masked" checksum is the same one used
    /// by the Snappy frame format. Masking is supposed to make the checksu...
```

[↑ Back to docs](writer_cppm_docs.md)

### `from`

```
    ///
    /// The count returned is the sum of all counts resulting from a call
    /// to `write`.
```

[↑ Back to docs](writer_cppm_docs.md)

### `fst`

```

export module infinity_core:fst.writer;

```

[↑ Back to docs](writer_cppm_docs.md)


## G

### `GetRef`

```
    /// Gets a reference to the underlying writer.
    Writer &GetRef() { return wtr_; }
};
```

[↑ Back to docs](writer_cppm_docs.md)

### `Gets`

```

    /// Gets a reference to the underlying writer.
    Writer &GetRef() { return wtr_; }
```

[↑ Back to docs](writer_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](writer_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](writer_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](writer_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](writer_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](writer_cppm_docs.md)

### `import`

```

import :crc;

```

[↑ Back to docs](writer_cppm_docs.md)

### `infinity`

```

export module infinity_core:fst.writer;

```

[↑ Back to docs](writer_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:fst.writer;

```

[↑ Back to docs](writer_cppm_docs.md)

### `insert`

```

    void Write(const u8 *data_ptr, size_t data_size) override { buffer_.insert(buffer_.end(), data_ptr, data_ptr + data_size); }

```

[↑ Back to docs](writer_cppm_docs.md)

### `itself`

```
    /// by the Snappy frame format. Masking is supposed to make the checksum
    /// robust with respect to data that contains the checksum itself.
  ...
```

[↑ Back to docs](writer_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](writer_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](writer_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](writer_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](writer_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](writer_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](writer_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](writer_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](writer_cppm_docs.md)


## M

### `MaskedChecksum`

```
    /// robust with respect to data that contains the checksum itself.
    u32 MaskedChecksum() {
        u32 sum = summer_.finalize();
```

[↑ Back to docs](writer_cppm_docs.md)

### `Masking`

```
    /// Castagnoli polynomial. This "masked" checksum is the same one used
    /// by the Snappy frame format. Masking is supposed to make the checksu...
```

[↑ Back to docs](writer_cppm_docs.md)

### `make`

```
    /// Castagnoli polynomial. This "masked" checksum is the same one used
    /// by the Snappy frame format. Masking is supposed to make the checksu...
```

[↑ Back to docs](writer_cppm_docs.md)

### `masked`

```

    /// Returns the "masked" CRC32 checksum of the data so far using the
    /// Castagnoli polynomial. This "masked" checksum is the same one used
```

[↑ Back to docs](writer_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](writer_cppm_docs.md)

### `module`

```

export module infinity_core:fst.writer;

```

[↑ Back to docs](writer_cppm_docs.md)


## N

### `namespace`

```

export namespace infinity {

```

[↑ Back to docs](writer_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](writer_cppm_docs.md)

### `number`

```

/// Wraps any writer and counts the number of bytes written.
class CountingWriter : public Writer {
```

[↑ Back to docs](writer_cppm_docs.md)


## O

### `OstreamWriter`

```

class OstreamWriter : public Writer {
private:
```

[↑ Back to docs](writer_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](writer_cppm_docs.md)

### `one`

```
    /// Returns the "masked" CRC32 checksum of the data so far using the
    /// Castagnoli polynomial. This "masked" checksum is the same one used
  ...
```

[↑ Back to docs](writer_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](writer_cppm_docs.md)

### `ostream`

```
private:
    std::ostream &ostream_;

```

[↑ Back to docs](writer_cppm_docs.md)

### `ostream_`

```
private:
    std::ostream &ostream_;

```

[↑ Back to docs](writer_cppm_docs.md)

### `override`

```

    void Write(const u8 *data_ptr, size_t data_size) override { buffer_.insert(buffer_.end(), data_ptr, data_ptr + data_size); }

```

[↑ Back to docs](writer_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](writer_cppm_docs.md)

### `polynomial`

```
    /// Returns the "masked" CRC32 checksum of the data so far using the
    /// Castagnoli polynomial. This "masked" checksum is the same one used
  ...
```

[↑ Back to docs](writer_cppm_docs.md)

### `private`

```
class OstreamWriter : public Writer {
private:
    std::ostream &ostream_;
```

[↑ Back to docs](writer_cppm_docs.md)

### `public`

```
class Writer {
public:
    virtual ~Writer() = default;
```

[↑ Back to docs](writer_cppm_docs.md)


## R

### `Return`

```

    /// Return the total number of bytes written to the underlying writer.
    ///
```

[↑ Back to docs](writer_cppm_docs.md)

### `Returns`

```

    /// Returns the "masked" CRC32 checksum of the data so far using the
    /// Castagnoli polynomial. This "masked" checksum is the same one used
```

[↑ Back to docs](writer_cppm_docs.md)

### `reference`

```

    /// Gets a reference to the underlying writer.
    Writer &GetRef() { return wtr_; }
```

[↑ Back to docs](writer_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](writer_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](writer_cppm_docs.md)

### `respect`

```
    /// by the Snappy frame format. Masking is supposed to make the checksum
    /// robust with respect to data that contains the checksum itself.
  ...
```

[↑ Back to docs](writer_cppm_docs.md)

### `resulting`

```
    ///
    /// The count returned is the sum of all counts resulting from a call
    /// to `write`.
```

[↑ Back to docs](writer_cppm_docs.md)

### `return`

```
    ///
    /// The count returned is the sum of all counts resulting from a call
    /// to `write`.
```

[↑ Back to docs](writer_cppm_docs.md)

### `returned`

```
    ///
    /// The count returned is the sum of all counts resulting from a call
    /// to `write`.
```

[↑ Back to docs](writer_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](writer_cppm_docs.md)

### `robust`

```
    /// by the Snappy frame format. Masking is supposed to make the checksum
    /// robust with respect to data that contains the checksum itself.
  ...
```

[↑ Back to docs](writer_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](writer_cppm_docs.md)

### `Snappy`

```
    /// Castagnoli polynomial. This "masked" checksum is the same one used
    /// by the Snappy frame format. Masking is supposed to make the checksu...
```

[↑ Back to docs](writer_cppm_docs.md)

### `same`

```
    /// Returns the "masked" CRC32 checksum of the data so far using the
    /// Castagnoli polynomial. This "masked" checksum is the same one used
  ...
```

[↑ Back to docs](writer_cppm_docs.md)

### `size`

```
    virtual ~Writer() = default;
    virtual void Write(const u8 *buf, size_t size) = 0;
    virtual void Flush() = 0;
```

[↑ Back to docs](writer_cppm_docs.md)

### `size_t`

```
    virtual ~Writer() = default;
    virtual void Write(const u8 *buf, size_t size) = 0;
    virtual void Flush() = 0;
```

[↑ Back to docs](writer_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](writer_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](writer_cppm_docs.md)

### `std`

```
public:
    std::vector<u8> &buffer_;

```

[↑ Back to docs](writer_cppm_docs.md)

### `sum`

```
    u64 count_ = 0;
    CRC32IEEE summer_ = {};

```

[↑ Back to docs](writer_cppm_docs.md)

### `summer_`

```
    u64 count_ = 0;
    CRC32IEEE summer_ = {};

```

[↑ Back to docs](writer_cppm_docs.md)

### `supposed`

```
    /// Castagnoli polynomial. This "masked" checksum is the same one used
    /// by the Snappy frame format. Masking is supposed to make the checksu...
```

[↑ Back to docs](writer_cppm_docs.md)


## T

### `The`

```
    ///
    /// The count returned is the sum of all counts resulting from a call
    /// to `write`.
```

[↑ Back to docs](writer_cppm_docs.md)

### `This`

```
    /// Returns the "masked" CRC32 checksum of the data so far using the
    /// Castagnoli polynomial. This "masked" checksum is the same one used
  ...
```

[↑ Back to docs](writer_cppm_docs.md)

### `that`

```
    /// by the Snappy frame format. Masking is supposed to make the checksum
    /// robust with respect to data that contains the checksum itself.
  ...
```

[↑ Back to docs](writer_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](writer_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](writer_cppm_docs.md)

### `total`

```

    /// Return the total number of bytes written to the underlying writer.
    ///
```

[↑ Back to docs](writer_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](writer_cppm_docs.md)

### `u32`

```
    /// robust with respect to data that contains the checksum itself.
    u32 MaskedChecksum() {
        u32 sum = summer_.finalize();
```

[↑ Back to docs](writer_cppm_docs.md)

### `u64`

```
    Writer &wtr_;
    u64 count_ = 0;
    CRC32IEEE summer_ = {};
```

[↑ Back to docs](writer_cppm_docs.md)

### `u8`

```
    virtual ~Writer() = default;
    virtual void Write(const u8 *buf, size_t size) = 0;
    virtual void Flush() = 0;
```

[↑ Back to docs](writer_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](writer_cppm_docs.md)

### `underlying`

```

    /// Return the total number of bytes written to the underlying writer.
    ///
```

[↑ Back to docs](writer_cppm_docs.md)

### `update`

```
        count_ += size;
        summer_.update(buf, size);
    }
```

[↑ Back to docs](writer_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](writer_cppm_docs.md)

### `used`

```
    /// Returns the "masked" CRC32 checksum of the data so far using the
    /// Castagnoli polynomial. This "masked" checksum is the same one used
  ...
```

[↑ Back to docs](writer_cppm_docs.md)

### `using`

```

    /// Returns the "masked" CRC32 checksum of the data so far using the
    /// Castagnoli polynomial. This "masked" checksum is the same one used
```

[↑ Back to docs](writer_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](writer_cppm_docs.md)

### `vector`

```
public:
    std::vector<u8> &buffer_;

```

[↑ Back to docs](writer_cppm_docs.md)

### `virtual`

```
public:
    virtual ~Writer() = default;
    virtual void Write(const u8 *buf, size_t size) = 0;
```

[↑ Back to docs](writer_cppm_docs.md)

### `void`

```
    virtual ~Writer() = default;
    virtual void Write(const u8 *buf, size_t size) = 0;
    virtual void Flush() = 0;
```

[↑ Back to docs](writer_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](writer_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](writer_cppm_docs.md)

### `Wraps`

```

/// Wraps any writer and counts the number of bytes written.
class CountingWriter : public Writer {
```

[↑ Back to docs](writer_cppm_docs.md)

### `Write`

```

class Writer {
public:
```

[↑ Back to docs](writer_cppm_docs.md)

### `Writer`

```

class Writer {
public:
```

[↑ Back to docs](writer_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](writer_cppm_docs.md)

### `write`

```

export module infinity_core:fst.writer;

```

[↑ Back to docs](writer_cppm_docs.md)

### `writer`

```

export module infinity_core:fst.writer;

```

[↑ Back to docs](writer_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](writer_cppm_docs.md)

### `written`

```

/// Wraps any writer and counts the number of bytes written.
class CountingWriter : public Writer {
```

[↑ Back to docs](writer_cppm_docs.md)

### `wtr`

```
private:
    Writer &wtr_;
    u64 count_ = 0;
```

[↑ Back to docs](writer_cppm_docs.md)

### `wtr_`

```
private:
    Writer &wtr_;
    u64 count_ = 0;
```

[↑ Back to docs](writer_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](writer_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](writer_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](writer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
