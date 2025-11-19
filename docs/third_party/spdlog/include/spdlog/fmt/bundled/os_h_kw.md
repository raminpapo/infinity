# Keywords Index: os.h

**Source:** `third_party/spdlog/include/spdlog/fmt/bundled/os.h`
**Total Keywords:** 381

---


## A

### `APIs`

```
 *
 * This class is most useful as a parameter type for functions that wrap C APIs.
 */
```

[↑ Back to docs](os_h_docs.md)

### `APPEND`

```
    CREATE = FMT_POSIX(O_CREAT),   // Create if the file doesn't exist.
    APPEND = FMT_POSIX(O_APPEND),  // Open in append mode.
    TRUNC = FMT_POS...
```

[↑ Back to docs](os_h_docs.md)

### `All`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](os_h_docs.md)

### `Args`

```
#ifdef __OSX__
template <typename S, typename... Args, typename Char = char_t<S>>
void say(const S& fmt, Args&&... args) {
```

[↑ Back to docs](os_h_docs.md)

### `Attempts`

```

  // Attempts to read count bytes from the file into the specified buffer.
  auto read(void* buffer, size_t count) -> size_t;
```

[↑ Back to docs](os_h_docs.md)

### `about`

```
#  if defined(_WIN32) && !defined(__MINGW32__)
// Fix warnings about deprecated symbols.
#    define FMT_POSIX(call) _##call
```

[↑ Back to docs](os_h_docs.md)

### `according`

```

  /// Formats `args` according to specifications in `fmt` and writes the
  /// output to the file.
```

[↑ Back to docs](os_h_docs.md)

### `aliases`

```
 *
 * You can use one of the following type aliases for common character types:
 *
```

[↑ Back to docs](os_h_docs.md)

### `and`

```

// Retries the expression while it evaluates to error_result and errno
// equals to EINTR.
```

[↑ Back to docs](os_h_docs.md)

### `any`

```

  // Constructs a buffered_file object which doesn't represent any file.
  inline buffered_file() noexcept : file_(nullptr) {}
```

[↑ Back to docs](os_h_docs.md)

### `append`

```
    CREATE = FMT_POSIX(O_CREAT),   // Create if the file doesn't exist.
    APPEND = FMT_POSIX(O_APPEND),  // Open in append mode.
    TRUNC = FMT_POS...
```

[↑ Back to docs](os_h_docs.md)

### `appender`

```
  template <typename... T> void print(format_string<T...> fmt, T&&... args) {
    vformat_to(appender(*this), fmt.str, vargs<T...>{{args...}});
  }
```

[↑ Back to docs](os_h_docs.md)

### `are`

```

// Calls to system functions are wrapped in FMT_SYSTEM for testability.
#ifdef FMT_SYSTEM
```

[↑ Back to docs](os_h_docs.md)

### `args`

```
FMT_API std::system_error vwindows_error(int error_code, string_view fmt,
                                         format_args args);

```

[↑ Back to docs](os_h_docs.md)

### `argument`

```
 public:
  // Possible values for the oflag argument to the constructor.
  enum {
```

[↑ Back to docs](os_h_docs.md)

### `assignment`

```

  // Move assignment is not noexcept because close may throw.
  inline auto operator=(file&& other) -> file& {
```

[↑ Back to docs](os_h_docs.md)

### `associated`

```

  // Creates a buffered_file object associated with this file and detaches
  // this file object from the file.
```

[↑ Back to docs](os_h_docs.md)

### `auto`

```
  /// Returns the pointer to a C string.
  auto c_str() const -> const Char* { return data_; }
};
```

[↑ Back to docs](os_h_docs.md)

### `available`

```

// std::system is not available on some platforms such as iOS (#2248).
#ifdef __OSX__
```

[↑ Back to docs](os_h_docs.md)


## B

### `BUFSIZ`

```
  int oflag = file::WRONLY | file::CREATE | file::TRUNC;
  size_t buffer_size = BUFSIZ > 32768 ? BUFSIZ : 32768;

```

[↑ Back to docs](os_h_docs.md)

### `basic_cstring_view`

```
 * +===============+=============================+
 * | cstring_view  | basic_cstring_view<char>    |
 * +---------------+----------------------------...
```

[↑ Back to docs](os_h_docs.md)

### `basic_string`

```
  /// Constructs a string reference from an `std::string` object.
  basic_cstring_view(const std::basic_string<Char>& s) : data_(s.c_str()) {}

```

[↑ Back to docs](os_h_docs.md)

### `because`

```

  // Move assignment is not noexcept because close may throw.
  inline auto operator=(file&& other) -> file& {
```

[↑ Back to docs](os_h_docs.md)

### `behavior`

```
// closing the file multiple times will cause a crash on Windows rather
// than an exception. You can get standard behavior by overriding the
// inval...
```

[↑ Back to docs](os_h_docs.md)

### `buf`

```
namespace detail {
FMT_API void format_windows_error(buffer<char>& out, int error_code,
                                  const char* message) noexcep...
```

[↑ Back to docs](os_h_docs.md)

### `buffer`

```
namespace detail {
FMT_API void format_windows_error(buffer<char>& out, int error_code,
                                  const char* message) noexcep...
```

[↑ Back to docs](os_h_docs.md)

### `buffer_size`

```

struct buffer_size {
  constexpr buffer_size() = default;
```

[↑ Back to docs](os_h_docs.md)

### `buffered`

```

// A buffered file.
class buffered_file {
```

[↑ Back to docs](os_h_docs.md)

### `buffered_file`

```
// A buffered file.
class buffered_file {
 private:
```

[↑ Back to docs](os_h_docs.md)

### `bug`

```

// Intel has a bug that results in failure to deduce a constructor
// for empty parameter packs.
```

[↑ Back to docs](os_h_docs.md)

### `bytes`

```

  // Attempts to read count bytes from the file into the specified buffer.
  auto read(void* buffer, size_t count) -> size_t;
```

[↑ Back to docs](os_h_docs.md)


## C

### `CREATE`

```
    RDWR = FMT_POSIX(O_RDWR),      // Open for reading and writing.
    CREATE = FMT_POSIX(O_CREAT),   // Create if the file doesn't exist.
    APPEND...
```

[↑ Back to docs](os_h_docs.md)

### `Calls`

```

// Calls to system functions are wrapped in FMT_SYSTEM for testability.
#ifdef FMT_SYSTEM
```

[↑ Back to docs](os_h_docs.md)

### `Can`

```
// Reports a Windows error without throwing an exception.
// Can be used to report errors from destructors.
FMT_API void report_windows_error(int erro...
```

[↑ Back to docs](os_h_docs.md)

### `Char`

```
 */
template <typename Char> class basic_cstring_view {
 private:
```

[↑ Back to docs](os_h_docs.md)

### `Closed`

```

// A file. Closed file is represented by a file object with descriptor -1.
// Methods that are not declared with noexcept may throw
```

[↑ Back to docs](os_h_docs.md)

### `Closes`

```

  // Closes the file.
  FMT_API void close();
```

[↑ Back to docs](os_h_docs.md)

### `Constructs`

```
 public:
  /// Constructs a string reference object from a C string.
  basic_cstring_view(const Char* s) : data_(s) {}
```

[↑ Back to docs](os_h_docs.md)

### `Copyright`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](os_h_docs.md)

### `Create`

```
    RDWR = FMT_POSIX(O_RDWR),      // Open for reading and writing.
    CREATE = FMT_POSIX(O_CREAT),   // Create if the file doesn't exist.
    APPEND...
```

[↑ Back to docs](os_h_docs.md)

### `Creates`

```

  // Creates a buffered_file object associated with this file and detaches
  // this file object from the file.
```

[↑ Back to docs](os_h_docs.md)

### `c_str`

```
  /// Constructs a string reference from an `std::string` object.
  basic_cstring_view(const std::basic_string<Char>& s) : data_(s.c_str()) {}

```

[↑ Back to docs](os_h_docs.md)

### `call`

```
// Fix warnings about deprecated symbols.
#    define FMT_POSIX(call) _##call
#  else
```

[↑ Back to docs](os_h_docs.md)

### `can`

```
/**
 * A reference to a null-terminated string. It can be constructed from a C
 * string or `std::string`.
```

[↑ Back to docs](os_h_docs.md)

### `cannot`

```
 *     // This throws a system_error with the description
 *     //   cannot open file 'madeup': The system cannot find the file
 * specified.
```

[↑ Back to docs](os_h_docs.md)

### `case`

```
// Methods that are not declared with noexcept may throw
// fmt::system_error in case of failure. Note that some errors such as
// closing the file mu...
```

[↑ Back to docs](os_h_docs.md)

