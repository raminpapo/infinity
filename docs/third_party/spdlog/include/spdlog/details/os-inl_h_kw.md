# Keywords Index: os-inl.h

**Source:** `third_party/spdlog/include/spdlog/details/os-inl.h`
**Total Keywords:** 473

---


## A

### `AIX`

```

    #elif defined(_AIX)
        #include <pthread.h>  // for pthread_getthrds_np
```

[↑ Back to docs](os-inl_h_docs.md)

### `Apple`

```
    // There is no pthread_threadid_np prior to Mac OS X 10.6, and it is not supported on any PPC,
    // including 10.6.8 Rosetta. __POWERPC__ is App...
```

[↑ Back to docs](os-inl_h_docs.md)

### `AvailabilityMacros`

```
#if defined __APPLE__
    #include <AvailabilityMacros.h>
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `abc`

```
// Return directory name from given path or empty string
// "abc/file" => "abc"
// "abc/" => "abc"
```

[↑ Back to docs](os-inl_h_docs.md)

### `about`

```
#ifdef _MSC_VER
    // avoid warning about unreachable statement at the end of filesize()
    #pragma warning(push)
```

[↑ Back to docs](os-inl_h_docs.md)

### `according`

```

// Return file size according to open FILE* object
SPDLOG_INLINE size_t filesize(FILE *f) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `add`

```
#ifdef _WIN32
        // if subdir is just a drive letter, add a slash e.g. "c:"=>"c:\",
        // otherwise path_exists(subdir) returns false (issue...
```

[↑ Back to docs](os-inl_h_docs.md)

### `agauniyal`

```
// Determine if the terminal supports colors
// Based on: https://github.com/agauniyal/rang/
SPDLOG_INLINE bool is_color_terminal() SPDLOG_NOEXCEPT {
```

[↑ Back to docs](os-inl_h_docs.md)

### `alacritty`

```
            {"ansi", "color", "console", "cygwin", "gnome", "konsole", "kterm", "linux", "msys",
             "putty", "rxvt", "screen", "vt100", "xte...
```

[↑ Back to docs](os-inl_h_docs.md)

### `algorithm`

```

#include <algorithm>
#include <array>
```

[↑ Back to docs](os-inl_h_docs.md)

### `all`

```
    #ifdef __linux__
        #include <sys/syscall.h>  //Use gettid() syscall under linux to get thread id

```

[↑ Back to docs](os-inl_h_docs.md)

### `allocate`

```

    // find the size to allocate for the result buffer
    int result_size = ::MultiByteToWideChar(CP_UTF8, 0, str.data(), str_size, NULL, 0);
```

[↑ Back to docs](os-inl_h_docs.md)

### `already`

```
// create the given directory - and all directories leading to it
// return true on success or if the directory already exists
SPDLOG_INLINE bool crea...
```

[↑ Back to docs](os-inl_h_docs.md)

### `and`

```
    #include <fileapi.h>  // for FlushFileBuffers
    #include <io.h>       // for _get_osfhandle, _isatty, _fileno
    #include <process.h>  // for _...
```

[↑ Back to docs](os-inl_h_docs.md)

### `ansi`

```
        static constexpr std::array<const char *, 16> terms = {
            {"ansi", "color", "console", "cygwin", "gnome", "konsole", "kterm", "linux...
```

[↑ Back to docs](os-inl_h_docs.md)

### `any`

