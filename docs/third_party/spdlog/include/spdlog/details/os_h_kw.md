# Keywords Index: os.h

**Source:** `third_party/spdlog/include/spdlog/details/os.h`
**Total Keywords:** 188

---


## A

### `abc`

```
// Return directory name from given path or empty string
// "abc/file" => "abc"
// "abc/" => "abc"
```

[↑ Back to docs](os_h_docs.md)

### `according`

```

// Return file size according to open FILE* object
SPDLOG_API size_t filesize(FILE *f);
```

[↑ Back to docs](os_h_docs.md)

### `agauniyal`

```
// Determine if the terminal supports colors
// Source: https://github.com/agauniyal/rang/
SPDLOG_API bool is_color_terminal() SPDLOG_NOEXCEPT;
```

[↑ Back to docs](os_h_docs.md)

### `already`

```
// Create a dir from the given path.
// Return true if succeeded or if this dir already exists.
SPDLOG_API bool create_dir(const filename_t &path);
```

[↑ Back to docs](os_h_docs.md)

### `atomic`

```
// Remove file if exists. return 0 on success
// Note: Non atomic (might return failure to delete if concurrently deleted by other process/thread)
SPD...
```

[↑ Back to docs](os_h_docs.md)

### `attached`

```

// Determine if the terminal attached
// Source: https://github.com/agauniyal/rang/
```

[↑ Back to docs](os_h_docs.md)

### `avoid`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os_h_docs.md)


## B

### `because`

```
// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
// under VS 2013)
```

[↑ Back to docs](os_h_docs.md)

### `bool`

```
// fopen_s on non windows for writing
SPDLOG_API bool fopen_s(FILE **fp, const filename_t &filename, const filename_t &mode);

```

[↑ Back to docs](os_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](os_h_docs.md)

### `Create`

```

// Create a dir from the given path.
// Return true if succeeded or if this dir already exists.
```

[↑ Back to docs](os_h_docs.md)

### `changes`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os_h_docs.md)

### `char`

```

SPDLOG_CONSTEXPR static const char *default_eol = SPDLOG_EOL;

```

[↑ Back to docs](os_h_docs.md)

### `clock`

```

SPDLOG_API spdlog::log_clock::time_point now() SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `colors`

```

// Determine if the terminal supports colors
// Source: https://github.com/agauniyal/rang/
```

[↑ Back to docs](os_h_docs.md)

### `com`

```
#include <ctime>  // std::time_t
#include <spdlog/common.h>

```

[↑ Back to docs](os_h_docs.md)

### `common`

```
#include <ctime>  // std::time_t
#include <spdlog/common.h>

```

[↑ Back to docs](os_h_docs.md)

### `concurrently`

```
// Remove file if exists. return 0 on success
// Note: Non atomic (might return failure to delete if concurrently deleted by other process/thread)
SPD...
```

[↑ Back to docs](os_h_docs.md)

### `const`

```

SPDLOG_API std::tm localtime(const std::time_t &time_tt) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](os_h_docs.md)

### `create_dir`

```
// Return true if succeeded or if this dir already exists.
SPDLOG_API bool create_dir(const filename_t &path);

```

[↑ Back to docs](os_h_docs.md)

### `cross`

```

// non thread safe, cross platform getenv/getenv_s
// return empty string if field not found
```

[↑ Back to docs](os_h_docs.md)

### `ctime`

```

#include <ctime>  // std::time_t
#include <spdlog/common.h>
```

[↑ Back to docs](os_h_docs.md)

### `current`

```
// Remove file if exists. return 0 on success
// Note: Non atomic (might return failure to delete if concurrently deleted by other process/thread)
SPD...
```

[↑ Back to docs](os_h_docs.md)


## D

### `Determine`

```

// Determine if the terminal supports colors
// Source: https://github.com/agauniyal/rang/
```

[↑ Back to docs](os_h_docs.md)

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os_h_docs.md)

### `default_eol`

```

SPDLOG_CONSTEXPR static const char *default_eol = SPDLOG_EOL;

```

[↑ Back to docs](os_h_docs.md)

