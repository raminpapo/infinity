# Keywords Index: search_parser.cpp

**Source:** `src/parser/search_parser.cpp`
**Total Keywords:** 500

---


## A

### `AND`

```
  {
  "\"end of file\"", "error", "$undefined", "AND", "OR", "NOT", "LPAREN",
  "RPAREN", "OP_COLON", "TILDE", "CARAT", "STRING", "$accept",
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `ANY`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Accept`

```

    // Accept?
    if (yystack_[0].state == yyfinal_)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Add`

```
        auto q = std::make_unique<OrQueryNode>();
        q->Add(std::move(yystack_[1].value.as < std::unique_ptr<QueryNode> > ()));
        q->Add(st...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Alternatively`

```
// parser generator using the skeleton or a modified version thereof
// as a parser skeleton.  Alternatively, if you modify or redistribute
// the par...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `AnalyzeAndBuildQueryNode`

```
    std::string text = SearchDriver::Unescape(yystack_[0].value.as < InfString > ().text_);
    yylhs.value.as < std::unique_ptr<QueryNode> > () = dri...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `AndQueryNode`

```
    } else {
        auto query = std::make_unique<AndQueryNode>();
        query->Add(std::move(yystack_[2].value.as < std::unique_ptr<QueryNode> > (...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Argument`

```
    enum { YYERROR_VERBOSE_ARGS_MAXIMUM = 5 };
    // Arguments of yyformat.
    char const *yyarg[YYERROR_VERBOSE_ARGS_MAXIMUM];
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Arguments`

```
    enum { YYERROR_VERBOSE_ARGS_MAXIMUM = 5 };
    // Arguments of yyformat.
    char const *yyarg[YYERROR_VERBOSE_ARGS_MAXIMUM];
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Avoid`

```

    // Avoid warnings with the error counter.
    #if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `abort`

```
#define YYACCEPT        goto yyacceptlab
#define YYABORT         goto yyabortlab
#define YYERROR         goto yyerrorlab
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `about`

```
#if defined __GNUC__ && ! defined __clang__ && ! defined __ICC && __GNUC__ * 100 + __GNUC_MINOR__ <= 408
    // Avoid a (spurious) G++ 4.8 warning abo...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `absence`

```
         if this state is a consistent state with a default action.
         Thus, detecting the absence of a lookahead is sufficient to
         dete...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `accept`

```

#define YYACCEPT        goto yyacceptlab
#define YYABORT         goto yyabortlab
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `accepted`

```
         one exception: it will still contain any token that will not be
         accepted due to an error action in a later state.
    */
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `account`

```

// A pseudo ostream that takes yydebug_ into account.
# define YYCDEBUG if (yydebug_) (*yycdebug_)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `action`

```

    /* If the proper action on seeing token YYLA.TYPE is to reduce or
       to detect an error, take that action.  */
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `actions`

```
            /* Start YYX at -YYN if negative to avoid negative indexes in
               YYCHECK.  In other words, skip the first -YYN actions for
   ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `added`

```

// This special exception was added by the Free Software Foundation in
// version 2.2 of Bison.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `after`

```

  /* Return YYSTR after stripping away unnecessary quotes and
     backslashes, so that it's suitable for yyerror.  The heuristic is
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `all`

```
// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
// under te...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `along`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `already`

```
       yynewstate, since the latter expects the semantical and the
       location values to have been already stored, initialize these
       stacks ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `always`

```
   If N is 0, then set CURRENT to the empty location which ends
   the previous symbol: RHS[0] (always defined).  */

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `and`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `any`

```
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `apostrophe`

```
     that double-quoting is unnecessary unless the string contains an
     apostrophe, a comma, or backslash (other than backslash-backslash).
     YY...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `appears`

```
    /* Pacify compilers when the user code never invokes YYERROR and
       the label yyerrorlab therefore never appears in user code.  */
    if (fal...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `append`

```
              else
                goto append;

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `applied`

```
      /* Variants are always initialized to an empty instance of the
         correct type. The default '$$ = $1' action is NOT applied
         when ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `are`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `array`

```
#if defined __GNUC__ && ! defined __clang__ && ! defined __ICC && __GNUC__ * 100 + __GNUC_MINOR__ <= 408
    // Avoid a (spurious) G++ 4.8 warning abo...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `assert`

```
               {
    assert(driver.operator_option_ == FulltextQueryOperatorOption::kInfinitySyntax);
    if (!(yystack_[1].value.as < std::unique_ptr...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `assume`

```
         report.  In that case, just report a simple "syntax error".
       - Don't assume there isn't a lookahead just because this state is
        ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `auto`

