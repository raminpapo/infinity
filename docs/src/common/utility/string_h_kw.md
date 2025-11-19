# Keywords Index: string.h

**Source:** `src/common/utility/string.h`
**Total Keywords:** 318

---


## A

### `Assumes`

```
    /**
     * Will extend the string within its current buffer. Assumes memory is already initialized.
     * Can not extend beyond capacity.
```

[↑ Back to docs](string_h_docs.md)

### `add`

```
     * Make string exactly newSz in length removing characters at
     * the end as required or padding with pad character.
     *
```

[↑ Back to docs](string_h_docs.md)

### `allocated`

```
 * "small-string optimization" where a small chunk of memory is
 * allocated internally in the object; as long as only small strings
 * are used the i...
```

[↑ Back to docs](string_h_docs.md)

### `allocation`

```
 * allocated internally in the object; as long as only small strings
 * are used the internal chunk will be used and no extra allocation
 * will happe...
```

[↑ Back to docs](string_h_docs.md)

### `already`

```
    /**
     * Will extend the string within its current buffer. Assumes memory is already initialized.
     * Can not extend beyond capacity.
```

[↑ Back to docs](string_h_docs.md)

### `alter`

```
     * Erases the content of the string, leaving it zero-length.
     * Does not alter string capacity.
     */
```

[↑ Back to docs](string_h_docs.md)

### `and`

```
 * It is the responsibility of the programmer to ensure that the
 * memory referenced is valid and preferably unchanged for the
 * lifetime of the Str...
```

[↑ Back to docs](string_h_docs.md)

### `any`

```
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
 * It is the responsibility of the progr...
```

[↑ Back to docs](string_h_docs.md)

### `append`

```
    }
    SmallString &push_back(char c) noexcept { return append(&c, 1); }
    SmallString &append(char c) noexcept { return append(&c, 1); }
```

[↑ Back to docs](string_h_docs.md)

### `append_from_reserved`

```
     */
    void append_from_reserved(size_type sz) noexcept;

```

[↑ Back to docs](string_h_docs.md)

### `are`

```
    size_type rfind(const char *s, size_type e = npos) const noexcept;
    [[nodiscard]] int compare(StringRef s) const noexcept { return compare(s.da...
```

[↑ Back to docs](string_h_docs.md)

### `assign`

```
    }
    SmallString &operator=(const SmallString &rhs) noexcept { return assign(rhs.data(), rhs.size()); }
    SmallString &operator=(StringRef rhs)...
```

[↑ Back to docs](string_h_docs.md)

### `assign_slower`

```
    }
    void assign_slower(const void *s, size_type sz) noexcept __attribute((noinline));
    void init_slower(const void *s) noexcept __attribute((...
```

[↑ Back to docs](string_h_docs.md)

### `available`

```
    /**
     * Ensure string has at least newCapacity characters of available
     * storage. If newCapacity is beyond the initial small string
```

[↑ Back to docs](string_h_docs.md)


## B

### `back`

```
     * Note that the data may not be zero terminated, and a default
     * constructed StringRef will give a nullptr pointer back.  If you
     * need...
```

[↑ Back to docs](string_h_docs.md)

### `begin`

```
    [[nodiscard]] bool empty() const noexcept { return sz_ == 0; }
    [[nodiscard]] const char *begin() const noexcept { return data(); }
    [[nodis...
```

[↑ Back to docs](string_h_docs.md)

### `behaves`

```
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
 * It is the responsibility of the progr...
```

[↑ Back to docs](string_h_docs.md)

### `beyond`

```
     * @param start position at which the first character of the substring is to start
     * @param sz    length of substring. If start+sz is beyond ...
```

[↑ Back to docs](string_h_docs.md)

### `big`

```
 * performance.  The size of strings is currently limited to 4GB, but
 * no checking is done - if a string grows too big the size will just
 * wrap.
```

[↑ Back to docs](string_h_docs.md)

### `bool`

```
    [[nodiscard]] size_type length() const noexcept { return size(); }
    [[nodiscard]] bool empty() const noexcept { return sz_ == 0; }
    [[nodisc...
```

[↑ Back to docs](string_h_docs.md)

### `buf`

```
    size_type find(const char *s, size_type start = 0) const noexcept {
        const char *buf = begin() + start;
        const char *found = (const ...
```

[↑ Back to docs](string_h_docs.md)

### `buf_`

```
    static constexpr size_type npos = static_cast<size_type>(-1);
    constexpr SmallString() noexcept : buf_(stack_), sz_(0), buffer_size_(StackSize)...
```

[↑ Back to docs](string_h_docs.md)

### `buffer`

```
    static constexpr size_type npos = static_cast<size_type>(-1);
    constexpr SmallString() noexcept : buf_(stack_), sz_(0), buffer_size_(StackSize)...
```

[↑ Back to docs](string_h_docs.md)

### `buffer_size_`

```
    static constexpr size_type npos = static_cast<size_type>(-1);
    constexpr SmallString() noexcept : buf_(stack_), sz_(0), buffer_size_(StackSize)...
```

[↑ Back to docs](string_h_docs.md)

### `but`

```
 * should be at least 8 and preferably a multiple of 8 for good
 * performance.  The size of strings is currently limited to 4GB, but
 * no checking i...
```

[↑ Back to docs](string_h_docs.md)


## C

### `Can`

```
     * Will extend the string within its current buffer. Assumes memory is already initialized.
     * Can not extend beyond capacity.
     * Note thi...
```

[↑ Back to docs](string_h_docs.md)

### `Capacity`

```
     * Frees any heap-allocated storage for the string and erases its content,
     * leaving it zero-length. Capacity is reset to the original small
...
```

[↑ Back to docs](string_h_docs.md)

### `c_str`

```
    constexpr StringRef(const char *s, size_type sz) noexcept : s_(s), sz_(sz) {}
    StringRef(const std::string &s) noexcept : s_(s.c_str()), sz_(s....
```

[↑ Back to docs](string_h_docs.md)

### `cannot`

```
     * @param p1 the position where the replacement is put, must be inside old string
     * @param n1 how many old characters should be replaced, can...
```

[↑ Back to docs](string_h_docs.md)

### `capacity`

```
     * Erases the content of the string, leaving it zero-length.
     * Does not alter string capacity.
     */
```

[↑ Back to docs](string_h_docs.md)

### `char`

```
public:
    using const_iterator = const char *;
    using size_type = size_t;
```

[↑ Back to docs](string_h_docs.md)

### `character`

```
     *
     * @param s characters to search for. Must be zero terminated to make sense.
     * @param start index at which the search will be started
```

[↑ Back to docs](string_h_docs.md)

### `characters`

```
     *
     * @param s characters to search for. Must be zero terminated to make sense.
     * @param start index at which the search will be started
```

[↑ Back to docs](string_h_docs.md)

### `checking`

```
 * performance.  The size of strings is currently limited to 4GB, but
 * no checking is done - if a string grows too big the size will just
 * wrap.
```

[↑ Back to docs](string_h_docs.md)

### `chomp`

```
    /** if there is a newline at the end of the string, remove it and return true */
    bool chomp() noexcept {
        if (size() > 0 && *rbegin() =...
```

[↑ Back to docs](string_h_docs.md)

### `chunk`

```
/**
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
```

[↑ Back to docs](string_h_docs.md)

### `class`

```
/**
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
```

[↑ Back to docs](string_h_docs.md)