### `define`

```
// eol definition
#if !defined(SPDLOG_EOL)
    #ifdef _WIN32
```

[↑ Back to docs](os_h_docs.md)

### `defined`

```
// eol definition
#if !defined(SPDLOG_EOL)
    #ifdef _WIN32
```

[↑ Back to docs](os_h_docs.md)

### `definition`

```

// eol definition
#if !defined(SPDLOG_EOL)
```

[↑ Back to docs](os_h_docs.md)

### `delete`

```
// Remove file if exists. return 0 on success
// Note: Non atomic (might return failure to delete if concurrently deleted by other process/thread)
SPD...
```

[↑ Back to docs](os_h_docs.md)

### `deleted`

```
// Remove file if exists. return 0 on success
// Note: Non atomic (might return failure to delete if concurrently deleted by other process/thread)
SPD...
```

[↑ Back to docs](os_h_docs.md)

### `details`

```
namespace spdlog {
namespace details {
namespace os {
```

[↑ Back to docs](os_h_docs.md)

### `dir`

```

// Return directory name from given path or empty string
// "abc/file" => "abc"
```

[↑ Back to docs](os_h_docs.md)

### `dir_name`

```
// "abc///" => "abc//"
SPDLOG_API filename_t dir_name(const filename_t &path);

```

[↑ Back to docs](os_h_docs.md)

### `directory`

```

// Return directory name from given path or empty string
// "abc/file" => "abc"
```

[↑ Back to docs](os_h_docs.md)


## E

### `else`

```
        #define SPDLOG_EOL "\r\n"
    #else
        #define SPDLOG_EOL "\n"
```

[↑ Back to docs](os_h_docs.md)

### `empty`

```

// Return directory name from given path or empty string
// "abc/file" => "abc"
```

[↑ Back to docs](os_h_docs.md)

### `endif`

```
        #define SPDLOG_EOL "\n"
    #endif
#endif
```

[↑ Back to docs](os_h_docs.md)

### `eol`

```

// eol definition
#if !defined(SPDLOG_EOL)
```

[↑ Back to docs](os_h_docs.md)

### `especially`

```
// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
// under VS 2013)
```

[↑ Back to docs](os_h_docs.md)

### `exists`

```

// Remove file if exists. return 0 on success
// Note: Non atomic (might return failure to delete if concurrently deleted by other process/thread)
```

[↑ Back to docs](os_h_docs.md)


## F

### `FILE`

```
SPDLOG_CONSTEXPR static const filename_t::value_type folder_seps_filename[] =
    SPDLOG_FILENAME_T(SPDLOG_FOLDER_SEPS);

```

[↑ Back to docs](os_h_docs.md)

### `failure`

```
// Remove file if exists. return 0 on success
// Note: Non atomic (might return failure to delete if concurrently deleted by other process/thread)
SPD...
```

[↑ Back to docs](os_h_docs.md)

### `field`

```
// non thread safe, cross platform getenv/getenv_s
// return empty string if field not found
SPDLOG_API std::string getenv(const char *field);
```

[↑ Back to docs](os_h_docs.md)

### `file`

```
SPDLOG_CONSTEXPR static const char folder_seps[] = SPDLOG_FOLDER_SEPS;
SPDLOG_CONSTEXPR static const filename_t::value_type folder_seps_filename[] =
 ...
```

[↑ Back to docs](os_h_docs.md)

### `filename`

```
SPDLOG_CONSTEXPR static const char folder_seps[] = SPDLOG_FOLDER_SEPS;
SPDLOG_CONSTEXPR static const filename_t::value_type folder_seps_filename[] =
 ...
```

[↑ Back to docs](os_h_docs.md)

### `filename1`

```

SPDLOG_API int rename(const filename_t &filename1, const filename_t &filename2) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `filename2`

```

SPDLOG_API int rename(const filename_t &filename1, const filename_t &filename2) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `filename_t`

```
SPDLOG_CONSTEXPR static const char folder_seps[] = SPDLOG_FOLDER_SEPS;
SPDLOG_CONSTEXPR static const filename_t::value_type folder_seps_filename[] =
 ...
```

