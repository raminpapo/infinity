# Keywords Index: location.hh

**Source:** `src/parser/location.hh`
**Total Keywords:** 211

---


## A

### `ANY`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](location_hh_docs.md)

### `Add`

```

  /// Add \a width columns, in place.
  inline position&
```

[↑ Back to docs](location_hh_docs.md)

### `Advance`

```
     ** \{ */
    /// (line related) Advance to the COUNT next lines.
    void lines (counter_type count = 1)
```

[↑ Back to docs](location_hh_docs.md)

### `Alternatively`

```
// parser generator using the skeleton or a modified version thereof
// as a parser skeleton.  Alternatively, if you modify or redistribute
// the par...
```

[↑ Back to docs](location_hh_docs.md)

### `Avoid`

```
   **
   ** Avoid duplicate information.
   */
```

[↑ Back to docs](location_hh_docs.md)

### `add_`

```
          column = 1;
          line = add_ (line, count, 1);
        }
```

[↑ Back to docs](location_hh_docs.md)

### `added`

```

// This special exception was added by the Free Software Foundation in
// version 2.2 of Bison.
```

[↑ Back to docs](location_hh_docs.md)

### `all`

```
// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
// under te...
```

[↑ Back to docs](location_hh_docs.md)

### `along`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](location_hh_docs.md)

### `and`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](location_hh_docs.md)

### `any`

```
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.

```

[↑ Back to docs](location_hh_docs.md)


## B

### `Beginning`

```
  public:
    /// Beginning of the located region.
    position begin;
```

[↑ Back to docs](location_hh_docs.md)

### `Bison`

```
// A Bison parser, made by GNU Bison 3.5.1.

```

[↑ Back to docs](location_hh_docs.md)

### `basic_ostream`

```
  template <typename YYChar>
  std::basic_ostream<YYChar>&
  operator<< (std::basic_ostream<YYChar>& ostr, const position& pos)
```

[↑ Back to docs](location_hh_docs.md)

### `begin`

```
    location (const position& b, const position& e)
      : begin (b)
      , end (e)
```

[↑ Back to docs](location_hh_docs.md)

### `bool`

```
  /// Compare two position objects.
  inline bool
  operator== (const position& pos1, const position& pos2)
```

[↑ Back to docs](location_hh_docs.md)

### `brief`

```

  /** \brief Intercept output stream redirection.
   ** \param ostr the destination output stream
```

[↑ Back to docs](location_hh_docs.md)

### `but`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](location_hh_docs.md)


## C

### `COUNT`

```
     ** \{ */
    /// (line related) Advance to the COUNT next lines.
    void lines (counter_type count = 1)
```

[↑ Back to docs](location_hh_docs.md)

### `Column`

```

    /** \name Line and Column related manipulators
     ** \{ */
```

[↑ Back to docs](location_hh_docs.md)

### `Compare`

```

  /// Compare two position objects.
  inline bool
```

[↑ Back to docs](location_hh_docs.md)

### `Compute`

```
  private:
    /// Compute max (min, lhs+rhs).
    static counter_type add_ (counter_type lhs, counter_type rhs, counter_type min)
```

[↑ Back to docs](location_hh_docs.md)

### `Construct`

```

    /// Construct a position.
    explicit position (std::string* f = YY_NULLPTR,
```

[↑ Back to docs](location_hh_docs.md)

### `Copyright`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](location_hh_docs.md)

### `Current`

```
    std::string* filename;
    /// Current line number.
    counter_type line;
```

[↑ Back to docs](location_hh_docs.md)

### `can`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](location_hh_docs.md)

### `cause`

```
// the parser skeleton itself, you may (at your option) remove this
// special exception, which will cause the skeleton and the resulting
// Bison out...
```

[↑ Back to docs](location_hh_docs.md)

### `choice`

```
// part or all of the Bison parser skeleton and distribute that work
// under terms of your choice, so long as that work isn't itself a
// parser gene...
```

