# Keywords Index: common.h

**Source:** `third_party/spdlog/include/spdlog/common.h`
**Total Keywords:** 319

---


## A

### `Args`

```

template <typename... Args>
    #if __cpp_lib_format >= 202207L
```

[↑ Back to docs](common_h_docs.md)

### `abort`

```
            printf("spdlog fatal error: %s\n", ex.what()); \
            std::abort();                                  \
        } while (0)
```

[↑ Back to docs](common_h_docs.md)

### `addition`

```
// clang doesn't like SFINAE disabled constructor in std::is_convertible<> so have to repeat the
// condition from basic_format_string here, in additi...
```

[↑ Back to docs](common_h_docs.md)

### `after_close`

```
          before_close(nullptr),
          after_close(nullptr) {}

```

[↑ Back to docs](common_h_docs.md)

### `after_open`

```
        : before_open(nullptr),
          after_open(nullptr),
          before_close(nullptr),
```

[↑ Back to docs](common_h_docs.md)

### `allow`

```
using filename_t = std::wstring;
    // allow macro expansion to occur in SPDLOG_FILENAME_T
    #define SPDLOG_FILENAME_T_INNER(s) L##s
```

[↑ Back to docs](common_h_docs.md)

### `always`

```
//
enum class color_mode { always, automatic, never };

```

[↑ Back to docs](common_h_docs.md)

### `and`

```
using sinks_init_list = std::initializer_list<sink_ptr>;
using err_handler = std::function<void(const std::string &err_msg)>;
#ifdef SPDLOG_USE_STD_FO...
```

[↑ Back to docs](common_h_docs.md)

### `args`

```
template <typename T, typename... Args>
std::unique_ptr<T> make_unique(Args &&...args) {
    static_assert(!std::is_array<T>::value, "arrays not suppo...
```

[↑ Back to docs](common_h_docs.md)

### `arrays`

```
std::unique_ptr<T> make_unique(Args &&...args) {
    static_assert(!std::is_array<T>::value, "arrays not supported");
    return std::unique_ptr<T>(ne...
```

[↑ Back to docs](common_h_docs.md)

### `atomic`

```

#include <atomic>
#include <chrono>
```

[↑ Back to docs](common_h_docs.md)

### `automatic`

```
//
enum class color_mode { always, automatic, never };

```

[↑ Back to docs](common_h_docs.md)

### `avoid`

```
// If building with std::format, can just use constexpr, otherwise if building with fmt
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONST...
```

[↑ Back to docs](common_h_docs.md)


## B

### `Being`

```
    #define SPDLOG_CONSTEXPR_FUNC constexpr
#else  // Being built with fmt
    #if FMT_USE_CONSTEXPR
```

[↑ Back to docs](common_h_docs.md)

### `backward`

```
#if !defined(SPDLOG_USE_STD_FORMAT) && \
    FMT_VERSION >= 80000  // backward compatibility with fmt versions older than 8
    #define SPDLOG_FMT_RUN...
```

[↑ Back to docs](common_h_docs.md)

### `basic_format_string`

```
template <class T, class Char = char>
struct is_convertible_to_basic_format_string
    : std::integral_constant<bool, std::is_convertible<T, std::basi...
```

[↑ Back to docs](common_h_docs.md)

### `basic_memory_buffer`

```
using string_view_t = fmt::basic_string_view<char>;
using memory_buf_t = fmt::basic_memory_buffer<char, 250>;

```

[↑ Back to docs](common_h_docs.md)

### `basic_runtime`

```
    #else
using fmt_runtime_string = fmt::basic_runtime<Char>;
    #endif
```

[↑ Back to docs](common_h_docs.md)

### `basic_string_view`

```
struct is_convertible_to_basic_format_string
    : std::integral_constant<bool, std::is_convertible<T, std::basic_string_view<Char>>::value> {};

```

[↑ Back to docs](common_h_docs.md)

### `before_close`

```
          after_open(nullptr),
          before_close(nullptr),
          after_close(nullptr) {}
```

[↑ Back to docs](common_h_docs.md)

### `before_open`

```
    file_event_handlers()
        : before_open(nullptr),
          after_open(nullptr),
```

[↑ Back to docs](common_h_docs.md)

### `beyond`

```
// make_unique support for pre c++14
#if __cplusplus >= 201402L  // C++14 and beyond
using std::enable_if_t;
```

[↑ Back to docs](common_h_docs.md)

### `bool`

```
struct is_convertible_to_basic_format_string
    : std::integral_constant<bool, std::is_convertible<T, std::basic_string_view<Char>>::value> {};

```

[↑ Back to docs](common_h_docs.md)

### `buf`

```
using string_view_t = std::string_view;
using memory_buf_t = std::string;

```

[↑ Back to docs](common_h_docs.md)

### `building`

```

// If building with std::format, can just use constexpr, otherwise if building with fmt
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONS...
```

[↑ Back to docs](common_h_docs.md)

### `built`

```
    #define SPDLOG_CONSTEXPR_FUNC constexpr
#else  // Being built with fmt
    #if FMT_USE_CONSTEXPR
```

[↑ Back to docs](common_h_docs.md)

### `but`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](common_h_docs.md)


## C

### `Char`

```

template <class T, class Char = char>
struct is_convertible_to_basic_format_string
```

[↑ Back to docs](common_h_docs.md)

### `Color`

```
//
// Color mode used by sinks with color support.
//
```

[↑ Back to docs](common_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](common_h_docs.md)

### `calling`

```
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONSTEXPR to avoid situations where
// a constexpr function in spdlog could end up calling a ...
```

[↑ Back to docs](common_h_docs.md)

### `can`

```

// If building with std::format, can just use constexpr, otherwise if building with fmt
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONS...
```

[↑ Back to docs](common_h_docs.md)

### `casts`

```

// to avoid useless casts (see https://github.com/nlohmann/json/issues/2893#issuecomment-889152324)
template <typename T, typename U, enable_if_t<!st...
```

[↑ Back to docs](common_h_docs.md)

### `catch`

```
    #define SPDLOG_CATCH_STD             \
        catch (const std::exception &) { \
        }
```

[↑ Back to docs](common_h_docs.md)

### `char`

```
    #if defined(SPDLOG_WCHAR_FILENAMES) || defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
        #include <spdlog/fmt/xchar.h>
    #endif
```

[↑ Back to docs](common_h_docs.md)

### `chrono`

```
#include <atomic>
#include <chrono>
#include <cstdio>
```

[↑ Back to docs](common_h_docs.md)

### `clang`

```

#if defined(__GNUC__) || defined(__clang__)
    #define SPDLOG_DEPRECATED __attribute__((deprecated))
```

[↑ Back to docs](common_h_docs.md)

### `class`

```

class formatter;

```

[↑ Back to docs](common_h_docs.md)

### `color`

```
//
// Color mode used by sinks with color support.
//
```

[↑ Back to docs](common_h_docs.md)

### `color_mode`

```
//
enum class color_mode { always, automatic, never };

```

[↑ Back to docs](common_h_docs.md)

### `com`

```
#if !defined(SPDLOG_USE_STD_FORMAT) && \
    FMT_VERSION >= 80000  // backward compatibility with fmt versions older than 8
    #define SPDLOG_FMT_RUN...
```