### `cause`

```
// fmt::system_error in case of failure. Note that some errors such as
// closing the file multiple times will cause a crash on Windows rather
// than...
```

[↑ Back to docs](os_h_docs.md)

### `cerrno`

```
#ifndef FMT_MODULE
#  include <cerrno>
#  include <cstddef>
```

[↑ Back to docs](os_h_docs.md)

### `char`

```
 *
 * You can use one of the following type aliases for common character types:
 *
```

[↑ Back to docs](os_h_docs.md)

### `char_t`

```
 * +---------------+-----------------------------+
 * | wcstring_view | basic_cstring_view<wchar_t> |
 * +---------------+----------------------------...
```

[↑ Back to docs](os_h_docs.md)

### `character`

```
 *
 * You can use one of the following type aliases for common character types:
 *
```

[↑ Back to docs](os_h_docs.md)

### `class`

```
 *
 * This class is most useful as a parameter type for functions that wrap C APIs.
 */
```

[↑ Back to docs](os_h_docs.md)

### `clear`

```
    file_.write(data(), size() * sizeof(data()[0]));
    clear();
  }
```

[↑ Back to docs](os_h_docs.md)

### `close`

```
  inline auto operator=(buffered_file&& other) -> buffered_file& {
    close();
    file_ = other.file_;
```

[↑ Back to docs](os_h_docs.md)

### `closing`

```

  // Destroys the object closing the file it represents if any.
  FMT_API ~buffered_file() noexcept;
```

[↑ Back to docs](os_h_docs.md)

### `code`

```
namespace detail {
FMT_API void format_windows_error(buffer<char>& out, int error_code,
                                  const char* message) noexcep...
```

[↑ Back to docs](os_h_docs.md)

### `common`

```
 *
 * You can use one of the following type aliases for common character types:
 *
```

[↑ Back to docs](os_h_docs.md)

### `consistency`

```

  // Returns the file size. The size has signed type for consistency with
  // stat::st_size.
```

[↑ Back to docs](os_h_docs.md)

### `const`

```
/**
 * A reference to a null-terminated string. It can be constructed from a C
 * string or `std::string`.
```

[↑ Back to docs](os_h_docs.md)

### `constexpr`

```
struct buffer_size {
  constexpr buffer_size() = default;
  size_t value = 0;
```

[↑ Back to docs](os_h_docs.md)

### `constructed`

```
/**
 * A reference to a null-terminated string. It can be constructed from a C
 * string or `std::string`.
```

[↑ Back to docs](os_h_docs.md)

### `constructor`

```
 public:
  // Possible values for the oflag argument to the constructor.
  enum {
```

[↑ Back to docs](os_h_docs.md)

### `constructs`

```

  // Opens a file and constructs a file object representing this file.
  file(cstring_view path, int oflag);
```

[↑ Back to docs](os_h_docs.md)

### `content`

```
    APPEND = FMT_POSIX(O_APPEND),  // Open in append mode.
    TRUNC = FMT_POSIX(O_TRUNC)     // Truncate the content of the file.
  };
```

[↑ Back to docs](os_h_docs.md)

### `copy`

```

  // Makes fd be the copy of this file descriptor, closing fd first if
  // necessary.
```

[↑ Back to docs](os_h_docs.md)

### `corresponding`

```
 * where `<message>` is the formatted message and `<system-message>` is the
 * system message corresponding to the error code.
 * `error_code` is a Wi...
```

[↑ Back to docs](os_h_docs.md)

### `count`

```

  // Attempts to read count bytes from the file into the specified buffer.
  auto read(void* buffer, size_t count) -> size_t;
```

[↑ Back to docs](os_h_docs.md)

### `crash`

```
// fmt::system_error in case of failure. Note that some errors such as
// closing the file multiple times will cause a crash on Windows rather
// than...
```

[↑ Back to docs](os_h_docs.md)

### `cstddef`

```
#  include <cerrno>
#  include <cstddef>
#  include <cstdio>
```

[↑ Back to docs](os_h_docs.md)

### `cstdio`

```
#  include <cstddef>
#  include <cstdio>
#  include <system_error>  // std::system_error
```

[↑ Back to docs](os_h_docs.md)

### `cstring_view`

```
 * +===============+=============================+
 * | cstring_view  | basic_cstring_view<char>    |
 * +---------------+----------------------------...
```

[↑ Back to docs](os_h_docs.md)


## D

### `Definition`

```
 * +---------------+-----------------------------+
 * | Type          | Definition                  |
 * +===============+============================...
```

[↑ Back to docs](os_h_docs.md)

### `Destroys`

```

  // Destroys the object closing the file it represents if any.
  FMT_API ~buffered_file() noexcept;
```

[↑ Back to docs](os_h_docs.md)

### `Don`

```
 *     auto out = fmt::output_file("guide.txt");
 *     out.print("Don't {}", "Panic");
 */
```

[↑ Back to docs](os_h_docs.md)

### `Duplicates`

```

  // Duplicates a file descriptor with the dup function and returns
  // the duplicate as a file object.
```

[↑ Back to docs](os_h_docs.md)

### `data`

```
 private:
  const Char* data_;

```

[↑ Back to docs](os_h_docs.md)

### `data_`

```
 private:
  const Char* data_;

```

[↑ Back to docs](os_h_docs.md)

### `declared`

```
// A file. Closed file is represented by a file object with descriptor -1.
// Methods that are not declared with noexcept may throw
// fmt::system_err...
```

[↑ Back to docs](os_h_docs.md)

### `deduce`

```

// Intel has a bug that results in failure to deduce a constructor
// for empty parameter packs.
```

[↑ Back to docs](os_h_docs.md)

### `default`

```
struct buffer_size {
  constexpr buffer_size() = default;
  size_t value = 0;
```

[↑ Back to docs](os_h_docs.md)

### `define`

```
#ifndef FMT_OS_H_
#define FMT_OS_H_

```

[↑ Back to docs](os_h_docs.md)

### `defined`

```
#  endif
#  if (FMT_HAS_INCLUDE(<fcntl.h>) || defined(__APPLE__) || \
       defined(__linux__)) &&                              \
```

[↑ Back to docs](os_h_docs.md)

### `delete`

```
 public:
  buffered_file(const buffered_file&) = delete;
  void operator=(const buffered_file&) = delete;
```

[↑ Back to docs](os_h_docs.md)

### `deprecated`

```
#  if defined(_WIN32) && !defined(__MINGW32__)
// Fix warnings about deprecated symbols.
#    define FMT_POSIX(call) _##call
```

[↑ Back to docs](os_h_docs.md)

### `description`

```
/**
 * Constructs a `std::system_error` object with the description of the form
 *
```

[↑ Back to docs](os_h_docs.md)

### `descriptor`

```

  FMT_API auto descriptor() const -> int;

```

[↑ Back to docs](os_h_docs.md)

### `destructors`

```
// Reports a Windows error without throwing an exception.
// Can be used to report errors from destructors.
FMT_API void report_windows_error(int erro...
```

[↑ Back to docs](os_h_docs.md)

### `detaches`

```

  // Creates a buffered_file object associated with this file and detaches
  // this file object from the file.
```

[↑ Back to docs](os_h_docs.md)

### `detail`

```

namespace detail {
FMT_API void format_windows_error(buffer<char>& out, int error_code,
```

[↑ Back to docs](os_h_docs.md)

### `doesn`

```
#ifndef FMT_USE_FCNTL
// UWP doesn't provide _pipe.
#  if FMT_HAS_INCLUDE("winapifamily.h")
```

[↑ Back to docs](os_h_docs.md)

### `dup`

```

  // Duplicates a file descriptor with the dup function and returns
  // the duplicate as a file object.
```

[↑ Back to docs](os_h_docs.md)

### `dup2`

```
  // necessary.
  void dup2(int fd);

```

[↑ Back to docs](os_h_docs.md)

### `duplicate`

```
  // Duplicates a file descriptor with the dup function and returns
  // the duplicate as a file object.
  static auto dup(int fd) -> file;
```

[↑ Back to docs](os_h_docs.md)


## E

### `EINTR`

```
// Retries the expression while it evaluates to error_result and errno
// equals to EINTR.
#ifndef _WIN32
```

[↑ Back to docs](os_h_docs.md)

### `Example`

```
 *
 * **Example**:
 *
```

[↑ Back to docs](os_h_docs.md)

### `else`

```
#    define FMT_USE_FCNTL 1
#  else
#    define FMT_USE_FCNTL 0
```

[↑ Back to docs](os_h_docs.md)

### `empty`

```
// Intel has a bug that results in failure to deduce a constructor
// for empty parameter packs.
#  if defined(__INTEL_COMPILER) && __INTEL_COMPILER <...
```