### `clear`

```
     */
    void clear() noexcept {
        sz_ = 0;
```

[↑ Back to docs](string_h_docs.md)

### `compare`

```
    size_type rfind(const char *s, size_type e = npos) const noexcept;
    [[nodiscard]] int compare(StringRef s) const noexcept { return compare(s.da...
```

[↑ Back to docs](string_h_docs.md)

### `comprised`

```
    /**
     * Return a new string comprised of the contents of a sub-range of this
     * string, starting at start and spanning sz characters.
```

[↑ Back to docs](string_h_docs.md)

### `const`

```
public:
    using const_iterator = const char *;
    using size_type = size_t;
```

[↑ Back to docs](string_h_docs.md)

### `const_iterator`

```
public:
    using const_iterator = const char *;
    using size_type = size_t;
```

[↑ Back to docs](string_h_docs.md)

### `const_reverse_iterator`

```
    using reverse_iterator = char *;
    using const_reverse_iterator = const char *;
    static constexpr size_type npos = static_cast<size_type>(-1)...
```

[↑ Back to docs](string_h_docs.md)

### `constexpr`

```
    using size_type = size_t;
    static constexpr size_type npos = static_cast<size_type>(-1);
    constexpr StringRef() noexcept : s_(""), sz_(0) {}
```

[↑ Back to docs](string_h_docs.md)

### `constructed`

```
     * Note that the data may not be zero terminated, and a default
     * constructed StringRef will give a nullptr pointer back.  If you
     * need...
```

[↑ Back to docs](string_h_docs.md)

### `contains`

```

inline bool contains(StringRef text, StringRef key) noexcept { return text.find(key) != StringRef::npos; }

```

[↑ Back to docs](string_h_docs.md)

### `content`

```
    /**
     * Return a new string comprised of the contents of a sub-range of this
     * string, starting at start and spanning sz characters.
```

[↑ Back to docs](string_h_docs.md)

### `contents`

```
    /**
     * Return a new string comprised of the contents of a sub-range of this
     * string, starting at start and spanning sz characters.
```

[↑ Back to docs](string_h_docs.md)

### `core`

```
 * class intended as a mostly-drop-in replacement for std::string
 * optimized for good multi-core performance using the well-known
 * "small-string o...
```

[↑ Back to docs](string_h_docs.md)

### `could`

```
     * @return index from the start of the string at which the character
     *     was found, or npos if the character could not be located
     */
```

[↑ Back to docs](string_h_docs.md)

### `count_allocated_memory`

```

    [[nodiscard]] size_t count_allocated_memory() const noexcept { return sizeof(SmallString) + (isAllocated() ? buffer_size_ : 0); }
    [[nodiscard...
```

[↑ Back to docs](string_h_docs.md)

### `count_used_memory`

```
    [[nodiscard]] size_t count_allocated_memory() const noexcept { return sizeof(SmallString) + (isAllocated() ? buffer_size_ : 0); }
    [[nodiscard]...
```

[↑ Back to docs](string_h_docs.md)

### `cstdint`

```

#include <cstdint>
#include <cstdlib>
```

[↑ Back to docs](string_h_docs.md)

### `cstdlib`

```
#include <cstdint>
#include <cstdlib>
#include <cstring>
```

[↑ Back to docs](string_h_docs.md)

### `cstring`

```
#include <cstdlib>
#include <cstring>
#include <string>
```

[↑ Back to docs](string_h_docs.md)

### `current`

```
 * should be at least 8 and preferably a multiple of 8 for good
 * performance.  The size of strings is currently limited to 4GB, but
 * no checking i...
```

[↑ Back to docs](string_h_docs.md)

### `currently`

```
 * should be at least 8 and preferably a multiple of 8 for good
 * performance.  The size of strings is currently limited to 4GB, but
 * no checking i...
```

[↑ Back to docs](string_h_docs.md)


## D

### `Does`

```
     * Erases the content of the string, leaving it zero-length.
     * Does not alter string capacity.
     */
```

[↑ Back to docs](string_h_docs.md)

### `data`

```
    /**
     * return a pointer to the data held, or nullptr.
     * Note that the data may not be zero terminated, and a default
```

[↑ Back to docs](string_h_docs.md)

### `default`

```
    StringRef(const std::string &s) noexcept : s_(s.c_str()), sz_(s.size()) {}
    StringRef(const StringRef &) noexcept = default;
    StringRef &ope...
```

[↑ Back to docs](string_h_docs.md)

### `diff`

```
    int compare(const char *s, size_type sz) const noexcept {
        int diff(memcmp(s_, s, std::min(sz, size())));
        return (diff != 0) ? diff...
```

[↑ Back to docs](string_h_docs.md)

### `digits`

```
static inline string stringify(uint64_t number) {
    char digits[64];
    int numdigits = 0;
```

[↑ Back to docs](string_h_docs.md)

### `done`

```
 * performance.  The size of strings is currently limited to 4GB, but
 * no checking is done - if a string grows too big the size will just
 * wrap.
```

[↑ Back to docs](string_h_docs.md)

### `drop`

```
/**
 * class intended as a mostly-drop-in replacement for std::string
 * optimized for good multi-core performance using the well-known
```

[↑ Back to docs](string_h_docs.md)


## E

### `Ensure`

```
    /**
     * Ensure string has at least newCapacity characters of available
     * storage. If newCapacity is beyond the initial small string
```

[↑ Back to docs](string_h_docs.md)

### `Erases`

```
    /**
     * Erases the content of the string, leaving it zero-length.
     * Does not alter string capacity.
```

[↑ Back to docs](string_h_docs.md)

### `else`

```
            rhs.stack_[0] = 0;
        } else {
            buf_ = stack_;
```

[↑ Back to docs](string_h_docs.md)

### `empty`

```
    [[nodiscard]] size_type length() const noexcept { return size(); }
    [[nodiscard]] bool empty() const noexcept { return sz_ == 0; }
    [[nodisc...
```

[↑ Back to docs](string_h_docs.md)

### `empty_string`

```
// returns a reference to a shared empty string
const string &empty_string() noexcept;

```

[↑ Back to docs](string_h_docs.md)

### `end`

```
    [[nodiscard]] const char *begin() const noexcept { return data(); }
    [[nodiscard]] const char *end() const noexcept { return begin() + size(); ...
```

[↑ Back to docs](string_h_docs.md)

### `ends_with`

```

inline bool ends_with(StringRef text, StringRef key) noexcept {
    if (text.size() >= key.size()) {
```

[↑ Back to docs](string_h_docs.md)

### `ensure`

```
 * It behaves like a string in many respects.
 * It is the responsibility of the programmer to ensure that the
 * memory referenced is valid and prefe...
```

[↑ Back to docs](string_h_docs.md)

### `equal`

```
    std::strong_ordering operator<=>(StringRef s) const noexcept { return strong_compare(s.data(), s.size()); }
    bool operator==(const char *s) con...
```

[↑ Back to docs](string_h_docs.md)

### `erases`

```
    /**
     * Frees any heap-allocated storage for the string and erases its content,
     * leaving it zero-length. Capacity is reset to the origina...
```

[↑ Back to docs](string_h_docs.md)

### `exactly`

```
    /**
     * Make string exactly newSz in length removing characters at
     * the end as required or padding with pad character.
```

[↑ Back to docs](string_h_docs.md)

### `extend`

