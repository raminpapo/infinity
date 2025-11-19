# Keywords Index: search_parser.h

**Source:** `src/parser/search_parser.h`
**Total Keywords:** 500

---


## A

### `AND`

```
        END = 0,
        AND = 3,
        OR = 4,
```

[↑ Back to docs](search_parser_h_docs.md)

### `ANY`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](search_parser_h_docs.md)

### `Accessor`

```

    /// Accessor to a built \a T.
    template <typename T>
```

[↑ Back to docs](search_parser_h_docs.md)

### `Akim`

```

// C++ LALR(1) parser skeleton written by Akim Demaille.

```

[↑ Back to docs](search_parser_h_docs.md)

### `Alias`

```
    {
      /// Alias to Base.
      typedef Base super_type;
```

[↑ Back to docs](search_parser_h_docs.md)

### `Alternatively`

```
// parser generator using the skeleton or a modified version thereof
// as a parser skeleton.  Alternatively, if you modify or redistribute
// the par...
```

[↑ Back to docs](search_parser_h_docs.md)

### `Assignment`

```
#if YY_CPLUSPLUS < 201103L
      /// Assignment operator.
      basic_symbol& operator= (const basic_symbol& that);
```

[↑ Back to docs](search_parser_h_docs.md)

### `able`

```

/* Suppress unused-variable warnings by "using" E.  */
#if ! defined lint || defined __GNUC__
```

[↑ Back to docs](search_parser_h_docs.md)

### `abort`

```
# include <cassert>
# include <cstdlib> // std::abort
# include <iostream>
```

[↑ Back to docs](search_parser_h_docs.md)

### `about`

```
#if defined __GNUC__ && ! defined __ICC && 407 <= __GNUC__ * 100 + __GNUC_MINOR__
/* Suppress an incorrect diagnostic about yylval being uninitialized...
```

[↑ Back to docs](search_parser_h_docs.md)

### `access`

```

    /// Const accessor to a built \a T (for %printer).
    template <typename T>
```

[↑ Back to docs](search_parser_h_docs.md)

### `accessing`

```

    // YYSTOS[STATE-NUM] -- The (internal number of the) accessing
    // symbol of state STATE-NUM.
```

[↑ Back to docs](search_parser_h_docs.md)

### `accessor`

```

    /// Const accessor to a built \a T (for %printer).
    template <typename T>
```

[↑ Back to docs](search_parser_h_docs.md)

### `actions`

```

    /// Syntax errors thrown from user actions.
    struct syntax_error : std::runtime_error
```

[↑ Back to docs](search_parser_h_docs.md)

### `actual`

```
    ///
    /// Both variants must be built beforehand, because swapping the actual
    /// data requires reading it (with as()), and this is not poss...
```

[↑ Back to docs](search_parser_h_docs.md)

### `added`

```

// This special exception was added by the Free Software Foundation in
// version 2.2 of Bison.
```

[↑ Back to docs](search_parser_h_docs.md)

### `ahead`

```
    /// \param yystate   the state where the error occurred.
    /// \param yyla      the lookahead token.
    virtual std::string yysyntax_error_ (st...
```

[↑ Back to docs](search_parser_h_docs.md)

### `alias`

```

    /// Parse.  An alias for parse ().
    /// \returns  0 iff parsing succeeded.
```

[↑ Back to docs](search_parser_h_docs.md)

### `alignment`

```
    {
      /// Strongest alignment constraints.
      long double yyalign_me;
```

[↑ Back to docs](search_parser_h_docs.md)

### `all`

```
// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
// under te...
```

[↑ Back to docs](search_parser_h_docs.md)

### `allowed`

```

    /// Destruction, allowed only if empty.
    ~semantic_type () YY_NOEXCEPT
```

[↑ Back to docs](search_parser_h_docs.md)

### `along`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_h_docs.md)

### `and`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_h_docs.md)

### `any`

```
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.

```

[↑ Back to docs](search_parser_h_docs.md)

### `are`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](search_parser_h_docs.md)

### `arguments`

```

    // User arguments.
    SearchScanner &scanner;
```

[↑ Back to docs](search_parser_h_docs.md)

### `assert`

```

# include <cassert>
# include <cstdlib> // std::abort
```

[↑ Back to docs](search_parser_h_docs.md)

### `associated`

```

    /// \brief Reclaim the memory associated to a symbol.
    /// \param yymsg     Why this token is reclaimed.
```

[↑ Back to docs](search_parser_h_docs.md)

### `auxiliary`

```

    /// An auxiliary type to compute the largest semantic type.
    union union_type
```

[↑ Back to docs](search_parser_h_docs.md)

### `available`

```
  /// Sort of a variant, but does not keep track of the nature
  /// of the stored data, since that knowledge is available
  /// via the current parse...
```

[↑ Back to docs](search_parser_h_docs.md)


## B

### `Base`

```
    ///
    /// Expects its Base type to provide access to the symbol type
    /// via type_get ().
```

[↑ Back to docs](search_parser_h_docs.md)

### `Bison`

```
// A Bison parser, made by GNU Bison 3.5.1.

```

[↑ Back to docs](search_parser_h_docs.md)

### `Both`

```
    ///
    /// Both variants must be built beforehand, because swapping the actual
    /// data requires reading it (with as()), and this is not poss...
```

[↑ Back to docs](search_parser_h_docs.md)

### `Bottom`

```

      /// Bottom of the stack.
      const_iterator
```

[↑ Back to docs](search_parser_h_docs.md)

### `Build`

```

    /// Build a parser object.
    SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_field_yya...
```

[↑ Back to docs](search_parser_h_docs.md)

### `based`

```

    /// Type access provider for token (enum) based symbols.
    struct by_type
```

[↑ Back to docs](search_parser_h_docs.md)

### `basic_filter`

```
      // term
      // basic_filter_boost
      // basic_filter
```

[↑ Back to docs](search_parser_h_docs.md)

### `basic_filter_boost`

```
      // term
      // basic_filter_boost
      // basic_filter
```

[↑ Back to docs](search_parser_h_docs.md)

### `basic_symbol`

```
    template <typename Base>
    struct basic_symbol : Base
    {
```

[↑ Back to docs](search_parser_h_docs.md)

### `because`

```
    ///
    /// Both variants must be built beforehand, because swapping the actual
    /// data requires reading it (with as()), and this is not poss...
```

[↑ Back to docs](search_parser_h_docs.md)

### `beforehand`

```
    ///
    /// Both variants must be built beforehand, because swapping the actual
    /// data requires reading it (with as()), and this is not poss...
```

[↑ Back to docs](search_parser_h_docs.md)

### `begin`

```
      const_iterator
      begin () const YY_NOEXCEPT
      {
```

[↑ Back to docs](search_parser_h_docs.md)

### `being`

```
#if defined __GNUC__ && ! defined __ICC && 407 <= __GNUC__ * 100 + __GNUC_MINOR__
/* Suppress an incorrect diagnostic about yylval being uninitialized...
```

[↑ Back to docs](search_parser_h_docs.md)

### `between`

```
    /// should not be the variant's responsibility.
    /// Swapping between built and (possibly) non-built is done with
    /// self_type::move ().
```

[↑ Back to docs](search_parser_h_docs.md)

### `blind`

```
  private:
    /// Prohibit blind copies.
    self_type& operator= (const self_type&);
```

[↑ Back to docs](search_parser_h_docs.md)

### `blocks`

```
# define YY_YY_SEARCH_PARSER_H_INCLUDED
// "%code requires" blocks.
#line 18 "search_parser.y"
```

[↑ Back to docs](search_parser_h_docs.md)

### `bool`

```
            InfString() = default;
            InfString(std::string text, bool from_quoted) : text_{std::move(text)}, from_quoted_{from_quoted} {}
  ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `break`

```
       default:
          break;
        }
```

[↑ Back to docs](search_parser_h_docs.md)

### `brief`

```

    /// \brief Display a symbol type, value and location.
    /// \param yyo    The output stream.
```

[↑ Back to docs](search_parser_h_docs.md)

### `buffer`

```
#ifndef YYSTYPE
  /// A buffer to store and retrieve objects.
  ///
