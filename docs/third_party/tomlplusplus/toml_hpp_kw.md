# Keywords Index: toml.hpp

**Source:** `third_party/tomlplusplus/toml.hpp`
**Total Keywords:** 500

---


## A

### `ACTION`

```
// WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
// COPYRIGHT HOLDERS BE LIABL...
```

[↑ Back to docs](toml_hpp_docs.md)

### `ALL_CODE_ANALYSIS_WARNINGS`

```
#define TOML_DISABLE_CODE_ANALYSIS_WARNINGS                                                                            \
	__pragma(warning(disable : A...
```

[↑ Back to docs](toml_hpp_docs.md)

### `AMD64`

```

// AMD64
#if defined(__amd64__) || defined(__amd64) || defined(__x86_64__) || defined(__x86_64) || defined(_M_AMD64)
```

[↑ Back to docs](toml_hpp_docs.md)

### `AND`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](toml_hpp_docs.md)

### `ANY`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](toml_hpp_docs.md)

### `ARISING`

```
// COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
// OTHERWISE, ARISING FROM, OUT OF...
```

[↑ Back to docs](toml_hpp_docs.md)

### `ARM`

```

// ARM
#if defined(__aarch64__) || defined(__ARM_ARCH_ISA_A64) || defined(_M_ARM64) || defined(__ARM_64BIT_STATE)             \
```

[↑ Back to docs](toml_hpp_docs.md)

### `ASCII`

```

			// decide whether we need to use the UTF-8 decoder or if we can treat this block as plain ASCII
			const auto ascii_fast_path = !decoder_.needs_mo...
```

[↑ Back to docs](toml_hpp_docs.md)

### `ASSEMBLED`

```
//
// -         THIS FILE WAS ASSEMBLED FROM MULTIPLE HEADER FILES BY A SCRIPT - PLEASE DON'T EDIT IT DIRECTLY            -
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `AUTHORS`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Apple`

```
// causes link errors on emscripten
// causes Mac OS SDK version errors on some versions of Apple Clang
#define TOML_INT_CHARCONV 0
```

[↑ Back to docs](toml_hpp_docs.md)

### `Args`

```
	{
		template <typename... Args>
		TOML_NODISCARD
```

[↑ Back to docs](toml_hpp_docs.md)

### `Array`

```

		template <typename T, typename Array>
		using for_each_elem_ref = impl::copy_cvref<impl::wrap_node<impl::remove_cvref<impl::unwrap_node<T>>>, Array...
```

[↑ Back to docs](toml_hpp_docs.md)

### `abi`

```
// TOML_TRIVIAL_ABI
#if TOML_CLANG || TOML_HAS_ATTR(__trivial_abi__)
#define TOML_TRIVIAL_ABI TOML_ATTR(__trivial_abi__)
```

[↑ Back to docs](toml_hpp_docs.md)

### `above`

```
//
// The above copyright notice and this permission notice shall be included in all copies or substantial portions of the
// Software.
```

[↑ Back to docs](toml_hpp_docs.md)

### `accept`

```
				{
					// if an array indexer is missing the trailing ']' at the end of the string, permissively accept it
					if TOML_UNLIKELY(index_end >= path...
```

[↑ Back to docs](toml_hpp_docs.md)

### `accordingly`

```

				// detect the value type and parse accordingly,
				// starting with value types that can be detected
```

[↑ Back to docs](toml_hpp_docs.md)

### `actual`

```
				n.template is<unwrapped_type>()
				&& "template type argument provided to toml::node::ref() didn't match the node's actual type");

```

[↑ Back to docs](toml_hpp_docs.md)

### `actually`

```
						// there was more and the value's actual type is impossible to identify without making the
						// buffer bigger (since it could have actually ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `add_const_t`

```
	{
		using type = std::add_const_t<Dest>;
	};
```

[↑ Back to docs](toml_hpp_docs.md)

### `add_cv_t`

```
	{
		using type = std::add_cv_t<Dest>;
	};
```

[↑ Back to docs](toml_hpp_docs.md)

### `add_lvalue_reference_t`

```
	{
		using type = std::add_lvalue_reference_t<Dest>;
	};
```

[↑ Back to docs](toml_hpp_docs.md)

### `add_pointer_t`

```
					std::conditional_t<std::is_pointer_v<std::decay_t<T>>,
									   std::add_pointer_t<std::add_const_t<std::remove_pointer_t<std::decay_t<T>>>>,
...
```

[↑ Back to docs](toml_hpp_docs.md)

### `add_rvalue_reference_t`

```
	{
		using type = std::add_rvalue_reference_t<Dest>;
	};
