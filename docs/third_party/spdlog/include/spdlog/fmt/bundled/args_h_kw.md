# Keywords Index: args.h

**Source:** `third_party/spdlog/include/spdlog/fmt/bundled/args.h`
**Total Keywords:** 230

---


## A

### `Adds`

```
  /**
   * Adds an argument into the dynamic store for later passing to a formatting
   * function.
```

[↑ Back to docs](args_h_docs.md)

### `All`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](args_h_docs.md)

### `Arg`

```

    template <typename Arg>
    FMT_CONSTEXPR typed_node(const Arg& arg) : value(arg) {}
```

[↑ Back to docs](args_h_docs.md)

### `abc`

```
   *     store.push_back(42);
   *     store.push_back("abc");
   *     store.push_back(1.5f);
```

[↑ Back to docs](args_h_docs.md)

### `about`

```
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single translatio...
```

[↑ Back to docs](args_h_docs.md)

### `affects`

```
   *     store.push_back(std::cref(band));
   *     band[9] = 'c'; // Changing str affects the output.
   *     std::string result = fmt::vformat("{}"...
```

[↑ Back to docs](args_h_docs.md)

### `all`

```
   * Note that custom types and string types (but not string views) are copied
   * into the store dynamically allocating memory if necessary.
   *
```

[↑ Back to docs](args_h_docs.md)

### `allocating`

```
   * Note that custom types and string types (but not string views) are copied
   * into the store dynamically allocating memory if necessary.
   *
```

[↑ Back to docs](args_h_docs.md)

### `always`

```
        need_copy<T>::value,
        "objects of built-in types and string views are always copied");
    emplace_arg(arg.get());
```

[↑ Back to docs](args_h_docs.md)

### `and`

```
   *
   * Note that custom types and string types (but not string views) are copied
   * into the store dynamically allocating memory if necessary.
```

[↑ Back to docs](args_h_docs.md)

### `are`

```
   *
   * Note that custom types and string types (but not string views) are copied
   * into the store dynamically allocating memory if necessary.
```

[↑ Back to docs](args_h_docs.md)

### `arg`

```
// Formatting library for C++ - dynamic argument lists
//
```

[↑ Back to docs](args_h_docs.md)

### `arg_name`

```
  void push_back(const detail::named_arg<char_type, T>& arg) {
    const char_type* arg_name =
        dynamic_args_.push<std::basic_string<char_type>...
```

[↑ Back to docs](args_h_docs.md)

### `argument`

```
// Formatting library for C++ - dynamic argument lists
//
```

[↑ Back to docs](args_h_docs.md)

### `arguments`

```
/**
 * A dynamic list of formatting arguments with storage.
 *
```

[↑ Back to docs](args_h_docs.md)

### `auto`

```

template <typename T> auto unwrap(const T& v) -> const T& { return v; }
template <typename T>
```

[↑ Back to docs](args_h_docs.md)

### `avoid`

```
   * Adds named argument into the dynamic store for later passing to a
   * formatting function. `std::reference_wrapper` is supported to avoid
   * c...
```

[↑ Back to docs](args_h_docs.md)


## B

### `band`

```
   *     fmt::dynamic_format_arg_store<fmt::format_context> store;
   *     char band[] = "Rolling Stones";
   *     store.push_back(std::cref(band));
```

[↑ Back to docs](args_h_docs.md)

### `basic_format_arg`

```
 *
 * It can be implicitly converted into `fmt::basic_format_args` for passing
 * into type-erased formatting functions such as `fmt::vformat`.
```

[↑ Back to docs](args_h_docs.md)

### `basic_format_args`

```
 *
 * It can be implicitly converted into `fmt::basic_format_args` for passing
 * into type-erased formatting functions such as `fmt::vformat`.
```

[↑ Back to docs](args_h_docs.md)

### `basic_string`

```
    template <typename Char>
    FMT_CONSTEXPR typed_node(const basic_string_view<Char>& arg)
        : value(arg.data(), arg.size()) {}
```

[↑ Back to docs](args_h_docs.md)

### `basic_string_view`

```
    template <typename Char>
    FMT_CONSTEXPR typed_node(const basic_string_view<Char>& arg)
        : value(arg.data(), arg.size()) {}
```

[↑ Back to docs](args_h_docs.md)

### `because`

```
  // Storage of arguments not fitting into basic_format_arg must grow
  // without relocation because items in data_ refer to it.
  detail::dynamic_ar...
```

[↑ Back to docs](args_h_docs.md)

### `begin`

```
    if (named_info_.empty())
      data_.insert(data_.begin(), basic_format_arg<Context>(nullptr, 0));
    data_.emplace_back(detail::unwrap(arg.value...
```

[↑ Back to docs](args_h_docs.md)

### `bug`

```

// node is defined outside dynamic_arg_list to workaround a C2504 bug in MSVC
// 2022 (v17.10.0).
```

[↑ Back to docs](args_h_docs.md)

### `built`

```
        need_copy<T>::value,
        "objects of built-in types and string views are always copied");
    emplace_arg(arg.get());
```