```
    /**
     * Will extend the string within its current buffer. Assumes memory is already initialized.
     * Can not extend beyond capacity.
```

[↑ Back to docs](string_h_docs.md)

### `external`

```
/**
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
```

[↑ Back to docs](string_h_docs.md)

### `extra`

```
 * allocated internally in the object; as long as only small strings
 * are used the internal chunk will be used and no extra allocation
 * will happe...
```

[↑ Back to docs](string_h_docs.md)


## F

### `Find`

```
    /**
     * Find the first occurrence of a string, searching from @c start
     *
```

[↑ Back to docs](string_h_docs.md)

### `Frees`

```
    /**
     * Frees any heap-allocated storage for the string and erases its content,
     * leaving it zero-length. Capacity is reset to the origina...
```

[↑ Back to docs](string_h_docs.md)

### `false`

```
        if (prefix.size() > size()) {
            return false;
        }
```

[↑ Back to docs](string_h_docs.md)

### `find`

```
     */
    size_type find(const char *s, size_type start = 0) const noexcept {
        const char *buf = begin() + start;
```

[↑ Back to docs](string_h_docs.md)

### `find_first_not_of`

```

    [[nodiscard]] size_type find_first_not_of(char c, size_type start = 0) const noexcept {
        size_t p(start);
```

[↑ Back to docs](string_h_docs.md)

### `find_first_of`

```
    [[nodiscard]] size_type find_last_of(char c, size_type e = npos) const noexcept { return rfind(c, e); }
    [[nodiscard]] size_type find_first_of(...
```

[↑ Back to docs](string_h_docs.md)

### `find_last_of`

```
    }
    [[nodiscard]] size_type find_last_of(char c, size_type e = npos) const noexcept { return rfind(c, e); }
    [[nodiscard]] size_type find_fir...
```

[↑ Back to docs](string_h_docs.md)

### `first`

```
    /**
     * Find the first occurrence of a string, searching from @c start
     *
```

[↑ Back to docs](string_h_docs.md)

### `for`

```
 * It is the responsibility of the programmer to ensure that the
 * memory referenced is valid and preferably unchanged for the
 * lifetime of the Str...
```

[↑ Back to docs](string_h_docs.md)

### `format`

```
/**
 * Utility function to format an unsigned integer into a new
 * string instance.
```

[↑ Back to docs](string_h_docs.md)

### `found`

```
     * @return index from the start of the string at which the character
     *     was found, or npos if the character could not be located
     */
```

[↑ Back to docs](string_h_docs.md)

### `free`

```
        if (__builtin_expect(isAllocated(), false)) {
            free(buffer());
        }
```

[↑ Back to docs](string_h_docs.md)

### `friend`

```
    bool operator==(StringRef s) const noexcept { return strong_compare(s.data(), s.size()) == std::strong_ordering::equal; }
    friend std::ostream ...
```

[↑ Back to docs](string_h_docs.md)

### `from`

```
     * need to make sure data() gives a valid zero-terminated string
     * you should make a string from the StringRef.
     **/
```

[↑ Back to docs](string_h_docs.md)

### `function`

```
/**
 * Utility function to format an unsigned integer into a new
 * string instance.
```

[↑ Back to docs](string_h_docs.md)


## G

### `generally`

```
 * memory referenced is valid and preferably unchanged for the
 * lifetime of the StringRef; said lifetime should generally be short.
 **/
```

[↑ Back to docs](string_h_docs.md)

### `get`

```
     * @param n1 how many old characters should be replaced, cannot go outside old string
     * @param s  where to get new replacement content
     *...
```

[↑ Back to docs](string_h_docs.md)

### `give`

```
     * Note that the data may not be zero terminated, and a default
     * constructed StringRef will give a nullptr pointer back.  If you
     * need...
```

[↑ Back to docs](string_h_docs.md)

### `gives`

```
     * constructed StringRef will give a nullptr pointer back.  If you
     * need to make sure data() gives a valid zero-terminated string
     * you...
```

[↑ Back to docs](string_h_docs.md)

### `good`

```
 * class intended as a mostly-drop-in replacement for std::string
 * optimized for good multi-core performance using the well-known
 * "small-string o...
```

[↑ Back to docs](string_h_docs.md)

### `greater`

```
        int res = compare(s, sz);
        return (res < 0) ? std::strong_ordering::less : (res > 0) ? std::strong_ordering::greater : std::strong_orde...
```

[↑ Back to docs](string_h_docs.md)

### `grows`

```
 * performance.  The size of strings is currently limited to 4GB, but
 * no checking is done - if a string grows too big the size will just
 * wrap.
```

[↑ Back to docs](string_h_docs.md)


## H

### `happen`

```
 * are used the internal chunk will be used and no extra allocation
 * will happen.  The template parameter StackSize must be positive,
 * should be a...
```

[↑ Back to docs](string_h_docs.md)

### `has`

```
    /**
     * Ensure string has at least newCapacity characters of available
     * storage. If newCapacity is beyond the initial small string
```

[↑ Back to docs](string_h_docs.md)

### `heap`

```
    /**
     * Frees any heap-allocated storage for the string and erases its content,
     * leaving it zero-length. Capacity is reset to the origina...
```

[↑ Back to docs](string_h_docs.md)

### `held`

```
    /**
     * return a pointer to the data held, or nullptr.
     * Note that the data may not be zero terminated, and a default
```

[↑ Back to docs](string_h_docs.md)

### `holds`

```
/**
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
```

[↑ Back to docs](string_h_docs.md)

### `how`

```
     * @param p1 the position where the replacement is put, must be inside old string
     * @param n1 how many old characters should be replaced, can...
```

[↑ Back to docs](string_h_docs.md)


## I

### `Iterator`

```

    template <typename Iterator>
    SmallString(Iterator s, Iterator e) noexcept;
```

[↑ Back to docs](string_h_docs.md)

### `iff`

```
    /**
     * Returns true iff input string is a prefix of this string.
     */
```

[↑ Back to docs](string_h_docs.md)

### `implemented`

```

    /* not implemented?
    SmallString& replace ( size_t p1, size_t n1, size_t n2, char c );
```

[↑ Back to docs](string_h_docs.md)

### `include`

```

#include <cstdint>
#include <cstdlib>
```

[↑ Back to docs](string_h_docs.md)

### `index`

```
     * @param s characters to search for. Must be zero terminated to make sense.
     * @param start index at which the search will be started
     * ...
```

[↑ Back to docs](string_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](string_h_docs.md)

### `init`

```

namespace infinity {

```

[↑ Back to docs](string_h_docs.md)

### `init_slower`

```
    void assign_slower(const void *s, size_type sz) noexcept __attribute((noinline));
    void init_slower(const void *s) noexcept __attribute((noinli...
```

[↑ Back to docs](string_h_docs.md)

### `initial`

```
     * @param newSz new size of string. Must be less than string capacity
     * @param c default character to use when initializing uninitialized mem...
```

[↑ Back to docs](string_h_docs.md)

### `initialized`

```
     * @param newSz new size of string. Must be less than string capacity
     * @param c default character to use when initializing uninitialized mem...
```

[↑ Back to docs](string_h_docs.md)

### `initializing`

```
     * @param newSz new size of string. Must be less than string capacity
     * @param c default character to use when initializing uninitialized mem...
```

[↑ Back to docs](string_h_docs.md)

### `inline`