[↑ Back to docs](os_h_docs.md)

### `filename_to_str`

```

SPDLOG_API std::string filename_to_str(const filename_t &filename);

```

[↑ Back to docs](os_h_docs.md)

### `filesize`

```
// Return file size according to open FILE* object
SPDLOG_API size_t filesize(FILE *f);

```

[↑ Back to docs](os_h_docs.md)

### `folder`

```

// folder separator
#if !defined(SPDLOG_FOLDER_SEPS)
```

[↑ Back to docs](os_h_docs.md)

### `folder_seps`

```

SPDLOG_CONSTEXPR static const char folder_seps[] = SPDLOG_FOLDER_SEPS;
SPDLOG_CONSTEXPR static const filename_t::value_type folder_seps_filename[] =
```

[↑ Back to docs](os_h_docs.md)

### `folder_seps_filename`

```
SPDLOG_CONSTEXPR static const char folder_seps[] = SPDLOG_FOLDER_SEPS;
SPDLOG_CONSTEXPR static const filename_t::value_type folder_seps_filename[] =
 ...
```

[↑ Back to docs](os_h_docs.md)

### `fopen_s`

```

// fopen_s on non windows for writing
SPDLOG_API bool fopen_s(FILE **fp, const filename_t &filename, const filename_t &mode);
```

[↑ Back to docs](os_h_docs.md)

### `for`

```

// fopen_s on non windows for writing
SPDLOG_API bool fopen_s(FILE **fp, const filename_t &filename, const filename_t &mode);
```

[↑ Back to docs](os_h_docs.md)

### `found`

```
// non thread safe, cross platform getenv/getenv_s
// return empty string if field not found
SPDLOG_API std::string getenv(const char *field);
```

[↑ Back to docs](os_h_docs.md)

### `from`

```

// Return current thread id as size_t (from thread local storage)
SPDLOG_API size_t thread_id() SPDLOG_NOEXCEPT;
```

[↑ Back to docs](os_h_docs.md)

### `fsync`

```

// Do fsync by FILE objectpointer.
// Return true on success.
```

[↑ Back to docs](os_h_docs.md)

### `fwrite`

```

// Do non-locking fwrite if possible by the os or use the regular locking fwrite
// Return true on success.
```

[↑ Back to docs](os_h_docs.md)

### `fwrite_bytes`

```
// Return true on success.
SPDLOG_API bool fwrite_bytes(const void *ptr, const size_t n_bytes, FILE *fp);

```

[↑ Back to docs](os_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](os_h_docs.md)

### `gabime`

```
// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_API void sleep_f...
```

[↑ Back to docs](os_h_docs.md)

### `get_id`

```
// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
// under VS 2013)
```

[↑ Back to docs](os_h_docs.md)

### `getenv`

```

// non thread safe, cross platform getenv/getenv_s
// return empty string if field not found
```

[↑ Back to docs](os_h_docs.md)

### `getenv_s`

```

// non thread safe, cross platform getenv/getenv_s
// return empty string if field not found
```

[↑ Back to docs](os_h_docs.md)

### `github`

```
// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_API void sleep_f...
```

[↑ Back to docs](os_h_docs.md)

### `given`

```

// Return directory name from given path or empty string
// "abc/file" => "abc"
```

[↑ Back to docs](os_h_docs.md)

### `gmtime`

```

SPDLOG_API std::tm gmtime(const std::time_t &time_tt) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)


## H

### `happens`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os_h_docs.md)

### `https`

```
// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_API void sleep_f...
```

[↑ Back to docs](os_h_docs.md)


## I

### `ifdef`

```
#if !defined(SPDLOG_EOL)
    #ifdef _WIN32
        #define SPDLOG_EOL "\r\n"
```

[↑ Back to docs](os_h_docs.md)

### `in_terminal`

```
// Source: https://github.com/agauniyal/rang/
SPDLOG_API bool in_terminal(FILE *file) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `include`

```

#include <ctime>  // std::time_t
#include <spdlog/common.h>
```

