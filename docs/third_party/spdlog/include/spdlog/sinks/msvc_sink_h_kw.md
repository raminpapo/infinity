# Keywords Index: msvc_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/msvc_sink.h`
**Total Keywords:** 87

---


## A

### `Alexander`

```
// Copyright(c) 2016 Alexander Dalshov & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `Avoid`

```

    // Avoid including windows.h (https://stackoverflow.com/a/30741042)
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `add`

```
        base_sink<Mutex>::formatter_->format(msg, formatted);
        formatted.push_back('\0');  // add a null terminator for OutputDebugString
    #...
```

[↑ Back to docs](msvc_sink_h_docs.md)


## B

### `base_sink`

```
    #endif
    #include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `bool`

```
    msvc_sink() = default;
    msvc_sink(bool check_debugger_present)
        : check_debugger_present_{check_debugger_present} {}
```

[↑ Back to docs](msvc_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2016 Alexander Dalshov & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `char`

```
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
extern "C" __declspec(dllimport) void __stdcall OutputDebugStringW(const wchar_t *lpOutputString);
    #...
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `check_debugger_present`

```
    msvc_sink() = default;
    msvc_sink(bool check_debugger_present)
        : check_debugger_present_{check_debugger_present} {}
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `check_debugger_present_`

```
    msvc_sink(bool check_debugger_present)
        : check_debugger_present_{check_debugger_present} {}

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class msvc_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `com`

```

    // Avoid including windows.h (https://stackoverflow.com/a/30741042)
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `const`

```
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
extern "C" __declspec(dllimport) void __stdcall OutputDebugStringW(const wchar_t *lpOutputString);
    #...
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2016 Alexander Dalshov & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](msvc_sink_h_docs.md)


## D

### `Dalshov`

```
// Copyright(c) 2016 Alexander Dalshov & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `Distributed`

```
// Copyright(c) 2016 Alexander Dalshov & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `data`

```
        wmemory_buf_t wformatted;
        details::os::utf8_to_wstrbuf(string_view_t(formatted.data(), formatted.size()), wformatted);
        OutputD...
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `default`

```
public:
    msvc_sink() = default;
    msvc_sink(bool check_debugger_present)
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `defined`

```

#if defined(_WIN32)

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `details`

```

    #include <spdlog/details/null_mutex.h>
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `dllimport`

```
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
extern "C" __declspec(dllimport) void __stdcall OutputDebugStringW(const wchar_t *lpOutputString);
    #...
```

[↑ Back to docs](msvc_sink_h_docs.md)


## E

### `else`

```
extern "C" __declspec(dllimport) void __stdcall OutputDebugStringW(const wchar_t *lpOutputString);
    #else
extern "C" __declspec(dllimport) void __s...
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `endif`

```
        #include <spdlog/details/os.h>
    #endif
    #include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `extern`

```
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
extern "C" __declspec(dllimport) void __stdcall OutputDebugStringW(const wchar_t *lpOutputString);
    #...
```

[↑ Back to docs](msvc_sink_h_docs.md)


## F

### `flush_`

```

    void flush_() override {}

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `for`

```
        }
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `format`

```
        }
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `formatted`

```
        }
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `formatter_`

```
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
        formatted.push_back('\0');  // add a null termin...
```

[↑ Back to docs](msvc_sink_h_docs.md)


## H

### `http`

```
// Copyright(c) 2016 Alexander Dalshov & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `https`

```

    // Avoid including windows.h (https://stackoverflow.com/a/30741042)
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
```

[↑ Back to docs](msvc_sink_h_docs.md)


## I

### `IsDebuggerPresent`

```
    #endif
extern "C" __declspec(dllimport) int __stdcall IsDebuggerPresent();

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `include`

```

    #include <spdlog/details/null_mutex.h>
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `including`

```

    // Avoid including windows.h (https://stackoverflow.com/a/30741042)
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `int`

```
    #endif
extern "C" __declspec(dllimport) int __stdcall IsDebuggerPresent();

```