```
    }
    void assign_slower(const void *s, size_type sz) noexcept __attribute((noinline));
    void init_slower(const void *s) noexcept __attribute((...
```

[↑ Back to docs](string_h_docs.md)

### `input`

```
    /**
     * Returns true iff input string is a prefix of this string.
     */
```

[↑ Back to docs](string_h_docs.md)

### `insert`

```

    SmallString &insert(iterator p, const_iterator f, const_iterator l) noexcept { return insert(p - c_str(), f, l - f); }
    SmallString &insert(si...
```

[↑ Back to docs](string_h_docs.md)

### `inside`

```
     *
     * @param p1 the position where the replacement is put, must be inside old string
     * @param n1 how many old characters should be replac...
```

[↑ Back to docs](string_h_docs.md)

### `instance`

```
 * Utility function to format an unsigned integer into a new
 * string instance.
 **/
```

[↑ Back to docs](string_h_docs.md)

### `instead`

```
     * storage. If newCapacity is beyond the initial small string
     * stack size, heap storage will be used instead.
     *
```

[↑ Back to docs](string_h_docs.md)

### `int`

```

#include <cstdint>
#include <cstdlib>
```

[↑ Back to docs](string_h_docs.md)

### `integer`

```
/**
 * Utility function to format an unsigned integer into a new
 * string instance.
```

[↑ Back to docs](string_h_docs.md)

### `intended`

```
/**
 * class intended as a mostly-drop-in replacement for std::string
 * optimized for good multi-core performance using the well-known
```

[↑ Back to docs](string_h_docs.md)

### `internal`

```
 * "small-string optimization" where a small chunk of memory is
 * allocated internally in the object; as long as only small strings
 * are used the i...
```

[↑ Back to docs](string_h_docs.md)

### `internally`

```
 * "small-string optimization" where a small chunk of memory is
 * allocated internally in the object; as long as only small strings
 * are used the i...
```

[↑ Back to docs](string_h_docs.md)

### `into`

```
/**
 * Utility function to format an unsigned integer into a new
 * string instance.
```

[↑ Back to docs](string_h_docs.md)

### `isize_type`

```
    }
    using isize_type = uint32_t;
    [[nodiscard]] bool needAlloc(isize_type add) const noexcept { return (add + sz_ + 1) > buffer_size_; }
```

[↑ Back to docs](string_h_docs.md)

### `istream`

```
    template <uint32_t SS>
    friend std::istream &operator>>(std::istream &is, SmallString<SS> &v);
};
```

[↑ Back to docs](string_h_docs.md)

### `iterator`

```
public:
    using const_iterator = const char *;
    using size_type = size_t;
```

[↑ Back to docs](string_h_docs.md)

### `its`

```
    /**
     * Frees any heap-allocated storage for the string and erases its content,
     * leaving it zero-length. Capacity is reset to the origina...
```

[↑ Back to docs](string_h_docs.md)


## J

### `just`

```
 * performance.  The size of strings is currently limited to 4GB, but
 * no checking is done - if a string grows too big the size will just
 * wrap.
```

[↑ Back to docs](string_h_docs.md)


## K

### `key`

```

inline bool contains(StringRef text, StringRef key) noexcept { return text.find(key) != StringRef::npos; }

```

[↑ Back to docs](string_h_docs.md)

### `known`

```
 * class intended as a mostly-drop-in replacement for std::string
 * optimized for good multi-core performance using the well-known
 * "small-string o...
```

[↑ Back to docs](string_h_docs.md)


## L

### `last`

```
    /**
     * Find the last occurrence of a substring, starting at e and
     * searching in reverse order.
```

[↑ Back to docs](string_h_docs.md)

### `least`

```
 * will happen.  The template parameter StackSize must be positive,
 * should be at least 8 and preferably a multiple of 8 for good
 * performance.  T...
```

[↑ Back to docs](string_h_docs.md)

### `leaving`

```
    /**
     * Erases the content of the string, leaving it zero-length.
     * Does not alter string capacity.
```

[↑ Back to docs](string_h_docs.md)

### `length`

```
    [[nodiscard]] size_type size() const noexcept { return sz_; }
    [[nodiscard]] size_type length() const noexcept { return size(); }
    [[nodisca...
```

[↑ Back to docs](string_h_docs.md)

### `less`

```
        int res = compare(s, sz);
        return (res < 0) ? std::strong_ordering::less : (res > 0) ? std::strong_ordering::greater : std::strong_orde...
```

[↑ Back to docs](string_h_docs.md)

### `lifetime`

```
 * memory referenced is valid and preferably unchanged for the
 * lifetime of the StringRef; said lifetime should generally be short.
 **/
```

[↑ Back to docs](string_h_docs.md)

### `like`

```
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
 * It is the responsibility of the progr...
```

[↑ Back to docs](string_h_docs.md)

### `limited`

```
 * should be at least 8 and preferably a multiple of 8 for good
 * performance.  The size of strings is currently limited to 4GB, but
 * no checking i...
```

[↑ Back to docs](string_h_docs.md)

### `located`

```
     * @return index from the start of the string at which the character
     *     was found, or npos if the character could not be located
     */
```

[↑ Back to docs](string_h_docs.md)

### `long`

```
 * "small-string optimization" where a small chunk of memory is
 * allocated internally in the object; as long as only small strings
 * are used the i...
```

[↑ Back to docs](string_h_docs.md)


## M

### `Make`

```
    /**
     * Make string exactly newSz in length removing characters at
     * the end as required or padding with pad character.
```

[↑ Back to docs](string_h_docs.md)

### `Must`

```
     *
     * @param s characters to search for. Must be zero terminated to make sense.
     * @param start index at which the search will be started
```

[↑ Back to docs](string_h_docs.md)

### `make`

```
     * constructed StringRef will give a nullptr pointer back.  If you
     * need to make sure data() gives a valid zero-terminated string
     * you...
```

[↑ Back to docs](string_h_docs.md)

### `many`

```
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
 * It is the responsibility of the progr...
```

[↑ Back to docs](string_h_docs.md)

### `may`

```
     * return a pointer to the data held, or nullptr.
     * Note that the data may not be zero terminated, and a default
     * constructed StringRef...
```

[↑ Back to docs](string_h_docs.md)

### `memchr`

```
        const char *buf = begin() + start;
        const char *found = (const char *)memchr(buf, c, sz_ - start);
        return (found != nullptr) ? ...
```

[↑ Back to docs](string_h_docs.md)

### `memcmp`

```
        }
        return (memcmp(data(), prefix.data(), prefix.size()) == 0);
    }
```

[↑ Back to docs](string_h_docs.md)

### `memcpy`

```
            buf_ = stack_;
            memcpy(stack_, rhs.stack_, sizeof(stack_));
            rhs.sz_ = 0;
```

[↑ Back to docs](string_h_docs.md)

### `memory`

```
/**
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
```

[↑ Back to docs](string_h_docs.md)

### `memset`

```
        reserve(sz);
        memset(buffer(), c, sz);
        sz_ = sz;
```

[↑ Back to docs](string_h_docs.md)

### `min`

```
     * return a pointer to the data held, or nullptr.
     * Note that the data may not be zero terminated, and a default
     * constructed StringRef...
```

[↑ Back to docs](string_h_docs.md)

### `minimum`

```
     *
     * @param newCapacity new minimum capacity of string
     */
```

[↑ Back to docs](string_h_docs.md)

### `mostly`