[↑ Back to docs](location_hh_docs.md)

### `class`

```
 ** \file location.hh
 ** Define the infinity::location class.
 */
```

[↑ Back to docs](location_hh_docs.md)

### `column`

```
  public:
    /// Type for line and column numbers.
    typedef int counter_type;
```

[↑ Back to docs](location_hh_docs.md)

### `columns`

```

    /// (column related) Advance to the COUNT next columns.
    void columns (counter_type count = 1)
```

[↑ Back to docs](location_hh_docs.md)

### `const`

```
  inline bool
  operator== (const position& pos1, const position& pos2)
  {
```

[↑ Back to docs](location_hh_docs.md)

### `contains`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](location_hh_docs.md)

### `copy`

```

// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.
```

[↑ Back to docs](location_hh_docs.md)

### `count`

```
    /// Type for line and column numbers.
    typedef int counter_type;

```

[↑ Back to docs](location_hh_docs.md)

### `counter_type`

```
    /// Type for line and column numbers.
    typedef int counter_type;

```

[↑ Back to docs](location_hh_docs.md)

### `create`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](location_hh_docs.md)

### `current`

```

    /// Extend the current location to the COUNT next columns.
    void columns (counter_type count = 1)
```

[↑ Back to docs](location_hh_docs.md)


## D

### `Define`

```
 ** \file location.hh
 ** Define the infinity::location class.
 */
```

[↑ Back to docs](location_hh_docs.md)

### `define`

```
#ifndef YY_YY_LOCATION_HH_INCLUDED
# define YY_YY_LOCATION_HH_INCLUDED

```

[↑ Back to docs](location_hh_docs.md)

### `defined`

```
# ifndef YY_NULLPTR
#  if defined __cplusplus
#   if 201103L <= __cplusplus
```

[↑ Back to docs](location_hh_docs.md)

### `destination`

```
  /** \brief Intercept output stream redirection.
   ** \param ostr the destination output stream
   ** \param pos a reference to the position to redi...
```

[↑ Back to docs](location_hh_docs.md)

### `details`

```
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Public License for more details.

```

[↑ Back to docs](location_hh_docs.md)

### `distribute`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](location_hh_docs.md)

### `distributed`

```

// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
```

[↑ Back to docs](location_hh_docs.md)

### `duplicate`

```
   **
   ** Avoid duplicate information.
   */
```

[↑ Back to docs](location_hh_docs.md)


## E

### `End`

```
    position begin;
    /// End of the located region.
    position end;
```

[↑ Back to docs](location_hh_docs.md)

### `Extend`

```

    /// Extend the current location to the COUNT next columns.
    void columns (counter_type count = 1)
```

[↑ Back to docs](location_hh_docs.md)

### `either`

```
// it under the terms of the GNU General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at yo...
```

[↑ Back to docs](location_hh_docs.md)

### `else`

```
#    define YY_NULLPTR nullptr
#   else
#    define YY_NULLPTR 0
```

[↑ Back to docs](location_hh_docs.md)

### `end`

```
#    define YY_NULLPTR 0
#   endif
#  else
```

[↑ Back to docs](location_hh_docs.md)

### `end_col`

```
  {
    location::counter_type end_col
      = 0 < loc.end.column ? loc.end.column - 1 : 0;
```

[↑ Back to docs](location_hh_docs.md)

### `endif`

```
#    define YY_NULLPTR 0
#   endif
#  else
```

[↑ Back to docs](location_hh_docs.md)

### `even`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](location_hh_docs.md)

### `exception`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](location_hh_docs.md)

### `explicit`

```
    /// Construct a position.
    explicit position (std::string* f = YY_NULLPTR,
                       counter_type l = 1,
```

[↑ Back to docs](location_hh_docs.md)


## F

### `FITNESS`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](location_hh_docs.md)

