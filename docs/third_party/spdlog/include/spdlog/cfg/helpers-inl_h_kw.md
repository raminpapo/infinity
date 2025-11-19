# Keywords Index: helpers-inl.h

**Source:** `third_party/spdlog/include/spdlog/cfg/helpers-inl.h`
**Total Keywords:** 116

---


## A

### `AAA`

```
// return vector of key/value pairs from sequence of "K1=V1,K2=V2,.."
// "a=AAA,b=BBB,c=CCC,.." => {("a","AAA"),("b","BBB"),("c", "CCC"),...}
inline s...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `algorithm`

```

#include <algorithm>
#include <sstream>
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `auto`

```
inline std::pair<std::string, std::string> extract_kv_(char sep, const std::string &str) {
    auto n = str.find(sep);
    std::string k, v;
```

[↑ Back to docs](helpers-inl_h_docs.md)


## B

### `BBB`

```
// return vector of key/value pairs from sequence of "K1=V1,K2=V2,.."
// "a=AAA,b=BBB,c=CCC,.." => {("a","AAA"),("b","BBB"),("c", "CCC"),...}
inline s...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `begin`

```
inline std::string &to_lower_(std::string &str) {
    std::transform(str.begin(), str.end(), str.begin(), [](char ch) {
        return static_cast<cha...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `bool`

```
    level::level_enum global_level = level::info;
    bool global_level_found = false;

```

[↑ Back to docs](helpers-inl_h_docs.md)


## C

### `CCC`

```
// return vector of key/value pairs from sequence of "K1=V1,K2=V2,.."
// "a=AAA,b=BBB,c=CCC,.." => {("a","AAA"),("b","BBB"),("c", "CCC"),...}
inline s...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `cfg`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/cfg/helpers.h>
#endif
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `char`

```
inline std::string &to_lower_(std::string &str) {
    std::transform(str.begin(), str.end(), str.begin(), [](char ch) {
        return static_cast<cha...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `const`

```
inline std::string &trim_(std::string &str) {
    const char *spaces = " \n\r\t";
    str.erase(str.find_last_not_of(spaces) + 1);
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `continue`

```
        if (token.empty()) {
            continue;
        }
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `convert`

```

// inplace convert to lowercase
inline std::string &to_lower_(std::string &str) {
```

[↑ Back to docs](helpers-inl_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](helpers-inl_h_docs.md)

### `details`

```

#include <spdlog/details/os.h>
#include <spdlog/details/registry.h>
```

[↑ Back to docs](helpers-inl_h_docs.md)


## E

### `else`

```
        v = str;
    } else {
        k = str.substr(0, n);
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `empty`

```
// return (name,value) trimmed pair from given "name=value" string.
// return empty string on missing parts
// "key=val" => ("key", "val")
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `end`

```
    #include <spdlog/cfg/helpers.h>
#endif

```

[↑ Back to docs](helpers-inl_h_docs.md)

### `endif`

```
    #include <spdlog/cfg/helpers.h>
#endif

```

[↑ Back to docs](helpers-inl_h_docs.md)

### `erase`

```
    const char *spaces = " \n\r\t";
    str.erase(str.find_last_not_of(spaces) + 1);
    str.erase(0, str.find_first_not_of(spaces));
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `extract_key_vals_`

```
// "a=AAA,b=BBB,c=CCC,.." => {("a","AAA"),("b","BBB"),("c", "CCC"),...}
inline std::unordered_map<std::string, std::string> extract_key_vals_(const st...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `extract_kv_`

```

inline std::pair<std::string, std::string> extract_kv_(char sep, const std::string &str) {
    auto n = str.find(sep);
```

[↑ Back to docs](helpers-inl_h_docs.md)


## F

### `false`

```
    level::level_enum global_level = level::info;
    bool global_level_found = false;

```

[↑ Back to docs](helpers-inl_h_docs.md)

### `find`

```
    const char *spaces = " \n\r\t";
    str.erase(str.find_last_not_of(spaces) + 1);
    str.erase(0, str.find_first_not_of(spaces));
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `find_first_not_of`

```
    str.erase(str.find_last_not_of(spaces) + 1);
    str.erase(0, str.find_first_not_of(spaces));
    return str;
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `find_last_not_of`

```
    const char *spaces = " \n\r\t";
    str.erase(str.find_last_not_of(spaces) + 1);
    str.erase(0, str.find_first_not_of(spaces));
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `first`

```
    str.erase(str.find_last_not_of(spaces) + 1);
    str.erase(0, str.find_first_not_of(spaces));
    return str;
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `for`

```
inline std::string &to_lower_(std::string &str) {
    std::transform(str.begin(), str.end(), str.begin(), [](char ch) {
        return static_cast<cha...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `from`

```

// return (name,value) trimmed pair from given "name=value" string.
// return empty string on missing parts
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `from_str`

```
        auto level_name = to_lower_(name_level.second);
        auto level = level::from_str(level_name);
        // ignore unrecognized level names
```

[↑ Back to docs](helpers-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `getline`

```
    std::unordered_map<std::string, std::string> rv{};
    while (std::getline(token_stream, token, ',')) {
        if (token.empty()) {
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `given`

```

// return (name,value) trimmed pair from given "name=value" string.
// return empty string on missing parts
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `global`

```
    std::unordered_map<std::string, level::level_enum> levels;
    level::level_enum global_level = level::info;
    bool global_level_found = false;
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `global_level`

```
    std::unordered_map<std::string, level::level_enum> levels;
    level::level_enum global_level = level::info;
    bool global_level_found = false;
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `global_level_found`

```
    level::level_enum global_level = level::info;
    bool global_level_found = false;

```

[↑ Back to docs](helpers-inl_h_docs.md)


## H

### `helpers`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/cfg/helpers.h>
#endif
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](helpers-inl_h_docs.md)


## I

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/cfg/helpers.h>
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `ignore`

```
        auto level = level::from_str(level_name);
        // ignore unrecognized level names
        if (level == level::off && level_name != "off") {
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/cfg/helpers.h>
#endif
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `indicate`

```
        }
        if (logger_name.empty())  // no logger name indicate global level
        {
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `info`

```
    std::unordered_map<std::string, level::level_enum> levels;
    level::level_enum global_level = level::info;
    bool global_level_found = false;
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `inline`

```
// inplace convert to lowercase
inline std::string &to_lower_(std::string &str) {
    std::transform(str.begin(), str.end(), str.begin(), [](char ch) ...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `inplace`

```

// inplace convert to lowercase
inline std::string &to_lower_(std::string &str) {
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `input`

```

SPDLOG_INLINE void load_levels(const std::string &input) {
    if (input.empty() || input.size() > 512) {
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `instance`

```

    details::registry::instance().set_levels(std::move(levels),
                                             global_level_found ? &global_level : nul...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `istringstream`

```
    std::string token;
    std::istringstream token_stream(str);
    std::unordered_map<std::string, std::string> rv{};
```

[↑ Back to docs](helpers-inl_h_docs.md)


## K

### `key`

```
// return empty string on missing parts
// "key=val" => ("key", "val")
// " key  =  val " => ("key", "val")
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `key_vals`

```
// "a=AAA,b=BBB,c=CCC,.." => {("a","AAA"),("b","BBB"),("c", "CCC"),...}
inline std::unordered_map<std::string, std::string> extract_key_vals_(const st...
```

[↑ Back to docs](helpers-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](helpers-inl_h_docs.md)

### `level`

```

SPDLOG_INLINE void load_levels(const std::string &input) {
    if (input.empty() || input.size() > 512) {
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `level_enum`

```
    auto key_vals = extract_key_vals_(input);
    std::unordered_map<std::string, level::level_enum> levels;
    level::level_enum global_level = leve...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `level_name`

```
        auto &logger_name = name_level.first;
        auto level_name = to_lower_(name_level.second);
        auto level = level::from_str(level_name)...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `levels`

```

SPDLOG_INLINE void load_levels(const std::string &input) {
    if (input.empty() || input.size() > 512) {
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](helpers-inl_h_docs.md)

### `load_levels`

```

SPDLOG_INLINE void load_levels(const std::string &input) {
    if (input.empty() || input.size() > 512) {
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `logger`

```
    for (auto &name_level : key_vals) {
        auto &logger_name = name_level.first;
        auto level_name = to_lower_(name_level.second);
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `logger_name`

```
    for (auto &name_level : key_vals) {
        auto &logger_name = name_level.first;
        auto level_name = to_lower_(name_level.second);
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `lowercase`

```

// inplace convert to lowercase
inline std::string &to_lower_(std::string &str) {
```

[↑ Back to docs](helpers-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](helpers-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `make_pair`

```
    }
    return std::make_pair(trim_(k), trim_(v));
}
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `missing`

```
// return (name,value) trimmed pair from given "name=value" string.
// return empty string on missing parts
// "key=val" => ("key", "val")
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `move`

```

    details::registry::instance().set_levels(std::move(levels),
                                             global_level_found ? &global_level : nul...
```

[↑ Back to docs](helpers-inl_h_docs.md)


## N

### `name`

```

namespace spdlog {
namespace cfg {
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `name_level`

```

    for (auto &name_level : key_vals) {
        auto &logger_name = name_level.first;
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `names`

```

namespace spdlog {
namespace cfg {
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace cfg {
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `npos`

```
    std::string k, v;
    if (n == std::string::npos) {
        v = str;
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `nullptr`

```
    details::registry::instance().set_levels(std::move(levels),
                                             global_level_found ? &global_level : null...
```

[↑ Back to docs](helpers-inl_h_docs.md)


## O

### `off`

```
        // ignore unrecognized level names
        if (level == level::off && level_name != "off") {
            continue;
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](helpers-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](helpers-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](helpers-inl_h_docs.md)


## P

### `pair`

```

// return (name,value) trimmed pair from given "name=value" string.
// return empty string on missing parts
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `pairs`

```

// return vector of key/value pairs from sequence of "K1=V1,K2=V2,.."
// "a=AAA,b=BBB,c=CCC,.." => {("a","AAA"),("b","BBB"),("c", "CCC"),...}
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `parts`

```
// return (name,value) trimmed pair from given "name=value" string.
// return empty string on missing parts
// "key=val" => ("key", "val")
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](helpers-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](helpers-inl_h_docs.md)


## R

### `registry`

```
#include <spdlog/details/os.h>
#include <spdlog/details/registry.h>
#include <spdlog/spdlog.h>
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `return`

```
    std::transform(str.begin(), str.end(), str.begin(), [](char ch) {
        return static_cast<char>((ch >= 'A' && ch <= 'Z') ? ch + ('a' - 'A') : c...
```

[↑ Back to docs](helpers-inl_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/cfg/helpers.h>
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `SPDLOG_INLINE`

```

SPDLOG_INLINE void load_levels(const std::string &input) {
    if (input.empty() || input.size() > 512) {
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `second`

```
        auto kv = extract_kv_('=', token);
        rv[kv.first] = kv.second;
    }
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `sep`

```

inline std::pair<std::string, std::string> extract_kv_(char sep, const std::string &str) {
    auto n = str.find(sep);
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `sequence`

```

// return vector of key/value pairs from sequence of "K1=V1,K2=V2,.."
// "a=AAA,b=BBB,c=CCC,.." => {("a","AAA"),("b","BBB"),("c", "CCC"),...}
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `set_levels`

```

    details::registry::instance().set_levels(std::move(levels),
                                             global_level_found ? &global_level : nul...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `size`

```
SPDLOG_INLINE void load_levels(const std::string &input) {
    if (input.empty() || input.size() > 512) {
        return;
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `spaces`

```

// inplace trim spaces
inline std::string &trim_(std::string &str) {
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `sstream`

```
#include <algorithm>
#include <sstream>
#include <string>
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `static_cast`

```
    std::transform(str.begin(), str.end(), str.begin(), [](char ch) {
        return static_cast<char>((ch >= 'A' && ch <= 'Z') ? ch + ('a' - 'A') : c...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `std`

```
// inplace convert to lowercase
inline std::string &to_lower_(std::string &str) {
    std::transform(str.begin(), str.end(), str.begin(), [](char ch) ...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `str`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](helpers-inl_h_docs.md)

### `string`

```
#include <sstream>
#include <string>
#include <utility>
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `substr`

```
    } else {
        k = str.substr(0, n);
        v = str.substr(n + 1);
```

[↑ Back to docs](helpers-inl_h_docs.md)


## T

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](helpers-inl_h_docs.md)

### `to_lower_`

```
// inplace convert to lowercase
inline std::string &to_lower_(std::string &str) {
    std::transform(str.begin(), str.end(), str.begin(), [](char ch) ...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `token`

```
inline std::unordered_map<std::string, std::string> extract_key_vals_(const std::string &str) {
    std::string token;
    std::istringstream token_st...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `token_stream`

```
    std::string token;
    std::istringstream token_stream(str);
    std::unordered_map<std::string, std::string> rv{};
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `transform`

```
inline std::string &to_lower_(std::string &str) {
    std::transform(str.begin(), str.end(), str.begin(), [](char ch) {
        return static_cast<cha...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `trim`

```

// inplace trim spaces
inline std::string &trim_(std::string &str) {
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `trim_`

```
// inplace trim spaces
inline std::string &trim_(std::string &str) {
    const char *spaces = " \n\r\t";
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `trimmed`

```

// return (name,value) trimmed pair from given "name=value" string.
// return empty string on missing parts
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `true`

```
        {
            global_level_found = true;
            global_level = level;
```

[↑ Back to docs](helpers-inl_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](helpers-inl_h_docs.md)

### `unordered_map`

```
// "a=AAA,b=BBB,c=CCC,.." => {("a","AAA"),("b","BBB"),("c", "CCC"),...}
inline std::unordered_map<std::string, std::string> extract_key_vals_(const st...
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `unrecognized`

```
        auto level = level::from_str(level_name);
        // ignore unrecognized level names
        if (level == level::off && level_name != "off") {
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `utility`

```
#include <string>
#include <utility>

```

[↑ Back to docs](helpers-inl_h_docs.md)


## V

### `val`

```

// return (name,value) trimmed pair from given "name=value" string.
// return empty string on missing parts
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `value`

```

// return (name,value) trimmed pair from given "name=value" string.
// return empty string on missing parts
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `vector`

```

// return vector of key/value pairs from sequence of "K1=V1,K2=V2,.."
// "a=AAA,b=BBB,c=CCC,.." => {("a","AAA"),("b","BBB"),("c", "CCC"),...}
```

[↑ Back to docs](helpers-inl_h_docs.md)

### `void`

```

SPDLOG_INLINE void load_levels(const std::string &input) {
    if (input.empty() || input.size() > 512) {
```

[↑ Back to docs](helpers-inl_h_docs.md)


## W

### `while`

```
    std::unordered_map<std::string, std::string> rv{};
    while (std::getline(token_stream, token, ',')) {
        if (token.empty()) {
```

[↑ Back to docs](helpers-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