```
/**
 * class intended as a mostly-drop-in replacement for std::string
 * optimized for good multi-core performance using the well-known
```

[↑ Back to docs](string_h_docs.md)

### `move`

```
    SmallString(const std::string &s) noexcept : buf_(stack_), sz_(s.size()) { init(s.data()); }
    SmallString(SmallString &&rhs) noexcept : sz_(rhs...
```

[↑ Back to docs](string_h_docs.md)

### `multi`

```
 * class intended as a mostly-drop-in replacement for std::string
 * optimized for good multi-core performance using the well-known
 * "small-string o...
```

[↑ Back to docs](string_h_docs.md)

### `multiple`

```
 * will happen.  The template parameter StackSize must be positive,
 * should be at least 8 and preferably a multiple of 8 for good
 * performance.  T...
```

[↑ Back to docs](string_h_docs.md)

### `must`

```
 * are used the internal chunk will be used and no extra allocation
 * will happen.  The template parameter StackSize must be positive,
 * should be a...
```

[↑ Back to docs](string_h_docs.md)


## N

### `Note`

```
     * return a pointer to the data held, or nullptr.
     * Note that the data may not be zero terminated, and a default
     * constructed StringRef...
```

[↑ Back to docs](string_h_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](string_h_docs.md)

### `need`

```
     * constructed StringRef will give a nullptr pointer back.  If you
     * need to make sure data() gives a valid zero-terminated string
     * you...
```

[↑ Back to docs](string_h_docs.md)

### `new`

```

    /** if there is a newline at the end of the string, remove it and return true */
    bool chomp() noexcept {
```

[↑ Back to docs](string_h_docs.md)

### `newline`

```

    /** if there is a newline at the end of the string, remove it and return true */
    bool chomp() noexcept {
```

[↑ Back to docs](string_h_docs.md)

### `nodiscard`

```
     **/
    [[nodiscard]] const char *data() const noexcept { return s_; }
    [[nodiscard]] size_type size() const noexcept { return sz_; }
```

[↑ Back to docs](string_h_docs.md)

### `noexcept`

```
    static constexpr size_type npos = static_cast<size_type>(-1);
    constexpr StringRef() noexcept : s_(""), sz_(0) {}
    StringRef(const char *s) ...
```

[↑ Back to docs](string_h_docs.md)

### `noinline`

```
    }
    void assign_slower(const void *s, size_type sz) noexcept __attribute((noinline));
    void init_slower(const void *s) noexcept __attribute((...
```

[↑ Back to docs](string_h_docs.md)

### `non`

```
     * Can not extend beyond capacity.
     * Note this is non-STL.
     *
```

[↑ Back to docs](string_h_docs.md)

### `not`

```
     * return a pointer to the data held, or nullptr.
     * Note that the data may not be zero terminated, and a default
     * constructed StringRef...
```

[↑ Back to docs](string_h_docs.md)

### `npos`

```
    using size_type = size_t;
    static constexpr size_type npos = static_cast<size_type>(-1);
    constexpr StringRef() noexcept : s_(""), sz_(0) {}
```

[↑ Back to docs](string_h_docs.md)

### `nullptr`

```
    /**
     * return a pointer to the data held, or nullptr.
     * Note that the data may not be zero terminated, and a default
```

[↑ Back to docs](string_h_docs.md)

### `number`

```
 **/
static inline string stringify(uint64_t number) {
    char digits[64];
```

[↑ Back to docs](string_h_docs.md)

### `numdigits`

```
    char digits[64];
    int numdigits = 0;
    do {
```

[↑ Back to docs](string_h_docs.md)


## O

### `object`

```
 * "small-string optimization" where a small chunk of memory is
 * allocated internally in the object; as long as only small strings
 * are used the i...
```

[↑ Back to docs](string_h_docs.md)

### `occurrence`

```
    /**
     * Find the first occurrence of a string, searching from @c start
     *
```

[↑ Back to docs](string_h_docs.md)

### `old`

```
/**
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
```

[↑ Back to docs](string_h_docs.md)

### `once`

```
#pragma once

```

[↑ Back to docs](string_h_docs.md)

### `only`

```
 * "small-string optimization" where a small chunk of memory is
 * allocated internally in the object; as long as only small strings
 * are used the i...
```

[↑ Back to docs](string_h_docs.md)

### `operator`

```
    StringRef(const StringRef &) noexcept = default;
    StringRef &operator=(const StringRef &) noexcept = default;
    StringRef(StringRef &&) noexc...
```

[↑ Back to docs](string_h_docs.md)

### `optimization`

```
 * optimized for good multi-core performance using the well-known
 * "small-string optimization" where a small chunk of memory is
 * allocated interna...
```

[↑ Back to docs](string_h_docs.md)

### `optimized`

```
 * class intended as a mostly-drop-in replacement for std::string
 * optimized for good multi-core performance using the well-known
 * "small-string o...
```

[↑ Back to docs](string_h_docs.md)

### `order`

```
     * Find the last occurrence of a substring, starting at e and
     * searching in reverse order.
     *
```

[↑ Back to docs](string_h_docs.md)

### `original`

```
     * Frees any heap-allocated storage for the string and erases its content,
     * leaving it zero-length. Capacity is reset to the original small
...
```

[↑ Back to docs](string_h_docs.md)

### `ostream`

```
    bool operator==(StringRef s) const noexcept { return strong_compare(s.data(), s.size()) == std::strong_ordering::equal; }
    friend std::ostream ...
```

[↑ Back to docs](string_h_docs.md)

### `outside`

```
     * @param p1 the position where the replacement is put, must be inside old string
     * @param n1 how many old characters should be replaced, can...
```

[↑ Back to docs](string_h_docs.md)


## P

### `pad`

```
     * Make string exactly newSz in length removing characters at
     * the end as required or padding with pad character.
     *
```

[↑ Back to docs](string_h_docs.md)

### `padding`

```
     * Make string exactly newSz in length removing characters at
     * the end as required or padding with pad character.
     *
```

[↑ Back to docs](string_h_docs.md)

### `param`

```
     *
     * @param s characters to search for. Must be zero terminated to make sense.
     * @param start index at which the search will be started
```

[↑ Back to docs](string_h_docs.md)

### `parameter`

```
 * are used the internal chunk will be used and no extra allocation
 * will happen.  The template parameter StackSize must be positive,
 * should be a...
```

[↑ Back to docs](string_h_docs.md)

### `part`

```
     * @param sz    length of substring. If start+sz is beyond the
     *     end of the string, only the remaining part will be returned.
     * @ret...
```

[↑ Back to docs](string_h_docs.md)

### `performance`

```
 * class intended as a mostly-drop-in replacement for std::string
 * optimized for good multi-core performance using the well-known
 * "small-string o...
```

[↑ Back to docs](string_h_docs.md)

### `pointer`

```
    /**
     * return a pointer to the data held, or nullptr.
     * Note that the data may not be zero terminated, and a default
```

[↑ Back to docs](string_h_docs.md)

### `pop_back`

```
     */
    void pop_back() noexcept { _resize(size() - 1); }

```

[↑ Back to docs](string_h_docs.md)

### `pos`

```
    using size_type = size_t;
    static constexpr size_type npos = static_cast<size_type>(-1);
    constexpr StringRef() noexcept : s_(""), sz_(0) {}
```

[↑ Back to docs](string_h_docs.md)

### `position`