### `FOR`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](location_hh_docs.md)

### `File`

```

    /// File name to which this position refers.
    std::string* filename;
```

[↑ Back to docs](location_hh_docs.md)

### `Foundation`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](location_hh_docs.md)

### `Free`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](location_hh_docs.md)

### `file`

```
// special exception, which will cause the skeleton and the resulting
// Bison output files to be licensed under the GNU General Public
// License wit...
```

[↑ Back to docs](location_hh_docs.md)

### `filename`

```
                       counter_type c = 1)
      : filename (f)
      , line (l)
```

[↑ Back to docs](location_hh_docs.md)

### `files`

```
// special exception, which will cause the skeleton and the resulting
// Bison output files to be licensed under the GNU General Public
// License wit...
```

[↑ Back to docs](location_hh_docs.md)

### `final`

```
  public:
    /// Reset initial location to final location.
    void step ()
```

[↑ Back to docs](location_hh_docs.md)

### `for`

```

// Locations for Bison parsers in C++

```

[↑ Back to docs](location_hh_docs.md)

### `free`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](location_hh_docs.md)

### `from`

```

    /// Construct a location from \a b to \a e.
    location (const position& b, const position& e)
```

[↑ Back to docs](location_hh_docs.md)


## G

### `GNU`

```
// A Bison parser, made by GNU Bison 3.5.1.

```

[↑ Back to docs](location_hh_docs.md)

### `General`

```
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the...
```

[↑ Back to docs](location_hh_docs.md)

### `generator`

```
// under terms of your choice, so long as that work isn't itself a
// parser generator using the skeleton or a modified version thereof
// as a parser...
```

[↑ Back to docs](location_hh_docs.md)

### `gnu`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](location_hh_docs.md)


## H

### `have`

```

// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.
```

[↑ Back to docs](location_hh_docs.md)

### `hope`

```

// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
```

[↑ Back to docs](location_hh_docs.md)

### `http`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](location_hh_docs.md)


## I

### `Inc`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](location_hh_docs.md)

### `Initialization`

```

    /// Initialization.
    void initialize (std::string* fn = YY_NULLPTR,
```

[↑ Back to docs](location_hh_docs.md)

### `Intercept`

```

  /** \brief Intercept output stream redirection.
   ** \param ostr the destination output stream
```

[↑ Back to docs](location_hh_docs.md)

### `ifndef`

```

#ifndef YY_YY_LOCATION_HH_INCLUDED
# define YY_YY_LOCATION_HH_INCLUDED
```

[↑ Back to docs](location_hh_docs.md)

### `implied`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](location_hh_docs.md)

### `include`

```

# include <iostream>
# include <string>
```

[↑ Back to docs](location_hh_docs.md)

### `infinity`

```
 ** \file location.hh
 ** Define the infinity::location class.
 */
```

[↑ Back to docs](location_hh_docs.md)

### `information`

```
   **
   ** Avoid duplicate information.
   */
```

[↑ Back to docs](location_hh_docs.md)

### `initial`

```
    /// Initialization.
    void initialize (std::string* fn = YY_NULLPTR,
                     counter_type l = 1,
```

[↑ Back to docs](location_hh_docs.md)

### `initialize`

```
    /// Initialization.
    void initialize (std::string* fn = YY_NULLPTR,
                     counter_type l = 1,
```

[↑ Back to docs](location_hh_docs.md)

### `inline`

```
  /// Add \a width columns, in place.
  inline position&
  operator+= (position& res, position::counter_type width)
```

[↑ Back to docs](location_hh_docs.md)

### `int`

```

  /// A point in a source file.
  class position
```

[↑ Back to docs](location_hh_docs.md)

### `iostream`

```

# include <iostream>
# include <string>
```

[↑ Back to docs](location_hh_docs.md)

### `isn`

```
// part or all of the Bison parser skeleton and distribute that work
// under terms of your choice, so long as that work isn't itself a
// parser gene...
```

