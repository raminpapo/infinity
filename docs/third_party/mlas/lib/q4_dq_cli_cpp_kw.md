# Keywords Index: q4_dq_cli.cpp

**Source:** `third_party/mlas/lib/q4_dq_cli.cpp`
**Total Keywords:** 204

---


## A

### `ACTION`

```
    std::cout << "This utility performs int4 quantize and dequantize of a matrix, usage: " << std::endl;
    std::cout << "    " << cli << " ACTION NU...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `about`

```
#pragma GCC diagnostic ignored \
    "-Wdangling-pointer"  // TODO: suppress warning about dangling pointer until we have a fix
        std::ostream s...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `algorithm`

```
#include <iostream>
#include <algorithm>
#include <string>
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `amount`

```
    if (srcbuf.size() == 0) {
        std::cerr << "Failed to read expected amount of data from file " << cli.input_file
                  << std::end...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `and`

```

    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `argc`

```
bool
parseArgs(int argc, char* argv[], Cli& cli)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `argv`

```
bool
parseArgs(int argc, char* argv[], Cli& cli)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## B

### `Binary`

```
    std::cout << "            txt: (default) text format: space separated numbers." << std::endl;
    std::cout << "            bin: Binary format, ca...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `BlkQ4Sym`

```
        if (strncmp(quant_t, "0", 2) == 0) {
            cli.quant_type = BlkQ4Sym;
        }
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `BlkQ4Zp8`

```

    MLAS_BLK_QUANT_TYPE quant_type = BlkQ4Zp8;

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `Block`

```
    std::cout << "            0: Symmetric block quant, with fp32 scale." << std::endl;
    std::cout << "            1: (default) Block quant with fp...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `beg`

```
char*
getCmdOption(char** begin, char** end, const std::string& option)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `begin`

```
char*
getCmdOption(char** begin, char** end, const std::string& option)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `bin`

```
    std::cout << "            Path to the output file. Write to std out when missing" << std::endl;
    std::cout << "    --output_format {txt,bin}" <...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `binary`

```
    char*  output_file = nullptr;
    bool   output_bin = false;  // false -> csv, true -> binary
};
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `block`

```
    std::cout << "    --quant_type {0, 1}." << std::endl;
    std::cout << "            Type of the block quantization." << std::endl;
    std::cout <...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `bool`

```
struct Cli {
    bool   dqmode = false;  // false -> quantize, true -> dequantize

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `buf`

```
void
readBinFile(const char* filename, size_t start, size_t expected_size, std::vector<uint8_t>& buf)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `bytes`

```
    std::cout << "    --input_offset {N}." << std::endl;
    std::cout << "            Skip the first N bytes when reading the input file." << std::en...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## C

### `Cannot`

```
        if (!out) {
            std::cerr << "Cannot open output file " << cli.output_file  << std::endl;
            return -1;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `Cli`

```
//
struct Cli {
    bool   dqmode = false;  // false -> quantize, true -> dequantize
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `can`

```
    std::cout << "    " << cli << " ACTION NUM_ROWS NUM_COLS [OPTIONS]" << std::endl;
    std::cout << "    ACTION:       can be either q (quantize) o...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `cerr`

```
    if (srcbuf.size() == 0) {
        std::cerr << "Failed to read expected amount of data from file " << cli.input_file
                  << std::end...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `char`

```

char*
getCmdOption(char** begin, char** end, const std::string& option)
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `cli`

```

    q4_dq_cli.cpp

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `columns`

```
    std::cout << "    NUM_ROWS:     number of rows in the matrix." << std::endl;
    std::cout << "    NUM_COLS:     number of columns in the matrix."...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `command`

```

    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `commands`

```
//
// Variable for commands
//
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `const`

```
char*
getCmdOption(char** begin, char** end, const std::string& option)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `cout`

```
{
    std::cout << std::endl;
    std::cout << "This utility performs int4 quantize and dequantize of a matrix, usage: " << std::endl;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `cpp`

```

    q4_dq_cli.cpp

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `cstring`

```

#include <cstring>
#include <fstream>
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `csv`

```
    char*  output_file = nullptr;
    bool   output_bin = false;  // false -> csv, true -> binary
};
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## D

### `dangling`

```
#pragma GCC diagnostic ignored \
    "-Wdangling-pointer"  // TODO: suppress warning about dangling pointer until we have a fix
        std::ostream s...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `data`

```

    // read the data:
    buf.resize(expected_size);
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `default`

```
    std::cout << "            0: Symmetric block quant, with fp32 scale." << std::endl;
    std::cout << "            1: (default) Block quant with fp...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `defined`

```
        }
#if defined(__GNUC__) && __GNUC__ >= 12
#pragma GCC diagnostic push
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `dequantize`

```
    std::cout << std::endl;
    std::cout << "This utility performs int4 quantize and dequantize of a matrix, usage: " << std::endl;
    std::cout << ...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `diagnostic`

```
#if defined(__GNUC__) && __GNUC__ >= 12
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored \
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `dqmode`

```
struct Cli {
    bool   dqmode = false;  // false -> quantize, true -> dequantize

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `dstbuf`

```
    }
    std::vector<uint8_t> dstbuf(qsize);
    MlasQ4GemmPackB(cli.quant_type, dstbuf.data(), (const float*)srcbuf.data(), cli.num_cols,
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `dump`

```
            if (!cli.output_file) {
                // can't dump binary file to std-out
                return false;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## E

### `either`

```
    std::cout << "    " << cli << " ACTION NUM_ROWS NUM_COLS [OPTIONS]" << std::endl;
    std::cout << "    ACTION:       can be either q (quantize) o...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `else`

```
        cli.dqmode = false;
    } else if (strncmp(argv[1], "dq", 3) == 0) {
        cli.dqmode = true;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `end`

```
char*
getCmdOption(char** begin, char** end, const std::string& option)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `endif`

```
        std::ostream stream(buf);
#endif

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `endl`

```
{
    std::cout << std::endl;
    std::cout << "This utility performs int4 quantize and dequantize of a matrix, usage: " << std::endl;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `errno`

```

    errno = 0;
    cli.num_rows = (size_t)strtoul(argv[2], nullptr, 0);
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `expected`

```
void
readBinFile(const char* filename, size_t start, size_t expected_size, std::vector<uint8_t>& buf)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `expected_size`

```
void
readBinFile(const char* filename, size_t start, size_t expected_size, std::vector<uint8_t>& buf)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## F

### `Failed`

```
    if (srcbuf.size() == 0) {
        std::cerr << "Failed to read expected amount of data from file " << cli.input_file
                  << std::end...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `fail`

```
            file_output_stream.open(cli.output_file, std::ios::out);
            if (file_output_stream.fail()) {
                std::cerr << "Cannot...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `false`

```
struct Cli {
    bool   dqmode = false;  // false -> quantize, true -> dequantize

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `file`

```
    std::cout << "            1: (default) Block quant with fp32 scale and int8 zero-point." << std::endl;
    std::cout << "    --input_file {PATH}."...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `file_output_stream`

```
        std::streambuf* buf;
        std::ofstream file_output_stream;
        if (cli.output_file) {
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `filename`

```
void
readBinFile(const char* filename, size_t start, size_t expected_size, std::vector<uint8_t>& buf)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `find`

```
{
    char** itr = std::find(begin, end, option);
    if (itr != end && ++itr != end) {
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `first`

```
    std::cout << "    --input_offset {N}." << std::endl;
    std::cout << "            Skip the first N bytes when reading the input file." << std::en...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `fix`

```
#pragma GCC diagnostic ignored \
    "-Wdangling-pointer"  // TODO: suppress warning about dangling pointer until we have a fix
        std::ostream s...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `float`

```
    std::vector<uint8_t> srcbuf;
    readBinFile(cli.input_file, cli.input_offset, cli.num_rows * cli.num_cols * sizeof(float), srcbuf);
    if (srcbu...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `for`

```
    std::cout << std::endl;
    std::cout << "This utility performs int4 quantize and dequantize of a matrix, usage: " << std::endl;
    std::cout << ...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `format`

```
    std::cout << "            Path to the output file. Write to std out when missing" << std::endl;
    std::cout << "    --output_format {txt,bin}" <...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `fp32`

```

    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `from`

```
    std::cout << "            Skip the first N bytes when reading the input file." << std::endl;
    std::cout << "            Ignored when read from ...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `fstream`

```
#include <cstring>
#include <fstream>
#include <iostream>
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## G

### `GCC`

```
#if defined(__GNUC__) && __GNUC__ >= 12
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored \
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `get`

```
char*
getCmdOption(char** begin, char** end, const std::string& option)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## H

### `have`

```
#pragma GCC diagnostic ignored \
    "-Wdangling-pointer"  // TODO: suppress warning about dangling pointer until we have a fix
        std::ostream s...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## I

### `Ignored`

```
    std::cout << "            Skip the first N bytes when reading the input file." << std::endl;
    std::cout << "            Ignored when read from ...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `Int4`

```
    if (qsize == 0) {
        std::cerr << "Int4 Quantization not yet supported on this platform!";
        return -1;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `ifstream`

```
    std::streampos fileSize;
    std::ifstream file(filename, std::ios::binary);

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `ignored`

```
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored \
    "-Wdangling-pointer"  // TODO: suppress warning about dangling pointer until we have ...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `implements`

```

    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `include`

```

#include "mlas_q4.h"

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `input`

```
    std::cout << "            1: (default) Block quant with fp32 scale and int8 zero-point." << std::endl;
    std::cout << "    --input_file {PATH}."...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `input_file`

```
    std::cout << "            1: (default) Block quant with fp32 scale and int8 zero-point." << std::endl;
    std::cout << "    --input_file {PATH}."...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `input_offset`

```
    std::cout << "            Path to the input file." << std::endl;
    std::cout << "    --input_offset {N}." << std::endl;
    std::cout << "      ...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `int`

```

    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `int4`

```

    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `int8`

```
    std::cout << "            0: Symmetric block quant, with fp32 scale." << std::endl;
    std::cout << "            1: (default) Block quant with fp...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `into`

```

    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `ios`

```
#include <fstream>
#include <iostream>
#include <algorithm>
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `iostream`

```
#include <fstream>
#include <iostream>
#include <algorithm>
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `itr`

```
{
    char** itr = std::find(begin, end, option);
    if (itr != end && ++itr != end) {
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `its`

```

    // get its size:
    file.seekg(0, std::ios::end);
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `lcount`

```
        std::ostream stream(buf);
        size_t lcount = 0;
        for (float v : dstbuf) {
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `len`

```
void
readBinFile(const char* filename, size_t start, size_t expected_size, std::vector<uint8_t>& buf)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `line`

```

    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `MLAS_BLK_QUANT_TYPE`

```

    MLAS_BLK_QUANT_TYPE quant_type = BlkQ4Zp8;

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `MlasQ4GemmPackB`

```

    size_t qsize = MlasQ4GemmPackBSize(cli.quant_type, cli.num_cols, cli.num_rows);
    if (qsize == 0) {
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `MlasQ4GemmPackBSize`

```

    size_t qsize = MlasQ4GemmPackBSize(cli.quant_type, cli.num_cols, cli.num_rows);
    if (qsize == 0) {
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `MlasQ4GemmUnPackB`

```
    std::vector<float> dstbuf(cli.num_rows * cli.num_cols);
    MlasQ4GemmUnPackB(cli.quant_type, dstbuf.data(), srcbuf.data(), cli.num_cols, cli.num_...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `main`

```
int
main(int argc, char* argv[])
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `matrix`

```
    std::cout << std::endl;
    std::cout << "This utility performs int4 quantize and dequantize of a matrix, usage: " << std::endl;
    std::cout << ...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `missing`

```
    std::cout << "    --output_file {PATH}." << std::endl;
    std::cout << "            Path to the output file. Write to std out when missing" << st...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `mlas_q4`

```

#include "mlas_q4.h"

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `module`

```

    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## N

### `NUM_COLS`

```
    std::cout << "This utility performs int4 quantize and dequantize of a matrix, usage: " << std::endl;
    std::cout << "    " << cli << " ACTION NU...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `NUM_ROWS`

```
    std::cout << "This utility performs int4 quantize and dequantize of a matrix, usage: " << std::endl;
    std::cout << "    " << cli << " ACTION NU...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `not`

```
    std::cout << "            txt: (default) text format: space separated numbers." << std::endl;
    std::cout << "            bin: Binary format, ca...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `nullptr`

```
    }
    return nullptr;
}
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `num_cols`

```
    size_t num_rows = 0;
    size_t num_cols = 0;

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `num_rows`

```

    size_t num_rows = 0;
    size_t num_cols = 0;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `number`

```
    std::cout << "    ACTION:       can be either q (quantize) or dq (de-quantize)." << std::endl;
    std::cout << "    NUM_ROWS:     number of rows ...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `numbers`

```
    std::cout << "    --output_format {txt,bin}" << std::endl;
    std::cout << "            txt: (default) text format: space separated numbers." << ...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## O

### `OPTIONS`

```
    std::cout << "This utility performs int4 quantize and dequantize of a matrix, usage: " << std::endl;
    std::cout << "    " << cli << " ACTION NU...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `offset_str`

```
    cli.input_file = getCmdOption(argv + 4, argv + argc, "--input_file");
    char* offset_str = getCmdOption(argv + 4, argv + argc, "--input_offset")...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `ofstream`

```
    if (cli.output_bin) {
        std::ofstream out(cli.output_file, std::ios::out | std::ios::binary);
        if (!out) {
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `open`

```
{
    // open the file:
    std::streampos fileSize;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `option`

```
char*
getCmdOption(char** begin, char** end, const std::string& option)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `options`

```
    std::cout << "    NUM_COLS:     number of columns in the matrix." << std::endl;
    std::cout << "options:" << std::endl;
    std::cout << "    --...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `ostream`

```
#include <fstream>
#include <iostream>
#include <algorithm>
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `out`

```
{
    std::cout << std::endl;
    std::cout << "This utility performs int4 quantize and dequantize of a matrix, usage: " << std::endl;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `output`

```
    std::cout << "            Ignored when read from std in." << std::endl;
    std::cout << "    --output_file {PATH}." << std::endl;
    std::cout <...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `output_bin`

```
    char*  output_file = nullptr;
    bool   output_bin = false;  // false -> csv, true -> binary
};
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `output_file`

```
    std::cout << "            Ignored when read from std in." << std::endl;
    std::cout << "    --output_file {PATH}." << std::endl;
    std::cout <...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `output_format`

```
    std::cout << "            Path to the output file. Write to std out when missing" << std::endl;
    std::cout << "    --output_format {txt,bin}" <...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `output_format_str`

```
    cli.output_file = getCmdOption(argv + 4, argv + argc, "--output_file");
    char* output_format_str = getCmdOption(argv + 4, argv + argc, "--outpu...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## P

### `PATH`

```
    std::cout << "            1: (default) Block quant with fp32 scale and int8 zero-point." << std::endl;
    std::cout << "    --input_file {PATH}."...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `Path`

```
    std::cout << "    --input_file {PATH}." << std::endl;
    std::cout << "            Path to the input file." << std::endl;
    std::cout << "    -...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `performs`

```
    std::cout << std::endl;
    std::cout << "This utility performs int4 quantize and dequantize of a matrix, usage: " << std::endl;
    std::cout << ...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `platform`

```
    if (qsize == 0) {
        std::cerr << "Int4 Quantization not yet supported on this platform!";
        return -1;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `point`

```
    std::cout << "            0: Symmetric block quant, with fp32 scale." << std::endl;
    std::cout << "            1: (default) Block quant with fp...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `pointer`

```
#pragma GCC diagnostic ignored \
    "-Wdangling-pointer"  // TODO: suppress warning about dangling pointer until we have a fix
        std::ostream s...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `pop`

```
        std::ostream stream(buf);
#pragma GCC diagnostic pop
#else
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `pragma`

```
#if defined(__GNUC__) && __GNUC__ >= 12
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored \
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `process`

```
    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `push`

```
#if defined(__GNUC__) && __GNUC__ >= 12
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored \
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## Q

### `Quantization`

```
    if (qsize == 0) {
        std::cerr << "Int4 Quantization not yet supported on this platform!";
        return -1;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `q4_dq_cli`

```

    q4_dq_cli.cpp

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `qsize`

```

    size_t qsize = MlasQ4GemmPackBSize(cli.quant_type, cli.num_cols, cli.num_rows);
    if (qsize == 0) {
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `quant`

```

    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `quant_t`

```
    std::cout << "options:" << std::endl;
    std::cout << "    --quant_type {0, 1}." << std::endl;
    std::cout << "            Type of the block qu...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `quant_type`

```
    std::cout << "options:" << std::endl;
    std::cout << "    --quant_type {0, 1}." << std::endl;
    std::cout << "            Type of the block qu...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `quantization`

```
    std::cout << "    --quant_type {0, 1}." << std::endl;
    std::cout << "            Type of the block quantization." << std::endl;
    std::cout <...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `quantize`

```

    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## R

### `rdbuf`

```
            }
            buf = out.rdbuf();
        } else {
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `read`

```
    std::cout << "    --input_offset {N}." << std::endl;
    std::cout << "            Skip the first N bytes when reading the input file." << std::en...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `reading`

```
    std::cout << "    --input_offset {N}." << std::endl;
    std::cout << "            Skip the first N bytes when reading the input file." << std::en...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `resize`

```
    // read the data:
    buf.resize(expected_size);
    file.read((char*)buf.data(), expected_size);
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `return`

```
    if (itr != end && ++itr != end) {
        return *itr;
    }
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `reverse`

```
    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `rows`

```
    std::cout << "    ACTION:       can be either q (quantize) or dq (de-quantize)." << std::endl;
    std::cout << "    NUM_ROWS:     number of rows ...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## S

### `Skip`

```
    std::cout << "    --input_offset {N}." << std::endl;
    std::cout << "            Skip the first N bytes when reading the input file." << std::en...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `Symmetric`

```
    std::cout << "            Type of the block quantization." << std::endl;
    std::cout << "            0: Symmetric block quant, with fp32 scale."...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `scale`

```
    std::cout << "            Type of the block quantization." << std::endl;
    std::cout << "            0: Symmetric block quant, with fp32 scale."...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `seekg`

```
    // get its size:
    file.seekg(0, std::ios::end);
    fileSize = file.tellg();
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `separated`

```
    std::cout << "    --output_format {txt,bin}" << std::endl;
    std::cout << "            txt: (default) text format: space separated numbers." << ...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `size`

```

    size_t num_rows = 0;
    size_t num_cols = 0;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `size_t`

```

    size_t num_rows = 0;
    size_t num_cols = 0;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `sizeof`

```
    std::vector<uint8_t> srcbuf;
    readBinFile(cli.input_file, cli.input_offset, cli.num_rows * cli.num_cols * sizeof(float), srcbuf);
    if (srcbu...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `space`

```
    std::cout << "    --output_format {txt,bin}" << std::endl;
    std::cout << "            txt: (default) text format: space separated numbers." << ...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `srcbuf`

```
{
    std::vector<uint8_t> srcbuf;
    readBinFile(cli.input_file, cli.input_offset, cli.num_rows * cli.num_cols * sizeof(float), srcbuf);
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `start`

```
void
readBinFile(const char* filename, size_t start, size_t expected_size, std::vector<uint8_t>& buf)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `std`

```
char*
getCmdOption(char** begin, char** end, const std::string& option)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `stream`

```
#include <cstring>
#include <fstream>
#include <iostream>
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `streambuf`

```
    } else {
        std::streambuf* buf;
        if (cli.output_file) {
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `streampos`

```
    // open the file:
    std::streampos fileSize;
    std::ifstream file(filename, std::ios::binary);
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `streamsize`

```
        }
        out.write((const char*)dstbuf.data(), std::streamsize(dstbuf.size()) * sizeof(float));
    } else {
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `string`

```

#include <cstring>
#include <fstream>
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `strncmp`

```

    if (strncmp(argv[1], "q", 2) == 0) {
        cli.dqmode = false;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `strtoul`

```
    errno = 0;
    cli.num_rows = (size_t)strtoul(argv[2], nullptr, 0);
    if (cli.num_rows == 0 || errno != 0) {
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `struct`

```
//
struct Cli {
    bool   dqmode = false;  // false -> quantize, true -> dequantize
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `supported`

```
    if (qsize == 0) {
        std::cerr << "Int4 Quantization not yet supported on this platform!";
        return -1;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `suppress`

```
#pragma GCC diagnostic ignored \
    "-Wdangling-pointer"  // TODO: suppress warning about dangling pointer until we have a fix
        std::ostream s...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## T

### `TODO`

```
#pragma GCC diagnostic ignored \
    "-Wdangling-pointer"  // TODO: suppress warning about dangling pointer until we have a fix
        std::ostream s...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `This`

```

    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `Type`

```
    std::cout << "    --quant_type {0, 1}." << std::endl;
    std::cout << "            Type of the block quantization." << std::endl;
    std::cout <...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `tellg`

```
    file.seekg(0, std::ios::end);
    fileSize = file.tellg();
    file.seekg(0, std::ios::beg);
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `text`

```
    std::cout << "    --output_format {txt,bin}" << std::endl;
    std::cout << "            txt: (default) text format: space separated numbers." << ...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `that`

```

    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `this`

```
    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `tool`

```

    This module implements a command line tool that quantize fp32 into int4,
    or reverse this process..
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `true`

```
struct Cli {
    bool   dqmode = false;  // false -> quantize, true -> dequantize

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `txt`

```
    std::cout << "            Path to the output file. Write to std out when missing" << std::endl;
    std::cout << "    --output_format {txt,bin}" <...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## U

### `uint8_t`

```
void
readBinFile(const char* filename, size_t start, size_t expected_size, std::vector<uint8_t>& buf)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `until`

```
#pragma GCC diagnostic ignored \
    "-Wdangling-pointer"  // TODO: suppress warning about dangling pointer until we have a fix
        std::ostream s...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `usage`

```
void
usage(const char* cli)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `utility`

```
    std::cout << std::endl;
    std::cout << "This utility performs int4 quantize and dequantize of a matrix, usage: " << std::endl;
    std::cout << ...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## V

### `Variable`

```
//
// Variable for commands
//
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `vector`

```
#include <string>
#include <vector>

```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `void`

```

void
usage(const char* cli)
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## W

### `Wdangling`

```
#pragma GCC diagnostic ignored \
    "-Wdangling-pointer"  // TODO: suppress warning about dangling pointer until we have a fix
        std::ostream s...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `Write`

```
    std::cout << "    --output_file {PATH}." << std::endl;
    std::cout << "            Path to the output file. Write to std out when missing" << st...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `warning`

```
#pragma GCC diagnostic ignored \
    "-Wdangling-pointer"  // TODO: suppress warning about dangling pointer until we have a fix
        std::ostream s...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `when`

```
    std::cout << "    --input_offset {N}." << std::endl;
    std::cout << "            Skip the first N bytes when reading the input file." << std::en...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `with`

```
    std::cout << "            Type of the block quantization." << std::endl;
    std::cout << "            0: Symmetric block quant, with fp32 scale."...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)

### `write`

```
void
writeUint8Txt(std::ostream& out, const uint8_t* data, size_t len)
{
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## Y

### `yet`

```
    if (qsize == 0) {
        std::cerr << "Int4 Quantization not yet supported on this platform!";
        return -1;
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


## Z

### `zero`

```
    std::cout << "            0: Symmetric block quant, with fp32 scale." << std::endl;
    std::cout << "            1: (default) Block quant with fp...
```

[↑ Back to docs](q4_dq_cli_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