```
     *
     * @param start position at which the first character of the substring is to start
     * @param sz    length of substring. If start+sz is ...
```

[↑ Back to docs](string_h_docs.md)

### `positive`

```
 * are used the internal chunk will be used and no extra allocation
 * will happen.  The template parameter StackSize must be positive,
 * should be a...
```

[↑ Back to docs](string_h_docs.md)

### `pragma`

```
#pragma once

```

[↑ Back to docs](string_h_docs.md)

### `preferably`

```
 * It is the responsibility of the programmer to ensure that the
 * memory referenced is valid and preferably unchanged for the
 * lifetime of the Str...
```

[↑ Back to docs](string_h_docs.md)

### `prefix`

```
    /**
     * Returns true iff input string is a prefix of this string.
     */
```

[↑ Back to docs](string_h_docs.md)

### `private`

```

private:
    std::strong_ordering strong_compare(const char *s, size_type sz) const noexcept {
```

[↑ Back to docs](string_h_docs.md)

### `programmer`

```
 * It behaves like a string in many respects.
 * It is the responsibility of the programmer to ensure that the
 * memory referenced is valid and prefe...
```

[↑ Back to docs](string_h_docs.md)

### `public`

```
class StringRef {
public:
    using const_iterator = const char *;
```

[↑ Back to docs](string_h_docs.md)

### `push_back`

```
    }
    SmallString &push_back(char c) noexcept { return append(&c, 1); }
    SmallString &append(char c) noexcept { return append(&c, 1); }
```

[↑ Back to docs](string_h_docs.md)

### `put`

```
    /**
     * Returns true iff input string is a prefix of this string.
     */
```

[↑ Back to docs](string_h_docs.md)


## R

### `Remove`

```
    /**
     * Remove the last character of the string
     */
```

[↑ Back to docs](string_h_docs.md)

### `Return`

```
    /**
     * Returns true iff input string is a prefix of this string.
     */
```

[↑ Back to docs](string_h_docs.md)

### `Returns`

```
    /**
     * Returns true iff input string is a prefix of this string.
     */
```

[↑ Back to docs](string_h_docs.md)

### `range`

```
    /**
     * Return a new string comprised of the contents of a sub-range of this
     * string, starting at start and spanning sz characters.
```

[↑ Back to docs](string_h_docs.md)

### `rbegin`

```
    [[nodiscard]] const char *end() const noexcept { return begin() + size(); }
    [[nodiscard]] const char *rbegin() const noexcept { return end() -...
```

[↑ Back to docs](string_h_docs.md)

### `reference`

```
/**
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
```

[↑ Back to docs](string_h_docs.md)

### `referenced`

```
 * It is the responsibility of the programmer to ensure that the
 * memory referenced is valid and preferably unchanged for the
 * lifetime of the Str...
```

[↑ Back to docs](string_h_docs.md)

### `remaining`

```
     * @param sz    length of substring. If start+sz is beyond the
     *     end of the string, only the remaining part will be returned.
     * @ret...
```

[↑ Back to docs](string_h_docs.md)

### `remove`

```

    /** if there is a newline at the end of the string, remove it and return true */
    bool chomp() noexcept {
```

[↑ Back to docs](string_h_docs.md)

### `removing`

```
    /**
     * Make string exactly newSz in length removing characters at
     * the end as required or padding with pad character.
```

[↑ Back to docs](string_h_docs.md)

### `rend`

```
    [[nodiscard]] const char *rbegin() const noexcept { return end() - 1; }
    [[nodiscard]] const char *rend() const noexcept { return begin() - 1; ...
```

[↑ Back to docs](string_h_docs.md)

### `replace`

```
/**
 * class intended as a mostly-drop-in replacement for std::string
 * optimized for good multi-core performance using the well-known
```

[↑ Back to docs](string_h_docs.md)

### `replaced`

```
     * @param p1 the position where the replacement is put, must be inside old string
     * @param n1 how many old characters should be replaced, can...
```

[↑ Back to docs](string_h_docs.md)

### `replacement`

```
/**
 * class intended as a mostly-drop-in replacement for std::string
 * optimized for good multi-core performance using the well-known
```

[↑ Back to docs](string_h_docs.md)

### `required`

```
     * Make string exactly newSz in length removing characters at
     * the end as required or padding with pad character.
     *
```

[↑ Back to docs](string_h_docs.md)

### `res`

```
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
 * It is the responsibility of the progr...
```

[↑ Back to docs](string_h_docs.md)

### `reserve`

```
    SmallString(size_type sz, char c) noexcept : buf_(stack_), sz_(0), buffer_size_(StackSize) {
        reserve(sz);
        memset(buffer(), c, sz);
```

[↑ Back to docs](string_h_docs.md)

### `reset`

```
    SmallString &operator=(SmallString &&rhs) noexcept {
        reset();
        sz_ = rhs.sz_;
```

[↑ Back to docs](string_h_docs.md)

### `resize`

```
        if (size() > 0 && *rbegin() == '\n') {
            _resize(size() - 1);
            return true;
```

[↑ Back to docs](string_h_docs.md)

### `respects`

```
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
 * It is the responsibility of the progr...
```

[↑ Back to docs](string_h_docs.md)

### `responsibility`

```
 * It behaves like a string in many respects.
 * It is the responsibility of the programmer to ensure that the
 * memory referenced is valid and prefe...
```

[↑ Back to docs](string_h_docs.md)

### `return`

```
    /**
     * return a pointer to the data held, or nullptr.
     * Note that the data may not be zero terminated, and a default
```

[↑ Back to docs](string_h_docs.md)

### `returned`

```
     * @param sz    length of substring. If start+sz is beyond the
     *     end of the string, only the remaining part will be returned.
     * @ret...
```

[↑ Back to docs](string_h_docs.md)

### `returns`

```

// returns a reference to a shared empty string
const string &empty_string() noexcept;
```

[↑ Back to docs](string_h_docs.md)

### `retval`

```
    } while (number > 0);
    string retval;
    while (numdigits > 0) {
```

[↑ Back to docs](string_h_docs.md)

### `reverse`

```
     * Find the last occurrence of a substring, starting at e and
     * searching in reverse order.
     *
```

[↑ Back to docs](string_h_docs.md)

### `reverse_iterator`

```
    using const_iterator = const char *;
    using reverse_iterator = char *;
    using const_reverse_iterator = const char *;
```

[↑ Back to docs](string_h_docs.md)

### `rfind`

```
     */
    [[nodiscard]] size_type rfind(char c, size_type e = npos) const noexcept {
        if (!empty()) {
```

[↑ Back to docs](string_h_docs.md)

### `rhs`

```
    SmallString(const std::string &s) noexcept : buf_(stack_), sz_(s.size()) { init(s.data()); }
    SmallString(SmallString &&rhs) noexcept : sz_(rhs...
```

[↑ Back to docs](string_h_docs.md)


## S

### `STL`

```
     * Can not extend beyond capacity.
     * Note this is non-STL.
     *
```

[↑ Back to docs](string_h_docs.md)

### `SmallString`

```
template <uint32_t StackSize>
class SmallString {
public:
```

[↑ Back to docs](string_h_docs.md)

### `StackSize`

```
 * are used the internal chunk will be used and no extra allocation
 * will happen.  The template parameter StackSize must be positive,
 * should be a...
```

[↑ Back to docs](string_h_docs.md)

### `StringRef`