[↑ Back to docs](args_h_docs.md)

### `but`

```
   *
   * Note that custom types and string types (but not string views) are copied
   * into the store dynamically allocating memory if necessary.
```

[↑ Back to docs](args_h_docs.md)


## C

### `C2504`

```

// node is defined outside dynamic_arg_list to workaround a C2504 bug in MSVC
// 2022 (v17.10.0).
```

[↑ Back to docs](args_h_docs.md)

### `Changing`

```
   *     store.push_back(std::cref(band));
   *     band[9] = 'c'; // Changing str affects the output.
   *     std::string result = fmt::vformat("{}"...
```

[↑ Back to docs](args_h_docs.md)

### `Char`

```

    template <typename Char>
    FMT_CONSTEXPR typed_node(const basic_string_view<Char>& arg)
```

[↑ Back to docs](args_h_docs.md)

### `Context`

```
 */
template <typename Context> class dynamic_format_arg_store {
 private:
```

[↑ Back to docs](args_h_docs.md)

### `Copyright`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](args_h_docs.md)

### `c_str`

```
    template <typename Char>
    FMT_CONSTEXPR typed_node(const basic_string_view<Char>& arg)
        : value(arg.data(), arg.size()) {}
```

[↑ Back to docs](args_h_docs.md)

### `can`

```
 *
 * It can be implicitly converted into `fmt::basic_format_args` for passing
 * into type-erased formatting functions such as `fmt::vformat`.
```

[↑ Back to docs](args_h_docs.md)

### `char`

```
 private:
  using char_type = typename Context::char_type;

```

[↑ Back to docs](args_h_docs.md)

### `char_type`

```
 private:
  using char_type = typename Context::char_type;

```

[↑ Back to docs](args_h_docs.md)

### `clang`

```
//
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single transla...
```

[↑ Back to docs](args_h_docs.md)

### `class`

```
//
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single transla...
```

[↑ Back to docs](args_h_docs.md)

### `classes`

```
//
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single transla...
```

[↑ Back to docs](args_h_docs.md)

### `clear`

```
  /// Erase all elements from the store.
  void clear() {
    data_.clear();
```

[↑ Back to docs](args_h_docs.md)

### `complain`

```
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single translatio...
```

[↑ Back to docs](args_h_docs.md)

### `conditional_t`

```
  template <typename T>
  using stored_t = conditional_t<
      std::is_convertible<T, std::basic_string<char_type>>::value &&
```

[↑ Back to docs](args_h_docs.md)

### `const`

```

template <typename T> auto unwrap(const T& v) -> const T& { return v; }
template <typename T>
```

[↑ Back to docs](args_h_docs.md)

### `const_check`

```
  template <typename T> void push_back(const T& arg) {
    if (detail::const_check(need_copy<T>::value))
      emplace_arg(dynamic_args_.push<stored_t...
```

[↑ Back to docs](args_h_docs.md)

### `constexpr`

```
  template <typename T> struct need_copy {
    static constexpr detail::type mapped_type =
        detail::mapped_type_constant<T, char_type>::value;
```

[↑ Back to docs](args_h_docs.md)

### `contiguous`

```

  // Storage of basic_format_arg must be contiguous.
  std::vector<basic_format_arg<Context>> data_;
```

[↑ Back to docs](args_h_docs.md)

### `converted`

```
 *
 * It can be implicitly converted into `fmt::basic_format_args` for passing
 * into type-erased formatting functions such as `fmt::vformat`.
```

[↑ Back to docs](args_h_docs.md)

### `copied`

```
   *
   * Note that custom types and string types (but not string views) are copied
   * into the store dynamically allocating memory if necessary.
```

[↑ Back to docs](args_h_docs.md)

### `copying`

```
   * formatting function. `std::reference_wrapper` is supported to avoid
   * copying of the argument. The name is always copied into the store.
   */
```

[↑ Back to docs](args_h_docs.md)

### `cref`

```
   *     char band[] = "Rolling Stones";
   *     store.push_back(std::cref(band));
   *     band[9] = 'c'; // Changing str affects the output.
```

[↑ Back to docs](args_h_docs.md)

### `cstring_type`

```
                std::is_same<T, detail::std_string_view<char_type>>::value ||
                (mapped_type != detail::type::cstring_type &&
          ...
```

[↑ Back to docs](args_h_docs.md)

### `custom`

```
                 mapped_type != detail::type::string_type &&
                 mapped_type != detail::type::custom_type))
    };
```

[↑ Back to docs](args_h_docs.md)

### `custom_type`

```
                 mapped_type != detail::type::string_type &&
                 mapped_type != detail::type::custom_type))
    };
```

[↑ Back to docs](args_h_docs.md)


## D

### `data`

```
    FMT_CONSTEXPR typed_node(const basic_string_view<Char>& arg)
        : value(arg.data(), arg.size()) {}
  };
```

[↑ Back to docs](args_h_docs.md)

### `data_`