[↑ Back to docs](os_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "os-inl.h"
#endif
```

[↑ Back to docs](os_h_docs.md)

### `int`

```

SPDLOG_API spdlog::log_clock::time_point now() SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `is_color_terminal`

```
// Source: https://github.com/agauniyal/rang/
SPDLOG_API bool is_color_terminal() SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `issue`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os_h_docs.md)

### `issues`

```
// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_API void sleep_f...
```

[↑ Back to docs](os_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os_h_docs.md)

### `local`

```

SPDLOG_API std::tm localtime(const std::time_t &time_tt) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `localtime`

```

SPDLOG_API std::tm localtime(const std::time_t &time_tt) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `locking`

```

// Do non-locking fwrite if possible by the os or use the regular locking fwrite
// Return true on success.
```

[↑ Back to docs](os_h_docs.md)

### `log_clock`

```

SPDLOG_API spdlog::log_clock::time_point now() SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](os_h_docs.md)

### `memory_buf_t`

```
#if (defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)) && defined(_WIN32)
SPDLOG_API void wstr_to_utf8buf(wstring_view_t wstr,...
```

[↑ Back to docs](os_h_docs.md)

### `might`

```
// Remove file if exists. return 0 on success
// Note: Non atomic (might return failure to delete if concurrently deleted by other process/thread)
SPD...
```

[↑ Back to docs](os_h_docs.md)

### `milliseconds`

```
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_API void sleep_for_millis(unsigned int milliseconds) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `minutes`

```

// Return utc offset in minutes or throw spdlog_ex on failure
SPDLOG_API int utc_minutes_offset(const std::tm &tm = details::os::localtime());
```

[↑ Back to docs](os_h_docs.md)

### `mode`

```
// fopen_s on non windows for writing
SPDLOG_API bool fopen_s(FILE **fp, const filename_t &filename, const filename_t &mode);

```

[↑ Back to docs](os_h_docs.md)

### `msvc`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os_h_docs.md)

### `much`

```
// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
// under VS 2013)
```

[↑ Back to docs](os_h_docs.md)


## N

### `Non`

```
// Remove file if exists. return 0 on success
// Note: Non atomic (might return failure to delete if concurrently deleted by other process/thread)
SPD...
```

[↑ Back to docs](os_h_docs.md)

### `Note`

```
// Remove file if exists. return 0 on success
// Note: Non atomic (might return failure to delete if concurrently deleted by other process/thread)
SPD...
```

[↑ Back to docs](os_h_docs.md)

### `n_bytes`

```
// Return true on success.
SPDLOG_API bool fwrite_bytes(const void *ptr, const size_t n_bytes, FILE *fp);

```

[↑ Back to docs](os_h_docs.md)

### `name`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](os_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](os_h_docs.md)

### `non`

```

// fopen_s on non windows for writing
SPDLOG_API bool fopen_s(FILE **fp, const filename_t &filename, const filename_t &mode);
```

[↑ Back to docs](os_h_docs.md)

### `not`

```
// non thread safe, cross platform getenv/getenv_s
// return empty string if field not found
SPDLOG_API std::string getenv(const char *field);
```

[↑ Back to docs](os_h_docs.md)

### `now`

```

SPDLOG_API spdlog::log_clock::time_point now() SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)


## O

### `object`

```

// Return file size according to open FILE* object
SPDLOG_API size_t filesize(FILE *f);
```

[↑ Back to docs](os_h_docs.md)

### `objectpointer`

```

// Do fsync by FILE objectpointer.
// Return true on success.
```

[↑ Back to docs](os_h_docs.md)

### `offset`

```

// Return utc offset in minutes or throw spdlog_ex on failure
SPDLOG_API int utc_minutes_offset(const std::tm &tm = details::os::localtime());
```

[↑ Back to docs](os_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](os_h_docs.md)

### `open`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os_h_docs.md)

### `os`

```
namespace details {
namespace os {

```

[↑ Back to docs](os_h_docs.md)

### `other`

```
// Remove file if exists. return 0 on success
// Note: Non atomic (might return failure to delete if concurrently deleted by other process/thread)
SPD...
```