[↑ Back to docs](location_hh_docs.md)

### `itself`

```
// part or all of the Bison parser skeleton and distribute that work
// under terms of your choice, so long as that work isn't itself a
// parser gene...
```

[↑ Back to docs](location_hh_docs.md)


## J

### `Join`

```

  /// Join two locations, in place.
  inline location&
```

[↑ Back to docs](location_hh_docs.md)


## L

### `License`

```
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the...
```

[↑ Back to docs](location_hh_docs.md)

### `Line`

```

    /** \name Line and Column related manipulators
     ** \{ */
```

[↑ Back to docs](location_hh_docs.md)

### `Locations`

```

// Locations for Bison parsers in C++

```

[↑ Back to docs](location_hh_docs.md)

### `larger`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](location_hh_docs.md)

### `later`

```
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.

```

[↑ Back to docs](location_hh_docs.md)

### `lhs`

```
  private:
    /// Compute max (min, lhs+rhs).
    static counter_type add_ (counter_type lhs, counter_type rhs, counter_type min)
```

[↑ Back to docs](location_hh_docs.md)

### `licensed`

```
// special exception, which will cause the skeleton and the resulting
// Bison output files to be licensed under the GNU General Public
// License wit...
```

[↑ Back to docs](location_hh_docs.md)

### `licenses`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](location_hh_docs.md)

### `line`

```

#line 10 "search_parser.y"
namespace infinity {
```

[↑ Back to docs](location_hh_docs.md)

### `lines`

```
     ** \{ */
    /// (line related) Advance to the COUNT next lines.
    void lines (counter_type count = 1)
```

[↑ Back to docs](location_hh_docs.md)

### `loc`

```
/**
 ** \file location.hh
 ** Define the infinity::location class.
```

[↑ Back to docs](location_hh_docs.md)

### `loc1`

```
  inline bool
  operator== (const location& loc1, const location& loc2)
  {
```

[↑ Back to docs](location_hh_docs.md)

### `loc2`

```
  inline bool
  operator== (const location& loc1, const location& loc2)
  {
```

[↑ Back to docs](location_hh_docs.md)

### `located`

```
  public:
    /// Beginning of the located region.
    position begin;
```

[↑ Back to docs](location_hh_docs.md)

### `location`

```
/**
 ** \file location.hh
 ** Define the infinity::location class.
```

[↑ Back to docs](location_hh_docs.md)

### `locations`

```

  /// Join two locations, in place.
  inline location&
```

[↑ Back to docs](location_hh_docs.md)

### `long`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](location_hh_docs.md)


## M

### `MERCHANTABILITY`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](location_hh_docs.md)

### `made`

```
// A Bison parser, made by GNU Bison 3.5.1.

```

[↑ Back to docs](location_hh_docs.md)

### `manipulators`

```

    /** \name Line and Column related manipulators
     ** \{ */
```

[↑ Back to docs](location_hh_docs.md)

### `max`

```
  private:
    /// Compute max (min, lhs+rhs).
    static counter_type add_ (counter_type lhs, counter_type rhs, counter_type min)
```

[↑ Back to docs](location_hh_docs.md)

### `may`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](location_hh_docs.md)

### `min`

```
  private:
    /// Compute max (min, lhs+rhs).
    static counter_type add_ (counter_type lhs, counter_type rhs, counter_type min)
```

[↑ Back to docs](location_hh_docs.md)

### `modified`

```
// under terms of your choice, so long as that work isn't itself a
// parser generator using the skeleton or a modified version thereof
// as a parser...
```

[↑ Back to docs](location_hh_docs.md)

### `modify`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](location_hh_docs.md)

### `more`

```
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Public License for more details.

```

[↑ Back to docs](location_hh_docs.md)


## N

### `name`

```
#line 10 "search_parser.y"
namespace infinity {
#line 59 "location.hh"
```