```
  // Storage of basic_format_arg must be contiguous.
  std::vector<basic_format_arg<Context>> data_;
  std::vector<detail::named_arg_info<char_type>> ...
```

[↑ Back to docs](args_h_docs.md)

### `decltype`

```
    };
    std::unique_ptr<std::vector<basic_format_arg<Context>>, decltype(pop_one)>
        guard{&data_, pop_one};
```

[↑ Back to docs](args_h_docs.md)

### `deduce`

```
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single translatio...
```

[↑ Back to docs](args_h_docs.md)

### `default`

```
template <typename = void> struct node {
  virtual ~node() = default;
  std::unique_ptr<node<>> next;
```

[↑ Back to docs](args_h_docs.md)

### `define`

```
#ifndef FMT_ARGS_H_
#define FMT_ARGS_H_

```

[↑ Back to docs](args_h_docs.md)

### `defined`

```

// node is defined outside dynamic_arg_list to workaround a C2504 bug in MSVC
// 2022 (v17.10.0).
```

[↑ Back to docs](args_h_docs.md)

### `detail`

```
FMT_BEGIN_NAMESPACE
namespace detail {

```

[↑ Back to docs](args_h_docs.md)

### `doesn`

```
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single translatio...
```

[↑ Back to docs](args_h_docs.md)

### `dynamic`

```
// Formatting library for C++ - dynamic argument lists
//
```

[↑ Back to docs](args_h_docs.md)

### `dynamic_arg_list`

```

// node is defined outside dynamic_arg_list to workaround a C2504 bug in MSVC
// 2022 (v17.10.0).
```

[↑ Back to docs](args_h_docs.md)

### `dynamic_args_`

```
  // without relocation because items in data_ refer to it.
  detail::dynamic_arg_list dynamic_args_;

```

[↑ Back to docs](args_h_docs.md)

### `dynamic_format_arg_store`

```
 */
template <typename Context> class dynamic_format_arg_store {
 private:
```

[↑ Back to docs](args_h_docs.md)

### `dynamically`

```
   * Note that custom types and string types (but not string views) are copied
   * into the store dynamically allocating memory if necessary.
   *
```

[↑ Back to docs](args_h_docs.md)


## E

### `Erase`

```

  /// Erase all elements from the store.
  void clear() {
```

[↑ Back to docs](args_h_docs.md)

### `Example`

```
   *
   * **Example**:
   *
```

[↑ Back to docs](args_h_docs.md)

### `elements`

```

  /// Erase all elements from the store.
  void clear() {
```

[↑ Back to docs](args_h_docs.md)

### `else`

```
      emplace_arg(dynamic_args_.push<stored_t<T>>(arg));
    else
      emplace_arg(detail::unwrap(arg));
```

[↑ Back to docs](args_h_docs.md)

### `emplace_arg`

```

  template <typename T> void emplace_arg(const T& arg) {
    data_.emplace_back(arg);
```

[↑ Back to docs](args_h_docs.md)

### `emplace_back`

```
  template <typename T> void emplace_arg(const T& arg) {
    data_.emplace_back(arg);
  }
```

[↑ Back to docs](args_h_docs.md)

### `empty`

```
  auto data() const -> const basic_format_arg<Context>* {
    return named_info_.empty() ? data_.data() : data_.data() + 1;
  }
```

[↑ Back to docs](args_h_docs.md)

### `endif`

```
#  include <vector>
#endif

```

[↑ Back to docs](args_h_docs.md)

### `enum`

```

    enum {
      value = !(detail::is_reference_wrapper<T>::value ||
```

[↑ Back to docs](args_h_docs.md)

### `erased`

```
 * It can be implicitly converted into `fmt::basic_format_args` for passing
 * into type-erased formatting functions such as `fmt::vformat`.
 */
```

[↑ Back to docs](args_h_docs.md)


## F

### `FMT_ARGS_H_`

```

#ifndef FMT_ARGS_H_
#define FMT_ARGS_H_
```

[↑ Back to docs](args_h_docs.md)

### `FMT_ASSERT`

```
  void reserve(size_t new_cap, size_t new_cap_named) {
    FMT_ASSERT(new_cap >= new_cap_named,
               "set of arguments includes set of named...
```

[↑ Back to docs](args_h_docs.md)

### `FMT_BEGIN_NAMESPACE`

```

FMT_BEGIN_NAMESPACE
namespace detail {
```

[↑ Back to docs](args_h_docs.md)

### `FMT_CONSTEXPR`

```
    template <typename Arg>
    FMT_CONSTEXPR typed_node(const Arg& arg) : value(arg) {}

```

[↑ Back to docs](args_h_docs.md)

### `FMT_END_NAMESPACE`

```

FMT_END_NAMESPACE

```

[↑ Back to docs](args_h_docs.md)

### `FMT_MODULE`

```

#ifndef FMT_MODULE
#  include <functional>  // std::reference_wrapper
```

[↑ Back to docs](args_h_docs.md)

### `For`

```
// Formatting library for C++ - dynamic argument lists
//
```