[↑ Back to docs](common_h_docs.md)

### `common`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "common-inl.h"
#endif
```

[↑ Back to docs](common_h_docs.md)

### `compatibility`

```
#if !defined(SPDLOG_USE_STD_FORMAT) && \
    FMT_VERSION >= 80000  // backward compatibility with fmt versions older than 8
    #define SPDLOG_FMT_RUN...
```

[↑ Back to docs](common_h_docs.md)

### `compiler`

```
// a constexpr function in spdlog could end up calling a non-constexpr function in fmt
// depending on the compiler
// If fmt determines it can't use ...
```

[↑ Back to docs](common_h_docs.md)

### `condition`

```
// clang doesn't like SFINAE disabled constructor in std::is_convertible<> so have to repeat the
// condition from basic_format_string here, in additi...
```

[↑ Back to docs](common_h_docs.md)

### `conditional_static_cast`

```
template <typename T, typename U, enable_if_t<!std::is_same<T, U>::value, int> = 0>
constexpr T conditional_static_cast(U value) {
    return static_c...
```

[↑ Back to docs](common_h_docs.md)

### `const`

```

// visual studio up to 2013 does not support noexcept nor constexpr
#if defined(_MSC_VER) && (_MSC_VER < 1900)
```

[↑ Back to docs](common_h_docs.md)

### `constexpr`

```

// visual studio up to 2013 does not support noexcept nor constexpr
#if defined(_MSC_VER) && (_MSC_VER < 1900)
```

[↑ Back to docs](common_h_docs.md)

### `constructor`

```

// clang doesn't like SFINAE disabled constructor in std::is_convertible<> so have to repeat the
// condition from basic_format_string here, in addit...
```

[↑ Back to docs](common_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](common_h_docs.md)

### `convertible`

```
template <class T, class Char = char>
struct is_convertible_to_basic_format_string
    : std::integral_constant<bool, std::is_convertible<T, std::basi...
```

[↑ Back to docs](common_h_docs.md)

### `could`

```
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONSTEXPR to avoid situations where
// a constexpr function in spdlog could end up calling a ...
```

[↑ Back to docs](common_h_docs.md)

### `critical`

```
    err = SPDLOG_LEVEL_ERROR,
    critical = SPDLOG_LEVEL_CRITICAL,
    off = SPDLOG_LEVEL_OFF,
```

[↑ Back to docs](common_h_docs.md)

### `cstdio`

```
#include <chrono>
#include <cstdio>
#include <exception>
```

[↑ Back to docs](common_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common_h_docs.md)

### `data`

```
    SPDLOG_NOEXCEPT {
    return spdlog::string_view_t{buf.data(), buf.size()};
}
```

[↑ Back to docs](common_h_docs.md)

### `debug`

```
    trace = SPDLOG_LEVEL_TRACE,
    debug = SPDLOG_LEVEL_DEBUG,
    info = SPDLOG_LEVEL_INFO,
```

[↑ Back to docs](common_h_docs.md)

### `default`

```
        #else  // !defined(_WIN32)
            #define SPDLOG_API __attribute__((visibility("default")))
        #endif
```

[↑ Back to docs](common_h_docs.md)

### `define`

```
    #undef SPDLOG_HEADER_ONLY
    #if defined(SPDLOG_SHARED_LIB)
        #if defined(_WIN32)
```

[↑ Back to docs](common_h_docs.md)

### `defined`

```
    #undef SPDLOG_HEADER_ONLY
    #if defined(SPDLOG_SHARED_LIB)
        #if defined(_WIN32)
```

[↑ Back to docs](common_h_docs.md)

### `depending`

```
// a constexpr function in spdlog could end up calling a non-constexpr function in fmt
// depending on the compiler
// If fmt determines it can't use ...
```

[↑ Back to docs](common_h_docs.md)

### `deprecated`

```
#if defined(__GNUC__) || defined(__clang__)
    #define SPDLOG_DEPRECATED __attribute__((deprecated))
#elif defined(_MSC_VER)
```

[↑ Back to docs](common_h_docs.md)

### `details`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/tweakme.h>
```

[↑ Back to docs](common_h_docs.md)

### `determines`

```
// depending on the compiler
// If fmt determines it can't use constexpr, we should inline the function instead
#ifdef SPDLOG_USE_STD_FORMAT
```

[↑ Back to docs](common_h_docs.md)

### `disable`

```

// disable thread local on msvc 2013
#ifndef SPDLOG_NO_TLS
```

[↑ Back to docs](common_h_docs.md)

### `disabled`

```

// clang doesn't like SFINAE disabled constructor in std::is_convertible<> so have to repeat the
// condition from basic_format_string here, in addit...
```

[↑ Back to docs](common_h_docs.md)

### `dllexport`

```
            #ifdef spdlog_EXPORTS
                #define SPDLOG_API __declspec(dllexport)
            #else  // !spdlog_EXPORTS
```

[↑ Back to docs](common_h_docs.md)

### `dllimport`

```
            #else  // !spdlog_EXPORTS
                #define SPDLOG_API __declspec(dllimport)
            #endif
```

[↑ Back to docs](common_h_docs.md)

### `does`

```

// visual studio up to 2013 does not support noexcept nor constexpr
#if defined(_MSC_VER) && (_MSC_VER < 1900)
```

[↑ Back to docs](common_h_docs.md)

### `doesn`

```

// clang doesn't like SFINAE disabled constructor in std::is_convertible<> so have to repeat the
// condition from basic_format_string here, in addit...
```

[↑ Back to docs](common_h_docs.md)


## E

### `elif`

```
    #define SPDLOG_DEPRECATED __attribute__((deprecated))
#elif defined(_MSC_VER)
    #define SPDLOG_DEPRECATED __declspec(deprecated)
```

[↑ Back to docs](common_h_docs.md)

### `else`

```
        #include <format>
    #else
        #include <string_view>
```

[↑ Back to docs](common_h_docs.md)

### `empty`

```

    SPDLOG_CONSTEXPR bool empty() const SPDLOG_NOEXCEPT { return line <= 0; }
    const char *filename{nullptr};
```

[↑ Back to docs](common_h_docs.md)

### `enable_if`

```
#if __cplusplus >= 201402L  // C++14 and beyond
using std::enable_if_t;
using std::make_unique;
```

[↑ Back to docs](common_h_docs.md)

### `enable_if_t`

```
#if __cplusplus >= 201402L  // C++14 and beyond
using std::enable_if_t;
using std::make_unique;
```

[↑ Back to docs](common_h_docs.md)

### `end`

```
        #include <string_view>
    #endif
#endif
```

[↑ Back to docs](common_h_docs.md)

### `endif`

```
        #include <string_view>
    #endif
#endif
```

[↑ Back to docs](common_h_docs.md)

### `enum`

```

// Log level enum
namespace level {
```

[↑ Back to docs](common_h_docs.md)

### `err`

```
        do {                                               \
            printf("spdlog fatal error: %s\n", ex.what()); \
            std::abort();   ...
```

[↑ Back to docs](common_h_docs.md)

### `err_handler`

```
using sinks_init_list = std::initializer_list<sink_ptr>;
using err_handler = std::function<void(const std::string &err_msg)>;
#ifdef SPDLOG_USE_STD_FO...
```

[↑ Back to docs](common_h_docs.md)

### `err_msg`

```
using sinks_init_list = std::initializer_list<sink_ptr>;
using err_handler = std::function<void(const std::string &err_msg)>;
#ifdef SPDLOG_USE_STD_FO...
```

[↑ Back to docs](common_h_docs.md)

### `error`

```
        do {                                               \
            printf("spdlog fatal error: %s\n", ex.what()); \
            std::abort();   ...
```

[↑ Back to docs](common_h_docs.md)

### `exception`

```
#include <cstdio>
#include <exception>
#include <functional>
```

[↑ Back to docs](common_h_docs.md)

### `expansion`

```
using filename_t = std::wstring;
    // allow macro expansion to occur in SPDLOG_FILENAME_T
    #define SPDLOG_FILENAME_T_INNER(s) L##s
```

[↑ Back to docs](common_h_docs.md)

### `explicit`

```
public:
    explicit spdlog_ex(std::string msg);
    spdlog_ex(const std::string &msg, int last_errno);
```

[↑ Back to docs](common_h_docs.md)


## F

### `FILE`

```
    #define SPDLOG_FMT_STRING(format_string) FMT_STRING(format_string)
    #if defined(SPDLOG_WCHAR_FILENAMES) || defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT...
```

[↑ Back to docs](common_h_docs.md)

### `FMT_CONSTEXPR`

```
// If building with std::format, can just use constexpr, otherwise if building with fmt
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONST...
```

[↑ Back to docs](common_h_docs.md)

### `FMT_STRING`

```
    #define SPDLOG_FMT_RUNTIME(format_string) fmt::runtime(format_string)
    #define SPDLOG_FMT_STRING(format_string) FMT_STRING(format_string)
    #...
```

[↑ Back to docs](common_h_docs.md)

### `FMT_USE_CONSTEXPR`

```
#else  // Being built with fmt
    #if FMT_USE_CONSTEXPR
        #define SPDLOG_CONSTEXPR_FUNC FMT_CONSTEXPR
```

[↑ Back to docs](common_h_docs.md)

### `FMT_VERSION`

```
#if !defined(SPDLOG_USE_STD_FORMAT) && \
    FMT_VERSION >= 80000  // backward compatibility with fmt versions older than 8
    #define SPDLOG_FMT_RUN...
```

[↑ Back to docs](common_h_docs.md)

### `fatal`

```
        do {                                               \
            printf("spdlog fatal error: %s\n", ex.what()); \
            std::abort();   ...
```

[↑ Back to docs](common_h_docs.md)

### `file_event_handlers`

```

struct file_event_handlers {
    file_event_handlers()
```

[↑ Back to docs](common_h_docs.md)

### `file_stream`

```
    std::function<void(const filename_t &filename)> before_open;
    std::function<void(const filename_t &filename, std::FILE *file_stream)> after_ope...
```

[↑ Back to docs](common_h_docs.md)

### `filename`

```
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILENAMES)
using filename_t = std::wstring;
    // allow macro expansion to occur in SPDLOG_FILENAME_T
```

[↑ Back to docs](common_h_docs.md)

### `filename_in`

```
    SPDLOG_CONSTEXPR source_loc() = default;
    SPDLOG_CONSTEXPR source_loc(const char *filename_in, int line_in, const char *funcname_in)
        : ...
```

[↑ Back to docs](common_h_docs.md)

### `filename_t`

```
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILENAMES)
using filename_t = std::wstring;
    // allow macro expansion to occur in SPDLOG_FILENAME_T
```

[↑ Back to docs](common_h_docs.md)

### `fmt`

```

#include <spdlog/fmt/fmt.h>

```

[↑ Back to docs](common_h_docs.md)

### `fmt_lib`

```
#ifdef SPDLOG_USE_STD_FORMAT
namespace fmt_lib = std;

```

[↑ Back to docs](common_h_docs.md)

### `fmt_runtime_string`

```
    #if FMT_VERSION >= 90101
using fmt_runtime_string = fmt::runtime_format_string<Char>;
    #else
```

[↑ Back to docs](common_h_docs.md)

### `for`

```
    #include <version>
    #if __cpp_lib_format >= 202207L
        #include <format>
```

[↑ Back to docs](common_h_docs.md)

### `format`

```
    #include <version>
    #if __cpp_lib_format >= 202207L
        #include <format>
```

[↑ Back to docs](common_h_docs.md)

### `format_string`

```
    FMT_VERSION >= 80000  // backward compatibility with fmt versions older than 8
    #define SPDLOG_FMT_RUNTIME(format_string) fmt::runtime(format_s...
```

[↑ Back to docs](common_h_docs.md)

### `format_string_t`

```
    #if __cpp_lib_format >= 202207L
using format_string_t = std::format_string<Args...>;
    #else
```

[↑ Back to docs](common_h_docs.md)

### `formatter`

```

class formatter;

```

[↑ Back to docs](common_h_docs.md)

### `forward`

```
    static_assert(!std::is_array<T>::value, "arrays not supported");
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}
```

[↑ Back to docs](common_h_docs.md)

### `from`

```
// clang doesn't like SFINAE disabled constructor in std::is_convertible<> so have to repeat the
// condition from basic_format_string here, in additi...
```

[↑ Back to docs](common_h_docs.md)

### `from_str`

```
SPDLOG_API const char *to_short_c_str(spdlog::level::level_enum l) SPDLOG_NOEXCEPT;
SPDLOG_API spdlog::level::level_enum from_str(const std::string &n...
```

[↑ Back to docs](common_h_docs.md)

### `funcname`

```
    SPDLOG_CONSTEXPR source_loc() = default;
    SPDLOG_CONSTEXPR source_loc(const char *filename_in, int line_in, const char *funcname_in)
        : ...
```

[↑ Back to docs](common_h_docs.md)

### `funcname_in`

```
    SPDLOG_CONSTEXPR source_loc() = default;
    SPDLOG_CONSTEXPR source_loc(const char *filename_in, int line_in, const char *funcname_in)
        : ...
```

[↑ Back to docs](common_h_docs.md)

### `function`

```
#include <exception>
#include <functional>
#include <initializer_list>
```

[↑ Back to docs](common_h_docs.md)

### `functional`

```
#include <exception>
#include <functional>
#include <initializer_list>
```

[↑ Back to docs](common_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](common_h_docs.md)

### `get`

```
//
// Pattern time - specific time getting to use for pattern_formatter.
// local time by default
```

[↑ Back to docs](common_h_docs.md)

### `getting`

```
//
// Pattern time - specific time getting to use for pattern_formatter.
// local time by default
```

[↑ Back to docs](common_h_docs.md)

### `github`

```

// to avoid useless casts (see https://github.com/nlohmann/json/issues/2893#issuecomment-889152324)
template <typename T, typename U, enable_if_t<!st...
```

[↑ Back to docs](common_h_docs.md)


## H

### `have`

```

// clang doesn't like SFINAE disabled constructor in std::is_convertible<> so have to repeat the
// condition from basic_format_string here, in addit...
```

[↑ Back to docs](common_h_docs.md)

### `here`

```
// If building with std::format, can just use constexpr, otherwise if building with fmt
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONST...
```

[↑ Back to docs](common_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common_h_docs.md)

### `https`

```

// to avoid useless casts (see https://github.com/nlohmann/json/issues/2893#issuecomment-889152324)
template <typename T, typename U, enable_if_t<!st...
```

[↑ Back to docs](common_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_USE_STD_FORMAT
    #include <version>
```

[↑ Back to docs](common_h_docs.md)

### `ifndef`

```
// disable thread local on msvc 2013
#ifndef SPDLOG_NO_TLS
    #if (defined(_MSC_VER) && (_MSC_VER < 1900)) || defined(__cplusplus_winrt)
```

[↑ Back to docs](common_h_docs.md)

### `in`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/tweakme.h>
```

[↑ Back to docs](common_h_docs.md)

### `include`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/tweakme.h>
```

[↑ Back to docs](common_h_docs.md)

### `info`

```
    debug = SPDLOG_LEVEL_DEBUG,
    info = SPDLOG_LEVEL_INFO,
    warn = SPDLOG_LEVEL_WARN,
```

[↑ Back to docs](common_h_docs.md)

### `initializer_list`

```
#include <functional>
#include <initializer_list>
#include <memory>
```

[↑ Back to docs](common_h_docs.md)

### `inl`

```
    #define SPDLOG_HEADER_ONLY
    #define SPDLOG_INLINE inline
#endif  // #ifdef SPDLOG_COMPILED_LIB
```

[↑ Back to docs](common_h_docs.md)

### `inline`

```
    #define SPDLOG_HEADER_ONLY
    #define SPDLOG_INLINE inline
#endif  // #ifdef SPDLOG_COMPILED_LIB
```

[↑ Back to docs](common_h_docs.md)

### `instead`

```
// depending on the compiler
// If fmt determines it can't use constexpr, we should inline the function instead
#ifdef SPDLOG_USE_STD_FORMAT
```

[↑ Back to docs](common_h_docs.md)

### `int`

```
        do {                                               \
            printf("spdlog fatal error: %s\n", ex.what()); \
            std::abort();   ...
```

[↑ Back to docs](common_h_docs.md)

### `integral_constant`

```
struct is_convertible_to_basic_format_string
    : std::integral_constant<bool, std::is_convertible<T, std::basic_string_view<Char>>::value> {};

```

[↑ Back to docs](common_h_docs.md)

### `is_array`

```
std::unique_ptr<T> make_unique(Args &&...args) {
    static_assert(!std::is_array<T>::value, "arrays not supported");
    return std::unique_ptr<T>(ne...
```

[↑ Back to docs](common_h_docs.md)

### `is_convertible`

```
template <class T, class Char = char>
struct is_convertible_to_basic_format_string
    : std::integral_constant<bool, std::is_convertible<T, std::basi...
```

[↑ Back to docs](common_h_docs.md)

### `is_convertible_to_any_format_string`

```
template <class T>
struct is_convertible_to_any_format_string
    : std::integral_constant<bool,
```

[↑ Back to docs](common_h_docs.md)

### `is_convertible_to_basic_format_string`

```
template <class T, class Char = char>
struct is_convertible_to_basic_format_string
    : std::integral_constant<bool, std::is_convertible<T, std::basi...
```

[↑ Back to docs](common_h_docs.md)

### `is_same`

```
                             std::is_convertible<T, fmt::basic_string_view<Char>>::value ||
                                 std::is_same<remove_cvref...
```

[↑ Back to docs](common_h_docs.md)

### `issuecomment`

```

// to avoid useless casts (see https://github.com/nlohmann/json/issues/2893#issuecomment-889152324)
template <typename T, typename U, enable_if_t<!st...
```

[↑ Back to docs](common_h_docs.md)

### `issues`

```

// to avoid useless casts (see https://github.com/nlohmann/json/issues/2893#issuecomment-889152324)
template <typename T, typename U, enable_if_t<!st...
```

[↑ Back to docs](common_h_docs.md)


## J

### `json`

```

// to avoid useless casts (see https://github.com/nlohmann/json/issues/2893#issuecomment-889152324)
template <typename T, typename U, enable_if_t<!st...
```

[↑ Back to docs](common_h_docs.md)

### `just`

```

// If building with std::format, can just use constexpr, otherwise if building with fmt
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONS...
```

[↑ Back to docs](common_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common_h_docs.md)

### `Log`

```

// Log level enum
namespace level {
```

[↑ Back to docs](common_h_docs.md)

### `last_errno`

```
    explicit spdlog_ex(std::string msg);
    spdlog_ex(const std::string &msg, int last_errno);
    const char *what() const SPDLOG_NOEXCEPT override;
```

[↑ Back to docs](common_h_docs.md)

### `level`

```
#if defined(SPDLOG_NO_ATOMIC_LEVELS)
using level_t = details::null_atomic_int;
#else
```

[↑ Back to docs](common_h_docs.md)

### `level_enum`

```
namespace level {
enum level_enum : int {
    trace = SPDLOG_LEVEL_TRACE,
```

[↑ Back to docs](common_h_docs.md)

### `level_t`

```
#if defined(SPDLOG_NO_ATOMIC_LEVELS)
using level_t = details::null_atomic_int;
#else
```

[↑ Back to docs](common_h_docs.md)

### `lib`

```
    #include <version>
    #if __cpp_lib_format >= 202207L
        #include <format>
```

[↑ Back to docs](common_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common_h_docs.md)

### `like`

```

// clang doesn't like SFINAE disabled constructor in std::is_convertible<> so have to repeat the
// condition from basic_format_string here, in addit...
```

[↑ Back to docs](common_h_docs.md)

### `line`

```
    #define SPDLOG_HEADER_ONLY
    #define SPDLOG_INLINE inline
#endif  // #ifdef SPDLOG_COMPILED_LIB
```

[↑ Back to docs](common_h_docs.md)

### `line_in`

```
    SPDLOG_CONSTEXPR source_loc() = default;
    SPDLOG_CONSTEXPR source_loc(const char *filename_in, int line_in, const char *funcname_in)
        : ...
```

[↑ Back to docs](common_h_docs.md)

### `local`

```

// disable thread local on msvc 2013
#ifndef SPDLOG_NO_TLS
```

[↑ Back to docs](common_h_docs.md)

### `localtime`

```
enum class pattern_time_type {
    local,  // log localtime
    utc     // log utc
```

[↑ Back to docs](common_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](common_h_docs.md)

### `log_clock`

```

using log_clock = std::chrono::system_clock;
using sink_ptr = std::shared_ptr<sinks::sink>;
```

[↑ Back to docs](common_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](common_h_docs.md)

### `macro`

```
using filename_t = std::wstring;
    // allow macro expansion to occur in SPDLOG_FILENAME_T
    #define SPDLOG_FILENAME_T_INNER(s) L##s
```

[↑ Back to docs](common_h_docs.md)

### `make_unique`

```

// make_unique support for pre c++14
#if __cplusplus >= 201402L  // C++14 and beyond
```

[↑ Back to docs](common_h_docs.md)

### `memory`

```
#include <initializer_list>
#include <memory>
#include <string>
```

[↑ Back to docs](common_h_docs.md)

### `memory_buf_t`

```
using string_view_t = std::string_view;
using memory_buf_t = std::string;

```

[↑ Back to docs](common_h_docs.md)

### `mode`

```
//
// Color mode used by sinks with color support.
//
```

[↑ Back to docs](common_h_docs.md)

### `msg`

```
using sinks_init_list = std::initializer_list<sink_ptr>;
using err_handler = std::function<void(const std::string &err_msg)>;
#ifdef SPDLOG_USE_STD_FO...
```

[↑ Back to docs](common_h_docs.md)

### `msg_`

```
private:
    std::string msg_;
};
```

[↑ Back to docs](common_h_docs.md)

### `msvc`

```

// disable thread local on msvc 2013
#ifndef SPDLOG_NO_TLS
```

[↑ Back to docs](common_h_docs.md)


## N

### `n_levels`

```
    off = SPDLOG_LEVEL_OFF,
    n_levels
};
```

[↑ Back to docs](common_h_docs.md)

### `name`

```

namespace spdlog {

```

[↑ Back to docs](common_h_docs.md)

### `namespace`

```

namespace spdlog {

```

[↑ Back to docs](common_h_docs.md)

### `needs`

```
// If building with std::format, can just use constexpr, otherwise if building with fmt
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONST...
```

[↑ Back to docs](common_h_docs.md)

### `never`

```
//
enum class color_mode { always, automatic, never };

```

[↑ Back to docs](common_h_docs.md)

### `new`

```
    static_assert(!std::is_array<T>::value, "arrays not supported");
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}
```

[↑ Back to docs](common_h_docs.md)

### `nlohmann`

```

// to avoid useless casts (see https://github.com/nlohmann/json/issues/2893#issuecomment-889152324)
template <typename T, typename U, enable_if_t<!st...
```

[↑ Back to docs](common_h_docs.md)

### `noexcept`

```

// visual studio up to 2013 does not support noexcept nor constexpr
#if defined(_MSC_VER) && (_MSC_VER < 1900)
```

[↑ Back to docs](common_h_docs.md)

### `non`

```
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONSTEXPR to avoid situations where
// a constexpr function in spdlog could end up calling a ...
```

[↑ Back to docs](common_h_docs.md)

### `nor`

```

// visual studio up to 2013 does not support noexcept nor constexpr
#if defined(_MSC_VER) && (_MSC_VER < 1900)
```

[↑ Back to docs](common_h_docs.md)

### `noreturn`

```

[[noreturn]] SPDLOG_API void throw_spdlog_ex(const std::string &msg, int last_errno);
[[noreturn]] SPDLOG_API void throw_spdlog_ex(std::string msg);
```

[↑ Back to docs](common_h_docs.md)

### `not`

```

// visual studio up to 2013 does not support noexcept nor constexpr
#if defined(_MSC_VER) && (_MSC_VER < 1900)
```

[↑ Back to docs](common_h_docs.md)

### `null_atomic_int`

```
#if defined(SPDLOG_NO_ATOMIC_LEVELS)
using level_t = details::null_atomic_int;
#else
```

[↑ Back to docs](common_h_docs.md)

### `null_mutex`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/tweakme.h>
```

[↑ Back to docs](common_h_docs.md)

### `nullptr`

```
    SPDLOG_CONSTEXPR bool empty() const SPDLOG_NOEXCEPT { return line <= 0; }
    const char *filename{nullptr};
    int line{0};
```

[↑ Back to docs](common_h_docs.md)


## O

### `occur`

```
using filename_t = std::wstring;
    // allow macro expansion to occur in SPDLOG_FILENAME_T
    #define SPDLOG_FILENAME_T_INNER(s) L##s
```

[↑ Back to docs](common_h_docs.md)

### `off`

```
    critical = SPDLOG_LEVEL_CRITICAL,
    off = SPDLOG_LEVEL_OFF,
    n_levels
```

[↑ Back to docs](common_h_docs.md)

### `older`

```
#if !defined(SPDLOG_USE_STD_FORMAT) && \
    FMT_VERSION >= 80000  // backward compatibility with fmt versions older than 8
    #define SPDLOG_FMT_RUN...
```

[↑ Back to docs](common_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](common_h_docs.md)

### `only`

```
// clang doesn't like SFINAE disabled constructor in std::is_convertible<> so have to repeat the
// condition from basic_format_string here, in additi...
```

[↑ Back to docs](common_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common_h_docs.md)

### `otherwise`

```

// If building with std::format, can just use constexpr, otherwise if building with fmt
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONS...
```

[↑ Back to docs](common_h_docs.md)

### `override`

```
    spdlog_ex(const std::string &msg, int last_errno);
    const char *what() const SPDLOG_NOEXCEPT override;

```

[↑ Back to docs](common_h_docs.md)


## P

### `Pattern`

```
//
// Pattern time - specific time getting to use for pattern_formatter.
// local time by default
```

[↑ Back to docs](common_h_docs.md)

### `pattern_formatter`

```
//
// Pattern time - specific time getting to use for pattern_formatter.
// local time by default
```

[↑ Back to docs](common_h_docs.md)

### `pattern_time_type`

```
//
enum class pattern_time_type {
    local,  // log localtime
```

[↑ Back to docs](common_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](common_h_docs.md)

### `pre`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](common_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](common_h_docs.md)

### `printf`

```
        do {                                               \
            printf("spdlog fatal error: %s\n", ex.what()); \
            std::abort();   ...
```

[↑ Back to docs](common_h_docs.md)

### `private`

```

private:
    std::string msg_;
```

[↑ Back to docs](common_h_docs.md)

### `public`

```
//
class SPDLOG_API spdlog_ex : public std::exception {
public:
```

[↑ Back to docs](common_h_docs.md)


## R

### `remove_cv`

```
template <class T>
using remove_cvref_t = typename std::remove_cv<typename std::remove_reference<T>::type>::type;

```

[↑ Back to docs](common_h_docs.md)

### `remove_cvref_t`

```
template <class T>
using remove_cvref_t = typename std::remove_cv<typename std::remove_reference<T>::type>::type;

```

[↑ Back to docs](common_h_docs.md)

### `remove_reference`

```
template <class T>
using remove_cvref_t = typename std::remove_cv<typename std::remove_reference<T>::type>::type;

```

[↑ Back to docs](common_h_docs.md)

### `repeat`

```

// clang doesn't like SFINAE disabled constructor in std::is_convertible<> so have to repeat the
// condition from basic_format_string here, in addit...
```

[↑ Back to docs](common_h_docs.md)

### `return`

```

[[noreturn]] SPDLOG_API void throw_spdlog_ex(const std::string &msg, int last_errno);
[[noreturn]] SPDLOG_API void throw_spdlog_ex(std::string msg);
```

[↑ Back to docs](common_h_docs.md)

### `runtime`

```
    FMT_VERSION >= 80000  // backward compatibility with fmt versions older than 8
    #define SPDLOG_FMT_RUNTIME(format_string) fmt::runtime(format_s...
```

[↑ Back to docs](common_h_docs.md)

### `runtime_format_string`

```
    #if FMT_VERSION >= 90101
using fmt_runtime_string = fmt::runtime_format_string<Char>;
    #else
```

[↑ Back to docs](common_h_docs.md)


## S

### `SFINAE`

```

// clang doesn't like SFINAE disabled constructor in std::is_convertible<> so have to repeat the
// condition from basic_format_string here, in addit...
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_ACTIVE_LEVEL`

```

#if !defined(SPDLOG_ACTIVE_LEVEL)
    #define SPDLOG_ACTIVE_LEVEL SPDLOG_LEVEL_INFO
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_API`

```
            #ifdef spdlog_EXPORTS
                #define SPDLOG_API __declspec(dllexport)
            #else  // !spdlog_EXPORTS
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_BUF_TO_STRING`

```
    #endif
    #define SPDLOG_BUF_TO_STRING(x) x
#else  // use fmt lib instead of std::format
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_CATCH_STD`

```
        } while (0)
    #define SPDLOG_CATCH_STD
#else
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_COMPILED_LIB`

```

#ifdef SPDLOG_COMPILED_LIB
    #undef SPDLOG_HEADER_ONLY
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_CONSTEXPR`

```
    #define SPDLOG_NOEXCEPT _NOEXCEPT
    #define SPDLOG_CONSTEXPR
#else
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_CONSTEXPR_FUNC`

```
// If building with std::format, can just use constexpr, otherwise if building with fmt
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONST...
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_DEPRECATED`

```
#if defined(__GNUC__) || defined(__clang__)
    #define SPDLOG_DEPRECATED __attribute__((deprecated))
#elif defined(_MSC_VER)
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_FILENAME_T`

```
using filename_t = std::wstring;
    // allow macro expansion to occur in SPDLOG_FILENAME_T
    #define SPDLOG_FILENAME_T_INNER(s) L##s
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_FILENAME_T_INNER`

```
    // allow macro expansion to occur in SPDLOG_FILENAME_T
    #define SPDLOG_FILENAME_T_INNER(s) L##s
    #define SPDLOG_FILENAME_T(s) SPDLOG_FILENAM...
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_FMT_RUNTIME`

```
    FMT_VERSION >= 80000  // backward compatibility with fmt versions older than 8
    #define SPDLOG_FMT_RUNTIME(format_string) fmt::runtime(format_s...
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_FMT_STRING`

```
    #define SPDLOG_FMT_RUNTIME(format_string) fmt::runtime(format_string)
    #define SPDLOG_FMT_STRING(format_string) FMT_STRING(format_string)
    #...
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_FUNCTION`

```

#ifndef SPDLOG_FUNCTION
    #define SPDLOG_FUNCTION static_cast<const char *>(__FUNCTION__)
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```
#ifdef SPDLOG_COMPILED_LIB
    #undef SPDLOG_HEADER_ONLY
    #if defined(SPDLOG_SHARED_LIB)
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_INLINE`

```
    #endif
    #define SPDLOG_INLINE
#else  // !defined(SPDLOG_COMPILED_LIB)
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_LEVEL_CRITICAL`

```
#define SPDLOG_LEVEL_ERROR 4
#define SPDLOG_LEVEL_CRITICAL 5
#define SPDLOG_LEVEL_OFF 6
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_LEVEL_DEBUG`

```
#define SPDLOG_LEVEL_TRACE 0
#define SPDLOG_LEVEL_DEBUG 1
#define SPDLOG_LEVEL_INFO 2
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_LEVEL_ERROR`

```
#define SPDLOG_LEVEL_WARN 3
#define SPDLOG_LEVEL_ERROR 4
#define SPDLOG_LEVEL_CRITICAL 5
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_LEVEL_INFO`

```
#define SPDLOG_LEVEL_DEBUG 1
#define SPDLOG_LEVEL_INFO 2
#define SPDLOG_LEVEL_WARN 3
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_LEVEL_NAMES`

```

#if !defined(SPDLOG_LEVEL_NAMES)
    #define SPDLOG_LEVEL_NAMES                                                                  \
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_LEVEL_NAME_CRITICAL`

```
#define SPDLOG_LEVEL_NAME_ERROR spdlog::string_view_t("error", 5)
#define SPDLOG_LEVEL_NAME_CRITICAL spdlog::string_view_t("critical", 8)
#define SPDL...
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_LEVEL_NAME_DEBUG`

```
#define SPDLOG_LEVEL_NAME_TRACE spdlog::string_view_t("trace", 5)
#define SPDLOG_LEVEL_NAME_DEBUG spdlog::string_view_t("debug", 5)
#define SPDLOG_LEV...
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_LEVEL_NAME_ERROR`

```
#define SPDLOG_LEVEL_NAME_WARNING spdlog::string_view_t("warning", 7)
#define SPDLOG_LEVEL_NAME_ERROR spdlog::string_view_t("error", 5)
#define SPDLOG...
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_LEVEL_NAME_INFO`

```
#define SPDLOG_LEVEL_NAME_DEBUG spdlog::string_view_t("debug", 5)
#define SPDLOG_LEVEL_NAME_INFO spdlog::string_view_t("info", 4)
#define SPDLOG_LEVEL...
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_LEVEL_NAME_OFF`

```
#define SPDLOG_LEVEL_NAME_CRITICAL spdlog::string_view_t("critical", 8)
#define SPDLOG_LEVEL_NAME_OFF spdlog::string_view_t("off", 3)

```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_LEVEL_NAME_TRACE`

```

#define SPDLOG_LEVEL_NAME_TRACE spdlog::string_view_t("trace", 5)
#define SPDLOG_LEVEL_NAME_DEBUG spdlog::string_view_t("debug", 5)
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_LEVEL_NAME_WARNING`

```
#define SPDLOG_LEVEL_NAME_INFO spdlog::string_view_t("info", 4)
#define SPDLOG_LEVEL_NAME_WARNING spdlog::string_view_t("warning", 7)
#define SPDLOG_L...
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_LEVEL_OFF`

```
#define SPDLOG_LEVEL_CRITICAL 5
#define SPDLOG_LEVEL_OFF 6

```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_LEVEL_TRACE`

```

#define SPDLOG_LEVEL_TRACE 0
#define SPDLOG_LEVEL_DEBUG 1
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_LEVEL_WARN`

```
#define SPDLOG_LEVEL_INFO 2
#define SPDLOG_LEVEL_WARN 3
#define SPDLOG_LEVEL_ERROR 4
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_NOEXCEPT`

```
#if defined(_MSC_VER) && (_MSC_VER < 1900)
    #define SPDLOG_NOEXCEPT _NOEXCEPT
    #define SPDLOG_CONSTEXPR
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_NO_ATOMIC_LEVELS`

```

#if defined(SPDLOG_NO_ATOMIC_LEVELS)
using level_t = details::null_atomic_int;
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_NO_EXCEPTIONS`

```

#ifdef SPDLOG_NO_EXCEPTIONS
    #define SPDLOG_TRY
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_NO_TLS`

```
// disable thread local on msvc 2013
#ifndef SPDLOG_NO_TLS
    #if (defined(_MSC_VER) && (_MSC_VER < 1900)) || defined(__cplusplus_winrt)
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_SHARED_LIB`

```
    #undef SPDLOG_HEADER_ONLY
    #if defined(SPDLOG_SHARED_LIB)
        #if defined(_WIN32)
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_SHORT_LEVEL_NAMES`

```

#if !defined(SPDLOG_SHORT_LEVEL_NAMES)

```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_THROW`

```
    #define SPDLOG_TRY
    #define SPDLOG_THROW(ex)                               \
        do {                                               \
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_TRY`

```
#ifdef SPDLOG_NO_EXCEPTIONS
    #define SPDLOG_TRY
    #define SPDLOG_THROW(ex)                               \
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_USE_STD_FORMAT`

```

#ifdef SPDLOG_USE_STD_FORMAT
    #include <version>
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_WCHAR_FILENAMES`

```
    #define SPDLOG_FMT_STRING(format_string) FMT_STRING(format_string)
    #if defined(SPDLOG_WCHAR_FILENAMES) || defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT...
```

[↑ Back to docs](common_h_docs.md)

### `SPDLOG_WCHAR_TO_UTF8_SUPPORT`

```
    #define SPDLOG_FMT_STRING(format_string) FMT_STRING(format_string)
    #if defined(SPDLOG_WCHAR_FILENAMES) || defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT...
```

[↑ Back to docs](common_h_docs.md)

### `same`

```
// If building with std::format, can just use constexpr, otherwise if building with fmt
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONST...
```

[↑ Back to docs](common_h_docs.md)

### `see`

```

// to avoid useless casts (see https://github.com/nlohmann/json/issues/2893#issuecomment-889152324)
template <typename T, typename U, enable_if_t<!st...
```

[↑ Back to docs](common_h_docs.md)

### `set`

```
// If building with std::format, can just use constexpr, otherwise if building with fmt
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONST...
```

[↑ Back to docs](common_h_docs.md)

### `shared_ptr`

```
using log_clock = std::chrono::system_clock;
using sink_ptr = std::shared_ptr<sinks::sink>;
using sinks_init_list = std::initializer_list<sink_ptr>;
```

[↑ Back to docs](common_h_docs.md)

### `should`

```
// depending on the compiler
// If fmt determines it can't use constexpr, we should inline the function instead
#ifdef SPDLOG_USE_STD_FORMAT
```

[↑ Back to docs](common_h_docs.md)

### `sink`

```

namespace sinks {
class sink;
```

[↑ Back to docs](common_h_docs.md)

### `sink_ptr`

```
using log_clock = std::chrono::system_clock;
using sink_ptr = std::shared_ptr<sinks::sink>;
using sinks_init_list = std::initializer_list<sink_ptr>;
```

[↑ Back to docs](common_h_docs.md)

### `sinks`

```

namespace sinks {
class sink;
```

[↑ Back to docs](common_h_docs.md)

### `sinks_init_list`

```
using sink_ptr = std::shared_ptr<sinks::sink>;
using sinks_init_list = std::initializer_list<sink_ptr>;
using err_handler = std::function<void(const s...
```

[↑ Back to docs](common_h_docs.md)

### `situations`

```
// If building with std::format, can just use constexpr, otherwise if building with fmt
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONST...
```

[↑ Back to docs](common_h_docs.md)

### `size`

```
    SPDLOG_NOEXCEPT {
    return spdlog::string_view_t{buf.data(), buf.size()};
}
```

[↑ Back to docs](common_h_docs.md)

### `source_loc`

```

struct source_loc {
    SPDLOG_CONSTEXPR source_loc() = default;
```

[↑ Back to docs](common_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](common_h_docs.md)

### `spdlog_ex`

```
//
class SPDLOG_API spdlog_ex : public std::exception {
public:
```

[↑ Back to docs](common_h_docs.md)

### `specific`

```
//
// Pattern time - specific time getting to use for pattern_formatter.
// local time by default
```

[↑ Back to docs](common_h_docs.md)

### `static_assert`

```
std::unique_ptr<T> make_unique(Args &&...args) {
    static_assert(!std::is_array<T>::value, "arrays not supported");
    return std::unique_ptr<T>(ne...
```

[↑ Back to docs](common_h_docs.md)

### `static_cast`

```
#ifndef SPDLOG_FUNCTION
    #define SPDLOG_FUNCTION static_cast<const char *>(__FUNCTION__)
#endif
```

[↑ Back to docs](common_h_docs.md)

### `std`

```
#include <chrono>
#include <cstdio>
#include <exception>
```

[↑ Back to docs](common_h_docs.md)

### `str`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common_h_docs.md)

### `string`

```
#include <memory>
#include <string>
#include <type_traits>
```

[↑ Back to docs](common_h_docs.md)

### `string_view`

```
    #else
        #include <string_view>
    #endif
```

[↑ Back to docs](common_h_docs.md)

### `string_view_t`

```

using string_view_t = std::string_view;
using memory_buf_t = std::string;
```

[↑ Back to docs](common_h_docs.md)

### `struct`

```
template <class T, class Char = char>
struct is_convertible_to_basic_format_string
    : std::integral_constant<bool, std::is_convertible<T, std::basi...
```

[↑ Back to docs](common_h_docs.md)

### `studio`

```

// visual studio up to 2013 does not support noexcept nor constexpr
#if defined(_MSC_VER) && (_MSC_VER < 1900)
```

[↑ Back to docs](common_h_docs.md)

### `support`

```

// visual studio up to 2013 does not support noexcept nor constexpr
#if defined(_MSC_VER) && (_MSC_VER < 1900)
```

[↑ Back to docs](common_h_docs.md)

### `supported`

```
    #ifndef _WIN32
        #error SPDLOG_WCHAR_TO_UTF8_SUPPORT only supported on windows
    #endif  // _WIN32
```

[↑ Back to docs](common_h_docs.md)

### `system_clock`

```

using log_clock = std::chrono::system_clock;
using sink_ptr = std::shared_ptr<sinks::sink>;
```

[↑ Back to docs](common_h_docs.md)


## T

### `T`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common_h_docs.md)

### `template`

```

template <typename... Args>
    #if __cpp_lib_format >= 202207L
```

[↑ Back to docs](common_h_docs.md)

### `than`

```
#if !defined(SPDLOG_USE_STD_FORMAT) && \
    FMT_VERSION >= 80000  // backward compatibility with fmt versions older than 8
    #define SPDLOG_FMT_RUN...
```

[↑ Back to docs](common_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common_h_docs.md)

### `thread`

```

// disable thread local on msvc 2013
#ifndef SPDLOG_NO_TLS
```

[↑ Back to docs](common_h_docs.md)

### `throw`

```
    #define SPDLOG_TRY try
    #define SPDLOG_THROW(ex) throw(ex)
    #define SPDLOG_CATCH_STD             \
```

[↑ Back to docs](common_h_docs.md)

### `throw_spdlog_ex`

```

[[noreturn]] SPDLOG_API void throw_spdlog_ex(const std::string &msg, int last_errno);
[[noreturn]] SPDLOG_API void throw_spdlog_ex(std::string msg);
```

[↑ Back to docs](common_h_docs.md)

### `time`

```
    FMT_VERSION >= 80000  // backward compatibility with fmt versions older than 8
    #define SPDLOG_FMT_RUNTIME(format_string) fmt::runtime(format_s...
```

[↑ Back to docs](common_h_docs.md)

### `to_short_c_str`

```
SPDLOG_API const string_view_t &to_string_view(spdlog::level::level_enum l) SPDLOG_NOEXCEPT;
SPDLOG_API const char *to_short_c_str(spdlog::level::leve...
```

[↑ Back to docs](common_h_docs.md)

### `to_string`

```
    #endif
    #define SPDLOG_BUF_TO_STRING(x) fmt::to_string(x)
#endif
```

[↑ Back to docs](common_h_docs.md)

### `to_string_view`

```

SPDLOG_API const string_view_t &to_string_view(spdlog::level::level_enum l) SPDLOG_NOEXCEPT;
SPDLOG_API const char *to_short_c_str(spdlog::level::lev...
```

[↑ Back to docs](common_h_docs.md)

### `trace`

```
enum level_enum : int {
    trace = SPDLOG_LEVEL_TRACE,
    debug = SPDLOG_LEVEL_DEBUG,
```

[↑ Back to docs](common_h_docs.md)

### `try`

```
#else
    #define SPDLOG_TRY try
    #define SPDLOG_THROW(ex) throw(ex)
```

[↑ Back to docs](common_h_docs.md)

### `tweakme`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/tweakme.h>

```

[↑ Back to docs](common_h_docs.md)

### `type`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](common_h_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](common_h_docs.md)

### `typename`

```

template <typename... Args>
    #if __cpp_lib_format >= 202207L
```

[↑ Back to docs](common_h_docs.md)


## U

### `undef`

```
#ifdef SPDLOG_COMPILED_LIB
    #undef SPDLOG_HEADER_ONLY
    #if defined(SPDLOG_SHARED_LIB)
```

[↑ Back to docs](common_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common_h_docs.md)

### `unique_ptr`

```
template <typename T, typename... Args>
std::unique_ptr<T> make_unique(Args &&...args) {
    static_assert(!std::is_array<T>::value, "arrays not suppo...
```

[↑ Back to docs](common_h_docs.md)

### `use`

```

// If building with std::format, can just use constexpr, otherwise if building with fmt
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONS...
```

[↑ Back to docs](common_h_docs.md)

### `used`

```
//
// Color mode used by sinks with color support.
//
```

[↑ Back to docs](common_h_docs.md)

### `useless`

```

// to avoid useless casts (see https://github.com/nlohmann/json/issues/2893#issuecomment-889152324)
template <typename T, typename U, enable_if_t<!st...
```

[↑ Back to docs](common_h_docs.md)

### `using`

```
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILENAMES)
using filename_t = std::wstring;
    // allow macro expansion to occur in SPDLOG_FILENAME_T
```

[↑ Back to docs](common_h_docs.md)

### `utc`

```
    local,  // log localtime
    utc     // log utc
};
```

[↑ Back to docs](common_h_docs.md)


## V

### `value`

```
struct is_convertible_to_basic_format_string
    : std::integral_constant<bool, std::is_convertible<T, std::basic_string_view<Char>>::value> {};

```

[↑ Back to docs](common_h_docs.md)

### `version`

```
#ifdef SPDLOG_USE_STD_FORMAT
    #include <version>
    #if __cpp_lib_format >= 202207L
```

[↑ Back to docs](common_h_docs.md)

### `versions`

```
#if !defined(SPDLOG_USE_STD_FORMAT) && \
    FMT_VERSION >= 80000  // backward compatibility with fmt versions older than 8
    #define SPDLOG_FMT_RUN...
```

[↑ Back to docs](common_h_docs.md)

### `visibility`

```
        #else  // !defined(_WIN32)
            #define SPDLOG_API __attribute__((visibility("default")))
        #endif
```

[↑ Back to docs](common_h_docs.md)

### `visual`

```

// visual studio up to 2013 does not support noexcept nor constexpr
#if defined(_MSC_VER) && (_MSC_VER < 1900)
```

[↑ Back to docs](common_h_docs.md)

### `void`

```
// If building with std::format, can just use constexpr, otherwise if building with fmt
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONST...
```

[↑ Back to docs](common_h_docs.md)


## W

### `warn`

```
    info = SPDLOG_LEVEL_INFO,
    warn = SPDLOG_LEVEL_WARN,
    err = SPDLOG_LEVEL_ERROR,
```

[↑ Back to docs](common_h_docs.md)

### `warning`

```
#define SPDLOG_LEVEL_NAME_INFO spdlog::string_view_t("info", 4)
#define SPDLOG_LEVEL_NAME_WARNING spdlog::string_view_t("warning", 7)
#define SPDLOG_L...
```

[↑ Back to docs](common_h_docs.md)

### `wchar_t`

```
    #if defined(SPDLOG_WCHAR_FILENAMES) || defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
using wstring_view_t = fmt::basic_string_view<wchar_t>;
using wmemory...
```

[↑ Back to docs](common_h_docs.md)

### `wformat_string`

```
        #if __cpp_lib_format >= 202207L
using wformat_string_t = std::wformat_string<Args...>;
        #else
```

[↑ Back to docs](common_h_docs.md)

### `wformat_string_t`

```
        #if __cpp_lib_format >= 202207L
using wformat_string_t = std::wformat_string<Args...>;
        #else
```

[↑ Back to docs](common_h_docs.md)

### `what`

```
        do {                                               \
            printf("spdlog fatal error: %s\n", ex.what()); \
            std::abort();   ...
```

[↑ Back to docs](common_h_docs.md)

### `where`

```
// If building with std::format, can just use constexpr, otherwise if building with fmt
// SPDLOG_CONSTEXPR_FUNC needs to be set the same as FMT_CONST...
```

[↑ Back to docs](common_h_docs.md)

### `while`

```
            std::abort();                                  \
        } while (0)
    #define SPDLOG_CATCH_STD
```

[↑ Back to docs](common_h_docs.md)

### `windows`

```
    #ifndef _WIN32
        #error SPDLOG_WCHAR_TO_UTF8_SUPPORT only supported on windows
    #endif  // _WIN32
```

[↑ Back to docs](common_h_docs.md)

### `with`

```
#if !defined(SPDLOG_USE_STD_FORMAT) && \
    FMT_VERSION >= 80000  // backward compatibility with fmt versions older than 8
    #define SPDLOG_FMT_RUN...
```

[↑ Back to docs](common_h_docs.md)

### `wmemory_buf_t`

```
using wstring_view_t = std::wstring_view;
using wmemory_buf_t = std::wstring;

```

[↑ Back to docs](common_h_docs.md)

### `wstring`

```
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILENAMES)
using filename_t = std::wstring;
    // allow macro expansion to occur in SPDLOG_FILENAME_T
```

[↑ Back to docs](common_h_docs.md)

### `wstring_view`

```
    #if defined(SPDLOG_WCHAR_FILENAMES) || defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
using wstring_view_t = std::wstring_view;
using wmemory_buf_t = std::...
```

[↑ Back to docs](common_h_docs.md)

### `wstring_view_t`

```
    #if defined(SPDLOG_WCHAR_FILENAMES) || defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
using wstring_view_t = std::wstring_view;
using wmemory_buf_t = std::...
```

[↑ Back to docs](common_h_docs.md)


## X

### `xchar`

```
    #if defined(SPDLOG_WCHAR_FILENAMES) || defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT)
        #include <spdlog/fmt/xchar.h>
    #endif
```

[↑ Back to docs](common_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