[↑ Back to docs](location_hh_docs.md)

### `namespace`

```
#line 10 "search_parser.y"
namespace infinity {
#line 59 "location.hh"
```

[↑ Back to docs](location_hh_docs.md)

### `next`

```
     ** \{ */
    /// (line related) Advance to the COUNT next lines.
    void lines (counter_type count = 1)
```

[↑ Back to docs](location_hh_docs.md)

### `not`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](location_hh_docs.md)

### `nullptr`

```
#   if 201103L <= __cplusplus
#    define YY_NULLPTR nullptr
#   else
```

[↑ Back to docs](location_hh_docs.md)

### `number`

```
  public:
    /// Type for line and column numbers.
    typedef int counter_type;
```

[↑ Back to docs](location_hh_docs.md)

### `numbers`

```
  public:
    /// Type for line and column numbers.
    typedef int counter_type;
```

[↑ Back to docs](location_hh_docs.md)


## O

### `objects`

```

  /// Compare two position objects.
  inline bool
```

[↑ Back to docs](location_hh_docs.md)

### `operator`

```
  inline position&
  operator+= (position& res, position::counter_type width)
  {
```

[↑ Back to docs](location_hh_docs.md)

### `option`

```
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.

```

[↑ Back to docs](location_hh_docs.md)

### `org`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](location_hh_docs.md)

### `ostr`

```

# include <iostream>
# include <string>
```

[↑ Back to docs](location_hh_docs.md)

### `output`

```
// special exception, which will cause the skeleton and the resulting
// Bison output files to be licensed under the GNU General Public
// License wit...
```

[↑ Back to docs](location_hh_docs.md)


## P

### `PARTICULAR`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](location_hh_docs.md)

### `PURPOSE`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](location_hh_docs.md)

### `Public`

```
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the...
```

[↑ Back to docs](location_hh_docs.md)

### `param`

```
  /** \brief Intercept output stream redirection.
   ** \param ostr the destination output stream
   ** \param pos a reference to the position to redi...
```

[↑ Back to docs](location_hh_docs.md)

### `parser`

```
// A Bison parser, made by GNU Bison 3.5.1.

```

[↑ Back to docs](location_hh_docs.md)

### `parsers`

```

// Locations for Bison parsers in C++

```

[↑ Back to docs](location_hh_docs.md)

### `part`

```
// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
// under te...
```

[↑ Back to docs](location_hh_docs.md)

### `place`

```

  /// Add \a width columns, in place.
  inline position&
```

[↑ Back to docs](location_hh_docs.md)

### `point`

```

  /// A point in a source file.
  class position
```

[↑ Back to docs](location_hh_docs.md)

### `points`

```

  /// Two points in a source file.
  class location
```

[↑ Back to docs](location_hh_docs.md)

### `pos`

```
  /// A point in a source file.
  class position
  {
```

[↑ Back to docs](location_hh_docs.md)

### `pos1`

```
  inline bool
  operator== (const position& pos1, const position& pos2)
  {
```

[↑ Back to docs](location_hh_docs.md)

### `pos2`

```
  inline bool
  operator== (const position& pos1, const position& pos2)
  {
```

[↑ Back to docs](location_hh_docs.md)

### `position`

```
  /// A point in a source file.
  class position
  {
```

[↑ Back to docs](location_hh_docs.md)

### `private`

```

  private:
    /// Compute max (min, lhs+rhs).
```

[↑ Back to docs](location_hh_docs.md)

### `program`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](location_hh_docs.md)

### `public`

```
  {
  public:
    /// Type for line and column numbers.
```

[↑ Back to docs](location_hh_docs.md)

### `published`

```
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the...
```

[↑ Back to docs](location_hh_docs.md)


## R

### `Reset`

```
  public:
    /// Reset initial location to final location.
    void step ()
```

[↑ Back to docs](location_hh_docs.md)

### `received`