```
 * memory referenced is valid and preferably unchanged for the
 * lifetime of the StringRef; said lifetime should generally be short.
 **/
```

[↑ Back to docs](string_h_docs.md)

### `said`

```
 * memory referenced is valid and preferably unchanged for the
 * lifetime of the StringRef; said lifetime should generally be short.
 **/
```

[↑ Back to docs](string_h_docs.md)

### `search`

```
    /**
     * Find the first occurrence of a string, searching from @c start
     *
```

[↑ Back to docs](string_h_docs.md)

### `searching`

```
    /**
     * Find the first occurrence of a string, searching from @c start
     *
```

[↑ Back to docs](string_h_docs.md)

### `sense`

```
     *
     * @param s characters to search for. Must be zero terminated to make sense.
     * @param start index at which the search will be started
```

[↑ Back to docs](string_h_docs.md)

### `shared`

```

// returns a reference to a shared empty string
const string &empty_string() noexcept;
```

[↑ Back to docs](string_h_docs.md)

### `short`

```
 * memory referenced is valid and preferably unchanged for the
 * lifetime of the StringRef; said lifetime should generally be short.
 **/
```

[↑ Back to docs](string_h_docs.md)

### `should`

```
 * memory referenced is valid and preferably unchanged for the
 * lifetime of the StringRef; said lifetime should generally be short.
 **/
```

[↑ Back to docs](string_h_docs.md)

### `size`

```
    using const_iterator = const char *;
    using size_type = size_t;
    static constexpr size_type npos = static_cast<size_type>(-1);
```

[↑ Back to docs](string_h_docs.md)

### `size_t`

```
    using const_iterator = const char *;
    using size_type = size_t;
    static constexpr size_type npos = static_cast<size_type>(-1);
```

[↑ Back to docs](string_h_docs.md)

### `size_type`

```
    using const_iterator = const char *;
    using size_type = size_t;
    static constexpr size_type npos = static_cast<size_type>(-1);
```

[↑ Back to docs](string_h_docs.md)

### `sizeof`

```

    [[nodiscard]] size_t count_allocated_memory() const noexcept { return sizeof(SmallString) + (isAllocated() ? buffer_size_ : 0); }
    [[nodiscard...
```

[↑ Back to docs](string_h_docs.md)

### `small`

```
 * optimized for good multi-core performance using the well-known
 * "small-string optimization" where a small chunk of memory is
 * allocated interna...
```

[↑ Back to docs](string_h_docs.md)

### `spanning`

```
     * Return a new string comprised of the contents of a sub-range of this
     * string, starting at start and spanning sz characters.
     *
```

[↑ Back to docs](string_h_docs.md)

### `stack`

```
    static constexpr size_type npos = static_cast<size_type>(-1);
    constexpr SmallString() noexcept : buf_(stack_), sz_(0), buffer_size_(StackSize)...
```

[↑ Back to docs](string_h_docs.md)

### `stack_`

```
    static constexpr size_type npos = static_cast<size_type>(-1);
    constexpr SmallString() noexcept : buf_(stack_), sz_(0), buffer_size_(StackSize)...
```

[↑ Back to docs](string_h_docs.md)

### `start`

```
    [[nodiscard]] const char *rend() const noexcept { return begin() - 1; }
    [[nodiscard]] StringRef substr(size_type start, size_type sz = npos) c...
```

[↑ Back to docs](string_h_docs.md)

### `started`

```
     * @param s characters to search for. Must be zero terminated to make sense.
     * @param start index at which the search will be started
     * ...
```

[↑ Back to docs](string_h_docs.md)

### `starting`

```
    /**
     * Find the last occurrence of a substring, starting at e and
     * searching in reverse order.
```

[↑ Back to docs](string_h_docs.md)

### `starts`

```
     */
    [[nodiscard]] bool starts_with(StringRef prefix) const noexcept {
        if (prefix.size() > size()) {
```

[↑ Back to docs](string_h_docs.md)

### `starts_with`

```
     */
    [[nodiscard]] bool starts_with(StringRef prefix) const noexcept {
        if (prefix.size() > size()) {
```

[↑ Back to docs](string_h_docs.md)

### `static`

```
    using size_type = size_t;
    static constexpr size_type npos = static_cast<size_type>(-1);
    constexpr StringRef() noexcept : s_(""), sz_(0) {}
```

[↑ Back to docs](string_h_docs.md)

### `static_cast`

```
    using size_type = size_t;
    static constexpr size_type npos = static_cast<size_type>(-1);
    constexpr StringRef() noexcept : s_(""), sz_(0) {}
```

[↑ Back to docs](string_h_docs.md)

### `std`

```

#include <cstdint>
#include <cstdlib>
```

[↑ Back to docs](string_h_docs.md)

### `storage`

```
    /**
     * Frees any heap-allocated storage for the string and erases its content,
     * leaving it zero-length. Capacity is reset to the origina...
```

[↑ Back to docs](string_h_docs.md)

### `string`

```
#include <cstdlib>
#include <cstring>
#include <string>
```

[↑ Back to docs](string_h_docs.md)

### `stringify`

```
 **/
static inline string stringify(uint64_t number) {
    char digits[64];
```

[↑ Back to docs](string_h_docs.md)

### `strings`

```
 * "small-string optimization" where a small chunk of memory is
 * allocated internally in the object; as long as only small strings
 * are used the i...
```

[↑ Back to docs](string_h_docs.md)

### `strlen`

```
    constexpr StringRef() noexcept : s_(""), sz_(0) {}
    StringRef(const char *s) noexcept : s_(s), sz_(strlen(s)) {}
    constexpr StringRef(const ...
```

[↑ Back to docs](string_h_docs.md)

### `strong_compare`

```
    operator std::string() const { return {s_, sz_}; }
    std::strong_ordering operator<=>(const char *s) const noexcept { return strong_compare(s, s...
```

[↑ Back to docs](string_h_docs.md)

### `strong_ordering`

```
    operator std::string() const { return {s_, sz_}; }
    std::strong_ordering operator<=>(const char *s) const noexcept { return strong_compare(s, s...
```

[↑ Back to docs](string_h_docs.md)

### `strstr`

```
        const char *buf = begin() + start;
        const char *found = (const char *)strstr(buf, s);
        return (found != nullptr) ? (found - begi...
```

[↑ Back to docs](string_h_docs.md)

### `sub`

```
    [[nodiscard]] const char *rend() const noexcept { return begin() - 1; }
    [[nodiscard]] StringRef substr(size_type start, size_type sz = npos) c...
```

[↑ Back to docs](string_h_docs.md)

### `substr`

```
    [[nodiscard]] const char *rend() const noexcept { return begin() - 1; }
    [[nodiscard]] StringRef substr(size_type start, size_type sz = npos) c...
```

[↑ Back to docs](string_h_docs.md)

### `substring`

```
    /**
     * Find the last occurrence of a substring, starting at e and
     * searching in reverse order.
```

[↑ Back to docs](string_h_docs.md)

### `sure`

```
 * It behaves like a string in many respects.
 * It is the responsibility of the programmer to ensure that the
 * memory referenced is valid and prefe...
```

[↑ Back to docs](string_h_docs.md)

### `swap`

```
    SmallString &operator=(const std::string &rhs) noexcept { return operator=(StringRef(rhs)); }
    void swap(SmallString &rhs) noexcept { std::swap...
```

[↑ Back to docs](string_h_docs.md)