[↑ Back to docs](os_h_docs.md)

### `endif`

```
#    include <xlocale.h>  // LC_NUMERIC_MASK on macOS
#  endif
#endif  // FMT_MODULE
```

[↑ Back to docs](os_h_docs.md)

### `enum`

```
  // Possible values for the oflag argument to the constructor.
  enum {
    RDONLY = FMT_POSIX(O_RDONLY),  // Open for reading only.
```

[↑ Back to docs](os_h_docs.md)

### `equals`

```
// Retries the expression while it evaluates to error_result and errno
// equals to EINTR.
#ifndef _WIN32
```

[↑ Back to docs](os_h_docs.md)

### `errno`

```
#ifndef FMT_MODULE
#  include <cerrno>
#  include <cstddef>
```

[↑ Back to docs](os_h_docs.md)

### `error`

```
#  include <cstdio>
#  include <system_error>  // std::system_error

```

[↑ Back to docs](os_h_docs.md)

### `error_category`

```
#ifdef _WIN32
FMT_API const std::error_category& system_category() noexcept;

```

[↑ Back to docs](os_h_docs.md)

### `error_code`

```
namespace detail {
FMT_API void format_windows_error(buffer<char>& out, int error_code,
                                  const char* message) noexcep...
```

[↑ Back to docs](os_h_docs.md)

### `error_result`

```

// Retries the expression while it evaluates to error_result and errno
// equals to EINTR.
```

[↑ Back to docs](os_h_docs.md)

### `errors`

```
// Reports a Windows error without throwing an exception.
// Can be used to report errors from destructors.
FMT_API void report_windows_error(int erro...
```

[↑ Back to docs](os_h_docs.md)

### `evaluates`

```

// Retries the expression while it evaluates to error_result and errno
// equals to EINTR.
```

[↑ Back to docs](os_h_docs.md)

### `exception`

```

// Reports a Windows error without throwing an exception.
// Can be used to report errors from destructors.
```

[↑ Back to docs](os_h_docs.md)

### `exist`

```
    RDWR = FMT_POSIX(O_RDWR),      // Open for reading and writing.
    CREATE = FMT_POSIX(O_CREAT),   // Create if the file doesn't exist.
    APPEND...
```

[↑ Back to docs](os_h_docs.md)

### `explicit`

```

  inline explicit buffered_file(FILE* f) : file_(f) {}

```

[↑ Back to docs](os_h_docs.md)

### `expression`

```

// Retries the expression while it evaluates to error_result and errno
// equals to EINTR.
```

[↑ Back to docs](os_h_docs.md)

### `external`

```
/// A fast buffered output stream for writing from a single thread. Writing from
/// multiple threads without external synchronization may result in a...
```

[↑ Back to docs](os_h_docs.md)


## F

### `FILE`

```
 *     LPOFSTRUCT of = LPOFSTRUCT();
 *     HFILE file = OpenFile(filename, &of, OF_READ);
 *     if (file == HFILE_ERROR) {
```

[↑ Back to docs](os_h_docs.md)

### `FMT_API`

```
#ifdef _WIN32
FMT_API const std::error_category& system_category() noexcept;

```

[↑ Back to docs](os_h_docs.md)

### `FMT_BEGIN_EXPORT`

```
FMT_BEGIN_NAMESPACE
FMT_BEGIN_EXPORT

```

[↑ Back to docs](os_h_docs.md)

### `FMT_BEGIN_NAMESPACE`

```

FMT_BEGIN_NAMESPACE
FMT_BEGIN_EXPORT
```

[↑ Back to docs](os_h_docs.md)

### `FMT_CONSTEXPR`

```
  size_t value = 0;
  FMT_CONSTEXPR auto operator=(size_t val) const -> buffer_size {
    auto bs = buffer_size();
```

[↑ Back to docs](os_h_docs.md)

### `FMT_END_EXPORT`

```

FMT_END_EXPORT
FMT_END_NAMESPACE
```

[↑ Back to docs](os_h_docs.md)

### `FMT_END_NAMESPACE`

```
FMT_END_EXPORT
FMT_END_NAMESPACE

```

[↑ Back to docs](os_h_docs.md)

### `FMT_HAS_INCLUDE`

```

#  if FMT_HAS_INCLUDE(<xlocale.h>)
#    include <xlocale.h>  // LC_NUMERIC_MASK on macOS
```

[↑ Back to docs](os_h_docs.md)

### `FMT_HAS_SYSTEM`

```
#ifdef FMT_SYSTEM
#  define FMT_HAS_SYSTEM
#  define FMT_POSIX_CALL(call) FMT_SYSTEM(call)
```

[↑ Back to docs](os_h_docs.md)

### `FMT_INLINE_VARIABLE`

```

FMT_INLINE_VARIABLE constexpr auto buffer_size = detail::buffer_size();

```

[↑ Back to docs](os_h_docs.md)

### `FMT_MODULE`

```

#ifndef FMT_MODULE
#  include <cerrno>
```

[↑ Back to docs](os_h_docs.md)

### `FMT_OS_H_`

```

#ifndef FMT_OS_H_
#define FMT_OS_H_
```

[↑ Back to docs](os_h_docs.md)

### `FMT_POSIX`

```

#ifndef FMT_POSIX
#  if defined(_WIN32) && !defined(__MINGW32__)
```

[↑ Back to docs](os_h_docs.md)

### `FMT_POSIX_CALL`

```
#  define FMT_HAS_SYSTEM
#  define FMT_POSIX_CALL(call) FMT_SYSTEM(call)
#else
```

[↑ Back to docs](os_h_docs.md)

### `FMT_RETRY`

```
#ifndef _WIN32
#  define FMT_RETRY_VAL(result, expression, error_result) \
    do {                                                  \
```

[↑ Back to docs](os_h_docs.md)

### `FMT_RETRY_VAL`

```
#ifndef _WIN32
#  define FMT_RETRY_VAL(result, expression, error_result) \
    do {                                                  \
```

[↑ Back to docs](os_h_docs.md)

### `FMT_SYSTEM`

```

// Calls to system functions are wrapped in FMT_SYSTEM for testability.
#ifdef FMT_SYSTEM
```

[↑ Back to docs](os_h_docs.md)

### `FMT_USE_FCNTL`

```

#ifndef FMT_USE_FCNTL
// UWP doesn't provide _pipe.
```

[↑ Back to docs](os_h_docs.md)

### `File`

```
 *     LPOFSTRUCT of = LPOFSTRUCT();
 *     HFILE file = OpenFile(filename, &of, OF_READ);
 *     if (file == HFILE_ERROR) {
```

[↑ Back to docs](os_h_docs.md)

### `Fix`

```
#  if defined(_WIN32) && !defined(__MINGW32__)
// Fix warnings about deprecated symbols.
#    define FMT_POSIX(call) _##call
```

[↑ Back to docs](os_h_docs.md)

### `Flags`

```
 *
 * - `<integer>`: Flags passed to [open](
 *   https://pubs.opengroup.org/onlinepubs/007904875/functions/open.html)
```

[↑ Back to docs](os_h_docs.md)

### `For`

```
// Formatting library for C++ - optional OS-specific functionality
//
```

[↑ Back to docs](os_h_docs.md)

### `Formats`

```

  /// Formats `args` according to specifications in `fmt` and writes the
  /// output to the file.
```

[↑ Back to docs](os_h_docs.md)

### `Formatting`

```
// Formatting library for C++ - optional OS-specific functionality
//
```

[↑ Back to docs](os_h_docs.md)

### `failure`

```
// Methods that are not declared with noexcept may throw
// fmt::system_error in case of failure. Note that some errors such as
// closing the file mu...
```

[↑ Back to docs](os_h_docs.md)

### `fast`

```

/// A fast buffered output stream for writing from a single thread. Writing from
/// multiple threads without external synchronization may result in ...
```

[↑ Back to docs](os_h_docs.md)

### `fcntl`

```
#  endif
#  if (FMT_HAS_INCLUDE(<fcntl.h>) || defined(__APPLE__) || \
       defined(__linux__)) &&                              \
```

[↑ Back to docs](os_h_docs.md)

### `fd_`

```
 private:
  int fd_;  // File descriptor.

```

[↑ Back to docs](os_h_docs.md)

### `fdopen`

```
  // this file object from the file.
  auto fdopen(const char* mode) -> buffered_file;

```

[↑ Back to docs](os_h_docs.md)

### `file`

```
 *     // This throws a system_error with the description
 *     //   cannot open file 'madeup': The system cannot find the file
 * specified.
```

[↑ Back to docs](os_h_docs.md)

### `file_`