[↑ Back to docs](args_h_docs.md)

### `Formatting`

```
// Formatting library for C++ - dynamic argument lists
//
```

[↑ Back to docs](args_h_docs.md)

### `fake`

```
// templates it doesn't complain about inability to deduce single translation
// unit for placing vtable. So node is made a fake template.
template <t...
```

[↑ Back to docs](args_h_docs.md)

### `false_type`

```

template <typename T> struct is_reference_wrapper : std::false_type {};
template <typename T>
```

[↑ Back to docs](args_h_docs.md)

### `fitting`

```

  // Storage of arguments not fitting into basic_format_arg must grow
  // without relocation because items in data_ refer to it.
```

[↑ Back to docs](args_h_docs.md)

### `fmt`

```
 *
 * It can be implicitly converted into `fmt::basic_format_args` for passing
 * into type-erased formatting functions such as `fmt::vformat`.
```

[↑ Back to docs](args_h_docs.md)

### `for`

```
// Formatting library for C++ - dynamic argument lists
//
```

[↑ Back to docs](args_h_docs.md)

### `format`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](args_h_docs.md)

### `format_context`

```
   *
   *     fmt::dynamic_format_arg_store<fmt::format_context> store;
   *     store.push_back(42);
```

[↑ Back to docs](args_h_docs.md)

### `formatting`

```
/**
 * A dynamic list of formatting arguments with storage.
 *
```

[↑ Back to docs](args_h_docs.md)

### `friend`

```

  friend class basic_format_args<Context>;

```

[↑ Back to docs](args_h_docs.md)

### `from`

```

  /// Erase all elements from the store.
  void clear() {
```

[↑ Back to docs](args_h_docs.md)

### `function`

```
#ifndef FMT_MODULE
#  include <functional>  // std::reference_wrapper
#  include <memory>      // std::unique_ptr
```

[↑ Back to docs](args_h_docs.md)

### `functional`

```
#ifndef FMT_MODULE
#  include <functional>  // std::reference_wrapper
#  include <memory>      // std::unique_ptr
```

[↑ Back to docs](args_h_docs.md)

### `functions`

```
 * It can be implicitly converted into `fmt::basic_format_args` for passing
 * into type-erased formatting functions such as `fmt::vformat`.
 */
```

[↑ Back to docs](args_h_docs.md)


## G

### `get`

```
        "objects of built-in types and string views are always copied");
    emplace_arg(arg.get());
  }
```

[↑ Back to docs](args_h_docs.md)

### `grow`

```

  // Storage of arguments not fitting into basic_format_arg must grow
  // without relocation because items in data_ refer to it.
```

[↑ Back to docs](args_h_docs.md)

### `guard`

```
    std::unique_ptr<std::vector<basic_format_arg<Context>>, decltype(pop_one)>
        guard{&data_, pop_one};
    named_info_.push_back({arg.name, st...
```

[↑ Back to docs](args_h_docs.md)


## H

### `head_`

```

  std::unique_ptr<node<>> head_;

```

[↑ Back to docs](args_h_docs.md)


## I

### `ifndef`

```

#ifndef FMT_ARGS_H_
#define FMT_ARGS_H_
```

[↑ Back to docs](args_h_docs.md)

### `implicitly`

```
 *
 * It can be implicitly converted into `fmt::basic_format_args` for passing
 * into type-erased formatting functions such as `fmt::vformat`.
```

[↑ Back to docs](args_h_docs.md)

### `inability`

```
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single translatio...
```

[↑ Back to docs](args_h_docs.md)

### `include`

```
#ifndef FMT_MODULE
#  include <functional>  // std::reference_wrapper
#  include <memory>      // std::unique_ptr
```

[↑ Back to docs](args_h_docs.md)

### `includes`

```
    FMT_ASSERT(new_cap >= new_cap_named,
               "set of arguments includes set of named arguments");
    data_.reserve(new_cap);
```

[↑ Back to docs](args_h_docs.md)

### `including`

```

  /// Reserves space to store at least `new_cap` arguments including
  /// `new_cap_named` named arguments.
```

[↑ Back to docs](args_h_docs.md)

### `information`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](args_h_docs.md)

### `insert`

```
    if (named_info_.empty())
      data_.insert(data_.begin(), basic_format_arg<Context>(nullptr, 0));
    data_.emplace_back(detail::unwrap(arg.value...
```

[↑ Back to docs](args_h_docs.md)

### `int`

```
 *
 * It can be implicitly converted into `fmt::basic_format_args` for passing
 * into type-erased formatting functions such as `fmt::vformat`.
```

[↑ Back to docs](args_h_docs.md)

### `into`

```
 *
 * It can be implicitly converted into `fmt::basic_format_args` for passing
 * into type-erased formatting functions such as `fmt::vformat`.
```

[↑ Back to docs](args_h_docs.md)

### `is_convertible`

```
  using stored_t = conditional_t<
      std::is_convertible<T, std::basic_string<char_type>>::value &&
          !detail::is_reference_wrapper<T>::val...
```