[↑ Back to docs](os_h_docs.md)


## P

### `path`

```
// Return if file exists.
SPDLOG_API bool path_exists(const filename_t &filename) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `path_exists`

```
// Return if file exists.
SPDLOG_API bool path_exists(const filename_t &filename) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `pid`

```

SPDLOG_API int pid() SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `platform`

```

// non thread safe, cross platform getenv/getenv_s
// return empty string if field not found
```

[↑ Back to docs](os_h_docs.md)

### `possible`

```

// Do non-locking fwrite if possible by the os or use the regular locking fwrite
// Return true on success.
```

[↑ Back to docs](os_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](os_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](os_h_docs.md)

### `process`

```
// Remove file if exists. return 0 on success
// Note: Non atomic (might return failure to delete if concurrently deleted by other process/thread)
SPD...
```

[↑ Back to docs](os_h_docs.md)

### `ptr`

```
// Return true on success.
SPDLOG_API bool fwrite_bytes(const void *ptr, const size_t n_bytes, FILE *fp);

```

[↑ Back to docs](os_h_docs.md)


## R

### `Remove`

```

// Remove filename. return 0 on success
SPDLOG_API int remove(const filename_t &filename) SPDLOG_NOEXCEPT;
```

[↑ Back to docs](os_h_docs.md)

### `Return`

```

// Return if file exists.
SPDLOG_API bool path_exists(const filename_t &filename) SPDLOG_NOEXCEPT;
```

[↑ Back to docs](os_h_docs.md)

### `rang`

```
// Determine if the terminal supports colors
// Source: https://github.com/agauniyal/rang/
SPDLOG_API bool is_color_terminal() SPDLOG_NOEXCEPT;
```

[↑ Back to docs](os_h_docs.md)

### `regular`

```

// Do non-locking fwrite if possible by the os or use the regular locking fwrite
// Return true on success.
```

[↑ Back to docs](os_h_docs.md)

### `remove`

```
// Remove filename. return 0 on success
SPDLOG_API int remove(const filename_t &filename) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `remove_if_exists`

```
// Note: Non atomic (might return failure to delete if concurrently deleted by other process/thread)
SPDLOG_API int remove_if_exists(const filename_t ...
```

[↑ Back to docs](os_h_docs.md)

### `rename`

```

SPDLOG_API int rename(const filename_t &filename1, const filename_t &filename2) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `return`

```

// Remove filename. return 0 on success
SPDLOG_API int remove(const filename_t &filename) SPDLOG_NOEXCEPT;
```

[↑ Back to docs](os_h_docs.md)


## S

### `SPDLOG_API`

```

SPDLOG_API spdlog::log_clock::time_point now() SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `SPDLOG_CONSTEXPR`

```

SPDLOG_CONSTEXPR static const char *default_eol = SPDLOG_EOL;

```

[↑ Back to docs](os_h_docs.md)

### `SPDLOG_EOL`

```
// eol definition
#if !defined(SPDLOG_EOL)
    #ifdef _WIN32
```

[↑ Back to docs](os_h_docs.md)

### `SPDLOG_FILENAME_T`

```
SPDLOG_CONSTEXPR static const filename_t::value_type folder_seps_filename[] =
    SPDLOG_FILENAME_T(SPDLOG_FOLDER_SEPS);

```

[↑ Back to docs](os_h_docs.md)

### `SPDLOG_FOLDER_SEPS`

```
// folder separator
#if !defined(SPDLOG_FOLDER_SEPS)
    #ifdef _WIN32
```