```
 private:
  FILE* file_;

```

[↑ Back to docs](os_h_docs.md)

### `filename`

```
 *     // or similar (system message may vary).
 *     const char *filename = "madeup";
 *     LPOFSTRUCT of = LPOFSTRUCT();
```

[↑ Back to docs](os_h_docs.md)

### `find`

```
 *     // This throws a system_error with the description
 *     //   cannot open file 'madeup': The system cannot find the file
 * specified.
```

[↑ Back to docs](os_h_docs.md)

### `first`

```

  // Makes fd be the copy of this file descriptor, closing fd first if
  // necessary.
```

[↑ Back to docs](os_h_docs.md)

### `flush`

```

  inline void flush() {
    if (size() == 0) return;
```

[↑ Back to docs](os_h_docs.md)

### `fmt`

```

FMT_API std::system_error vwindows_error(int error_code, string_view fmt,
                                         format_args args);
```

[↑ Back to docs](os_h_docs.md)

### `following`

```
 *
 * You can use one of the following type aliases for common character types:
 *
```

[↑ Back to docs](os_h_docs.md)

### `for`

```
// Formatting library for C++ - optional OS-specific functionality
//
```

[↑ Back to docs](os_h_docs.md)

### `form`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](os_h_docs.md)

### `format`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](os_h_docs.md)

### `format_args`

```
FMT_API std::system_error vwindows_error(int error_code, string_view fmt,
                                         format_args args);

```

[↑ Back to docs](os_h_docs.md)

### `format_string`

```
  /// output to the file.
  template <typename... T> void print(format_string<T...> fmt, T&&... args) {
    vformat_to(appender(*this), fmt.str, vargs...
```

[↑ Back to docs](os_h_docs.md)

### `format_windows_error`

```
namespace detail {
FMT_API void format_windows_error(buffer<char>& out, int error_code,
                                  const char* message) noexcep...
```

[↑ Back to docs](os_h_docs.md)

### `formatted`

```
 *
 * where `<message>` is the formatted message and `<system-message>` is the
 * system message corresponding to the error code.
```

[↑ Back to docs](os_h_docs.md)

### `friend`

```

  friend class file;

```

[↑ Back to docs](os_h_docs.md)

### `from`

```
/**
 * A reference to a null-terminated string. It can be constructed from a C
 * string or `std::string`.
```

[↑ Back to docs](os_h_docs.md)

### `function`

```
// Formatting library for C++ - optional OS-specific functionality
//
```

[↑ Back to docs](os_h_docs.md)

### `functionality`

```
// Formatting library for C++ - optional OS-specific functionality
//
```

[↑ Back to docs](os_h_docs.md)

### `functions`

```

// Calls to system functions are wrapped in FMT_SYSTEM for testability.
#ifdef FMT_SYSTEM
```

[↑ Back to docs](os_h_docs.md)


## G

### `GetLastError`

```
 * system message corresponding to the error code.
 * `error_code` is a Windows error code as given by `GetLastError`.
 * If `error_code` is not a val...
```

[↑ Back to docs](os_h_docs.md)

### `get`

```
  // Returns the pointer to a FILE object representing this file.
  inline auto get() const noexcept -> FILE* { return file_; }

```

[↑ Back to docs](os_h_docs.md)

### `getpagesize`

```
// Returns the memory page size.
auto getpagesize() -> long;

```

[↑ Back to docs](os_h_docs.md)

### `given`

```
 * system message corresponding to the error code.
 * `error_code` is a Windows error code as given by `GetLastError`.
 * If `error_code` is not a val...
```

[↑ Back to docs](os_h_docs.md)

### `grow`

```

  static void grow(buffer<char>& buf, size_t);

```

[↑ Back to docs](os_h_docs.md)

### `guide`

```
 *
 *     auto out = fmt::output_file("guide.txt");
 *     out.print("Don't {}", "Panic");
```

[↑ Back to docs](os_h_docs.md)


## H

### `HFILE`

```
 *     LPOFSTRUCT of = LPOFSTRUCT();
 *     HFILE file = OpenFile(filename, &of, OF_READ);
 *     if (file == HFILE_ERROR) {
```

[↑ Back to docs](os_h_docs.md)

### `HFILE_ERROR`

```
 *     HFILE file = OpenFile(filename, &of, OF_READ);
 *     if (file == HFILE_ERROR) {
 *       throw fmt::windows_error(GetLastError(),
```

[↑ Back to docs](os_h_docs.md)

### `handler`

```
// than an exception. You can get standard behavior by overriding the
// invalid parameter handler with _set_invalid_parameter_handler.
class FMT_API ...
```

[↑ Back to docs](os_h_docs.md)

### `has`

```

  // Returns the file size. The size has signed type for consistency with
  // stat::st_size.
```

[↑ Back to docs](os_h_docs.md)

### `html`

```
 * - `<integer>`: Flags passed to [open](
 *   https://pubs.opengroup.org/onlinepubs/007904875/functions/open.html)
 *   (`file::WRONLY | file::CREATE...