[↑ Back to docs](msvc_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2016 Alexander Dalshov & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2016 Alexander Dalshov & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `log_msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        if (check_debugger_present_ && !IsDebuggerPresent()) {
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `logging`

```
/*
 * MSVC sink (logging using OutputDebugStringA)
 */
```

[↑ Back to docs](msvc_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2016 Alexander Dalshov & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `MSVC`

```
/*
 * MSVC sink (logging using OutputDebugStringA)
 */
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `Mutex`

```
 */
template <typename Mutex>
class msvc_sink : public base_sink<Mutex> {
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `memory_buf_t`

```
        }
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        if (check_debugger_present_ && !IsDebuggerPresent()) {
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `msvc_sink`

```
template <typename Mutex>
class msvc_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `msvc_sink_mt`

```

using msvc_sink_mt = msvc_sink<std::mutex>;
using msvc_sink_st = msvc_sink<details::null_mutex>;
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `msvc_sink_st`

```
using msvc_sink_mt = msvc_sink<std::mutex>;
using msvc_sink_st = msvc_sink<details::null_mutex>;

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `mutex`

```

    #include <spdlog/details/null_mutex.h>
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
```

[↑ Back to docs](msvc_sink_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `null`

```

    #include <spdlog/details/null_mutex.h>
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `null_mutex`

```

    #include <spdlog/details/null_mutex.h>
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
```

[↑ Back to docs](msvc_sink_h_docs.md)


## O

### `OutputDebugString`

```
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
extern "C" __declspec(dllimport) void __stdcall OutputDebugStringW(const wchar_t *lpOutputString);
    #...
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `OutputDebugStringA`

```
    #else
extern "C" __declspec(dllimport) void __stdcall OutputDebugStringA(const char *lpOutputString);
    #endif
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `OutputDebugStringW`

```
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
extern "C" __declspec(dllimport) void __stdcall OutputDebugStringW(const wchar_t *lpOutputString);
    #...
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2016 Alexander Dalshov & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `org`

```
// Copyright(c) 2016 Alexander Dalshov & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `override`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        if (check_debugger_present_ && !IsDebuggerPresent()) {
```

[↑ Back to docs](msvc_sink_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override {
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class msvc_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `push_back`

```
        base_sink<Mutex>::formatter_->format(msg, formatted);
        formatted.push_back('\0');  // add a null terminator for OutputDebugString
    #...
```

[↑ Back to docs](msvc_sink_h_docs.md)


## R

### `return`

```
        if (check_debugger_present_ && !IsDebuggerPresent()) {
            return;
        }
```

[↑ Back to docs](msvc_sink_h_docs.md)


## S

### `SPDLOG_WCHAR_TO_UTF8_SUPPORT`

```
    #include <spdlog/details/null_mutex.h>
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
        #include <spdlog/details/os.h>
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `sink`

```
    #endif
    #include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        if (check_debugger_present_ && !IsDebuggerPresent()) {
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `sinks`

```
    #endif
    #include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `size`

```
        wmemory_buf_t wformatted;
        details::os::utf8_to_wstrbuf(string_view_t(formatted.data(), formatted.size()), wformatted);
        OutputD...
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2016 Alexander Dalshov & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `stackoverflow`

```

    // Avoid including windows.h (https://stackoverflow.com/a/30741042)
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `std`

```
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
extern "C" __declspec(dllimport) void __stdcall OutputDebugStringW(const wchar_t *lpOutputString);
    #...
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `string`

```
    #include <mutex>
    #include <string>

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `string_view_t`

```
        wmemory_buf_t wformatted;
        details::os::utf8_to_wstrbuf(string_view_t(formatted.data(), formatted.size()), wformatted);
        OutputD...
```

[↑ Back to docs](msvc_sink_h_docs.md)


## T

### `template`

```
 */
template <typename Mutex>
class msvc_sink : public base_sink<Mutex> {
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `terminator`

```
        base_sink<Mutex>::formatter_->format(msg, formatted);
        formatted.push_back('\0');  // add a null terminator for OutputDebugString
    #...
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `the`

```
// Copyright(c) 2016 Alexander Dalshov & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `true`

```

    bool check_debugger_present_ = true;
};
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `typename`

```
 */
template <typename Mutex>
class msvc_sink : public base_sink<Mutex> {
```

[↑ Back to docs](msvc_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2016 Alexander Dalshov & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `using`

```
/*
 * MSVC sink (logging using OutputDebugStringA)
 */
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `utf8_to_wstrbuf`

```
        wmemory_buf_t wformatted;
        details::os::utf8_to_wstrbuf(string_view_t(formatted.data(), formatted.size()), wformatted);
        OutputD...
```

[↑ Back to docs](msvc_sink_h_docs.md)


## V

### `void`

```

    // Avoid including windows.h (https://stackoverflow.com/a/30741042)
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
```

[↑ Back to docs](msvc_sink_h_docs.md)


## W

### `wchar_t`

```
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
extern "C" __declspec(dllimport) void __stdcall OutputDebugStringW(const wchar_t *lpOutputString);
    #...
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `wformatted`

```
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
        wmemory_buf_t wformatted;
        details::os::utf8_to_wstrbuf(string_view_t(formatted.data(), f...
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `windebug_sink_mt`

```

using windebug_sink_mt = msvc_sink_mt;
using windebug_sink_st = msvc_sink_st;
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `windebug_sink_st`

```
using windebug_sink_mt = msvc_sink_mt;
using windebug_sink_st = msvc_sink_st;

```

[↑ Back to docs](msvc_sink_h_docs.md)

### `windows`

```

    // Avoid including windows.h (https://stackoverflow.com/a/30741042)
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
```

[↑ Back to docs](msvc_sink_h_docs.md)

### `wmemory_buf_t`

```
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
        wmemory_buf_t wformatted;
        details::os::utf8_to_wstrbuf(string_view_t(formatted.data(), f...
```

[↑ Back to docs](msvc_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
