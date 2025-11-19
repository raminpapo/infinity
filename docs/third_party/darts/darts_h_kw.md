# Keywords Index: darts.h

**Source:** `third_party/darts/darts.h`
**Total Keywords:** 500

---


## A

### `Acyclic`

```
    // build() uses another construction algorithm if `values' is not NULL. In
    // this case, Darts-clone uses a Directed Acyclic Word Graph (DAWG)...
```

[↑ Back to docs](darts_h_docs.md)

### `Also`

```
// most significant bit (MSB) of each value is used to represent whether the
// corresponding unit is a leaf or not. Also, the keys are represented by...
```

[↑ Back to docs](darts_h_docs.md)

### `And`

```

    // open() reads an array of units from the specified file. And if it goes
    // well, the old array will be freed and replaced with the new arra...
```

[↑ Back to docs](darts_h_docs.md)

### `AutoArray`

```
template <typename T>
class AutoArray {
public:
```

[↑ Back to docs](darts_h_docs.md)

### `AutoPool`

```
template <typename T>
class AutoPool {
public:
```

[↑ Back to docs](darts_h_docs.md)

### `AutoStack`

```
template <typename T>
class AutoStack {
public:
```

[↑ Back to docs](darts_h_docs.md)

### `above`

```
    // Note that the length of `result' indicates the length from the `node_pos'.
    // In the above example, the lengths are { 1, 2, 2 }, not { 4, 5...
```

[↑ Back to docs](darts_h_docs.md)

### `accept`

```
    // -1 or a nonnegative value, -1 indicates that the final state was not an
    // accept state. When a nonnegative value is returned, it is the va...
```

[↑ Back to docs](darts_h_docs.md)

### `accessed`

```
// <DoubleArrayImpl> is the interface of Darts-clone. Note that other
// classes should not be accessed from outside.
//
```

[↑ Back to docs](darts_h_docs.md)

### `actually`

```
// The main structure of Darts-clone is an array of <DoubleArrayUnit>s, and the
// unit type is actually a wrapper of <id_type>.
typedef unsigned int ...
```

[↑ Back to docs](darts_h_docs.md)

### `addition`

```
    // <result_pair_type> enables applications to get the lengths of the matched
    // keys in addition to the values.
    struct result_pair_type {
```

[↑ Back to docs](darts_h_docs.md)

### `after`

```
    // value associated with the given key if it exists. Note that traverse()
    // updates `node_pos' and `key_pos' after each transition.
    inlin...
```

[↑ Back to docs](darts_h_docs.md)

### `again`

```
    // there are more than `max_num_results' matches. If you want to get all the
    // results, allocate more spaces and call commonPrefixSearch() ag...
```

[↑ Back to docs](darts_h_docs.md)

### `algorithm`

```
    // derived class of <std::exception>.
    // build() uses another construction algorithm if `values' is not NULL. In
    // this case, Darts-clone...
```

[↑ Back to docs](darts_h_docs.md)

### `all`

```
// The main structure of Darts-clone is an array of <DoubleArrayUnit>s, and the
// unit type is actually a wrapper of <id_type>.
typedef unsigned int ...
```

[↑ Back to docs](darts_h_docs.md)

### `allocate`

```
    DoubleArrayImpl() : size_(0), array_(NULL), buf_(NULL) {}
    // The destructor frees memory allocated for units and then initializes
    // membe...
```

[↑ Back to docs](darts_h_docs.md)

### `allocated`

```
    DoubleArrayImpl() : size_(0), array_(NULL), buf_(NULL) {}
    // The destructor frees memory allocated for units and then initializes
    // membe...
```

[↑ Back to docs](darts_h_docs.md)

### `allocation`

```

// Darts-clone throws an <Exception> for memory allocation failure, invalid
// arguments or a too large offset. The last case means that there are to...
```

[↑ Back to docs](darts_h_docs.md)

### `also`

```
// <progress_func_type> is the type of callback functions for reporting the
// progress of building a dictionary. See also build() of <DoubleArray>.
/...
```

[↑ Back to docs](darts_h_docs.md)

### `always`

```
    // label() returns the label associted with the unit. Note that a leaf unit
    // always returns an invalid label. For this feature, leaf unit's ...
```

[↑ Back to docs](darts_h_docs.md)

### `and`

```
// DARTS_THROW() throws a <Darts::Exception> whose message starts with the
// file name and the line number. For example, DARTS_THROW("error message")...
```

[↑ Back to docs](darts_h_docs.md)

### `another`

```
    // derived class of <std::exception>.
    // build() uses another construction algorithm if `values' is not NULL. In
    // this case, Darts-clone...
```

[↑ Back to docs](darts_h_docs.md)

### `append`

```

    void push_back(const T &value) { append(value); }
    void pop_back() { (*this)[--size_].~T(); }
```

[↑ Back to docs](darts_h_docs.md)

### `append_node`

```

    id_type append_node();
    id_type append_unit();
```

[↑ Back to docs](darts_h_docs.md)

### `append_unit`

```
    id_type append_node();
    id_type append_unit();

```

[↑ Back to docs](darts_h_docs.md)

### `applications`

```

    // <result_pair_type> enables applications to get the lengths of the matched
    // keys in addition to the values.
```

[↑ Back to docs](darts_h_docs.md)

### `are`

```

// This header assumes that <int> and <unsigned int> are 32-bit integer types.
//
```

[↑ Back to docs](darts_h_docs.md)

### `are_equal`

```