```

[↑ Back to docs](os_h_docs.md)

### `https`

```
 * - `<integer>`: Flags passed to [open](
 *   https://pubs.opengroup.org/onlinepubs/007904875/functions/open.html)
 *   (`file::WRONLY | file::CREATE...
```

[↑ Back to docs](os_h_docs.md)


## I

### `Intel`

```

// Intel has a bug that results in failure to deduce a constructor
// for empty parameter packs.
```

[↑ Back to docs](os_h_docs.md)

### `ifdef`

```
// Calls to system functions are wrapped in FMT_SYSTEM for testability.
#ifdef FMT_SYSTEM
#  define FMT_HAS_SYSTEM
```

[↑ Back to docs](os_h_docs.md)

### `ifndef`

```

#ifndef FMT_OS_H_
#define FMT_OS_H_
```

[↑ Back to docs](os_h_docs.md)

### `include`

```

#include "format.h"

```

[↑ Back to docs](os_h_docs.md)

### `information`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](os_h_docs.md)

### `inline`

```
#else
inline auto system_category() noexcept -> const std::error_category& {
  return std::system_category();
```

[↑ Back to docs](os_h_docs.md)

### `int`

```

  /// Returns the pointer to a C string.
  auto c_str() const -> const Char* { return data_; }
```

[↑ Back to docs](os_h_docs.md)

### `integer`

```
 *
 * - `<integer>`: Flags passed to [open](
 *   https://pubs.opengroup.org/onlinepubs/007904875/functions/open.html)
```

[↑ Back to docs](os_h_docs.md)

### `into`

```

  // Attempts to read count bytes from the file into the specified buffer.
  auto read(void* buffer, size_t count) -> size_t;
```

[↑ Back to docs](os_h_docs.md)

### `invalid`

```
// than an exception. You can get standard behavior by overriding the
// invalid parameter handler with _set_invalid_parameter_handler.
class FMT_API ...
```

[↑ Back to docs](os_h_docs.md)

### `is`

```
 *
 * This class is most useful as a parameter type for functions that wrap C APIs.
 */
```

[↑ Back to docs](os_h_docs.md)

### `is_locking`

```
    fmt::vargs<T...> vargs = {{args...}};
    detail::is_locking<T...>() ? fmt::vprint_buffered(file_, fmt, vargs)
                               : fm...
```

[↑ Back to docs](os_h_docs.md)


## L

### `LC_NUMERIC_MASK`

```
#  if FMT_HAS_INCLUDE(<xlocale.h>)
#    include <xlocale.h>  // LC_NUMERIC_MASK on macOS
#  endif
```

[↑ Back to docs](os_h_docs.md)

### `LPOFSTRUCT`

```
 *     const char *filename = "madeup";
 *     LPOFSTRUCT of = LPOFSTRUCT();
 *     HFILE file = OpenFile(filename, &of, OF_READ);
```

[↑ Back to docs](os_h_docs.md)

### `library`

```
// Formatting library for C++ - optional OS-specific functionality
//
```

[↑ Back to docs](os_h_docs.md)

### `license`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](os_h_docs.md)

### `like`

```
 * If `error_code` is not a valid error code such as -1, the system message
 * will look like "error -1".
 *
```

[↑ Back to docs](os_h_docs.md)

### `long`

```
  // stat::st_size.
  auto size() const -> long long;

```

[↑ Back to docs](os_h_docs.md)

### `look`

```
 * If `error_code` is not a valid error code such as -1, the system message
 * will look like "error -1".
 *
```

[↑ Back to docs](os_h_docs.md)


## M

### `Makes`

```

  // Makes fd be the copy of this file descriptor, closing fd first if
  // necessary.
```

[↑ Back to docs](os_h_docs.md)

### `Methods`

```
// A file. Closed file is represented by a file object with descriptor -1.
// Methods that are not declared with noexcept may throw
// fmt::system_err...
```

[↑ Back to docs](os_h_docs.md)

### `Move`

```

  // Move assignment is not noexcept because close may throw.
  inline auto operator=(file&& other) -> file& {
```

[↑ Back to docs](os_h_docs.md)

### `madeup`

```
 *     // This throws a system_error with the description
 *     //   cannot open file 'madeup': The system cannot find the file
 * specified.
```

[↑ Back to docs](os_h_docs.md)

### `may`

```
 * specified.
 *     // or similar (system message may vary).
 *     const char *filename = "madeup";
```

[↑ Back to docs](os_h_docs.md)

### `memory`

```

// Returns the memory page size.
auto getpagesize() -> long;
```

[↑ Back to docs](os_h_docs.md)

### `message`

```
FMT_API void format_windows_error(buffer<char>& out, int error_code,
                                  const char* message) noexcept;
}
```

[↑ Back to docs](os_h_docs.md)

### `mode`

```
  // Opens a file.
  FMT_API buffered_file(cstring_view filename, cstring_view mode);

```

[↑ Back to docs](os_h_docs.md)

### `most`

```
 *
 * This class is most useful as a parameter type for functions that wrap C APIs.
 */
```

[↑ Back to docs](os_h_docs.md)

### `multiple`

```
// fmt::system_error in case of failure. Note that some errors such as
// closing the file multiple times will cause a crash on Windows rather
// than...
```

[↑ Back to docs](os_h_docs.md)


## N

### `Note`

```
// Methods that are not declared with noexcept may throw
// fmt::system_error in case of failure. Note that some errors such as
// closing the file mu...
```

[↑ Back to docs](os_h_docs.md)

### `namespace`

```

namespace detail {
FMT_API void format_windows_error(buffer<char>& out, int error_code,
```

[↑ Back to docs](os_h_docs.md)

### `necessary`

```
  // Makes fd be the copy of this file descriptor, closing fd first if
  // necessary.
  void dup2(int fd);
```

[↑ Back to docs](os_h_docs.md)

### `new_oflag`

```
  template <typename... T>
  ostream_params(T... params, int new_oflag) : ostream_params(params...) {
    oflag = new_oflag;
```

[↑ Back to docs](os_h_docs.md)

### `noexcept`

```
#ifdef _WIN32
FMT_API const std::error_category& system_category() noexcept;

```

[↑ Back to docs](os_h_docs.md)

### `not`

```
 * `error_code` is a Windows error code as given by `GetLastError`.
 * If `error_code` is not a valid error code such as -1, the system message
 * wil...
```

[↑ Back to docs](os_h_docs.md)

### `null`

```
/**
 * A reference to a null-terminated string. It can be constructed from a C
 * string or `std::string`.
```

[↑ Back to docs](os_h_docs.md)

### `nullptr`

```
  // Constructs a buffered_file object which doesn't represent any file.
  inline buffered_file() noexcept : file_(nullptr) {}

```

[↑ Back to docs](os_h_docs.md)


## O

### `OF_READ`

```
 *     LPOFSTRUCT of = LPOFSTRUCT();
 *     HFILE file = OpenFile(filename, &of, OF_READ);
 *     if (file == HFILE_ERROR) {
```

[↑ Back to docs](os_h_docs.md)

### `O_APPEND`

```
    CREATE = FMT_POSIX(O_CREAT),   // Create if the file doesn't exist.
    APPEND = FMT_POSIX(O_APPEND),  // Open in append mode.
    TRUNC = FMT_POS...
```

[↑ Back to docs](os_h_docs.md)

### `O_CREAT`

```
    RDWR = FMT_POSIX(O_RDWR),      // Open for reading and writing.
    CREATE = FMT_POSIX(O_CREAT),   // Create if the file doesn't exist.
    APPEND...
```

[↑ Back to docs](os_h_docs.md)

### `O_RDONLY`

```
       (WINAPI_FAMILY == WINAPI_FAMILY_DESKTOP_APP))
#    include <fcntl.h>  // for O_RDONLY
#    define FMT_USE_FCNTL 1
```

[↑ Back to docs](os_h_docs.md)

### `O_RDWR`

```
    WRONLY = FMT_POSIX(O_WRONLY),  // Open for writing only.
    RDWR = FMT_POSIX(O_RDWR),      // Open for reading and writing.
    CREATE = FMT_POSI...
```

[↑ Back to docs](os_h_docs.md)

### `O_TRUNC`

```
    APPEND = FMT_POSIX(O_APPEND),  // Open in append mode.
    TRUNC = FMT_POSIX(O_TRUNC)     // Truncate the content of the file.
  };
```

[↑ Back to docs](os_h_docs.md)

### `O_WRONLY`

```
    RDONLY = FMT_POSIX(O_RDONLY),  // Open for reading only.
    WRONLY = FMT_POSIX(O_WRONLY),  // Open for writing only.
    RDWR = FMT_POSIX(O_RDWR)...
```

[↑ Back to docs](os_h_docs.md)

### `Open`

```
 *     LPOFSTRUCT of = LPOFSTRUCT();
 *     HFILE file = OpenFile(filename, &of, OF_READ);
 *     if (file == HFILE_ERROR) {
```

[↑ Back to docs](os_h_docs.md)

### `OpenFile`

```
 *     LPOFSTRUCT of = LPOFSTRUCT();
 *     HFILE file = OpenFile(filename, &of, OF_READ);
 *     if (file == HFILE_ERROR) {
```

[↑ Back to docs](os_h_docs.md)

### `Opens`

```

  // Opens a file.
  FMT_API buffered_file(cstring_view filename, cstring_view mode);
```

[↑ Back to docs](os_h_docs.md)

### `Output`

```
 *   (`file::WRONLY | file::CREATE | file::TRUNC` by default)
 * - `buffer_size=<integer>`: Output buffer size
 *
```

[↑ Back to docs](os_h_docs.md)

### `object`

```
 public:
  /// Constructs a string reference object from a C string.
  basic_cstring_view(const Char* s) : data_(s) {}
```

[↑ Back to docs](os_h_docs.md)

### `objects`

```

  // Creates a pipe setting up read_end and write_end file objects for reading
  // and writing respectively.
```

[↑ Back to docs](os_h_docs.md)

### `oflag`

```
 public:
  // Possible values for the oflag argument to the constructor.
  enum {
```

[↑ Back to docs](os_h_docs.md)

### `one`

```
 *
 * You can use one of the following type aliases for common character types:
 *
```

[↑ Back to docs](os_h_docs.md)

### `onlinepubs`

```
 * - `<integer>`: Flags passed to [open](
 *   https://pubs.opengroup.org/onlinepubs/007904875/functions/open.html)
 *   (`file::WRONLY | file::CREATE...
```

[↑ Back to docs](os_h_docs.md)

### `only`

```
  enum {
    RDONLY = FMT_POSIX(O_RDONLY),  // Open for reading only.
    WRONLY = FMT_POSIX(O_WRONLY),  // Open for writing only.
```

[↑ Back to docs](os_h_docs.md)

### `open`

```
 *     // This throws a system_error with the description
 *     //   cannot open file 'madeup': The system cannot find the file
 * specified.
```

[↑ Back to docs](os_h_docs.md)

### `open_windows_file`

```
  // wcstring_view filename. Windows only.
  static file open_windows_file(wcstring_view path, int oflag);
#  endif
```

[↑ Back to docs](os_h_docs.md)

### `opengroup`

```
 * - `<integer>`: Flags passed to [open](
 *   https://pubs.opengroup.org/onlinepubs/007904875/functions/open.html)
 *   (`file::WRONLY | file::CREATE...
```

[↑ Back to docs](os_h_docs.md)

### `operator`

```
  buffered_file(const buffered_file&) = delete;
  void operator=(const buffered_file&) = delete;

```

[↑ Back to docs](os_h_docs.md)

### `optional`

```
// Formatting library for C++ - optional OS-specific functionality
//
```

[↑ Back to docs](os_h_docs.md)

### `org`

```
 * - `<integer>`: Flags passed to [open](
 *   https://pubs.opengroup.org/onlinepubs/007904875/functions/open.html)
 *   (`file::WRONLY | file::CREATE...
```

[↑ Back to docs](os_h_docs.md)

### `ostream`

```

struct ostream_params {
  int oflag = file::WRONLY | file::CREATE | file::TRUNC;
```

[↑ Back to docs](os_h_docs.md)

### `ostream_params`

```

struct ostream_params {
  int oflag = file::WRONLY | file::CREATE | file::TRUNC;
```

[↑ Back to docs](os_h_docs.md)

### `other`

```
 public:
  inline buffered_file(buffered_file&& other) noexcept : file_(other.file_) {
    other.file_ = nullptr;
```

[↑ Back to docs](os_h_docs.md)

### `out`

```
#  if defined(_WIN32) && !defined(__MINGW32__)
// Fix warnings about deprecated symbols.
#    define FMT_POSIX(call) _##call
```

[↑ Back to docs](os_h_docs.md)

### `output`

```

/// A fast buffered output stream for writing from a single thread. Writing from
/// multiple threads without external synchronization may result in ...
```

[↑ Back to docs](os_h_docs.md)

### `output_file`

```
  template <typename... T>
  friend auto output_file(cstring_view path, T... params) -> ostream;

```

[↑ Back to docs](os_h_docs.md)

### `overriding`

```
// closing the file multiple times will cause a crash on Windows rather
// than an exception. You can get standard behavior by overriding the
// inval...
```

[↑ Back to docs](os_h_docs.md)


## P

### `Panic`

```
 *     auto out = fmt::output_file("guide.txt");
 *     out.print("Don't {}", "Panic");
 */
```

[↑ Back to docs](os_h_docs.md)

### `Possible`

```
 public:
  // Possible values for the oflag argument to the constructor.
  enum {
```

[↑ Back to docs](os_h_docs.md)

### `packs`

```
// Intel has a bug that results in failure to deduce a constructor
// for empty parameter packs.
#  if defined(__INTEL_COMPILER) && __INTEL_COMPILER <...
```

[↑ Back to docs](os_h_docs.md)

### `page`

```

// Returns the memory page size.
auto getpagesize() -> long;
```

[↑ Back to docs](os_h_docs.md)

### `parameter`

```
 *
 * This class is most useful as a parameter type for functions that wrap C APIs.
 */
```

[↑ Back to docs](os_h_docs.md)

### `parameters`

```
/**
 * Opens a file for writing. Supported parameters passed in `params`:
 *
```

[↑ Back to docs](os_h_docs.md)

### `params`

```

struct ostream_params {
  int oflag = file::WRONLY | file::CREATE | file::TRUNC;
```

[↑ Back to docs](os_h_docs.md)

### `passed`

```
/**
 * Opens a file for writing. Supported parameters passed in `params`:
 *
```

[↑ Back to docs](os_h_docs.md)

### `path`

```
  // Opens a file and constructs a file object representing this file.
  file(cstring_view path, int oflag);

```

[↑ Back to docs](os_h_docs.md)

### `pipe`

```
#ifndef FMT_USE_FCNTL
// UWP doesn't provide _pipe.
#  if FMT_HAS_INCLUDE("winapifamily.h")
```

[↑ Back to docs](os_h_docs.md)

### `platforms`

```

// std::system is not available on some platforms such as iOS (#2248).
#ifdef __OSX__
```

[↑ Back to docs](os_h_docs.md)

### `pointer`

```

  /// Returns the pointer to a C string.
  auto c_str() const -> const Char* { return data_; }
```

[↑ Back to docs](os_h_docs.md)

### `present`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](os_h_docs.md)

### `print`

```
  template <typename... T>
  inline void print(string_view fmt, const T&... args) {
    fmt::vargs<T...> vargs = {{args...}};
```

[↑ Back to docs](os_h_docs.md)

### `private`

```
template <typename Char> class basic_cstring_view {
 private:
  const Char* data_;
```

[↑ Back to docs](os_h_docs.md)

### `provide`

```
#ifndef FMT_USE_FCNTL
// UWP doesn't provide _pipe.
#  if FMT_HAS_INCLUDE("winapifamily.h")
```

[↑ Back to docs](os_h_docs.md)

### `public`

```

 public:
  /// Constructs a string reference object from a C string.
```

[↑ Back to docs](os_h_docs.md)

### `pubs`

```
 * - `<integer>`: Flags passed to [open](
 *   https://pubs.opengroup.org/onlinepubs/007904875/functions/open.html)
 *   (`file::WRONLY | file::CREATE...
```

[↑ Back to docs](os_h_docs.md)


## R

### `RDONLY`

```
       (WINAPI_FAMILY == WINAPI_FAMILY_DESKTOP_APP))
#    include <fcntl.h>  // for O_RDONLY
#    define FMT_USE_FCNTL 1
```

[↑ Back to docs](os_h_docs.md)

### `RDWR`

```
    WRONLY = FMT_POSIX(O_WRONLY),  // Open for writing only.
    RDWR = FMT_POSIX(O_RDWR),      // Open for reading and writing.
    CREATE = FMT_POSI...
```

[↑ Back to docs](os_h_docs.md)

### `Reports`

```

// Reports a Windows error without throwing an exception.
// Can be used to report errors from destructors.
```

[↑ Back to docs](os_h_docs.md)

### `Retries`

```

// Retries the expression while it evaluates to error_result and errno
// equals to EINTR.
```

[↑ Back to docs](os_h_docs.md)

### `Returns`

```

  /// Returns the pointer to a C string.
  auto c_str() const -> const Char* { return data_; }
```

[↑ Back to docs](os_h_docs.md)

### `race`

```
/// A fast buffered output stream for writing from a single thread. Writing from
/// multiple threads without external synchronization may result in a...
```

[↑ Back to docs](os_h_docs.md)

### `rather`

```
// fmt::system_error in case of failure. Note that some errors such as
// closing the file multiple times will cause a crash on Windows rather
// than...
```

[↑ Back to docs](os_h_docs.md)

### `read`

```
  enum {
    RDONLY = FMT_POSIX(O_RDONLY),  // Open for reading only.
    WRONLY = FMT_POSIX(O_WRONLY),  // Open for writing only.
```

[↑ Back to docs](os_h_docs.md)

### `read_end`

```
struct FMT_API pipe {
  file read_end;
  file write_end;
```

[↑ Back to docs](os_h_docs.md)

### `reading`

```
  enum {
    RDONLY = FMT_POSIX(O_RDONLY),  // Open for reading only.
    WRONLY = FMT_POSIX(O_WRONLY),  // Open for writing only.
```

[↑ Back to docs](os_h_docs.md)

### `refer`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](os_h_docs.md)

### `reference`

```
/**
 * A reference to a null-terminated string. It can be constructed from a C
 * string or `std::string`.
```

[↑ Back to docs](os_h_docs.md)

### `report`

```
// Reports a Windows error without throwing an exception.
// Can be used to report errors from destructors.
FMT_API void report_windows_error(int erro...
```

[↑ Back to docs](os_h_docs.md)

### `report_windows_error`

```
// Can be used to report errors from destructors.
FMT_API void report_windows_error(int error_code, const char* message) noexcept;
#else
```

[↑ Back to docs](os_h_docs.md)

### `represent`

```

  // Constructs a buffered_file object which doesn't represent any file.
  inline buffered_file() noexcept : file_(nullptr) {}
```

[↑ Back to docs](os_h_docs.md)

### `represented`

```

// A file. Closed file is represented by a file object with descriptor -1.
// Methods that are not declared with noexcept may throw
```

[↑ Back to docs](os_h_docs.md)

### `representing`

```

  // Returns the pointer to a FILE object representing this file.
  inline auto get() const noexcept -> FILE* { return file_; }
```

[↑ Back to docs](os_h_docs.md)

### `represents`

```

  // Destroys the object closing the file it represents if any.
  FMT_API ~buffered_file() noexcept;
```

[↑ Back to docs](os_h_docs.md)

### `reserved`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](os_h_docs.md)

### `respectively`

```
  // Creates a pipe setting up read_end and write_end file objects for reading
  // and writing respectively.
  pipe();
```

[↑ Back to docs](os_h_docs.md)

### `result`

```

// Retries the expression while it evaluates to error_result and errno
// equals to EINTR.
```

[↑ Back to docs](os_h_docs.md)

### `results`

```

// Intel has a bug that results in failure to deduce a constructor
// for empty parameter packs.
```

[↑ Back to docs](os_h_docs.md)

### `return`

```
  /// Returns the pointer to a C string.
  auto c_str() const -> const Char* { return data_; }
};
```

[↑ Back to docs](os_h_docs.md)

### `returns`

```

  // Duplicates a file descriptor with the dup function and returns
  // the duplicate as a file object.
```

[↑ Back to docs](os_h_docs.md)

### `rights`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](os_h_docs.md)


## S

### `S`

```
// Formatting library for C++ - optional OS-specific functionality
//
```

[↑ Back to docs](os_h_docs.md)

### `Supported`

```
/**
 * Opens a file for writing. Supported parameters passed in `params`:
 *
```

[↑ Back to docs](os_h_docs.md)

### `say`

```
template <typename S, typename... Args, typename Char = char_t<S>>
void say(const S& fmt, Args&&... args) {
  std::system(format("say \"{}\"", format(...
```

[↑ Back to docs](os_h_docs.md)

### `setting`

```

  // Creates a pipe setting up read_end and write_end file objects for reading
  // and writing respectively.
```

[↑ Back to docs](os_h_docs.md)

### `signed`

```

  // Returns the file size. The size has signed type for consistency with
  // stat::st_size.
```

[↑ Back to docs](os_h_docs.md)

### `similar`

```
 * specified.
 *     // or similar (system message may vary).
 *     const char *filename = "madeup";
```

[↑ Back to docs](os_h_docs.md)

### `single`

```

/// A fast buffered output stream for writing from a single thread. Writing from
/// multiple threads without external synchronization may result in ...
```

[↑ Back to docs](os_h_docs.md)

### `size`

```

  // Returns the file size. The size has signed type for consistency with
  // stat::st_size.
```

[↑ Back to docs](os_h_docs.md)

### `size_t`

```
  // Attempts to read count bytes from the file into the specified buffer.
  auto read(void* buffer, size_t count) -> size_t;

```

[↑ Back to docs](os_h_docs.md)

### `sizeof`

```
    if (size() == 0) return;
    file_.write(data(), size() * sizeof(data()[0]));
    clear();
```

[↑ Back to docs](os_h_docs.md)

### `some`

```

// std::system is not available on some platforms such as iOS (#2248).
#ifdef __OSX__
```

[↑ Back to docs](os_h_docs.md)

### `specific`

```
// Formatting library for C++ - optional OS-specific functionality
//
```

[↑ Back to docs](os_h_docs.md)

### `specifications`

```

  /// Formats `args` according to specifications in `fmt` and writes the
  /// output to the file.
```

[↑ Back to docs](os_h_docs.md)

### `specified`

```
 *     //   cannot open file 'madeup': The system cannot find the file
 * specified.
 *     // or similar (system message may vary).
```

[↑ Back to docs](os_h_docs.md)

### `st_size`

```
  // Returns the file size. The size has signed type for consistency with
  // stat::st_size.
  auto size() const -> long long;
```

[↑ Back to docs](os_h_docs.md)

### `standard`

```
// closing the file multiple times will cause a crash on Windows rather
// than an exception. You can get standard behavior by overriding the
// inval...
```

[↑ Back to docs](os_h_docs.md)

### `stat`

```
  // Returns the file size. The size has signed type for consistency with
  // stat::st_size.
  auto size() const -> long long;
```

[↑ Back to docs](os_h_docs.md)

### `static`

```
  // the duplicate as a file object.
  static auto dup(int fd) -> file;

```

[↑ Back to docs](os_h_docs.md)

### `std`

```
#  include <cerrno>
#  include <cstddef>
#  include <cstdio>
```

[↑ Back to docs](os_h_docs.md)

### `str`

```
/**
 * A reference to a null-terminated string. It can be constructed from a C
 * string or `std::string`.
```

[↑ Back to docs](os_h_docs.md)

### `stream`

```

struct ostream_params {
  int oflag = file::WRONLY | file::CREATE | file::TRUNC;
```

[↑ Back to docs](os_h_docs.md)

### `string`

```
/**
 * A reference to a null-terminated string. It can be constructed from a C
 * string or `std::string`.
```

[↑ Back to docs](os_h_docs.md)

### `string_view`

```
 * +===============+=============================+
 * | cstring_view  | basic_cstring_view<char>    |
 * +---------------+----------------------------...
```

[↑ Back to docs](os_h_docs.md)

### `struct`

```
/**
 * A reference to a null-terminated string. It can be constructed from a C
 * string or `std::string`.
```

[↑ Back to docs](os_h_docs.md)

### `such`

```
 * `error_code` is a Windows error code as given by `GetLastError`.
 * If `error_code` is not a valid error code such as -1, the system message
 * wil...
```

[↑ Back to docs](os_h_docs.md)

### `symbols`

```
#  if defined(_WIN32) && !defined(__MINGW32__)
// Fix warnings about deprecated symbols.
#    define FMT_POSIX(call) _##call
```

[↑ Back to docs](os_h_docs.md)

### `synchronization`

```
/// A fast buffered output stream for writing from a single thread. Writing from
/// multiple threads without external synchronization may result in a...
```

[↑ Back to docs](os_h_docs.md)

### `system`

```
#  include <cstdio>
#  include <system_error>  // std::system_error

```

[↑ Back to docs](os_h_docs.md)

### `system_category`

```
#ifdef _WIN32
FMT_API const std::error_category& system_category() noexcept;

```

[↑ Back to docs](os_h_docs.md)

### `system_error`

```
#  include <cstdio>
#  include <system_error>  // std::system_error

```

[↑ Back to docs](os_h_docs.md)


## T

### `T`

```

#ifndef FMT_OS_H_
#define FMT_OS_H_
```

[↑ Back to docs](os_h_docs.md)

### `TRUNC`

```
    APPEND = FMT_POSIX(O_APPEND),  // Open in append mode.
    TRUNC = FMT_POSIX(O_TRUNC)     // Truncate the content of the file.
  };
```

[↑ Back to docs](os_h_docs.md)

### `The`

```
 *     // This throws a system_error with the description
 *     //   cannot open file 'madeup': The system cannot find the file
 * specified.
```

[↑ Back to docs](os_h_docs.md)

### `This`

```
 *
 * This class is most useful as a parameter type for functions that wrap C APIs.
 */
```

[↑ Back to docs](os_h_docs.md)

### `Truncate`

```
    APPEND = FMT_POSIX(O_APPEND),  // Open in append mode.
    TRUNC = FMT_POSIX(O_TRUNC)     // Truncate the content of the file.
  };
```

[↑ Back to docs](os_h_docs.md)

### `Type`

```
 * +---------------+-----------------------------+
 * | Type          | Definition                  |
 * +===============+============================...
```

[↑ Back to docs](os_h_docs.md)

### `template`

```
 */
template <typename Char> class basic_cstring_view {
 private:
```

[↑ Back to docs](os_h_docs.md)

### `terminated`

```
/**
 * A reference to a null-terminated string. It can be constructed from a C
 * string or `std::string`.
```

[↑ Back to docs](os_h_docs.md)

### `testability`

```

// Calls to system functions are wrapped in FMT_SYSTEM for testability.
#ifdef FMT_SYSTEM
```

[↑ Back to docs](os_h_docs.md)

### `than`

```
// closing the file multiple times will cause a crash on Windows rather
// than an exception. You can get standard behavior by overriding the
// inval...
```

[↑ Back to docs](os_h_docs.md)

### `that`

```
 *
 * This class is most useful as a parameter type for functions that wrap C APIs.
 */
```

[↑ Back to docs](os_h_docs.md)

### `the`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](os_h_docs.md)

### `this`

```
    other.file_ = nullptr;
    return *this;
  }
```

[↑ Back to docs](os_h_docs.md)

### `thread`

```

/// A fast buffered output stream for writing from a single thread. Writing from
/// multiple threads without external synchronization may result in ...
```

[↑ Back to docs](os_h_docs.md)

### `threads`

```
/// A fast buffered output stream for writing from a single thread. Writing from
/// multiple threads without external synchronization may result in a...
```

[↑ Back to docs](os_h_docs.md)

### `throw`

```
 *
 *     // This throws a system_error with the description
 *     //   cannot open file 'madeup': The system cannot find the file
```

[↑ Back to docs](os_h_docs.md)

### `throwing`

```

// Reports a Windows error without throwing an exception.
// Can be used to report errors from destructors.
```

[↑ Back to docs](os_h_docs.md)

### `throws`

```
 *
 *     // This throws a system_error with the description
 *     //   cannot open file 'madeup': The system cannot find the file
```

[↑ Back to docs](os_h_docs.md)

### `times`

```
// fmt::system_error in case of failure. Note that some errors such as
// closing the file multiple times will cause a crash on Windows rather
// than...
```

[↑ Back to docs](os_h_docs.md)

### `txt`

```
 *
 *     auto out = fmt::output_file("guide.txt");
 *     out.print("Don't {}", "Panic");
```

[↑ Back to docs](os_h_docs.md)

### `type`

```
 *
 * You can use one of the following type aliases for common character types:
 *
```

[↑ Back to docs](os_h_docs.md)

### `typename`

```
 */
template <typename Char> class basic_cstring_view {
 private:
```

[↑ Back to docs](os_h_docs.md)

### `types`

```
 *
 * You can use one of the following type aliases for common character types:
 *
```

[↑ Back to docs](os_h_docs.md)


## U

### `UWP`

```
#ifndef FMT_USE_FCNTL
// UWP doesn't provide _pipe.
#  if FMT_HAS_INCLUDE("winapifamily.h")
```

[↑ Back to docs](os_h_docs.md)

### `use`

```
 *
 * You can use one of the following type aliases for common character types:
 *
```

[↑ Back to docs](os_h_docs.md)

### `used`

```
// Reports a Windows error without throwing an exception.
// Can be used to report errors from destructors.
FMT_API void report_windows_error(int erro...
```

[↑ Back to docs](os_h_docs.md)

### `useful`

```
 *
 * This class is most useful as a parameter type for functions that wrap C APIs.
 */
```

[↑ Back to docs](os_h_docs.md)

### `using`

```

using cstring_view = basic_cstring_view<char>;
using wcstring_view = basic_cstring_view<wchar_t>;
```

[↑ Back to docs](os_h_docs.md)


## V

### `Victor`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](os_h_docs.md)

### `val`

```

// Retries the expression while it evaluates to error_result and errno
// equals to EINTR.
```

[↑ Back to docs](os_h_docs.md)

### `valid`

```
 * `error_code` is a Windows error code as given by `GetLastError`.
 * If `error_code` is not a valid error code such as -1, the system message
 * wil...
```

[↑ Back to docs](os_h_docs.md)

### `value`

```
 public:
  // Possible values for the oflag argument to the constructor.
  enum {
```

[↑ Back to docs](os_h_docs.md)

### `values`

```
 public:
  // Possible values for the oflag argument to the constructor.
  enum {
```

[↑ Back to docs](os_h_docs.md)

### `vargs`

```
    -> std::system_error {
  return vwindows_error(error_code, message, vargs<T...>{{args...}});
}
```

[↑ Back to docs](os_h_docs.md)

### `vary`

```
 * specified.
 *     // or similar (system message may vary).
 *     const char *filename = "madeup";
```

[↑ Back to docs](os_h_docs.md)

### `vformat_to`

```
  template <typename... T> void print(format_string<T...> fmt, T&&... args) {
    vformat_to(appender(*this), fmt.str, vargs<T...>{{args...}});
  }
```

[↑ Back to docs](os_h_docs.md)

### `void`

```
namespace detail {
FMT_API void format_windows_error(buffer<char>& out, int error_code,
                                  const char* message) noexcep...
```

[↑ Back to docs](os_h_docs.md)

### `vprint`

```
    fmt::vargs<T...> vargs = {{args...}};
    detail::is_locking<T...>() ? fmt::vprint_buffered(file_, fmt, vargs)
                               : fm...
```

[↑ Back to docs](os_h_docs.md)

### `vprint_buffered`

```
    fmt::vargs<T...> vargs = {{args...}};
    detail::is_locking<T...>() ? fmt::vprint_buffered(file_, fmt, vargs)
                               : fm...
```

[↑ Back to docs](os_h_docs.md)

### `vwindows_error`

```

FMT_API std::system_error vwindows_error(int error_code, string_view fmt,
                                         format_args args);
```

[↑ Back to docs](os_h_docs.md)


## W

### `WINAPI_FAMILY`

```
       defined(__linux__)) &&                              \
      (!defined(WINAPI_FAMILY) ||                          \
       (WINAPI_FAMILY == WIN...
```

[↑ Back to docs](os_h_docs.md)

### `WINAPI_FAMILY_DESKTOP_APP`

```
      (!defined(WINAPI_FAMILY) ||                          \
       (WINAPI_FAMILY == WINAPI_FAMILY_DESKTOP_APP))
#    include <fcntl.h>  // for O_RDO...
```

[↑ Back to docs](os_h_docs.md)

### `WRONLY`

```
    RDONLY = FMT_POSIX(O_RDONLY),  // Open for reading only.
    WRONLY = FMT_POSIX(O_WRONLY),  // Open for writing only.
    RDWR = FMT_POSIX(O_RDWR)...
```

[↑ Back to docs](os_h_docs.md)

### `Windows`

```
 * system message corresponding to the error code.
 * `error_code` is a Windows error code as given by `GetLastError`.
 * If `error_code` is not a val...
```

[↑ Back to docs](os_h_docs.md)

### `Writing`

```

/// A fast buffered output stream for writing from a single thread. Writing from
/// multiple threads without external synchronization may result in ...
```

[↑ Back to docs](os_h_docs.md)

### `warnings`

```
#  if defined(_WIN32) && !defined(__MINGW32__)
// Fix warnings about deprecated symbols.
#    define FMT_POSIX(call) _##call
```

[↑ Back to docs](os_h_docs.md)

### `wchar_t`

```
 * +---------------+-----------------------------+
 * | wcstring_view | basic_cstring_view<wchar_t> |
 * +---------------+----------------------------...
```

[↑ Back to docs](os_h_docs.md)

### `wcstring_view`

```
 * +---------------+-----------------------------+
 * | wcstring_view | basic_cstring_view<wchar_t> |
 * +---------------+----------------------------...
```

[↑ Back to docs](os_h_docs.md)

### `where`

```
 *
 * where `<message>` is the formatted message and `<system-message>` is the
 * system message corresponding to the error code.
```

[↑ Back to docs](os_h_docs.md)

### `which`

```

  // Constructs a buffered_file object which doesn't represent any file.
  inline buffered_file() noexcept : file_(nullptr) {}
```

[↑ Back to docs](os_h_docs.md)

### `while`

```

// Retries the expression while it evaluates to error_result and errno
// equals to EINTR.
```

[↑ Back to docs](os_h_docs.md)

### `will`

```
 * If `error_code` is not a valid error code such as -1, the system message
 * will look like "error -1".
 *
```

[↑ Back to docs](os_h_docs.md)

### `winapifamily`

```
// UWP doesn't provide _pipe.
#  if FMT_HAS_INCLUDE("winapifamily.h")
#    include <winapifamily.h>
```

[↑ Back to docs](os_h_docs.md)

### `windows_error`

```
namespace detail {
FMT_API void format_windows_error(buffer<char>& out, int error_code,
                                  const char* message) noexcep...
```

[↑ Back to docs](os_h_docs.md)

### `with`

```
/**
 * Constructs a `std::system_error` object with the description of the form
 *
```

[↑ Back to docs](os_h_docs.md)

### `without`

```

// Reports a Windows error without throwing an exception.
// Can be used to report errors from destructors.
```

[↑ Back to docs](os_h_docs.md)

### `wrap`

```

// Calls to system functions are wrapped in FMT_SYSTEM for testability.
#ifdef FMT_SYSTEM
```

[↑ Back to docs](os_h_docs.md)

### `wrapped`

```

// Calls to system functions are wrapped in FMT_SYSTEM for testability.
#ifdef FMT_SYSTEM
```

[↑ Back to docs](os_h_docs.md)

### `write`

```

  // Attempts to write count bytes from the specified buffer to the file.
  auto write(const void* buffer, size_t count) -> size_t;
```

[↑ Back to docs](os_h_docs.md)

### `write_end`

```
  file read_end;
  file write_end;

```

[↑ Back to docs](os_h_docs.md)

### `writer`

```

  operator writer() {
    detail::buffer<char>& buf = *this;
```

[↑ Back to docs](os_h_docs.md)

### `writes`

```

  /// Formats `args` according to specifications in `fmt` and writes the
  /// output to the file.
```

[↑ Back to docs](os_h_docs.md)

### `writing`

```
    RDONLY = FMT_POSIX(O_RDONLY),  // Open for reading only.
    WRONLY = FMT_POSIX(O_WRONLY),  // Open for writing only.
    RDWR = FMT_POSIX(O_RDWR)...
```

[↑ Back to docs](os_h_docs.md)


## X

### `xlocale`

```

#  if FMT_HAS_INCLUDE(<xlocale.h>)
#    include <xlocale.h>  // LC_NUMERIC_MASK on macOS
```

[↑ Back to docs](os_h_docs.md)


## Y

### `You`

```
 *
 * You can use one of the following type aliases for common character types:
 *
```

[↑ Back to docs](os_h_docs.md)


## Z

### `Zverovich`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](os_h_docs.md)


## _

### `_pipe`

```
#ifndef FMT_USE_FCNTL
// UWP doesn't provide _pipe.
#  if FMT_HAS_INCLUDE("winapifamily.h")
```

[↑ Back to docs](os_h_docs.md)

### `_set_invalid_parameter_handler`

```
// than an exception. You can get standard behavior by overriding the
// invalid parameter handler with _set_invalid_parameter_handler.
class FMT_API ...
```

[↑ Back to docs](os_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