```

[↑ Back to docs](search_parser_h_docs.md)

### `build`

```
    T&
    build ()
    {
```

[↑ Back to docs](search_parser_h_docs.md)

### `built`

```

    /// Accessor to a built \a T.
    template <typename T>
```

[↑ Back to docs](search_parser_h_docs.md)

### `but`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_h_docs.md)

### `by_state`

```
    /// Type access provider for state based symbols.
    struct by_state
    {
```

[↑ Back to docs](search_parser_h_docs.md)

### `by_type`

```
    /// Type access provider for token (enum) based symbols.
    struct by_type
    {
```

[↑ Back to docs](search_parser_h_docs.md)


## C

### `CARAT`

```

      // CARAT
      char dummy2[sizeof (float)];
```

[↑ Back to docs](search_parser_h_docs.md)

### `Close`

```
      ///
      /// Close to move-semantics.
      void
```

[↑ Back to docs](search_parser_h_docs.md)

### `Compute`

```

    /// Compute post-reduction state.
    /// \param yystate   the current state
```

[↑ Back to docs](search_parser_h_docs.md)

### `Const`

```

    /// Construct and fill.
    template <typename T>
```

[↑ Back to docs](search_parser_h_docs.md)

### `Constants`

```

    /// Constants.
    enum
```

[↑ Back to docs](search_parser_h_docs.md)

### `Construct`

```

    /// Construct and fill.
    template <typename T>
```

[↑ Back to docs](search_parser_h_docs.md)

### `Constructor`

```

      /// Constructor for valueless symbols, and symbols from each type.
#if 201103L <= YY_CPLUSPLUS
```

[↑ Back to docs](search_parser_h_docs.md)

### `Convert`

```

    /// Convert a scanner token number \a t to a symbol number.
    /// In theory \a t should be a token_type, but character literals
```

[↑ Back to docs](search_parser_h_docs.md)

### `Copy`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](search_parser_h_docs.md)

### `Copyright`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](search_parser_h_docs.md)

### `can`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_h_docs.md)

### `case`

```
    {
      case 11: // STRING
        value.template destroy< InfString > ();
```

[↑ Back to docs](search_parser_h_docs.md)

### `cassert`

```

# include <cassert>
# include <cstdlib> // std::abort
```

[↑ Back to docs](search_parser_h_docs.md)

### `cast`

```
    _Pragma ("GCC diagnostic push")                            \
    _Pragma ("GCC diagnostic ignored \"-Wuseless-cast\"")
# define YY_IGNORE_USELESS_...
```

[↑ Back to docs](search_parser_h_docs.md)

### `cause`

```
// the parser skeleton itself, you may (at your option) remove this
// special exception, which will cause the skeleton and the resulting
// Bison out...
```

[↑ Back to docs](search_parser_h_docs.md)

### `char`

```
      // STRING
      char dummy1[sizeof (InfString)];

```

[↑ Back to docs](search_parser_h_docs.md)

### `character`

```
    /// Convert a scanner token number \a t to a symbol number.
    /// In theory \a t should be a token_type, but character literals
    /// are vali...
```

[↑ Back to docs](search_parser_h_docs.md)

### `check`

```
    /// Whether the given \c yypact_ value indicates a defaulted state.
    /// \param yyvalue   the value to check
    static bool yy_pact_value_is_d...
```

[↑ Back to docs](search_parser_h_docs.md)

### `choice`

```
// part or all of the Bison parser skeleton and distribute that work
// under terms of your choice, so long as that work isn't itself a
// parser gene...
```

[↑ Back to docs](search_parser_h_docs.md)

### `class`

```
 ** \file search_parser.h
 ** Define the infinity::parser class.
 */
```

[↑ Back to docs](search_parser_h_docs.md)

### `clause`

```
      // query
      // clause
      // term
```

[↑ Back to docs](search_parser_h_docs.md)

### `clear`

```
      {
        clear ();
      }
```

[↑ Back to docs](search_parser_h_docs.md)

### `code`

```
# define YY_YY_SEARCH_PARSER_H_INCLUDED
// "%code requires" blocks.
#line 18 "search_parser.y"
```

[↑ Back to docs](search_parser_h_docs.md)

### `complete`

```

    // Import modules to get complete type definitions
    import infinity_core;
```

[↑ Back to docs](search_parser_h_docs.md)

### `compute`

```

    /// An auxiliary type to compute the largest semantic type.
    union union_type
```

[↑ Back to docs](search_parser_h_docs.md)

### `const`

```
        public:
            // Bison requires default constructor for inplace new
            InfString() = default;
```

[↑ Back to docs](search_parser_h_docs.md)

### `const_iterator`

```
      typedef typename S::reverse_iterator iterator;
      typedef typename S::const_reverse_iterator const_iterator;
      typedef typename S::size_t...
```

[↑ Back to docs](search_parser_h_docs.md)

### `const_reverse_iterator`

```
      typedef typename S::reverse_iterator iterator;
      typedef typename S::const_reverse_iterator const_iterator;
      typedef typename S::size_t...
```

[↑ Back to docs](search_parser_h_docs.md)

### `constexpr`

```

// Support constexpr when possible.
#if 201703 <= YY_CPLUSPLUS
```

[↑ Back to docs](search_parser_h_docs.md)

### `constraints`

```
    {
      /// Strongest alignment constraints.
      long double yyalign_me;
```

[↑ Back to docs](search_parser_h_docs.md)

### `construction`

```

    /// Empty construction.
    semantic_type () YY_NOEXCEPT
```

[↑ Back to docs](search_parser_h_docs.md)

### `constructor`

```
        public:
            // Bison requires default constructor for inplace new
            InfString() = default;
```

[↑ Back to docs](search_parser_h_docs.md)

### `container`

```
      stack& operator= (const stack&);
      /// The wrapped container.
      S seq_;
```

[↑ Back to docs](search_parser_h_docs.md)

### `contains`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](search_parser_h_docs.md)

### `content`

```

    /// Swap the content with \a that, of same type.
    ///
```

[↑ Back to docs](search_parser_h_docs.md)

### `contents`

```

      /// Destroy contents, and record that is empty.
      void clear ()
```

[↑ Back to docs](search_parser_h_docs.md)

### `copies`

```
  private:
    /// Prohibit blind copies.
    self_type& operator= (const self_type&);
```

[↑ Back to docs](search_parser_h_docs.md)

### `copy`

```

// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.
```

[↑ Back to docs](search_parser_h_docs.md)

### `copyable`

```
  private:
    /// This class is not copyable.
    SearchParser (const SearchParser&);
```

[↑ Back to docs](search_parser_h_docs.md)

### `corresponding`

```

      /// The (internal) type number (corresponding to \a type).
      /// \a empty when empty.
```

[↑ Back to docs](search_parser_h_docs.md)

### `create`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](search_parser_h_docs.md)

### `cstdlib`

```
# include <cassert>
# include <cstdlib> // std::abort
# include <iostream>
```

[↑ Back to docs](search_parser_h_docs.md)

### `current`

```
  /// of the stored data, since that knowledge is available
  /// via the current parser state.
  class semantic_type
```

[↑ Back to docs](search_parser_h_docs.md)


## D

### `Debug`

```

/* Debug traces.  */
#ifndef YYDEBUG
```

[↑ Back to docs](search_parser_h_docs.md)

### `Debugging`

```

    /// Debugging level.
    int yydebug_;
```

[↑ Back to docs](search_parser_h_docs.md)

### `Default`

```

      /// Default constructor.
      basic_symbol ()
```

[↑ Back to docs](search_parser_h_docs.md)

### `Define`

```
 ** \file search_parser.h
 ** Define the infinity::parser class.
 */
```

[↑ Back to docs](search_parser_h_docs.md)

### `Demaille`

```

// C++ LALR(1) parser skeleton written by Akim Demaille.

```

[↑ Back to docs](search_parser_h_docs.md)

### `Destroy`

```
    ///
    /// Destroys \a that.
    template <typename T>
```

[↑ Back to docs](search_parser_h_docs.md)

### `Destroys`

```
    ///
    /// Destroys \a that.
    template <typename T>
```

[↑ Back to docs](search_parser_h_docs.md)

### `Destruction`

```

    /// Destruction, allowed only if empty.
    ~semantic_type () YY_NOEXCEPT
```

[↑ Back to docs](search_parser_h_docs.md)

### `Destructive`

```

      /// Destructive move, \a s is emptied into this.
      void move (basic_symbol& s);
```

[↑ Back to docs](search_parser_h_docs.md)

### `Display`

```

    /// \brief Display a symbol type, value and location.
    /// \param yyo    The output stream.
```

[↑ Back to docs](search_parser_h_docs.md)

### `data`

```
  /// Sort of a variant, but does not keep track of the nature
  /// of the stored data, since that knowledge is available
  /// via the current parse...
```

[↑ Back to docs](search_parser_h_docs.md)

### `debug`

```
#if YYDEBUG
    /// The current debugging stream.
    std::ostream& debug_stream () const YY_ATTRIBUTE_PURE;
```

[↑ Back to docs](search_parser_h_docs.md)

### `debug_level`

```
    /// Type for debugging levels.
    typedef int debug_level_type;
    /// The current debugging level.
```

[↑ Back to docs](search_parser_h_docs.md)

### `debug_level_type`

```
    /// Type for debugging levels.
    typedef int debug_level_type;
    /// The current debugging level.
```

[↑ Back to docs](search_parser_h_docs.md)

### `debug_stream`

```
    /// The current debugging stream.
    std::ostream& debug_stream () const YY_ATTRIBUTE_PURE;
    /// Set the current debugging stream.
```

[↑ Back to docs](search_parser_h_docs.md)

### `debugging`

```
#if YYDEBUG
    /// The current debugging stream.
    std::ostream& debug_stream () const YY_ATTRIBUTE_PURE;
```

[↑ Back to docs](search_parser_h_docs.md)

### `declaration`

```
    namespace infinity {
        // Forward declaration for SearchScanner (defined in .h file)
        class SearchScanner;
```

[↑ Back to docs](search_parser_h_docs.md)

### `default`

```
        public:
            // Bison requires default constructor for inplace new
            InfString() = default;
```

[↑ Back to docs](search_parser_h_docs.md)

### `default_field`

```
    /// Build a parser object.
    SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_field_yyar...
```

[↑ Back to docs](search_parser_h_docs.md)

### `default_field_yyarg`

```
    /// Build a parser object.
    SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_field_yyar...
```

[↑ Back to docs](search_parser_h_docs.md)

### `defaulted`

```

    /// Whether the given \c yypact_ value indicates a defaulted state.
    /// \param yyvalue   the value to check
```

[↑ Back to docs](search_parser_h_docs.md)

### `define`

```
#ifndef YY_YY_SEARCH_PARSER_H_INCLUDED
# define YY_YY_SEARCH_PARSER_H_INCLUDED
// "%code requires" blocks.
```

[↑ Back to docs](search_parser_h_docs.md)

### `defined`

```
    namespace infinity {
        // Forward declaration for SearchScanner (defined in .h file)
        class SearchScanner;
```

[↑ Back to docs](search_parser_h_docs.md)

### `definitions`

```

    // Import modules to get complete type definitions
    import infinity_core;
```

[↑ Back to docs](search_parser_h_docs.md)

### `denote`

```

    /// The symbol type number to denote an empty symbol.
    enum { empty_symbol = -2 };
```

[↑ Back to docs](search_parser_h_docs.md)

### `derives`

```

    // YYR1[YYN] -- Symbol number of symbol that rule YYN derives.
    static const signed char yyr1_[];
```

[↑ Back to docs](search_parser_h_docs.md)

### `describing`

```
    // Tables.
    // YYPACT[STATE-NUM] -- Index in YYTABLE of the portion describing
    // STATE-NUM.
```

[↑ Back to docs](search_parser_h_docs.md)

### `description`

```
    /// \param loc    where the syntax error is found.
    /// \param msg    a description of the syntax error.
    virtual void error (const location...
```

[↑ Back to docs](search_parser_h_docs.md)

### `destroy`

```
# endif
      that.destroy<T> ();
    }
```

[↑ Back to docs](search_parser_h_docs.md)

### `destructor`

```
      {
        // User destructor.
        symbol_number_type yytype = this->type_get ();
```

[↑ Back to docs](search_parser_h_docs.md)

### `details`

```
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Public License for more details.

```

[↑ Back to docs](search_parser_h_docs.md)

### `diagnostic`

```
#if defined __GNUC__ && ! defined __ICC && 407 <= __GNUC__ * 100 + __GNUC_MINOR__
/* Suppress an incorrect diagnostic about yylval being uninitialized...
```

[↑ Back to docs](search_parser_h_docs.md)

### `display`

```
    /// Push a new state on the stack.
    /// \param m    a debug message to display
    ///             if null, no trace is output.
```

[↑ Back to docs](search_parser_h_docs.md)

### `distribute`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_h_docs.md)

### `distributed`

```

// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
```

[↑ Back to docs](search_parser_h_docs.md)

### `does`

```
  ///
  /// Sort of a variant, but does not keep track of the nature
  /// of the stored data, since that knowledge is available
```

[↑ Back to docs](search_parser_h_docs.md)

### `done`

```
    /// should not be the variant's responsibility.
    /// Swapping between built and (possibly) non-built is done with
    /// self_type::move ().
```

[↑ Back to docs](search_parser_h_docs.md)

### `double`

```
      /// Strongest alignment constraints.
      long double yyalign_me;
      /// A buffer large enough to store any of the semantic values.
```

[↑ Back to docs](search_parser_h_docs.md)

### `downwards`

```

      /// Iterator on top of the stack (going downwards).
      const_iterator
```

[↑ Back to docs](search_parser_h_docs.md)

### `driver`

```
    /// Build a parser object.
    SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_field_yyar...
```

[↑ Back to docs](search_parser_h_docs.md)

### `driver_yyarg`

```
    /// Build a parser object.
    SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_field_yyar...
```

[↑ Back to docs](search_parser_h_docs.md)

### `dummy1`

```
      // STRING
      char dummy1[sizeof (InfString)];

```

[↑ Back to docs](search_parser_h_docs.md)

### `dummy2`

```
      // CARAT
      char dummy2[sizeof (float)];

```

[↑ Back to docs](search_parser_h_docs.md)

### `dummy3`

```
      // basic_filter
      char dummy3[sizeof (std::unique_ptr<QueryNode>)];

```

[↑ Back to docs](search_parser_h_docs.md)

### `dummy4`

```
      // TILDE
      char dummy4[sizeof (unsigned long)];
    };
```

[↑ Back to docs](search_parser_h_docs.md)

### `dynamic`

```
    /// data requires reading it (with as()), and this is not possible on
    /// unconstructed variants: it would require some dynamic testing, which...
```

[↑ Back to docs](search_parser_h_docs.md)


## E

### `END`

```
    _Pragma ("GCC diagnostic ignored \"-Wmaybe-uninitialized\"")
# define YY_IGNORE_MAYBE_UNINITIALIZED_END      \
    _Pragma ("GCC diagnostic pop")
```

[↑ Back to docs](search_parser_h_docs.md)

### `Empty`

```

    /// Empty construction.
    semantic_type () YY_NOEXCEPT
```

[↑ Back to docs](search_parser_h_docs.md)

### `Expects`

```
    ///
    /// Expects its Base type to provide access to the symbol type
    /// via type_get ().
```

[↑ Back to docs](search_parser_h_docs.md)

### `External`

```

    /// (External) token type, as returned by yylex.
    typedef token::yytokentype token_type;
```

[↑ Back to docs](search_parser_h_docs.md)

### `each`

```

      /// Constructor for valueless symbols, and symbols from each type.
#if 201103L <= YY_CPLUSPLUS
```

[↑ Back to docs](search_parser_h_docs.md)

### `either`

```
// it under the terms of the GNU General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at yo...
```

[↑ Back to docs](search_parser_h_docs.md)

### `element`

```

    /// "Internal" symbol: element of the stack.
    struct stack_symbol_type : basic_symbol<by_state>
```

[↑ Back to docs](search_parser_h_docs.md)

### `elements`

```

      /// Pop elements from the stack.
      void
```

[↑ Back to docs](search_parser_h_docs.md)

### `else`

```
# define YY_CPLUSPLUS __cplusplus
#else
# define YY_CPLUSPLUS 199711L
```

[↑ Back to docs](search_parser_h_docs.md)

### `emplace`

```
    T&
    emplace (U&&... u)
    {
```

[↑ Back to docs](search_parser_h_docs.md)

### `emptied`

```

      /// Destructive move, \a s is emptied into this.
      void move (basic_symbol& s);
```

[↑ Back to docs](search_parser_h_docs.md)

### `empty`

```
#else
# define YYUSE(E) /* empty */
#endif
```

[↑ Back to docs](search_parser_h_docs.md)

### `empty_state`

```
      /// We use the initial state, as it does not have a value.
      enum { empty_state = 0 };

```

[↑ Back to docs](search_parser_h_docs.md)

### `empty_symbol`

```
    /// The symbol type number to denote an empty symbol.
    enum { empty_symbol = -2 };

```

[↑ Back to docs](search_parser_h_docs.md)

### `end`

```
# define YY_CPLUSPLUS 199711L
#endif

```

[↑ Back to docs](search_parser_h_docs.md)

### `endif`

```
# define YY_CPLUSPLUS 199711L
#endif

```

[↑ Back to docs](search_parser_h_docs.md)

### `enough`

```
      long double yyalign_me;
      /// A buffer large enough to store any of the semantic values.
      char yyraw[size];
```

[↑ Back to docs](search_parser_h_docs.md)

### `enum`

```
    /// The size of the largest semantic type.
    enum { size = sizeof (union_type) };

```

[↑ Back to docs](search_parser_h_docs.md)

### `err`

```

    /// Syntax errors thrown from user actions.
    struct syntax_error : std::runtime_error
```

[↑ Back to docs](search_parser_h_docs.md)

### `error`

```

    /// Syntax errors thrown from user actions.
    struct syntax_error : std::runtime_error
```

[↑ Back to docs](search_parser_h_docs.md)

### `errors`

```

    /// Syntax errors thrown from user actions.
    struct syntax_error : std::runtime_error
```

[↑ Back to docs](search_parser_h_docs.md)

### `especially`

```

// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.
```

[↑ Back to docs](search_parser_h_docs.md)

### `even`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](search_parser_h_docs.md)

### `exception`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](search_parser_h_docs.md)

### `external`

```

      /// Constructor from (external) token numbers.
      by_type (kind_type t);
```

[↑ Back to docs](search_parser_h_docs.md)


## F

### `FITNESS`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `FOR`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `For`

```
    namespace infinity {
        // Forward declaration for SearchScanner (defined in .h file)
        class SearchScanner;
```

[↑ Back to docs](search_parser_h_docs.md)

### `Forward`

```
    namespace infinity {
        // Forward declaration for SearchScanner (defined in .h file)
        class SearchScanner;
```

[↑ Back to docs](search_parser_h_docs.md)

### `Foundation`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](search_parser_h_docs.md)

### `Free`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](search_parser_h_docs.md)

### `file`

```
// special exception, which will cause the skeleton and the resulting
// Bison output files to be licensed under the GNU General Public
// License wit...
```

[↑ Back to docs](search_parser_h_docs.md)

### `files`

```
// special exception, which will cause the skeleton and the resulting
// Bison output files to be licensed under the GNU General Public
// License wit...
```

[↑ Back to docs](search_parser_h_docs.md)

### `fill`

```

    /// Construct and fill.
    template <typename T>
```

[↑ Back to docs](search_parser_h_docs.md)

### `float`

```
      // CARAT
      char dummy2[sizeof (float)];

```

[↑ Back to docs](search_parser_h_docs.md)

### `for`

```

// Skeleton interface for Bison LALR(1) parsers in C++

```

[↑ Back to docs](search_parser_h_docs.md)

### `form`

```
    // YYDEFACT[STATE-NUM] -- Default reduction number in state STATE-NUM.
    // Performed when YYTABLE does not specify something else to do.  Zero
...
```

[↑ Back to docs](search_parser_h_docs.md)

### `forward`

```
      yytypeid_ = & typeid (T);
      return *new (yyas_<T> ()) T (std::forward <U>(u)...);
    }
```

[↑ Back to docs](search_parser_h_docs.md)

### `found`

```
    /// Report a syntax error.
    /// \param loc    where the syntax error is found.
    /// \param msg    a description of the syntax error.
```

[↑ Back to docs](search_parser_h_docs.md)

### `free`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_h_docs.md)

### `from`

```
            InfString() = default;
            InfString(std::string text, bool from_quoted) : text_{std::move(text)}, from_quoted_{from_quoted} {}
  ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `from_quoted`

```
            InfString() = default;
            InfString(std::string text, bool from_quoted) : text_{std::move(text)}, from_quoted_{from_quoted} {}
  ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `from_quoted_`

```
            InfString() = default;
            InfString(std::string text, bool from_quoted) : text_{std::move(text)}, from_quoted_{from_quoted} {}
  ...
```

[↑ Back to docs](search_parser_h_docs.md)


## G

### `GCC`

```
# define YY_IGNORE_MAYBE_UNINITIALIZED_BEGIN                            \
    _Pragma ("GCC diagnostic push")                                     \
  ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `GNU`

```
// A Bison parser, made by GNU Bison 3.5.1.

```

[↑ Back to docs](search_parser_h_docs.md)

### `General`

```
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the...
```

[↑ Back to docs](search_parser_h_docs.md)

### `Generate`

```

    /// Generate an error message.
    /// \param yystate   the state where the error occurred.
```

[↑ Back to docs](search_parser_h_docs.md)

### `generator`

```
// under terms of your choice, so long as that work isn't itself a
// parser generator using the skeleton or a modified version thereof
// as a parser...
```

[↑ Back to docs](search_parser_h_docs.md)

### `get`

```

    // Import modules to get complete type definitions
    import infinity_core;
```

[↑ Back to docs](search_parser_h_docs.md)

### `given`

```

    /// Whether the given \c yypact_ value indicates a defaulted state.
    /// \param yyvalue   the value to check
```

[↑ Back to docs](search_parser_h_docs.md)

### `gnu`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_h_docs.md)

### `going`

```
    static const unsigned char yyrline_[];
    /// Report on the debug stream that the rule \a r is going to be reduced.
    virtual void yy_reduce_pr...
```

[↑ Back to docs](search_parser_h_docs.md)


## H

### `Hide`

```
    public:
      // Hide our reversed order.
      typedef typename S::reverse_iterator iterator;
```

[↑ Back to docs](search_parser_h_docs.md)

### `hand`

```
    ///
    /// Both variants must be built beforehand, because swapping the actual
    /// data requires reading it (with as()), and this is not poss...
```

[↑ Back to docs](search_parser_h_docs.md)

### `have`

```

// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.
```

[↑ Back to docs](search_parser_h_docs.md)

### `here`

```
// under terms of your choice, so long as that work isn't itself a
// parser generator using the skeleton or a modified version thereof
// as a parser...
```

[↑ Back to docs](search_parser_h_docs.md)

### `hope`

```

// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
```

[↑ Back to docs](search_parser_h_docs.md)

### `http`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_h_docs.md)


## I

### `Implementation`

```

    // Implementation of make_symbol for each symbol type.
#if 201103L <= YY_CPLUSPLUS
```

[↑ Back to docs](search_parser_h_docs.md)

### `Import`

```

    // Import modules to get complete type definitions
    import infinity_core;
```

[↑ Back to docs](search_parser_h_docs.md)

### `Inc`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](search_parser_h_docs.md)

### `Index`

```
    // Tables.
    // YYPACT[STATE-NUM] -- Index in YYTABLE of the portion describing
    // STATE-NUM.
```

[↑ Back to docs](search_parser_h_docs.md)

### `InfString`

```

        class InfString {
        public:
```

[↑ Back to docs](search_parser_h_docs.md)

### `Instantiate`

```
# if 201103L <= YY_CPLUSPLUS
    /// Instantiate a \a T in here from \a t.
    template <typename T, typename... U>
```

[↑ Back to docs](search_parser_h_docs.md)

### `Internal`

```

    /// Internal symbol number for tokens (subsumed by symbol_number_type).
    typedef signed char token_number_type;
```

[↑ Back to docs](search_parser_h_docs.md)

### `Iterator`

```

      /// Iterator on top of the stack (going downwards).
      const_iterator
```

[↑ Back to docs](search_parser_h_docs.md)

### `ifdef`

```
# ifndef YY_CAST
#  ifdef __cplusplus
#   define YY_CAST(Type, Val) static_cast<Type> (Val)
```

[↑ Back to docs](search_parser_h_docs.md)

### `iff`

```
    /// Parse.  An alias for parse ().
    /// \returns  0 iff parsing succeeded.
    int operator() ();
```

[↑ Back to docs](search_parser_h_docs.md)

### `ifndef`

```

#ifndef YY_YY_SEARCH_PARSER_H_INCLUDED
# define YY_YY_SEARCH_PARSER_H_INCLUDED
```

[↑ Back to docs](search_parser_h_docs.md)

### `ignored`

```
    _Pragma ("GCC diagnostic push")                                     \
    _Pragma ("GCC diagnostic ignored \"-Wuninitialized\"")              \
  ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `implementation`

```
// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.

```

[↑ Back to docs](search_parser_h_docs.md)

### `implementations`

```
#if YY_CPLUSPLUS < 201103L
      /// Assignment, needed by push_back by some old implementations.
      /// Moves the contents of that.
```

[↑ Back to docs](search_parser_h_docs.md)

### `implied`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](search_parser_h_docs.md)

### `import`

```
    // Import modules to get complete type definitions
    import infinity_core;

```

[↑ Back to docs](search_parser_h_docs.md)

### `include`

```

    #include <memory>
    #include <string>
```

[↑ Back to docs](search_parser_h_docs.md)

### `incorrect`

```
#if defined __GNUC__ && ! defined __ICC && 407 <= __GNUC__ * 100 + __GNUC_MINOR__
/* Suppress an incorrect diagnostic about yylval being uninitialized...
```

[↑ Back to docs](search_parser_h_docs.md)

### `index`

```
      typedef typename S::size_type size_type;
      typedef typename std::ptrdiff_t index_type;

```

[↑ Back to docs](search_parser_h_docs.md)

### `index_type`

```
      typedef typename S::size_type size_type;
      typedef typename std::ptrdiff_t index_type;

```

[↑ Back to docs](search_parser_h_docs.md)

### `indicates`

```

    /// Whether the given \c yypact_ value indicates a defaulted state.
    /// \param yyvalue   the value to check
```

[↑ Back to docs](search_parser_h_docs.md)

### `infinity`

```
 ** \file search_parser.h
 ** Define the infinity::parser class.
 */
```

[↑ Back to docs](search_parser_h_docs.md)

### `infinity_core`

```
    // Import modules to get complete type definitions
    import infinity_core;

```

[↑ Back to docs](search_parser_h_docs.md)

### `initial`

```
#if defined __GNUC__ && ! defined __ICC && 407 <= __GNUC__ * 100 + __GNUC_MINOR__
/* Suppress an incorrect diagnostic about yylval being uninitialized...
```

[↑ Back to docs](search_parser_h_docs.md)

### `inplace`

```
        public:
            // Bison requires default constructor for inplace new
            InfString() = default;
```

[↑ Back to docs](search_parser_h_docs.md)

### `int`

```

// Skeleton interface for Bison LALR(1) parsers in C++

```

[↑ Back to docs](search_parser_h_docs.md)

### `interface`

```

// Skeleton interface for Bison LALR(1) parsers in C++

```

[↑ Back to docs](search_parser_h_docs.md)

### `internal`

```

    /// Symbol type: an internal symbol number.
    typedef int symbol_number_type;
```

[↑ Back to docs](search_parser_h_docs.md)

### `into`

```

      /// Destructive move, \a s is emptied into this.
      void move (basic_symbol& s);
```

[↑ Back to docs](search_parser_h_docs.md)

### `iostream`

```
# include <cstdlib> // std::abort
# include <iostream>
# include <stdexcept>
```

[↑ Back to docs](search_parser_h_docs.md)

### `is`

```
// A Bison parser, made by GNU Bison 3.5.1.

```

[↑ Back to docs](search_parser_h_docs.md)

### `isn`

```
// part or all of the Bison parser skeleton and distribute that work
// under terms of your choice, so long as that work isn't itself a
// parser gene...
```

[↑ Back to docs](search_parser_h_docs.md)

### `iterator`

```
      // Hide our reversed order.
      typedef typename S::reverse_iterator iterator;
      typedef typename S::const_reverse_iterator const_iterator...
```

[↑ Back to docs](search_parser_h_docs.md)

### `its`

```
// part or all of the Bison parser skeleton and distribute that work
// under terms of your choice, so long as that work isn't itself a
// parser gene...
```

[↑ Back to docs](search_parser_h_docs.md)

### `itself`

```
// part or all of the Bison parser skeleton and distribute that work
// under terms of your choice, so long as that work isn't itself a
// parser gene...
```

[↑ Back to docs](search_parser_h_docs.md)


## K

### `keep`

```
  ///
  /// Sort of a variant, but does not keep track of the nature
  /// of the stored data, since that knowledge is available
```

[↑ Back to docs](search_parser_h_docs.md)

### `kind_type`

```
#if 201103L <= YY_CPLUSPLUS
      basic_symbol (typename Base::kind_type t, location_type&& l)
        : Base (t)
```

[↑ Back to docs](search_parser_h_docs.md)

### `knowledge`

```
  /// Sort of a variant, but does not keep track of the nature
  /// of the stored data, since that knowledge is available
  /// via the current parse...
```

[↑ Back to docs](search_parser_h_docs.md)


## L

### `LALR`

```

// Skeleton interface for Bison LALR(1) parsers in C++

```

[↑ Back to docs](search_parser_h_docs.md)

### `LPAREN`

```
        NOT = 5,
        LPAREN = 6,
        RPAREN = 7,
```

[↑ Back to docs](search_parser_h_docs.md)

### `Last`

```
      yyeof_ = 0,
      yylast_ = 26,     ///< Last index in yytable_.
      yynnts_ = 7,  ///< Number of nonterminal symbols.
```

[↑ Back to docs](search_parser_h_docs.md)

### `License`

```
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the...
```

[↑ Back to docs](search_parser_h_docs.md)

### `large`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](search_parser_h_docs.md)

### `larger`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](search_parser_h_docs.md)

### `largest`

```

    /// An auxiliary type to compute the largest semantic type.
    union union_type
```

[↑ Back to docs](search_parser_h_docs.md)

### `later`

```
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.

```

[↑ Back to docs](search_parser_h_docs.md)

### `level`

```

    /// Type for debugging levels.
    typedef int debug_level_type;
```

[↑ Back to docs](search_parser_h_docs.md)

### `levels`

```

    /// Type for debugging levels.
    typedef int debug_level_type;
```

[↑ Back to docs](search_parser_h_docs.md)

### `licensed`

```
// special exception, which will cause the skeleton and the resulting
// Bison output files to be licensed under the GNU General Public
// License wit...
```

[↑ Back to docs](search_parser_h_docs.md)

### `licenses`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_h_docs.md)

### `line`

```
// "%code requires" blocks.
#line 18 "search_parser.y"

```

[↑ Back to docs](search_parser_h_docs.md)

### `lint`

```
/* Suppress unused-variable warnings by "using" E.  */
#if ! defined lint || defined __GNUC__
# define YYUSE(E) ((void) (E))
```

[↑ Back to docs](search_parser_h_docs.md)

### `literals`

```
    /// Convert a scanner token number \a t to a symbol number.
    /// In theory \a t should be a token_type, but character literals
    /// are vali...
```

[↑ Back to docs](search_parser_h_docs.md)

### `loc`

```
# define YY_YY_SEARCH_PARSER_H_INCLUDED
// "%code requires" blocks.
#line 18 "search_parser.y"
```

[↑ Back to docs](search_parser_h_docs.md)

### `location`

```
#endif
# include "location.hh"
#include <typeinfo>
```

[↑ Back to docs](search_parser_h_docs.md)

### `location_type`

```
    /// Symbol locations.
    typedef location location_type;

```

[↑ Back to docs](search_parser_h_docs.md)

### `locations`

```
#endif
    /// Symbol locations.
    typedef location location_type;
```

[↑ Back to docs](search_parser_h_docs.md)

### `long`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_h_docs.md)

### `look`

```
    /// \param yystate   the state where the error occurred.
    /// \param yyla      the lookahead token.
    virtual std::string yysyntax_error_ (st...
```

[↑ Back to docs](search_parser_h_docs.md)

### `lookahead`

```
    /// \param yystate   the state where the error occurred.
    /// \param yyla      the lookahead token.
    virtual std::string yysyntax_error_ (st...
```

[↑ Back to docs](search_parser_h_docs.md)


## M

### `MERCHANTABILITY`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `Move`

```

    /// Move the content of \a that to this.
    ///
```

[↑ Back to docs](search_parser_h_docs.md)

### `Moves`

```
      /// Assignment, needed by push_back by some old implementations.
      /// Moves the contents of that.
      stack_symbol_type& operator= (stack...
```

[↑ Back to docs](search_parser_h_docs.md)

### `macros`

```

// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.
```

[↑ Back to docs](search_parser_h_docs.md)

### `made`

```
// A Bison parser, made by GNU Bison 3.5.1.

```

[↑ Back to docs](search_parser_h_docs.md)

### `make_symbol`

```

    // Implementation of make_symbol for each symbol type.
#if 201103L <= YY_CPLUSPLUS
```

[↑ Back to docs](search_parser_h_docs.md)

### `may`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](search_parser_h_docs.md)

### `means`

```
    // Performed when YYTABLE does not specify something else to do.  Zero
    // means the default is an error.
    static const signed char yydefact...
```

[↑ Back to docs](search_parser_h_docs.md)

### `members`

```
    /// In theory \a t should be a token_type, but character literals
    /// are valid, yet not members of the token_type enum.
    static token_numb...
```

[↑ Back to docs](search_parser_h_docs.md)

### `memory`

```

    #include <memory>
    #include <string>
```

[↑ Back to docs](search_parser_h_docs.md)

### `message`

```

    /// Generate an error message.
    /// \param yystate   the state where the error occurred.
```

[↑ Back to docs](search_parser_h_docs.md)

### `modified`

```
// under terms of your choice, so long as that work isn't itself a
// parser generator using the skeleton or a modified version thereof
// as a parser...
```

[↑ Back to docs](search_parser_h_docs.md)

### `modify`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_h_docs.md)

### `modules`

```

    // Import modules to get complete type definitions
    import infinity_core;
```

[↑ Back to docs](search_parser_h_docs.md)

### `more`

```
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Public License for more details.

```

[↑ Back to docs](search_parser_h_docs.md)

### `move`

```
// as a parser skeleton.  Alternatively, if you modify or redistribute
// the parser skeleton itself, you may (at your option) remove this
// special ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `msg`

```
    /// \param loc    where the syntax error is found.
    /// \param msg    a description of the syntax error.
    virtual void error (const location...
```

[↑ Back to docs](search_parser_h_docs.md)

### `must`

```
    ///
    /// Both variants must be built beforehand, because swapping the actual
    /// data requires reading it (with as()), and this is not poss...
```

[↑ Back to docs](search_parser_h_docs.md)


## N

### `NOT`

```
# define YY_NOEXCEPT noexcept
# define YY_NOTHROW
#else
```

[↑ Back to docs](search_parser_h_docs.md)

### `NTERM`

```

    // YYPGOTO[NTERM-NUM].
    static const signed char yypgoto_[];
```

[↑ Back to docs](search_parser_h_docs.md)

### `NUM`

```
    // Tables.
    // YYPACT[STATE-NUM] -- Index in YYTABLE of the portion describing
    // STATE-NUM.
```

[↑ Back to docs](search_parser_h_docs.md)

### `Needed`

```
      /// Assignment, needed by push_back by other implementations.
      /// Needed by some other old implementations.
      stack_symbol_type& opera...
```

[↑ Back to docs](search_parser_h_docs.md)

### `Nothing`

```
#ifndef YY_INITIAL_VALUE
# define YY_INITIAL_VALUE(Value) /* Nothing. */
#endif
```

[↑ Back to docs](search_parser_h_docs.md)

### `Number`

```

    // YYR2[YYN] -- Number of symbols on the right hand side of rule YYN.
    static const signed char yyr2_[];
```

[↑ Back to docs](search_parser_h_docs.md)

### `name`

```

// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.
```

[↑ Back to docs](search_parser_h_docs.md)

### `namespace`

```

    namespace infinity {
        // Forward declaration for SearchScanner (defined in .h file)
```

[↑ Back to docs](search_parser_h_docs.md)

### `nature`

```
  ///
  /// Sort of a variant, but does not keep track of the nature
  /// of the stored data, since that knowledge is available
```

[↑ Back to docs](search_parser_h_docs.md)

### `needed`

```

      /// The symbol type as needed by the constructor.
      typedef token_type kind_type;
```

[↑ Back to docs](search_parser_h_docs.md)

### `negative`

```
    // YYTABLE[YYPACT[STATE-NUM]] -- What to do in state STATE-NUM.  If
    // positive, shift that token.  If negative, reduce the rule whose
    // ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `new`

```
        public:
            // Bison requires default constructor for inplace new
            InfString() = default;
```

[↑ Back to docs](search_parser_h_docs.md)

### `noexcept`

```

// Support noexcept when possible.
#if 201103L <= YY_CPLUSPLUS
```

[↑ Back to docs](search_parser_h_docs.md)

### `non`

```
    /// should not be the variant's responsibility.
    /// Swapping between built and (possibly) non-built is done with
    /// self_type::move ().
```

[↑ Back to docs](search_parser_h_docs.md)

### `nonterminal`

```
    /// \param yystate   the current state
    /// \param yysym     the nonterminal to push on the stack
    static state_type yy_lr_goto_state_ (stat...
```

[↑ Back to docs](search_parser_h_docs.md)

### `not`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_h_docs.md)

### `nothing`

```
    /// \param yymsg     Why this token is reclaimed.
    ///                  If null, print nothing.
    /// \param yysym     The symbol.
```

[↑ Back to docs](search_parser_h_docs.md)

### `null`

```
#   if 201103L <= __cplusplus
#    define YY_NULLPTR nullptr
#   else
```

[↑ Back to docs](search_parser_h_docs.md)

### `nullptr`

```
#   if 201103L <= __cplusplus
#    define YY_NULLPTR nullptr
#   else
```

[↑ Back to docs](search_parser_h_docs.md)

### `number`

```

    /// Symbol type: an internal symbol number.
    typedef int symbol_number_type;
```

[↑ Back to docs](search_parser_h_docs.md)

### `numbers`

```

      /// Constructor from (external) token numbers.
      by_type (kind_type t);
```

[↑ Back to docs](search_parser_h_docs.md)


## O

### `OP_COLON`

```
        RPAREN = 7,
        OP_COLON = 8,
        TILDE = 9,
```

[↑ Back to docs](search_parser_h_docs.md)

### `Obsolete`

```
    /// Instantiate an empty \a T in here.
    /// Obsolete, use emplace.
    template <typename T>
```

[↑ Back to docs](search_parser_h_docs.md)

### `object`

```
#ifndef YYSTYPE
  /// A buffer to store and retrieve objects.
  ///
```

[↑ Back to docs](search_parser_h_docs.md)

### `objects`

```
#ifndef YYSTYPE
  /// A buffer to store and retrieve objects.
  ///
```

[↑ Back to docs](search_parser_h_docs.md)

### `occurred`

```
    /// Generate an error message.
    /// \param yystate   the state where the error occurred.
    /// \param yyla      the lookahead token.
```

[↑ Back to docs](search_parser_h_docs.md)

### `old`

```
#if YY_CPLUSPLUS < 201103L
      /// Assignment, needed by push_back by some old implementations.
      /// Moves the contents of that.
```

[↑ Back to docs](search_parser_h_docs.md)

### `only`

```

    /// Destruction, allowed only if empty.
    ~semantic_type () YY_NOEXCEPT
```

[↑ Back to docs](search_parser_h_docs.md)

### `operator`

```
    /// Prohibit blind copies.
    self_type& operator= (const self_type&);
    semantic_type (const self_type&);
```

[↑ Back to docs](search_parser_h_docs.md)

### `opposite`

```
    // positive, shift that token.  If negative, reduce the rule whose
    // number is the opposite.  If YYTABLE_NINF, syntax error.
    static const...
```

[↑ Back to docs](search_parser_h_docs.md)

### `option`

```
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.

```

[↑ Back to docs](search_parser_h_docs.md)

### `order`

```
    public:
      // Hide our reversed order.
      typedef typename S::reverse_iterator iterator;
```

[↑ Back to docs](search_parser_h_docs.md)

### `org`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_h_docs.md)

### `ostream`

```
# include <cstdlib> // std::abort
# include <iostream>
# include <stdexcept>
```

[↑ Back to docs](search_parser_h_docs.md)

### `other`

```

      /// Assignment, needed by push_back by other implementations.
      /// Needed by some other old implementations.
```

[↑ Back to docs](search_parser_h_docs.md)

### `our`

```
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.

```

[↑ Back to docs](search_parser_h_docs.md)

### `output`

```
// special exception, which will cause the skeleton and the resulting
// Bison output files to be licensed under the GNU General Public
// License wit...
```

[↑ Back to docs](search_parser_h_docs.md)


## P

### `PARTICULAR`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `PURPOSE`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `Parse`

```
  /// A Bison parser.
  class SearchParser
  {
```

[↑ Back to docs](search_parser_h_docs.md)

### `Performed`

```
    // YYDEFACT[STATE-NUM] -- Default reduction number in state STATE-NUM.
    // Performed when YYTABLE does not specify something else to do.  Zero
...
```

[↑ Back to docs](search_parser_h_docs.md)

### `Pop`

```

      /// Pop elements from the stack.
      void
```

[↑ Back to docs](search_parser_h_docs.md)

### `Present`

```

      /// Present a slice of the top of a stack.
      class slice
```

[↑ Back to docs](search_parser_h_docs.md)

### `Print`

```
    virtual void yy_reduce_print_ (int r);
    /// Print the state stack on the debug stream.
    virtual void yystack_print_ ();
```

[↑ Back to docs](search_parser_h_docs.md)

### `Prohibit`

```
  private:
    /// Prohibit blind copies.
    self_type& operator= (const self_type&);
```

[↑ Back to docs](search_parser_h_docs.md)

### `Provide`

```
    ///
    /// Provide access to semantic value and location.
    template <typename Base>
```

[↑ Back to docs](search_parser_h_docs.md)

### `Public`

```
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the...
```

[↑ Back to docs](search_parser_h_docs.md)

### `Push`

```

    /// Push a new state on the stack.
    /// \param m    a debug message to display
```

[↑ Back to docs](search_parser_h_docs.md)

### `param`

```
    /// Report a syntax error.
    /// \param loc    where the syntax error is found.
    /// \param msg    a description of the syntax error.
```

[↑ Back to docs](search_parser_h_docs.md)

### `parse`

```
// A Bison parser, made by GNU Bison 3.5.1.

```

[↑ Back to docs](search_parser_h_docs.md)

### `parse_result`

```
    /// Build a parser object.
    SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_field_yyar...
```

[↑ Back to docs](search_parser_h_docs.md)

### `parse_result_yyarg`

```
    /// Build a parser object.
    SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_field_yyar...
```

[↑ Back to docs](search_parser_h_docs.md)

### `parser`

```
// A Bison parser, made by GNU Bison 3.5.1.

```

[↑ Back to docs](search_parser_h_docs.md)

### `parsers`

```

// Skeleton interface for Bison LALR(1) parsers in C++

```

[↑ Back to docs](search_parser_h_docs.md)

### `parsing`

```
    /// Parse.  An alias for parse ().
    /// \returns  0 iff parsing succeeded.
    int operator() ();
```

[↑ Back to docs](search_parser_h_docs.md)

### `part`

```
// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
// under te...
```

[↑ Back to docs](search_parser_h_docs.md)

### `pop`

```
# define YY_IGNORE_MAYBE_UNINITIALIZED_END      \
    _Pragma ("GCC diagnostic pop")
#else
```

[↑ Back to docs](search_parser_h_docs.md)

### `pop_back`

```
        for (; 0 < n; --n)
          seq_.pop_back ();
      }
```

[↑ Back to docs](search_parser_h_docs.md)

### `portion`

```
    // Tables.
    // YYPACT[STATE-NUM] -- Index in YYTABLE of the portion describing
    // STATE-NUM.
```

[↑ Back to docs](search_parser_h_docs.md)

### `positive`

```
    // YYTABLE[YYPACT[STATE-NUM]] -- What to do in state STATE-NUM.  If
    // positive, shift that token.  If negative, reduce the rule whose
    // ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `possible`

```

// Support move semantics when possible.
#if 201103L <= YY_CPLUSPLUS
```

[↑ Back to docs](search_parser_h_docs.md)

### `possibly`

```
    /// should not be the variant's responsibility.
    /// Swapping between built and (possibly) non-built is done with
    /// self_type::move ().
```

[↑ Back to docs](search_parser_h_docs.md)

### `post`

```

    /// Compute post-reduction state.
    /// \param yystate   the current state
```

[↑ Back to docs](search_parser_h_docs.md)

### `print`

```

    /// Const accessor to a built \a T (for %printer).
    template <typename T>
```

[↑ Back to docs](search_parser_h_docs.md)

### `printer`

```

    /// Const accessor to a built \a T (for %printer).
    template <typename T>
```

[↑ Back to docs](search_parser_h_docs.md)

### `private`

```
// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.

```

[↑ Back to docs](search_parser_h_docs.md)

### `program`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_h_docs.md)

### `provide`

```
    ///
    /// Expects its Base type to provide access to the symbol type
    /// via type_get ().
```

[↑ Back to docs](search_parser_h_docs.md)

### `provider`

```

    /// Type access provider for token (enum) based symbols.
    struct by_type
```

[↑ Back to docs](search_parser_h_docs.md)

### `ptrdiff_t`

```
      typedef typename S::size_type size_type;
      typedef typename std::ptrdiff_t index_type;

```

[↑ Back to docs](search_parser_h_docs.md)

### `public`

```
        class InfString {
        public:
            // Bison requires default constructor for inplace new
```

[↑ Back to docs](search_parser_h_docs.md)

### `published`

```
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the...
```

[↑ Back to docs](search_parser_h_docs.md)

### `push`

```
# define YY_IGNORE_MAYBE_UNINITIALIZED_BEGIN                            \
    _Pragma ("GCC diagnostic push")                                     \
  ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `push_back`

```
#if YY_CPLUSPLUS < 201103L
      /// Assignment, needed by push_back by some old implementations.
      /// Moves the contents of that.
```

[↑ Back to docs](search_parser_h_docs.md)


## Q

### `QueryNode`

```
      // basic_filter
      char dummy3[sizeof (std::unique_ptr<QueryNode>)];

```

[↑ Back to docs](search_parser_h_docs.md)

### `query`

```
      // topLevelQuery
      // query
      // clause
```

[↑ Back to docs](search_parser_h_docs.md)


## R

### `RPAREN`

```
        LPAREN = 6,
        RPAREN = 7,
        OP_COLON = 8,
```

[↑ Back to docs](search_parser_h_docs.md)

### `Random`

```

      /// Random access.
      ///
```

[↑ Back to docs](search_parser_h_docs.md)

### `Reclaim`

```

    /// \brief Reclaim the memory associated to a symbol.
    /// \param yymsg     Why this token is reclaimed.
```

[↑ Back to docs](search_parser_h_docs.md)

### `Record`

```

      /// Record that this symbol is empty.
      void clear ();
```

[↑ Back to docs](search_parser_h_docs.md)

### `Report`

```

    /// Report a syntax error.
    /// \param loc    where the syntax error is found.
```

[↑ Back to docs](search_parser_h_docs.md)

### `random`

```

    /// A stack with random access from its top.
    template <typename T, typename S = std::vector<T> >
```

[↑ Back to docs](search_parser_h_docs.md)

### `range`

```
      public:
        slice (const stack& stack, index_type range)
          : stack_ (stack)
```

[↑ Back to docs](search_parser_h_docs.md)

### `range_`

```
          : stack_ (stack)
          , range_ (range)
        {}
```

[↑ Back to docs](search_parser_h_docs.md)

### `raw`

```

    /// Accessor to raw memory as \a T.
    template <typename T>
```

[↑ Back to docs](search_parser_h_docs.md)

### `rbegin`

```
      {
        return seq_.rbegin ();
      }
```

[↑ Back to docs](search_parser_h_docs.md)

### `reading`

```
    /// Both variants must be built beforehand, because swapping the actual
    /// data requires reading it (with as()), and this is not possible on
...
```

[↑ Back to docs](search_parser_h_docs.md)

### `received`

```

// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.
```

[↑ Back to docs](search_parser_h_docs.md)

### `reclaimed`

```
    /// \brief Reclaim the memory associated to a symbol.
    /// \param yymsg     Why this token is reclaimed.
    ///                  If null, prin...
```

[↑ Back to docs](search_parser_h_docs.md)

### `record`

```

      /// Destroy contents, and record that is empty.
      void clear ()
```

[↑ Back to docs](search_parser_h_docs.md)

### `redistribute`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_h_docs.md)

### `reduce`

```
    // YYTABLE[YYPACT[STATE-NUM]] -- What to do in state STATE-NUM.  If
    // positive, shift that token.  If negative, reduce the rule whose
    // ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `reduced`

```
    static const unsigned char yyrline_[];
    /// Report on the debug stream that the rule \a r is going to be reduced.
    virtual void yy_reduce_pr...
```

[↑ Back to docs](search_parser_h_docs.md)

### `reduction`

```

    /// Compute post-reduction state.
    /// \param yystate   the current state
```

[↑ Back to docs](search_parser_h_docs.md)

### `reinterpret_cast`

```
#   define YY_CAST(Type, Val) static_cast<Type> (Val)
#   define YY_REINTERPRET_CAST(Type, Val) reinterpret_cast<Type> (Val)
#  else
```

[↑ Back to docs](search_parser_h_docs.md)

### `rely`

```
// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.

```

[↑ Back to docs](search_parser_h_docs.md)

### `remove`

```
// as a parser skeleton.  Alternatively, if you modify or redistribute
// the parser skeleton itself, you may (at your option) remove this
// special ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `rend`

```
      {
        return seq_.rend ();
      }
```

[↑ Back to docs](search_parser_h_docs.md)

### `require`

```
# define YY_YY_SEARCH_PARSER_H_INCLUDED
// "%code requires" blocks.
#line 18 "search_parser.y"
```

[↑ Back to docs](search_parser_h_docs.md)

### `requires`

```
# define YY_YY_SEARCH_PARSER_H_INCLUDED
// "%code requires" blocks.
#line 18 "search_parser.y"
```

[↑ Back to docs](search_parser_h_docs.md)

### `responsibility`

```
    /// unconstructed variants: it would require some dynamic testing, which
    /// should not be the variant's responsibility.
    /// Swapping betw...
```

[↑ Back to docs](search_parser_h_docs.md)

### `resulting`

```
// the parser skeleton itself, you may (at your option) remove this
// special exception, which will cause the skeleton and the resulting
// Bison out...
```

[↑ Back to docs](search_parser_h_docs.md)

### `retrieve`

```
#ifndef YYSTYPE
  /// A buffer to store and retrieve objects.
  ///
```

[↑ Back to docs](search_parser_h_docs.md)

### `return`

```
      yytypeid_ = & typeid (T);
      return *new (yyas_<T> ()) T (std::forward <U>(u)...);
    }
```

[↑ Back to docs](search_parser_h_docs.md)

### `returned`

```

    /// (External) token type, as returned by yylex.
    typedef token::yytokentype token_type;
```

[↑ Back to docs](search_parser_h_docs.md)

### `returns`

```
    /// Parse.  An alias for parse ().
    /// \returns  0 iff parsing succeeded.
    int operator() ();
```

[↑ Back to docs](search_parser_h_docs.md)

### `reverse_iterator`

```
      // Hide our reversed order.
      typedef typename S::reverse_iterator iterator;
      typedef typename S::const_reverse_iterator const_iterator...
```

[↑ Back to docs](search_parser_h_docs.md)

### `reversed`

```
    public:
      // Hide our reversed order.
      typedef typename S::reverse_iterator iterator;
```

[↑ Back to docs](search_parser_h_docs.md)

### `right`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](search_parser_h_docs.md)

### `rule`

```
    // YYTABLE[YYPACT[STATE-NUM]] -- What to do in state STATE-NUM.  If
    // positive, shift that token.  If negative, reduce the rule whose
    // ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `runtime_error`

```
    /// Syntax errors thrown from user actions.
    struct syntax_error : std::runtime_error
    {
```

[↑ Back to docs](search_parser_h_docs.md)


## S

### `STATE`

```
    // Tables.
    // YYPACT[STATE-NUM] -- Index in YYTABLE of the portion describing
    // STATE-NUM.
```

[↑ Back to docs](search_parser_h_docs.md)

### `STRING`

```
    {
      // STRING
      char dummy1[sizeof (InfString)];
```

[↑ Back to docs](search_parser_h_docs.md)

### `SearchDriver`

```
    /// Build a parser object.
    SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_field_yyar...
```

[↑ Back to docs](search_parser_h_docs.md)

### `SearchParser`

```
  /// A Bison parser.
  class SearchParser
  {
```

[↑ Back to docs](search_parser_h_docs.md)

### `SearchScanner`

```
    namespace infinity {
        // Forward declaration for SearchScanner (defined in .h file)
        class SearchScanner;
```

[↑ Back to docs](search_parser_h_docs.md)

### `See`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `Set`

```
    std::ostream& debug_stream () const YY_ATTRIBUTE_PURE;
    /// Set the current debugging stream.
    void set_debug_stream (std::ostream &);
```

[↑ Back to docs](search_parser_h_docs.md)

### `Skeleton`

```

// Skeleton interface for Bison LALR(1) parsers in C++

```

[↑ Back to docs](search_parser_h_docs.md)

### `Software`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](search_parser_h_docs.md)

### `Some`

```

    /// Some specific tokens.
    static const token_number_type yy_error_token_ = 1;
```

[↑ Back to docs](search_parser_h_docs.md)

### `Sort`

```
  ///
  /// Sort of a variant, but does not keep track of the nature
  /// of the stored data, since that knowledge is available
```

[↑ Back to docs](search_parser_h_docs.md)

### `Source`

```
#if YYDEBUG
    // YYRLINE[YYN] -- Source line where rule number YYN was defined.
    static const unsigned char yyrline_[];
```

[↑ Back to docs](search_parser_h_docs.md)

### `Stack`

```

    /// Stack type.
    typedef stack<stack_symbol_type> stack_type;
```

[↑ Back to docs](search_parser_h_docs.md)

### `Steal`

```

      /// Steal the symbol type from \a that.
      void move (by_type& that);
```

[↑ Back to docs](search_parser_h_docs.md)

### `Stored`

```

    /// Stored state numbers (used for stacks).
    typedef signed char state_type;
```

[↑ Back to docs](search_parser_h_docs.md)

### `Strongest`

```
    {
      /// Strongest alignment constraints.
      long double yyalign_me;
```

[↑ Back to docs](search_parser_h_docs.md)

### `Superclass`

```
    {
      /// Superclass.
      typedef basic_symbol<by_type> super_type;
```

[↑ Back to docs](search_parser_h_docs.md)

### `Support`

```

// Support move semantics when possible.
#if 201103L <= YY_CPLUSPLUS
```

[↑ Back to docs](search_parser_h_docs.md)

### `Suppress`

```

/* Suppress unused-variable warnings by "using" E.  */
#if ! defined lint || defined __GNUC__
```

[↑ Back to docs](search_parser_h_docs.md)

### `Swap`

```

    /// Swap the content with \a that, of same type.
    ///
```

[↑ Back to docs](search_parser_h_docs.md)

### `Swapping`

```
    /// should not be the variant's responsibility.
    /// Swapping between built and (possibly) non-built is done with
    /// self_type::move ().
```

[↑ Back to docs](search_parser_h_docs.md)

### `Symbol`

```
#endif
    /// Symbol locations.
    typedef location location_type;
```

[↑ Back to docs](search_parser_h_docs.md)

### `Syntax`

```

    /// Syntax errors thrown from user actions.
    struct syntax_error : std::runtime_error
```

[↑ Back to docs](search_parser_h_docs.md)

### `same`

```

    /// Swap the content with \a that, of same type.
    ///
```

[↑ Back to docs](search_parser_h_docs.md)

### `scanner`

```

    /// "External" symbols: returned by the scanner.
    struct symbol_type : basic_symbol<by_type>
```

[↑ Back to docs](search_parser_h_docs.md)

### `scanner_yyarg`

```
    /// Build a parser object.
    SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_field_yyar...
```

[↑ Back to docs](search_parser_h_docs.md)

### `search_parser`

```
/**
 ** \file search_parser.h
 ** Define the infinity::parser class.
```

[↑ Back to docs](search_parser_h_docs.md)

### `see`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_h_docs.md)

### `self_type`

```
    /// Type of *this.
    typedef semantic_type self_type;

```

[↑ Back to docs](search_parser_h_docs.md)

### `semantic`

```

// Support move semantics when possible.
#if 201103L <= YY_CPLUSPLUS
```

[↑ Back to docs](search_parser_h_docs.md)

### `semantic_type`

```
  /// via the current parser state.
  class semantic_type
  {
```

[↑ Back to docs](search_parser_h_docs.md)

### `semantics`

```

// Support move semantics when possible.
#if 201103L <= YY_CPLUSPLUS
```

[↑ Back to docs](search_parser_h_docs.md)

### `seq_`

```
      stack (size_type n = 200)
        : seq_ (n)
      {}
```

[↑ Back to docs](search_parser_h_docs.md)

### `set_debug_level`

```
    /// Set the current debugging level.
    void set_debug_level (debug_level_type l);
#endif
```

[↑ Back to docs](search_parser_h_docs.md)

### `set_debug_stream`

```
    /// Set the current debugging stream.
    void set_debug_stream (std::ostream &);

```

[↑ Back to docs](search_parser_h_docs.md)

### `shift`

```
    // YYTABLE[YYPACT[STATE-NUM]] -- What to do in state STATE-NUM.  If
    // positive, shift that token.  If negative, reduce the rule whose
    // ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `should`

```

// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.
```

[↑ Back to docs](search_parser_h_docs.md)

### `side`

```

    // YYR2[YYN] -- Number of symbols on the right hand side of rule YYN.
    static const signed char yyr2_[];
```

[↑ Back to docs](search_parser_h_docs.md)

### `signed`

```
      // TILDE
      char dummy4[sizeof (unsigned long)];
    };
```

[↑ Back to docs](search_parser_h_docs.md)

### `since`

```
  /// Sort of a variant, but does not keep track of the nature
  /// of the stored data, since that knowledge is available
  /// via the current parse...
```

[↑ Back to docs](search_parser_h_docs.md)

### `size`

```
    {
      YY_ASSERT (sizeof (T) <= size);
      new (yyas_<T> ()) T (YY_MOVE (t));
```

[↑ Back to docs](search_parser_h_docs.md)

### `size_type`

```
      typedef typename S::const_reverse_iterator const_iterator;
      typedef typename S::size_type size_type;
      typedef typename std::ptrdiff_t ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `sizeof`

```
    {
      YY_ASSERT (sizeof (T) <= size);
      new (yyas_<T> ()) T (YY_MOVE (t));
```

[↑ Back to docs](search_parser_h_docs.md)

### `skeleton`

```
// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
// under te...
```

[↑ Back to docs](search_parser_h_docs.md)

### `slice`

```

      /// Present a slice of the top of a stack.
      class slice
```

[↑ Back to docs](search_parser_h_docs.md)

### `software`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_h_docs.md)

### `some`

```
    /// data requires reading it (with as()), and this is not possible on
    /// unconstructed variants: it would require some dynamic testing, which...
```

[↑ Back to docs](search_parser_h_docs.md)

### `something`

```
    // YYDEFACT[STATE-NUM] -- Default reduction number in state STATE-NUM.
    // Performed when YYTABLE does not specify something else to do.  Zero
...
```

[↑ Back to docs](search_parser_h_docs.md)

### `special`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](search_parser_h_docs.md)

### `specific`

```

    /// Some specific tokens.
    static const token_number_type yy_error_token_ = 1;
```

[↑ Back to docs](search_parser_h_docs.md)

### `specify`

```
    // YYDEFACT[STATE-NUM] -- Default reduction number in state STATE-NUM.
    // Performed when YYTABLE does not specify something else to do.  Zero
...
```

[↑ Back to docs](search_parser_h_docs.md)


## T

### `T`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_h_docs.md)

### `TILDE`

```

      // TILDE
      char dummy4[sizeof (unsigned long)];
```

[↑ Back to docs](search_parser_h_docs.md)

### `Tables`

```

    // Tables.
    // YYPACT[STATE-NUM] -- Index in YYTABLE of the portion describing
```

[↑ Back to docs](search_parser_h_docs.md)

### `Termination`

```
      yynnts_ = 7,  ///< Number of nonterminal symbols.
      yyfinal_ = 14, ///< Termination state number.
      yyntokens_ = 12  ///< Number of toke...
```

[↑ Back to docs](search_parser_h_docs.md)

### `The`

```

    /// The size of the largest semantic type.
    enum { size = sizeof (union_type) };
```

[↑ Back to docs](search_parser_h_docs.md)

### `This`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_h_docs.md)

### `Tokens`

```

    /// Tokens.
    struct token
```

[↑ Back to docs](search_parser_h_docs.md)

### `Type`

```
# define YY_MOVE_OR_COPY   move
# define YY_MOVE_REF(Type) Type&&
# define YY_RVREF(Type)    Type&&
```

[↑ Back to docs](search_parser_h_docs.md)


## U

### `Undocumented`

```

// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.
```

[↑ Back to docs](search_parser_h_docs.md)

### `User`

```
      {
        // User destructor.
        symbol_number_type yytype = this->type_get ();
```

[↑ Back to docs](search_parser_h_docs.md)


## V

### `Val`

```
#else
# define YY_INITIAL_VALUE(Value) Value
#endif
```

[↑ Back to docs](search_parser_h_docs.md)

### `Value`

```
#else
# define YY_INITIAL_VALUE(Value) Value
#endif
```

[↑ Back to docs](search_parser_h_docs.md)


## W

### `WARRANTY`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](search_parser_h_docs.md)

### `WITHOUT`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](search_parser_h_docs.md)

### `What`

```

    // YYTABLE[YYPACT[STATE-NUM]] -- What to do in state STATE-NUM.  If
    // positive, shift that token.  If negative, reduce the rule whose
```

[↑ Back to docs](search_parser_h_docs.md)

### `Whether`

```

    /// Whether the content is built: if defined, the name of the stored type.
    const std::type_info *yytypeid_;
```

[↑ Back to docs](search_parser_h_docs.md)

### `Why`

```
    /// \brief Reclaim the memory associated to a symbol.
    /// \param yymsg     Why this token is reclaimed.
    ///                  If null, prin...
```

[↑ Back to docs](search_parser_h_docs.md)

### `Wmaybe`

```
    _Pragma ("GCC diagnostic ignored \"-Wuninitialized\"")              \
    _Pragma ("GCC diagnostic ignored \"-Wmaybe-uninitialized\"")
# define YY...
```

[↑ Back to docs](search_parser_h_docs.md)

### `Wuninitialized`

```
    _Pragma ("GCC diagnostic push")                                     \
    _Pragma ("GCC diagnostic ignored \"-Wuninitialized\"")              \
  ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `Wuseless`

```
    _Pragma ("GCC diagnostic push")                            \
    _Pragma ("GCC diagnostic ignored \"-Wuseless-cast\"")
# define YY_IGNORE_USELESS_...
```

[↑ Back to docs](search_parser_h_docs.md)


## Y

### `YYDEBUG`

```
/* Debug traces.  */
#ifndef YYDEBUG
# define YYDEBUG 1
```

[↑ Back to docs](search_parser_h_docs.md)

### `YYDEFACT`

```

    // YYDEFACT[STATE-NUM] -- Default reduction number in state STATE-NUM.
    // Performed when YYTABLE does not specify something else to do.  Zero
```

[↑ Back to docs](search_parser_h_docs.md)

### `YYDEFGOTO`

```

    // YYDEFGOTO[NTERM-NUM].
    static const signed char yydefgoto_[];
```

[↑ Back to docs](search_parser_h_docs.md)

### `YYN`

```

    // YYR1[YYN] -- Symbol number of symbol that rule YYN derives.
    static const signed char yyr1_[];
```

[↑ Back to docs](search_parser_h_docs.md)

### `YYPACT`

```
    // Tables.
    // YYPACT[STATE-NUM] -- Index in YYTABLE of the portion describing
    // STATE-NUM.
```

[↑ Back to docs](search_parser_h_docs.md)

### `YYPGOTO`

```

    // YYPGOTO[NTERM-NUM].
    static const signed char yypgoto_[];
```

[↑ Back to docs](search_parser_h_docs.md)

### `YYR1`

```

    // YYR1[YYN] -- Symbol number of symbol that rule YYN derives.
    static const signed char yyr1_[];
```

[↑ Back to docs](search_parser_h_docs.md)

### `YYR2`

```

    // YYR2[YYN] -- Number of symbols on the right hand side of rule YYN.
    static const signed char yyr2_[];
```

[↑ Back to docs](search_parser_h_docs.md)

### `YYRLINE`

```
#if YYDEBUG
    // YYRLINE[YYN] -- Source line where rule number YYN was defined.
    static const unsigned char yyrline_[];
```

[↑ Back to docs](search_parser_h_docs.md)

### `YYSTOS`

```

    // YYSTOS[STATE-NUM] -- The (internal number of the) accessing
    // symbol of state STATE-NUM.
```

[↑ Back to docs](search_parser_h_docs.md)

### `YYSTYPE`

```
  public:
#ifndef YYSTYPE
  /// A buffer to store and retrieve objects.
```

[↑ Back to docs](search_parser_h_docs.md)

### `YYTABLE`

```
    // Tables.
    // YYPACT[STATE-NUM] -- Index in YYTABLE of the portion describing
    // STATE-NUM.
```

[↑ Back to docs](search_parser_h_docs.md)

### `YYTABLE_NINF`

```
    // positive, shift that token.  If negative, reduce the rule whose
    // number is the opposite.  If YYTABLE_NINF, syntax error.
    static const...
```

[↑ Back to docs](search_parser_h_docs.md)

### `YYUSE`

```
#if ! defined lint || defined __GNUC__
# define YYUSE(E) ((void) (E))
#else
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_`

```

// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_ASSERT`

```
#include <typeinfo>
#ifndef YY_ASSERT
# include <cassert>
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_ATTRIBUTE_PURE`

```

#ifndef YY_ATTRIBUTE_PURE
# if defined __GNUC__ && 2 < __GNUC__ + (96 <= __GNUC_MINOR__)
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_ATTRIBUTE_UNUSED`

```

#ifndef YY_ATTRIBUTE_UNUSED
# if defined __GNUC__ && 2 < __GNUC__ + (7 <= __GNUC_MINOR__)
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_CAST`

```

# ifndef YY_CAST
#  ifdef __cplusplus
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_CONSTEXPR`

```
#if 201703 <= YY_CPLUSPLUS
# define YY_CONSTEXPR constexpr
#else
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_COPY`

```
# define YY_RVREF(Type)    Type&&
# define YY_COPY(Type)     Type
#else
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_CPLUSPLUS`

```
#if defined __cplusplus
# define YY_CPLUSPLUS __cplusplus
#else
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_IGNORE_MAYBE_UNINITIALIZED_BEGIN`

```
/* Suppress an incorrect diagnostic about yylval being uninitialized.  */
# define YY_IGNORE_MAYBE_UNINITIALIZED_BEGIN                            \
  ...
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_IGNORE_MAYBE_UNINITIALIZED_END`

```
    _Pragma ("GCC diagnostic ignored \"-Wmaybe-uninitialized\"")
# define YY_IGNORE_MAYBE_UNINITIALIZED_END      \
    _Pragma ("GCC diagnostic pop")
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_IGNORE_USELESS_CAST_BEGIN`

```
#if defined __cplusplus && defined __GNUC__ && ! defined __ICC && 6 <= __GNUC__
# define YY_IGNORE_USELESS_CAST_BEGIN                          \
    _...
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_IGNORE_USELESS_CAST_END`

```
    _Pragma ("GCC diagnostic ignored \"-Wuseless-cast\"")
# define YY_IGNORE_USELESS_CAST_END            \
    _Pragma ("GCC diagnostic pop")
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_INITIAL_VALUE`

```
#else
# define YY_INITIAL_VALUE(Value) Value
#endif
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_MOVE`

```
#if 201103L <= YY_CPLUSPLUS
# define YY_MOVE           std::move
# define YY_MOVE_OR_COPY   move
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_MOVE_OR_COPY`

```
# define YY_MOVE           std::move
# define YY_MOVE_OR_COPY   move
# define YY_MOVE_REF(Type) Type&&
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_MOVE_REF`

```
# define YY_MOVE_OR_COPY   move
# define YY_MOVE_REF(Type) Type&&
# define YY_RVREF(Type)    Type&&
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_NOEXCEPT`

```
#if 201103L <= YY_CPLUSPLUS
# define YY_NOEXCEPT noexcept
# define YY_NOTHROW
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_NOTHROW`

```
# define YY_NOEXCEPT noexcept
# define YY_NOTHROW
#else
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_NULLPTR`

```
# endif
# ifndef YY_NULLPTR
#  if defined __cplusplus
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_REINTERPRET_CAST`

```
#   define YY_CAST(Type, Val) static_cast<Type> (Val)
#   define YY_REINTERPRET_CAST(Type, Val) reinterpret_cast<Type> (Val)
#  else
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_RVREF`

```
# define YY_MOVE_REF(Type) Type&&
# define YY_RVREF(Type)    Type&&
# define YY_COPY(Type)     Type
```

[↑ Back to docs](search_parser_h_docs.md)

### `YY_YY_SEARCH_PARSER_H_INCLUDED`

```

#ifndef YY_YY_SEARCH_PARSER_H_INCLUDED
# define YY_YY_SEARCH_PARSER_H_INCLUDED
```

[↑ Back to docs](search_parser_h_docs.md)

### `You`

```

// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.
```

[↑ Back to docs](search_parser_h_docs.md)


## Z

### `Zero`

```
    // YYDEFACT[STATE-NUM] -- Default reduction number in state STATE-NUM.
    // Performed when YYTABLE does not specify something else to do.  Zero
...
```

[↑ Back to docs](search_parser_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