```

// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.
```

[↑ Back to docs](location_hh_docs.md)

### `redirect`

```

  /** \brief Intercept output stream redirection.
   ** \param ostr the destination output stream
```

[↑ Back to docs](location_hh_docs.md)

### `redirection`

```

  /** \brief Intercept output stream redirection.
   ** \param ostr the destination output stream
```

[↑ Back to docs](location_hh_docs.md)

### `redistribute`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](location_hh_docs.md)

### `reference`

```
   ** \param ostr the destination output stream
   ** \param pos a reference to the position to redirect
   */
```

[↑ Back to docs](location_hh_docs.md)

### `refers`

```

    /// File name to which this position refers.
    std::string* filename;
```

[↑ Back to docs](location_hh_docs.md)

### `region`

```
  public:
    /// Beginning of the located region.
    position begin;
```

[↑ Back to docs](location_hh_docs.md)

### `related`

```

    /** \name Line and Column related manipulators
     ** \{ */
```

[↑ Back to docs](location_hh_docs.md)

### `remove`

```
// as a parser skeleton.  Alternatively, if you modify or redistribute
// the parser skeleton itself, you may (at your option) remove this
// special ...
```

[↑ Back to docs](location_hh_docs.md)

### `res`

```
// the parser skeleton itself, you may (at your option) remove this
// special exception, which will cause the skeleton and the resulting
// Bison out...
```

[↑ Back to docs](location_hh_docs.md)

### `resulting`

```
// the parser skeleton itself, you may (at your option) remove this
// special exception, which will cause the skeleton and the resulting
// Bison out...
```

[↑ Back to docs](location_hh_docs.md)

### `return`

```
    {
      return lhs + rhs < min ? min : lhs + rhs;
    }
```

[↑ Back to docs](location_hh_docs.md)

### `rhs`

```
  private:
    /// Compute max (min, lhs+rhs).
    static counter_type add_ (counter_type lhs, counter_type rhs, counter_type min)
```

[↑ Back to docs](location_hh_docs.md)


## S

### `See`

```
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Publ...
```

[↑ Back to docs](location_hh_docs.md)

### `Software`

```

// Copyright (C) 2002-2015, 2018-2020 Free Software Foundation, Inc.

```

[↑ Back to docs](location_hh_docs.md)

### `Subtract`

```

  /// Subtract \a width columns, in place.
  inline position&
```

[↑ Back to docs](location_hh_docs.md)

### `search_parser`

```

#line 10 "search_parser.y"
namespace infinity {
```

[↑ Back to docs](location_hh_docs.md)

### `see`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](location_hh_docs.md)

### `should`

```

// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.
```

[↑ Back to docs](location_hh_docs.md)

### `skeleton`

```
// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
// under te...
```

[↑ Back to docs](location_hh_docs.md)

### `software`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](location_hh_docs.md)

### `source`

```

  /// A point in a source file.
  class position
```

[↑ Back to docs](location_hh_docs.md)

### `special`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](location_hh_docs.md)

### `static`

```
    /// Compute max (min, lhs+rhs).
    static counter_type add_ (counter_type lhs, counter_type rhs, counter_type min)
    {
```

[↑ Back to docs](location_hh_docs.md)

### `std`

```
    /// Construct a position.
    explicit position (std::string* f = YY_NULLPTR,
                       counter_type l = 1,
```

[↑ Back to docs](location_hh_docs.md)

### `step`

```
    /// Reset initial location to final location.
    void step ()
    {
```

[↑ Back to docs](location_hh_docs.md)

### `stream`

```

# include <iostream>
# include <string>
```

[↑ Back to docs](location_hh_docs.md)

### `string`

```
# include <iostream>
# include <string>

```

[↑ Back to docs](location_hh_docs.md)


## T

### `This`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](location_hh_docs.md)

### `Two`

```

  /// Two points in a source file.
  class location
```