[↑ Back to docs](args_h_docs.md)

### `is_reference_wrapper`

```

template <typename T> struct is_reference_wrapper : std::false_type {};
template <typename T>
```

[↑ Back to docs](args_h_docs.md)

### `is_same`

```
      value = !(detail::is_reference_wrapper<T>::value ||
                std::is_same<T, basic_string_view<char_type>>::value ||
                std:...
```

[↑ Back to docs](args_h_docs.md)

### `items`

```
  // Storage of arguments not fitting into basic_format_arg must grow
  // without relocation because items in data_ refer to it.
  detail::dynamic_ar...
```

[↑ Back to docs](args_h_docs.md)


## L

### `later`

```
  /**
   * Adds an argument into the dynamic store for later passing to a formatting
   * function.
```

[↑ Back to docs](args_h_docs.md)

### `least`

```

  /// Reserves space to store at least `new_cap` arguments including
  /// `new_cap_named` named arguments.
```

[↑ Back to docs](args_h_docs.md)

### `library`

```
// Formatting library for C++ - dynamic argument lists
//
```

[↑ Back to docs](args_h_docs.md)

### `license`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](args_h_docs.md)

### `list`

```
// Formatting library for C++ - dynamic argument lists
//
```

[↑ Back to docs](args_h_docs.md)

### `lists`

```
// Formatting library for C++ - dynamic argument lists
//
```

[↑ Back to docs](args_h_docs.md)


## M

### `MSVC`

```

// node is defined outside dynamic_arg_list to workaround a C2504 bug in MSVC
// 2022 (v17.10.0).
```

[↑ Back to docs](args_h_docs.md)

### `made`

```
// templates it doesn't complain about inability to deduce single translation
// unit for placing vtable. So node is made a fake template.
template <t...
```

[↑ Back to docs](args_h_docs.md)

### `mapped_type`

```
  template <typename T> struct need_copy {
    static constexpr detail::type mapped_type =
        detail::mapped_type_constant<T, char_type>::value;
```

[↑ Back to docs](args_h_docs.md)

### `mapped_type_constant`

```
    static constexpr detail::type mapped_type =
        detail::mapped_type_constant<T, char_type>::value;

```

[↑ Back to docs](args_h_docs.md)

### `memory`

```
#  include <functional>  // std::reference_wrapper
#  include <memory>      // std::unique_ptr
#  include <vector>
```

[↑ Back to docs](args_h_docs.md)

### `move`

```
    auto& value = new_node->value;
    new_node->next = std::move(head_);
    head_ = std::move(new_node);
```

[↑ Back to docs](args_h_docs.md)

### `must`

```

  // Storage of basic_format_arg must be contiguous.
  std::vector<basic_format_arg<Context>> data_;
```

[↑ Back to docs](args_h_docs.md)


## N

### `Note`

```
   *
   * Note that custom types and string types (but not string views) are copied
   * into the store dynamically allocating memory if necessary.
```

[↑ Back to docs](args_h_docs.md)

### `name`

```
FMT_BEGIN_NAMESPACE
namespace detail {

```

[↑ Back to docs](args_h_docs.md)

### `named`

```
  std::vector<basic_format_arg<Context>> data_;
  std::vector<detail::named_arg_info<char_type>> named_info_;

```

[↑ Back to docs](args_h_docs.md)

### `named_arg`

```
  std::vector<basic_format_arg<Context>> data_;
  std::vector<detail::named_arg_info<char_type>> named_info_;

```

[↑ Back to docs](args_h_docs.md)

### `named_arg_info`

```
  std::vector<basic_format_arg<Context>> data_;
  std::vector<detail::named_arg_info<char_type>> named_info_;

```

[↑ Back to docs](args_h_docs.md)

### `named_info_`

```
  std::vector<basic_format_arg<Context>> data_;
  std::vector<detail::named_arg_info<char_type>> named_info_;

```

[↑ Back to docs](args_h_docs.md)

### `namespace`

```
FMT_BEGIN_NAMESPACE
namespace detail {

```

[↑ Back to docs](args_h_docs.md)

### `necessary`

```
   * Note that custom types and string types (but not string views) are copied
   * into the store dynamically allocating memory if necessary.
   *
```

[↑ Back to docs](args_h_docs.md)

### `need_copy`

```

  template <typename T> struct need_copy {
    static constexpr detail::type mapped_type =
```

[↑ Back to docs](args_h_docs.md)

### `new`

```
  template <typename T, typename Arg> auto push(const Arg& arg) -> const T& {
    auto new_node = std::unique_ptr<typed_node<T>>(new typed_node<T>(arg...
```

[↑ Back to docs](args_h_docs.md)

### `new_cap`

```

  /// Reserves space to store at least `new_cap` arguments including
  /// `new_cap_named` named arguments.
```

[↑ Back to docs](args_h_docs.md)

### `new_cap_named`

```
  /// Reserves space to store at least `new_cap` arguments including
  /// `new_cap_named` named arguments.
  void reserve(size_t new_cap, size_t new_...
```