### `sz_`

```
    static constexpr size_type npos = static_cast<size_type>(-1);
    constexpr StringRef() noexcept : s_(""), sz_(0) {}
    StringRef(const char *s) ...
```

[↑ Back to docs](string_h_docs.md)


## T

### `T`

```
/**
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
```

[↑ Back to docs](string_h_docs.md)

### `The`

```
 * are used the internal chunk will be used and no extra allocation
 * will happen.  The template parameter StackSize must be positive,
 * should be a...
```

[↑ Back to docs](string_h_docs.md)

### `This`

```
/**
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
```

[↑ Back to docs](string_h_docs.md)

### `template`

```
 * are used the internal chunk will be used and no extra allocation
 * will happen.  The template parameter StackSize must be positive,
 * should be a...
```

[↑ Back to docs](string_h_docs.md)

### `terminated`

```
     * return a pointer to the data held, or nullptr.
     * Note that the data may not be zero terminated, and a default
     * constructed StringRef...
```

[↑ Back to docs](string_h_docs.md)

### `text`

```

inline bool contains(StringRef text, StringRef key) noexcept { return text.find(key) != StringRef::npos; }

```

[↑ Back to docs](string_h_docs.md)

### `than`

```
     *
     * @param newSz new size of string. Must be less than string capacity
     * @param c default character to use when initializing uninitiali...
```

[↑ Back to docs](string_h_docs.md)

### `that`

```
 * It behaves like a string in many respects.
 * It is the responsibility of the programmer to ensure that the
 * memory referenced is valid and prefe...
```

[↑ Back to docs](string_h_docs.md)

### `the`

```
 * It behaves like a string in many respects.
 * It is the responsibility of the programmer to ensure that the
 * memory referenced is valid and prefe...
```

[↑ Back to docs](string_h_docs.md)

### `there`

```

    /** if there is a newline at the end of the string, remove it and return true */
    bool chomp() noexcept {
```

[↑ Back to docs](string_h_docs.md)

### `this`

```
    /**
     * Returns true iff input string is a prefix of this string.
     */
```

[↑ Back to docs](string_h_docs.md)

### `to`

```
/**
 * This class holds a reference to an external chunk of memory.
 * It behaves like a string in many respects.
```

[↑ Back to docs](string_h_docs.md)

### `too`

```
 * performance.  The size of strings is currently limited to 4GB, but
 * no checking is done - if a string grows too big the size will just
 * wrap.
```

[↑ Back to docs](string_h_docs.md)

### `true`

```
    /**
     * Returns true iff input string is a prefix of this string.
     */
```

[↑ Back to docs](string_h_docs.md)

### `typename`

```

    template <typename Iterator>
    SmallString(Iterator s, Iterator e) noexcept;
```

[↑ Back to docs](string_h_docs.md)


## U

### `Utility`

```
/**
 * Utility function to format an unsigned integer into a new
 * string instance.
```

[↑ Back to docs](string_h_docs.md)

### `uint32_t`

```
 **/
template <uint32_t StackSize>
class SmallString {
```

[↑ Back to docs](string_h_docs.md)

### `uint64_t`

```
 **/
static inline string stringify(uint64_t number) {
    char digits[64];
```

[↑ Back to docs](string_h_docs.md)

### `unchanged`

```
 * It is the responsibility of the programmer to ensure that the
 * memory referenced is valid and preferably unchanged for the
 * lifetime of the Str...
```

[↑ Back to docs](string_h_docs.md)

### `uninitialized`

```
     * @param newSz new size of string. Must be less than string capacity
     * @param c default character to use when initializing uninitialized mem...
```

[↑ Back to docs](string_h_docs.md)

### `unsigned`

```
/**
 * Utility function to format an unsigned integer into a new
 * string instance.
```

[↑ Back to docs](string_h_docs.md)

### `use`

```
 * allocated internally in the object; as long as only small strings
 * are used the internal chunk will be used and no extra allocation
 * will happe...
```

[↑ Back to docs](string_h_docs.md)

### `used`

```
 * allocated internally in the object; as long as only small strings
 * are used the internal chunk will be used and no extra allocation
 * will happe...
```

[↑ Back to docs](string_h_docs.md)

### `using`

```
public:
    using const_iterator = const char *;
    using size_type = size_t;
```

[↑ Back to docs](string_h_docs.md)


## V

### `valid`

```
 * It is the responsibility of the programmer to ensure that the
 * memory referenced is valid and preferably unchanged for the
 * lifetime of the Str...
```

[↑ Back to docs](string_h_docs.md)

### `void`

```
    SmallString(const char *s) noexcept : buf_(stack_), sz_(s ? strlen(s) : 0) { init(s); }
    SmallString(const void *s, size_type sz) noexcept : bu...
```

[↑ Back to docs](string_h_docs.md)


## W

### `Will`

```
    /**
     * Will extend the string within its current buffer. Assumes memory is already initialized.
     * Can not extend beyond capacity.
```

[↑ Back to docs](string_h_docs.md)

### `was`

```
     * @return index from the start of the string at which the character
     *     was found, or npos if the character could not be located
     */
```

[↑ Back to docs](string_h_docs.md)

### `well`

```
 * class intended as a mostly-drop-in replacement for std::string
 * optimized for good multi-core performance using the well-known
 * "small-string o...
```

[↑ Back to docs](string_h_docs.md)

### `when`

```
     * @param newSz new size of string. Must be less than string capacity
     * @param c default character to use when initializing uninitialized mem...
```

[↑ Back to docs](string_h_docs.md)

### `where`

```
 * optimized for good multi-core performance using the well-known
 * "small-string optimization" where a small chunk of memory is
 * allocated interna...
```

[↑ Back to docs](string_h_docs.md)

### `which`

```
     * @param s characters to search for. Must be zero terminated to make sense.
     * @param start index at which the search will be started
     * ...
```

[↑ Back to docs](string_h_docs.md)

### `while`

```
        const char *b = buffer();
        while (sz-- > 0) {
            if (c == b[sz]) {
```

[↑ Back to docs](string_h_docs.md)

### `will`

```
     * Note that the data may not be zero terminated, and a default
     * constructed StringRef will give a nullptr pointer back.  If you
     * need...
```

[↑ Back to docs](string_h_docs.md)

### `with`

```
     */
    [[nodiscard]] bool starts_with(StringRef prefix) const noexcept {
        if (prefix.size() > size()) {
```

[↑ Back to docs](string_h_docs.md)

### `within`

```
    /**
     * Will extend the string within its current buffer. Assumes memory is already initialized.
     * Can not extend beyond capacity.
```

[↑ Back to docs](string_h_docs.md)

### `wrap`

```
 * no checking is done - if a string grows too big the size will just
 * wrap.
 **/
```

[↑ Back to docs](string_h_docs.md)


## Y

### `you`

```
     * Note that the data may not be zero terminated, and a default
     * constructed StringRef will give a nullptr pointer back.  If you
     * need...
```

[↑ Back to docs](string_h_docs.md)


## Z

### `zero`

```
     * return a pointer to the data held, or nullptr.
     * Note that the data may not be zero terminated, and a default
     * constructed StringRef...
```

[↑ Back to docs](string_h_docs.md)


## _

### `_resize`

```
        if (size() > 0 && *rbegin() == '\n') {
            _resize(size() - 1);
            return true;
```

[↑ Back to docs](string_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
