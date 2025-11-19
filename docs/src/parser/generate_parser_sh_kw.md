# Keywords Index: generate_parser.sh

**Source:** `src/parser/generate_parser.sh`
**Total Keywords:** 35

---


## A

### `ambiguous`

```

# Script to fix "reference to 'yy_input_file' is ambiguous" issue
sed -i 's/std::streambuf\* yy_input_file;/std::streambuf* yy_input_file_;/g' search...
```

[↑ Back to docs](generate_parser_sh_docs.md)


## B

### `bison`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `bridge`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)


## C

### `Cem`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `cpp`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)


## D

### `defines`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)


## E

### `expression_lexer`

```

flex -di --reentrant --bison-bridge --bison-location -Cem -oexpression_lexer.cpp --header-file=expression_lexer.h -Psql expression_lexer.l
bison -Wal...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `expression_parser`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -oexpression_lexer.cpp --header-file=expression_lexer.h -Psql expression_lexer.l
bison -Wall...
```

[↑ Back to docs](generate_parser_sh_docs.md)


## F

### `file`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `fix`

```

# Script to fix "reference to 'yy_input_file' is ambiguous" issue
sed -i 's/std::streambuf\* yy_input_file;/std::streambuf* yy_input_file_;/g' search...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `flex`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)


## H

### `header`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)


## I

### `issue`

```

# Script to fix "reference to 'yy_input_file' is ambiguous" issue
sed -i 's/std::streambuf\* yy_input_file;/std::streambuf* yy_input_file_;/g' search...
```

[↑ Back to docs](generate_parser_sh_docs.md)


## L

### `lexer`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `location`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)


## O

### `oexpression_lexer`

```

flex -di --reentrant --bison-bridge --bison-location -Cem -oexpression_lexer.cpp --header-file=expression_lexer.h -Psql expression_lexer.l
bison -Wal...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `oexpression_parser`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -oexpression_lexer.cpp --header-file=expression_lexer.h -Psql expression_lexer.l
bison -Wall...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `olexer`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `oparser`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `osearch_lexer`

```

flex -+dvB8 -Cem -osearch_lexer.cpp search_lexer.l
bison -Wall -v -osearch_parser.cpp --defines=search_parser.h search_parser.y
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `osearch_parser`

```
flex -+dvB8 -Cem -osearch_lexer.cpp search_lexer.l
bison -Wall -v -osearch_parser.cpp --defines=search_parser.h search_parser.y

```

[↑ Back to docs](generate_parser_sh_docs.md)


## P

### `Psql`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `parser`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)


## R

### `reentrant`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `reference`

```

# Script to fix "reference to 'yy_input_file' is ambiguous" issue
sed -i 's/std::streambuf\* yy_input_file;/std::streambuf* yy_input_file_;/g' search...
```

[↑ Back to docs](generate_parser_sh_docs.md)


## S

### `Script`

```

# Script to fix "reference to 'yy_input_file' is ambiguous" issue
sed -i 's/std::streambuf\* yy_input_file;/std::streambuf* yy_input_file_;/g' search...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `search_lexer`

```

flex -+dvB8 -Cem -osearch_lexer.cpp search_lexer.l
bison -Wall -v -osearch_parser.cpp --defines=search_parser.h search_parser.y
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `search_parser`

```
flex -+dvB8 -Cem -osearch_lexer.cpp search_lexer.l
bison -Wall -v -osearch_parser.cpp --defines=search_parser.h search_parser.y

```

[↑ Back to docs](generate_parser_sh_docs.md)

### `search_yy_input_file_`

```
sed -i 's/->yy_input_file/->yy_input_file_/g' search_lexer.cpp
sed -i 's/\.yy_input_file_/\.search_yy_input_file_/g' search_lexer.cpp

```

[↑ Back to docs](generate_parser_sh_docs.md)

### `sed`

```
# Script to fix "reference to 'yy_input_file' is ambiguous" issue
sed -i 's/std::streambuf\* yy_input_file;/std::streambuf* yy_input_file_;/g' search_...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `std`

```
# Script to fix "reference to 'yy_input_file' is ambiguous" issue
sed -i 's/std::streambuf\* yy_input_file;/std::streambuf* yy_input_file_;/g' search_...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `streambuf`

```
# Script to fix "reference to 'yy_input_file' is ambiguous" issue
sed -i 's/std::streambuf\* yy_input_file;/std::streambuf* yy_input_file_;/g' search_...
```

[↑ Back to docs](generate_parser_sh_docs.md)


## W

### `Wall`

```
flex -di --reentrant --bison-bridge --bison-location -Cem -olexer.cpp --header-file=lexer.h -Psql lexer.l
bison -Wall -v -oparser.cpp --defines=parser...
```

[↑ Back to docs](generate_parser_sh_docs.md)


## Y

### `yy_input_file`

```

# Script to fix "reference to 'yy_input_file' is ambiguous" issue
sed -i 's/std::streambuf\* yy_input_file;/std::streambuf* yy_input_file_;/g' search...
```

[↑ Back to docs](generate_parser_sh_docs.md)

### `yy_input_file_`

```
# Script to fix "reference to 'yy_input_file' is ambiguous" issue
sed -i 's/std::streambuf\* yy_input_file;/std::streambuf* yy_input_file_;/g' search_...
```

[↑ Back to docs](generate_parser_sh_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