[↑ Back to docs](args_h_docs.md)

### `new_node`

```
  template <typename T, typename Arg> auto push(const Arg& arg) -> const T& {
    auto new_node = std::unique_ptr<typed_node<T>>(new typed_node<T>(arg...
```

[↑ Back to docs](args_h_docs.md)

### `next`

```
  virtual ~node() = default;
  std::unique_ptr<node<>> next;
};
```

[↑ Back to docs](args_h_docs.md)

### `node`

```

// node is defined outside dynamic_arg_list to workaround a C2504 bug in MSVC
// 2022 (v17.10.0).
```

[↑ Back to docs](args_h_docs.md)

### `noexcept`

```
  /// Returns the number of elements in the store.
  size_t size() const noexcept { return data_.size(); }
};
```

[↑ Back to docs](args_h_docs.md)

### `not`

```

  // Storage of arguments not fitting into basic_format_arg must grow
  // without relocation because items in data_ refer to it.
```

[↑ Back to docs](args_h_docs.md)

### `nullptr`

```
    if (named_info_.empty())
      data_.insert(data_.begin(), basic_format_arg<Context>(nullptr, 0));
    data_.emplace_back(detail::unwrap(arg.value...
```

[↑ Back to docs](args_h_docs.md)

### `number`

```

  /// Returns the number of elements in the store.
  size_t size() const noexcept { return data_.size(); }
```

[↑ Back to docs](args_h_docs.md)


## O

### `objects`

```
        need_copy<T>::value,
        "objects of built-in types and string views are always copied");
    emplace_arg(arg.get());
```

[↑ Back to docs](args_h_docs.md)

### `operator`

```

  operator basic_format_args<Context>() const {
    return basic_format_args<Context>(data(), static_cast<int>(data_.size()),
```

[↑ Back to docs](args_h_docs.md)

### `output`

```
   *     store.push_back(std::cref(band));
   *     band[9] = 'c'; // Changing str affects the output.
   *     std::string result = fmt::vformat("{}"...
```

[↑ Back to docs](args_h_docs.md)

### `outside`

```

// node is defined outside dynamic_arg_list to workaround a C2504 bug in MSVC
// 2022 (v17.10.0).
```

[↑ Back to docs](args_h_docs.md)


## P

### `passing`

```
 *
 * It can be implicitly converted into `fmt::basic_format_args` for passing
 * into type-erased formatting functions such as `fmt::vformat`.
```

[↑ Back to docs](args_h_docs.md)

### `placing`

```
// templates it doesn't complain about inability to deduce single translation
// unit for placing vtable. So node is made a fake template.
template <t...
```

[↑ Back to docs](args_h_docs.md)

### `pop_back`

```
    auto pop_one = [](std::vector<basic_format_arg<Context>>* data) {
      data->pop_back();
    };
```

[↑ Back to docs](args_h_docs.md)

### `pop_one`

```
    data_.emplace_back(detail::unwrap(arg.value));
    auto pop_one = [](std::vector<basic_format_arg<Context>>* data) {
      data->pop_back();
```

[↑ Back to docs](args_h_docs.md)

### `present`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](args_h_docs.md)

### `private`

```
template <typename Context> class dynamic_format_arg_store {
 private:
  using char_type = typename Context::char_type;
```

[↑ Back to docs](args_h_docs.md)

### `public`

```

 public:
  template <typename T, typename Arg> auto push(const Arg& arg) -> const T& {
```

[↑ Back to docs](args_h_docs.md)

### `push`

```
 public:
  template <typename T, typename Arg> auto push(const Arg& arg) -> const T& {
    auto new_node = std::unique_ptr<typed_node<T>>(new typed_no...
```

[↑ Back to docs](args_h_docs.md)

### `push_back`

```
        guard{&data_, pop_one};
    named_info_.push_back({arg.name, static_cast<int>(data_.size() - 2u)});
    data_[0] = {named_info_.data(), named_...
```

[↑ Back to docs](args_h_docs.md)


## R

### `Reserves`

```

  /// Reserves space to store at least `new_cap` arguments including
  /// `new_cap_named` named arguments.
```

[↑ Back to docs](args_h_docs.md)

### `Returns`

```

  /// Returns the number of elements in the store.
  size_t size() const noexcept { return data_.size(); }
```

[↑ Back to docs](args_h_docs.md)

### `Rolling`

```
   *     fmt::dynamic_format_arg_store<fmt::format_context> store;
   *     char band[] = "Rolling Stones";
   *     store.push_back(std::cref(band));
```

[↑ Back to docs](args_h_docs.md)

### `refer`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](args_h_docs.md)

### `reference`

```
#ifndef FMT_MODULE
#  include <functional>  // std::reference_wrapper
#  include <memory>      // std::unique_ptr
```

[↑ Back to docs](args_h_docs.md)

### `reference_wrapper`

```
#ifndef FMT_MODULE
#  include <functional>  // std::reference_wrapper
#  include <memory>      // std::unique_ptr
```

[↑ Back to docs](args_h_docs.md)