```
    } else {
        auto q = std::make_unique<OrQueryNode>();
        q->Add(std::move(yystack_[1].value.as < std::unique_ptr<QueryNode> > ()));
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `avoid`

```
          {
            /* Start YYX at -YYN if negative to avoid negative indexes in
               YYCHECK.  In other words, skip the first -YYN act...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `away`

```

  /* Return YYSTR after stripping away unnecessary quotes and
     backslashes, so that it's suitable for yyerror.  The heuristic is
```

[↑ Back to docs](search_parser_cpp_docs.md)


## B

### `Base`

```
#if 201103L <= YY_CPLUSPLUS
  template <typename Base>
  SearchParser::basic_symbol<Base>::basic_symbol (basic_symbol&& that)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Bison`

```
// A Bison parser, made by GNU Bison 3.5.1.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Build`

```

  /// Build a parser object.
  SearchParser::SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `backslash`

```
  /* Return YYSTR after stripping away unnecessary quotes and
     backslashes, so that it's suitable for yyerror.  The heuristic is
     that double-...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `backslashes`

```
  /* Return YYSTR after stripping away unnecessary quotes and
     backslashes, so that it's suitable for yyerror.  The heuristic is
     that double-...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `basic_filter`

```
      case 16: // term
      case 17: // basic_filter_boost
      case 18: // basic_filter
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `basic_filter_boost`

```
      case 16: // term
      case 17: // basic_filter_boost
      case 18: // basic_filter
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `basic_symbol`

```

  // basic_symbol.
#if 201103L <= YY_CPLUSPLUS
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `because`

```

          // Pop the current state because it cannot handle the error token.
          if (yystack_.size () == 1)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `been`

```
       yynewstate, since the latter expects the semantical and the
       location values to have been already stored, initialize these
       stacks ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `before`

```
         to perform extra reductions after fetching a lookahead from the
         scanner and before detecting a syntax error.  Thus, state merging
  ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `begin`

```
        {                                                               \
          (Current).begin  = YYRHSLOC (Rhs, 1).begin;                   \
  ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `being`

```
    int yyn;
    /// Length of the RHS of the rule being reduced.
    int yylen = 0;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `below`

```
    // Avoid a (spurious) G++ 4.8 warning about "array subscript is
    // below array bounds".
    if (yysym.empty ())
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `bison`

```
#   include <libintl.h> // FIXME: INFRINGES ON USER NAME SPACE.
#   define YY_(msgid) dgettext ("bison-runtime", msgid)
#  endif
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `blocks`

```

// Unqualified %code blocks.
#line 43 "search_parser.y"
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `bool`

```
  template <typename Base>
  bool
  SearchParser::basic_symbol<Base>::empty () const YY_NOEXCEPT
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `both`

```
  /*-------------------------------------------------------------.
  | yyerrlab1 -- common code for both syntax error and YYERROR.  |
  `-------------...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `bounds`

```
    // Avoid a (spurious) G++ 4.8 warning about "array subscript is
    // below array bounds".
    if (yysym.empty ())
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `break`

```
              yyr += *yyp;
              break;

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `but`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `by_state`

```

  // by_state.
  SearchParser::by_state::by_state () YY_NOEXCEPT
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `by_type`

```

  // by_type.
  SearchParser::by_type::by_type ()
```

[↑ Back to docs](search_parser_cpp_docs.md)


## C

### `CARAT`

```

      case 10: // CARAT
        value.move< float > (std::move (that.value));
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `CURRENT`

```
#define YYRHSLOC(Rhs, K) ((Rhs)[K].location)
/* YYLLOC_DEFAULT -- Set CURRENT to span from RHS[1] to RHS[N].
   If N is 0, then set CURRENT to the emp...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Caught`

```
          {
            YYCDEBUG << "Caught exception: " << yyexc.what() << '\n';
            error (yyexc);
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Cleanup`

```
    if (!yyla.empty ())
      yy_destroy_ ("Cleanup: discarding lookahead", yyla);

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Copyright`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Count`

```

    // Count tokens shifted since error; after three, turn off error status.
    if (yyerrstatus_)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Current`

```
# ifndef YYLLOC_DEFAULT
#  define YYLLOC_DEFAULT(Current, Rhs, N)                               \
    do                                              ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `can`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `cannot`

```

          // Pop the current state because it cannot handle the error token.
          if (yystack_.size () == 1)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `canonical`

```
         (from LALR or IELR) and default reductions corrupt the expected
         token list.  However, the list is correct for canonical LR with
    ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `case`

```
            {
            case '\'':
            case ',':
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `catch`

```
#if YY_EXCEPTIONS
        catch (const syntax_error& yyexc)
          {
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `caught`

```
      {
        YYCDEBUG << "Exception caught: cleaning lookahead and stack\n";
        // Do not try to display the values of the reclaimed symbols,
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `cause`

```
// the parser skeleton itself, you may (at your option) remove this
// special exception, which will cause the skeleton and the resulting
// Bison out...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `cerr`

```

# define YYCDEBUG if (false) std::cerr
# define YY_SYMBOL_PRINT(Title, Symbol)  YYUSE (Symbol)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `char`

```
  std::string
  SearchParser::yytnamerr_ (const char *yystr)
  {
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `check`

```
    int yyr = yypgoto_[yysym - yyntokens_] + yystate;
    if (0 <= yyr && yyr <= yylast_ && yycheck_[yyr] == yystate)
      return yytable_[yyr];
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `choice`

```
// part or all of the Bison parser skeleton and distribute that work
// under terms of your choice, so long as that work isn't itself a
// parser gene...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `clause`

```
      case 14: // query
      case 15: // clause
      case 16: // term
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `cleaning`

```
      {
        YYCDEBUG << "Exception caught: cleaning lookahead and stack\n";
        // Do not try to display the values of the reclaimed symbols,
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `clear`

```
#define yyerrok         (yyerrstatus_ = 0)
#define yyclearin       (yyla.clear ())

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `code`

```

// Unqualified %code blocks.
#line 43 "search_parser.y"
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `comes`

```
  /*-------------------------------------.
  | yyacceptlab -- YYACCEPT comes here.  |
  `-------------------------------------*/
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `comma`

```
     that double-quoting is unnecessary unless the string contains an
     apostrophe, a comma, or backslash (other than backslash-backslash).
     YY...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `common`

```
  /*-------------------------------------------------------------.
  | yyerrlab1 -- common code for both syntax error and YYERROR.  |
  `-------------...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `compiled`

```

// Whether we are compiled with exception support.
#ifndef YY_EXCEPTIONS
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `compiler`

```
  yyerrorlab:
    /* Pacify compilers when the user code never invokes YYERROR and
       the label yyerrorlab therefore never appears in user code.  ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `compilers`

```
  yyerrorlab:
    /* Pacify compilers when the user code never invokes YYERROR and
       the label yyerrorlab therefore never appears in user code.  ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `consider`

```

    /* There are many possibilities here to consider:
       - If this state is a consistent state with a default action, then
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `consistent`

```
    /* There are many possibilities here to consider:
       - If this state is a consistent state with a default action, then
         the only way t...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `const`

```
  std::string
  SearchParser::yytnamerr_ (const char *yystr)
  {
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `const_iterator`

```
    *yycdebug_ << "Stack now";
    for (stack_type::const_iterator
           i = yystack_.begin (),
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `contain`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `contains`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `copy`

```

// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `correct`

```
      /* Variants are always initialized to an empty instance of the
         correct type. The default '$$ = $1' action is NOT applied
         when ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `corrupt`

```
         scanner and before detecting a syntax error.  Thus, state merging
         (from LALR or IELR) and default reductions corrupt the expected
  ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `counter`

```

    // Avoid warnings with the error counter.
    #if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `course`

```
         yyla.  (However, yyla is currently not documented for users.)
       - Of course, the expected token list depends on states to have
         ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `cpp`

```

#line 64 "search_parser.cpp"

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `create`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `current`

```
  /*-----------------------------------------------------------.
  | yydefault -- do the default action for the current state.  |
  `-----------------...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `currently`

```
         non-default action, or user semantic action that manipulated
         yyla.  (However, yyla is currently not documented for users.)
       - ...
```

[↑ Back to docs](search_parser_cpp_docs.md)


## D

### `Default`

```

      // Default location.
      {
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Don`

```
         report.  In that case, just report a simple "syntax error".
       - Don't assume there isn't a lookahead just because this state is
        ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `debug`

```

// Enable debugging if requested.
#if YYDEBUG
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `debug_level`

```

  SearchParser::debug_level_type
  SearchParser::debug_level () const
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `debug_level_type`

```

  SearchParser::debug_level_type
  SearchParser::debug_level () const
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `debug_stream`

```
  std::ostream&
  SearchParser::debug_stream () const
  {
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `debugging`

```

// Enable debugging if requested.
#if YYDEBUG
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `decision`

```
  yybackup:
    // Try to take a decision without lookahead.
    yyn = yypact_[+yystack_[0].state];
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `decrements`

```
  yyerrlab1:
    yyerrstatus_ = 3;   // Each real token shifted decrements this.
    {
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `default`

```
            append:
            default:
              yyr += *yyp;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `default_field`

```
  /// Build a parser object.
  SearchParser::SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `default_field_yyarg`

```
  /// Build a parser object.
  SearchParser::SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `define`

```
    #undef yylex
    #define yylex scanner.yylex

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `defined`

```
    // Avoid warnings with the error counter.
    #if defined(__GNUC__) || defined(__clang__)
    #pragma GCC diagnostic ignored "-Wunused-but-set-var...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `depends`

```
         yyla.  (However, yyla is currently not documented for users.)
       - Of course, the expected token list depends on states to have
         ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `details`

```
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Public License for more details.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `detect`

```
    /* If the proper action on seeing token YYLA.TYPE is to reduce or
       to detect an error, take that action.  */
    yyn += yyla.type_get ();
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `detecting`

```
  /*--------------------------------------.
  | yyerrlab -- here on detecting error.  |
  `--------------------------------------*/
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `determine`

```
         Thus, detecting the absence of a lookahead is sufficient to
         determine that there is no unexpected or expected token to
         repo...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `dgettext`

```
#   include <libintl.h> // FIXME: INFRINGES ON USER NAME SPACE.
#   define YY_(msgid) dgettext ("bison-runtime", msgid)
#  endif
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `diagnostic`

```
    #if defined(__GNUC__) || defined(__clang__)
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `discard`

```
        /* If just tried and failed to reuse lookahead token after an
           error, discard it.  */

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `discarding`

```
          {
            yy_destroy_ ("Error: discarding", yyla);
            yyla.clear ();
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `display`

```
        YYCDEBUG << "Exception caught: cleaning lookahead and stack\n";
        // Do not try to display the values of the reclaimed symbols,
        ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `distribute`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `distributed`

```

// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `do_not_strip_quotes`

```
            case ',':
              goto do_not_strip_quotes;

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `documented`

```

// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `don`

```
         the only way this function was invoked is if the default action
         is an error action.  In that case, don't check for expected
        ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `double`

```
     backslashes, so that it's suitable for yyerror.  The heuristic is
     that double-quoting is unnecessary unless the string contains an
     apos...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `driver`

```
  /// Build a parser object.
  SearchParser::SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `driver_yyarg`

```
  /// Build a parser object.
  SearchParser::SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `due`

```
         one exception: it will still contain any token that will not be
         accepted due to an error action in a later state.
    */
```

[↑ Back to docs](search_parser_cpp_docs.md)


## E

### `ENABLE_NLS`

```
#ifndef YY_
# if defined YYENABLE_NLS && YYENABLE_NLS
#  if ENABLE_NLS
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Each`

```
  yyerrlab1:
    yyerrstatus_ = 3;   // Each real token shifted decrements this.
    {
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Else`

```

    // Else will try to reuse lookahead token after shifting the error token.
    goto yyerrlab1;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Enable`

```

// Enable debugging if requested.
#if YYDEBUG
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Entering`

```
  yynewstate:
    YYCDEBUG << "Entering state " << int (yystack_[0].state) << '\n';

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Error`

```

    // Error handling.
    int yynerrs_ = 0;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Exception`

```
      {
        YYCDEBUG << "Exception caught: cleaning lookahead and stack\n";
        // Do not try to display the values of the reclaimed symbols,
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `either`

```
// it under the terms of the GNU General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at yo...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `else`

```
#  define YY_EXCEPTIONS 0
# else
#  define YY_EXCEPTIONS 1
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `emplace`

```
      case 11: // STRING
        yylhs.value.emplace< InfString > ();
        break;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `emptied`

```
#if 201103L <= YY_CPLUSPLUS
    // that is emptied.
    that.state = empty_state;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `empty`

```
/* YYLLOC_DEFAULT -- Set CURRENT to span from RHS[1] to RHS[N].
   If N is 0, then set CURRENT to the empty location which ends
   the previous symbol...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `empty_state`

```
  SearchParser::by_state::by_state () YY_NOEXCEPT
    : state (empty_state)
  {}
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `empty_symbol`

```
  {
    return Base::type_get () == empty_symbol;
  }
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `end`

```
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `ended`

```

    /// The locations where the error started and ended.
    stack_symbol_type yyerror_range[3];
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `endif`

```
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `ends`

```
/* YYLLOC_DEFAULT -- Set CURRENT to span from RHS[1] to RHS[N].
   If N is 0, then set CURRENT to the empty location which ends
   the previous symbol...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `enum`

```
    // Its maximum.
    enum { YYERROR_VERBOSE_ARGS_MAXIMUM = 5 };
    // Arguments of yyformat.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `err_message`

```
namespace infinity{
void SearchParser::error(const location_type &l, const std::string &err_message) {
    std::cerr << "Error: " << err_message << " ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `error`

```

    // Avoid warnings with the error counter.
    #if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `error_token`

```
    {
      stack_symbol_type error_token;
      for (;;)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `especially`

```

// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `even`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `exception`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `expected`

```
  {
    // Number of reported tokens (one for the "unexpected", one per
    // "expected").
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `expecting`

```
        YYCASE_ (1, YY_("syntax error, unexpected %s"));
        YYCASE_ (2, YY_("syntax error, unexpected %s, expecting %s"));
        YYCASE_ (3, YY...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `expects`

```
    /* Initialize the stack.  The initial state will be set in
       yynewstate, since the latter expects the semantical and the
       location valu...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `explicitly`

```
  /*---------------------------------------------------.
  | yyerrorlab -- error raised explicitly by YYERROR.  |
  `---------------------------------...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `extra`

```
         correct lookahead information, and it depends on the parser not
         to perform extra reductions after fetching a lookahead from the
    ...
```

[↑ Back to docs](search_parser_cpp_docs.md)


## F

### `FITNESS`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `FIXME`

```
#  if ENABLE_NLS
#   include <libintl.h> // FIXME: INFRINGES ON USER NAME SPACE.
#   define YY_(msgid) dgettext ("bison-runtime", msgid)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `FOR`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `First`

```
  // YYTNAME[SYMBOL-NUM] -- String name of the symbol SYMBOL-NUM.
  // First, the terminals, then, starting at \a yyntokens_, nonterminals.
  const ch...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Foundation`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Free`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `FulltextQueryOperatorOption`

```
               {
    assert(driver.operator_option_ == FulltextQueryOperatorOption::kInfinitySyntax);
    if (!(yystack_[1].value.as < std::unique_ptr...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `failed`

```
      {
        /* If just tried and failed to reuse lookahead token after an
           error, discard it.  */
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `failure`

```

        // Return failure if at end of input.
        if (yyla.type_get () == yyeof_)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `false`

```
        }                                                               \
    while (false)
# endif
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `fetching`

```
         correct lookahead information, and it depends on the parser not
         to perform extra reductions after fetching a lookahead from the
    ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `field`

```
  /// Build a parser object.
  SearchParser::SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `file`

```
// special exception, which will cause the skeleton and the resulting
// Bison output files to be licensed under the GNU General Public
// License wit...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `files`

```
// special exception, which will cause the skeleton and the resulting
// Bison output files to be licensed under the GNU General Public
// License wit...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `finished`

```
  /*-----------------------------------------------------.
  | yyreturn -- parsing is finished, return the result.  |
  `-----------------------------...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `first`

```
            /* Start YYX at -YYN if negative to avoid negative indexes in
               YYCHECK.  In other words, skip the first -YYN actions for
   ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `float`

```
      case 10: // CARAT
        value.move< float > (std::move (that.value));
        break;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `for`

```

// Skeleton implementation for Bison LALR(1) parsers in C++

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `free`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `from`

```
#define YYRHSLOC(Rhs, K) ((Rhs)[K].location)
/* YYLLOC_DEFAULT -- Set CURRENT to span from RHS[1] to RHS[N].
   If N is 0, then set CURRENT to the emp...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `from_quoted_`

```
    std::string text = SearchDriver::Unescape(yystack_[0].value.as < InfString > ().text_);
    yylhs.value.as < std::unique_ptr<QueryNode> > () = dri...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `function`

```
       - If this state is a consistent state with a default action, then
         the only way this function was invoked is if the default action
    ...
```

[↑ Back to docs](search_parser_cpp_docs.md)


## G

### `GCC`

```
    #if defined(__GNUC__) || defined(__clang__)
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `GNU`

```
// A Bison parser, made by GNU Bison 3.5.1.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `General`

```
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Generate`

```

  // Generate an error message.
  std::string
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `generator`

```
// under terms of your choice, so long as that work isn't itself a
// parser generator using the skeleton or a modified version thereof
// as a parser...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `gnu`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `going`

```

  // Report on the debug stream that the rule \a yyrule is going to be reduced.
  void
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `goto`

```

#define YYACCEPT        goto yyacceptlab
#define YYABORT         goto yyabortlab
```

[↑ Back to docs](search_parser_cpp_docs.md)


## H

### `However`

```
         non-default action, or user semantic action that manipulated
         yyla.  (However, yyla is currently not documented for users.)
       - ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `handle`

```

          // Pop the current state because it cannot handle the error token.
          if (yystack_.size () == 1)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `handling`

```

    // Error handling.
    int yynerrs_ = 0;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `have`

```

// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `here`

```
// under terms of your choice, so long as that work isn't itself a
// parser generator using the skeleton or a modified version thereof
// as a parser...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `heuristic`

```
  /* Return YYSTR after stripping away unnecessary quotes and
     backslashes, so that it's suitable for yyerror.  The heuristic is
     that double-...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `hope`

```

// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `http`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_cpp_docs.md)


## I

### `IELR`

```
         scanner and before detecting a syntax error.  Thus, state merging
         (from LALR or IELR) and default reductions corrupt the expected
  ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `INFRINGES`

```
#  if ENABLE_NLS
#   include <libintl.h> // FIXME: INFRINGES ON USER NAME SPACE.
#   define YY_(msgid) dgettext ("bison-runtime", msgid)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Import`

```

    // Import modules for implementation
    import infinity_core;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Inc`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `InfString`

```
      case 11: // STRING
        value.move< InfString > (std::move (that.value));
        break;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Initialize`

```

    /* Initialize the stack.  The initial state will be set in
       yynewstate, since the latter expects the semantical and the
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Its`

```
    std::ptrdiff_t yycount = 0;
    // Its maximum.
    enum { YYERROR_VERBOSE_ARGS_MAXIMUM = 5 };
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `i_end`

```
           i = yystack_.begin (),
           i_end = yystack_.end ();
         i != i_end; ++i)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `ifndef`

```

#ifndef YY_
# if defined YYENABLE_NLS && YYENABLE_NLS
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `ignored`

```
    #if defined(__GNUC__) || defined(__clang__)
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `implementation`

```

// Skeleton implementation for Bison LALR(1) parsers in C++

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `implied`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `import`

```
    // Import modules for implementation
    import infinity_core;
    import search_scanner;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `include`

```

#include "search_parser.h"

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `inconsistent`

```
         a consistent state with a default action.  There might have
         been a previous inconsistent state, consistent state with a
         non...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `indexes`

```
          {
            /* Start YYX at -YYN if negative to avoid negative indexes in
               YYCHECK.  In other words, skip the first -YYN act...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `infinity`

```
    // Import modules for implementation
    import infinity_core;
    import search_scanner;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `infinity_core`

```
    // Import modules for implementation
    import infinity_core;
    import search_scanner;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `information`

```
       - Of course, the expected token list depends on states to have
         correct lookahead information, and it depends on the parser not
       ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `initial`

```

    /* Initialize the stack.  The initial state will be set in
       yynewstate, since the latter expects the semantical and the
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `initialize`

```
       yynewstate, since the latter expects the semantical and the
       location values to have been already stored, initialize these
       stacks ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `initialized`

```
      yylhs.state = yy_lr_goto_state_ (yystack_[yylen].state, yyr1_[yyn]);
      /* Variants are always initialized to an empty instance of the
      ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `input`

```

        // Return failure if at end of input.
        if (yyla.type_get () == yyeof_)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `instance`

```
      yylhs.state = yy_lr_goto_state_ (yystack_[yylen].state, yyr1_[yyn]);
      /* Variants are always initialized to an empty instance of the
      ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `int`

```
#  if ENABLE_NLS
#   include <libintl.h> // FIXME: INFRINGES ON USER NAME SPACE.
#   define YY_(msgid) dgettext ("bison-runtime", msgid)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `into`

```

// A pseudo ostream that takes yydebug_ into account.
# define YYCDEBUG if (yydebug_) (*yycdebug_)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `invoked`

```
       - If this state is a consistent state with a default action, then
         the only way this function was invoked is if the default action
    ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `invokes`

```
  yyerrorlab:
    /* Pacify compilers when the user code never invokes YYERROR and
       the label yyerrorlab therefore never appears in user code.  ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `iostream`

```

    #include <iostream>
    #include <sstream>
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `isn`

```
// part or all of the Bison parser skeleton and distribute that work
// under terms of your choice, so long as that work isn't itself a
// parser gene...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `itself`

```
// part or all of the Bison parser skeleton and distribute that work
// under terms of your choice, so long as that work isn't itself a
// parser gene...
```

[↑ Back to docs](search_parser_cpp_docs.md)


## J

### `just`

```
      {
        /* If just tried and failed to reuse lookahead token after an
           error, discard it.  */
```

[↑ Back to docs](search_parser_cpp_docs.md)


## L

### `LALR`

```

// Skeleton implementation for Bison LALR(1) parsers in C++

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `LPAREN`

```
  {
  "\"end of file\"", "error", "$undefined", "AND", "OR", "NOT", "LPAREN",
  "RPAREN", "OP_COLON", "TILDE", "CARAT", "STRING", "$accept",
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Length`

```
    int yyn;
    /// Length of the RHS of the rule being reduced.
    int yylen = 0;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `License`

```
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `label`

```
    /* Pacify compilers when the user code never invokes YYERROR and
       the label yyerrorlab therefore never appears in user code.  */
    if (fal...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `larger`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `later`

```
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `latter`

```
    /* Initialize the stack.  The initial state will be set in
       yynewstate, since the latter expects the semantical and the
       location valu...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `libintl`

```
#  if ENABLE_NLS
#   include <libintl.h> // FIXME: INFRINGES ON USER NAME SPACE.
#   define YY_(msgid) dgettext ("bison-runtime", msgid)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `licensed`

```
// special exception, which will cause the skeleton and the resulting
// Bison output files to be licensed under the GNU General Public
// License wit...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `licenses`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `line`

```
// Unqualified %code blocks.
#line 43 "search_parser.y"

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `list`

```
         yyla.  (However, yyla is currently not documented for users.)
       - Of course, the expected token list depends on states to have
         ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `location`

```

#define YYRHSLOC(Rhs, K) ((Rhs)[K].location)
/* YYLLOC_DEFAULT -- Set CURRENT to span from RHS[1] to RHS[N].
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `location_type`

```
namespace infinity{
void SearchParser::error(const location_type &l, const std::string &err_message) {
    std::cerr << "Error: " << err_message << " ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `locations`

```

    /// The locations where the error started and ended.
    stack_symbol_type yyerror_range[3];
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `long`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `lookahead`

```

    /// The lookahead symbol.
    symbol_type yyla;
```

[↑ Back to docs](search_parser_cpp_docs.md)


## M

### `MERCHANTABILITY`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `MultiplyWeight`

```
    if (yylhs.value.as < std::unique_ptr<QueryNode> > ()) {
        yylhs.value.as < std::unique_ptr<QueryNode> > ()->MultiplyWeight(yystack_[0].value...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `macros`

```

// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `made`

```
// A Bison parser, made by GNU Bison 3.5.1.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `make_unique`

```
    } else {
        auto q = std::make_unique<OrQueryNode>();
        q->Add(std::move(yystack_[1].value.as < std::unique_ptr<QueryNode> > ()));
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `manipulated`

```
         been a previous inconsistent state, consistent state with a
         non-default action, or user semantic action that manipulated
         yy...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `many`

```

    /* There are many possibilities here to consider:
       - If this state is a consistent state with a default action, then
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `maximum`

```
    std::ptrdiff_t yycount = 0;
    // Its maximum.
    enum { YYERROR_VERBOSE_ARGS_MAXIMUM = 5 };
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `may`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `merging`

```
         to perform extra reductions after fetching a lookahead from the
         scanner and before detecting a syntax error.  Thus, state merging
  ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `message`

```

  // Generate an error message.
  std::string
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `might`

```
        // Do not try to display the values of the reclaimed symbols,
        // as their printers might throw an exception.
        if (!yyla.empty (...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `modified`

```
// under terms of your choice, so long as that work isn't itself a
// parser generator using the skeleton or a modified version thereof
// as a parser...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `modify`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `modules`

```

    // Import modules for implementation
    import infinity_core;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `more`

```
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Public License for more details.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `move`

```
// as a parser skeleton.  Alternatively, if you modify or redistribute
// the parser skeleton itself, you may (at your option) remove this
// special ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `msgid`

```
#   include <libintl.h> // FIXME: INFRINGES ON USER NAME SPACE.
#   define YY_(msgid) dgettext ("bison-runtime", msgid)
#  endif
```

[↑ Back to docs](search_parser_cpp_docs.md)


## N

### `NAME`

```
#  if ENABLE_NLS
#   include <libintl.h> // FIXME: INFRINGES ON USER NAME SPACE.
#   define YY_(msgid) dgettext ("bison-runtime", msgid)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `NOT`

```

  SearchParser::syntax_error::~syntax_error () YY_NOEXCEPT YY_NOTHROW
  {}
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `NUM`

```

  // YYTNAME[SYMBOL-NUM] -- String name of the symbol SYMBOL-NUM.
  // First, the terminals, then, starting at \a yyntokens_, nonterminals.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Next`

```
      }
    YY_SYMBOL_PRINT ("Next token is", yyla);

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `NotQueryNode`

```
    } else {
        auto query = std::make_unique<NotQueryNode>();
        query->Add(std::move(yystack_[0].value.as < std::unique_ptr<QueryNode> > (...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Number`

```
  {
    // Number of reported tokens (one for the "unexpected", one per
    // "expected").
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `name`

```

// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `namespace`

```
#line 10 "search_parser.y"
namespace infinity {
#line 156 "search_parser.cpp"
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `negative`

```
          {
            /* Start YYX at -YYN if negative to avoid negative indexes in
               YYCHECK.  In other words, skip the first -YYN act...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `never`

```
  yyerrorlab:
    /* Pacify compilers when the user code never invokes YYERROR and
       the label yyerrorlab therefore never appears in user code.  ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `new`

```
    /* Initialize the stack.  The initial state will be set in
       yynewstate, since the latter expects the semantical and the
       location valu...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `non`

```
         is an error action.  In that case, don't check for expected
         tokens because there are none.
       - The only way there can be no loo...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `none`

```
         is an error action.  In that case, don't check for expected
         tokens because there are none.
       - The only way there can be no loo...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `nonterminals`

```
  // YYTNAME[SYMBOL-NUM] -- String name of the symbol SYMBOL-NUM.
  // First, the terminals, then, starting at \a yyntokens_, nonterminals.
  const ch...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `not`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `now`

```
  {
    *yycdebug_ << "Stack now";
    for (stack_type::const_iterator
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `nterm`

```
#endif
    yyo << (yytype < yyntokens_ ? "token" : "nterm")
        << ' ' << yytname_[yytype] << " ("
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `nullptr`

```
    if (!(yystack_[0].value.as < std::unique_ptr<QueryNode> > ())) {
        yylhs.value.as < std::unique_ptr<QueryNode> > () = nullptr;
    } else {
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `number`

```

  SearchParser::symbol_number_type
  SearchParser::by_state::type_get () const YY_NOEXCEPT
```

[↑ Back to docs](search_parser_cpp_docs.md)


## O

### `OP_COLON`

```
  "\"end of file\"", "error", "$undefined", "AND", "OR", "NOT", "LPAREN",
  "RPAREN", "OP_COLON", "TILDE", "CARAT", "STRING", "$accept",
  "topLevelQu...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `OrQueryNode`

```
    } else {
        auto q = std::make_unique<OrQueryNode>();
        q->Add(std::move(yystack_[1].value.as < std::unique_ptr<QueryNode> > ()));
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `object`

```

  /// Build a parser object.
  SearchParser::SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `off`

```

    // Count tokens shifted since error; after three, turn off error status.
    if (yyerrstatus_)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `one`

```
  {
    // Number of reported tokens (one for the "unexpected", one per
    // "expected").
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `only`

```
       - If this state is a consistent state with a default action, then
         the only way this function was invoked is if the default action
    ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `operator`

```
  SearchParser::stack_symbol_type&
  SearchParser::stack_symbol_type::operator= (const stack_symbol_type& that)
  {
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `operator_option_`

```
               {
    assert(driver.operator_option_ == FulltextQueryOperatorOption::kInfinitySyntax);
    if (!(yystack_[1].value.as < std::unique_ptr...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `option`

```
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `org`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `ostream`

```

    #include <iostream>
    #include <sstream>
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `other`

```
     that double-quoting is unnecessary unless the string contains an
     apostrophe, a comma, or backslash (other than backslash-backslash).
     YY...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `output`

```
// special exception, which will cause the skeleton and the resulting
// Bison output files to be licensed under the GNU General Public
// License wit...
```

[↑ Back to docs](search_parser_cpp_docs.md)


## P

### `PARTICULAR`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `PURPOSE`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Pacify`

```
  yyerrorlab:
    /* Pacify compilers when the user code never invokes YYERROR and
       the label yyerrorlab therefore never appears in user code.  ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Perform`

```

      // Perform the reduction.
      YY_REDUCE_PRINT (yyn);
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Pop`

```

          // Pop the current state because it cannot handle the error token.
          if (yystack_.size () == 1)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Print`

```

  // Print the state stack on the debug stream.
  void
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Public`

```
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `parse`

```
// A Bison parser, made by GNU Bison 3.5.1.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `parse_result`

```
  /// Build a parser object.
  SearchParser::SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `parse_result_yyarg`

```
  /// Build a parser object.
  SearchParser::SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `parser`

```
// A Bison parser, made by GNU Bison 3.5.1.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `parsers`

```

// Skeleton implementation for Bison LALR(1) parsers in C++

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `parsing`

```
  /*-----------------------------------------------------.
  | yyreturn -- parsing is finished, return the result.  |
  `-----------------------------...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `part`

```
// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
// under te...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `per`

```
  {
    super_type::move (s);
    switch (this->type_get ())
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `perform`

```
         correct lookahead information, and it depends on the parser not
         to perform extra reductions after fetching a lookahead from the
    ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `pop`

```
  void
  SearchParser::yypop_ (int n)
  {
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `popping`

```
          yyerror_range[1].location = yystack_[0].location;
          yy_destroy_ ("Error: popping", yystack_[0]);
          yypop_ ();
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `possibilities`

```

    /* There are many possibilities here to consider:
       - If this state is a consistent state with a default action, then
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `pragma`

```
    #if defined(__GNUC__) || defined(__clang__)
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `present`

```
         tokens because there are none.
       - The only way there can be no lookahead present (in yyla) is
         if this state is a consistent st...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `previous`

```
   If N is 0, then set CURRENT to the empty location which ends
   the previous symbol: RHS[0] (always defined).  */

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `primary`

```
       location values to have been already stored, initialize these
       stacks with a primary value.  */
    yystack_.clear ();
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `printers`

```
        // Do not try to display the values of the reclaimed symbols,
        // as their printers might throw an exception.
        if (!yyla.empty (...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `private`

```
// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `program`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `proper`

```

    /* If the proper action on seeing token YYLA.TYPE is to reduce or
       to detect an error, take that action.  */
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `pseudo`

```

// A pseudo ostream that takes yydebug_ into account.
# define YYCDEBUG if (yydebug_) (*yycdebug_)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `ptrdiff_t`

```
    // "expected").
    std::ptrdiff_t yycount = 0;
    // Its maximum.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `published`

```
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `push`

```
  void
  SearchParser::yypush_ (const char* m, YY_MOVE_REF (stack_symbol_type) sym)
  {
```

[↑ Back to docs](search_parser_cpp_docs.md)


## Q

### `QueryNode`

```
  /// Build a parser object.
  SearchParser::SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `query`

```
      case 13: // topLevelQuery
      case 14: // query
      case 15: // clause
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `quotes`

```

  /* Return YYSTR after stripping away unnecessary quotes and
     backslashes, so that it's suitable for yyerror.  The heuristic is
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `quoting`

```
     backslashes, so that it's suitable for yyerror.  The heuristic is
     that double-quoting is unnecessary unless the string contains an
     apos...
```

[↑ Back to docs](search_parser_cpp_docs.md)


## R

### `RHS`

```

#define YYRHSLOC(Rhs, K) ((Rhs)[K].location)
/* YYLLOC_DEFAULT -- Set CURRENT to span from RHS[1] to RHS[N].
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `RPAREN`

```
  "\"end of file\"", "error", "$undefined", "AND", "OR", "NOT", "LPAREN",
  "RPAREN", "OP_COLON", "TILDE", "CARAT", "STRING", "$accept",
  "topLevelQu...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Read`

```

    // Read a lookahead token.
    if (yyla.empty ())
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Reading`

```
      {
        YYCDEBUG << "Reading a token: ";
#if YY_EXCEPTIONS
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Reduce`

```

    // Reduce or error.
    yyn = yytable_[yyn];
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Reducing`

```
    // Print the symbols being reduced, and their result.
    *yycdebug_ << "Reducing stack by rule " << yyrule - 1
               << " (line " << yyl...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Report`

```

  // Report on the debug stream that the rule \a yyrule is going to be reduced.
  void
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Return`

```

  /* Return YYSTR after stripping away unnecessary quotes and
     backslashes, so that it's suitable for yyerror.  The heuristic is
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Rhs`

```

#define YYRHSLOC(Rhs, K) ((Rhs)[K].location)
/* YYLLOC_DEFAULT -- Set CURRENT to span from RHS[1] to RHS[N].
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Rule`

```

# define YY_REDUCE_PRINT(Rule)          \
  do {                                  \
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `raised`

```
  /*---------------------------------------------------.
  | yyerrorlab -- error raised explicitly by YYERROR.  |
  `---------------------------------...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `range`

```
    /// The locations where the error started and ended.
    stack_symbol_type yyerror_range[3];

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `real`

```
  yyerrlab1:
    yyerrstatus_ = 3;   // Each real token shifted decrements this.
    {
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `received`

```

// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `reclaim`

```

    /* Do not reclaim the symbols of the rule whose action triggered
       this YYERROR.  */
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `reclaimed`

```
        YYCDEBUG << "Exception caught: cleaning lookahead and stack\n";
        // Do not try to display the values of the reclaimed symbols,
        ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `recovering`

```
  yyerrlab:
    // If not already recovering from an error, report this error.
    if (!yyerrstatus_)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `redistribute`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `reduce`

```
    if (yydebug_)                       \
      yy_reduce_print_ (Rule);          \
  } while (false)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `reduced`

```
    int yyn;
    /// Length of the RHS of the rule being reduced.
    int yylen = 0;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `reduction`

```
  /*-----------------------------.
  | yyreduce -- do a reduction.  |
  `-----------------------------*/
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `reductions`

```
         correct lookahead information, and it depends on the parser not
         to perform extra reductions after fetching a lookahead from the
    ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `rely`

```
// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `remove`

```
// as a parser skeleton.  Alternatively, if you modify or redistribute
// the parser skeleton itself, you may (at your option) remove this
// special ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `report`

```
  yyerrlab:
    // If not already recovering from an error, report this error.
    if (!yyerrstatus_)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `reported`

```
  {
    // Number of reported tokens (one for the "unexpected", one per
    // "expected").
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `requested`

```

// Enable debugging if requested.
#if YYDEBUG
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `result`

```
// the parser skeleton itself, you may (at your option) remove this
// special exception, which will cause the skeleton and the resulting
// Bison out...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `resulting`

```
// the parser skeleton itself, you may (at your option) remove this
// special exception, which will cause the skeleton and the resulting
// Bison out...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `return`

```
            case '"':
              return yyr;
            }
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `reuse`

```
      {
        /* If just tried and failed to reuse lookahead token after an
           error, discard it.  */
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `rule`

```
    int yyn;
    /// Length of the RHS of the rule being reduced.
    int yylen = 0;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `runtime`

```
#   include <libintl.h> // FIXME: INFRINGES ON USER NAME SPACE.
#   define YY_(msgid) dgettext ("bison-runtime", msgid)
#  endif
```

[↑ Back to docs](search_parser_cpp_docs.md)


## S

### `SPACE`

```
#  if ENABLE_NLS
#   include <libintl.h> // FIXME: INFRINGES ON USER NAME SPACE.
#   define YY_(msgid) dgettext ("bison-runtime", msgid)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `STRING`

```
    {
      case 11: // STRING
        value.move< InfString > (std::move (that.value));
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `SYMBOL`

```

# define YY_SYMBOL_PRINT(Title, Symbol)         \
  do {                                          \
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `SearchDriver`

```
  /// Build a parser object.
  SearchParser::SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `SearchParser`

```
  std::string
  SearchParser::yytnamerr_ (const char *yystr)
  {
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `SearchScanner`

```
  /// Build a parser object.
  SearchParser::SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `See`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Set`

```
#define YYRHSLOC(Rhs, K) ((Rhs)[K].location)
/* YYLLOC_DEFAULT -- Set CURRENT to span from RHS[1] to RHS[N].
   If N is 0, then set CURRENT to the emp...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Shift`

```

    // Shift the lookahead token.
    yypush_ ("Shifting", state_type (yyn), YY_MOVE (yyla));
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Shifting`

```
    // Shift the lookahead token.
    yypush_ ("Shifting", state_type (yyn), YY_MOVE (yyla));
    goto yynewstate;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Skeleton`

```

// Skeleton implementation for Bison LALR(1) parsers in C++

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Software`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Stack`

```
  {
    *yycdebug_ << "Stack now";
    for (stack_type::const_iterator
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Start`

```
      {
    YYCDEBUG << "Starting parse\n";

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Starting`

```
      {
    YYCDEBUG << "Starting parse\n";

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Stay`

```
            int yyxbegin = yyn < 0 ? -yyn : 0;
            // Stay within bounds of both yycheck and yytname.
            int yychecklim = yylast_ - y...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `String`

```
      case 11: // STRING
        value.move< InfString > (std::move (that.value));
        break;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Symbol`

```

# define YY_SYMBOL_PRINT(Title, Symbol)         \
  do {                                          \
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `scanner`

```
    import infinity_core;
    import search_scanner;

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `scanner_yyarg`

```
  /// Build a parser object.
  SearchParser::SearchParser (SearchScanner &scanner_yyarg, const SearchDriver &driver_yyarg, const std::string &default_...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `search_parser`

```

#include "search_parser.h"

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `search_scanner`

```
    import infinity_core;
    import search_scanner;

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `see`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `seeing`

```

    /* If the proper action on seeing token YYLA.TYPE is to reduce or
       to detect an error, take that action.  */
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `semantic`

```
    /* Initialize the stack.  The initial state will be set in
       yynewstate, since the latter expects the semantical and the
       location valu...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `semantical`

```
    /* Initialize the stack.  The initial state will be set in
       yynewstate, since the latter expects the semantical and the
       location valu...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `set`

```
    #if defined(__GNUC__) || defined(__clang__)
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `set_debug_level`

```
  void
  SearchParser::set_debug_level (debug_level_type l)
  {
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `set_debug_stream`

```
  void
  SearchParser::set_debug_stream (std::ostream& o)
  {
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `shifted`

```

    // Count tokens shifted since error; after three, turn off error status.
    if (yyerrstatus_)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `shifting`

```

    // Else will try to reuse lookahead token after shifting the error token.
    goto yyerrlab1;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `should`

```

// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `signed`

```
      case 9: // TILDE
        value.move< unsigned long > (std::move (that.value));
        break;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `simple`

```
         determine that there is no unexpected or expected token to
         report.  In that case, just report a simple "syntax error".
       - Don'...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `since`

```
    /* Initialize the stack.  The initial state will be set in
       yynewstate, since the latter expects the semantical and the
       location valu...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `size`

```
          // Pop the current state because it cannot handle the error token.
          if (yystack_.size () == 1)
            YYABORT;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `skeleton`

```
// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
// under te...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `skip`

```
            /* Start YYX at -YYN if negative to avoid negative indexes in
               YYCHECK.  In other words, skip the first -YYN actions for
   ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `slice`

```
      {
        stack_type::slice range (yystack_, yylen);
        YYLLOC_DEFAULT (yylhs.location, range, yylen);
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `software`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `span`

```
#define YYRHSLOC(Rhs, K) ((Rhs)[K].location)
/* YYLLOC_DEFAULT -- Set CURRENT to span from RHS[1] to RHS[N].
   If N is 0, then set CURRENT to the emp...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `special`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `spurious`

```
#if defined __GNUC__ && ! defined __clang__ && ! defined __ICC && __GNUC__ * 100 + __GNUC_MINOR__ <= 408
    // Avoid a (spurious) G++ 4.8 warning abo...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `sstream`

```
    #include <iostream>
    #include <sstream>
    #include <string>
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `stack`

```
    if (yydebug_)                       \
      yystack_print_ ();                \
  } while (false)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `stack_symbol_type`

```

  SearchParser::stack_symbol_type::stack_symbol_type ()
  {}
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `stack_type`

```
      {
        stack_type::slice range (yystack_, yylen);
        YYLLOC_DEFAULT (yylhs.location, range, yylen);
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `stacks`

```
       location values to have been already stored, initialize these
       stacks with a primary value.  */
    yystack_.clear ();
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `start`

```

// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `started`

```

    /// The locations where the error started and ended.
    stack_symbol_type yyerror_range[3];
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `starting`

```
  // YYTNAME[SYMBOL-NUM] -- String name of the symbol SYMBOL-NUM.
  // First, the terminals, then, starting at \a yyntokens_, nonterminals.
  const ch...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `state`

```

  // by_state.
  SearchParser::by_state::by_state () YY_NOEXCEPT
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `state_type`

```

  SearchParser::by_state::by_state (state_type s) YY_NOEXCEPT
    : state (s)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `states`

```
         yyla.  (However, yyla is currently not documented for users.)
       - Of course, the expected token list depends on states to have
         ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `static_cast`

```
# define YY_SYMBOL_PRINT(Title, Symbol)  YYUSE (Symbol)
# define YY_REDUCE_PRINT(Rule)           static_cast<void> (0)
# define YY_STACK_PRINT()      ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `status`

```

#define yyerrok         (yyerrstatus_ = 0)
#define yyclearin       (yyla.clear ())
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `std`

```

# define YYCDEBUG if (false) std::cerr
# define YY_SYMBOL_PRINT(Title, Symbol)  YYUSE (Symbol)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `still`

```
         token list.  However, the list is correct for canonical LR with
         one exception: it will still contain any token that will not be
    ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `stored`

```
       yynewstate, since the latter expects the semantical and the
       location values to have been already stored, initialize these
       stacks ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `stream`

```

    #include <iostream>
    #include <sstream>
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `string`

```
    #include <sstream>
    #include <string>
    #include <vector>
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `stripping`

```

  /* Return YYSTR after stripping away unnecessary quotes and
     backslashes, so that it's suitable for yyerror.  The heuristic is
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `subscript`

```
#if defined __GNUC__ && ! defined __clang__ && ! defined __ICC && __GNUC__ * 100 + __GNUC_MINOR__ <= 408
    // Avoid a (spurious) G++ 4.8 warning abo...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `sufficient`

```
         if this state is a consistent state with a default action.
         Thus, detecting the absence of a lookahead is sufficient to
         dete...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `suitable`

```
  /* Return YYSTR after stripping away unnecessary quotes and
     backslashes, so that it's suitable for yyerror.  The heuristic is
     that double-...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `super_type`

```
  {
    super_type::move (s);
    switch (this->type_get ())
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `support`

```

// Whether we are compiled with exception support.
#ifndef YY_EXCEPTIONS
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `switch`

```
        for (;;)
          switch (*++yyp)
            {
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `sym`

```
   If N is 0, then set CURRENT to the empty location which ends
   the previous symbol: RHS[0] (always defined).  */

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `symbol`

```
   If N is 0, then set CURRENT to the empty location which ends
   the previous symbol: RHS[0] (always defined).  */

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `symbol_number_type`

```

  SearchParser::symbol_number_type
  SearchParser::by_state::type_get () const YY_NOEXCEPT
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `symbol_type`

```

  SearchParser::stack_symbol_type::stack_symbol_type ()
  {}
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `symbols`

```

    /* Do not reclaim the symbols of the rule whose action triggered
       this YYERROR.  */
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `syntax`

```

  SearchParser::syntax_error::~syntax_error () YY_NOEXCEPT YY_NOTHROW
  {}
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `syntax_error`

```

  SearchParser::syntax_error::~syntax_error () YY_NOEXCEPT YY_NOTHROW
  {}
```

[↑ Back to docs](search_parser_cpp_docs.md)


## T

### `TILDE`

```

      case 9: // TILDE
        value.move< unsigned long > (std::move (that.value));
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `TYPE`

```

    /* If the proper action on seeing token YYLA.TYPE is to reduce or
       to detect an error, take that action.  */
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `The`

```
  /* Return YYSTR after stripping away unnecessary quotes and
     backslashes, so that it's suitable for yyerror.  The heuristic is
     that double-...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `There`

```

    /* There are many possibilities here to consider:
       - If this state is a consistent state with a default action, then
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `This`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Thus`

```
         if this state is a consistent state with a default action.
         Thus, detecting the absence of a lookahead is sufficient to
         dete...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Title`

```

# define YY_SYMBOL_PRINT(Title, Symbol)         \
  do {                                          \
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Try`

```
  yybackup:
    // Try to take a decision without lookahead.
    yyn = yypact_[+yystack_[0].state];
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `take`

```

// A pseudo ostream that takes yydebug_ into account.
# define YYCDEBUG if (yydebug_) (*yycdebug_)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `taken`

```
     apostrophe, a comma, or backslash (other than backslash-backslash).
     YYSTR is taken from yytname.  */
  std::string
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `takes`

```

// A pseudo ostream that takes yydebug_ into account.
# define YYCDEBUG if (yydebug_) (*yycdebug_)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `template`

```
#if 201103L <= YY_CPLUSPLUS
  template <typename Base>
  SearchParser::basic_symbol<Base>::basic_symbol (basic_symbol&& that)
```

[↑ Back to docs](search_parser_cpp_docs.md)


## U

### `USER`

```
#  if ENABLE_NLS
#   include <libintl.h> // FIXME: INFRINGES ON USER NAME SPACE.
#   define YY_(msgid) dgettext ("bison-runtime", msgid)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Undocumented`

```

// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Unescape`

```
    }
    std::string text = SearchDriver::Unescape(yystack_[0].value.as < InfString > ().text_);
    yylhs.value.as < std::unique_ptr<QueryNode> > ()...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Unqualified`

```

// Unqualified %code blocks.
#line 43 "search_parser.y"
```

[↑ Back to docs](search_parser_cpp_docs.md)


## V

### `Variants`

```
      yylhs.state = yy_lr_goto_state_ (yystack_[yylen].state, yyr1_[yyn]);
      /* Variants are always initialized to an empty instance of the
      ...
```

[↑ Back to docs](search_parser_cpp_docs.md)


## W

### `WARRANTY`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `WITHOUT`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Whether`

```

// Whether we are compiled with exception support.
#ifndef YY_EXCEPTIONS
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `Wunused`

```
    #if defined(__GNUC__) || defined(__clang__)
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
```

[↑ Back to docs](search_parser_cpp_docs.md)


## Y

### `YYABORT`

```
#define YYACCEPT        goto yyacceptlab
#define YYABORT         goto yyabortlab
#define YYERROR         goto yyerrorlab
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYACCEPT`

```

#define YYACCEPT        goto yyacceptlab
#define YYABORT         goto yyabortlab
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYCASE_`

```
      {
#define YYCASE_(N, S)                         \
        case N:                               \
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYCDEBUG`

```
// A pseudo ostream that takes yydebug_ into account.
# define YYCDEBUG if (yydebug_) (*yycdebug_)

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYCHECK`

```
            /* Start YYX at -YYN if negative to avoid negative indexes in
               YYCHECK.  In other words, skip the first -YYN actions for
   ...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYDEBUG`

```
// Enable debugging if requested.
#if YYDEBUG

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYENABLE_NLS`

```
#ifndef YY_
# if defined YYENABLE_NLS && YYENABLE_NLS
#  if ENABLE_NLS
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYERROR`

```
#define YYABORT         goto yyabortlab
#define YYERROR         goto yyerrorlab
#define YYRECOVERING()  (!!yyerrstatus_)
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYERROR_VERBOSE_ARGS_MAXIMUM`

```
    // Its maximum.
    enum { YYERROR_VERBOSE_ARGS_MAXIMUM = 5 };
    // Arguments of yyformat.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYLA`

```

    /* If the proper action on seeing token YYLA.TYPE is to reduce or
       to detect an error, take that action.  */
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYLLOC_DEFAULT`

```
#define YYRHSLOC(Rhs, K) ((Rhs)[K].location)
/* YYLLOC_DEFAULT -- Set CURRENT to span from RHS[1] to RHS[N].
   If N is 0, then set CURRENT to the emp...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYN`

```
          {
            /* Start YYX at -YYN if negative to avoid negative indexes in
               YYCHECK.  In other words, skip the first -YYN act...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYRECOVERING`

```
#define YYERROR         goto yyerrorlab
#define YYRECOVERING()  (!!yyerrstatus_)

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYRHSLOC`

```

#define YYRHSLOC(Rhs, K) ((Rhs)[K].location)
/* YYLLOC_DEFAULT -- Set CURRENT to span from RHS[1] to RHS[N].
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYSTR`

```

  /* Return YYSTR after stripping away unnecessary quotes and
     backslashes, so that it's suitable for yyerror.  The heuristic is
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYTNAME`

```

  // YYTNAME[SYMBOL-NUM] -- String name of the symbol SYMBOL-NUM.
  // First, the terminals, then, starting at \a yyntokens_, nonterminals.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYUSE`

```
# define YYCDEBUG if (false) std::cerr
# define YY_SYMBOL_PRINT(Title, Symbol)  YYUSE (Symbol)
# define YY_REDUCE_PRINT(Rule)           static_cast<vo...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YYX`

```
          {
            /* Start YYX at -YYN if negative to avoid negative indexes in
               YYCHECK.  In other words, skip the first -YYN act...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YY_`

```

// Undocumented macros, especially those whose name start with YY_,
// are private implementation details.  Do not rely on them.
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YY_CPLUSPLUS`

```
  // basic_symbol.
#if 201103L <= YY_CPLUSPLUS
  template <typename Base>
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YY_EXCEPTIONS`

```
// Whether we are compiled with exception support.
#ifndef YY_EXCEPTIONS
# if defined __GNUC__ && !defined __EXCEPTIONS
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YY_MOVE`

```
      case 11: // STRING
        value.copy< InfString > (YY_MOVE (that.value));
        break;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YY_MOVE_OR_COPY`

```
      case 11: // STRING
        value.YY_MOVE_OR_COPY< InfString > (YY_MOVE (that.value));
        break;
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YY_MOVE_REF`

```

  SearchParser::stack_symbol_type::stack_symbol_type (state_type s, YY_MOVE_REF (symbol_type) that)
    : super_type (s, YY_MOVE (that.location))
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YY_NOEXCEPT`

```

  SearchParser::syntax_error::~syntax_error () YY_NOEXCEPT YY_NOTHROW
  {}
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YY_NOTHROW`

```

  SearchParser::syntax_error::~syntax_error () YY_NOEXCEPT YY_NOTHROW
  {}
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YY_NULLPTR`

```
    yystack_.clear ();
    yypush_ (YY_NULLPTR, 0, YY_MOVE (yyla));

```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YY_REDUCE_PRINT`

```

# define YY_REDUCE_PRINT(Rule)          \
  do {                                  \
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YY_RVREF`

```

  SearchParser::stack_symbol_type::stack_symbol_type (YY_RVREF (stack_symbol_type) that)
    : super_type (YY_MOVE (that.state), YY_MOVE (that.locati...
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YY_STACK_PRINT`

```

# define YY_STACK_PRINT()               \
  do {                                  \
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `YY_SYMBOL_PRINT`

```

# define YY_SYMBOL_PRINT(Title, Symbol)         \
  do {                                          \
```

[↑ Back to docs](search_parser_cpp_docs.md)

### `You`

```

// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.
```

[↑ Back to docs](search_parser_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