```

[↑ Back to docs](toml_hpp_docs.md)

### `add_trait`

```
				const auto has_none	 = [&](auto t) noexcept { return (traits & t) == has_nothing; };
				const auto add_trait = [&](auto t) noexcept { traits = st...
```

[↑ Back to docs](toml_hpp_docs.md)

### `add_volatile_t`

```
	{
		using type = std::add_volatile_t<Dest>;
	};
```

[↑ Back to docs](toml_hpp_docs.md)

### `added`

```
	TOML_PRAGMA_CLANG(diagnostic ignored "-Wmissing-field-initializers")                                               \
	TOML_PRAGMA_CLANG(diagnostic ig...
```

[↑ Back to docs](toml_hpp_docs.md)

### `adding`

```
	__pragma(warning(disable : 4711)) /* function selected for automatic expansion */                                  \
	__pragma(warning(disable : 4820...
```

[↑ Back to docs](toml_hpp_docs.md)

### `additional`

```
																											\
	TOML_SA_LIST_NXT "An immutable view type not requiring additional temporary storage"					\
	TOML_SA_LIST_BEG "std::strin...
```

[↑ Back to docs](toml_hpp_docs.md)

### `advance`

```

#define advance_and_return_if_error(...)                                                                               \
	do                         ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `advance_and_return_if_error`

```

#define advance_and_return_if_error(...)                                                                               \
	do                         ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `advance_and_return_if_error_or_eof`

```

#define advance_and_return_if_error_or_eof(...)                                                                        \
	do                         ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `advance_count`

```
				char32_t chars[utf8_buffered_reader::max_history_length];
				size_t char_count = {}, advance_count = {};
				bool eof_while_scanning = false;
```

[↑ Back to docs](toml_hpp_docs.md)

### `after`

```

				// move pos to after indexer (char after closing ']' or permissively EOL/subkey '.'/next opening '[')
				pos = index_end;
```

[↑ Back to docs](toml_hpp_docs.md)

### `again`

```
// file was assembled from a number of smaller files by a python script, and code contributions should not be made
// against it directly. You should ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `against`

```
// file was assembled from a number of smaller files by a python script, and code contributions should not be made
// against it directly. You should ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `ahead`

```
						{
							size_t lookaheads			  = {};
							size_t consecutive_delimiters = 1;
```

[↑ Back to docs](toml_hpp_docs.md)

### `algorithm`

```
	// Q: "why not use std::find and std::min?"
	// A: Because <algorithm> is _huge_ and these would be the only things I used from it.
	//    I don't wa...
```

[↑ Back to docs](toml_hpp_docs.md)

### `align`

```
	__pragma(warning(disable : 4127)) /* conditional expr is constant */                                               \
	__pragma(warning(disable : 4324...
```

[↑ Back to docs](toml_hpp_docs.md)

### `alignas`

```

			alignas(align) unsigned char bytes[size];
		};
```

[↑ Back to docs](toml_hpp_docs.md)

### `alignment`

```
	__pragma(warning(disable : 4127)) /* conditional expr is constant */                                               \
	__pragma(warning(disable : 4324...
```

[↑ Back to docs](toml_hpp_docs.md)

### `alignof`

```
			static constexpr size_t align =
				(alignof(size_t) < alignof(std::string) ? alignof(std::string) : alignof(size_t));

```

[↑ Back to docs](toml_hpp_docs.md)

### `all`

```
// If you wish to submit a contribution to toml++, hooray and thanks! Before you crack on, please be aware that this
// file was assembled from a numb...
```

[↑ Back to docs](toml_hpp_docs.md)

### `all_ascii_traits`

```

				static constexpr auto all_ascii_traits =
					formatted_string_traits::all & ~formatted_string_traits::non_ascii;
```

[↑ Back to docs](toml_hpp_docs.md)

### `all_integral`

```
	template <typename... T>
	inline constexpr bool all_integral = (std::is_integral_v<T> && ...);

```

[↑ Back to docs](toml_hpp_docs.md)

### `allocation`

```
		// they're hoisted up here to avoid doing the wide -> narrow conversion where it would not be necessary
		// (avoids an allocation)
		if (root.is_va...
```

[↑ Back to docs](toml_hpp_docs.md)

### `allow`

```
		quote_infinities_and_nans = (1ull << 1),
		allow_literal_strings = (1ull << 2),
		allow_multi_line_strings = (1ull << 3),
```

[↑ Back to docs](toml_hpp_docs.md)

### `allow_bare`

```
		TOML_EXPORTED_MEMBER_FUNCTION
		void print_string(std::string_view str, bool allow_multi_line = true, bool allow_bare = false);

```

[↑ Back to docs](toml_hpp_docs.md)

### `allow_binary_integers`

```
		allow_unicode_strings = (1ull << 5),
		allow_binary_integers = (1ull << 6),
		allow_octal_integers = (1ull << 7),
```

[↑ Back to docs](toml_hpp_docs.md)

### `allow_hexadecimal_integers`

```
		allow_octal_integers = (1ull << 7),
		allow_hexadecimal_integers = (1ull << 8),
		indent_sub_tables = (1ull << 9),
```

[↑ Back to docs](toml_hpp_docs.md)

### `allow_literal_strings`

```
		quote_infinities_and_nans = (1ull << 1),
		allow_literal_strings = (1ull << 2),
		allow_multi_line_strings = (1ull << 3),
```

[↑ Back to docs](toml_hpp_docs.md)

### `allow_multi_line`

```
		allow_literal_strings = (1ull << 2),
		allow_multi_line_strings = (1ull << 3),
		allow_real_tabs_in_strings = (1ull << 4),
```

[↑ Back to docs](toml_hpp_docs.md)

### `allow_multi_line_strings`

```
		allow_literal_strings = (1ull << 2),
		allow_multi_line_strings = (1ull << 3),
		allow_real_tabs_in_strings = (1ull << 4),
```

[↑ Back to docs](toml_hpp_docs.md)

### `allow_octal_integers`

```
		allow_binary_integers = (1ull << 6),
		allow_octal_integers = (1ull << 7),
		allow_hexadecimal_integers = (1ull << 8),
```

[↑ Back to docs](toml_hpp_docs.md)

### `allow_real_tabs_in_strings`

```
		allow_multi_line_strings = (1ull << 3),
		allow_real_tabs_in_strings = (1ull << 4),
		allow_unicode_strings = (1ull << 5),
```

[↑ Back to docs](toml_hpp_docs.md)

### `allow_unicode_strings`

```
		allow_real_tabs_in_strings = (1ull << 4),
		allow_unicode_strings = (1ull << 5),
		allow_binary_integers = (1ull << 6),
```

[↑ Back to docs](toml_hpp_docs.md)

### `allowed`

```
	template <typename...>
	struct value_variadic_ctor_allowed : std::true_type
	{};
```

[↑ Back to docs](toml_hpp_docs.md)

### `allows`

```

				// do some 'fuzzy matching' where there's no ambiguity, since that allows the specific
				// typed parse functions to take over and show better ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `already`

```

				// parent already existed
				if (pit != parent->end() && pit->first == segment)
```

[↑ Back to docs](toml_hpp_docs.md)

### `also`

```
			// check if it begins with some control character
			// (note that this will also fail for whitespace but we're assuming we've
			// called consume...
```

[↑ Back to docs](toml_hpp_docs.md)

### `ambiguity`

```

				// do some 'fuzzy matching' where there's no ambiguity, since that allows the specific
				// typed parse functions to take over and show better ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `ambiguous`

```
				// starting with value types that can be detected
				// unambiguously from just one character.

```

[↑ Back to docs](toml_hpp_docs.md)

### `and`

```
//
// If you wish to submit a contribution to toml++, hooray and thanks! Before you crack on, please be aware that this
// file was assembled from a n...
```

[↑ Back to docs](toml_hpp_docs.md)

### `another`

```
			{
				// a dot immediately following another dot (or at the beginning of the string) is as if we'd asked
				// for an empty child in between, e.g.
```

[↑ Back to docs](toml_hpp_docs.md)

### `any`

```
//
// Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated
// documentation files (the "Softwa...
```

[↑ Back to docs](toml_hpp_docs.md)

### `anything`

```

					// int -> anything else
					else
```

[↑ Back to docs](toml_hpp_docs.md)

### `append`

```
		TOML_ALWAYS_INLINE
		path& append(const path& p)
		{
```

[↑ Back to docs](toml_hpp_docs.md)

### `apple`

```

// special handling for apple clang; see:
// - https://github.com/marzer/tomlplusplus/issues/189
```

[↑ Back to docs](toml_hpp_docs.md)

### `are`

```
//
// If you wish to submit a contribution to toml++, hooray and thanks! Before you crack on, please be aware that this
// file was assembled from a n...
```

[↑ Back to docs](toml_hpp_docs.md)

### `area`

```
	{
		// 20 code units from 8 ranges (spanning a search area of 65120)

```

[↑ Back to docs](toml_hpp_docs.md)

### `arg`

```
//
// Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated
// documentation files (the "Softwa...
```

[↑ Back to docs](toml_hpp_docs.md)

### `arg_type`

```
		{
			using arg_type = std::decay_t<T>;
#if TOML_HAS_CHAR8
```

[↑ Back to docs](toml_hpp_docs.md)

### `args`

```
		TOML_NODISCARD
		static T make(Args&&... args) noexcept(std::is_nothrow_constructible_v<T, Args&&...>)
		{
```

[↑ Back to docs](toml_hpp_docs.md)

### `argument`

```
#define TOML_DISABLE_ARITHMETIC_WARNINGS                                                                               \
	__pragma(warning(disable : 4...
```

[↑ Back to docs](toml_hpp_docs.md)

### `around`

```

				// was a dotted key - go around again
				advance_and_return_if_error_or_eof({});
```

[↑ Back to docs](toml_hpp_docs.md)

### `arr`

```
#define TOML_MAX_NESTED_VALUES 256
// this refers to the depth of nested values, e.g. inline tables and arrays.
// 256 is crazy high! if you're hittin...
```

[↑ Back to docs](toml_hpp_docs.md)

### `arr_ptr`

```

		node_ptr arr_ptr{ new array{} };
		array& arr = arr_ptr->ref_cast<array>();
```

[↑ Back to docs](toml_hpp_docs.md)

### `arr_storage`

```

			impl::node_ptr arr_storage = std::move(elems_[i]);
			const auto leaf_count	   = arr->total_leaf_count();
```

[↑ Back to docs](toml_hpp_docs.md)

### `array`

```
#define TOML_MAX_NESTED_VALUES 256
// this refers to the depth of nested values, e.g. inline tables and arrays.
// 256 is crazy high! if you're hittin...
```

[↑ Back to docs](toml_hpp_docs.md)

### `array_index`

```
		key			= 0x1,
		array_index = 0x2
	};
```

[↑ Back to docs](toml_hpp_docs.md)

### `array_init_elem`

```

	struct array_init_elem
	{
```

[↑ Back to docs](toml_hpp_docs.md)

### `array_iterator`

```
	template <bool IsConst>
	class TOML_TRIVIAL_ABI array_iterator
	{
```

[↑ Back to docs](toml_hpp_docs.md)


## B

### `BUT`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Because`

```
	// Q: "why not use std::fpclassify?"
	// A: Because it gets broken by -ffast-math and friends
	enum class TOML_CLOSED_ENUM fp_class : unsigned
```

[↑ Back to docs](toml_hpp_docs.md)

### `Before`

```
//
// If you wish to submit a contribution to toml++, hooray and thanks! Before you crack on, please be aware that this
// file was assembled from a n...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Bjoern`

```
		// utf8_decoder based on this: https://bjoern.hoehrmann.de/utf-8/decoder/dfa/
		// Copyright (c) 2008-2009 Bjoern Hoehrmann <bjoern@hoehrmann.de>

```

[↑ Back to docs](toml_hpp_docs.md)

### `Boost`

```
#if TOML_CPP < 201103L
#error toml++ requires C++17 or higher. For a pre-C++11 TOML library see https://github.com/ToruNiina/Boost.toml
#elif TOML_CPP...
```

[↑ Back to docs](toml_hpp_docs.md)


## C

### `CHANGELOG`

```
// v0.5.0:      https://toml.io/en/v0.5.0
// changelog:   https://github.com/toml-lang/toml/blob/master/CHANGELOG.md
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `CHAR_BIT`

```

static_assert(CHAR_BIT == 8, TOML_ENV_MESSAGE);
static_assert(FLT_RADIX == 2, TOML_ENV_MESSAGE);
```

[↑ Back to docs](toml_hpp_docs.md)

### `CLAIM`

```
// WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
// COPYRIGHT HOLDERS BE LIABL...
```

[↑ Back to docs](toml_hpp_docs.md)

### `COMPILER`

```
#endif
#ifdef __INTEL_COMPILER
#define TOML_ICC __INTEL_COMPILER
```

[↑ Back to docs](toml_hpp_docs.md)

### `CONNECTION`

```
// COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
// OTHERWISE, ARISING FROM, OUT OF...
```

[↑ Back to docs](toml_hpp_docs.md)

### `CONTRACT`

```
// WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
// COPYRIGHT HOLDERS BE LIABL...
```

[↑ Back to docs](toml_hpp_docs.md)

### `COPYRIGHT`

```
// WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
// COPYRIGHT HOLDERS BE LIABL...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Char`

```

	template <typename Char>
	inline std::basic_ostream<Char>& operator<<(std::basic_ostream<Char>& lhs, node_type rhs)
```

[↑ Back to docs](toml_hpp_docs.md)

### `Clang`

```
#if !defined(TOML_FLOAT_CHARCONV) && (TOML_GCC || TOML_CLANG || (TOML_ICC && !TOML_ICC_CL))
// not supported by any version of GCC or Clang as of 26/1...
```

[↑ Back to docs](toml_hpp_docs.md)

### `CodeAnalysis`

```

#if TOML_HAS_INCLUDE(<CodeAnalysis/Warnings.h>)
#pragma warning(push, 0)
```

[↑ Back to docs](toml_hpp_docs.md)

### `CodePage`

```

extern "C" __declspec(dllimport) int __stdcall WideCharToMultiByte(unsigned int CodePage,
																   unsigned long dwFlags,
```

[↑ Back to docs](toml_hpp_docs.md)

### `Comparison`

```
			static_assert(!impl::is_wide_string<T> || TOML_ENABLE_WINDOWS_COMPAT,
						  "Comparison with wide-character strings is only "
						  "supported ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Compiler`

```
	__pragma(warning(disable : 5039)) /* potentially throwing function passed to 'extern "C"' function */              \
	__pragma(warning(disable : 5045...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Container`

```
			static_assert(impl::is_losslessly_convertible_to_native<element_type>,
						  "Container element type must be losslessly convertible one of the na...
```

[↑ Back to docs](toml_hpp_docs.md)

### `ConvertFrom`

```

	template <typename T, typename ConvertFrom>
	inline constexpr bool is_constructible_or_convertible = std::is_constructible_v<T, ConvertFrom> //
```

[↑ Back to docs](toml_hpp_docs.md)

### `Copy`

```
//
// Copyright (c) Mark Gillard <mark.gillard@outlook.com.au>
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `Copyright`

```
//
// Copyright (c) Mark Gillard <mark.gillard@outlook.com.au>
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `Could`

```
		if (file_size == -1)
			TOML_PARSE_FILE_ERROR("Could not determine file size", file_path_str);
		file.seekg(0, std::ifstream::beg);
```

[↑ Back to docs](toml_hpp_docs.md)


## D

### `D800`

```
	{
		return c >= 0xD800u && c <= 0xDFFF;
	}
```

[↑ Back to docs](toml_hpp_docs.md)

### `DAMAGES`

```
// WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
// COPYRIGHT HOLDERS BE LIABL...
```

[↑ Back to docs](toml_hpp_docs.md)

### `DBL_DIG`

```
																 && digits <= 53	// DBL_MANT_DIG
																 && digits10 <= 15; // DBL_DIG

```

[↑ Back to docs](toml_hpp_docs.md)

### `DBL_MANT_DIG`

```

#if defined(__SIZEOF_FLOAT128__) && defined(__FLT128_MANT_DIG__) && defined(__LDBL_MANT_DIG__)                         \
	&& __FLT128_MANT_DIG__ > __...
```

[↑ Back to docs](toml_hpp_docs.md)

### `DDTHH`

```
					// date-times
					// YYYY-MM-DDTHH:MM
					// YYYY-MM-DDTHH:MM-HH:MM
```

[↑ Back to docs](toml_hpp_docs.md)

### `DEALINGS`

```
// COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
// OTHERWISE, ARISING FROM, OUT OF...
```

[↑ Back to docs](toml_hpp_docs.md)

### `DEC`

```

// TOML_DECLSPEC (msvc attributes)
#ifdef _MSC_VER
```

[↑ Back to docs](toml_hpp_docs.md)

### `DFFF`

```
				constexpr uint_least64_t bitmask_table_1[] = {
					0xFFFFFFDFFFFFDC83u, 0xFFFFFFFFFFFFFFDFu, 0xFFFFFFFFFFFFFFFFu, 0xFFFFFFFFFFFFFFFFu,
					0xFFF...
```

[↑ Back to docs](toml_hpp_docs.md)

### `DIGITS`

```

			// <HEX DIGITS> ([.]<HEX DIGITS>)? [pP] [+-]? <DEC DIGITS>

```

[↑ Back to docs](toml_hpp_docs.md)

### `DIRECTLY`

```
//
// -         THIS FILE WAS ASSEMBLED FROM MULTIPLE HEADER FILES BY A SCRIPT - PLEASE DON'T EDIT IT DIRECTLY            -
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `DON`

```
//
// -         THIS FILE WAS ASSEMBLED FROM MULTIPLE HEADER FILES BY A SCRIPT - PLEASE DON'T EDIT IT DIRECTLY            -
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `DOXYGEN`

```
#endif
#if defined(DOXYGEN) || defined(__DOXYGEN__) || defined(__POXY__) || defined(__poxy__)
#define TOML_DOXYGEN 1
```

[↑ Back to docs](toml_hpp_docs.md)

### `DecimalDigits`

```
	// floating-point traits base
	template <typename T, int MantissaDigits, int DecimalDigits>
	struct float_traits_base
```

[↑ Back to docs](toml_hpp_docs.md)

### `Dest`

```
	struct copy_ref_;
	template <typename Dest, typename Src>
	using copy_ref = typename copy_ref_<Dest, Src>::type;
```

[↑ Back to docs](toml_hpp_docs.md)

### `Different`

```
	{
		// Different comparison depending on contents
		if (lhs.type_ != rhs.type_)
```

[↑ Back to docs](toml_hpp_docs.md)


## E

### `EDIT`

```
//
// -         THIS FILE WAS ASSEMBLED FROM MULTIPLE HEADER FILES BY A SCRIPT - PLEASE DON'T EDIT IT DIRECTLY            -
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `EOF`

```

#if defined(__SIZEOF_FLOAT128__) && defined(__FLT128_MANT_DIG__) && defined(__LDBL_MANT_DIG__)                         \
	&& __FLT128_MANT_DIG__ > __...
```

[↑ Back to docs](toml_hpp_docs.md)

### `EOL`

```

				// move pos to after indexer (char after closing ']' or permissively EOL/subkey '.'/next opening '[')
				pos = index_end;
```

[↑ Back to docs](toml_hpp_docs.md)

### `EVENT`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](toml_hpp_docs.md)

### `EXPRESS`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](toml_hpp_docs.md)

### `ElemType`

```

		template <typename ElemType = void>
		TOML_PURE_GETTER
```

[↑ Back to docs](toml_hpp_docs.md)

### `ElemTypes`

```

		TOML_CONSTRAINED_TEMPLATE((sizeof...(ElemTypes) > 0 || !std::is_same_v<impl::remove_cvref<ElemType>, array>),
								  typename ElemType,
```

[↑ Back to docs](toml_hpp_docs.md)

### `Emplacement`

```
			static_assert(impl::is_native<type> || impl::is_one_of<type, table, array>,
						  "Emplacement type parameter must be one of:" TOML_SA_UNWRAPPED_...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Encountered`

```
					if (decoder_.needs_more_input())
						utf8_reader_error("Encountered EOF during incomplete utf-8 code point sequence",
										  next_pos_,
```

[↑ Back to docs](toml_hpp_docs.md)

### `Error`

```
			{
				// Error: invalid component
				return {};
```

[↑ Back to docs](toml_hpp_docs.md)

### `Essentially`

```
	"If you're seeing this error it's because you're building toml++ for an environment that doesn't conform to "      \
	"one of the 'ground truths' ass...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Evaluated`

```

				static_assert(impl::dependent_false<T>, "Evaluated unreachable branch!");

```

[↑ Back to docs](toml_hpp_docs.md)


## F

### `FFFFFF`

```
		const auto child_index_0 = (static_cast<uint_least64_t>(c) - 0xA0ull) / 0x3FAull;
		if ((1ull << child_index_0) & 0x7FFFFFFFFFFFF75Eull)
			return f...
```

[↑ Back to docs](toml_hpp_docs.md)

### `FFFFFFFFF`

```
		const auto child_index_0 = (static_cast<uint_least64_t>(c) - 0xA0ull) / 0x3FAull;
		if ((1ull << child_index_0) & 0x7FFFFFFFFFFFF75Eull)
			return f...
```

[↑ Back to docs](toml_hpp_docs.md)

### `FFFFFFZ`

```
					// YYYY-MM-DD HH:MM:SSZ
					// YYYY-MM-DDTHH:MM:SS.FFFFFFZ
					// YYYY-MM-DD HH:MM:SS.FFFFFFZ
```

[↑ Back to docs](toml_hpp_docs.md)

### `FILE`

```
//
// -         THIS FILE WAS ASSEMBLED FROM MULTIPLE HEADER FILES BY A SCRIPT - PLEASE DON'T EDIT IT DIRECTLY            -
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `FILES`

```
//
// -         THIS FILE WAS ASSEMBLED FROM MULTIPLE HEADER FILES BY A SCRIPT - PLEASE DON'T EDIT IT DIRECTLY            -
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `FITNESS`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](toml_hpp_docs.md)

### `FLT_RADIX`

```
static_assert(CHAR_BIT == 8, TOML_ENV_MESSAGE);
static_assert(FLT_RADIX == 2, TOML_ENV_MESSAGE);
static_assert('A' == 65, TOML_ENV_MESSAGE);
```

[↑ Back to docs](toml_hpp_docs.md)

### `FOR`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](toml_hpp_docs.md)

### `FROM`

```
//
// -         THIS FILE WAS ASSEMBLED FROM MULTIPLE HEADER FILES BY A SCRIPT - PLEASE DON'T EDIT IT DIRECTLY            -
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `Faster`

```
	// Q: "why does print_to_stream() exist? why not just use ostream::write(), ostream::put() etc?"
	// A: - I'm using <charconv> to format numerics. Fa...
```

[↑ Back to docs](toml_hpp_docs.md)

### `File`

```
		if (!file.is_open())
			TOML_PARSE_FILE_ERROR("File could not be opened for reading", file_path_str);

```

[↑ Back to docs](toml_hpp_docs.md)

### `Floating`

```
						static_assert(dependent_false<T>,
									  "Floating-point value initializers must be losslessly convertible to double");
					else
```

[↑ Back to docs](toml_hpp_docs.md)

### `For`

```
#if TOML_CPP < 201103L
#error toml++ requires C++17 or higher. For a pre-C++11 TOML library see https://github.com/ToruNiina/Boost.toml
#elif TOML_CPP...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Func`

```

		template <typename Func, typename Node, typename T>
		static constexpr bool can_visit = std::is_invocable_v<Func, ref_cast_type<T, Node>>;
```

[↑ Back to docs](toml_hpp_docs.md)


## G

### `GCC`

```
#if defined(__GNUC__) && !TOML_CLANG && !TOML_ICC
#define TOML_GCC __GNUC__
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `GNOME`

```
#define TOML_NEVER_INLINE TOML_DECLSPEC(noinline)
#elif TOML_CUDA // https://gitlab.gnome.org/GNOME/glib/-/issues/2555
#define TOML_NEVER_INLINE TOML_...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Gillard`

```
//
// Copyright (c) Mark Gillard <mark.gillard@outlook.com.au>
//
```

[↑ Back to docs](toml_hpp_docs.md)


## H

### `HEADER`

```
//
// -         THIS FILE WAS ASSEMBLED FROM MULTIPLE HEADER FILES BY A SCRIPT - PLEASE DON'T EDIT IT DIRECTLY            -
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `HEX`

```

			// <HEX DIGITS> ([.]<HEX DIGITS>)? [pP] [+-]? <DEC DIGITS>

```

[↑ Back to docs](toml_hpp_docs.md)

### `HOLDERS`

```
// WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
// COPYRIGHT HOLDERS BE LIABL...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Hoehrmann`

```
		// utf8_decoder based on this: https://bjoern.hoehrmann.de/utf-8/decoder/dfa/
		// Copyright (c) 2008-2009 Bjoern Hoehrmann <bjoern@hoehrmann.de>

```

[↑ Back to docs](toml_hpp_docs.md)

### `Honestly`

```
	//    - I can (potentially) avoid forcing users to drag in <sstream> and <iomanip>.
	//    - Strings in C++. Honestly.

```

[↑ Back to docs](toml_hpp_docs.md)


## I

### `IA64`

```

// IA64
#if defined(__ia64__) || defined(__ia64) || defined(_IA64) || defined(__IA64__) || defined(_M_IA64)
```

[↑ Back to docs](toml_hpp_docs.md)

### `ICC`

```
#ifdef __INTEL_COMPILER
#define TOML_ICC __INTEL_COMPILER
#ifdef __ICL
```

[↑ Back to docs](toml_hpp_docs.md)

### `IMPLIED`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](toml_hpp_docs.md)

### `INCLUDE_TOMLPLUSPLUS_H`

```

#define INCLUDE_TOMLPLUSPLUS_H // old guard name used pre-v3
#define TOMLPLUSPLUS_H		   // guard name used in the legacy toml.h
```

[↑ Back to docs](toml_hpp_docs.md)

### `INCLUDING`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](toml_hpp_docs.md)

### `INT64_MIN`

```
				{
					// avoid signed multiply UB when parsing INT64_MIN
					if TOML_UNLIKELY(sign < 0 && result == i64_max + 1u)
```

[↑ Back to docs](toml_hpp_docs.md)

### `Identifier`

```
// https://github.com/marzer/tomlplusplus
// SPDX-License-Identifier: MIT
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `Infinity`

```
			format_flags::allow_literal_strings | format_flags::allow_multi_line_strings, // ignored
			"Infinity"sv,
			"-Infinity"sv,
```

[↑ Back to docs](toml_hpp_docs.md)

### `Insertion`

```
			static_assert(!impl::is_wide_string<KeyType> || TOML_ENABLE_WINDOWS_COMPAT,
						  "Insertion using wide-character keys is only supported on Windo...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Instantiating`

```
				static_assert(!is_wide_string<T> || TOML_ENABLE_WINDOWS_COMPAT,
							  "Instantiating values from wide-character strings is only "
							  "sup...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Integral`

```
						static_assert(dependent_false<T>,
									  "Integral value initializers must be losslessly convertible to int64_t");
					else if constexpr (s...
```

[↑ Back to docs](toml_hpp_docs.md)

### `IsConst`

```
{
	template <bool IsConst>
	class TOML_TRIVIAL_ABI array_iterator
```

[↑ Back to docs](toml_hpp_docs.md)

### `Iter`

```

	template <typename Iterator, typename T>
	TOML_PURE_GETTER
```

[↑ Back to docs](toml_hpp_docs.md)

### `Iterator`

```

	template <typename Iterator, typename T>
	TOML_PURE_GETTER
```

[↑ Back to docs](toml_hpp_docs.md)


## K

### `KIND`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](toml_hpp_docs.md)

### `KeyType`

```

		TOML_CONSTRAINED_TEMPLATE((is_key_or_convertible<KeyType&&> || impl::is_wide_string<KeyType>),
								  typename ValueType = void,
```

[↑ Back to docs](toml_hpp_docs.md)


## L

### `LHS`

```

#define TOML_ASYMMETRICAL_EQUALITY_OPS(LHS, RHS, ...)                                                                  \
	__VA_ARGS__ TOML_NODISCARD ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `LIABILITY`

```
// WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
// COPYRIGHT HOLDERS BE LIABL...
```

[↑ Back to docs](toml_hpp_docs.md)

### `LIABLE`

```
// WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
// COPYRIGHT HOLDERS BE LIABL...
```

[↑ Back to docs](toml_hpp_docs.md)

### `LIMITED`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Language`

```
//
// TOML Language Specifications:
// latest:      https://github.com/toml-lang/toml/blob/master/README.md
```

[↑ Back to docs](toml_hpp_docs.md)

### `Last`

```

		// Last character was a '.', which implies an empty string key at the end of the path
		if (prev_was_dot && !on_key(data, ""sv))
```

[↑ Back to docs](toml_hpp_docs.md)

### `License`

```
// https://github.com/marzer/tomlplusplus
// SPDX-License-Identifier: MIT
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `Linux`

```
// not supported by any version of GCC or Clang as of 26/11/2020
// not supported by any version of ICC on Linux as of 11/01/2021
#define TOML_FLOAT_C...
```

[↑ Back to docs](toml_hpp_docs.md)


## M

### `MACROS`

```

#ifndef TOML_UNDEF_MACROS
#define TOML_UNDEF_MACROS 1
```

[↑ Back to docs](toml_hpp_docs.md)

### `MANAGEMENT`

```

// COMPILER-SPECIFIC WARNING MANAGEMENT

```

[↑ Back to docs](toml_hpp_docs.md)

### `MERCHANTABILITY`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](toml_hpp_docs.md)

### `MIT`

```
// https://github.com/marzer/tomlplusplus
// SPDX-License-Identifier: MIT
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `MMZ`

```
					case bdigit_msk | signs_msk | has_colon | has_dot | has_t: [[fallthrough]];
					// YYYY-MM-DDTHH:MMZ
					// YYYY-MM-DD HH:MMZ
```

[↑ Back to docs](toml_hpp_docs.md)

### `MSVC`

```
#endif
#ifdef _MSVC_LANG
#define TOML_CPP _MSVC_LANG
```

[↑ Back to docs](toml_hpp_docs.md)

### `MULTIPLE`

```
//
// -         THIS FILE WAS ASSEMBLED FROM MULTIPLE HEADER FILES BY A SCRIPT - PLEASE DON'T EDIT IT DIRECTLY            -
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `Mac`

```
// causes link errors on emscripten
// causes Mac OS SDK version errors on some versions of Apple Clang
#define TOML_INT_CHARCONV 0
```

[↑ Back to docs](toml_hpp_docs.md)

### `MantissaDigits`

```
	// floating-point traits base
	template <typename T, int MantissaDigits, int DecimalDigits>
	struct float_traits_base
```

[↑ Back to docs](toml_hpp_docs.md)

### `Mark`

```
//
// Copyright (c) Mark Gillard <mark.gillard@outlook.com.au>
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `MultiByteToWideChar`

```

extern "C" __declspec(dllimport) int __stdcall MultiByteToWideChar(unsigned int CodePage,
																   unsigned long dwFlags,
```

[↑ Back to docs](toml_hpp_docs.md)


## N

### `NAN`

```
			"-.inf"sv,
			".NAN"sv,
			"true"sv,
```

[↑ Back to docs](toml_hpp_docs.md)

### `NDEBUG`

```
// clang-format off
#ifdef NDEBUG
	#define TOML_PURE					TOML_DECLSPEC(noalias)	TOML_ATTR(__pure__)
```

[↑ Back to docs](toml_hpp_docs.md)

### `NONINFRINGEMENT`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](toml_hpp_docs.md)

### `NOT`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](toml_hpp_docs.md)

### `NaN`

```
			"-Infinity"sv,
			"NaN"sv,
			"true"sv,
```

[↑ Back to docs](toml_hpp_docs.md)

### `Need`

```
		// Copy all components except one
		// Need at least two path components to have a parent, since if there is
		// only one path component, the paren...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Node`

```
	// other 'native' value_traits specializations
	template <typename T, node_type NodeType>
	struct native_value_traits
```

[↑ Back to docs](toml_hpp_docs.md)

### `NodeType`

```
	// other 'native' value_traits specializations
	template <typename T, node_type NodeType>
	struct native_value_traits
```

[↑ Back to docs](toml_hpp_docs.md)

### `Non`

```
					static_assert(std::is_default_constructible_v<return_type>,
								  "Non-exhaustive visitors must return a default-constructible type, or void"...
```

[↑ Back to docs](toml_hpp_docs.md)


## O

### `OPEN`

```

// TOML_OPEN_ENUM + TOML_CLOSED_ENUM
#if TOML_CLANG || TOML_HAS_ATTR(enum_extensibility)
```

[↑ Back to docs](toml_hpp_docs.md)

### `OTHER`

```
// WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
// COPYRIGHT HOLDERS BE LIABL...
```

[↑ Back to docs](toml_hpp_docs.md)

### `OTHERWISE`

```
// COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
// OTHERWISE, ARISING FROM, OUT OF...
```

[↑ Back to docs](toml_hpp_docs.md)

### `OUT`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](toml_hpp_docs.md)

### `O_o`

```
							[&](auto&& elem)
#if !TOML_MSVC // MSVC thinks this is invalid syntax O_o
								noexcept(for_each_is_nothrow_one<Func&&, Array&&, decltype(el...
```

[↑ Back to docs](toml_hpp_docs.md)


## P

### `PARTICULAR`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](toml_hpp_docs.md)

### `PLEASE`

```
//
// -         THIS FILE WAS ASSEMBLED FROM MULTIPLE HEADER FILES BY A SCRIPT - PLEASE DON'T EDIT IT DIRECTLY            -
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `POXY_IMPLEMENTATION_DETAIL`

```

#if !defined(__POXY__) && !defined(POXY_IMPLEMENTATION_DETAIL)
#define POXY_IMPLEMENTATION_DETAIL(...) __VA_ARGS__
```

[↑ Back to docs](toml_hpp_docs.md)

### `PROVIDED`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](toml_hpp_docs.md)

### `PURPOSE`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Permission`

```
//
// Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated
// documentation files (the "Softwa...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Please`

```
	"resources to test on more platforms, but I wish I did! You can try disabling the checks by defining "             \
	"TOML_DISABLE_ENVIRONMENT_CHECK...
```

[↑ Back to docs](toml_hpp_docs.md)


## R

### `README`

```
// TOML Language Specifications:
// latest:      https://github.com/toml-lang/toml/blob/master/README.md
// v1.0.0:      https://toml.io/en/v1.0.0
```

[↑ Back to docs](toml_hpp_docs.md)

### `RHS`

```

#define TOML_ASYMMETRICAL_EQUALITY_OPS(LHS, RHS, ...)                                                                  \
	__VA_ARGS__ TOML_NODISCARD ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Reading`

```
				{
					utf8_reader_error("Reading from the underlying stream failed - zero bytes read",
									  next_pos_,
```

[↑ Back to docs](toml_hpp_docs.md)

### `Retrieving`

```
			static_assert(!is_wide_string<T> || TOML_ENABLE_WINDOWS_COMPAT,
						  "Retrieving values as wide-character strings is only "
						  "supported o...
```

[↑ Back to docs](toml_hpp_docs.md)


## S

### `SCRIPT`

```
//
// -         THIS FILE WAS ASSEMBLED FROM MULTIPLE HEADER FILES BY A SCRIPT - PLEASE DON'T EDIT IT DIRECTLY            -
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `SDK`

```
// causes link errors on emscripten
// causes Mac OS SDK version errors on some versions of Apple Clang
#define TOML_INT_CHARCONV 0
```

[↑ Back to docs](toml_hpp_docs.md)

### `SHALL`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](toml_hpp_docs.md)

### `SIMD`

```

// SIMD
#if !defined(TOML_ENABLE_SIMD) || (defined(TOML_ENABLE_SIMD) && TOML_ENABLE_SIMD) || TOML_INTELLISENSE
```

[↑ Back to docs](toml_hpp_docs.md)

### `SOFTWARE`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](toml_hpp_docs.md)

### `SPDX`

```
// https://github.com/marzer/tomlplusplus
// SPDX-License-Identifier: MIT
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `SPECIFIC`

```

// COMPILER-SPECIFIC WARNING MANAGEMENT

```

[↑ Back to docs](toml_hpp_docs.md)

### `SSZ`

```
					// YYYY-MM-DD HH:MMZ
					// YYYY-MM-DDTHH:MM:SSZ
					// YYYY-MM-DD HH:MM:SSZ
```

[↑ Back to docs](toml_hpp_docs.md)

### `Software`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated
// documentation files (the "Software"...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Specifications`

```
//
// TOML Language Specifications:
// latest:      https://github.com/toml-lang/toml/blob/master/README.md
```

[↑ Back to docs](toml_hpp_docs.md)

### `Spectre`

```
	__pragma(warning(disable : 5039)) /* potentially throwing function passed to 'extern "C"' function */              \
	__pragma(warning(disable : 5045...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Src`

```
	struct copy_ref_;
	template <typename Dest, typename Src>
	using copy_ref = typename copy_ref_<Dest, Src>::type;
```

[↑ Back to docs](toml_hpp_docs.md)

### `String`

```
	//    - I can (potentially) avoid forcing users to drag in <sstream> and <iomanip>.
	//    - Strings in C++. Honestly.

```

[↑ Back to docs](toml_hpp_docs.md)

### `Strings`

```
	//    - I can (potentially) avoid forcing users to drag in <sstream> and <iomanip>.
	//    - Strings in C++. Honestly.

```

[↑ Back to docs](toml_hpp_docs.md)

### `Support`

```
#if !TOML_LARGE_FILES
#error Support for !TOML_LARGE_FILES (i.e. 'small files') was removed in toml++ 3.0.0.
#endif
```

[↑ Back to docs](toml_hpp_docs.md)


## T

### `T`

```
// https://github.com/marzer/tomlplusplus
// SPDX-License-Identifier: MIT
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `TAB`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](toml_hpp_docs.md)

### `THE`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](toml_hpp_docs.md)

### `THIS`

```
//
// -         THIS FILE WAS ASSEMBLED FROM MULTIPLE HEADER FILES BY A SCRIPT - PLEASE DON'T EDIT IT DIRECTLY            -
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `TINAE`

```
			  time{ t },
			  offset{} // TINAE - icc bugfix
		{}
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML`

```
//
// TOML Language Specifications:
// latest:      https://github.com/toml-lang/toml/blob/master/README.md
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOMLPLUSPLUS_H`

```
//----------------------------------------------------------------------------------------------------------------------
#ifndef TOMLPLUSPLUS_HPP
#def...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOMLPLUSPLUS_HPP`

```
//----------------------------------------------------------------------------------------------------------------------
#ifndef TOMLPLUSPLUS_HPP
#def...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ABI_NAMESPACES`

```

#ifndef TOML_ABI_NAMESPACES
	#if TOML_DOXYGEN
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ABI_NAMESPACE_BOOL`

```
	#define TOML_ABI_NAMESPACE_START(name)		inline namespace name { static_assert(true)
	#define TOML_ABI_NAMESPACE_BOOL(cond, T, F)	TOML_ABI_NAMESPACE_S...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ABI_NAMESPACE_END`

```
	#define TOML_ABI_NAMESPACE_BOOL(cond, T, F)	TOML_ABI_NAMESPACE_START(TOML_CONCAT(TOML_EVAL_BOOL_, cond)(T, F))
	#define TOML_ABI_NAMESPACE_END				} s...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ABI_NAMESPACE_START`

```
	#define TOML_NAMESPACE						::toml::TOML_CONCAT(v, TOML_LIB_MAJOR)
	#define TOML_ABI_NAMESPACE_START(name)		inline namespace name { static_assert(tru...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ABSTRACT_INTERFACE`

```
// MSVC attributes
#define TOML_ABSTRACT_INTERFACE TOML_DECLSPEC(novtable)
#define TOML_EMPTY_BASES		TOML_DECLSPEC(empty_bases)
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ALL_INLINE`

```
// header-only mode
#if !defined(TOML_HEADER_ONLY) && defined(TOML_ALL_INLINE) // was TOML_ALL_INLINE pre-2.0
#define TOML_HEADER_ONLY TOML_ALL_INLINE
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ALWAYS_INLINE`

```

// TOML_ALWAYS_INLINE
#ifdef _MSC_VER
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ANON_NAMESPACE`

```
#if TOML_HEADER_ONLY
	#define TOML_ANON_NAMESPACE_START			static_assert(TOML_IMPLEMENTATION); TOML_IMPL_NAMESPACE_START
	#define TOML_ANON_NAMESPACE_E...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ANON_NAMESPACE_END`

```
	#define TOML_ANON_NAMESPACE_START			static_assert(TOML_IMPLEMENTATION); TOML_IMPL_NAMESPACE_START
	#define TOML_ANON_NAMESPACE_END				TOML_IMPL_NAMES...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ANON_NAMESPACE_START`

```
#if TOML_HEADER_ONLY
	#define TOML_ANON_NAMESPACE_START			static_assert(TOML_IMPLEMENTATION); TOML_IMPL_NAMESPACE_START
	#define TOML_ANON_NAMESPACE_E...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_API`

```

// dll/shared lib function exports (legacy - TOML_API was the old name for this setting)
#if !defined(TOML_EXPORTED_MEMBER_FUNCTION) && !defined(TOML...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ARCH_AMD64`

```
#if defined(__amd64__) || defined(__amd64) || defined(__x86_64__) || defined(__x86_64) || defined(_M_AMD64)
#define TOML_ARCH_AMD64 1
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ARCH_ARM`

```
	|| defined(_M_ARM64EC)
#define TOML_ARCH_ARM32 0
#define TOML_ARCH_ARM64 1
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ARCH_ARM32`

```
	|| defined(_M_ARM64EC)
#define TOML_ARCH_ARM32 0
#define TOML_ARCH_ARM64 1
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ARCH_ARM64`

```
#define TOML_ARCH_ARM32 0
#define TOML_ARCH_ARM64 1
#define TOML_ARCH_ARM	1
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ARCH_ITANIUM`

```
#if defined(__ia64__) || defined(__ia64) || defined(_IA64) || defined(__IA64__) || defined(_M_IA64)
#define TOML_ARCH_ITANIUM 1
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ARCH_X86`

```
#if defined(__i386__) || defined(_M_IX86)
#define TOML_ARCH_X86 1
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ARRAY_CREATED`

```
#if TOML_LIFETIME_HOOKS
		TOML_ARRAY_CREATED;
#endif
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ARRAY_DESTROYED`

```
#if TOML_LIFETIME_HOOKS
		TOML_ARRAY_DESTROYED;
#endif
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ASSERT`

```
#ifdef NDEBUG
#undef TOML_ASSERT
#define TOML_ASSERT(expr) static_assert(true)
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ASSERT_ASSUME`

```
#ifdef NDEBUG
#define TOML_ASSERT_ASSUME(expr) TOML_ASSUME(expr)
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ASSUME`

```

// TOML_ASSUME
#ifdef _MSC_VER
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ASYMMETRICAL_EQUALITY_OPS`

```

#define TOML_ASYMMETRICAL_EQUALITY_OPS(LHS, RHS, ...)                                                                  \
	__VA_ARGS__ TOML_NODISCARD ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ATTR`

```

// TOML_ATTR (gnu attributes)
#if TOML_CLANG || TOML_GCC || defined(__GNUC__)
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_BREAK_AT_PARSE_ERRORS`

```

#if defined(TOML_BREAK_AT_PARSE_ERRORS) && TOML_BREAK_AT_PARSE_ERRORS
#if defined(__has_builtin)
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_CALLCONV`

```
#endif
#ifndef TOML_CALLCONV
#define TOML_CALLCONV __cdecl
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_CHAR_8_STRINGS`

```

#ifdef TOML_CHAR_8_STRINGS
#if TOML_CHAR_8_STRINGS
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_CLANG`

```
#ifdef __clang__
#define TOML_CLANG __clang_major__
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_CLANG_VERSION`

```
#undef TOML_CLANG
#define TOML_CLANG_VERSION TOML_MAKE_VERSION(__clang_major__, __clang_minor__, __clang_patchlevel__)
#if TOML_CLANG_VERSION >= TOML_...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_CLOSED_ENUM`

```

// TOML_OPEN_ENUM + TOML_CLOSED_ENUM
#if TOML_CLANG || TOML_HAS_ATTR(enum_extensibility)
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_CLOSED_FLAGS_ENUM`

```

// TOML_OPEN_FLAGS_ENUM + TOML_CLOSED_FLAGS_ENUM
#define TOML_OPEN_FLAGS_ENUM   TOML_OPEN_ENUM TOML_FLAGS_ENUM
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_COMPILER_HAS_EXCEPTIONS`

```

// TOML_COMPILER_HAS_EXCEPTIONS
#if defined(__EXCEPTIONS) || defined(_CPPUNWIND) || defined(__cpp_exceptions)
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_COMPILER_HAS_RTTI`

```

// TOML_COMPILER_HAS_RTTI
#if defined(_CPPRTTI) || defined(__GXX_RTTI) || TOML_HAS_FEATURE(cxx_rtti)
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_CONCAT`

```

// TOML_CONCAT
#define TOML_CONCAT_1(x, y) x##y
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_CONCAT_1`

```
// TOML_CONCAT
#define TOML_CONCAT_1(x, y) x##y
#define TOML_CONCAT(x, y)	TOML_CONCAT_1(x, y)
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_CONFIG_HEADER`

```

#ifdef TOML_CONFIG_HEADER
#include TOML_CONFIG_HEADER
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_CONST`

```
	#define TOML_PURE					TOML_DECLSPEC(noalias)	TOML_ATTR(__pure__)
	#define TOML_CONST					TOML_DECLSPEC(noalias)	TOML_ATTR(__const__)
	#define TOML_PU...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_CONSTRAINED_TEMPLATE`

```
#define TOML_ENABLE_IF(...) , typename std::enable_if<(__VA_ARGS__), int>::type = 0
#define TOML_CONSTRAINED_TEMPLATE(condition, ...)                 ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_CONST_GETTER`

```
	#define TOML_PURE_GETTER			TOML_NODISCARD						TOML_PURE
	#define TOML_CONST_GETTER			TOML_NODISCARD						TOML_CONST
	#define TOML_PURE_INLINE_GETTER...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_CONST_INLINE_GETTER`

```
	#define TOML_PURE_INLINE_GETTER		TOML_NODISCARD	TOML_ALWAYS_INLINE	TOML_PURE
	#define TOML_CONST_INLINE_GETTER	TOML_NODISCARD	TOML_ALWAYS_INLINE	TOML...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_CPP`

```
#ifdef _MSVC_LANG
#define TOML_CPP _MSVC_LANG
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_CUDA`

```
#if defined(__CUDACC__) || defined(__CUDA_ARCH__) || defined(__CUDA_LIBDEVICE__)
#define TOML_CUDA 1
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_DECLSPEC`

```

// TOML_DECLSPEC (msvc attributes)
#ifdef _MSC_VER
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_DELETE_DEFAULTS`

```

#define TOML_DELETE_DEFAULTS(T)                                                                                        \
	T(const T&)			   = delete; ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_DISABLE_ARITHMETIC_WARNINGS`

```

#define TOML_DISABLE_ARITHMETIC_WARNINGS                                                                               \
	TOML_PRAGMA_CLANG(diagnosti...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_DISABLE_CODE_ANALYSIS_WARNINGS`

```
#pragma warning(pop)
#define TOML_DISABLE_CODE_ANALYSIS_WARNINGS                                                                            \
	__pragm...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_DISABLE_ENVIRONMENT_CHECKS`

```

#ifndef TOML_DISABLE_ENVIRONMENT_CHECKS
#define TOML_ENV_MESSAGE                                                                                     ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_DISABLE_SPAM_WARNINGS`

```

#define TOML_DISABLE_SPAM_WARNINGS                                                                                     \
	TOML_PRAGMA_CLANG_GE_9(diag...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_DISABLE_SPAM_WARNINGS_CLANG_10`

```
#undef TOML_DISABLE_SPAM_WARNINGS
#undef TOML_DISABLE_SPAM_WARNINGS_CLANG_10
#undef TOML_DISABLE_SPAM_WARNINGS_CLANG_11
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_DISABLE_SPAM_WARNINGS_CLANG_11`

```
#undef TOML_DISABLE_SPAM_WARNINGS_CLANG_10
#undef TOML_DISABLE_SPAM_WARNINGS_CLANG_11
#undef TOML_DISABLE_SUGGEST_ATTR_WARNINGS
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_DISABLE_SUGGEST_ATTR_WARNINGS`

```

#define TOML_DISABLE_SUGGEST_ATTR_WARNINGS                                                                             \
	TOML_PRAGMA_GCC(diagnostic ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_DISABLE_SWITCH_WARNINGS`

```

#define TOML_DISABLE_SWITCH_WARNINGS                                                                                   \
	TOML_PRAGMA_CLANG(diagnosti...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_DISABLE_WARNINGS`

```

#define TOML_DISABLE_WARNINGS                                                                                          \
	TOML_PRAGMA_CLANG(diagnosti...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_DOXYGEN`

```
#if defined(DOXYGEN) || defined(__DOXYGEN__) || defined(__POXY__) || defined(__poxy__)
#define TOML_DOXYGEN 1
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_EMPTY_BASES`

```
#define TOML_ABSTRACT_INTERFACE TOML_DECLSPEC(novtable)
#define TOML_EMPTY_BASES		TOML_DECLSPEC(empty_bases)

```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ENABLE_FLOAT16`

```

#ifndef TOML_ENABLE_FLOAT16
#define TOML_ENABLE_FLOAT16 0
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ENABLE_FORMATTERS`

```
// formatters
#if !defined(TOML_ENABLE_FORMATTERS) || (defined(TOML_ENABLE_FORMATTERS) && TOML_ENABLE_FORMATTERS) || TOML_INTELLISENSE
#undef TOML_ENA...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ENABLE_IF`

```
#endif
#define TOML_ENABLE_IF(...) , typename std::enable_if<(__VA_ARGS__), int>::type = 0
#define TOML_CONSTRAINED_TEMPLATE(condition, ...)          ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ENABLE_PARSER`

```
// parser
#if !defined(TOML_ENABLE_PARSER) && defined(TOML_PARSER) // was TOML_PARSER pre-3.0
#define TOML_ENABLE_PARSER TOML_PARSER
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ENABLE_SIMD`

```
// SIMD
#if !defined(TOML_ENABLE_SIMD) || (defined(TOML_ENABLE_SIMD) && TOML_ENABLE_SIMD) || TOML_INTELLISENSE
#undef TOML_ENABLE_SIMD
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ENABLE_UNRELEASED_FEATURES`

```
// experimental language features
#if !defined(TOML_ENABLE_UNRELEASED_FEATURES) && defined(TOML_UNRELEASED_FEATURES) // was TOML_UNRELEASED_FEATURES
	...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ENABLE_WARNINGS`

```

#define TOML_ENABLE_WARNINGS                                                                                           \
	TOML_PRAGMA_CLANG(diagnosti...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ENABLE_WINDOWS_COMPAT`

```
// windows compat
#if !defined(TOML_ENABLE_WINDOWS_COMPAT) && defined(TOML_WINDOWS_COMPAT) // was TOML_WINDOWS_COMPAT pre-3.0
#define TOML_ENABLE_WIND...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ENV_MESSAGE`

```
#ifndef TOML_DISABLE_ENVIRONMENT_CHECKS
#define TOML_ENV_MESSAGE                                                                                      ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_EVAL_BOOL_`

```

#define TOML_EVAL_BOOL_1(T, F) T
#define TOML_EVAL_BOOL_0(T, F) F
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_EVAL_BOOL_0`

```
#define TOML_EVAL_BOOL_1(T, F) T
#define TOML_EVAL_BOOL_0(T, F) F

```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_EVAL_BOOL_1`

```

#define TOML_EVAL_BOOL_1(T, F) T
#define TOML_EVAL_BOOL_0(T, F) F
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_EXCEPTIONS`

```
#if TOML_COMPILER_HAS_EXCEPTIONS
#if !defined(TOML_EXCEPTIONS) || (defined(TOML_EXCEPTIONS) && TOML_EXCEPTIONS)
#undef TOML_EXCEPTIONS
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_EXPORTED_CLASS`

```
#if !defined(TOML_EXPORTED_MEMBER_FUNCTION) && !defined(TOML_EXPORTED_STATIC_FUNCTION)                                 \
	&& !defined(TOML_EXPORTED_FR...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_EXPORTED_FREE_FUNCTION`

```
#if !defined(TOML_EXPORTED_MEMBER_FUNCTION) && !defined(TOML_EXPORTED_STATIC_FUNCTION)                                 \
	&& !defined(TOML_EXPORTED_FR...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_EXPORTED_MEMBER_FUNCTION`

```
// dll/shared lib function exports (legacy - TOML_API was the old name for this setting)
#if !defined(TOML_EXPORTED_MEMBER_FUNCTION) && !defined(TOML_...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_EXPORTED_STATIC_FUNCTION`

```
// dll/shared lib function exports (legacy - TOML_API was the old name for this setting)
#if !defined(TOML_EXPORTED_MEMBER_FUNCTION) && !defined(TOML_...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_EXTERNAL_LINKAGE`

```
	#define TOML_ANON_NAMESPACE					TOML_NAMESPACE::impl
	#define TOML_EXTERNAL_LINKAGE				inline
	#define TOML_INTERNAL_LINKAGE				inline
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_FLAGS_ENUM`

```

// TOML_FLAGS_ENUM
#if TOML_CLANG || TOML_HAS_ATTR(flag_enum)
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_FLOAT128`

```
	&& __FLT128_MANT_DIG__ > __LDBL_MANT_DIG__
#define TOML_FLOAT128 __float128
#endif
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_FLOAT16_DIG`

```
#undef TOML_FLOAT128
#undef TOML_FLOAT16_DIG
#undef TOML_FLOAT16_LIMITS_SET
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_FLOAT16_LIMITS_SET`

```
#undef TOML_FLOAT16_DIG
#undef TOML_FLOAT16_LIMITS_SET
#undef TOML_FLOAT16_MANT_DIG
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_FLOAT16_MANT_DIG`

```
#undef TOML_FLOAT16_LIMITS_SET
#undef TOML_FLOAT16_MANT_DIG
#undef TOML_FLOAT16_MAX_10_EXP
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_FLOAT16_MAX_10_EXP`

```
#undef TOML_FLOAT16_MANT_DIG
#undef TOML_FLOAT16_MAX_10_EXP
#undef TOML_FLOAT16_MAX_EXP
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_FLOAT16_MAX_EXP`

```
#undef TOML_FLOAT16_MAX_10_EXP
#undef TOML_FLOAT16_MAX_EXP
#undef TOML_FLOAT16_MIN_10_EXP
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_FLOAT16_MIN_10_EXP`

```
#undef TOML_FLOAT16_MAX_EXP
#undef TOML_FLOAT16_MIN_10_EXP
#undef TOML_FLOAT16_MIN_EXP
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_FLOAT16_MIN_EXP`

```
#undef TOML_FLOAT16_MIN_10_EXP
#undef TOML_FLOAT16_MIN_EXP
#undef TOML_GCC
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_FLOAT_CHARCONV`

```

#if !defined(TOML_FLOAT_CHARCONV) && (TOML_GCC || TOML_CLANG || (TOML_ICC && !TOML_ICC_CL))
// not supported by any version of GCC or Clang as of 26/...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_GCC`

```
#if defined(__GNUC__) && !TOML_CLANG && !TOML_ICC
#define TOML_GCC __GNUC__
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_HAS_ATTR`

```

// TOML_HAS_ATTR
#ifdef __has_attribute
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_HAS_BUILTIN`

```
#ifdef __has_builtin
#define TOML_HAS_BUILTIN(name) __has_builtin(name)
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_HAS_CHAR8`

```
		&& __cpp_lib_char8_t >= 201907)
#define TOML_HAS_CHAR8 1
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_HAS_CPP_ATTR`

```

// TOML_HAS_CPP_ATTR
#ifdef __has_cpp_attribute
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_HAS_CUSTOM_OPTIONAL_TYPE`

```
#ifdef TOML_OPTIONAL_TYPE
#define TOML_HAS_CUSTOM_OPTIONAL_TYPE 1
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_HAS_FEATURE`

```

// TOML_HAS_FEATURE
#ifdef __has_feature
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_HAS_INCLUDE`

```

// TOML_HAS_INCLUDE
#ifdef __has_include
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_HAS_SSE2`

```
	|| (defined(_MSC_VER) && (defined(_M_AMD64) || defined(_M_X64) || (defined(_M_IX86_FP) && _M_IX86_FP >= 2)))
#define TOML_HAS_SSE2 1
#endif
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_HAS_SSE4_1`

```
#if defined(__SSE4_1__) || (defined(_MSC_VER) && (defined(__AVX__) || defined(__AVX2__)))
#define TOML_HAS_SSE4_1 1
#endif
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_HEADER_ONLY`

```
// header-only mode
#if !defined(TOML_HEADER_ONLY) && defined(TOML_ALL_INLINE) // was TOML_ALL_INLINE pre-2.0
#define TOML_HEADER_ONLY TOML_ALL_INLINE
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_HIDDEN_CONSTRAINT`

```
	TOML_REQUIRES(condition)
#define TOML_HIDDEN_CONSTRAINT(condition, ...) TOML_CONSTRAINED_TEMPLATE(condition, __VA_ARGS__)

```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ICC`

```
#ifdef __INTEL_COMPILER
#define TOML_ICC __INTEL_COMPILER
#ifdef __ICL
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_ICC_CL`

```
#ifdef __ICL
#define TOML_ICC_CL TOML_ICC
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_IMPLEMENTATION`

```
// internal implementation switch
#if defined(TOML_IMPLEMENTATION) || TOML_HEADER_ONLY
#undef TOML_IMPLEMENTATION
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_IMPL_NAMESPACE_END`

```
#define TOML_IMPL_NAMESPACE_START				TOML_NAMESPACE_START { namespace impl
#define TOML_IMPL_NAMESPACE_END					} TOML_NAMESPACE_END
#if TOML_HEADER_ON...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_IMPL_NAMESPACE_START`

```
#endif
#define TOML_IMPL_NAMESPACE_START				TOML_NAMESPACE_START { namespace impl
#define TOML_IMPL_NAMESPACE_END					} TOML_NAMESPACE_END
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_INCLUDE_WINDOWS_H`

```

#ifndef TOML_INCLUDE_WINDOWS_H
#define TOML_INCLUDE_WINDOWS_H 0
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_INT128`

```
#ifdef __SIZEOF_INT128__
#define TOML_INT128	 __int128_t
#define TOML_UINT128 __uint128_t
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_INTELLISENSE`

```
#ifdef __INTELLISENSE__
#define TOML_INTELLISENSE 1
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_INTERNAL_LINKAGE`

```
	#define TOML_EXTERNAL_LINKAGE				inline
	#define TOML_INTERNAL_LINKAGE				inline
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_INT_CHARCONV`

```
#endif
#if !defined(TOML_INT_CHARCONV) && (defined(__EMSCRIPTEN__) || defined(__APPLE__))
// causes link errors on emscripten
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LANG_AT_LEAST`

```

#define TOML_LANG_AT_LEAST(major, minor, patch)											\
		(TOML_LANG_EFFECTIVE_VERSION >= TOML_MAKE_VERSION(major, minor, patch))
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LANG_EFFECTIVE_VERSION`

```
#if TOML_ENABLE_UNRELEASED_FEATURES
	#define TOML_LANG_EFFECTIVE_VERSION													\
		TOML_MAKE_VERSION(TOML_LANG_MAJOR, TOML_LANG_MINOR, TOML_LANG...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LANG_HIGHER_THAN`

```

#define TOML_LANG_HIGHER_THAN(major, minor, patch)										\
		(TOML_LANG_EFFECTIVE_VERSION > TOML_MAKE_VERSION(major, minor, patch))
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LANG_MAJOR`

```

#define TOML_LANG_MAJOR 1
#define TOML_LANG_MINOR 0
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LANG_MINOR`

```
#define TOML_LANG_MAJOR 1
#define TOML_LANG_MINOR 0
#define TOML_LANG_PATCH 0
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LANG_PATCH`

```
#define TOML_LANG_MINOR 0
#define TOML_LANG_PATCH 0

```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LANG_UNRELEASED`

```

#define TOML_LANG_UNRELEASED															\
		TOML_LANG_HIGHER_THAN(TOML_LANG_MAJOR, TOML_LANG_MINOR, TOML_LANG_PATCH)
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LARGE_FILES`

```

#ifdef TOML_LARGE_FILES
#if !TOML_LARGE_FILES
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LAUNDER`

```
#if (!defined(__apple_build_version__) && TOML_CLANG >= 8) || TOML_GCC >= 7 || TOML_ICC >= 1910 || TOML_MSVC >= 1914
#define TOML_LAUNDER(x) __builtin...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LIB_MAJOR`

```

#define TOML_LIB_MAJOR 3
#define TOML_LIB_MINOR 3
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LIB_MINOR`

```
#define TOML_LIB_MAJOR 3
#define TOML_LIB_MINOR 3
#define TOML_LIB_PATCH 0
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LIB_PATCH`

```
#define TOML_LIB_MINOR 3
#define TOML_LIB_PATCH 0

```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LIB_SINGLE_HEADER`

```

#define	TOML_LIB_SINGLE_HEADER 1

```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LIFETIME_HOOKS`

```

#ifndef TOML_LIFETIME_HOOKS
#define TOML_LIFETIME_HOOKS 0
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LIKELY`

```

// TOML_LIKELY
#if TOML_CPP >= 20 && TOML_HAS_CPP_ATTR(likely) >= 201803
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_LIKELY_CASE`

```
#define TOML_LIKELY(...) (__VA_ARGS__) [[likely]]
#define TOML_LIKELY_CASE [[likely]]
#elif TOML_GCC || TOML_CLANG || TOML_HAS_BUILTIN(__builtin_expec...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_MAKE_FLAGS`

```

// TOML_MAKE_FLAGS
#define TOML_MAKE_FLAGS_2(T, op, linkage)                                                                              \
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_MAKE_FLAGS_`

```
// TOML_MAKE_FLAGS
#define TOML_MAKE_FLAGS_2(T, op, linkage)                                                                              \
	TOML_CONS...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_MAKE_FLAGS_1`

```
	static_assert(true)
#define TOML_MAKE_FLAGS_1(T, linkage)                                                                                  \
	static_...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_MAKE_FLAGS_2`

```
// TOML_MAKE_FLAGS
#define TOML_MAKE_FLAGS_2(T, op, linkage)                                                                              \
	TOML_CONS...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_MAKE_STRING`

```

// TOML_MAKE_STRING
#define TOML_MAKE_STRING_1(s) #s
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_MAKE_STRING_1`

```
// TOML_MAKE_STRING
#define TOML_MAKE_STRING_1(s) #s
#define TOML_MAKE_STRING(s)	  TOML_MAKE_STRING_1(s)
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_MAKE_VERSION`

```

#define TOML_MAKE_VERSION(major, minor, patch) (((major)*10000) + ((minor)*100) + ((patch)))

```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_MAX_NESTED_VALUES`

```

#ifndef TOML_MAX_NESTED_VALUES
#define TOML_MAX_NESTED_VALUES 256
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_MSVC`

```
#if defined(_MSC_VER) && !TOML_CLANG && !TOML_ICC
#define TOML_MSVC _MSC_VER
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_NAMESPACE`

```
#if TOML_ABI_NAMESPACES
	#define TOML_NAMESPACE_START				namespace toml { inline namespace TOML_CONCAT(v, TOML_LIB_MAJOR)
	#define TOML_NAMESPACE_END	...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_NAMESPACE_END`

```
	#define TOML_NAMESPACE_START				namespace toml { inline namespace TOML_CONCAT(v, TOML_LIB_MAJOR)
	#define TOML_NAMESPACE_END					} static_assert(true...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_NAMESPACE_START`

```
#if TOML_ABI_NAMESPACES
	#define TOML_NAMESPACE_START				namespace toml { inline namespace TOML_CONCAT(v, TOML_LIB_MAJOR)
	#define TOML_NAMESPACE_END	...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_NEVER_INLINE`

```

// TOML_NEVER_INLINE
#ifdef _MSC_VER
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_NODISCARD`

```

// TOML_NODISCARD
#if TOML_CPP >= 17 && TOML_HAS_CPP_ATTR(nodiscard) >= 201603
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_NODISCARD_CTOR`

```

// TOML_NODISCARD_CTOR
#if TOML_CPP >= 17 && TOML_HAS_CPP_ATTR(nodiscard) >= 201907
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_OPEN_ENUM`

```

// TOML_OPEN_ENUM + TOML_CLOSED_ENUM
#if TOML_CLANG || TOML_HAS_ATTR(enum_extensibility)
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_OPEN_FLAGS_ENUM`

```

// TOML_OPEN_FLAGS_ENUM + TOML_CLOSED_FLAGS_ENUM
#define TOML_OPEN_FLAGS_ENUM   TOML_OPEN_ENUM TOML_FLAGS_ENUM
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_OPTIONAL_TYPE`

```
// custom optional
#ifdef TOML_OPTIONAL_TYPE
#define TOML_HAS_CUSTOM_OPTIONAL_TYPE 1
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_OVERALIGNED`

```
#if defined(__APPLE__) || defined(__MINGW32__) || defined(__MINGW64__)
#define TOML_OVERALIGNED
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PARSER`

```
// parser
#if !defined(TOML_ENABLE_PARSER) && defined(TOML_PARSER) // was TOML_PARSER pre-3.0
#define TOML_ENABLE_PARSER TOML_PARSER
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PARSER_TYPENAME`

```
#if TOML_EXCEPTIONS
#define TOML_PARSER_TYPENAME TOML_NAMESPACE::impl::impl_ex::parser
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PARSE_ERROR_BASE`

```
#if TOML_DOXYGEN || !TOML_EXCEPTIONS
#define TOML_PARSE_ERROR_BASE
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PARSE_FILE_ERROR`

```
#if TOML_EXCEPTIONS
#define TOML_PARSE_FILE_ERROR(msg, path)                                                                               \
	throw pa...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_POP_WARNINGS`

```

#define TOML_POP_WARNINGS                                                                                              \
	TOML_PRAGMA_CLANG(diagnosti...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PRAGMA_CLANG`

```
#if TOML_CLANG
#define TOML_PRAGMA_CLANG(decl) _Pragma(TOML_MAKE_STRING(clang decl))
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PRAGMA_CLANG_GE_10`

```
#if TOML_CLANG >= 10
#define TOML_PRAGMA_CLANG_GE_10(decl) TOML_PRAGMA_CLANG(decl)
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PRAGMA_CLANG_GE_11`

```
#if TOML_CLANG >= 11
#define TOML_PRAGMA_CLANG_GE_11(decl) TOML_PRAGMA_CLANG(decl)
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PRAGMA_CLANG_GE_9`

```
#if TOML_CLANG >= 9
#define TOML_PRAGMA_CLANG_GE_9(decl) TOML_PRAGMA_CLANG(decl)
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PRAGMA_GCC`

```
#if TOML_GCC
#define TOML_PRAGMA_GCC(decl) _Pragma(TOML_MAKE_STRING(GCC decl))
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PRAGMA_ICC`

```
#if TOML_ICC
#define TOML_PRAGMA_ICC(...) __pragma(__VA_ARGS__)
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PRAGMA_MSVC`

```
#if TOML_MSVC
#define TOML_PRAGMA_MSVC(...) __pragma(__VA_ARGS__)
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PRAGMA_XXXX`

```

// TOML_PRAGMA_XXXX (compiler-specific pragmas)
#if TOML_CLANG
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PURE`

```
#ifdef NDEBUG
	#define TOML_PURE					TOML_DECLSPEC(noalias)	TOML_ATTR(__pure__)
	#define TOML_CONST					TOML_DECLSPEC(noalias)	TOML_ATTR(__const__)
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PURE_GETTER`

```
	#define TOML_CONST					TOML_DECLSPEC(noalias)	TOML_ATTR(__const__)
	#define TOML_PURE_GETTER			TOML_NODISCARD						TOML_PURE
	#define TOML_CONST_GETT...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PURE_INLINE_GETTER`

```
	#define TOML_CONST_GETTER			TOML_NODISCARD						TOML_CONST
	#define TOML_PURE_INLINE_GETTER		TOML_NODISCARD	TOML_ALWAYS_INLINE	TOML_PURE
	#define TOM...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_PUSH_WARNINGS`

```

#define TOML_PUSH_WARNINGS                                                                                             \
	TOML_PRAGMA_CLANG(diagnosti...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_REQUIRES`

```
#if defined(__cpp_concepts) && __cpp_concepts >= 201907
#define TOML_REQUIRES(...) requires(__VA_ARGS__)
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_RETURNS_BY_THROWING`

```
#if TOML_EXCEPTIONS
#define TOML_RETURNS_BY_THROWING [[noreturn]]
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SA_LIST_BEG`

```
	#define TOML_SA_LIST_SEP	", "
	#define TOML_SA_LIST_BEG	" ("
	#define TOML_SA_LIST_END	")"
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SA_LIST_END`

```
	#define TOML_SA_LIST_BEG	" ("
	#define TOML_SA_LIST_END	")"
	#define TOML_SA_LIST_NEW	" "
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SA_LIST_NEW`

```
	#define TOML_SA_LIST_END	")"
	#define TOML_SA_LIST_NEW	" "
	#define TOML_SA_LIST_NXT	", "
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SA_LIST_NXT`

```
	#define TOML_SA_LIST_NEW	" "
	#define TOML_SA_LIST_NXT	", "

```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SA_LIST_SEP`

```
	#define TOML_SA_NEWLINE		" "
	#define TOML_SA_LIST_SEP	", "
	#define TOML_SA_LIST_BEG	" ("
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SA_NATIVE_VALUE_TYPE_LIST`

```

#define TOML_SA_NATIVE_VALUE_TYPE_LIST							\
	TOML_SA_LIST_BEG	"std::string"							\
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SA_NEWLINE`

```

	#define TOML_SA_NEWLINE		" "
	#define TOML_SA_LIST_SEP	", "
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SA_NODE_TYPE_LIST`

```

#define TOML_SA_NODE_TYPE_LIST									\
	TOML_SA_LIST_BEG	"toml::table"							\
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SA_UNWRAPPED_NODE_TYPE_LIST`

```

#define TOML_SA_UNWRAPPED_NODE_TYPE_LIST						\
	TOML_SA_LIST_NEW	"A native TOML value type"				\
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SA_VALUE_EXACT_FUNC_MESSAGE`

```

#define TOML_SA_VALUE_EXACT_FUNC_MESSAGE(type_arg)															\
	"The " type_arg " must be one of:"																		\
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SA_VALUE_FUNC_MESSAGE`

```

#define TOML_SA_VALUE_FUNC_MESSAGE(type_arg)																\
	"The " type_arg " must be one of:"																		\
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SA_VALUE_MESSAGE_CONST_CHAR8`

```
	#define TOML_SA_VALUE_MESSAGE_U8STRING_VIEW		TOML_SA_LIST_SEP "std::u8string_view"
	#define TOML_SA_VALUE_MESSAGE_CONST_CHAR8		TOML_SA_LIST_SEP "cons...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SA_VALUE_MESSAGE_U8STRING_VIEW`

```
#if TOML_HAS_CHAR8
	#define TOML_SA_VALUE_MESSAGE_U8STRING_VIEW		TOML_SA_LIST_SEP "std::u8string_view"
	#define TOML_SA_VALUE_MESSAGE_CONST_CHAR8		TOM...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SA_VALUE_MESSAGE_WSTRING`

```
#if TOML_ENABLE_WINDOWS_COMPAT
	#define TOML_SA_VALUE_MESSAGE_WSTRING			TOML_SA_LIST_SEP "std::wstring"
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SHARED_LIB`

```
// is the library being built as a shared lib/dll using meson and friends?
#ifndef TOML_SHARED_LIB
#define TOML_SHARED_LIB 0
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SIMPLE_STATIC_ASSERT_MESSAGES`

```

#define TOML_SIMPLE_STATIC_ASSERT_MESSAGES 1

```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SMALL_FLOAT_TYPE`

```
#endif
#ifdef TOML_SMALL_FLOAT_TYPE
	template <>
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_SMALL_INT_TYPE`

```
#endif
#ifdef TOML_SMALL_INT_TYPE
	template <>
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_TABLE_CREATED`

```
#if TOML_LIFETIME_HOOKS
		TOML_TABLE_CREATED;
#endif
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_TABLE_DESTROYED`

```
#if TOML_LIFETIME_HOOKS
		TOML_TABLE_DESTROYED;
#endif
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_TRIVIAL_ABI`

```

// TOML_TRIVIAL_ABI
#if TOML_CLANG || TOML_HAS_ATTR(__trivial_abi__)
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_UINT128`

```
#define TOML_INT128	 __int128_t
#define TOML_UINT128 __uint128_t
#endif
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_UNDEF_MACROS`

```

#ifndef TOML_UNDEF_MACROS
#define TOML_UNDEF_MACROS 1
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_UNLIKELY`

```

// TOML_UNLIKELY
#if TOML_CPP >= 20 && TOML_HAS_CPP_ATTR(unlikely) >= 201803
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_UNLIKELY_CASE`

```
#define TOML_UNLIKELY(...) (__VA_ARGS__) [[unlikely]]
#define TOML_UNLIKELY_CASE [[unlikely]]
#elif TOML_GCC || TOML_CLANG || TOML_HAS_BUILTIN(__built...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_UNREACHABLE`

```

// TOML_UNREACHABLE
#ifdef _MSC_VER
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_UNRELEASED_FEATURES`

```
// experimental language features
#if !defined(TOML_ENABLE_UNRELEASED_FEATURES) && defined(TOML_UNRELEASED_FEATURES) // was TOML_UNRELEASED_FEATURES
	...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_UNUSED`

```

#define TOML_UNUSED(...) static_cast<void>(__VA_ARGS__)

```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_VALUE_CREATED`

```
#if TOML_LIFETIME_HOOKS
			TOML_VALUE_CREATED;
#endif
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_VALUE_DESTROYED`

```
		{
			TOML_VALUE_DESTROYED;
		}
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_WINDOWS`

```
#if defined(WIN32) || defined(_WIN32) || defined(__WIN32__) || defined(__NT__) || defined(__CYGWIN__)
#define TOML_WINDOWS 1
#else
```

[↑ Back to docs](toml_hpp_docs.md)

### `TOML_WINDOWS_COMPAT`

```
// windows compat
#if !defined(TOML_ENABLE_WINDOWS_COMPAT) && defined(TOML_WINDOWS_COMPAT) // was TOML_WINDOWS_COMPAT pre-3.0
#define TOML_ENABLE_WIND...
```

[↑ Back to docs](toml_hpp_docs.md)

### `TORT`

```
// WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
// COPYRIGHT HOLDERS BE LIABL...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Table`

```

		template <typename T, typename Table>
		using for_each_value_ref = impl::copy_cvref<impl::wrap_node<impl::remove_cvref<impl::unwrap_node<T>>>, Tabl...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Thanks`

```
	"https://github.com/marzer/tomlplusplus/issues to help me improve support for your target environment. "           \
	"Thanks!"

```

[↑ Back to docs](toml_hpp_docs.md)

### `The`

```
// file was assembled from a number of smaller files by a python script, and code contributions should not be made
// against it directly. You should ...
```

[↑ Back to docs](toml_hpp_docs.md)

### `These`

```
//    and exception mode (reporting parse failures by throwing). Two totally different control flows.
//    These macros encapsulate the differences b...
```

[↑ Back to docs](toml_hpp_docs.md)

### `They`

```
//    as though I was only targeting one mode and not want yeet myself into the sun.
//    They're all #undef'd at the bottom of the parser's implemen...
```

[↑ Back to docs](toml_hpp_docs.md)

### `ToruNiina`

```
#if TOML_CPP < 201103L
#error toml++ requires C++17 or higher. For a pre-C++11 TOML library see https://github.com/ToruNiina/Boost.toml
#elif TOML_CPP...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Two`

```
// A: The parser needs to work in exceptionless mode (returning error objects directly)
//    and exception mode (reporting parse failures by throwing...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Type`

```
	// other 'native' value_traits specializations
	template <typename T, node_type NodeType>
	struct native_value_traits
```

[↑ Back to docs](toml_hpp_docs.md)


## U

### `U`

```
//
// -         THIS FILE WAS ASSEMBLED FROM MULTIPLE HEADER FILES BY A SCRIPT - PLEASE DON'T EDIT IT DIRECTLY            -
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `U00010000`

```
			case 0x04:
				return (U'\uF900' <= c && c <= U'\uFDCF') || (U'\uFDF0' <= c && c <= U'\uFFFD') || U'\U00010000' <= c;
			default: TOML_UNREACHABLE;
```

[↑ Back to docs](toml_hpp_docs.md)

### `U000EFFFF`

```

		if (c < U'\xB2' || c > U'\U000EFFFF')
			return false;
```

[↑ Back to docs](toml_hpp_docs.md)

### `USE`

```
// COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
// OTHERWISE, ARISING FROM, OUT OF...
```

[↑ Back to docs](toml_hpp_docs.md)

### `UTF`

```

			// decide whether we need to use the UTF-8 decoder or if we can treat this block as plain ASCII
			const auto ascii_fast_path = !decoder_.needs_mo...
```

[↑ Back to docs](toml_hpp_docs.md)


## V

### `Value`

```
{
	template <typename ValueType>
	class value : public node
```

[↑ Back to docs](toml_hpp_docs.md)

### `ValueArgs`

```
								  typename KeyType,
								  typename... ValueArgs)
		iterator emplace_hint(const_iterator hint, KeyType&& key, ValueArgs&&... args)
```

[↑ Back to docs](toml_hpp_docs.md)

### `ValueType`

```
{
	template <typename ValueType>
	class value : public node
```

[↑ Back to docs](toml_hpp_docs.md)

### `ViewedType`

```
{
	template <typename ViewedType>
	class TOML_TRIVIAL_ABI node_view
```

[↑ Back to docs](toml_hpp_docs.md)


## W

### `WARNING`

```

// COMPILER-SPECIFIC WARNING MANAGEMENT

```

[↑ Back to docs](toml_hpp_docs.md)

### `WARRANTIES`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](toml_hpp_docs.md)

### `WARRANTY`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](toml_hpp_docs.md)

### `WAS`

```
//
// -         THIS FILE WAS ASSEMBLED FROM MULTIPLE HEADER FILES BY A SCRIPT - PLEASE DON'T EDIT IT DIRECTLY            -
//
```

[↑ Back to docs](toml_hpp_docs.md)

### `WHETHER`

```
// WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
// COPYRIGHT HOLDERS BE LIABL...
```

[↑ Back to docs](toml_hpp_docs.md)

### `WIN32`

```
#endif
#if defined(WIN32) || defined(_WIN32) || defined(__WIN32__) || defined(__NT__) || defined(__CYGWIN__)
#define TOML_WINDOWS 1
```

[↑ Back to docs](toml_hpp_docs.md)

### `WITH`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](toml_hpp_docs.md)

### `WITHOUT`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
// WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wall`

```
	TOML_PRAGMA_GCC(diagnostic push)                                                                                   \
	TOML_PRAGMA_GCC(diagnostic igno...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Warnings`

```

#if TOML_HAS_INCLUDE(<CodeAnalysis/Warnings.h>)
#pragma warning(push, 0)
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wcast`

```
	TOML_PRAGMA_GCC(diagnostic ignored "-Wpadded")                                                                     \
	TOML_PRAGMA_GCC(diagnostic igno...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wchar`

```
	TOML_PRAGMA_CLANG(diagnostic ignored "-Wdouble-promotion")                                                         \
	TOML_PRAGMA_CLANG(diagnostic ig...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wcomment`

```
	TOML_PRAGMA_GCC(diagnostic ignored "-Wcast-align")                                                                 \
	TOML_PRAGMA_GCC(diagnostic igno...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wctad`

```
#define TOML_DISABLE_SPAM_WARNINGS                                                                                     \
	TOML_PRAGMA_CLANG_GE_9(diagn...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wdouble`

```
	TOML_PRAGMA_CLANG(diagnostic ignored "-Wfloat-equal")                                                              \
	TOML_PRAGMA_CLANG(diagnostic ig...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wduplicated`

```
	TOML_PRAGMA_GCC(diagnostic ignored "-Wnull-dereference")                                                           \
	TOML_PRAGMA_GCC(diagnostic igno...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Weverything`

```
	TOML_PRAGMA_CLANG(diagnostic push)                                                                                 \
	TOML_PRAGMA_CLANG(diagnostic ig...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wextra`

```
	TOML_PRAGMA_GCC(diagnostic ignored "-Wall")                                                                        \
	TOML_PRAGMA_GCC(diagnostic igno...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wfloat`

```
#define TOML_DISABLE_ARITHMETIC_WARNINGS                                                                               \
	TOML_PRAGMA_CLANG(diagnostic...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wheader`

```
#elif TOML_CLANG
TOML_PRAGMA_CLANG(diagnostic ignored "-Wheader-hygiene")
#if TOML_CLANG >= 12
```

[↑ Back to docs](toml_hpp_docs.md)

### `WideCharToMultiByte`

```

extern "C" __declspec(dllimport) int __stdcall WideCharToMultiByte(unsigned int CodePage,
																   unsigned long dwFlags,
```

[↑ Back to docs](toml_hpp_docs.md)

### `Windows`

```

	// string value_traits specializations - wchar_t-based strings on Windows
#if TOML_ENABLE_WINDOWS_COMPAT
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wmaybe`

```
	TOML_PRAGMA_GCC(diagnostic ignored "-Wmissing-field-initializers")                                                 \
	TOML_PRAGMA_GCC(diagnostic igno...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wmissing`

```
	TOML_PRAGMA_CLANG(diagnostic ignored "-Wchar-subscripts")                                                          \
	TOML_PRAGMA_CLANG(diagnostic ig...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wnoexcept`

```
	TOML_PRAGMA_GCC(diagnostic ignored "-Wmaybe-uninitialized")                                                        \
	TOML_PRAGMA_GCC(diagnostic igno...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wnull`

```
	TOML_PRAGMA_GCC(diagnostic ignored "-Wnoexcept")                                                                   \
	TOML_PRAGMA_GCC(diagnostic igno...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wpadded`

```
	TOML_PRAGMA_CLANG(diagnostic ignored "-Wmissing-field-initializers")                                               \
	TOML_PRAGMA_CLANG(diagnostic ig...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wpedantic`

```
	TOML_PRAGMA_GCC(diagnostic ignored "-Wextra")                                                                      \
	TOML_PRAGMA_GCC(diagnostic igno...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wreserved`

```
#if TOML_CLANG == 13
TOML_PRAGMA_CLANG(diagnostic ignored "-Wreserved-identifier")
#endif
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wshift`

```
	TOML_PRAGMA_CLANG(diagnostic ignored "-Wchar-subscripts")                                                          \
	TOML_PRAGMA_CLANG(diagnostic ig...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wsign`

```
	TOML_PRAGMA_GCC(diagnostic ignored "-Wfloat-equal")                                                                \
	TOML_PRAGMA_GCC(diagnostic igno...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wsubobject`

```
	TOML_PRAGMA_GCC(diagnostic ignored "-Wchar-subscripts")                                                            \
	TOML_PRAGMA_GCC(diagnostic igno...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wsuggest`

```
	TOML_PRAGMA_CLANG_GE_10(diagnostic ignored "-Wzero-as-null-pointer-constant")                                      \
	TOML_PRAGMA_CLANG_GE_11(diagnos...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wswitch`

```
#define TOML_DISABLE_SWITCH_WARNINGS                                                                                   \
	TOML_PRAGMA_CLANG(diagnostic...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wtype`

```
	TOML_PRAGMA_GCC(diagnostic ignored "-Wcomment")                                                                    \
	TOML_PRAGMA_GCC(diagnostic igno...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wunknown`

```
	TOML_PRAGMA_CLANG(diagnostic push)                                                                                 \
	TOML_PRAGMA_CLANG(diagnostic ig...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wuseless`

```
	TOML_PRAGMA_GCC(diagnostic ignored "-Wtype-limits")                                                                \
	TOML_PRAGMA_GCC(diagnostic igno...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wweak`

```
	TOML_PRAGMA_CLANG_GE_11(diagnostic ignored "-Wsuggest-destructor-override")                                        \
	TOML_PRAGMA_CLANG(diagnostic ig...
```

[↑ Back to docs](toml_hpp_docs.md)

### `Wzero`

```
	TOML_PRAGMA_CLANG_GE_9(diagnostic ignored "-Wctad-maybe-unsupported")                                              \
	TOML_PRAGMA_CLANG_GE_10(diagnos...
```

[↑ Back to docs](toml_hpp_docs.md)


## X

### `XXXX`

```

// TOML_PRAGMA_XXXX (compiler-specific pragmas)
#if TOML_CLANG
```

[↑ Back to docs](toml_hpp_docs.md)

### `Xcode`

```
// - https://github.com/marzer/tomlplusplus/issues/189
// - https://en.wikipedia.org/wiki/Xcode
// - https://stackoverflow.com/questions/19387043/how-...
```

[↑ Back to docs](toml_hpp_docs.md)


## Y

### `YYYY`

```

			// "YYYY"
			uint32_t digits[4];
```

[↑ Back to docs](toml_hpp_docs.md)

### `You`

```
// file was assembled from a number of smaller files by a python script, and code contributions should not be made
// against it directly. You should ...
```

[↑ Back to docs](toml_hpp_docs.md)


## _

### `__m128i`

```
			{
				__m128i mask = _mm_setzero_si128();
				for (const char* const e = str + simdable; str < e; str += chars_per_vector)
```

[↑ Back to docs](toml_hpp_docs.md)

### `_huge_`

```
	// Q: "why not use std::find and std::min?"
	// A: Because <algorithm> is _huge_ and these would be the only things I used from it.
	//    I don't wa...
```

[↑ Back to docs](toml_hpp_docs.md)

### `_mm_cmpeq_epi8`

```
#else
				if (_mm_movemask_epi8(_mm_cmpeq_epi8(has_error, _mm_setzero_si128())) != 0xFFFF)
					return false;
```

[↑ Back to docs](toml_hpp_docs.md)

### `_mm_cmpgt_epi8`

```
				}
				const __m128i has_error = _mm_cmpgt_epi8(_mm_setzero_si128(), mask);

```

[↑ Back to docs](toml_hpp_docs.md)

### `_mm_loadu_si128`

```
				{
					const __m128i current_bytes = _mm_loadu_si128(reinterpret_cast<const __m128i*>(str));
					mask						= _mm_or_si128(mask, current_bytes);
```

[↑ Back to docs](toml_hpp_docs.md)

### `_mm_movemask_epi8`

```
#else
				if (_mm_movemask_epi8(_mm_cmpeq_epi8(has_error, _mm_setzero_si128())) != 0xFFFF)
					return false;
```

[↑ Back to docs](toml_hpp_docs.md)

### `_mm_or_si128`

```
					const __m128i current_bytes = _mm_loadu_si128(reinterpret_cast<const __m128i*>(str));
					mask						= _mm_or_si128(mask, current_bytes);
				}
```

[↑ Back to docs](toml_hpp_docs.md)

### `_mm_setzero_si128`

```
			{
				__m128i mask = _mm_setzero_si128();
				for (const char* const e = str + simdable; str < e; str += chars_per_vector)
```

[↑ Back to docs](toml_hpp_docs.md)

### `_mm_testz_si128`

```
#if TOML_HAS_SSE4_1
				if (!_mm_testz_si128(has_error, has_error))
					return false;
```

[↑ Back to docs](toml_hpp_docs.md)

### `_toml`

```
		TOML_ALWAYS_INLINE
		parse_result operator""_toml(const char* str, size_t len)
		{
```

[↑ Back to docs](toml_hpp_docs.md)

### `_tpath`

```
		TOML_ALWAYS_INLINE
		path operator""_tpath(const char* str, size_t len)
		{
```

[↑ Back to docs](toml_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