### `regular`

```
//
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single transla...
```

[↑ Back to docs](args_h_docs.md)

### `release`

```
    data_[0] = {named_info_.data(), named_info_.size()};
    guard.release();
  }
```

[↑ Back to docs](args_h_docs.md)

### `relocation`

```
  // Storage of arguments not fitting into basic_format_arg must grow
  // without relocation because items in data_ refer to it.
  detail::dynamic_ar...
```

[↑ Back to docs](args_h_docs.md)

### `reserve`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](args_h_docs.md)

### `reserved`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](args_h_docs.md)

### `result`

```
   *     store.push_back(1.5f);
   *     std::string result = fmt::vformat("{} and {} and {}", store);
   */
```

[↑ Back to docs](args_h_docs.md)

### `return`

```

template <typename T> auto unwrap(const T& v) -> const T& { return v; }
template <typename T>
```

[↑ Back to docs](args_h_docs.md)

### `rights`

```
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
//
```

[↑ Back to docs](args_h_docs.md)


## S

### `Scones`

```
   *     std::string result = fmt::vformat("{}", store);
   *     // result == "Rolling Scones"
   */
```

[↑ Back to docs](args_h_docs.md)

### `Stones`

```
   *     fmt::dynamic_format_arg_store<fmt::format_context> store;
   *     char band[] = "Rolling Stones";
   *     store.push_back(std::cref(band));
```

[↑ Back to docs](args_h_docs.md)

### `Storage`

```

  // Storage of basic_format_arg must be contiguous.
  std::vector<basic_format_arg<Context>> data_;
```

[↑ Back to docs](args_h_docs.md)

### `set`

```
    FMT_ASSERT(new_cap >= new_cap_named,
               "set of arguments includes set of named arguments");
    data_.reserve(new_cap);
```

[↑ Back to docs](args_h_docs.md)

### `single`

```
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single translatio...
```

[↑ Back to docs](args_h_docs.md)

### `size`

```
    FMT_CONSTEXPR typed_node(const basic_string_view<Char>& arg)
        : value(arg.data(), arg.size()) {}
  };
```

[↑ Back to docs](args_h_docs.md)

### `size_t`

```
  /// `new_cap_named` named arguments.
  void reserve(size_t new_cap, size_t new_cap_named) {
    FMT_ASSERT(new_cap >= new_cap_named,
```

[↑ Back to docs](args_h_docs.md)

### `space`

```
FMT_BEGIN_NAMESPACE
namespace detail {

```

[↑ Back to docs](args_h_docs.md)

### `static`

```
auto unwrap(const std::reference_wrapper<T>& v) -> const T& {
  return static_cast<const T&>(v);
}
```

[↑ Back to docs](args_h_docs.md)

### `static_assert`

```
  template <typename T> void push_back(std::reference_wrapper<T> arg) {
    static_assert(
        need_copy<T>::value,
```

[↑ Back to docs](args_h_docs.md)

### `static_cast`

```
auto unwrap(const std::reference_wrapper<T>& v) -> const T& {
  return static_cast<const T&>(v);
}
```

[↑ Back to docs](args_h_docs.md)

### `std`

```
#ifndef FMT_MODULE
#  include <functional>  // std::reference_wrapper
#  include <memory>      // std::unique_ptr
```

[↑ Back to docs](args_h_docs.md)

### `std_string_view`

```

#include "format.h"  // std_string_view

```

[↑ Back to docs](args_h_docs.md)

### `storage`

```
/**
 * A dynamic list of formatting arguments with storage.
 *
```

[↑ Back to docs](args_h_docs.md)

### `store`

```
 */
template <typename Context> class dynamic_format_arg_store {
 private:
```

[↑ Back to docs](args_h_docs.md)

### `stored_t`

```
  template <typename T>
  using stored_t = conditional_t<
      std::is_convertible<T, std::basic_string<char_type>>::value &&
```

[↑ Back to docs](args_h_docs.md)

### `str`

```

#include "format.h"  // std_string_view

```

[↑ Back to docs](args_h_docs.md)

### `string`

```

#include "format.h"  // std_string_view

```

[↑ Back to docs](args_h_docs.md)

### `string_type`

```
                std::is_same<T, detail::std_string_view<char_type>>::value ||
                (mapped_type != detail::type::cstring_type &&
          ...
```

[↑ Back to docs](args_h_docs.md)

### `struct`

```

template <typename T> struct is_reference_wrapper : std::false_type {};
template <typename T>
```

[↑ Back to docs](args_h_docs.md)

### `such`

```
 * It can be implicitly converted into `fmt::basic_format_args` for passing
 * into type-erased formatting functions such as `fmt::vformat`.
 */
```

[↑ Back to docs](args_h_docs.md)

### `supported`

```
   * Adds named argument into the dynamic store for later passing to a
   * formatting function. `std::reference_wrapper` is supported to avoid
   * c...
```

[↑ Back to docs](args_h_docs.md)


## T

### `T`

```

#ifndef FMT_ARGS_H_
#define FMT_ARGS_H_
```