```
    uint64_t tid;
    // There is no pthread_threadid_np prior to Mac OS X 10.6, and it is not supported on any PPC,
    // including 10.6.8 Rosetta. ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `any_of`

```

        return std::any_of(terms.begin(), terms.end(), [&](const char *term) {
            return std::strstr(env_term_p, term) != nullptr;
```

[↑ Back to docs](os-inl_h_docs.md)

### `array`

```
#include <algorithm>
#include <array>
#include <chrono>
```

[↑ Back to docs](os-inl_h_docs.md)

### `assert`

```
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)
        #include <cassert>
        #include <limits>
```

[↑ Back to docs](os-inl_h_docs.md)

### `attached`

```

// Determine if the terminal attached
// Source: https://github.com/agauniyal/rang/
```

[↑ Back to docs](os-inl_h_docs.md)

### `auto`

```
    if (*fp != nullptr) {
        auto file_handle = reinterpret_cast<HANDLE>(_get_osfhandle(::_fileno(*fp)));
        if (!::SetHandleInformation(fil...
```

[↑ Back to docs](os-inl_h_docs.md)

### `avoid`

```
#ifdef _MSC_VER
    // avoid warning about unreachable statement at the end of filesize()
    #pragma warning(push)
```

[↑ Back to docs](os-inl_h_docs.md)


## B

### `BSD`

```

    #elif defined(__DragonFly__) || defined(__FreeBSD__)
        #include <pthread_np.h>  // for pthread_getthreadid_np
```

[↑ Back to docs](os-inl_h_docs.md)

### `Based`

```
// Determine if the terminal supports colors
// Based on: https://github.com/agauniyal/rang/
SPDLOG_INLINE bool is_color_terminal() SPDLOG_NOEXCEPT {
```

[↑ Back to docs](os-inl_h_docs.md)

### `Bias`

```

    int offset = -tzinfo.Bias;
    if (tm.tm_isdst) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `because`

```
// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
// under VS 2013)
```

[↑ Back to docs](os-inl_h_docs.md)

### `before`

```
#else  // unix
    // OpenBSD and AIX doesn't compile with :: before the fileno(..)
    #if defined(__OpenBSD__) || defined(_AIX)
```

[↑ Back to docs](os-inl_h_docs.md)

### `begin`

```

        return std::any_of(terms.begin(), terms.end(), [&](const char *term) {
            return std::strstr(env_term_p, term) != nullptr;
```

[↑ Back to docs](os-inl_h_docs.md)

### `big`

```
    if (wstr.size() > static_cast<size_t>((std::numeric_limits<int>::max)()) / 4 - 1) {
        throw_spdlog_ex("UTF-16 string is too big to be conver...
```

[↑ Back to docs](os-inl_h_docs.md)

### `bits`

```
    int fd = ::_fileno(f);
    #if defined(_WIN64)  // 64 bits
    __int64 ret = ::_filelengthi64(fd);
```

[↑ Back to docs](os-inl_h_docs.md)

### `bool`

```
// fopen_s on non windows for writing
SPDLOG_INLINE bool fopen_s(FILE **fp, const filename_t &filename, const filename_t &mode) {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `buf`

```
#ifdef _WIN32
    struct _stat buffer;
    #ifdef SPDLOG_WCHAR_FILENAMES
```

[↑ Back to docs](os-inl_h_docs.md)

### `buffer`

```
#ifdef _WIN32
    struct _stat buffer;
    #ifdef SPDLOG_WCHAR_FILENAMES
```

[↑ Back to docs](os-inl_h_docs.md)

### `but`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](os-inl_h_docs.md)


## C

### `CLOCK_REALTIME_COARSE`

```
    timespec ts;
    ::clock_gettime(CLOCK_REALTIME_COARSE, &ts);
    return std::chrono::time_point<log_clock, typename log_clock::duration>(
```

[↑ Back to docs](os-inl_h_docs.md)

### `COLORTERM`

```
    static const bool result = []() {
        const char *env_colorterm_p = std::getenv("COLORTERM");
        if (env_colorterm_p != nullptr) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `CP_UTF8`

```
        result_size =
            ::WideCharToMultiByte(CP_UTF8, 0, wstr.data(), wstr_size, NULL, 0, NULL, NULL);
    }
```

[↑ Back to docs](os-inl_h_docs.md)

### `Clang`

```

#ifndef __has_feature           // Clang - feature checking macros.
    #define __has_feature(x) 0  // Compatibility with non-clang compilers.
```

[↑ Back to docs](os-inl_h_docs.md)

### `Compatibility`

```
#ifndef __has_feature           // Clang - feature checking macros.
    #define __has_feature(x) 0  // Compatibility with non-clang compilers.
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](os-inl_h_docs.md)

### `c_str`

```
    #ifdef SPDLOG_WCHAR_FILENAMES
    *fp = ::_wfsopen((filename.c_str()), mode.c_str(), _SH_DENYNO);
    #else
```

[↑ Back to docs](os-inl_h_docs.md)

### `cache`

```
    return _thread_id();
#else  // cache thread id in tls
    static thread_local const size_t tid = _thread_id();
```

[↑ Back to docs](os-inl_h_docs.md)

### `calculate_gmt_offset`

```
    struct helper {
        static long int calculate_gmt_offset(const std::tm &localtm = details::os::localtime(),
                                  ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `call`

```
    #ifdef __linux__
        #include <sys/syscall.h>  //Use gettid() syscall under linux to get thread id

```

[↑ Back to docs](os-inl_h_docs.md)

### `capacity`

```

    int result_size = static_cast<int>(target.capacity());
    if ((wstr_size + 1) * 4 > result_size) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `cassert`

```
    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)
        #include <cassert>
        #include <limits>
```

[↑ Back to docs](os-inl_h_docs.md)

### `changes`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os-inl_h_docs.md)

### `char`

```

// wchar support for windows file names (SPDLOG_WCHAR_FILENAMES must be defined)
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILENAMES)
```

[↑ Back to docs](os-inl_h_docs.md)

### `checking`

```

#ifndef __has_feature           // Clang - feature checking macros.
    #define __has_feature(x) 0  // Compatibility with non-clang compilers.
```

[↑ Back to docs](os-inl_h_docs.md)

### `chrono`

```
#include <array>
#include <chrono>
#include <cstdio>
```

[↑ Back to docs](os-inl_h_docs.md)

### `clang`

```
#ifndef __has_feature           // Clang - feature checking macros.
    #define __has_feature(x) 0  // Compatibility with non-clang compilers.
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `clock`

```

SPDLOG_INLINE spdlog::log_clock::time_point now() SPDLOG_NOEXCEPT {
#if defined __linux__ && defined SPDLOG_CLOCK_COARSE
```

[↑ Back to docs](os-inl_h_docs.md)

### `clock_gettime`

```
    timespec ts;
    ::clock_gettime(CLOCK_REALTIME_COARSE, &ts);
    return std::chrono::time_point<log_clock, typename log_clock::duration>(
```

[↑ Back to docs](os-inl_h_docs.md)

### `close`

```
        if (!::SetHandleInformation(file_handle, HANDLE_FLAG_INHERIT, 0)) {
            ::fclose(*fp);
            *fp = nullptr;
```

[↑ Back to docs](os-inl_h_docs.md)

### `color`

```

// Determine if the terminal supports colors
// Based on: https://github.com/agauniyal/rang/
```

[↑ Back to docs](os-inl_h_docs.md)

### `colors`

```

// Determine if the terminal supports colors
// Based on: https://github.com/agauniyal/rang/
```

[↑ Back to docs](os-inl_h_docs.md)

### `com`

```

#include <spdlog/common.h>

```

[↑ Back to docs](os-inl_h_docs.md)

### `common`

```

#include <spdlog/common.h>

```

[↑ Back to docs](os-inl_h_docs.md)

### `compile`

```
#ifndef __has_feature           // Clang - feature checking macros.
    #define __has_feature(x) 0  // Compatibility with non-clang compilers.
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `compilers`

```
#ifndef __has_feature           // Clang - feature checking macros.
    #define __has_feature(x) 0  // Compatibility with non-clang compilers.
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `conditional_static_cast`

```
#ifdef _WIN32
    return conditional_static_cast<int>(::GetCurrentProcessId());
#else
```

[↑ Back to docs](os-inl_h_docs.md)

### `console`

```
        static constexpr std::array<const char *, 16> terms = {
            {"ansi", "color", "console", "cygwin", "gnome", "konsole", "kterm", "linux...
```

[↑ Back to docs](os-inl_h_docs.md)

### `const`

```
}
SPDLOG_INLINE std::tm localtime(const std::time_t &time_tt) SPDLOG_NOEXCEPT {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `constexpr`

```

        static constexpr std::array<const char *, 16> terms = {
            {"ansi", "color", "console", "cygwin", "gnome", "konsole", "kterm", "linu...
```

[↑ Back to docs](os-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](os-inl_h_docs.md)

### `converted`

```
    if (wstr.size() > static_cast<size_t>((std::numeric_limits<int>::max)()) / 4 - 1) {
        throw_spdlog_ex("UTF-16 string is too big to be conver...
```

[↑ Back to docs](os-inl_h_docs.md)

### `create`

```

// create the given directory - and all directories leading to it
// return true on success or if the directory already exists
```

[↑ Back to docs](os-inl_h_docs.md)

### `create_dir`

```
// return true on success or if the directory already exists
SPDLOG_INLINE bool create_dir(const filename_t &path) {
    if (path_exists(path)) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `creating`

```
        if (!subdir.empty() && !path_exists(subdir) && !mkdir_(subdir)) {
            return false;  // return error if failed creating dir
        }
```

[↑ Back to docs](os-inl_h_docs.md)

### `cstdio`

```
#include <chrono>
#include <cstdio>
#include <cstdlib>
```

[↑ Back to docs](os-inl_h_docs.md)

### `cstdlib`

```
#include <cstdio>
#include <cstdlib>
#include <cstring>
```

[↑ Back to docs](os-inl_h_docs.md)

### `cstring`

```
#include <cstdlib>
#include <cstring>
#include <ctime>
```

[↑ Back to docs](os-inl_h_docs.md)

### `ctime`

```
#include <cstring>
#include <ctime>
#include <string>
```

[↑ Back to docs](os-inl_h_docs.md)

### `current`

```

// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
```

[↑ Back to docs](os-inl_h_docs.md)

### `cygwin`

```
    #endif
    // 64 bits(but not in osx, linux/musl or cygwin, where fstat64 is deprecated)
    #if ((defined(__linux__) && defined(__GLIBC__)) || de...
```

[↑ Back to docs](os-inl_h_docs.md)


## D

### `DYNAMIC_TIME_ZONE_INFORMATION`

```
    #else
    DYNAMIC_TIME_ZONE_INFORMATION tzinfo;
    auto rv = ::GetDynamicTimeZoneInformation(&tzinfo);
```

[↑ Back to docs](os-inl_h_docs.md)

### `DaylightBias`

```
    if (tm.tm_isdst) {
        offset -= tzinfo.DaylightBias;
    } else {
```

[↑ Back to docs](os-inl_h_docs.md)

### `Default`

```
    return static_cast<size_t>(tid);
#else  // Default to standard C++11 (other Unix)
    return static_cast<size_t>(std::hash<std::thread::id>()(std:...
```

[↑ Back to docs](os-inl_h_docs.md)

### `Determine`

```

// Determine if the terminal supports colors
// Based on: https://github.com/agauniyal/rang/
```

[↑ Back to docs](os-inl_h_docs.md)

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os-inl_h_docs.md)

### `data`

```
        result_size =
            ::WideCharToMultiByte(CP_UTF8, 0, wstr.data(), wstr_size, NULL, 0, NULL, NULL);
    }
```

[↑ Back to docs](os-inl_h_docs.md)

### `day`

```

            long int days = (
                // difference in day of year
```

[↑ Back to docs](os-inl_h_docs.md)

### `days`

```

            long int days = (
                // difference in day of year
```

[↑ Back to docs](os-inl_h_docs.md)

### `define`

```

    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)
        #include <cassert>
```

[↑ Back to docs](os-inl_h_docs.md)

### `defined`

```

    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)
        #include <cassert>
```

[↑ Back to docs](os-inl_h_docs.md)

### `deprecated`

```
    #endif
    // 64 bits(but not in osx, linux/musl or cygwin, where fstat64 is deprecated)
    #if ((defined(__linux__) && defined(__GLIBC__)) || de...
```

[↑ Back to docs](os-inl_h_docs.md)

### `details`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/os.h>
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `difference`

```
            long int days = (
                // difference in day of year
                localtm.tm_yday -
```

[↑ Back to docs](os-inl_h_docs.md)

### `dir`

```

    #include <direct.h>  // for _mkdir/_wmkdir

```

[↑ Back to docs](os-inl_h_docs.md)

### `dir_name`

```
// "abc///" => "abc//"
SPDLOG_INLINE filename_t dir_name(const filename_t &path) {
    auto pos = path.find_last_of(folder_seps_filename);
```

[↑ Back to docs](os-inl_h_docs.md)

### `direct`

```

    #include <direct.h>  // for _mkdir/_wmkdir

```

[↑ Back to docs](os-inl_h_docs.md)

### `directories`

```

// create the given directory - and all directories leading to it
// return true on success or if the directory already exists
```

[↑ Back to docs](os-inl_h_docs.md)

### `directory`

```

// Return true if path exists (file or directory)
SPDLOG_INLINE bool path_exists(const filename_t &filename) SPDLOG_NOEXCEPT {
```

[↑ Back to docs](os-inl_h_docs.md)

### `disable`

```
    #pragma warning(push)
    #pragma warning(disable : 4702)
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `doesn`

```
#else  // unix
    // OpenBSD and AIX doesn't compile with :: before the fileno(..)
    #if defined(__OpenBSD__) || defined(_AIX)
```

[↑ Back to docs](os-inl_h_docs.md)

### `drive`

```
#ifdef _WIN32
        // if subdir is just a drive letter, add a slash e.g. "c:"=>"c:\",
        // otherwise path_exists(subdir) returns false (issue...
```

[↑ Back to docs](os-inl_h_docs.md)

### `duration`

```
    ::clock_gettime(CLOCK_REALTIME_COARSE, &ts);
    return std::chrono::time_point<log_clock, typename log_clock::duration>(
        std::chrono::dur...
```

[↑ Back to docs](os-inl_h_docs.md)

### `duration_cast`

```
    return std::chrono::time_point<log_clock, typename log_clock::duration>(
        std::chrono::duration_cast<typename log_clock::duration>(
       ...
```

[↑ Back to docs](os-inl_h_docs.md)


## E

### `elif`

```

    #elif defined(_AIX)
        #include <pthread.h>  // for pthread_getthrds_np
```

[↑ Back to docs](os-inl_h_docs.md)

### `else`

```

#else  // unix

```

[↑ Back to docs](os-inl_h_docs.md)

### `empty`

```

    if (path.empty()) {
        return false;
```

[↑ Back to docs](os-inl_h_docs.md)

### `encompassing`

```
    // There is no pthread_threadid_np prior to Mac OS X 10.6, and it is not supported on any PPC,
    // including 10.6.8 Rosetta. __POWERPC__ is App...
```

[↑ Back to docs](os-inl_h_docs.md)

### `end`

```
    #include <spdlog/details/os.h>
#endif

```

[↑ Back to docs](os-inl_h_docs.md)

### `endif`

```
    #include <spdlog/details/os.h>
#endif

```

[↑ Back to docs](os-inl_h_docs.md)

### `entire`

```
        auto token_pos = path.find_first_of(folder_seps_filename, search_offset);
        // treat the entire path as a folder if no folder separator ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `env_colorterm_p`

```
    static const bool result = []() {
        const char *env_colorterm_p = std::getenv("COLORTERM");
        if (env_colorterm_p != nullptr) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `env_term_p`

```

        const char *env_term_p = std::getenv("TERM");
        if (env_term_p == nullptr) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `errno`

```
#endif
    throw_spdlog_ex("Failed getting file size from fd", errno);
    return 0;  // will not be reached.
```

[↑ Back to docs](os-inl_h_docs.md)

### `error`

```
    throw_spdlog_ex(
        fmt_lib::format("WideCharToMultiByte failed. Last error: {}", ::GetLastError()));
}
```

[↑ Back to docs](os-inl_h_docs.md)

### `especially`

```
// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
// under VS 2013)
```

[↑ Back to docs](os-inl_h_docs.md)

### `exists`

```

SPDLOG_INLINE int remove_if_exists(const filename_t &filename) SPDLOG_NOEXCEPT {
    return path_exists(filename) ? remove(filename) : 0;
```

[↑ Back to docs](os-inl_h_docs.md)

### `extension`

```
         (!defined(_POSIX_VERSION) || (_POSIX_VERSION < 202405L)))
    // 'tm_gmtoff' field is BSD extension and it's missing on SunOS/Solaris
    str...
```

[↑ Back to docs](os-inl_h_docs.md)


## F

### `FILE`

```

    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)
        #include <cassert>
```

[↑ Back to docs](os-inl_h_docs.md)

### `Failed`

```
    if (f == nullptr) {
        throw_spdlog_ex("Failed getting file size. fd is null");
    }
```

[↑ Back to docs](os-inl_h_docs.md)

### `FlushFileBuffers`

```
    #include <spdlog/details/windows_include.h>
    #include <fileapi.h>  // for FlushFileBuffers
    #include <io.h>       // for _get_osfhandle, _is...
```

[↑ Back to docs](os-inl_h_docs.md)

### `failed`

```
    throw_spdlog_ex(
        fmt_lib::format("WideCharToMultiByte failed. Last error: {}", ::GetLastError()));
}
```

[↑ Back to docs](os-inl_h_docs.md)

### `failure`

```

// Return utc offset in minutes or throw spdlog_ex on failure
SPDLOG_INLINE int utc_minutes_offset(const std::tm &tm) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `false`

```
        if (env_term_p == nullptr) {
            return false;
        }
```

[↑ Back to docs](os-inl_h_docs.md)

### `fclose`

```
        if (!::SetHandleInformation(file_handle, HANDLE_FLAG_INHERIT, 0)) {
            ::fclose(*fp);
            *fp = nullptr;
```

[↑ Back to docs](os-inl_h_docs.md)

### `fcntl`

```

    #include <fcntl.h>
    #include <unistd.h>
```

[↑ Back to docs](os-inl_h_docs.md)

### `fdopen`

```
    }
    *fp = ::fdopen(fd, mode.c_str());
    if (*fp == nullptr) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `feature`

```

#ifndef __has_feature           // Clang - feature checking macros.
    #define __has_feature(x) 0  // Compatibility with non-clang compilers.
```

[↑ Back to docs](os-inl_h_docs.md)

### `field`

```
         (!defined(_POSIX_VERSION) || (_POSIX_VERSION < 202405L)))
    // 'tm_gmtoff' field is BSD extension and it's missing on SunOS/Solaris
    str...
```

[↑ Back to docs](os-inl_h_docs.md)

### `file`

```
    #include <spdlog/details/windows_include.h>
    #include <fileapi.h>  // for FlushFileBuffers
    #include <io.h>       // for _get_osfhandle, _is...
```

[↑ Back to docs](os-inl_h_docs.md)

### `file_handle`

```
    if (*fp != nullptr) {
        auto file_handle = reinterpret_cast<HANDLE>(_get_osfhandle(::_fileno(*fp)));
        if (!::SetHandleInformation(fil...
```

[↑ Back to docs](os-inl_h_docs.md)

### `fileapi`

```
    #include <spdlog/details/windows_include.h>
    #include <fileapi.h>  // for FlushFileBuffers
    #include <io.h>       // for _get_osfhandle, _is...
```

[↑ Back to docs](os-inl_h_docs.md)

### `filename`

```
// fopen_s on non windows for writing
SPDLOG_INLINE bool fopen_s(FILE **fp, const filename_t &filename, const filename_t &mode) {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `filename1`

```

SPDLOG_INLINE int rename(const filename_t &filename1, const filename_t &filename2) SPDLOG_NOEXCEPT {
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILE...
```

[↑ Back to docs](os-inl_h_docs.md)

### `filename2`

```

SPDLOG_INLINE int rename(const filename_t &filename1, const filename_t &filename2) SPDLOG_NOEXCEPT {
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILE...
```

[↑ Back to docs](os-inl_h_docs.md)

### `filename_t`

```
// fopen_s on non windows for writing
SPDLOG_INLINE bool fopen_s(FILE **fp, const filename_t &filename, const filename_t &mode) {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `filename_to_str`

```
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILENAMES)
SPDLOG_INLINE std::string filename_to_str(const filename_t &filename) {
    memory_buf_t buf;
```

[↑ Back to docs](os-inl_h_docs.md)

### `fileno`

```
    #include <fileapi.h>  // for FlushFileBuffers
    #include <io.h>       // for _get_osfhandle, _isatty, _fileno
    #include <process.h>  // for _...
```

[↑ Back to docs](os-inl_h_docs.md)

### `filesize`

```
#ifdef _MSC_VER
    // avoid warning about unreachable statement at the end of filesize()
    #pragma warning(push)
```

[↑ Back to docs](os-inl_h_docs.md)

### `find`

```

    // find the size to allocate for the result buffer
    int result_size = ::MultiByteToWideChar(CP_UTF8, 0, str.data(), str_size, NULL, 0);
```

[↑ Back to docs](os-inl_h_docs.md)

### `find_first_of`

```
    do {
        auto token_pos = path.find_first_of(folder_seps_filename, search_offset);
        // treat the entire path as a folder if no folder s...
```

[↑ Back to docs](os-inl_h_docs.md)

### `find_last_of`

```
SPDLOG_INLINE filename_t dir_name(const filename_t &path) {
    auto pos = path.find_last_of(folder_seps_filename);
    return pos != filename_t::npos...
```

[↑ Back to docs](os-inl_h_docs.md)

### `fmt_lib`

```
    throw_spdlog_ex(
        fmt_lib::format("WideCharToMultiByte failed. Last error: {}", ::GetLastError()));
}
```

[↑ Back to docs](os-inl_h_docs.md)

### `folder`

```
    do {
        auto token_pos = path.find_first_of(folder_seps_filename, search_offset);
        // treat the entire path as a folder if no folder s...
```

[↑ Back to docs](os-inl_h_docs.md)

### `folder_seps_filename`

```
    do {
        auto token_pos = path.find_first_of(folder_seps_filename, search_offset);
        // treat the entire path as a folder if no folder s...
```

[↑ Back to docs](os-inl_h_docs.md)

### `fopen`

```

// fopen_s on non windows for writing
SPDLOG_INLINE bool fopen_s(FILE **fp, const filename_t &filename, const filename_t &mode) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `fopen_s`

```

// fopen_s on non windows for writing
SPDLOG_INLINE bool fopen_s(FILE **fp, const filename_t &filename, const filename_t &mode) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `for`

```
    #include <spdlog/details/windows_include.h>
    #include <fileapi.h>  // for FlushFileBuffers
    #include <io.h>       // for _get_osfhandle, _is...
```

[↑ Back to docs](os-inl_h_docs.md)

### `format`

```
        auto file_handle = reinterpret_cast<HANDLE>(_get_osfhandle(::_fileno(*fp)));
        if (!::SetHandleInformation(file_handle, HANDLE_FLAG_INHE...
```

[↑ Back to docs](os-inl_h_docs.md)

### `found`

```
        auto token_pos = path.find_first_of(folder_seps_filename, search_offset);
        // treat the entire path as a folder if no folder separator ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `from`

```
#endif
    throw_spdlog_ex("Failed getting file size from fd", errno);
    return 0;  // will not be reached.
```

[↑ Back to docs](os-inl_h_docs.md)

### `fstat`

```
    #endif
    // 64 bits(but not in osx, linux/musl or cygwin, where fstat64 is deprecated)
    #if ((defined(__linux__) && defined(__GLIBC__)) || de...
```

[↑ Back to docs](os-inl_h_docs.md)

### `fstat64`

```
    #endif
    // 64 bits(but not in osx, linux/musl or cygwin, where fstat64 is deprecated)
    #if ((defined(__linux__) && defined(__GLIBC__)) || de...
```

[↑ Back to docs](os-inl_h_docs.md)

### `fsync`

```

// Do fsync by FILE handlerpointer
// Return true on success
```

[↑ Back to docs](os-inl_h_docs.md)

### `fwrite`

```

// Do non-locking fwrite if possible by the os or use the regular locking fwrite
// Return true on success.
```

[↑ Back to docs](os-inl_h_docs.md)

### `fwrite_bytes`

```
// Return true on success.
SPDLOG_INLINE bool fwrite_bytes(const void *ptr, const size_t n_bytes, FILE *fp) {
#if defined(_WIN32) && defined(SPDLOG_FW...
```

[↑ Back to docs](os-inl_h_docs.md)

### `fwrite_unlocked`

```
#elif defined(SPDLOG_FWRITE_UNLOCKED)
    return ::fwrite_unlocked(ptr, 1, n_bytes, fp) == n_bytes;
#else
```

[↑ Back to docs](os-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](os-inl_h_docs.md)

### `GetCurrentProcessId`

```
#ifdef _WIN32
    return conditional_static_cast<int>(::GetCurrentProcessId());
#else
```

[↑ Back to docs](os-inl_h_docs.md)

### `GetCurrentThreadId`

```
#ifdef _WIN32
    return static_cast<size_t>(::GetCurrentThreadId());
#elif defined(__linux__)
```

[↑ Back to docs](os-inl_h_docs.md)

### `GetDynamicTimeZoneInformation`

```
    DYNAMIC_TIME_ZONE_INFORMATION tzinfo;
    auto rv = ::GetDynamicTimeZoneInformation(&tzinfo);
    #endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `GetLastError`

```
    throw_spdlog_ex(
        fmt_lib::format("WideCharToMultiByte failed. Last error: {}", ::GetLastError()));
}
```

[↑ Back to docs](os-inl_h_docs.md)

### `GetTimeZoneInformation`

```
    TIME_ZONE_INFORMATION tzinfo;
    auto rv = ::GetTimeZoneInformation(&tzinfo);
    #else
```

[↑ Back to docs](os-inl_h_docs.md)

### `gabime`

```
// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_INLINE void slee...
```

[↑ Back to docs](os-inl_h_docs.md)

### `get`

```
    #include <fileapi.h>  // for FlushFileBuffers
    #include <io.h>       // for _get_osfhandle, _isatty, _fileno
    #include <process.h>  // for _...
```

[↑ Back to docs](os-inl_h_docs.md)

### `get_id`

```
// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
// under VS 2013)
```

[↑ Back to docs](os-inl_h_docs.md)

### `getenv`

```
    static const bool result = []() {
        const char *env_colorterm_p = std::getenv("COLORTERM");
        if (env_colorterm_p != nullptr) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `getenv_s`

```
    char buf[128];
    bool ok = ::getenv_s(&len, buf, sizeof(buf), field) == 0;
    return ok ? buf : std::string{};
```

[↑ Back to docs](os-inl_h_docs.md)

### `getpid`

```
#else
    return conditional_static_cast<int>(::getpid());
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `getthrid`

```
#elif defined(__OpenBSD__)
    return static_cast<size_t>(::getthrid());
#elif defined(__sun)
```

[↑ Back to docs](os-inl_h_docs.md)

### `gettid`

```
    #ifdef __linux__
        #include <sys/syscall.h>  //Use gettid() syscall under linux to get thread id

```

[↑ Back to docs](os-inl_h_docs.md)

### `getting`

```
    if (f == nullptr) {
        throw_spdlog_ex("Failed getting file size. fd is null");
    }
```

[↑ Back to docs](os-inl_h_docs.md)

### `github`

```
// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_INLINE void slee...
```

[↑ Back to docs](os-inl_h_docs.md)

### `given`

```

// create the given directory - and all directories leading to it
// return true on success or if the directory already exists
```

[↑ Back to docs](os-inl_h_docs.md)

### `gmt_year`

```
            int local_year = localtm.tm_year + (1900 - 1);
            int gmt_year = gmtm.tm_year + (1900 - 1);

```

[↑ Back to docs](os-inl_h_docs.md)

### `gmtime`

```

SPDLOG_INLINE std::tm gmtime(const std::time_t &time_tt) SPDLOG_NOEXCEPT {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `gmtime_r`

```
    std::tm tm;
    ::gmtime_r(&time_tt, &tm);
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `gmtime_s`

```
    std::tm tm;
    ::gmtime_s(&tm, &time_tt);
#else
```

[↑ Back to docs](os-inl_h_docs.md)

### `gmtm`

```
        static long int calculate_gmt_offset(const std::tm &localtm = details::os::localtime(),
                                             const std...
```

[↑ Back to docs](os-inl_h_docs.md)

### `gnome`

```
        static constexpr std::array<const char *, 16> terms = {
            {"ansi", "color", "console", "cygwin", "gnome", "konsole", "kterm", "linux...
```

[↑ Back to docs](os-inl_h_docs.md)


## H

### `HANDLE`

```
    if (*fp != nullptr) {
        auto file_handle = reinterpret_cast<HANDLE>(_get_osfhandle(::_fileno(*fp)));
        if (!::SetHandleInformation(fil...
```

[↑ Back to docs](os-inl_h_docs.md)

### `HANDLE_FLAG_INHERIT`

```
        auto file_handle = reinterpret_cast<HANDLE>(_get_osfhandle(::_fileno(*fp)));
        if (!::SetHandleInformation(file_handle, HANDLE_FLAG_INHE...
```

[↑ Back to docs](os-inl_h_docs.md)

### `handlerpointer`

```

// Do fsync by FILE handlerpointer
// Return true on success
```

[↑ Back to docs](os-inl_h_docs.md)

### `happens`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os-inl_h_docs.md)

### `hash`

```
#else  // Default to standard C++11 (other Unix)
    return static_cast<size_t>(std::hash<std::thread::id>()(std::this_thread::get_id()));
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `have`

```
    #endif
#else  // common linux/unix all have the stat system call
    struct stat buffer;
```

[↑ Back to docs](os-inl_h_docs.md)

### `helper`

```
    // 'tm_gmtoff' field is BSD extension and it's missing on SunOS/Solaris
    struct helper {
        static long int calculate_gmt_offset(const std...
```

[↑ Back to docs](os-inl_h_docs.md)

### `hours`

```

            long int hours = (24 * days) + (localtm.tm_hour - gmtm.tm_hour);
            long int mins = (60 * hours) + (localtm.tm_min - gmtm.tm_min...
```

[↑ Back to docs](os-inl_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os-inl_h_docs.md)

### `https`

```
// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_INLINE void slee...
```

[↑ Back to docs](os-inl_h_docs.md)


## I

### `ifdef`

```

#ifdef _WIN32
    #include <spdlog/details/windows_include.h>
```

[↑ Back to docs](os-inl_h_docs.md)

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/os.h>
```

[↑ Back to docs](os-inl_h_docs.md)

### `in_terminal`

```
// Source: https://github.com/agauniyal/rang/
SPDLOG_INLINE bool in_terminal(FILE *file) SPDLOG_NOEXCEPT {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/os.h>
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `including`

```
    // There is no pthread_threadid_np prior to Mac OS X 10.6, and it is not supported on any PPC,
    // including 10.6.8 Rosetta. __POWERPC__ is App...
```

[↑ Back to docs](os-inl_h_docs.md)

### `info`

```
    #if _WIN32_WINNT < _WIN32_WINNT_WS08
    TIME_ZONE_INFORMATION tzinfo;
    auto rv = ::GetTimeZoneInformation(&tzinfo);
```

[↑ Back to docs](os-inl_h_docs.md)

### `int`

```

SPDLOG_INLINE spdlog::log_clock::time_point now() SPDLOG_NOEXCEPT {
#if defined __linux__ && defined SPDLOG_CLOCK_COARSE
```

[↑ Back to docs](os-inl_h_docs.md)

### `intervening`

```

                // + intervening leap days
                + ((local_year >> 2) - (gmt_year >> 2)) - (local_year / 100 - gmt_year / 100) +
```

[↑ Back to docs](os-inl_h_docs.md)

### `is_color_terminal`

```
// Based on: https://github.com/agauniyal/rang/
SPDLOG_INLINE bool is_color_terminal() SPDLOG_NOEXCEPT {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `is_drive`

```
        // otherwise path_exists(subdir) returns false (issue #3079)
        const bool is_drive = subdir.length() == 2 && subdir[1] == ':';
        i...
```

[↑ Back to docs](os-inl_h_docs.md)

### `isatty`

```
    #include <fileapi.h>  // for FlushFileBuffers
    #include <io.h>       // for _get_osfhandle, _isatty, _fileno
    #include <process.h>  // for _...
```

[↑ Back to docs](os-inl_h_docs.md)

### `issue`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os-inl_h_docs.md)

### `issues`

```
// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_INLINE void slee...
```

[↑ Back to docs](os-inl_h_docs.md)


## J

### `just`

```
#ifdef _WIN32
        // if subdir is just a drive letter, add a slash e.g. "c:"=>"c:\",
        // otherwise path_exists(subdir) returns false (issue...
```

[↑ Back to docs](os-inl_h_docs.md)


## K

### `konsole`

```
        static constexpr std::array<const char *, 16> terms = {
            {"ansi", "color", "console", "cygwin", "gnome", "konsole", "kterm", "linux...
```

[↑ Back to docs](os-inl_h_docs.md)

### `kterm`

```
        static constexpr std::array<const char *, 16> terms = {
            {"ansi", "color", "console", "cygwin", "gnome", "konsole", "kterm", "linux...
```

[↑ Back to docs](os-inl_h_docs.md)


## L

### `Last`

```
    throw_spdlog_ex(
        fmt_lib::format("WideCharToMultiByte failed. Last error: {}", ::GetLastError()));
}
```

[↑ Back to docs](os-inl_h_docs.md)

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os-inl_h_docs.md)

### `leading`

```

// create the given directory - and all directories leading to it
// return true on success or if the directory already exists
```

[↑ Back to docs](os-inl_h_docs.md)

### `leap`

```
    #include <spdlog/details/windows_include.h>
    #include <fileapi.h>  // for FlushFileBuffers
    #include <io.h>       // for _get_osfhandle, _is...
```

[↑ Back to docs](os-inl_h_docs.md)

### `len`

```
    #include <fileapi.h>  // for FlushFileBuffers
    #include <io.h>       // for _get_osfhandle, _isatty, _fileno
    #include <process.h>  // for _...
```

[↑ Back to docs](os-inl_h_docs.md)

### `length`

```
    #if defined(_WIN64)  // 64 bits
    __int64 ret = ::_filelengthi64(fd);
    if (ret >= 0) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `letter`

```
#ifdef _WIN32
        // if subdir is just a drive letter, add a slash e.g. "c:"=>"c:\",
        // otherwise path_exists(subdir) returns false (issue...
```

[↑ Back to docs](os-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os-inl_h_docs.md)

### `limits`

```
        #include <cassert>
        #include <limits>
    #endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `linux`

```

    #ifdef __linux__
        #include <sys/syscall.h>  //Use gettid() syscall under linux to get thread id
```

[↑ Back to docs](os-inl_h_docs.md)

### `local`

```
}
SPDLOG_INLINE std::tm localtime(const std::time_t &time_tt) SPDLOG_NOEXCEPT {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `local_year`

```
                                             const std::tm &gmtm = details::os::gmtime()) {
            int local_year = localtm.tm_year + (1900 - 1);...
```

[↑ Back to docs](os-inl_h_docs.md)

### `localtime`

```
}
SPDLOG_INLINE std::tm localtime(const std::time_t &time_tt) SPDLOG_NOEXCEPT {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `localtime_r`

```
    std::tm tm;
    ::localtime_r(&time_tt, &tm);
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `localtime_s`

```
    std::tm tm;
    ::localtime_s(&tm, &time_tt);
#else
```

[↑ Back to docs](os-inl_h_docs.md)

### `localtm`

```
    struct helper {
        static long int calculate_gmt_offset(const std::tm &localtm = details::os::localtime(),
                                  ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `locking`

```

// Do non-locking fwrite if possible by the os or use the regular locking fwrite
// Return true on success.
```

[↑ Back to docs](os-inl_h_docs.md)

### `log_clock`

```

SPDLOG_INLINE spdlog::log_clock::time_point now() SPDLOG_NOEXCEPT {
#if defined __linux__ && defined SPDLOG_CLOCK_COARSE
```

[↑ Back to docs](os-inl_h_docs.md)

### `long`

```
    #else  // windows 32 bits
    long ret = ::_filelength(fd);
    if (ret >= 0) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `lwp`

```
    #elif defined(__NetBSD__)
        #include <lwp.h>  // for _lwp_self

```

[↑ Back to docs](os-inl_h_docs.md)


## M

### `MAC_OS_X_VERSION_MAX_ALLOWED`

```
    // including 10.6.8 Rosetta. __POWERPC__ is Apple-specific define encompassing ppc and ppc64.
    #ifdef MAC_OS_X_VERSION_MAX_ALLOWED
    {
```

[↑ Back to docs](os-inl_h_docs.md)

### `MAC_OS_X_VERSION_MIN_REQUIRED`

```
        tid = pthread_mach_thread_np(pthread_self());
        #elif MAC_OS_X_VERSION_MIN_REQUIRED < 1060
        if (&pthread_threadid_np) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os-inl_h_docs.md)

### `Mac`

```
#if defined __APPLE__
    #include <AvailabilityMacros.h>
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](os-inl_h_docs.md)

### `MultiByteToWideChar`

```
    // find the size to allocate for the result buffer
    int result_size = ::MultiByteToWideChar(CP_UTF8, 0, str.data(), str_size, NULL, 0);

```

[↑ Back to docs](os-inl_h_docs.md)

### `macros`

```

#ifndef __has_feature           // Clang - feature checking macros.
    #define __has_feature(x) 0  // Compatibility with non-clang compilers.
```

[↑ Back to docs](os-inl_h_docs.md)

### `max`

```
SPDLOG_INLINE void wstr_to_utf8buf(wstring_view_t wstr, memory_buf_t &target) {
    if (wstr.size() > static_cast<size_t>((std::numeric_limits<int>::m...
```

[↑ Back to docs](os-inl_h_docs.md)

### `memory_buf_t`

```
SPDLOG_INLINE std::string filename_to_str(const filename_t &filename) {
    memory_buf_t buf;
    wstr_to_utf8buf(filename, buf);
```

[↑ Back to docs](os-inl_h_docs.md)

### `milliseconds`

```
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_INLINE void sleep_for_millis(unsigned int milliseconds) SPDLOG_NOEXCEPT {
#if defined(_WIN32...
```

[↑ Back to docs](os-inl_h_docs.md)

### `mins`

```
            long int hours = (24 * days) + (localtm.tm_hour - gmtm.tm_hour);
            long int mins = (60 * hours) + (localtm.tm_min - gmtm.tm_min)...
```

[↑ Back to docs](os-inl_h_docs.md)

### `minutes`

```

// Return utc offset in minutes or throw spdlog_ex on failure
SPDLOG_INLINE int utc_minutes_offset(const std::tm &tm) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `missing`

```
         (!defined(_POSIX_VERSION) || (_POSIX_VERSION < 202405L)))
    // 'tm_gmtoff' field is BSD extension and it's missing on SunOS/Solaris
    str...
```

[↑ Back to docs](os-inl_h_docs.md)

### `mkdir`

```

    #include <direct.h>  // for _mkdir/_wmkdir

```

[↑ Back to docs](os-inl_h_docs.md)

### `mkdir_`

```
// return true on success
static SPDLOG_INLINE bool mkdir_(const filename_t &path) {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `mode`

```
// fopen_s on non windows for writing
SPDLOG_INLINE bool fopen_s(FILE **fp, const filename_t &filename, const filename_t &mode) {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `mode_flag`

```
    #if defined(SPDLOG_PREVENT_CHILD_FD)
    const int mode_flag = mode == SPDLOG_FILENAME_T("ab") ? O_APPEND : O_TRUNC;
    const int fd =
```

[↑ Back to docs](os-inl_h_docs.md)

### `mode_t`

```
    const int fd =
        ::open((filename.c_str()), O_CREAT | O_WRONLY | O_CLOEXEC | mode_flag, mode_t(0644));
    if (fd == -1) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `msvc`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os-inl_h_docs.md)

### `msys`

```
        static constexpr std::array<const char *, 16> terms = {
            {"ansi", "color", "console", "cygwin", "gnome", "konsole", "kterm", "linux...
```

[↑ Back to docs](os-inl_h_docs.md)

### `much`

```
// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
// under VS 2013)
```

[↑ Back to docs](os-inl_h_docs.md)

### `musl`

```
    #endif
    // 64 bits(but not in osx, linux/musl or cygwin, where fstat64 is deprecated)
    #if ((defined(__linux__) && defined(__GLIBC__)) || de...
```

[↑ Back to docs](os-inl_h_docs.md)

### `must`

```

// wchar support for windows file names (SPDLOG_WCHAR_FILENAMES must be defined)
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILENAMES)
```

[↑ Back to docs](os-inl_h_docs.md)


## N

### `NULL`

```
    pthread_t pt = pthread_self();
    int retval = pthread_getthrds_np(&pt, PTHRDSINFO_QUERY_TID, &buf, sizeof(buf), NULL, &reg_size);
    int tid = ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `n_bytes`

```
// Return true on success.
SPDLOG_INLINE bool fwrite_bytes(const void *ptr, const size_t n_bytes, FILE *fp) {
#if defined(_WIN32) && defined(SPDLOG_FW...
```

[↑ Back to docs](os-inl_h_docs.md)

### `name`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](os-inl_h_docs.md)

### `names`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](os-inl_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](os-inl_h_docs.md)

### `nanoseconds`

```
        std::chrono::duration_cast<typename log_clock::duration>(
            std::chrono::seconds(ts.tv_sec) + std::chrono::nanoseconds(ts.tv_nsec)))...
```

[↑ Back to docs](os-inl_h_docs.md)

### `non`

```
#ifndef __has_feature           // Clang - feature checking macros.
    #define __has_feature(x) 0  // Compatibility with non-clang compilers.
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `not`

```
    #endif
    // 64 bits(but not in osx, linux/musl or cygwin, where fstat64 is deprecated)
    #if ((defined(__linux__) && defined(__GLIBC__)) || de...
```

[↑ Back to docs](os-inl_h_docs.md)

### `now`

```

SPDLOG_INLINE spdlog::log_clock::time_point now() SPDLOG_NOEXCEPT {
#if defined __linux__ && defined SPDLOG_CLOCK_COARSE
```

[↑ Back to docs](os-inl_h_docs.md)

### `now_t`

```
SPDLOG_INLINE std::tm localtime() SPDLOG_NOEXCEPT {
    std::time_t now_t = ::time(nullptr);
    return localtime(now_t);
```

[↑ Back to docs](os-inl_h_docs.md)

### `npos`

```
        // treat the entire path as a folder if no folder separator not found
        if (token_pos == filename_t::npos) {
            token_pos = pat...
```

[↑ Back to docs](os-inl_h_docs.md)

### `null`

```
SPDLOG_INLINE std::tm localtime() SPDLOG_NOEXCEPT {
    std::time_t now_t = ::time(nullptr);
    return localtime(now_t);
```

[↑ Back to docs](os-inl_h_docs.md)

### `nullptr`

```
SPDLOG_INLINE std::tm localtime() SPDLOG_NOEXCEPT {
    std::time_t now_t = ::time(nullptr);
    return localtime(now_t);
```

[↑ Back to docs](os-inl_h_docs.md)

### `numeric_limits`

```
SPDLOG_INLINE void wstr_to_utf8buf(wstring_view_t wstr, memory_buf_t &target) {
    if (wstr.size() > static_cast<size_t>((std::numeric_limits<int>::m...
```

[↑ Back to docs](os-inl_h_docs.md)


## O

### `O_APPEND`

```
    #if defined(SPDLOG_PREVENT_CHILD_FD)
    const int mode_flag = mode == SPDLOG_FILENAME_T("ab") ? O_APPEND : O_TRUNC;
    const int fd =
```

[↑ Back to docs](os-inl_h_docs.md)

### `O_CLOEXEC`

```
    const int fd =
        ::open((filename.c_str()), O_CREAT | O_WRONLY | O_CLOEXEC | mode_flag, mode_t(0644));
    if (fd == -1) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `O_CREAT`

```
    const int fd =
        ::open((filename.c_str()), O_CREAT | O_WRONLY | O_CLOEXEC | mode_flag, mode_t(0644));
    if (fd == -1) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `O_TRUNC`

```
    #if defined(SPDLOG_PREVENT_CHILD_FD)
    const int mode_flag = mode == SPDLOG_FILENAME_T("ab") ? O_APPEND : O_TRUNC;
    const int fd =
```

[↑ Back to docs](os-inl_h_docs.md)

### `O_WRONLY`

```
    const int fd =
        ::open((filename.c_str()), O_CREAT | O_WRONLY | O_CLOEXEC | mode_flag, mode_t(0644));
    if (fd == -1) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `OpenBSD`

```
#else  // unix
    // OpenBSD and AIX doesn't compile with :: before the fileno(..)
    #if defined(__OpenBSD__) || defined(_AIX)
```

[↑ Back to docs](os-inl_h_docs.md)

### `object`

```

// Return file size according to open FILE* object
SPDLOG_INLINE size_t filesize(FILE *f) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `offset`

```

// Return utc offset in minutes or throw spdlog_ex on failure
SPDLOG_INLINE int utc_minutes_offset(const std::tm &tm) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `offset_seconds`

```

    auto offset_seconds = helper::calculate_gmt_offset(tm);
    #else
```

[↑ Back to docs](os-inl_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](os-inl_h_docs.md)

### `open`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os-inl_h_docs.md)

### `os`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/os.h>
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `osx`

```
    #endif
    // 64 bits(but not in osx, linux/musl or cygwin, where fstat64 is deprecated)
    #if ((defined(__linux__) && defined(__GLIBC__)) || de...
```

[↑ Back to docs](os-inl_h_docs.md)

### `other`

```
    }
    #else  // other unix or linux 32 bits or cygwin
    struct stat st;
```

[↑ Back to docs](os-inl_h_docs.md)

### `otherwise`

```
        // if subdir is just a drive letter, add a slash e.g. "c:"=>"c:\",
        // otherwise path_exists(subdir) returns false (issue #3079)
      ...
```

[↑ Back to docs](os-inl_h_docs.md)


## P

### `PPC`

```
    uint64_t tid;
    // There is no pthread_threadid_np prior to Mac OS X 10.6, and it is not supported on any PPC,
    // including 10.6.8 Rosetta. ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `PTHRDSINFO_QUERY_TID`

```
    pthread_t pt = pthread_self();
    int retval = pthread_getthrds_np(&pt, PTHRDSINFO_QUERY_TID, &buf, sizeof(buf), NULL, &reg_size);
    int tid = ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `path`

```
SPDLOG_INLINE int remove_if_exists(const filename_t &filename) SPDLOG_NOEXCEPT {
    return path_exists(filename) ? remove(filename) : 0;
}
```

[↑ Back to docs](os-inl_h_docs.md)

### `path_exists`

```
SPDLOG_INLINE int remove_if_exists(const filename_t &filename) SPDLOG_NOEXCEPT {
    return path_exists(filename) ? remove(filename) : 0;
}
```

[↑ Back to docs](os-inl_h_docs.md)

### `pid`

```
    #include <io.h>       // for _get_osfhandle, _isatty, _fileno
    #include <process.h>  // for _get_pid

```

[↑ Back to docs](os-inl_h_docs.md)

### `pop`

```
#ifdef _MSC_VER
    #pragma warning(pop)
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `pos`

```
    do {
        auto token_pos = path.find_first_of(folder_seps_filename, search_offset);
        // treat the entire path as a folder if no folder s...
```

[↑ Back to docs](os-inl_h_docs.md)

### `possible`

```

// Do non-locking fwrite if possible by the os or use the regular locking fwrite
// Return true on success.
```

[↑ Back to docs](os-inl_h_docs.md)

### `ppc`

```
    // There is no pthread_threadid_np prior to Mac OS X 10.6, and it is not supported on any PPC,
    // including 10.6.8 Rosetta. __POWERPC__ is App...
```

[↑ Back to docs](os-inl_h_docs.md)

### `ppc64`

```
    // There is no pthread_threadid_np prior to Mac OS X 10.6, and it is not supported on any PPC,
    // including 10.6.8 Rosetta. __POWERPC__ is App...
```

[↑ Back to docs](os-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](os-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](os-inl_h_docs.md)

### `prior`

```
    uint64_t tid;
    // There is no pthread_threadid_np prior to Mac OS X 10.6, and it is not supported on any PPC,
    // including 10.6.8 Rosetta. ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `process`

```
    #include <io.h>       // for _get_osfhandle, _isatty, _fileno
    #include <process.h>  // for _get_pid

```

[↑ Back to docs](os-inl_h_docs.md)

### `pthread`

```
    #elif defined(_AIX)
        #include <pthread.h>  // for pthread_getthrds_np

```

[↑ Back to docs](os-inl_h_docs.md)

### `pthread_getthrds_np`

```
    #elif defined(_AIX)
        #include <pthread.h>  // for pthread_getthrds_np

```

[↑ Back to docs](os-inl_h_docs.md)

### `pthread_getthreadid_np`

```
    #elif defined(__DragonFly__) || defined(__FreeBSD__)
        #include <pthread_np.h>  // for pthread_getthreadid_np

```

[↑ Back to docs](os-inl_h_docs.md)

### `pthread_mach_thread_np`

```
        #if (MAC_OS_X_VERSION_MAX_ALLOWED < 1060) || defined(__POWERPC__)
        tid = pthread_mach_thread_np(pthread_self());
        #elif MAC_OS_X...
```

[↑ Back to docs](os-inl_h_docs.md)

### `pthread_np`

```
    #elif defined(__DragonFly__) || defined(__FreeBSD__)
        #include <pthread_np.h>  // for pthread_getthreadid_np

```

[↑ Back to docs](os-inl_h_docs.md)

### `pthread_self`

```
    int reg_size = 0;
    pthread_t pt = pthread_self();
    int retval = pthread_getthrds_np(&pt, PTHRDSINFO_QUERY_TID, &buf, sizeof(buf), NULL, &reg...
```

[↑ Back to docs](os-inl_h_docs.md)

### `pthread_t`

```
    int reg_size = 0;
    pthread_t pt = pthread_self();
    int retval = pthread_getthrds_np(&pt, PTHRDSINFO_QUERY_TID, &buf, sizeof(buf), NULL, &reg...
```

[↑ Back to docs](os-inl_h_docs.md)

### `pthread_threadid_np`

```
    uint64_t tid;
    // There is no pthread_threadid_np prior to Mac OS X 10.6, and it is not supported on any PPC,
    // including 10.6.8 Rosetta. ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `ptr`

```
SPDLOG_INLINE std::tm localtime() SPDLOG_NOEXCEPT {
    std::time_t now_t = ::time(nullptr);
    return localtime(now_t);
```

[↑ Back to docs](os-inl_h_docs.md)

### `push`

```
    // avoid warning about unreachable statement at the end of filesize()
    #pragma warning(push)
    #pragma warning(disable : 4702)
```

[↑ Back to docs](os-inl_h_docs.md)

### `putty`

```
            {"ansi", "color", "console", "cygwin", "gnome", "konsole", "kterm", "linux", "msys",
             "putty", "rxvt", "screen", "vt100", "xte...
```

[↑ Back to docs](os-inl_h_docs.md)


## R

### `Return`

```

// Return true if path exists (file or directory)
SPDLOG_INLINE bool path_exists(const filename_t &filename) SPDLOG_NOEXCEPT {
```

[↑ Back to docs](os-inl_h_docs.md)

### `Rosetta`

```
    // There is no pthread_threadid_np prior to Mac OS X 10.6, and it is not supported on any PPC,
    // including 10.6.8 Rosetta. __POWERPC__ is App...
```

[↑ Back to docs](os-inl_h_docs.md)

### `rang`

```
// Determine if the terminal supports colors
// Based on: https://github.com/agauniyal/rang/
SPDLOG_INLINE bool is_color_terminal() SPDLOG_NOEXCEPT {
```

[↑ Back to docs](os-inl_h_docs.md)

### `reached`

```
    throw_spdlog_ex("Failed getting file size from fd", errno);
    return 0;  // will not be reached.
}
```

[↑ Back to docs](os-inl_h_docs.md)

### `reg_size`

```
    struct __pthrdsinfo buf;
    int reg_size = 0;
    pthread_t pt = pthread_self();
```

[↑ Back to docs](os-inl_h_docs.md)

### `regular`

```

// Do non-locking fwrite if possible by the os or use the regular locking fwrite
// Return true on success.
```

[↑ Back to docs](os-inl_h_docs.md)

### `reinterpret_cast`

```
    if (*fp != nullptr) {
        auto file_handle = reinterpret_cast<HANDLE>(_get_osfhandle(::_fileno(*fp)));
        if (!::SetHandleInformation(fil...
```

[↑ Back to docs](os-inl_h_docs.md)

### `remove`

```

SPDLOG_INLINE int remove(const filename_t &filename) SPDLOG_NOEXCEPT {
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILENAMES)
```

[↑ Back to docs](os-inl_h_docs.md)

### `remove_if_exists`

```

SPDLOG_INLINE int remove_if_exists(const filename_t &filename) SPDLOG_NOEXCEPT {
    return path_exists(filename) ? remove(filename) : 0;
```

[↑ Back to docs](os-inl_h_docs.md)

### `rename`

```

SPDLOG_INLINE int rename(const filename_t &filename1, const filename_t &filename2) SPDLOG_NOEXCEPT {
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILE...
```

[↑ Back to docs](os-inl_h_docs.md)

### `resize`

```
    if (wstr_size == 0) {
        target.resize(0);
        return;
```

[↑ Back to docs](os-inl_h_docs.md)

### `result`

```

    static const bool result = []() {
        const char *env_colorterm_p = std::getenv("COLORTERM");
```

[↑ Back to docs](os-inl_h_docs.md)

### `result_size`

```

    int result_size = static_cast<int>(target.capacity());
    if ((wstr_size + 1) * 4 > result_size) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `ret`

```
    ::clock_gettime(CLOCK_REALTIME_COARSE, &ts);
    return std::chrono::time_point<log_clock, typename log_clock::duration>(
        std::chrono::dur...
```

[↑ Back to docs](os-inl_h_docs.md)

### `return`

```
    ::clock_gettime(CLOCK_REALTIME_COARSE, &ts);
    return std::chrono::time_point<log_clock, typename log_clock::duration>(
        std::chrono::dur...
```

[↑ Back to docs](os-inl_h_docs.md)

### `returns`

```
        // if subdir is just a drive letter, add a slash e.g. "c:"=>"c:\",
        // otherwise path_exists(subdir) returns false (issue #3079)
      ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `retval`

```
    pthread_t pt = pthread_self();
    int retval = pthread_getthrds_np(&pt, PTHRDSINFO_QUERY_TID, &buf, sizeof(buf), NULL, &reg_size);
    int tid = ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `revert`

```
    #endif
#else  // revert to getenv
    char *buf = ::getenv(field);
```

[↑ Back to docs](os-inl_h_docs.md)

### `rxvt`

```
            {"ansi", "color", "console", "cygwin", "gnome", "konsole", "kterm", "linux", "msys",
             "putty", "rxvt", "screen", "vt100", "xte...
```

[↑ Back to docs](os-inl_h_docs.md)


## S

### `SPDLOG_BUF_TO_STRING`

```
    wstr_to_utf8buf(filename, buf);
    return SPDLOG_BUF_TO_STRING(buf);
}
```

[↑ Back to docs](os-inl_h_docs.md)

### `SPDLOG_CLOCK_COARSE`

```
SPDLOG_INLINE spdlog::log_clock::time_point now() SPDLOG_NOEXCEPT {
#if defined __linux__ && defined SPDLOG_CLOCK_COARSE
    timespec ts;
```

[↑ Back to docs](os-inl_h_docs.md)

### `SPDLOG_FILENAME_T`

```
    #if defined(SPDLOG_PREVENT_CHILD_FD)
    const int mode_flag = mode == SPDLOG_FILENAME_T("ab") ? O_APPEND : O_TRUNC;
    const int fd =
```

[↑ Back to docs](os-inl_h_docs.md)

### `SPDLOG_FWRITE_UNLOCKED`

```
SPDLOG_INLINE bool fwrite_bytes(const void *ptr, const size_t n_bytes, FILE *fp) {
#if defined(_WIN32) && defined(SPDLOG_FWRITE_UNLOCKED)
    return _...
```

[↑ Back to docs](os-inl_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/os.h>
```

[↑ Back to docs](os-inl_h_docs.md)

### `SPDLOG_INLINE`

```

SPDLOG_INLINE spdlog::log_clock::time_point now() SPDLOG_NOEXCEPT {
#if defined __linux__ && defined SPDLOG_CLOCK_COARSE
```

[↑ Back to docs](os-inl_h_docs.md)

### `SPDLOG_NOEXCEPT`

```

SPDLOG_INLINE spdlog::log_clock::time_point now() SPDLOG_NOEXCEPT {
#if defined __linux__ && defined SPDLOG_CLOCK_COARSE
```

[↑ Back to docs](os-inl_h_docs.md)

### `SPDLOG_NO_TLS`

```
SPDLOG_INLINE size_t thread_id() SPDLOG_NOEXCEPT {
#if defined(SPDLOG_NO_TLS)
    return _thread_id();
```

[↑ Back to docs](os-inl_h_docs.md)

### `SPDLOG_PREVENT_CHILD_FD`

```
    #endif
    #if defined(SPDLOG_PREVENT_CHILD_FD)
    if (*fp != nullptr) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `SPDLOG_WCHAR_FILENAMES`

```

    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)
        #include <cassert>
```

[↑ Back to docs](os-inl_h_docs.md)

### `SPDLOG_WCHAR_TO_UTF8_SUPPORT`

```

    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)
        #include <cassert>
```

[↑ Back to docs](os-inl_h_docs.md)

### `SYS_gettid`

```
    #if defined(__ANDROID__) && defined(__ANDROID_API__) && (__ANDROID_API__ < 21)
        #define SYS_gettid __NR_gettid
    #endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `See`

```
// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_INLINE void slee...
```

[↑ Back to docs](os-inl_h_docs.md)

### `SetHandleInformation`

```
        auto file_handle = reinterpret_cast<HANDLE>(_get_osfhandle(::_fileno(*fp)));
        if (!::SetHandleInformation(file_handle, HANDLE_FLAG_INHE...
```

[↑ Back to docs](os-inl_h_docs.md)

### `Sleep`

```
#if defined(_WIN32)
    ::Sleep(milliseconds);
#else
```

[↑ Back to docs](os-inl_h_docs.md)

### `Solaris`

```
         (!defined(_POSIX_VERSION) || (_POSIX_VERSION < 202405L)))
    // 'tm_gmtoff' field is BSD extension and it's missing on SunOS/Solaris
    str...
```

[↑ Back to docs](os-inl_h_docs.md)

### `Source`

```
// Determine if the terminal attached
// Source: https://github.com/agauniyal/rang/
SPDLOG_INLINE bool in_terminal(FILE *file) SPDLOG_NOEXCEPT {
```

[↑ Back to docs](os-inl_h_docs.md)

### `StandardBias`

```
    } else {
        offset -= tzinfo.StandardBias;
    }
```

[↑ Back to docs](os-inl_h_docs.md)

### `SunOS`

```
         (!defined(_POSIX_VERSION) || (_POSIX_VERSION < 202405L)))
    // 'tm_gmtoff' field is BSD extension and it's missing on SunOS/Solaris
    str...
```

[↑ Back to docs](os-inl_h_docs.md)

### `screen`

```
            {"ansi", "color", "console", "cygwin", "gnome", "konsole", "kterm", "linux", "msys",
             "putty", "rxvt", "screen", "vt100", "xte...
```

[↑ Back to docs](os-inl_h_docs.md)

### `search_offset`

```

    size_t search_offset = 0;
    do {
```

[↑ Back to docs](os-inl_h_docs.md)

### `seconds`

```
        std::chrono::duration_cast<typename log_clock::duration>(
            std::chrono::seconds(ts.tv_sec) + std::chrono::nanoseconds(ts.tv_nsec)))...
```

[↑ Back to docs](os-inl_h_docs.md)

### `secs`

```
            long int mins = (60 * hours) + (localtm.tm_min - gmtm.tm_min);
            long int secs = (60 * mins) + (localtm.tm_sec - gmtm.tm_sec);

```

[↑ Back to docs](os-inl_h_docs.md)

### `separator`

```
        auto token_pos = path.find_first_of(folder_seps_filename, search_offset);
        // treat the entire path as a folder if no folder separator ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `share`

```
    #ifdef __MINGW32__
        #include <share.h>
    #endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `size`

```
#ifdef _MSC_VER
    // avoid warning about unreachable statement at the end of filesize()
    #pragma warning(push)
```

[↑ Back to docs](os-inl_h_docs.md)

### `size_t`

```
// Return file size according to open FILE* object
SPDLOG_INLINE size_t filesize(FILE *f) {
    if (f == nullptr) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `sizeof`

```
    pthread_t pt = pthread_self();
    int retval = pthread_getthrds_np(&pt, PTHRDSINFO_QUERY_TID, &buf, sizeof(buf), NULL, &reg_size);
    int tid = ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `slash`

```
#ifdef _WIN32
        // if subdir is just a drive letter, add a slash e.g. "c:"=>"c:\",
        // otherwise path_exists(subdir) returns false (issue...
```

[↑ Back to docs](os-inl_h_docs.md)

### `sleep_for`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os-inl_h_docs.md)

### `sleep_for_millis`

```
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_INLINE void sleep_for_millis(unsigned int milliseconds) SPDLOG_NOEXCEPT {
#if defined(_WIN32...
```

[↑ Back to docs](os-inl_h_docs.md)

### `slower`

```
// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
// under VS 2013)
```

[↑ Back to docs](os-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](os-inl_h_docs.md)

### `spdlog_ex`

```
    if (f == nullptr) {
        throw_spdlog_ex("Failed getting file size. fd is null");
    }
```

[↑ Back to docs](os-inl_h_docs.md)

### `specific`

```
    // There is no pthread_threadid_np prior to Mac OS X 10.6, and it is not supported on any PPC,
    // including 10.6.8 Rosetta. __POWERPC__ is App...
```

[↑ Back to docs](os-inl_h_docs.md)

### `st_size`

```
    if (::fstat64(fd, &st) == 0) {
        return static_cast<size_t>(st.st_size);
    }
```

[↑ Back to docs](os-inl_h_docs.md)

### `standard`

```
    return static_cast<size_t>(tid);
#else  // Default to standard C++11 (other Unix)
    return static_cast<size_t>(std::hash<std::thread::id>()(std:...
```

[↑ Back to docs](os-inl_h_docs.md)

### `stat`

```
#include <string>
#include <sys/stat.h>
#include <sys/types.h>
```

[↑ Back to docs](os-inl_h_docs.md)

### `stat64`

```
    #endif
    // 64 bits(but not in osx, linux/musl or cygwin, where fstat64 is deprecated)
    #if ((defined(__linux__) && defined(__GLIBC__)) || de...
```

[↑ Back to docs](os-inl_h_docs.md)

### `statement`

```
#ifdef _MSC_VER
    // avoid warning about unreachable statement at the end of filesize()
    #pragma warning(push)
```

[↑ Back to docs](os-inl_h_docs.md)

### `static`

```
    if (ret >= 0) {
        return static_cast<size_t>(ret);
    }
```

[↑ Back to docs](os-inl_h_docs.md)

### `static_cast`

```
    if (ret >= 0) {
        return static_cast<size_t>(ret);
    }
```

[↑ Back to docs](os-inl_h_docs.md)

### `std`

```
#include <chrono>
#include <cstdio>
#include <cstdlib>
```

[↑ Back to docs](os-inl_h_docs.md)

### `storage`

```

// Return current thread id as size_t (from thread local storage)
SPDLOG_INLINE size_t thread_id() SPDLOG_NOEXCEPT {
```

[↑ Back to docs](os-inl_h_docs.md)

### `str`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os-inl_h_docs.md)

### `str_size`

```

    int wstr_size = static_cast<int>(wstr.size());
    if (wstr_size == 0) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `string`

```
#include <cstdlib>
#include <cstring>
#include <ctime>
```

[↑ Back to docs](os-inl_h_docs.md)

### `string_view_t`

```
#if (defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)) && defined(_WIN32)
SPDLOG_INLINE void wstr_to_utf8buf(wstring_view_t ws...
```

[↑ Back to docs](os-inl_h_docs.md)

### `strstr`

```
        return std::any_of(terms.begin(), terms.end(), [&](const char *term) {
            return std::strstr(env_term_p, term) != nullptr;
        })...
```

[↑ Back to docs](os-inl_h_docs.md)

### `struct`

```
#ifdef _WIN32
    struct _stat buffer;
    #ifdef SPDLOG_WCHAR_FILENAMES
```

[↑ Back to docs](os-inl_h_docs.md)

### `subdir`

```

        auto subdir = path.substr(0, token_pos);
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `substr`

```

        auto subdir = path.substr(0, token_pos);
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `success`

```

// return true on success
static SPDLOG_INLINE bool mkdir_(const filename_t &path) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `sun`

```

    #elif defined(__sun)
        #include <thread.h>  // for thr_self
```

[↑ Back to docs](os-inl_h_docs.md)

### `support`

```
    uint64_t tid;
    // There is no pthread_threadid_np prior to Mac OS X 10.6, and it is not supported on any PPC,
    // including 10.6.8 Rosetta. ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `supported`

```
    uint64_t tid;
    // There is no pthread_threadid_np prior to Mac OS X 10.6, and it is not supported on any PPC,
    // including 10.6.8 Rosetta. ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `supports`

```

// Determine if the terminal supports colors
// Based on: https://github.com/agauniyal/rang/
```

[↑ Back to docs](os-inl_h_docs.md)

### `sys`

```
#include <string>
#include <sys/stat.h>
#include <sys/types.h>
```

[↑ Back to docs](os-inl_h_docs.md)

### `syscall`

```
    #ifdef __linux__
        #include <sys/syscall.h>  //Use gettid() syscall under linux to get thread id

```

[↑ Back to docs](os-inl_h_docs.md)

### `system`

```
    #endif
#else  // common linux/unix all have the stat system call
    struct stat buffer;
```

[↑ Back to docs](os-inl_h_docs.md)


## T

### `TERM`

```
    static const bool result = []() {
        const char *env_colorterm_p = std::getenv("COLORTERM");
        if (env_colorterm_p != nullptr) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `TIME_ZONE_ID_INVALID`

```
    #endif
    if (rv == TIME_ZONE_ID_INVALID) throw_spdlog_ex("Failed getting timezone info. ", errno);

```

[↑ Back to docs](os-inl_h_docs.md)

### `TIME_ZONE_INFORMATION`

```
    #if _WIN32_WINNT < _WIN32_WINNT_WS08
    TIME_ZONE_INFORMATION tzinfo;
    auto rv = ::GetTimeZoneInformation(&tzinfo);
```

[↑ Back to docs](os-inl_h_docs.md)

### `There`

```
    uint64_t tid;
    // There is no pthread_threadid_np prior to Mac OS X 10.6, and it is not supported on any PPC,
    // including 10.6.8 Rosetta. ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `This`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os-inl_h_docs.md)

### `target`

```
#if (defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)) && defined(_WIN32)
SPDLOG_INLINE void wstr_to_utf8buf(wstring_view_t ws...
```

[↑ Back to docs](os-inl_h_docs.md)

### `term`

```

// Determine if the terminal supports colors
// Based on: https://github.com/agauniyal/rang/
```

[↑ Back to docs](os-inl_h_docs.md)

### `terminal`

```

// Determine if the terminal supports colors
// Based on: https://github.com/agauniyal/rang/
```

[↑ Back to docs](os-inl_h_docs.md)

### `terms`

```

        static constexpr std::array<const char *, 16> terms = {
            {"ansi", "color", "console", "cygwin", "gnome", "konsole", "kterm", "linu...
```

[↑ Back to docs](os-inl_h_docs.md)

### `that`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os-inl_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os-inl_h_docs.md)

### `this_thread`

```
// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
// under VS 2013)
```

[↑ Back to docs](os-inl_h_docs.md)

### `thr_self`

```
    #elif defined(__sun)
        #include <thread.h>  // for thr_self
    #endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `thread`

```
#include <sys/types.h>
#include <thread>

```

[↑ Back to docs](os-inl_h_docs.md)

### `thread_id`

```
// under VS 2013)
SPDLOG_INLINE size_t _thread_id() SPDLOG_NOEXCEPT {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `thread_local`

```
#else  // cache thread id in tls
    static thread_local const size_t tid = _thread_id();
    return tid;
```

[↑ Back to docs](os-inl_h_docs.md)

### `throw`

```
    if (f == nullptr) {
        throw_spdlog_ex("Failed getting file size. fd is null");
    }
```

[↑ Back to docs](os-inl_h_docs.md)

### `throw_spdlog_ex`

```
    if (f == nullptr) {
        throw_spdlog_ex("Failed getting file size. fd is null");
    }
```

[↑ Back to docs](os-inl_h_docs.md)

### `tid`

```
    #ifdef __linux__
        #include <sys/syscall.h>  //Use gettid() syscall under linux to get thread id

```

[↑ Back to docs](os-inl_h_docs.md)

### `time`

```
#include <cstring>
#include <ctime>
#include <string>
```

[↑ Back to docs](os-inl_h_docs.md)

### `time_point`

```

SPDLOG_INLINE spdlog::log_clock::time_point now() SPDLOG_NOEXCEPT {
#if defined __linux__ && defined SPDLOG_CLOCK_COARSE
```

[↑ Back to docs](os-inl_h_docs.md)

### `time_t`

```
}
SPDLOG_INLINE std::tm localtime(const std::time_t &time_tt) SPDLOG_NOEXCEPT {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `time_tt`

```
}
SPDLOG_INLINE std::tm localtime(const std::time_t &time_tt) SPDLOG_NOEXCEPT {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `timespec`

```
#if defined __linux__ && defined SPDLOG_CLOCK_COARSE
    timespec ts;
    ::clock_gettime(CLOCK_REALTIME_COARSE, &ts);
```

[↑ Back to docs](os-inl_h_docs.md)

### `timezone`

```
    #endif
    if (rv == TIME_ZONE_ID_INVALID) throw_spdlog_ex("Failed getting timezone info. ", errno);

```

[↑ Back to docs](os-inl_h_docs.md)

### `tls`

```
    return _thread_id();
#else  // cache thread id in tls
    static thread_local const size_t tid = _thread_id();
```

[↑ Back to docs](os-inl_h_docs.md)

### `tm_gmtoff`

```
         (!defined(_POSIX_VERSION) || (_POSIX_VERSION < 202405L)))
    // 'tm_gmtoff' field is BSD extension and it's missing on SunOS/Solaris
    str...
```

[↑ Back to docs](os-inl_h_docs.md)

### `tm_hour`

```

            long int hours = (24 * days) + (localtm.tm_hour - gmtm.tm_hour);
            long int mins = (60 * hours) + (localtm.tm_min - gmtm.tm_min...
```

[↑ Back to docs](os-inl_h_docs.md)

### `tm_isdst`

```
    int offset = -tzinfo.Bias;
    if (tm.tm_isdst) {
        offset -= tzinfo.DaylightBias;
```

[↑ Back to docs](os-inl_h_docs.md)

### `tm_min`

```
            long int hours = (24 * days) + (localtm.tm_hour - gmtm.tm_hour);
            long int mins = (60 * hours) + (localtm.tm_min - gmtm.tm_min)...
```

[↑ Back to docs](os-inl_h_docs.md)

### `tm_sec`

```
            long int mins = (60 * hours) + (localtm.tm_min - gmtm.tm_min);
            long int secs = (60 * mins) + (localtm.tm_sec - gmtm.tm_sec);

```

[↑ Back to docs](os-inl_h_docs.md)

### `tm_yday`

```
                // difference in day of year
                localtm.tm_yday -
                gmtm.tm_yday
```

[↑ Back to docs](os-inl_h_docs.md)

### `tm_year`

```
                                             const std::tm &gmtm = details::os::gmtime()) {
            int local_year = localtm.tm_year + (1900 - 1);...
```

[↑ Back to docs](os-inl_h_docs.md)

### `token_pos`

```
    do {
        auto token_pos = path.find_first_of(folder_seps_filename, search_offset);
        // treat the entire path as a folder if no folder s...
```

[↑ Back to docs](os-inl_h_docs.md)

### `too`

```
    if (wstr.size() > static_cast<size_t>((std::numeric_limits<int>::max)()) / 4 - 1) {
        throw_spdlog_ex("UTF-16 string is too big to be conver...
```

[↑ Back to docs](os-inl_h_docs.md)

### `treat`

```
        auto token_pos = path.find_first_of(folder_seps_filename, search_offset);
        // treat the entire path as a folder if no folder separator ...
```

[↑ Back to docs](os-inl_h_docs.md)

### `true`

```
    if (fd == -1) {
        return true;
    }
```

[↑ Back to docs](os-inl_h_docs.md)

### `tv_nsec`

```
        std::chrono::duration_cast<typename log_clock::duration>(
            std::chrono::seconds(ts.tv_sec) + std::chrono::nanoseconds(ts.tv_nsec)))...
```

[↑ Back to docs](os-inl_h_docs.md)

### `tv_sec`

```
        std::chrono::duration_cast<typename log_clock::duration>(
            std::chrono::seconds(ts.tv_sec) + std::chrono::nanoseconds(ts.tv_nsec)))...
```

[↑ Back to docs](os-inl_h_docs.md)

### `typename`

```
    ::clock_gettime(CLOCK_REALTIME_COARSE, &ts);
    return std::chrono::time_point<log_clock, typename log_clock::duration>(
        std::chrono::dur...
```

[↑ Back to docs](os-inl_h_docs.md)

### `types`

```
#include <sys/stat.h>
#include <sys/types.h>
#include <thread>
```

[↑ Back to docs](os-inl_h_docs.md)

### `tzinfo`

```
    #if _WIN32_WINNT < _WIN32_WINNT_WS08
    TIME_ZONE_INFORMATION tzinfo;
    auto rv = ::GetTimeZoneInformation(&tzinfo);
```

[↑ Back to docs](os-inl_h_docs.md)


## U

### `UTF`

```

    #if defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)
        #include <cassert>
```

[↑ Back to docs](os-inl_h_docs.md)

### `Unix`

```
    return static_cast<size_t>(tid);
#else  // Default to standard C++11 (other Unix)
    return static_cast<size_t>(std::hash<std::thread::id>()(std:...
```

[↑ Back to docs](os-inl_h_docs.md)

### `Use`

```
    #ifdef __linux__
        #include <sys/syscall.h>  //Use gettid() syscall under linux to get thread id

```

[↑ Back to docs](os-inl_h_docs.md)

### `uint64_t`

```
#elif __APPLE__
    uint64_t tid;
    // There is no pthread_threadid_np prior to Mac OS X 10.6, and it is not supported on any PPC,
```

[↑ Back to docs](os-inl_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os-inl_h_docs.md)

### `unistd`

```
    #include <fcntl.h>
    #include <unistd.h>

```

[↑ Back to docs](os-inl_h_docs.md)

### `unix`

```

#else  // unix

```

[↑ Back to docs](os-inl_h_docs.md)

### `unreachable`

```
#ifdef _MSC_VER
    // avoid warning about unreachable statement at the end of filesize()
    #pragma warning(push)
```

[↑ Back to docs](os-inl_h_docs.md)

### `unsigned`

```
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_INLINE void sleep_for_millis(unsigned int milliseconds) SPDLOG_NOEXCEPT {
#if defined(_WIN32...
```

[↑ Back to docs](os-inl_h_docs.md)

### `use`

```
// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
// under VS 2013)
```

[↑ Back to docs](os-inl_h_docs.md)

### `utc`

```

// Return utc offset in minutes or throw spdlog_ex on failure
SPDLOG_INLINE int utc_minutes_offset(const std::tm &tm) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `utc_minutes_offset`

```
// Return utc offset in minutes or throw spdlog_ex on failure
SPDLOG_INLINE int utc_minutes_offset(const std::tm &tm) {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `utf8_to_wstrbuf`

```

SPDLOG_INLINE void utf8_to_wstrbuf(string_view_t str, wmemory_buf_t &target) {
    if (str.size() > static_cast<size_t>((std::numeric_limits<int>::ma...
```

[↑ Back to docs](os-inl_h_docs.md)

### `uwp`

```
    #if defined(__cplusplus_winrt)
    return std::string{};  // not supported under uwp
    #else
```

[↑ Back to docs](os-inl_h_docs.md)


## V

### `void`

```
#ifdef _MSC_VER
    // avoid warning about unreachable statement at the end of filesize()
    #pragma warning(push)
```

[↑ Back to docs](os-inl_h_docs.md)

### `vt100`

```
            {"ansi", "color", "console", "cygwin", "gnome", "konsole", "kterm", "linux", "msys",
             "putty", "rxvt", "screen", "vt100", "xte...
```

[↑ Back to docs](os-inl_h_docs.md)

### `vt102`

```
            {"ansi", "color", "console", "cygwin", "gnome", "konsole", "kterm", "linux", "msys",
             "putty", "rxvt", "screen", "vt100", "xte...
```

[↑ Back to docs](os-inl_h_docs.md)


## W

### `WideCharToMultiByte`

```
        result_size =
            ::WideCharToMultiByte(CP_UTF8, 0, wstr.data(), wstr_size, NULL, 0, NULL, NULL);
    }
```

[↑ Back to docs](os-inl_h_docs.md)

### `warning`

```
#ifdef _MSC_VER
    // avoid warning about unreachable statement at the end of filesize()
    #pragma warning(push)
```

[↑ Back to docs](os-inl_h_docs.md)

### `wchar`

```

// wchar support for windows file names (SPDLOG_WCHAR_FILENAMES must be defined)
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILENAMES)
```

[↑ Back to docs](os-inl_h_docs.md)

### `where`

```
    #endif
    // 64 bits(but not in osx, linux/musl or cygwin, where fstat64 is deprecated)
    #if ((defined(__linux__) && defined(__GLIBC__)) || de...
```

[↑ Back to docs](os-inl_h_docs.md)

### `while`

```
        search_offset = token_pos + 1;
    } while (search_offset < path.size());

```

[↑ Back to docs](os-inl_h_docs.md)

### `will`

```
    throw_spdlog_ex("Failed getting file size from fd", errno);
    return 0;  // will not be reached.
}
```

[↑ Back to docs](os-inl_h_docs.md)

### `windows`

```
#ifdef _WIN32
    #include <spdlog/details/windows_include.h>
    #include <fileapi.h>  // for FlushFileBuffers
```

[↑ Back to docs](os-inl_h_docs.md)

### `windows_include`

```
#ifdef _WIN32
    #include <spdlog/details/windows_include.h>
    #include <fileapi.h>  // for FlushFileBuffers
```

[↑ Back to docs](os-inl_h_docs.md)

### `with`

```
#ifndef __has_feature           // Clang - feature checking macros.
    #define __has_feature(x) 0  // Compatibility with non-clang compilers.
#endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `wmemory_buf_t`

```

SPDLOG_INLINE void utf8_to_wstrbuf(string_view_t str, wmemory_buf_t &target) {
    if (str.size() > static_cast<size_t>((std::numeric_limits<int>::ma...
```

[↑ Back to docs](os-inl_h_docs.md)

### `writing`

```

// fopen_s on non windows for writing
SPDLOG_INLINE bool fopen_s(FILE **fp, const filename_t &filename, const filename_t &mode) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `wstr`

```
    memory_buf_t buf;
    wstr_to_utf8buf(filename, buf);
    return SPDLOG_BUF_TO_STRING(buf);
```

[↑ Back to docs](os-inl_h_docs.md)

### `wstr_size`

```

    int wstr_size = static_cast<int>(wstr.size());
    if (wstr_size == 0) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `wstr_to_utf8buf`

```
    memory_buf_t buf;
    wstr_to_utf8buf(filename, buf);
    return SPDLOG_BUF_TO_STRING(buf);
```

[↑ Back to docs](os-inl_h_docs.md)

### `wstring_view_t`

```
#if (defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)) && defined(_WIN32)
SPDLOG_INLINE void wstr_to_utf8buf(wstring_view_t ws...
```

[↑ Back to docs](os-inl_h_docs.md)


## X

### `xterm`

```
            {"ansi", "color", "console", "cygwin", "gnome", "konsole", "kterm", "linux", "msys",
             "putty", "rxvt", "screen", "vt100", "xte...
```

[↑ Back to docs](os-inl_h_docs.md)


## Y

### `year`

```
                                             const std::tm &gmtm = details::os::gmtime()) {
            int local_year = localtm.tm_year + (1900 - 1);...
```

[↑ Back to docs](os-inl_h_docs.md)

### `years`

```

                // + difference in years * 365 */
                + static_cast<long int>(local_year - gmt_year) * 365);
```

[↑ Back to docs](os-inl_h_docs.md)


## _

### `__pthrdsinfo`

```
#elif defined(_AIX)
    struct __pthrdsinfo buf;
    int reg_size = 0;
```

[↑ Back to docs](os-inl_h_docs.md)

### `_filelength`

```
    #if defined(_WIN64)  // 64 bits
    __int64 ret = ::_filelengthi64(fd);
    if (ret >= 0) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `_filelengthi64`

```
    #if defined(_WIN64)  // 64 bits
    __int64 ret = ::_filelengthi64(fd);
    if (ret >= 0) {
```

[↑ Back to docs](os-inl_h_docs.md)

### `_fileno`

```
    #include <fileapi.h>  // for FlushFileBuffers
    #include <io.h>       // for _get_osfhandle, _isatty, _fileno
    #include <process.h>  // for _...
```

[↑ Back to docs](os-inl_h_docs.md)

### `_fsopen`

```
    #else
    *fp = ::_fsopen((filename.c_str()), mode.c_str(), _SH_DENYNO);
    #endif
```

[↑ Back to docs](os-inl_h_docs.md)

### `_fwrite_nolock`

```
#if defined(_WIN32) && defined(SPDLOG_FWRITE_UNLOCKED)
    return _fwrite_nolock(ptr, 1, n_bytes, fp) == n_bytes;
#elif defined(SPDLOG_FWRITE_UNLOCKED...
```

[↑ Back to docs](os-inl_h_docs.md)

### `_get_osfhandle`

```
    #include <fileapi.h>  // for FlushFileBuffers
    #include <io.h>       // for _get_osfhandle, _isatty, _fileno
    #include <process.h>  // for _...
```

[↑ Back to docs](os-inl_h_docs.md)

### `_get_pid`

```
    #include <io.h>       // for _get_osfhandle, _isatty, _fileno
    #include <process.h>  // for _get_pid

```

[↑ Back to docs](os-inl_h_docs.md)

### `_isatty`

```
    #include <fileapi.h>  // for FlushFileBuffers
    #include <io.h>       // for _get_osfhandle, _isatty, _fileno
    #include <process.h>  // for _...
```

[↑ Back to docs](os-inl_h_docs.md)

### `_lwp_self`

```
    #elif defined(__NetBSD__)
        #include <lwp.h>  // for _lwp_self

```

[↑ Back to docs](os-inl_h_docs.md)

### `_mkdir`

```

    #include <direct.h>  // for _mkdir/_wmkdir

```

[↑ Back to docs](os-inl_h_docs.md)

### `_stat`

```
#ifdef _WIN32
    struct _stat buffer;
    #ifdef SPDLOG_WCHAR_FILENAMES
```

[↑ Back to docs](os-inl_h_docs.md)

### `_thread_id`

```
// under VS 2013)
SPDLOG_INLINE size_t _thread_id() SPDLOG_NOEXCEPT {
#ifdef _WIN32
```

[↑ Back to docs](os-inl_h_docs.md)

### `_wfsopen`

```
    #ifdef SPDLOG_WCHAR_FILENAMES
    *fp = ::_wfsopen((filename.c_str()), mode.c_str(), _SH_DENYNO);
    #else
```

[↑ Back to docs](os-inl_h_docs.md)

### `_wmkdir`

```

    #include <direct.h>  // for _mkdir/_wmkdir

```

[↑ Back to docs](os-inl_h_docs.md)

### `_wremove`

```
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILENAMES)
    return ::_wremove(filename.c_str());
#else
```

[↑ Back to docs](os-inl_h_docs.md)

### `_wrename`

```
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILENAMES)
    return ::_wrename(filename1.c_str(), filename2.c_str());
#else
```

[↑ Back to docs](os-inl_h_docs.md)

### `_wstat`

```
    #ifdef SPDLOG_WCHAR_FILENAMES
    return (::_wstat(filename.c_str(), &buffer) == 0);
    #else
```

[↑ Back to docs](os-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