    bool are_equal(id_type node_id, id_type unit_id) const;

```

[↑ Back to docs](darts_h_docs.md)

### `argument`

```
// progress of building a dictionary. See also build() of <DoubleArray>.
// The 1st argument receives the progress value and the 2nd argument receives...
```

[↑ Back to docs](darts_h_docs.md)

### `arguments`

```
// Darts-clone throws an <Exception> for memory allocation failure, invalid
// arguments or a too large offset. The last case means that there are too...
```

[↑ Back to docs](darts_h_docs.md)

### `arrange_from_dawg`

```
    void build_from_dawg(const DawgBuilder &dawg, id_type dawg_id, id_type dic_id);
    id_type arrange_from_dawg(const DawgBuilder &dawg, id_type daw...
```

[↑ Back to docs](darts_h_docs.md)

### `arrange_from_keyset`

```
    template <typename T>
    id_type arrange_from_keyset(const Keyset<T> &keyset, std::size_t begin, std::size_t end, std::size_t depth, id_type dic_...
```

[↑ Back to docs](darts_h_docs.md)

### `arranged`

```
    // the ith key has (i - 1) as its value.
    // Note that the key-value pairs must be arranged in key order and the values
    // must not be nega...
```

[↑ Back to docs](darts_h_docs.md)

### `array`

```

// The main structure of Darts-clone is an array of <DoubleArrayUnit>s, and the
// unit type is actually a wrapper of <id_type>.
```

[↑ Back to docs](darts_h_docs.md)

### `array_`

```
    // The constructor initializes member variables with 0 and NULLs.
    DoubleArrayImpl() : size_(0), array_(NULL), buf_(NULL) {}
    // The destruc...
```

[↑ Back to docs](darts_h_docs.md)

### `assignment`

```

    // Disallows copy and assignment.
    DoubleArrayImpl(const DoubleArrayImpl &);
```

[↑ Back to docs](darts_h_docs.md)

### `associated`

```
//
// Darts-clone keeps values associated with keys. The type of the values is
// <value_type>. Note that the values must be positive integers because...
```

[↑ Back to docs](darts_h_docs.md)

### `associted`

```

    // label() returns the label associted with the unit. Note that a leaf unit
    // always returns an invalid label. For this feature, leaf unit's...
```

[↑ Back to docs](darts_h_docs.md)

### `assumes`

```

// This header assumes that <int> and <unsigned int> are 32-bit integer types.
//
```

[↑ Back to docs](darts_h_docs.md)

### `auto`

```

    // In Darts-clone, a dictionary is a deterministic finite-state automaton
    // (DFA) and traverse() tests transitions on the DFA. The initial s...
```

[↑ Back to docs](darts_h_docs.md)

### `automaton`

```

    // In Darts-clone, a dictionary is a deterministic finite-state automaton
    // (DFA) and traverse() tests transitions on the DFA. The initial s...
```

[↑ Back to docs](darts_h_docs.md)

### `available`

```
// line 123 of "darts.h" throws a <Darts::Exception> which has a pointer to
// "darts.h:123: exception: error message". The message is available by us...
```

[↑ Back to docs](darts_h_docs.md)


## B

### `BLOCK_SIZE`

```
private:
    static constexpr auto BLOCK_SIZE = 256;
    static constexpr auto NUM_EXTRA_BLOCKS = 16;
```

[↑ Back to docs](darts_h_docs.md)

### `BitVector`

```

class BitVector {
public:
```

[↑ Back to docs](darts_h_docs.md)

### `bad_alloc`

```
        }
    } catch (const std::bad_alloc &) {
        std::fclose(file);
```

[↑ Back to docs](darts_h_docs.md)

### `because`

```
// Darts-clone keeps values associated with keys. The type of the values is
// <value_type>. Note that the values must be positive integers because th...
```

[↑ Back to docs](darts_h_docs.md)

### `before`

```
    // well, the old array will be freed and replaced with the new array read
    // from the file. `offset' specifies the number of bytes to be skipp...
```

[↑ Back to docs](darts_h_docs.md)

### `begin`

```
    template <typename T>
    void build_from_keyset(const Keyset<T> &keyset, std::size_t begin, std::size_t end, std::size_t depth, id_type dic_id);
...
```

[↑ Back to docs](darts_h_docs.md)

### `bit`

```

// This header assumes that <int> and <unsigned int> are 32-bit integer types.
//
```

[↑ Back to docs](darts_h_docs.md)

### `block_id`

```
    void fix_all_blocks();
    void fix_block(id_type block_id);
};
```

[↑ Back to docs](darts_h_docs.md)

### `bool`

```
    // unit (true) or not (false).
    bool has_leaf() const { return ((unit_ >> 8) & 1) == 1; }
    // value() returns the value stored in the unit, ...
```

[↑ Back to docs](darts_h_docs.md)

### `both`

```
    void set_result(value_type *result, value_type value, std::size_t) const { *result = value; }
    // The 2nd set_result() uses both `value' and `l...
```

[↑ Back to docs](darts_h_docs.md)

### `break`

```
        if (child_id == 0) {
            break;
        }
```

[↑ Back to docs](darts_h_docs.md)

### `buf`

```
    // The constructor initializes member variables with 0 and NULLs.
    DoubleArrayImpl() : size_(0), array_(NULL), buf_(NULL) {}
    // The destruc...
```

[↑ Back to docs](darts_h_docs.md)

### `buf_`

```
    // The constructor initializes member variables with 0 and NULLs.
    DoubleArrayImpl() : size_(0), array_(NULL), buf_(NULL) {}
    // The destruc...
```

[↑ Back to docs](darts_h_docs.md)

### `buf_ptr`

```
    void build(const Keyset<T> &keyset);
    void copy(std::size_t *size_ptr, DoubleArrayUnit **buf_ptr) const;

```

[↑ Back to docs](darts_h_docs.md)

### `build`

```
// <progress_func_type> is the type of callback functions for reporting the
// progress of building a dictionary. See also build() of <DoubleArray>.
/...
```

[↑ Back to docs](darts_h_docs.md)

### `build_dawg`

```
    template <typename T>
    void build_dawg(const Keyset<T> &keyset, DawgBuilder *dawg_builder);
    void build_from_dawg(const DawgBuilder &dawg);
```

[↑ Back to docs](darts_h_docs.md)

### `build_from_dawg`

```
    void build_dawg(const Keyset<T> &keyset, DawgBuilder *dawg_builder);
    void build_from_dawg(const DawgBuilder &dawg);
    void build_from_dawg(c...
```

[↑ Back to docs](darts_h_docs.md)

### `build_from_keyset`

```
    template <typename T>
    void build_from_keyset(const Keyset<T> &keyset);
    template <typename T>
```

[↑ Back to docs](darts_h_docs.md)

### `builder`

```
//
// Directed Acyclic Word Graph (DAWG) builder.
//
```

[↑ Back to docs](darts_h_docs.md)

### `building`

```
// <progress_func_type> is the type of callback functions for reporting the
// progress of building a dictionary. See also build() of <DoubleArray>.
/...
```

[↑ Back to docs](darts_h_docs.md)

### `but`

```
//
// <DoubleArrayImpl> has 4 template arguments but only the 3rd one is used as
// the type of values. Note that the given <T> is used only from outs...
```

[↑ Back to docs](darts_h_docs.md)

### `bytes`

```

    // unit_size() returns the size of each unit. The size must be 4 bytes.
    std::size_t unit_size() const { return sizeof(unit_type); }
```

[↑ Back to docs](darts_h_docs.md)


## C

### `Copyable`

```

    // Copyable.
};
```

[↑ Back to docs](darts_h_docs.md)

### `call`

```

// <progress_func_type> is the type of callback functions for reporting the
// progress of building a dictionary. See also build() of <DoubleArray>.
```

[↑ Back to docs](darts_h_docs.md)

### `callback`

```

// <progress_func_type> is the type of callback functions for reporting the
// progress of building a dictionary. See also build() of <DoubleArray>.
```

[↑ Back to docs](darts_h_docs.md)

### `called`

```
    // `progress_func' is a pointer to a callback function. If it is not NULL,
    // it will be called in build() so that the caller can check the pr...
```

[↑ Back to docs](darts_h_docs.md)

### `caller`

```
    // `progress_func' is a pointer to a callback function. If it is not NULL,
    // it will be called in build() so that the caller can check the pr...
```

[↑ Back to docs](darts_h_docs.md)

### `calls`

```

    // set_array() calls clear() in order to free memory allocated to the old
    // array and then sets a new array. This function is useful to set ...
```

[↑ Back to docs](darts_h_docs.md)

### `can`

```
// <value_type>. Note that the values must be positive integers because the
// most significant bit (MSB) of each value is used to represent whether t...
```

[↑ Back to docs](darts_h_docs.md)

### `capacity`

```
public:
    AutoPool() : buf_(), size_(0), capacity_(0) {}
    ~AutoPool() { clear(); }
```

[↑ Back to docs](darts_h_docs.md)

### `capacity_`

```
public:
    AutoPool() : buf_(), size_(0), capacity_(0) {}
    ~AutoPool() { clear(); }
```

[↑ Back to docs](darts_h_docs.md)

### `case`

```
// Darts-clone throws an <Exception> for memory allocation failure, invalid
// arguments or a too large offset. The last case means that there are too...
```

[↑ Back to docs](darts_h_docs.md)

### `cases`

```
// <DoubleArray> is the typical instance of <DoubleArrayImpl>. It uses <int>
// as the type of values and it is suitable for most cases.
typedef Doubl...
```

[↑ Back to docs](darts_h_docs.md)

### `casted`

```
// the internal value type is not changed from <Darts::Details::value_type>.
// In build(), given values are casted from <T> to <Darts::Details::value...
```

[↑ Back to docs](darts_h_docs.md)

### `catch`

```
        }
    } catch (const std::bad_alloc &) {
        std::fclose(file);
```

[↑ Back to docs](darts_h_docs.md)

### `changed`

```
// the type of values. Note that the given <T> is used only from outside, and
// the internal value type is not changed from <Darts::Details::value_ty...
```

[↑ Back to docs](darts_h_docs.md)

### `char`

```
// corresponding unit is a leaf or not. Also, the keys are represented by
// sequences of <char_type>s. <uchar_type> is the unsigned type of <char_typ...
```

[↑ Back to docs](darts_h_docs.md)

### `char_id`

```
    const char_type *keys(std::size_t id) const { return keys_[id]; }
    uchar_type keys(std::size_t key_id, std::size_t char_id) const {
        if ...
```

[↑ Back to docs](darts_h_docs.md)

### `char_type`

```
// corresponding unit is a leaf or not. Also, the keys are represented by
// sequences of <char_type>s. <uchar_type> is the unsigned type of <char_typ...
```

[↑ Back to docs](darts_h_docs.md)

### `character`

```
        if (key_pos < length && key_label == '\0') {
            DARTS_THROW("failed to insert key: invalid null character");
        }
```

[↑ Back to docs](darts_h_docs.md)

### `check`

```
    // `progress_func' is a pointer to a callback function. If it is not NULL,
    // it will be called in build() so that the caller can check the pr...
```

[↑ Back to docs](darts_h_docs.md)

### `child`

```
public:
    DawgNode() : child_(0), sibling_(0), label_('\0'), is_state_(false), has_sibling_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `child_`

```
public:
    DawgNode() : child_(0), sibling_(0), label_('\0'), is_state_(false), has_sibling_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `child_id`

```
    for (; key_pos <= length; ++key_pos) {
        id_type child_id = nodes_[id].child();
        if (child_id == 0) {
```

[↑ Back to docs](darts_h_docs.md)

### `child_label`

```
    do {
        uchar_type child_label = dawg.label(dawg_child_id);
        id_type dic_child_id = offset ^ child_label;
```

[↑ Back to docs](darts_h_docs.md)

### `chooses`

```
    // (DFA) and traverse() tests transitions on the DFA. The initial state is
    // `node_pos' and traverse() chooses transitions labeled key[key_po...
```

[↑ Back to docs](darts_h_docs.md)

### `class`

```

// The following namespace hides the internal types and classes.
namespace Details {
```

[↑ Back to docs](darts_h_docs.md)

### `classes`

```

// The following namespace hides the internal types and classes.
namespace Details {
```

[↑ Back to docs](darts_h_docs.md)

### `clear`

```
    // member variables with 0 and NULLs.
    virtual ~DoubleArrayImpl() { clear(); }

```

[↑ Back to docs](darts_h_docs.md)

### `clone`

```
//
// Darts-clone keeps values associated with keys. The type of the values is
// <value_type>. Note that the values must be positive integers because...
```

[↑ Back to docs](darts_h_docs.md)

### `codes`

```
    // The 1st set_result() takes a length as the 3rd argument but it is not
    // used. If a compiler does a good job, codes for getting the length ...
```

[↑ Back to docs](darts_h_docs.md)

### `combination`

```
    // `node_pos' specifies the start position of matching. This argument enables
    // the combination of exactMatchSearch() and traverse(). For exa...
```

[↑ Back to docs](darts_h_docs.md)

### `compact`

```
    // this case, Darts-clone uses a Directed Acyclic Word Graph (DAWG) instead
    // of a trie because a DAWG is likely to be more compact than a tr...
```

[↑ Back to docs](darts_h_docs.md)

### `compatibility`

```
    // can return the 2 kinds of results in the same way.
    // Why the set_result()s are non-static? It is for compatibility.
    //
```

[↑ Back to docs](darts_h_docs.md)

### `compiler`

```
    // The 1st set_result() takes a length as the 3rd argument but it is not
    // used. If a compiler does a good job, codes for getting the length ...
```

[↑ Back to docs](darts_h_docs.md)

### `const`

```
    // unit (true) or not (false).
    bool has_leaf() const { return ((unit_ >> 8) & 1) == 1; }
    // value() returns the value stored in the unit, ...
```

[↑ Back to docs](darts_h_docs.md)

### `constant`

```
// keys in the given set of keys. Note that the `msg' of <Exception> must be a
// constant or static string because an <Exception> keeps only a pointe...
```

[↑ Back to docs](darts_h_docs.md)

### `constexpr`

```
private:
    static constexpr auto BLOCK_SIZE = 256;
    static constexpr auto NUM_EXTRA_BLOCKS = 16;
```

[↑ Back to docs](darts_h_docs.md)

### `construction`

```
    // it will be called in build() so that the caller can check the progress of
    // dictionary construction. For details, please see the definitio...
```

[↑ Back to docs](darts_h_docs.md)

### `constructor`

```

    // The constructor initializes member variables with 0 and NULLs.
    DoubleArrayImpl() : size_(0), array_(NULL), buf_(NULL) {}
```

[↑ Back to docs](darts_h_docs.md)

### `constructs`

```

    // build() constructs a dictionary from given key-value pairs. If `lengths'
    // is NULL, `keys' is handled as an array of zero-terminated stri...
```

[↑ Back to docs](darts_h_docs.md)

### `converter`

```
//
// DAWG -> double-array converter.
//
```

[↑ Back to docs](darts_h_docs.md)

### `copy`

```

    // Disallows copy and assignment.
    DoubleArrayImpl(const DoubleArrayImpl &);
```

[↑ Back to docs](darts_h_docs.md)

### `corresponding`

```
// most significant bit (MSB) of each value is used to represent whether the
// corresponding unit is a leaf or not. Also, the keys are represented by...
```

[↑ Back to docs](darts_h_docs.md)

### `count`

```
    // nonzero_size() exists for compatibility. It always returns the number of
    // units because it takes long time to count the number of non-zer...
```

[↑ Back to docs](darts_h_docs.md)

### `cstdio`

```

#include <cstdio>
#include <exception>
```

[↑ Back to docs](darts_h_docs.md)


## D

### `DARTS_H_`

```
#ifndef DARTS_H_
#define DARTS_H_
```

[↑ Back to docs](darts_h_docs.md)

### `DARTS_INT_TO_STR`

```
// what() as well as that of <std::exception>.
#define DARTS_INT_TO_STR(value) #value
#define DARTS_LINE_TO_STR(line) DARTS_INT_TO_STR(line)
```

[↑ Back to docs](darts_h_docs.md)

### `DARTS_LINE_STR`

```
#define DARTS_LINE_TO_STR(line) DARTS_INT_TO_STR(line)
#define DARTS_LINE_STR DARTS_LINE_TO_STR(__LINE__)
#define DARTS_THROW(msg) throw Darts::Detail...
```

[↑ Back to docs](darts_h_docs.md)

### `DARTS_LINE_TO_STR`

```
#define DARTS_INT_TO_STR(value) #value
#define DARTS_LINE_TO_STR(line) DARTS_INT_TO_STR(line)
#define DARTS_LINE_STR DARTS_LINE_TO_STR(__LINE__)
```

[↑ Back to docs](darts_h_docs.md)

### `DARTS_THROW`

```

// DARTS_THROW() throws a <Darts::Exception> whose message starts with the
// file name and the line number. For example, DARTS_THROW("error message"...
```

[↑ Back to docs](darts_h_docs.md)

### `DARTS_VERSION`

```

#define DARTS_VERSION "0.32"

```

[↑ Back to docs](darts_h_docs.md)

### `DAWG`

```
    // build() uses another construction algorithm if `values' is not NULL. In
    // this case, Darts-clone uses a Directed Acyclic Word Graph (DAWG)...
```

[↑ Back to docs](darts_h_docs.md)

### `DFA`

```
    // In Darts-clone, a dictionary is a deterministic finite-state automaton
    // (DFA) and traverse() tests transitions on the DFA. The initial st...
```

[↑ Back to docs](darts_h_docs.md)

### `Darts`

```

// DARTS_THROW() throws a <Darts::Exception> whose message starts with the
// file name and the line number. For example, DARTS_THROW("error message"...
```

[↑ Back to docs](darts_h_docs.md)

### `DawgBuilder`

```

class DawgBuilder {
public:
```

[↑ Back to docs](darts_h_docs.md)

### `DawgNode`

```

class DawgNode {
public:
```

[↑ Back to docs](darts_h_docs.md)

### `DawgUnit`

```

class DawgUnit {
public:
```

[↑ Back to docs](darts_h_docs.md)

### `Details`

```
#define DARTS_LINE_STR DARTS_LINE_TO_STR(__LINE__)
#define DARTS_THROW(msg) throw Darts::Details::Exception(__FILE__ ":" DARTS_LINE_STR ": exception: ...
```

[↑ Back to docs](darts_h_docs.md)

### `Directed`

```
    // build() uses another construction algorithm if `values' is not NULL. In
    // this case, Darts-clone uses a Directed Acyclic Word Graph (DAWG)...
```

[↑ Back to docs](darts_h_docs.md)

### `Disallows`

```

    // Disallows operator=.
    Exception &operator=(const Exception &);
```

[↑ Back to docs](darts_h_docs.md)

### `DoubleArray`

```

// The main structure of Darts-clone is an array of <DoubleArrayUnit>s, and the
// unit type is actually a wrapper of <id_type>.
```

[↑ Back to docs](darts_h_docs.md)

### `DoubleArrayBuilder`

```

class DoubleArrayBuilderUnit {
public:
```

[↑ Back to docs](darts_h_docs.md)

### `DoubleArrayBuilderExtraUnit`

```

class DoubleArrayBuilderExtraUnit {
public:
```

[↑ Back to docs](darts_h_docs.md)

### `DoubleArrayBuilderUnit`

```

class DoubleArrayBuilderUnit {
public:
```

[↑ Back to docs](darts_h_docs.md)

### `DoubleArrayImpl`

```

// <DoubleArrayImpl> is the interface of Darts-clone. Note that other
// classes should not be accessed from outside.
```

[↑ Back to docs](darts_h_docs.md)

### `DoubleArrayUnit`

```

// The main structure of Darts-clone is an array of <DoubleArrayUnit>s, and the
// unit type is actually a wrapper of <id_type>.
```

[↑ Back to docs](darts_h_docs.md)

### `darts`

```
// file name and the line number. For example, DARTS_THROW("error message") at
// line 123 of "darts.h" throws a <Darts::Exception> which has a pointe...
```

[↑ Back to docs](darts_h_docs.md)

### `dawg`

```
    template <typename T>
    void build_dawg(const Keyset<T> &keyset, DawgBuilder *dawg_builder);
    void build_from_dawg(const DawgBuilder &dawg);
```

[↑ Back to docs](darts_h_docs.md)

### `dawg_builder`

```
    template <typename T>
    void build_dawg(const Keyset<T> &keyset, DawgBuilder *dawg_builder);
    void build_from_dawg(const DawgBuilder &dawg);
```

[↑ Back to docs](darts_h_docs.md)

### `dawg_child_id`

```
inline void DoubleArrayBuilder::build_from_dawg(const DawgBuilder &dawg, id_type dawg_id, id_type dic_id) {
    id_type dawg_child_id = dawg.child(daw...
```

[↑ Back to docs](darts_h_docs.md)

### `dawg_id`

```
    void build_from_dawg(const DawgBuilder &dawg);
    void build_from_dawg(const DawgBuilder &dawg, id_type dawg_id, id_type dic_id);
    id_type arr...
```

[↑ Back to docs](darts_h_docs.md)

### `define`

```
#ifndef DARTS_H_
#define DARTS_H_

```

[↑ Back to docs](darts_h_docs.md)

### `definition`

```
    // it will be called in build() so that the caller can check the progress of
    // dictionary construction. For details, please see the definitio...
```

[↑ Back to docs](darts_h_docs.md)

### `delete`

```
        if (buf_ != NULL) {
            delete[] buf_;
            buf_ = NULL;
```

[↑ Back to docs](darts_h_docs.md)

### `depth`

```
    template <typename T>
    void build_from_keyset(const Keyset<T> &keyset, std::size_t begin, std::size_t end, std::size_t depth, id_type dic_id);
...
```

[↑ Back to docs](darts_h_docs.md)

### `derived`

```

    // has_leaf() returns whether a leaf unit is immediately derived from the
    // unit (true) or not (false).
```

[↑ Back to docs](darts_h_docs.md)

### `dest`

```
    DoubleArrayImpl() : size_(0), array_(NULL), buf_(NULL) {}
    // The destructor frees memory allocated for units and then initializes
    // membe...
```

[↑ Back to docs](darts_h_docs.md)

### `dest_num_blocks`

```
    id_type dest_num_units = src_num_units + BLOCK_SIZE;
    id_type dest_num_blocks = src_num_blocks + 1;

```

[↑ Back to docs](darts_h_docs.md)

### `dest_num_units`

```

    id_type dest_num_units = src_num_units + BLOCK_SIZE;
    id_type dest_num_blocks = src_num_blocks + 1;
```

[↑ Back to docs](darts_h_docs.md)

### `destructor`

```
    DoubleArrayImpl() : size_(0), array_(NULL), buf_(NULL) {}
    // The destructor frees memory allocated for units and then initializes
    // membe...
```

[↑ Back to docs](darts_h_docs.md)

### `details`

```
    // it will be called in build() so that the caller can check the progress of
    // dictionary construction. For details, please see the definitio...
```

[↑ Back to docs](darts_h_docs.md)

### `deterministic`

```

    // In Darts-clone, a dictionary is a deterministic finite-state automaton
    // (DFA) and traverse() tests transitions on the DFA. The initial s...
```

[↑ Back to docs](darts_h_docs.md)

### `dic_child_id`

```
        uchar_type child_label = dawg.label(dawg_child_id);
        id_type dic_child_id = offset ^ child_label;
        if (child_label != '\0') {
```

[↑ Back to docs](darts_h_docs.md)

### `dic_id`

```
    void build_from_dawg(const DawgBuilder &dawg);
    void build_from_dawg(const DawgBuilder &dawg, id_type dawg_id, id_type dic_id);
    id_type arr...
```

[↑ Back to docs](darts_h_docs.md)

### `dictionaries`

```
// by using static_cast. On the other hand, values are casted from
// <Darts::Details::value_type> to <T> in searching dictionaries.
template <typenam...
```

[↑ Back to docs](darts_h_docs.md)

### `dictionary`

```
// <progress_func_type> is the type of callback functions for reporting the
// progress of building a dictionary. See also build() of <DoubleArray>.
/...
```

[↑ Back to docs](darts_h_docs.md)

### `does`

```
    // The 1st set_result() takes a length as the 3rd argument but it is not
    // used. If a compiler does a good job, codes for getting the length ...
```

[↑ Back to docs](darts_h_docs.md)

### `double`

```

// <DoubleArrayUnit> is the type of double-array units and it is a wrapper of
// <id_type> in practice.
```

[↑ Back to docs](darts_h_docs.md)

### `duplicate`

```
    // Note that the key-value pairs must be arranged in key order and the values
    // must not be negative. Also, if there are duplicate keys, only...
```

[↑ Back to docs](darts_h_docs.md)


## E

### `Even`

```
public:
    // Even if this <value_type> is changed, the internal value type is still
    // <Darts::Details::value_type>. Other types, such as 64-bit...
```

[↑ Back to docs](darts_h_docs.md)

### `Exception`

```

// DARTS_THROW() throws a <Darts::Exception> whose message starts with the
// file name and the line number. For example, DARTS_THROW("error message"...
```

[↑ Back to docs](darts_h_docs.md)

### `Extra`

```
//
// Extra unit of double-array builder.
//
```

[↑ Back to docs](darts_h_docs.md)

### `each`

```
// <value_type>. Note that the values must be positive integers because the
// most significant bit (MSB) of each value is used to represent whether t...
```

[↑ Back to docs](darts_h_docs.md)

### `else`

```
    }
#else
    std::FILE *file = std::fopen(file_name, mode);
```

[↑ Back to docs](darts_h_docs.md)

### `empty`

```

    bool empty() const { return array_ == NULL; }

```

[↑ Back to docs](darts_h_docs.md)

### `enables`

```

    // <result_pair_type> enables applications to get the lengths of the matched
    // keys in addition to the values.
```

[↑ Back to docs](darts_h_docs.md)

### `end`

```
    // key[key_pos + i], traverse() terminates the transitions at that state and
    // returns -2. Otherwise, traverse() ends without a termination a...
```

[↑ Back to docs](darts_h_docs.md)

### `endif`

```
    }
#endif

```

[↑ Back to docs](darts_h_docs.md)

### `ends`

```
    // key[key_pos + i], traverse() terminates the transitions at that state and
    // returns -2. Otherwise, traverse() ends without a termination a...
```

[↑ Back to docs](darts_h_docs.md)

### `enum`

```
private:
    enum { UNIT_SIZE = sizeof(id_type) * 8 };

```

[↑ Back to docs](darts_h_docs.md)

### `error`

```
// DARTS_THROW() throws a <Darts::Exception> whose message starts with the
// file name and the line number. For example, DARTS_THROW("error message")...
```

[↑ Back to docs](darts_h_docs.md)

### `even`

```
    // set_array() can also set the size of the new array but the size is not
    // used in search methods. So it works well even if the 2nd argument...
```

[↑ Back to docs](darts_h_docs.md)

### `example`

```
// DARTS_THROW() throws a <Darts::Exception> whose message starts with the
// file name and the line number. For example, DARTS_THROW("error message")...
```

[↑ Back to docs](darts_h_docs.md)

### `except`

```
#include <cstdio>
#include <exception>
#include <new>
```

[↑ Back to docs](darts_h_docs.md)

### `exception`

```
#include <cstdio>
#include <exception>
#include <new>
```

[↑ Back to docs](darts_h_docs.md)

### `exists`

```
    std::size_t total_size() const { return unit_size() * size(); }
    // nonzero_size() exists for compatibility. It always returns the number of
  ...
```

[↑ Back to docs](darts_h_docs.md)

### `expand_table`

```

    void expand_table();

```

[↑ Back to docs](darts_h_docs.md)

### `expand_units`

```
    void reserve_id(id_type id);
    void expand_units();

```

[↑ Back to docs](darts_h_docs.md)

### `explicit`

```
public:
    explicit Exception(const char *msg = NULL) throw() : msg_(msg) {}
    Exception(const Exception &rhs) throw() : msg_(rhs.msg_) {}
```

[↑ Back to docs](darts_h_docs.md)

### `extra_type`

```
    typedef DoubleArrayBuilderUnit unit_type;
    typedef DoubleArrayBuilderExtraUnit extra_type;

```

[↑ Back to docs](darts_h_docs.md)

### `extras`

```
    explicit DoubleArrayBuilder(progress_func_type progress_func)
        : progress_func_(progress_func), units_(), extras_(), labels_(), table_(), e...
```

[↑ Back to docs](darts_h_docs.md)

### `extras_`

```
    explicit DoubleArrayBuilder(progress_func_type progress_func)
        : progress_func_(progress_func), units_(), extras_(), labels_(), table_(), e...
```

[↑ Back to docs](darts_h_docs.md)

### `extras_head_`

```
    explicit DoubleArrayBuilder(progress_func_type progress_func)
        : progress_func_(progress_func), units_(), extras_(), labels_(), table_(), e...
```

[↑ Back to docs](darts_h_docs.md)


## F

### `FILE`

```
#define DARTS_LINE_STR DARTS_LINE_TO_STR(__LINE__)
#define DARTS_THROW(msg) throw Darts::Details::Exception(__FILE__ ":" DARTS_LINE_STR ": exception: ...
```

[↑ Back to docs](darts_h_docs.md)

### `Fixed`

```
//
// Fixed unit of Directed Acyclic Word Graph (DAWG).
//
```

[↑ Back to docs](darts_h_docs.md)

### `For`

```
// DARTS_THROW() throws a <Darts::Exception> whose message starts with the
// file name and the line number. For example, DARTS_THROW("error message")...
```

[↑ Back to docs](darts_h_docs.md)

### `failed`

```
        std::fclose(file);
        DARTS_THROW("failed to open double-array: std::bad_alloc");
    }
```

[↑ Back to docs](darts_h_docs.md)

### `fails`

```
    // non-zero value or throws a <Darts::Exception>. The exception is thrown
    // when and only when a memory allocation fails.
    int open(const ...
```

[↑ Back to docs](darts_h_docs.md)

### `failure`

```

// Darts-clone throws an <Exception> for memory allocation failure, invalid
// arguments or a too large offset. The last case means that there are to...
```

[↑ Back to docs](darts_h_docs.md)

### `false`

```
    // has_leaf() returns whether a leaf unit is immediately derived from the
    // unit (true) or not (false).
    bool has_leaf() const { return ((...
```

[↑ Back to docs](darts_h_docs.md)

### `fclose`

```
        if (std::fseek(file, 0, SEEK_END) != 0) {
            std::fclose(file);
            return -1;
```

[↑ Back to docs](darts_h_docs.md)

### `feature`

```
    // label() returns the label associted with the unit. Note that a leaf unit
    // always returns an invalid label. For this feature, leaf unit's ...
```

[↑ Back to docs](darts_h_docs.md)

### `file`

```
// DARTS_THROW() throws a <Darts::Exception> whose message starts with the
// file name and the line number. For example, DARTS_THROW("error message")...
```

[↑ Back to docs](darts_h_docs.md)

### `file_name`

```
    // when and only when a memory allocation fails.
    int open(const char *file_name, const char *mode = "rb", std::size_t offset = 0, std::size_t ...
```

[↑ Back to docs](darts_h_docs.md)

### `final`

```
    // returns -2. Otherwise, traverse() ends without a termination and returns
    // -1 or a nonnegative value, -1 indicates that the final state wa...
```

[↑ Back to docs](darts_h_docs.md)

### `find_node`

```
    id_type find_unit(id_type id, id_type *hash_id) const;
    id_type find_node(id_type node_id, id_type *hash_id) const;

```

[↑ Back to docs](darts_h_docs.md)

### `find_unit`

```

    id_type find_unit(id_type id, id_type *hash_id) const;
    id_type find_node(id_type node_id, id_type *hash_id) const;
```

[↑ Back to docs](darts_h_docs.md)

### `find_valid_offset`

```

    id_type find_valid_offset(id_type id) const;
    bool is_valid_offset(id_type id, id_type offset) const;
```

[↑ Back to docs](darts_h_docs.md)

### `finish`

```
    void init();
    void finish();

```

[↑ Back to docs](darts_h_docs.md)

### `finite`

```

    // In Darts-clone, a dictionary is a deterministic finite-state automaton
    // (DFA) and traverse() tests transitions on the DFA. The initial s...
```

[↑ Back to docs](darts_h_docs.md)

### `first`

```
    // Note that the key-value pairs must be arranged in key order and the values
    // must not be negative. Also, if there are duplicate keys, only...
```

[↑ Back to docs](darts_h_docs.md)

### `fix_all_blocks`

```

    void fix_all_blocks();
    void fix_block(id_type block_id);
```

[↑ Back to docs](darts_h_docs.md)

### `fix_block`

```
    void fix_all_blocks();
    void fix_block(id_type block_id);
};
```

[↑ Back to docs](darts_h_docs.md)

### `floating`

```
    // <Darts::Details::value_type>. Other types, such as 64-bit integer types
    // and floating-point number types, should not be used.
    typedef...
```

[↑ Back to docs](darts_h_docs.md)

### `flush`

```

    void flush(id_type id);

```

[↑ Back to docs](darts_h_docs.md)

### `following`

```

// The following namespace hides the internal types and classes.
namespace Details {
```

[↑ Back to docs](darts_h_docs.md)

### `fopen`

```
    std::FILE *file;
    if (::fopen_s(&file, file_name, mode) != 0) {
        return -1;
```

[↑ Back to docs](darts_h_docs.md)

### `fopen_s`

```
    std::FILE *file;
    if (::fopen_s(&file, file_name, mode) != 0) {
        return -1;
```

[↑ Back to docs](darts_h_docs.md)

### `for`

```

// <progress_func_type> is the type of callback functions for reporting the
// progress of building a dictionary. See also build() of <DoubleArray>.
```

[↑ Back to docs](darts_h_docs.md)

### `fread`

```
    unit_type units[256];
    if (std::fread(units, unit_size(), 256, file) != 256) {
        std::fclose(file);
```

[↑ Back to docs](darts_h_docs.md)

### `free`

```
    DoubleArrayImpl() : size_(0), array_(NULL), buf_(NULL) {}
    // The destructor frees memory allocated for units and then initializes
    // membe...
```

[↑ Back to docs](darts_h_docs.md)

### `free_node`

```

    void free_node(id_type id) { recycle_bin_.push(id); }

```

[↑ Back to docs](darts_h_docs.md)

### `freed`

```
    // array and then sets a new array. This function is useful to set a memory-
    // mapped array. Note that the array set by set_array() is not fr...
```

[↑ Back to docs](darts_h_docs.md)

### `frees`

```
    DoubleArrayImpl() : size_(0), array_(NULL), buf_(NULL) {}
    // The destructor frees memory allocated for units and then initializes
    // membe...
```

[↑ Back to docs](darts_h_docs.md)

### `from`

```

    // has_leaf() returns whether a leaf unit is immediately derived from the
    // unit (true) or not (false).
```

[↑ Back to docs](darts_h_docs.md)

### `fseek`

```
    if (size == 0) {
        if (std::fseek(file, 0, SEEK_END) != 0) {
            std::fclose(file);
```

[↑ Back to docs](darts_h_docs.md)

### `ftell`

```
        }
        size = std::ftell(file) - offset;
    }
```

[↑ Back to docs](darts_h_docs.md)

### `function`

```

// <progress_func_type> is the type of callback functions for reporting the
// progress of building a dictionary. See also build() of <DoubleArray>.
```

[↑ Back to docs](darts_h_docs.md)

### `functions`

```

// <progress_func_type> is the type of callback functions for reporting the
// progress of building a dictionary. See also build() of <DoubleArray>.
```

[↑ Back to docs](darts_h_docs.md)

### `fwrite`

```

    if (std::fwrite(array_, unit_size(), size(), file) != size()) {
        std::fclose(file);
```

[↑ Back to docs](darts_h_docs.md)


## G

### `Graph`

```
    // build() uses another construction algorithm if `values' is not NULL. In
    // this case, Darts-clone uses a Directed Acyclic Word Graph (DAWG)...
```

[↑ Back to docs](darts_h_docs.md)

### `get`

```

    // <result_pair_type> enables applications to get the lengths of the matched
    // keys in addition to the values.
```

[↑ Back to docs](darts_h_docs.md)

### `getting`

```
    // The 1st set_result() takes a length as the 3rd argument but it is not
    // used. If a compiler does a good job, codes for getting the length ...
```

[↑ Back to docs](darts_h_docs.md)

### `given`

```
// arguments or a too large offset. The last case means that there are too many
// keys in the given set of keys. Note that the `msg' of <Exception> m...
```

[↑ Back to docs](darts_h_docs.md)

### `gives`

```
// The interface section ends here. For using Darts-clone, there is no need
// to read the remaining section, which gives the implementation of
// Dar...
```

[↑ Back to docs](darts_h_docs.md)

### `goes`

```

    // open() reads an array of units from the specified file. And if it goes
    // well, the old array will be freed and replaced with the new arra...
```

[↑ Back to docs](darts_h_docs.md)

### `good`

```
    // The 1st set_result() takes a length as the 3rd argument but it is not
    // used. If a compiler does a good job, codes for getting the length ...
```

[↑ Back to docs](darts_h_docs.md)


## H

### `hand`

```
// In build(), given values are casted from <T> to <Darts::Details::value_type>
// by using static_cast. On the other hand, values are casted from
// ...
```

[↑ Back to docs](darts_h_docs.md)

### `handled`

```
    // build() constructs a dictionary from given key-value pairs. If `lengths'
    // is NULL, `keys' is handled as an array of zero-terminated strin...
```

[↑ Back to docs](darts_h_docs.md)

### `has`

```
// file name and the line number. For example, DARTS_THROW("error message") at
// line 123 of "darts.h" throws a <Darts::Exception> which has a pointe...
```

[↑ Back to docs](darts_h_docs.md)

### `has_leaf`

```

    // has_leaf() returns whether a leaf unit is immediately derived from the
    // unit (true) or not (false).
```

[↑ Back to docs](darts_h_docs.md)

### `has_lengths`

```
    uchar_type keys(std::size_t key_id, std::size_t char_id) const {
        if (has_lengths() && char_id >= lengths_[key_id])
            return '\0'...
```

[↑ Back to docs](darts_h_docs.md)

### `has_sibling`

```
public:
    DawgNode() : child_(0), sibling_(0), label_('\0'), is_state_(false), has_sibling_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `has_sibling_`

```
public:
    DawgNode() : child_(0), sibling_(0), label_('\0'), is_state_(false), has_sibling_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `has_values`

```

    bool has_values() const { return values_ != NULL; }
    value_type values(std::size_t id) const {
```

[↑ Back to docs](darts_h_docs.md)

### `hash`

```

    id_type find_unit(id_type id, id_type *hash_id) const;
    id_type find_node(id_type node_id, id_type *hash_id) const;
```

[↑ Back to docs](darts_h_docs.md)

### `hash_id`

```

    id_type find_unit(id_type id, id_type *hash_id) const;
    id_type find_node(id_type node_id, id_type *hash_id) const;
```

[↑ Back to docs](darts_h_docs.md)

### `hash_node`

```
    id_type hash_unit(id_type id) const;
    id_type hash_node(id_type id) const;

```

[↑ Back to docs](darts_h_docs.md)

### `hash_unit`

```

    id_type hash_unit(id_type id) const;
    id_type hash_node(id_type id) const;
```

[↑ Back to docs](darts_h_docs.md)

### `hash_value`

```
inline id_type DawgBuilder::hash_unit(id_type id) const {
    id_type hash_value = 0;
    for (; id != 0; ++id) {
```

[↑ Back to docs](darts_h_docs.md)

### `header`

```

// This header assumes that <int> and <unsigned int> are 32-bit integer types.
//
```

[↑ Back to docs](darts_h_docs.md)

### `here`

```
// Darts-clone throws an <Exception> for memory allocation failure, invalid
// arguments or a too large offset. The last case means that there are too...
```

[↑ Back to docs](darts_h_docs.md)

### `hides`

```

// The following namespace hides the internal types and classes.
namespace Details {
```

[↑ Back to docs](darts_h_docs.md)


## I

### `INITIAL_TABLE_SIZE`

```
private:
    enum { INITIAL_TABLE_SIZE = 1 << 10 };

```

[↑ Back to docs](darts_h_docs.md)

### `id_type`

```
// The main structure of Darts-clone is an array of <DoubleArrayUnit>s, and the
// unit type is actually a wrapper of <id_type>.
typedef unsigned int ...
```

[↑ Back to docs](darts_h_docs.md)

### `ifdef`

```
int DoubleArrayImpl<A, B, T, C>::open(const char *file_name, const char *mode, std::size_t offset, std::size_t size) {
#ifdef _MSC_VER
    std::FILE *...
```

[↑ Back to docs](darts_h_docs.md)

### `iff`

```
    // file. If the `size' is 0, the whole file will be read.
    // open() returns 0 iff the operation succeeds. Otherwise, it returns a
    // non-z...
```

[↑ Back to docs](darts_h_docs.md)

### `ifndef`

```
#ifndef DARTS_H_
#define DARTS_H_
```

[↑ Back to docs](darts_h_docs.md)

### `immediately`

```

    // has_leaf() returns whether a leaf unit is immediately derived from the
    // unit (true) or not (false).
```

[↑ Back to docs](darts_h_docs.md)

### `implementation`

```
// The interface section ends here. For using Darts-clone, there is no need
// to read the remaining section, which gives the implementation of
// Dar...
```

[↑ Back to docs](darts_h_docs.md)

### `include`

```

#include <cstdio>
#include <exception>
```

[↑ Back to docs](darts_h_docs.md)

### `index`

```
    // is NULL, `keys' is handled as an array of zero-terminated strings. If
    // `values' is NULL, the index in `keys' is associated with each key,...
```

[↑ Back to docs](darts_h_docs.md)

### `indicates`

```
    // <Darts::Details::progress_func_type>.
    // The return value of build() is 0, and it indicates the success of the
    // operation. Otherwise,...
```

[↑ Back to docs](darts_h_docs.md)

### `init`

```

    // The constructor initializes member variables with 0 and NULLs.
    DoubleArrayImpl() : size_(0), array_(NULL), buf_(NULL) {}
```

[↑ Back to docs](darts_h_docs.md)

### `initial`

```

    // The constructor initializes member variables with 0 and NULLs.
    DoubleArrayImpl() : size_(0), array_(NULL), buf_(NULL) {}
```

[↑ Back to docs](darts_h_docs.md)

### `initializes`

```

    // The constructor initializes member variables with 0 and NULLs.
    DoubleArrayImpl() : size_(0), array_(NULL), buf_(NULL) {}
```

[↑ Back to docs](darts_h_docs.md)

### `inline`

```
    template <class U>
    inline U exactMatchSearch(const key_type *key, std::size_t length = 0, std::size_t node_pos = 0) const;

```

[↑ Back to docs](darts_h_docs.md)

### `insert`

```

    void insert(const char *key, std::size_t length, value_type value);

```

[↑ Back to docs](darts_h_docs.md)

### `instance`

```

// <DoubleArray> is the typical instance of <DoubleArrayImpl>. It uses <int>
// as the type of values and it is suitable for most cases.
```

[↑ Back to docs](darts_h_docs.md)

### `instead`

```
    // build() uses another construction algorithm if `values' is not NULL. In
    // this case, Darts-clone uses a Directed Acyclic Word Graph (DAWG)...
```

[↑ Back to docs](darts_h_docs.md)

### `int`

```
// file name and the line number. For example, DARTS_THROW("error message") at
// line 123 of "darts.h" throws a <Darts::Exception> which has a pointe...
```

[↑ Back to docs](darts_h_docs.md)

### `integer`

```

// This header assumes that <int> and <unsigned int> are 32-bit integer types.
//
```

[↑ Back to docs](darts_h_docs.md)

### `integers`

```
// Darts-clone keeps values associated with keys. The type of the values is
// <value_type>. Note that the values must be positive integers because th...
```

[↑ Back to docs](darts_h_docs.md)

### `interface`

```

// <DoubleArrayImpl> is the interface of Darts-clone. Note that other
// classes should not be accessed from outside.
```

[↑ Back to docs](darts_h_docs.md)

### `internal`

```

// The following namespace hides the internal types and classes.
namespace Details {
```

[↑ Back to docs](darts_h_docs.md)

### `intersection_id`

```
    bool is_intersection(id_type id) const { return is_intersections_[id]; }
    id_type intersection_id(id_type id) const { return is_intersections_....
```

[↑ Back to docs](darts_h_docs.md)

### `into`

```
    // In searching dictionaries, the values associated with the matched keys are
    // stored into or returned as <result_type>s.
    typedef value_...
```

[↑ Back to docs](darts_h_docs.md)

### `invalid`

```
    // label() returns the label associted with the unit. Note that a leaf unit
    // always returns an invalid label. For this feature, leaf unit's ...
```

[↑ Back to docs](darts_h_docs.md)

### `is`

```
// line 123 of "darts.h" throws a <Darts::Exception> which has a pointer to
// "darts.h:123: exception: error message". The message is available by us...
```

[↑ Back to docs](darts_h_docs.md)

### `is_fixed`

```
public:
    DoubleArrayBuilderExtraUnit() : prev_(0), next_(0), is_fixed_(false), is_used_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `is_fixed_`

```
public:
    DoubleArrayBuilderExtraUnit() : prev_(0), next_(0), is_fixed_(false), is_used_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `is_intersection`

```
public:
    DawgBuilder() : nodes_(), units_(), labels_(), is_intersections_(), table_(), node_stack_(), recycle_bin_(), num_states_(0) {}
    ~DawgBu...
```

[↑ Back to docs](darts_h_docs.md)

### `is_intersections_`

```
public:
    DawgBuilder() : nodes_(), units_(), labels_(), is_intersections_(), table_(), node_stack_(), recycle_bin_(), num_states_(0) {}
    ~DawgBu...
```

[↑ Back to docs](darts_h_docs.md)

### `is_leaf`

```

    bool is_leaf(id_type id) const { return label(id) == '\0'; }
    uchar_type label(id_type id) const { return labels_[id]; }
```

[↑ Back to docs](darts_h_docs.md)

### `is_state`

```
public:
    DawgNode() : child_(0), sibling_(0), label_('\0'), is_state_(false), has_sibling_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `is_state_`

```
public:
    DawgNode() : child_(0), sibling_(0), label_('\0'), is_state_(false), has_sibling_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `is_used`

```
public:
    DoubleArrayBuilderExtraUnit() : prev_(0), next_(0), is_fixed_(false), is_used_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `is_used_`

```
public:
    DoubleArrayBuilderExtraUnit() : prev_(0), next_(0), is_fixed_(false), is_used_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `is_valid_offset`

```
    id_type find_valid_offset(id_type id) const;
    bool is_valid_offset(id_type id, id_type offset) const;

```

[↑ Back to docs](darts_h_docs.md)

### `ith`

```

// DARTS_THROW() throws a <Darts::Exception> whose message starts with the
// file name and the line number. For example, DARTS_THROW("error message"...
```

[↑ Back to docs](darts_h_docs.md)

### `its`

```

// <DoubleArrayUnit> is the type of double-array units and it is a wrapper of
// <id_type> in practice.
```

[↑ Back to docs](darts_h_docs.md)


## J

### `job`

```
    // The 1st set_result() takes a length as the 3rd argument but it is not
    // used. If a compiler does a good job, codes for getting the length ...
```

[↑ Back to docs](darts_h_docs.md)


## K

### `Keyset`

```
//
// Keyset.
//
```

[↑ Back to docs](darts_h_docs.md)

### `keeps`

```
//
// Darts-clone keeps values associated with keys. The type of the values is
// <value_type>. Note that the values must be positive integers because...
```

[↑ Back to docs](darts_h_docs.md)

### `key`

```
//
// Darts-clone keeps values associated with keys. The type of the values is
// <value_type>. Note that the values must be positive integers because...
```

[↑ Back to docs](darts_h_docs.md)

### `key_id`

```
    const char_type *keys(std::size_t id) const { return keys_[id]; }
    uchar_type keys(std::size_t key_id, std::size_t char_id) const {
        if ...
```

[↑ Back to docs](darts_h_docs.md)

### `key_label`

```

        uchar_type key_label = static_cast<uchar_type>(key[key_pos]);
        if (key_pos < length && key_label == '\0') {
```

[↑ Back to docs](darts_h_docs.md)

### `key_pos`

```
    // (DFA) and traverse() tests transitions on the DFA. The initial state is
    // `node_pos' and traverse() chooses transitions labeled key[key_po...
```

[↑ Back to docs](darts_h_docs.md)

### `key_type`

```
    typedef T value_type;
    // A key is reprenseted by a sequence of <key_type>s. For example,
    // exactMatchSearch() takes a <const key_type *>.
```

[↑ Back to docs](darts_h_docs.md)

### `keys`

```
//
// Darts-clone keeps values associated with keys. The type of the values is
// <value_type>. Note that the values must be positive integers because...
```

[↑ Back to docs](darts_h_docs.md)

### `keys_`

```
    Keyset(std::size_t num_keys, const char_type *const *keys, const std::size_t *lengths, const T *values)
        : num_keys_(num_keys), keys_(keys)...
```

[↑ Back to docs](darts_h_docs.md)

### `keyset`

```
    template <typename T>
    void build(const Keyset<T> &keyset);
    void copy(std::size_t *size_ptr, DoubleArrayUnit **buf_ptr) const;
```

[↑ Back to docs](darts_h_docs.md)

### `kinds`

```

    // <DoubleArrayImpl> has 2 kinds of set_result()s. The 1st set_result() is to
    // set a value to a <value_type>. The 2nd set_result() is to se...
```

[↑ Back to docs](darts_h_docs.md)


## L

### `LOWER_MASK`

```
    enum { UPPER_MASK = 0xFF << 21 };
    enum { LOWER_MASK = 0xFF };

```

[↑ Back to docs](darts_h_docs.md)

### `label`

```

    // label() returns the label associted with the unit. Note that a leaf unit
    // always returns an invalid label. For this feature, leaf unit's...
```

[↑ Back to docs](darts_h_docs.md)

### `label_`

```
public:
    DawgNode() : child_(0), sibling_(0), label_('\0'), is_state_(false), has_sibling_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `labeled`

```
    // (DFA) and traverse() tests transitions on the DFA. The initial state is
    // `node_pos' and traverse() chooses transitions labeled key[key_po...
```

[↑ Back to docs](darts_h_docs.md)

### `labels_`

```
public:
    DawgBuilder() : nodes_(), units_(), labels_(), is_intersections_(), table_(), node_stack_(), recycle_bin_(), num_states_(0) {}
    ~DawgBu...
```

[↑ Back to docs](darts_h_docs.md)

### `large`

```
// Darts-clone throws an <Exception> for memory allocation failure, invalid
// arguments or a too large offset. The last case means that there are too...
```

[↑ Back to docs](darts_h_docs.md)

### `larger`

```
    // stored in `results'. commonPrefixSearch() returns the number of matched
    // keys. Note that the return value can be larger than `max_num_res...
```

[↑ Back to docs](darts_h_docs.md)

### `last`

```
// Darts-clone throws an <Exception> for memory allocation failure, invalid
// arguments or a too large offset. The last case means that there are too...
```

[↑ Back to docs](darts_h_docs.md)

### `last_begin`

```

    std::size_t last_begin = begin;
    uchar_type last_label = keyset.keys(begin, depth);
```

[↑ Back to docs](darts_h_docs.md)

### `last_label`

```
    std::size_t last_begin = begin;
    uchar_type last_label = keyset.keys(begin, depth);
    while (++begin < end) {
```

[↑ Back to docs](darts_h_docs.md)

### `leaf`

```
// most significant bit (MSB) of each value is used to represent whether the
// corresponding unit is a leaf or not. Also, the keys are represented by...
```

[↑ Back to docs](darts_h_docs.md)

### `length`

```

    // <result_pair_type> enables applications to get the lengths of the matched
    // keys in addition to the values.
```

[↑ Back to docs](darts_h_docs.md)

### `lengths`

```

    // <result_pair_type> enables applications to get the lengths of the matched
    // keys in addition to the values.
```

[↑ Back to docs](darts_h_docs.md)

### `lengths_`

```
    Keyset(std::size_t num_keys, const char_type *const *keys, const std::size_t *lengths, const T *values)
        : num_keys_(num_keys), keys_(keys)...
```

[↑ Back to docs](darts_h_docs.md)

### `likely`

```
    // this case, Darts-clone uses a Directed Acyclic Word Graph (DAWG) instead
    // of a trie because a DAWG is likely to be more compact than a tr...
```

[↑ Back to docs](darts_h_docs.md)

### `line`

```
// DARTS_THROW() throws a <Darts::Exception> whose message starts with the
// file name and the line number. For example, DARTS_THROW("error message")...
```

[↑ Back to docs](darts_h_docs.md)

### `long`

```
    // nonzero_size() exists for compatibility. It always returns the number of
    // units because it takes long time to count the number of non-zer...
```

[↑ Back to docs](darts_h_docs.md)


## M

### `MSB`

```
// <value_type>. Note that the values must be positive integers because the
// most significant bit (MSB) of each value is used to represent whether t...
```

[↑ Back to docs](darts_h_docs.md)

### `Member`

```
//
// Member functions of DoubleArrayImpl (except build()).
//
```

[↑ Back to docs](darts_h_docs.md)

### `Memory`

```
//
// Memory management of array.
//
```

[↑ Back to docs](darts_h_docs.md)

### `main`

```

// The main structure of Darts-clone is an array of <DoubleArrayUnit>s, and the
// unit type is actually a wrapper of <id_type>.
```

[↑ Back to docs](darts_h_docs.md)

### `management`

```
//
// Memory management of array.
//
```

[↑ Back to docs](darts_h_docs.md)

### `many`

```
// Darts-clone throws an <Exception> for memory allocation failure, invalid
// arguments or a too large offset. The last case means that there are too...
```

[↑ Back to docs](darts_h_docs.md)

### `mapped`

```
    // array and then sets a new array. This function is useful to set a memory-
    // mapped array. Note that the array set by set_array() is not fr...
```

[↑ Back to docs](darts_h_docs.md)

### `match`

```
    typedef Details::char_type key_type;
    // In searching dictionaries, the values associated with the matched keys are
    // stored into or retur...
```

[↑ Back to docs](darts_h_docs.md)

### `match_id`

```
        id_type hash_id;
        id_type match_id = find_node(node_id, &hash_id);
        if (match_id != 0) {
```

[↑ Back to docs](darts_h_docs.md)

### `matched`

```
    typedef Details::char_type key_type;
    // In searching dictionaries, the values associated with the matched keys are
    // stored into or retur...
```

[↑ Back to docs](darts_h_docs.md)

### `matches`

```
    // keys. Note that the return value can be larger than `max_num_results' if
    // there are more than `max_num_results' matches. If you want to g...
```

[↑ Back to docs](darts_h_docs.md)

### `matching`

```
    // Note that if `length' is 0, `key' is handled as a zero-terminated string.
    // `node_pos' specifies the start position of matching. This argu...
```

[↑ Back to docs](darts_h_docs.md)

### `max_num_results`

```
    // string. If `length' is 0, `key' is handled as a zero-terminated string.
    // The values and the lengths of at most `max_num_results' matched ...
```

[↑ Back to docs](darts_h_docs.md)

### `maximum`

```
// The 1st argument receives the progress value and the 2nd argument receives
// the maximum progress value. A usage example is to show the progress
/...
```

[↑ Back to docs](darts_h_docs.md)

### `may`

```
    // The 1st set_result() takes a length as the 3rd argument but it is not
    // used. If a compiler does a good job, codes for getting the length ...
```

[↑ Back to docs](darts_h_docs.md)

### `means`

```
// Darts-clone throws an <Exception> for memory allocation failure, invalid
// arguments or a too large offset. The last case means that there are too...
```

[↑ Back to docs](darts_h_docs.md)

### `member`

```

    // The constructor initializes member variables with 0 and NULLs.
    DoubleArrayImpl() : size_(0), array_(NULL), buf_(NULL) {}
```

[↑ Back to docs](darts_h_docs.md)

### `memory`

```

// Darts-clone throws an <Exception> for memory allocation failure, invalid
// arguments or a too large offset. The last case means that there are to...
```

[↑ Back to docs](darts_h_docs.md)

### `message`

```

// DARTS_THROW() throws a <Darts::Exception> whose message starts with the
// file name and the line number. For example, DARTS_THROW("error message"...
```

[↑ Back to docs](darts_h_docs.md)

### `methods`

```
    // set a value to a <value_type>. The 2nd set_result() is to set a value and
    // a length to a <result_pair_type>. By using set_result()s, sear...
```

[↑ Back to docs](darts_h_docs.md)

### `mode`

```
    // when and only when a memory allocation fails.
    int open(const char *file_name, const char *mode = "rb", std::size_t offset = 0, std::size_t ...
```

[↑ Back to docs](darts_h_docs.md)

### `modify`

```
        if (offset >= 1U << 29) {
            DARTS_THROW("failed to modify unit: too large offset");
        }
```

[↑ Back to docs](darts_h_docs.md)

### `more`

```
    // this case, Darts-clone uses a Directed Acyclic Word Graph (DAWG) instead
    // of a trie because a DAWG is likely to be more compact than a tr...
```

[↑ Back to docs](darts_h_docs.md)

### `most`

```
// <value_type>. Note that the values must be positive integers because the
// most significant bit (MSB) of each value is used to represent whether t...
```

[↑ Back to docs](darts_h_docs.md)

### `msg`

```
#define DARTS_LINE_STR DARTS_LINE_TO_STR(__LINE__)
#define DARTS_THROW(msg) throw Darts::Details::Exception(__FILE__ ":" DARTS_LINE_STR ": exception: ...
```

[↑ Back to docs](darts_h_docs.md)

### `msg_`

```
public:
    explicit Exception(const char *msg = NULL) throw() : msg_(msg) {}
    Exception(const Exception &rhs) throw() : msg_(rhs.msg_) {}
```

[↑ Back to docs](darts_h_docs.md)

### `must`

```
// Darts-clone keeps values associated with keys. The type of the values is
// <value_type>. Note that the values must be positive integers because th...
```

[↑ Back to docs](darts_h_docs.md)


## N

### `NULL`

```
public:
    explicit Exception(const char *msg = NULL) throw() : msg_(msg) {}
    Exception(const Exception &rhs) throw() : msg_(rhs.msg_) {}
```

[↑ Back to docs](darts_h_docs.md)

### `NULLs`

```

    // The constructor initializes member variables with 0 and NULLs.
    DoubleArrayImpl() : size_(0), array_(NULL), buf_(NULL) {}
```

[↑ Back to docs](darts_h_docs.md)

### `NUM_EXTRAS`

```
    static constexpr auto NUM_EXTRA_BLOCKS = 16;
    static constexpr auto NUM_EXTRAS = BLOCK_SIZE * NUM_EXTRA_BLOCKS;

```

[↑ Back to docs](darts_h_docs.md)

### `NUM_EXTRA_BLOCKS`

```
    static constexpr auto BLOCK_SIZE = 256;
    static constexpr auto NUM_EXTRA_BLOCKS = 16;
    static constexpr auto NUM_EXTRAS = BLOCK_SIZE * NUM_E...
```

[↑ Back to docs](darts_h_docs.md)

### `Node`

```
//
// Node of Directed Acyclic Word Graph (DAWG).
//
```

[↑ Back to docs](darts_h_docs.md)

### `Note`

```
// Darts-clone keeps values associated with keys. The type of the values is
// <value_type>. Note that the values must be positive integers because th...
```

[↑ Back to docs](darts_h_docs.md)

### `name`

```
// DARTS_THROW() throws a <Darts::Exception> whose message starts with the
// file name and the line number. For example, DARTS_THROW("error message")...
```

[↑ Back to docs](darts_h_docs.md)

### `namespace`

```

namespace Darts {

```

[↑ Back to docs](darts_h_docs.md)

### `need`

```

// The interface section ends here. For using Darts-clone, there is no need
// to read the remaining section, which gives the implementation of
```

[↑ Back to docs](darts_h_docs.md)

### `negative`

```
    // Note that the key-value pairs must be arranged in key order and the values
    // must not be negative. Also, if there are duplicate keys, only...
```

[↑ Back to docs](darts_h_docs.md)

### `new`

```
#include <exception>
#include <new>

```

[↑ Back to docs](darts_h_docs.md)

### `next`

```

        for (id_type i = node_id, next; i != 0; i = next) {
            next = nodes_[i].sibling();
```

[↑ Back to docs](darts_h_docs.md)

### `next_`

```
public:
    DoubleArrayBuilderExtraUnit() : prev_(0), next_(0), is_fixed_(false), is_used_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `node`

```
    // Note that if `length' is 0, `key' is handled as a zero-terminated string.
    // `node_pos' specifies the start position of matching. This argu...
```

[↑ Back to docs](darts_h_docs.md)

### `node_id`

```
    id_type find_unit(id_type id, id_type *hash_id) const;
    id_type find_node(id_type node_id, id_type *hash_id) const;

```

[↑ Back to docs](darts_h_docs.md)

### `node_pos`

```
    // Note that if `length' is 0, `key' is handled as a zero-terminated string.
    // `node_pos' specifies the start position of matching. This argu...
```

[↑ Back to docs](darts_h_docs.md)

### `node_stack_`

```
public:
    DawgBuilder() : nodes_(), units_(), labels_(), is_intersections_(), table_(), node_stack_(), recycle_bin_(), num_states_(0) {}
    ~DawgBu...
```

[↑ Back to docs](darts_h_docs.md)

### `nodes_`

```
public:
    DawgBuilder() : nodes_(), units_(), labels_(), is_intersections_(), table_(), node_stack_(), recycle_bin_(), num_states_(0) {}
    ~DawgBu...
```

[↑ Back to docs](darts_h_docs.md)

### `non`

```
    // can return the 2 kinds of results in the same way.
    // Why the set_result()s are non-static? It is for compatibility.
    //
```

[↑ Back to docs](darts_h_docs.md)

### `nonnegative`

```
    // returns -2. Otherwise, traverse() ends without a termination and returns
    // -1 or a nonnegative value, -1 indicates that the final state wa...
```

[↑ Back to docs](darts_h_docs.md)

### `nonzero_size`

```
    std::size_t total_size() const { return unit_size() * size(); }
    // nonzero_size() exists for compatibility. It always returns the number of
  ...
```

[↑ Back to docs](darts_h_docs.md)

### `not`

```
// most significant bit (MSB) of each value is used to represent whether the
// corresponding unit is a leaf or not. Also, the keys are represented by...
```

[↑ Back to docs](darts_h_docs.md)

### `null`

```
        if (key_pos < length && key_label == '\0') {
            DARTS_THROW("failed to insert key: invalid null character");
        }
```

[↑ Back to docs](darts_h_docs.md)

### `num_blocks`

```

    std::size_t num_blocks() const { return units_.size() / BLOCK_SIZE; }

```

[↑ Back to docs](darts_h_docs.md)

### `num_intersections`

```

    std::size_t num_intersections() const { return is_intersections_.num_ones(); }

```

[↑ Back to docs](darts_h_docs.md)

### `num_keys`

```
    // of a trie because a DAWG is likely to be more compact than a trie.
    int build(std::size_t num_keys,
              const key_type *const *key...
```

[↑ Back to docs](darts_h_docs.md)

### `num_keys_`

```
    Keyset(std::size_t num_keys, const char_type *const *keys, const std::size_t *lengths, const T *values)
        : num_keys_(num_keys), keys_(keys)...
```

[↑ Back to docs](darts_h_docs.md)

### `num_ones`

```
public:
    BitVector() : units_(), ranks_(), num_ones_(0), size_(0) {}
    ~BitVector() { clear(); }
```

[↑ Back to docs](darts_h_docs.md)

### `num_ones_`

```
public:
    BitVector() : units_(), ranks_(), num_ones_(0), size_(0) {}
    ~BitVector() { clear(); }
```

[↑ Back to docs](darts_h_docs.md)

### `num_results`

```
    // string. If `length' is 0, `key' is handled as a zero-terminated string.
    // The values and the lengths of at most `max_num_results' matched ...
```

[↑ Back to docs](darts_h_docs.md)

### `num_siblings`

```

        id_type num_siblings = 0;
        for (id_type i = node_id; i != 0; i = nodes_[i].sibling()) {
```

[↑ Back to docs](darts_h_docs.md)

### `num_states_`

```
public:
    DawgBuilder() : nodes_(), units_(), labels_(), is_intersections_(), table_(), node_stack_(), recycle_bin_(), num_states_(0) {}
    ~DawgBu...
```

[↑ Back to docs](darts_h_docs.md)

### `num_units`

```
inline void DoubleArrayBuilder::build_from_dawg(const DawgBuilder &dawg) {
    std::size_t num_units = 1;
    while (num_units < dawg.size()) {
```

[↑ Back to docs](darts_h_docs.md)

### `number`

```
// DARTS_THROW() throws a <Darts::Exception> whose message starts with the
// file name and the line number. For example, DARTS_THROW("error message")...
```

[↑ Back to docs](darts_h_docs.md)


## O

### `Other`

```
    // Even if this <value_type> is changed, the internal value type is still
    // <Darts::Details::value_type>. Other types, such as 64-bit integer...
```

[↑ Back to docs](darts_h_docs.md)

### `Otherwise`

```
    // The return value of build() is 0, and it indicates the success of the
    // operation. Otherwise, build() throws a <Darts::Exception>, which i...
```

[↑ Back to docs](darts_h_docs.md)

### `of`

```
// file name and the line number. For example, DARTS_THROW("error message") at
// line 123 of "darts.h" throws a <Darts::Exception> which has a pointe...
```

[↑ Back to docs](darts_h_docs.md)

### `offset`

```
    id_type label() const { return unit_ & ((1U << 31) | 0xFF); }
    // offset() returns the offset from the unit to its derived units.
    id_type o...
```

[↑ Back to docs](darts_h_docs.md)

### `old`

```

    // set_array() calls clear() in order to free memory allocated to the old
    // array and then sets a new array. This function is useful to set ...
```

[↑ Back to docs](darts_h_docs.md)

### `omitted`

```
    // used in search methods. So it works well even if the 2nd argument is 0 or
    // omitted. Remember that size() and total_size() returns 0 in su...
```

[↑ Back to docs](darts_h_docs.md)

### `one`

```
//
// Darts-clone keeps values associated with keys. The type of the values is
// <value_type>. Note that the values must be positive integers because...
```

[↑ Back to docs](darts_h_docs.md)

### `only`

```
    // value() returns the value stored in the unit, and thus value() is
    // available when and only when the unit is a leaf unit.
    value_type v...
```

[↑ Back to docs](darts_h_docs.md)

### `open`

```

    // open() reads an array of units from the specified file. And if it goes
    // well, the old array will be freed and replaced with the new arra...
```

[↑ Back to docs](darts_h_docs.md)

### `operation`

```
    // The return value of build() is 0, and it indicates the success of the
    // operation. Otherwise, build() throws a <Darts::Exception>, which i...
```

[↑ Back to docs](darts_h_docs.md)

### `operator`

```

    // Disallows operator=.
    Exception &operator=(const Exception &);
```

[↑ Back to docs](darts_h_docs.md)

### `order`

```

    // set_array() calls clear() in order to free memory allocated to the old
    // array and then sets a new array. This function is useful to set ...
```

[↑ Back to docs](darts_h_docs.md)

### `other`

```

// <DoubleArrayImpl> is the interface of Darts-clone. Note that other
// classes should not be accessed from outside.
```

[↑ Back to docs](darts_h_docs.md)

### `outside`

```
// <DoubleArrayImpl> is the interface of Darts-clone. Note that other
// classes should not be accessed from outside.
//
```

[↑ Back to docs](darts_h_docs.md)

### `overrides`

```

    // <Exception> overrides what() of <std::exception>.
    virtual const char *what() const throw() { return (msg_ != NULL) ? msg_ : ""; }
```

[↑ Back to docs](darts_h_docs.md)


## P

### `pair`

```

    // <result_pair_type> enables applications to get the lengths of the matched
    // keys in addition to the values.
```

[↑ Back to docs](darts_h_docs.md)

### `pairs`

```

    // build() constructs a dictionary from given key-value pairs. If `lengths'
    // is NULL, `keys' is handled as an array of zero-terminated stri...
```

[↑ Back to docs](darts_h_docs.md)

### `percentage`

```
// the maximum progress value. A usage example is to show the progress
// percentage, 100.0 * (the 1st argument) / (the 2nd argument).
typedef int (*p...
```

[↑ Back to docs](darts_h_docs.md)

### `please`

```
    // it will be called in build() so that the caller can check the progress of
    // dictionary construction. For details, please see the definitio...
```

[↑ Back to docs](darts_h_docs.md)

### `point`

```
// file name and the line number. For example, DARTS_THROW("error message") at
// line 123 of "darts.h" throws a <Darts::Exception> which has a pointe...
```

[↑ Back to docs](darts_h_docs.md)

### `pointer`

```
// file name and the line number. For example, DARTS_THROW("error message") at
// line 123 of "darts.h" throws a <Darts::Exception> which has a pointe...
```

[↑ Back to docs](darts_h_docs.md)

### `pool`

```
    } catch (const std::bad_alloc &) {
        DARTS_THROW("failed to resize pool: std::bad_alloc");
    }
```

[↑ Back to docs](darts_h_docs.md)

### `pool_`

```
public:
    AutoStack() : pool_() {}
    ~AutoStack() { clear(); }
```

[↑ Back to docs](darts_h_docs.md)

### `pop`

```
    void push_back(const T &value) { append(value); }
    void pop_back() { (*this)[--size_].~T(); }

```

[↑ Back to docs](darts_h_docs.md)

### `pop_back`

```
    void push_back(const T &value) { append(value); }
    void pop_back() { (*this)[--size_].~T(); }

```

[↑ Back to docs](darts_h_docs.md)

### `pop_count`

```
        std::size_t unit_id = id / UNIT_SIZE;
        return ranks_[unit_id] + pop_count(units_[unit_id] & (~0U >> (UNIT_SIZE - (id % UNIT_SIZE) - 1))...
```

[↑ Back to docs](darts_h_docs.md)

### `position`

```
    // Note that if `length' is 0, `key' is handled as a zero-terminated string.
    // `node_pos' specifies the start position of matching. This argu...
```

[↑ Back to docs](darts_h_docs.md)

### `positive`

```
// Darts-clone keeps values associated with keys. The type of the values is
// <value_type>. Note that the values must be positive integers because th...
```

[↑ Back to docs](darts_h_docs.md)

### `practice`

```
// <DoubleArrayUnit> is the type of double-array units and it is a wrapper of
// <id_type> in practice.
class DoubleArrayUnit {
```

[↑ Back to docs](darts_h_docs.md)

### `prefix`

```

    // commonPrefixSearch() searches for keys which match a prefix of the given
    // string. If `length' is 0, `key' is handled as a zero-terminate...
```

[↑ Back to docs](darts_h_docs.md)

### `prev`

```
public:
    DoubleArrayBuilderExtraUnit() : prev_(0), next_(0), is_fixed_(false), is_used_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `prev_`

```
public:
    DoubleArrayBuilderExtraUnit() : prev_(0), next_(0), is_fixed_(false), is_used_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `private`

```

private:
    id_type unit_;
```

[↑ Back to docs](darts_h_docs.md)

### `progress`

```

// <progress_func_type> is the type of callback functions for reporting the
// progress of building a dictionary. See also build() of <DoubleArray>.
```

[↑ Back to docs](darts_h_docs.md)

### `progress_func`

```

// <progress_func_type> is the type of callback functions for reporting the
// progress of building a dictionary. See also build() of <DoubleArray>.
```

[↑ Back to docs](darts_h_docs.md)

### `progress_func_`

```

// <progress_func_type> is the type of callback functions for reporting the
// progress of building a dictionary. See also build() of <DoubleArray>.
```

[↑ Back to docs](darts_h_docs.md)

### `progress_func_type`

```

// <progress_func_type> is the type of callback functions for reporting the
// progress of building a dictionary. See also build() of <DoubleArray>.
```

[↑ Back to docs](darts_h_docs.md)

### `ptr`

```
    // omitted. Remember that size() and total_size() returns 0 in such a case.
    void set_array(const void *ptr, std::size_t size = 0) {
        cl...
```

[↑ Back to docs](darts_h_docs.md)

### `public`

```
class DoubleArrayUnit {
public:
    DoubleArrayUnit() : unit_() {}
```

[↑ Back to docs](darts_h_docs.md)

### `push`

```

    void push_back(const T &value) { append(value); }
    void pop_back() { (*this)[--size_].~T(); }
```

[↑ Back to docs](darts_h_docs.md)

### `push_back`

```

    void push_back(const T &value) { append(value); }
    void pop_back() { (*this)[--size_].~T(); }
```

[↑ Back to docs](darts_h_docs.md)


## R

### `Remember`

```
    // used in search methods. So it works well even if the 2nd argument is 0 or
    // omitted. Remember that size() and total_size() returns 0 in su...
```

[↑ Back to docs](darts_h_docs.md)

### `rank`

```
public:
    BitVector() : units_(), ranks_(), num_ones_(0), size_(0) {}
    ~BitVector() { clear(); }
```

[↑ Back to docs](darts_h_docs.md)

### `ranks_`

```
public:
    BitVector() : units_(), ranks_(), num_ones_(0), size_(0) {}
    ~BitVector() { clear(); }
```

[↑ Back to docs](darts_h_docs.md)

### `read`

```

    // open() reads an array of units from the specified file. And if it goes
    // well, the old array will be freed and replaced with the new arra...
```

[↑ Back to docs](darts_h_docs.md)

### `reading`

```
    // from the file. `offset' specifies the number of bytes to be skipped before
    // reading an array. `size' specifies the number of bytes to be ...
```

[↑ Back to docs](darts_h_docs.md)

### `reads`

```

    // open() reads an array of units from the specified file. And if it goes
    // well, the old array will be freed and replaced with the new arra...
```

[↑ Back to docs](darts_h_docs.md)

### `receives`

```
// progress of building a dictionary. See also build() of <DoubleArray>.
// The 1st argument receives the progress value and the 2nd argument receives...
```

[↑ Back to docs](darts_h_docs.md)

### `recycle_bin_`

```
public:
    DawgBuilder() : nodes_(), units_(), labels_(), is_intersections_(), table_(), node_stack_(), recycle_bin_(), num_states_(0) {}
    ~DawgBu...
```

[↑ Back to docs](darts_h_docs.md)

### `reinterpret_cast`

```

    const T &operator[](std::size_t id) const { return *(reinterpret_cast<const T *>(&buf_[0]) + id); }
    T &operator[](std::size_t id) { return *(...
```

[↑ Back to docs](darts_h_docs.md)

### `rel_offset`

```

    id_type rel_offset = id ^ offset;
    if ((rel_offset & LOWER_MASK) && (rel_offset & UPPER_MASK)) {
```

[↑ Back to docs](darts_h_docs.md)

### `remaining`

```
// The interface section ends here. For using Darts-clone, there is no need
// to read the remaining section, which gives the implementation of
// Dar...
```

[↑ Back to docs](darts_h_docs.md)

### `removed`

```
    // used. If a compiler does a good job, codes for getting the length may be
    // removed.
    void set_result(value_type *result, value_type val...
```

[↑ Back to docs](darts_h_docs.md)

### `replaced`

```
    // open() reads an array of units from the specified file. And if it goes
    // well, the old array will be freed and replaced with the new array...
```

[↑ Back to docs](darts_h_docs.md)

### `reporting`

```

// <progress_func_type> is the type of callback functions for reporting the
// progress of building a dictionary. See also build() of <DoubleArray>.
```

[↑ Back to docs](darts_h_docs.md)

### `reprenseted`

```
    typedef T value_type;
    // A key is reprenseted by a sequence of <key_type>s. For example,
    // exactMatchSearch() takes a <const key_type *>.
```

[↑ Back to docs](darts_h_docs.md)

### `represent`

```
// <value_type>. Note that the values must be positive integers because the
// most significant bit (MSB) of each value is used to represent whether t...
```

[↑ Back to docs](darts_h_docs.md)

### `represented`

```
// most significant bit (MSB) of each value is used to represent whether the
// corresponding unit is a leaf or not. Also, the keys are represented by...
```

[↑ Back to docs](darts_h_docs.md)

### `reserve`

```

    void reserve(std::size_t size) {
        if (size > capacity_) {
```

[↑ Back to docs](darts_h_docs.md)

### `reserve_id`

```

    void reserve_id(id_type id);
    void expand_units();
```

[↑ Back to docs](darts_h_docs.md)

### `reset`

```
    }
    void reset(T *array = NULL) { AutoArray(array).swap(this); }

```

[↑ Back to docs](darts_h_docs.md)

### `resizable`

```
//
// Memory management of resizable array.
//
```

[↑ Back to docs](darts_h_docs.md)

### `resize`

```
    void clear() {
        resize(0);
        buf_.clear();
```

[↑ Back to docs](darts_h_docs.md)

### `resize_buf`

```
        if (size_ == capacity_)
            resize_buf(size_ + 1);
        new (&(*this)[size_++]) T;
```

[↑ Back to docs](darts_h_docs.md)

### `respectively`

```
    // if it exists, its value and length are set to `result'. Otherwise, the
    // value and the length of `result' are set to -1 and 0 respectively...
```

[↑ Back to docs](darts_h_docs.md)

### `result`

```
    // In searching dictionaries, the values associated with the matched keys are
    // stored into or returned as <result_type>s.
    typedef value_...
```

[↑ Back to docs](darts_h_docs.md)

### `result_pair_type`

```

    // <result_pair_type> enables applications to get the lengths of the matched
    // keys in addition to the values.
```

[↑ Back to docs](darts_h_docs.md)

### `result_type`

```
    // In searching dictionaries, the values associated with the matched keys are
    // stored into or returned as <result_type>s.
    typedef value_...
```

[↑ Back to docs](darts_h_docs.md)

### `resultant`

```
    // must not be negative. Also, if there are duplicate keys, only the first
    // pair will be stored in the resultant dictionary.
    // `progres...
```

[↑ Back to docs](darts_h_docs.md)

### `results`

```
    // a length to a <result_pair_type>. By using set_result()s, search methods
    // can return the 2 kinds of results in the same way.
    // Why t...
```

[↑ Back to docs](darts_h_docs.md)

### `return`

```

    // has_leaf() returns whether a leaf unit is immediately derived from the
    // unit (true) or not (false).
```

[↑ Back to docs](darts_h_docs.md)

### `returned`

```
    // In searching dictionaries, the values associated with the matched keys are
    // stored into or returned as <result_type>s.
    typedef value_...
```

[↑ Back to docs](darts_h_docs.md)

### `returns`

```

    // has_leaf() returns whether a leaf unit is immediately derived from the
    // unit (true) or not (false).
```

[↑ Back to docs](darts_h_docs.md)

### `rhs`

```
    explicit Exception(const char *msg = NULL) throw() : msg_(msg) {}
    Exception(const Exception &rhs) throw() : msg_(rhs.msg_) {}
    virtual ~Exc...
```

[↑ Back to docs](darts_h_docs.md)

### `root`

```

    id_type root() const { return 0; }

```

[↑ Back to docs](darts_h_docs.md)


## S

### `SEEK_END`

```
    if (size == 0) {
        if (std::fseek(file, 0, SEEK_END) != 0) {
            std::fclose(file);
```

[↑ Back to docs](darts_h_docs.md)

### `SEEK_SET`

```

    if (std::fseek(file, offset, SEEK_SET) != 0) {
        std::fclose(file);
```

[↑ Back to docs](darts_h_docs.md)

### `See`

```
// <progress_func_type> is the type of callback functions for reporting the
// progress of building a dictionary. See also build() of <DoubleArray>.
/...
```

[↑ Back to docs](darts_h_docs.md)

### `Succinct`

```
//
// Succinct bit vector.
//
```

[↑ Back to docs](darts_h_docs.md)

### `same`

```
    // a length to a <result_pair_type>. By using set_result()s, search methods
    // can return the 2 kinds of results in the same way.
    // Why t...
```

[↑ Back to docs](darts_h_docs.md)

### `save`

```
    int open(const char *file_name, const char *mode = "rb", std::size_t offset = 0, std::size_t size = 0);
    // save() writes the array of units in...
```

[↑ Back to docs](darts_h_docs.md)

### `search`

```
// by using static_cast. On the other hand, values are casted from
// <Darts::Details::value_type> to <T> in searching dictionaries.
template <typenam...
```

[↑ Back to docs](darts_h_docs.md)

### `searches`

```

    // commonPrefixSearch() searches for keys which match a prefix of the given
    // string. If `length' is 0, `key' is handled as a zero-terminate...
```

[↑ Back to docs](darts_h_docs.md)

### `searching`

```
// by using static_cast. On the other hand, values are casted from
// <Darts::Details::value_type> to <T> in searching dictionaries.
template <typenam...
```

[↑ Back to docs](darts_h_docs.md)

### `section`

```

// The interface section ends here. For using Darts-clone, there is no need
// to read the remaining section, which gives the implementation of
```

[↑ Back to docs](darts_h_docs.md)

### `see`

```
    // it will be called in build() so that the caller can check the progress of
    // dictionary construction. For details, please see the definitio...
```

[↑ Back to docs](darts_h_docs.md)

### `sequence`

```
// corresponding unit is a leaf or not. Also, the keys are represented by
// sequences of <char_type>s. <uchar_type> is the unsigned type of <char_typ...
```

[↑ Back to docs](darts_h_docs.md)

### `sequences`

```
// corresponding unit is a leaf or not. Also, the keys are represented by
// sequences of <char_type>s. <uchar_type> is the unsigned type of <char_typ...
```

[↑ Back to docs](darts_h_docs.md)

### `set`

```
    id_type label() const { return unit_ & ((1U << 31) | 0xFF); }
    // offset() returns the offset from the unit to its derived units.
    id_type o...
```

[↑ Back to docs](darts_h_docs.md)

### `set_array`

```

    // set_array() calls clear() in order to free memory allocated to the old
    // array and then sets a new array. This function is useful to set ...
```

[↑ Back to docs](darts_h_docs.md)

### `set_child`

```

    void set_child(id_type child) { child_ = child; }
    void set_sibling(id_type sibling) { sibling_ = sibling; }
```

[↑ Back to docs](darts_h_docs.md)

### `set_has_leaf`

```

    void set_has_leaf(bool has_leaf) {
        if (has_leaf) {
```

[↑ Back to docs](darts_h_docs.md)

### `set_has_sibling`

```
    void set_is_state(bool is_state) { is_state_ = is_state; }
    void set_has_sibling(bool has_sibling) { has_sibling_ = has_sibling; }

```

[↑ Back to docs](darts_h_docs.md)

### `set_is_fixed`

```
    void set_next(id_type next) { next_ = next; }
    void set_is_fixed(bool is_fixed) { is_fixed_ = is_fixed; }
    void set_is_used(bool is_used) { ...
```

[↑ Back to docs](darts_h_docs.md)

### `set_is_state`

```
    void set_label(uchar_type label) { label_ = label; }
    void set_is_state(bool is_state) { is_state_ = is_state; }
    void set_has_sibling(bool ...
```

[↑ Back to docs](darts_h_docs.md)

### `set_is_used`

```
    void set_is_fixed(bool is_fixed) { is_fixed_ = is_fixed; }
    void set_is_used(bool is_used) { is_used_ = is_used; }

```

[↑ Back to docs](darts_h_docs.md)

### `set_label`

```
    void set_value(value_type value) { child_ = value; }
    void set_label(uchar_type label) { label_ = label; }
    void set_is_state(bool is_state)...
```

[↑ Back to docs](darts_h_docs.md)

### `set_next`

```
    void set_prev(id_type prev) { prev_ = prev; }
    void set_next(id_type next) { next_ = next; }
    void set_is_fixed(bool is_fixed) { is_fixed_ =...
```

[↑ Back to docs](darts_h_docs.md)

### `set_offset`

```
    void set_label(uchar_type label) { unit_ = (unit_ & ~0xFFU) | label; }
    void set_offset(id_type offset) {
        if (offset >= 1U << 29) {
```

[↑ Back to docs](darts_h_docs.md)

### `set_prev`

```

    void set_prev(id_type prev) { prev_ = prev; }
    void set_next(id_type next) { next_ = next; }
```

[↑ Back to docs](darts_h_docs.md)

### `set_result`

```

    // <DoubleArrayImpl> has 2 kinds of set_result()s. The 1st set_result() is to
    // set a value to a <value_type>. The 2nd set_result() is to se...
```

[↑ Back to docs](darts_h_docs.md)

### `set_sibling`

```
    void set_child(id_type child) { child_ = child; }
    void set_sibling(id_type sibling) { sibling_ = sibling; }
    void set_value(value_type valu...
```

[↑ Back to docs](darts_h_docs.md)

### `set_value`

```
    void set_sibling(id_type sibling) { sibling_ = sibling; }
    void set_value(value_type value) { child_ = value; }
    void set_label(uchar_type l...
```

[↑ Back to docs](darts_h_docs.md)

### `sets`

```
    // set_array() calls clear() in order to free memory allocated to the old
    // array and then sets a new array. This function is useful to set a...
```

[↑ Back to docs](darts_h_docs.md)

### `should`

```
// <DoubleArrayImpl> is the interface of Darts-clone. Note that other
// classes should not be accessed from outside.
//
```

[↑ Back to docs](darts_h_docs.md)

### `show`

```
// The 1st argument receives the progress value and the 2nd argument receives
// the maximum progress value. A usage example is to show the progress
/...
```

[↑ Back to docs](darts_h_docs.md)

### `sibling`

```
public:
    DawgNode() : child_(0), sibling_(0), label_('\0'), is_state_(false), has_sibling_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `sibling_`

```
public:
    DawgNode() : child_(0), sibling_(0), label_('\0'), is_state_(false), has_sibling_(false) {}

```

[↑ Back to docs](darts_h_docs.md)

### `significant`

```
// <value_type>. Note that the values must be positive integers because the
// most significant bit (MSB) of each value is used to represent whether t...
```

[↑ Back to docs](darts_h_docs.md)

### `size`

```
// percentage, 100.0 * (the 1st argument) / (the 2nd argument).
typedef int (*progress_func_type)(std::size_t, std::size_t);

```

[↑ Back to docs](darts_h_docs.md)

### `size_`

```
// percentage, 100.0 * (the 1st argument) / (the 2nd argument).
typedef int (*progress_func_type)(std::size_t, std::size_t);

```

[↑ Back to docs](darts_h_docs.md)

### `size_ptr`

```
    void build(const Keyset<T> &keyset);
    void copy(std::size_t *size_ptr, DoubleArrayUnit **buf_ptr) const;

```

[↑ Back to docs](darts_h_docs.md)

### `size_t`

```
// percentage, 100.0 * (the 1st argument) / (the 2nd argument).
typedef int (*progress_func_type)(std::size_t, std::size_t);

```

[↑ Back to docs](darts_h_docs.md)

### `sizeof`

```
    // unit_size() returns the size of each unit. The size must be 4 bytes.
    std::size_t unit_size() const { return sizeof(unit_type); }
    // siz...
```

[↑ Back to docs](darts_h_docs.md)

### `skipped`

```
    // well, the old array will be freed and replaced with the new array read
    // from the file. `offset' specifies the number of bytes to be skipp...
```

[↑ Back to docs](darts_h_docs.md)

### `spaces`

```
    // there are more than `max_num_results' matches. If you want to get all the
    // results, allocate more spaces and call commonPrefixSearch() ag...
```

[↑ Back to docs](darts_h_docs.md)

### `specified`

```

    // open() reads an array of units from the specified file. And if it goes
    // well, the old array will be freed and replaced with the new arra...
```

[↑ Back to docs](darts_h_docs.md)

### `specifies`

```
    // well, the old array will be freed and replaced with the new array read
    // from the file. `offset' specifies the number of bytes to be skipp...
```

[↑ Back to docs](darts_h_docs.md)

### `src`

```
    if (size_ > 0) {
        T *src = reinterpret_cast<T *>(&buf_[0]);
        T *dest = reinterpret_cast<T *>(&buf[0]);
```

[↑ Back to docs](darts_h_docs.md)

### `src_num_blocks`

```
    id_type src_num_units = units_.size();
    id_type src_num_blocks = num_blocks();

```

[↑ Back to docs](darts_h_docs.md)

### `src_num_units`

```
inline void DoubleArrayBuilder::expand_units() {
    id_type src_num_units = units_.size();
    id_type src_num_blocks = num_blocks();
```

[↑ Back to docs](darts_h_docs.md)

### `stack`

```
//
// Memory management of stack.
//
```

[↑ Back to docs](darts_h_docs.md)

### `start`

```

// DARTS_THROW() throws a <Darts::Exception> whose message starts with the
// file name and the line number. For example, DARTS_THROW("error message"...
```

[↑ Back to docs](darts_h_docs.md)

### `starts`

```

// DARTS_THROW() throws a <Darts::Exception> whose message starts with the
// file name and the line number. For example, DARTS_THROW("error message"...
```

[↑ Back to docs](darts_h_docs.md)


## T

### `T`

```
#ifndef DARTS_H_
#define DARTS_H_
```

[↑ Back to docs](darts_h_docs.md)

### `That`

```
    // accept state. When a nonnegative value is returned, it is the value
    // associated with the final accept state. That is, traverse() returns ...
```

[↑ Back to docs](darts_h_docs.md)

### `The`

```
// line 123 of "darts.h" throws a <Darts::Exception> which has a pointer to
// "darts.h:123: exception: error message". The message is available by us...
```

[↑ Back to docs](darts_h_docs.md)

### `There`

```

        // There must not be the same unit.
    }
```

[↑ Back to docs](darts_h_docs.md)

### `This`

```

// This header assumes that <int> and <unsigned int> are 32-bit integer types.
//
```

[↑ Back to docs](darts_h_docs.md)


## U

### `U`

```

// The main structure of Darts-clone is an array of <DoubleArrayUnit>s, and the
// unit type is actually a wrapper of <id_type>.
```

[↑ Back to docs](darts_h_docs.md)

### `UNIT_SIZE`

```

    bool operator[](std::size_t id) const { return (units_[id / UNIT_SIZE] >> (id % UNIT_SIZE) & 1) == 1; }

```

[↑ Back to docs](darts_h_docs.md)

### `UPPER_MASK`

```

    enum { UPPER_MASK = 0xFF << 21 };
    enum { LOWER_MASK = 0xFF };
```

[↑ Back to docs](darts_h_docs.md)

### `Unit`

```

// The main structure of Darts-clone is an array of <DoubleArrayUnit>s, and the
// unit type is actually a wrapper of <id_type>.
```

[↑ Back to docs](darts_h_docs.md)


## W

### `When`

```
    // -1 or a nonnegative value, -1 indicates that the final state was not an
    // accept state. When a nonnegative value is returned, it is the va...
```

[↑ Back to docs](darts_h_docs.md)

### `Why`

```
    // can return the 2 kinds of results in the same way.
    // Why the set_result()s are non-static? It is for compatibility.
    //
```

[↑ Back to docs](darts_h_docs.md)

### `Word`

```
    // build() uses another construction algorithm if `values' is not NULL. In
    // this case, Darts-clone uses a Directed Acyclic Word Graph (DAWG)...
```

[↑ Back to docs](darts_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