[↑ Back to docs](args_h_docs.md)

### `The`

```
   * formatting function. `std::reference_wrapper` is supported to avoid
   * copying of the argument. The name is always copied into the store.
   */
```

[↑ Back to docs](args_h_docs.md)

### `template`

```

template <typename T> struct is_reference_wrapper : std::false_type {};
template <typename T>
```

[↑ Back to docs](args_h_docs.md)

### `templates`

```
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single translatio...
```

[↑ Back to docs](args_h_docs.md)

### `that`

```
   *
   * Note that custom types and string types (but not string views) are copied
   * into the store dynamically allocating memory if necessary.
```

[↑ Back to docs](args_h_docs.md)

### `the`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](args_h_docs.md)

### `translation`

```
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single translatio...
```

[↑ Back to docs](args_h_docs.md)

### `true_type`

```
template <typename T>
struct is_reference_wrapper<std::reference_wrapper<T>> : std::true_type {};

```

[↑ Back to docs](args_h_docs.md)

### `type`

```

template <typename T> struct is_reference_wrapper : std::false_type {};
template <typename T>
```

[↑ Back to docs](args_h_docs.md)

### `typed_node`

```
class dynamic_arg_list {
  template <typename T> struct typed_node : node<> {
    T value;
```

[↑ Back to docs](args_h_docs.md)

### `typename`

```

template <typename T> struct is_reference_wrapper : std::false_type {};
template <typename T>
```

[↑ Back to docs](args_h_docs.md)

### `types`

```
   *
   * Note that custom types and string types (but not string views) are copied
   * into the store dynamically allocating memory if necessary.
```

[↑ Back to docs](args_h_docs.md)


## U

### `Unlike`

```
//
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single transla...
```

[↑ Back to docs](args_h_docs.md)

### `unique_ptr`

```
#  include <functional>  // std::reference_wrapper
#  include <memory>      // std::unique_ptr
#  include <vector>
```

[↑ Back to docs](args_h_docs.md)

### `unit`

```
// templates it doesn't complain about inability to deduce single translation
// unit for placing vtable. So node is made a fake template.
template <t...
```

[↑ Back to docs](args_h_docs.md)

### `unwrap`

```

template <typename T> auto unwrap(const T& v) -> const T& { return v; }
template <typename T>
```

[↑ Back to docs](args_h_docs.md)

### `using`

```
 private:
  using char_type = typename Context::char_type;

```

[↑ Back to docs](args_h_docs.md)


## V

### `Victor`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](args_h_docs.md)

### `v17`

```
// node is defined outside dynamic_arg_list to workaround a C2504 bug in MSVC
// 2022 (v17.10.0).
//
```

[↑ Back to docs](args_h_docs.md)

### `value`

```
  template <typename T> struct typed_node : node<> {
    T value;

```

[↑ Back to docs](args_h_docs.md)

### `vector`

```
#  include <memory>      // std::unique_ptr
#  include <vector>
#endif
```

[↑ Back to docs](args_h_docs.md)

### `vformat`

```
 * It can be implicitly converted into `fmt::basic_format_args` for passing
 * into type-erased formatting functions such as `fmt::vformat`.
 */
```

[↑ Back to docs](args_h_docs.md)

### `views`

```
   *
   * Note that custom types and string types (but not string views) are copied
   * into the store dynamically allocating memory if necessary.
```

[↑ Back to docs](args_h_docs.md)

### `virtual`

```
template <typename = void> struct node {
  virtual ~node() = default;
  std::unique_ptr<node<>> next;
```

[↑ Back to docs](args_h_docs.md)

### `void`

```
// unit for placing vtable. So node is made a fake template.
template <typename = void> struct node {
  virtual ~node() = default;
```

[↑ Back to docs](args_h_docs.md)

### `vtable`

```
//
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single transla...
```

[↑ Back to docs](args_h_docs.md)

### `vtables`

```
//
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single transla...
```

[↑ Back to docs](args_h_docs.md)


## W

### `Workaround`

```
//
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single transla...
```

[↑ Back to docs](args_h_docs.md)

### `Wweak`

```
//
// Workaround for clang's -Wweak-vtables. Unlike for regular classes, for
// templates it doesn't complain about inability to deduce single transla...
```

[↑ Back to docs](args_h_docs.md)

### `with`

```
/**
 * A dynamic list of formatting arguments with storage.
 *
```

[↑ Back to docs](args_h_docs.md)

### `without`

```
  // Storage of arguments not fitting into basic_format_arg must grow
  // without relocation because items in data_ refer to it.
  detail::dynamic_ar...
```

[↑ Back to docs](args_h_docs.md)

### `workaround`

```

// node is defined outside dynamic_arg_list to workaround a C2504 bug in MSVC
// 2022 (v17.10.0).
```

[↑ Back to docs](args_h_docs.md)


## Z

### `Zverovich`

```
//
// Copyright (c) 2012 - present, Victor Zverovich
// All rights reserved.
```

[↑ Back to docs](args_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