[↑ Back to docs](location_hh_docs.md)

### `Type`

```
  public:
    /// Type for line and column numbers.
    typedef int counter_type;
```

[↑ Back to docs](location_hh_docs.md)

### `template`

```
   */
  template <typename YYChar>
  std::basic_ostream<YYChar>&
```

[↑ Back to docs](location_hh_docs.md)

### `terms`

```
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the...
```

[↑ Back to docs](location_hh_docs.md)

### `that`

```

// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
```

[↑ Back to docs](location_hh_docs.md)

### `the`

```
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the...
```

[↑ Back to docs](location_hh_docs.md)

### `thereof`

```
// under terms of your choice, so long as that work isn't itself a
// parser generator using the skeleton or a modified version thereof
// as a parser...
```

[↑ Back to docs](location_hh_docs.md)

### `this`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](location_hh_docs.md)

### `two`

```

  /// Compare two position objects.
  inline bool
```

[↑ Back to docs](location_hh_docs.md)

### `typedef`

```
    /// Type for line and column numbers.
    typedef int counter_type;

```

[↑ Back to docs](location_hh_docs.md)

### `typename`

```
   */
  template <typename YYChar>
  std::basic_ostream<YYChar>&
```

[↑ Back to docs](location_hh_docs.md)


## U

### `under`

```
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the...
```

[↑ Back to docs](location_hh_docs.md)

### `useful`

```

// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
```

[↑ Back to docs](location_hh_docs.md)

### `using`

```
// under terms of your choice, so long as that work isn't itself a
// parser generator using the skeleton or a modified version thereof
// as a parser...
```

[↑ Back to docs](location_hh_docs.md)


## V

### `version`

```
// it under the terms of the GNU General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at yo...
```

[↑ Back to docs](location_hh_docs.md)

### `void`

```
#  else
#   define YY_NULLPTR ((void*)0)
#  endif
```

[↑ Back to docs](location_hh_docs.md)


## W

### `WARRANTY`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](location_hh_docs.md)

### `WITHOUT`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](location_hh_docs.md)

### `warranty`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](location_hh_docs.md)

### `was`

```

// This special exception was added by the Free Software Foundation in
// version 2.2 of Bison.
```

[↑ Back to docs](location_hh_docs.md)

### `which`

```
// the parser skeleton itself, you may (at your option) remove this
// special exception, which will cause the skeleton and the resulting
// Bison out...
```

[↑ Back to docs](location_hh_docs.md)

### `width`

```

  /// Add \a width columns, in place.
  inline position&
```

[↑ Back to docs](location_hh_docs.md)

### `will`

```

// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
```

[↑ Back to docs](location_hh_docs.md)

### `with`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](location_hh_docs.md)

### `without`

```
// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILIT...
```

[↑ Back to docs](location_hh_docs.md)

### `work`

```

// As a special exception, you may create a larger work that contains
// part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](location_hh_docs.md)

### `www`

```
// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.

```

[↑ Back to docs](location_hh_docs.md)


## Y

### `YYChar`

```
   */
  template <typename YYChar>
  std::basic_ostream<YYChar>&
```

[↑ Back to docs](location_hh_docs.md)

### `YY_NULLPTR`

```

# ifndef YY_NULLPTR
#  if defined __cplusplus
```

[↑ Back to docs](location_hh_docs.md)

### `YY_YY_LOCATION_HH_INCLUDED`

```

#ifndef YY_YY_LOCATION_HH_INCLUDED
# define YY_YY_LOCATION_HH_INCLUDED
```

[↑ Back to docs](location_hh_docs.md)

### `You`

```

// You should have received a copy of the GNU General Public License
// along with this program.  If not, see <http://www.gnu.org/licenses/>.
```

[↑ Back to docs](location_hh_docs.md)

### `you`

```

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](location_hh_docs.md)

### `your`

```
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.

```

[↑ Back to docs](location_hh_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