[↑ Back to docs](os_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "os-inl.h"
```

[↑ Back to docs](os_h_docs.md)

### `SPDLOG_NOEXCEPT`

```

SPDLOG_API spdlog::log_clock::time_point now() SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `SPDLOG_WCHAR_FILENAMES`

```

#if (defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)) && defined(_WIN32)
SPDLOG_API void wstr_to_utf8buf(wstring_view_t wstr...
```

[↑ Back to docs](os_h_docs.md)

### `SPDLOG_WCHAR_TO_UTF8_SUPPORT`

```

#if (defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)) && defined(_WIN32)
SPDLOG_API void wstr_to_utf8buf(wstring_view_t wstr...
```

[↑ Back to docs](os_h_docs.md)

### `See`

```
// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_API void sleep_f...
```

[↑ Back to docs](os_h_docs.md)

### `Source`

```
// Determine if the terminal supports colors
// Source: https://github.com/agauniyal/rang/
SPDLOG_API bool is_color_terminal() SPDLOG_NOEXCEPT;
```

[↑ Back to docs](os_h_docs.md)

### `safe`

```

// non thread safe, cross platform getenv/getenv_s
// return empty string if field not found
```

[↑ Back to docs](os_h_docs.md)

### `separator`

```

// folder separator
#if !defined(SPDLOG_FOLDER_SEPS)
```

[↑ Back to docs](os_h_docs.md)

### `size`

```

// Return file size according to open FILE* object
SPDLOG_API size_t filesize(FILE *f);
```

[↑ Back to docs](os_h_docs.md)

### `size_t`

```
// Return file size according to open FILE* object
SPDLOG_API size_t filesize(FILE *f);

```

[↑ Back to docs](os_h_docs.md)

### `sleep_for`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os_h_docs.md)

### `sleep_for_millis`

```
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_API void sleep_for_millis(unsigned int milliseconds) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `slower`

```
// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
// under VS 2013)
```

[↑ Back to docs](os_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](os_h_docs.md)

### `spdlog_ex`

```

// Return utc offset in minutes or throw spdlog_ex on failure
SPDLOG_API int utc_minutes_offset(const std::tm &tm = details::os::localtime());
```

[↑ Back to docs](os_h_docs.md)

### `static`

```

SPDLOG_CONSTEXPR static const char *default_eol = SPDLOG_EOL;

```

[↑ Back to docs](os_h_docs.md)

### `std`

```

#include <ctime>  // std::time_t
#include <spdlog/common.h>
```

[↑ Back to docs](os_h_docs.md)

### `storage`

```

// Return current thread id as size_t (from thread local storage)
SPDLOG_API size_t thread_id() SPDLOG_NOEXCEPT;
```

[↑ Back to docs](os_h_docs.md)

### `str`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os_h_docs.md)

### `string`

```

SPDLOG_API std::string filename_to_str(const filename_t &filename);

```

[↑ Back to docs](os_h_docs.md)

### `string_view_t`

```
#if (defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)) && defined(_WIN32)
SPDLOG_API void wstr_to_utf8buf(wstring_view_t wstr,...
```

[↑ Back to docs](os_h_docs.md)

### `succeeded`

```
// Create a dir from the given path.
// Return true if succeeded or if this dir already exists.
SPDLOG_API bool create_dir(const filename_t &path);
```

[↑ Back to docs](os_h_docs.md)

### `success`

```

// Remove filename. return 0 on success
SPDLOG_API int remove(const filename_t &filename) SPDLOG_NOEXCEPT;
```

[↑ Back to docs](os_h_docs.md)

### `supports`

```

// Determine if the terminal supports colors
// Source: https://github.com/agauniyal/rang/
```

[↑ Back to docs](os_h_docs.md)


## T

### `This`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os_h_docs.md)

### `target`

```
#if (defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)) && defined(_WIN32)
SPDLOG_API void wstr_to_utf8buf(wstring_view_t wstr,...
```

[↑ Back to docs](os_h_docs.md)

### `terminal`

```

// Determine if the terminal supports colors
// Source: https://github.com/agauniyal/rang/
```

[↑ Back to docs](os_h_docs.md)

### `that`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os_h_docs.md)

### `this`

```
// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
// under VS 2013)
```

[↑ Back to docs](os_h_docs.md)

### `this_thread`

```
// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
// under VS 2013)
```

[↑ Back to docs](os_h_docs.md)

### `thread`

```
// Remove file if exists. return 0 on success
// Note: Non atomic (might return failure to delete if concurrently deleted by other process/thread)
SPD...
```

[↑ Back to docs](os_h_docs.md)

### `thread_id`

```
// under VS 2013)
SPDLOG_API size_t _thread_id() SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `throw`

```

// Return utc offset in minutes or throw spdlog_ex on failure
SPDLOG_API int utc_minutes_offset(const std::tm &tm = details::os::localtime());
```

[↑ Back to docs](os_h_docs.md)

### `time_point`

```

SPDLOG_API spdlog::log_clock::time_point now() SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `time_t`

```

#include <ctime>  // std::time_t
#include <spdlog/common.h>
```

[↑ Back to docs](os_h_docs.md)

### `time_tt`

```

SPDLOG_API std::tm localtime(const std::time_t &time_tt) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `true`

```
// Create a dir from the given path.
// Return true if succeeded or if this dir already exists.
SPDLOG_API bool create_dir(const filename_t &path);
```

[↑ Back to docs](os_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](os_h_docs.md)

### `unsigned`

```
// See https://github.com/gabime/spdlog/issues/609
SPDLOG_API void sleep_for_millis(unsigned int milliseconds) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)

### `use`

```
// Return current thread id as size_t
// It exists because the std::this_thread::get_id() is much slower(especially
// under VS 2013)
```

[↑ Back to docs](os_h_docs.md)

### `utc`

```

// Return utc offset in minutes or throw spdlog_ex on failure
SPDLOG_API int utc_minutes_offset(const std::tm &tm = details::os::localtime());
```

[↑ Back to docs](os_h_docs.md)

### `utc_minutes_offset`

```
// Return utc offset in minutes or throw spdlog_ex on failure
SPDLOG_API int utc_minutes_offset(const std::tm &tm = details::os::localtime());

```

[↑ Back to docs](os_h_docs.md)

### `utf8_to_wstrbuf`

```

SPDLOG_API void utf8_to_wstrbuf(string_view_t str, wmemory_buf_t &target);
#endif
```

[↑ Back to docs](os_h_docs.md)


## V

### `value_type`

```
SPDLOG_CONSTEXPR static const char folder_seps[] = SPDLOG_FOLDER_SEPS;
SPDLOG_CONSTEXPR static const filename_t::value_type folder_seps_filename[] =
 ...
```

[↑ Back to docs](os_h_docs.md)

### `void`

```

// This is avoid msvc issue in sleep_for that happens if the clock changes.
// See https://github.com/gabime/spdlog/issues/609
```

[↑ Back to docs](os_h_docs.md)


## W

### `windows`

```

// fopen_s on non windows for writing
SPDLOG_API bool fopen_s(FILE **fp, const filename_t &filename, const filename_t &mode);
```

[↑ Back to docs](os_h_docs.md)

### `wmemory_buf_t`

```

SPDLOG_API void utf8_to_wstrbuf(string_view_t str, wmemory_buf_t &target);
#endif
```

[↑ Back to docs](os_h_docs.md)

### `writing`

```

// fopen_s on non windows for writing
SPDLOG_API bool fopen_s(FILE **fp, const filename_t &filename, const filename_t &mode);
```

[↑ Back to docs](os_h_docs.md)

### `wstr`

```
#if (defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)) && defined(_WIN32)
SPDLOG_API void wstr_to_utf8buf(wstring_view_t wstr,...
```

[↑ Back to docs](os_h_docs.md)

### `wstr_to_utf8buf`

```
#if (defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)) && defined(_WIN32)
SPDLOG_API void wstr_to_utf8buf(wstring_view_t wstr,...
```

[↑ Back to docs](os_h_docs.md)

### `wstring_view_t`

```
#if (defined(SPDLOG_WCHAR_TO_UTF8_SUPPORT) || defined(SPDLOG_WCHAR_FILENAMES)) && defined(_WIN32)
SPDLOG_API void wstr_to_utf8buf(wstring_view_t wstr,...
```

[↑ Back to docs](os_h_docs.md)


## _

### `_thread_id`

```
// under VS 2013)
SPDLOG_API size_t _thread_id() SPDLOG_NOEXCEPT;

```

[↑ Back to docs](os_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
