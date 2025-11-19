# Keywords Index: lexer.cpp

**Source:** `src/parser/lexer.cpp`
**Total Keywords:** 500

---


## A

### `ADD`

```
#line 31 "lexer.l"
{ return ADD; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `ADMIN`

```
#line 32 "lexer.l"
{ return ADMIN; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `ALL`

```
#line 33 "lexer.l"
{ return ALL; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `ALLOCATION`

```
#line 34 "lexer.l"
{ return ALLOCATION; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `ALTER`

```
#line 35 "lexer.l"
{ return ALTER; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `AND`

```
#line 36 "lexer.l"
{ return AND; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `ANSI`

```
#ifndef YY_NO_UNISTD_H
/* Special case for "unistd.h", since it is non-ANSI. We include it way
 * down here because we want the user's section 1 to ha...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `API`

```

/* User-visible API */

```

[↑ Back to docs](lexer_cpp_docs.md)

### `ARRAY`

```
#line 37 "lexer.l"
{ return ARRAY; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `ASC`

```
#line 39 "lexer.l"
{ return ASC; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Accessor`

```

/* Accessor methods to globals.
   These are made visible to non-reentrant scanners for convenience. */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Action`

```
#define YYSTATE YY_START
/* Action number for EOF rule of a given start state. */
#define YY_STATE_EOF(state) (YY_END_OF_BUFFER + state + 1)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `After`

```
         */
      num_to_alloc = 1; /* After all that talk, this was set to 1 anyways... */
		yyg->yy_buffer_stack = (struct yy_buffer_state**)yyalloc
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Allocate`

```

/** Allocate and initialize an input buffer state.
 * @param file A readable stream.
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Allocates`

```
/* %if-c-or-c++ */
/* Allocates the stack if it does not exist.
 *  Guarantees space for at least one push.
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Amount`

```

/* Amount of stuff to slurp up with each read. */
#ifndef YY_READ_BUF_SIZE
```

[↑ Back to docs](lexer_cpp_docs.md)

### `able`

```

/* %if-tables-serialization */
/* %endif */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `about`

```
 * we don't want an extra ';' after the "return" because that will cause
 * some compilers to complain about unreachable statements.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `accepting`

```
    int *yy_start_stack;
    yy_state_type yy_last_accepting_state;
    char* yy_last_accepting_cpos;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `access`

```

/* We provide macros for accessing buffer states in case in the
 * future we want to put the buffer states in a more general
```

[↑ Back to docs](lexer_cpp_docs.md)

### `accessing`

```

/* We provide macros for accessing buffer states in case in the
 * future we want to put the buffer states in a more general
```

[↑ Back to docs](lexer_cpp_docs.md)

### `accommodates`

```

	/* The cast to (char *) in the following accommodates both
	 * implementations that use char* generic pointers, and those
```

[↑ Back to docs](lexer_cpp_docs.md)

### `accordingly`

```
 * Moreover, YY_BUF_SIZE is 2*YY_READ_BUF_SIZE in the general case.
 * Ditto for the __ia64__ case accordingly.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `accumulated`

```
					/* This happens because yy_g_n_b()
					 * sees that we've accumulated a
					 * token and flags that we need to
```

[↑ Back to docs](lexer_cpp_docs.md)

### `action`

```
#define YY_STATE_EOF(state) (YY_END_OF_BUFFER + state + 1)
/* Special action meaning "start processing a new file". */
#define YY_NEW_FILE yyrestart( ...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `actions`

```

do_action:	/* This label is used only to access EOF actions. */

```

[↑ Back to docs](lexer_cpp_docs.md)

### `active`

```

	/* Whether this is an "interactive" input source; if so, and
	 * if we're using stdio for input, then we want to use getc()
```

[↑ Back to docs](lexer_cpp_docs.md)

### `actually`

```
	 *
	 * When we actually see the EOF, we change the status to "new"
	 * (via yyrestart()), so that the user can continue scanning by
```

[↑ Back to docs](lexer_cpp_docs.md)

### `add`

```
/* Default declaration of generated scanner - a define so the user can
 * easily add parameters.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `after`

```
	 * if we're using stdio for input, then we want to use getc()
	 * instead of fread(), to make sure we stop fetching input after
	 * each newline.
```

[↑ Back to docs](lexer_cpp_docs.md)

### `again`

```
		yyg->yy_c_buf_p = yy_cp = yy_bp + yyless_macro_arg - YY_MORE_ADJ; \
		YY_DO_BEFORE_ACTION; /* set up yytext again */ \
		} \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `ahead`

```
			 * transition.  We couldn't have
			 * yy_get_previous_state() go ahead and do it
			 * for us because it doesn't know how to deal
```

[↑ Back to docs](lexer_cpp_docs.md)

### `alias`

```
/* Translate the current start state into a value that can be later handed
 * to BEGIN to return to the state.  The YYSTATE alias is for lex
 * compat...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `all`

```

#ifdef yyalloc
#define sqlalloc_ALREADY_DEFINED
```

[↑ Back to docs](lexer_cpp_docs.md)

### `allocate`

```
 * @param yyscanner The scanner object.
 * @return the allocated buffer state.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `allocated`

```
 * @param yyscanner The scanner object.
 * @return the allocated buffer state.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `allocation`

```

		/* First allocation is just for 2 elements, since we don't know if this
		 * scanner will even need a stack. We use 2 instead of 1 to avoid an
```

[↑ Back to docs](lexer_cpp_docs.md)

### `allow`

```
	 * that use void* generic pointers.  It works with the latter
	 * because both ANSI C and C++ allow castless assignment from
	 * any pointer type to ...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `already`

```
		 * of the first EOB in the buffer, since yy_c_buf_p will
		 * already have been incremented past the NUL character
		 * (since all states make trans...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `also`

```
 * this is a *pointer* to a scanner, as it will be allocated by this call (and
 * is the reason, too, why this function also must handle its own decla...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `always`

```

/* TODO: this is always defined, so inline it */
#define yyconst const
```

[↑ Back to docs](lexer_cpp_docs.md)

### `and`

```

/* begin standard C headers. */
/* %if-c-only */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `another`

```
					 * call the scanner after we return the
					 * YY_NULL, it'll still work - another
					 * YY_NULL will get returned.
```

[↑ Back to docs](lexer_cpp_docs.md)

### `any`

```
	 * then we mark the buffer as YY_EOF_PENDING, to indicate that we
	 * shouldn't try reading from the input source any more.  We might
	 * still have ...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `anyways`

```
         */
      num_to_alloc = 1; /* After all that talk, this was set to 1 anyways... */
		yyg->yy_buffer_stack = (struct yy_buffer_state**)yyalloc
```

[↑ Back to docs](lexer_cpp_docs.md)

### `arbitrary`

```
		/* Increase the buffer to prepare for a possible push. */
		yy_size_t grow_size = 8 /* arbitrary grow size */;

```

[↑ Back to docs](lexer_cpp_docs.md)

### `are`

```
/* For convenience, these vars (plus the bison vars far below)
   are macros in the reentrant scanner. */
#define yyin yyg->yyin_r
```

[↑ Back to docs](lexer_cpp_docs.md)

### `argument`

```
/* yylex_init is special because it creates the scanner itself, so it is
 * the ONLY reentrant function that doesn't take the scanner as the last argu...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `array`

```
/* Promotes a possibly negative, possibly signed char to an
 *   integer in range [0..255] for use as an array index.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `assignment`

```
	 * that use void* generic pointers.  It works with the latter
	 * because both ANSI C and C++ allow castless assignment from
	 * any pointer type to ...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `associated`

```
/** Set the user-defined data. This data is never touched by the scanner.
 * @param user_defined The data to be associated with this scanner.
 * @para...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `assure`

```
			 * just pointed yyin at a new source and called
			 * yylex().  If so, then we have to assure
			 * consistency between YY_CURRENT_BUFFER and our
```

[↑ Back to docs](lexer_cpp_docs.md)

### `at_bol`

```
	 */
	int yy_at_bol;

```

[↑ Back to docs](lexer_cpp_docs.md)

### `atof`

```
{
    yylval->double_value = atof(yytext);
    return DOUBLE_VALUE;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `available`

```
 * is the reason, too, why this function also must handle its own declaration).
 * The user defined value in the first argument will be available to y...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `avoid`

```
		/* First allocation is just for 2 elements, since we don't know if this
		 * scanner will even need a stack. We use 2 instead of 1 to avoid an
		 * ...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `away`

```
	/* It's okay to grow etc. this buffer, and we should throw it
	 * away when we're done.
	 */
```

[↑ Back to docs](lexer_cpp_docs.md)


## B

### `BEGIN`

```
 * but we do it the disgusting crufty way forced on us by the ()-less
 * definition of BEGIN.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `BETWEEN`

```
#line 40 "lexer.l"
{ return BETWEEN; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `BFLOAT16`

```
#line 41 "lexer.l"
{ return BFLOAT16; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `BIGINT`

```
#line 42 "lexer.l"
{ return BIGINT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `BIT`

```
#line 43 "lexer.l"
{ return BIT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `BITMAP`

```
#line 44 "lexer.l"
{ return BITMAP; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `BLOB`

```
#line 47 "lexer.l"
{ return BLOB; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `BLOCK`

```
#line 48 "lexer.l"
{ return BLOCK; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `BLOCKS`

```
#line 49 "lexer.l"
{ return BLOCKS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `BOL`

```
	}
#define YY_AT_BOL() (YY_CURRENT_BUFFER_LVALUE->yy_at_bol)

```

[↑ Back to docs](lexer_cpp_docs.md)

### `BOOLEAN`

```
#line 45 "lexer.l"
{ return BOOLEAN; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `BOX`

```
#line 46 "lexer.l"
{ return BOX; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `BUFFER`

```
#define yytext yyg->yytext_r
#define yylineno (YY_CURRENT_BUFFER_LVALUE->yy_bs_lineno)
#define yycolumn (YY_CURRENT_BUFFER_LVALUE->yy_bs_column)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Begin`

```
/* %% [1.0] yytext/yyin/yyout/yy_state_type/yylineno etc. def's & init go here */
/* Begin user sect3 */

```

[↑ Back to docs](lexer_cpp_docs.md)

### `But`

```
					 * try matching the token before
					 * proceeding.  But for input(),
					 * there's no matching to consider.
```

[↑ Back to docs](lexer_cpp_docs.md)

### `back`

```
    
/* Return all but the first "n" matched characters back to the input stream. */
#define yyless(n) \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `backing`

```
	 * still have a bunch of tokens to match, though, because of
	 * possible backing-up.
	 *
```

[↑ Back to docs](lexer_cpp_docs.md)

### `bad`

```
	if ( ! b )
		YY_FATAL_ERROR( "bad buffer in yy_scan_bytes()" );

```

[↑ Back to docs](lexer_cpp_docs.md)

### `base`

```

YY_BUFFER_STATE yy_scan_buffer ( char *base, yy_size_t size , yyscan_t yyscanner );
YY_BUFFER_STATE yy_scan_string ( const char *yy_str , yyscan_t yy...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `because`

```
	 * shouldn't try reading from the input source any more.  We might
	 * still have a bunch of tokens to match, though, because of
	 * possible backing...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `becomes`

```
/* %if-c-or-c++ */
/** Pushes the new state onto the stack. The new state becomes
 *  the current state. This function will allocate the stack
```

[↑ Back to docs](lexer_cpp_docs.md)

### `been`

```
#define YY_BUFFER_NORMAL 1
	/* When an EOF's been seen but there's still some text to process
	 * then we mark the buffer as YY_EOF_PENDING, to indica...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `before`

```

/* C99 says to define __STDC_LIMIT_MACROS before including stdint.h,
 * if you want the limit (max/min) macros for int types. 
```

[↑ Back to docs](lexer_cpp_docs.md)

### `begin`

```

/* begin standard C headers. */
/* %if-c-only */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `beginning`

```

	/* Whether we're considered to be at the beginning of a line.
	 * If so, '^' rules will be active on the next match, otherwise
```

[↑ Back to docs](lexer_cpp_docs.md)

### `behind`

```

/* The intent behind this definition is that it'll catch
 * any uses of REJECT which flex missed.
```

[↑ Back to docs](lexer_cpp_docs.md)

### `below`

```

/* For convenience, these vars (plus the bison vars far below)
   are macros in the reentrant scanner. */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `between`

```
			 * yylex().  If so, then we have to assure
			 * consistency between YY_CURRENT_BUFFER and our
			 * globals.  Here is the right place to do so, be...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `bison`

```

/* For convenience, these vars (plus the bison vars far below)
   are macros in the reentrant scanner. */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `bit`

```

	c = *(unsigned char *) yyg->yy_c_buf_p;	/* cast for 8-bit char's */
	*yyg->yy_c_buf_p = '\0';	/* preserve yytext */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `block`

```

	/* This block is copied from yy_switch_to_buffer. */
	if ( YY_CURRENT_BUFFER )
```

[↑ Back to docs](lexer_cpp_docs.md)

### `body`

```

	/* TODO. We should be able to replace this entire function body
	 * with
```

[↑ Back to docs](lexer_cpp_docs.md)

### `both`

```
/* %if-c-only SNIP! this currently causes conflicts with the c++ scanner */
/* yylex_destroy is for both reentrant and non-reentrant scanners. */
int ...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `break`

```
				YY_FATAL_ERROR( "input in flex scanner failed" ); \
				break; \
				} \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `bridge`

```

/* %if-bison-bridge */

```

[↑ Back to docs](lexer_cpp_docs.md)

### `buf`

```
/* %if-c-only */
#ifdef yy_create_buffer
#define sql_create_buffer_ALREADY_DEFINED
```

[↑ Back to docs](lexer_cpp_docs.md)

### `buffer`

```
/* %if-c-only */
#ifdef yy_create_buffer
#define sql_create_buffer_ALREADY_DEFINED
```

[↑ Back to docs](lexer_cpp_docs.md)

### `buffered`

```

/** Discard all buffered characters. On the next scan, YY_INPUT will be called.
 * @param b the buffer state to be flushed, usually @c YY_CURRENT_BUF...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `bugs`

```

    /* By setting to 0xAA, we expose bugs in yy_init_globals. Leave at 0x00 for releases. */
    memset(*ptr_yy_globals,0x00,sizeof(struct yyguts_t))...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `build`

```
			 * with the possibility of jamming (and we don't
			 * want to build jamming into it because then it
			 * will run more slowly).
```

[↑ Back to docs](lexer_cpp_docs.md)

### `bunch`

```
	 * shouldn't try reading from the input source any more.  We might
	 * still have a bunch of tokens to match, though, because of
	 * possible backing...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `but`

```
#if defined(__GNUC__) && __GNUC__ >= 3
#define yynoreturn __attribute__((__noreturn__))
#else
```

[↑ Back to docs](lexer_cpp_docs.md)

### `byte`

```

#ifdef yy_scan_bytes
#define sql_scan_bytes_ALREADY_DEFINED
```

[↑ Back to docs](lexer_cpp_docs.md)

### `bytes`

```

#ifdef yy_scan_bytes
#define sql_scan_bytes_ALREADY_DEFINED
```

[↑ Back to docs](lexer_cpp_docs.md)


## C

### `C99`

```

/* C99 systems have <inttypes.h>. Non-C99 systems may or may not. */

```

[↑ Back to docs](lexer_cpp_docs.md)

### `CACHE`

```
#line 52 "lexer.l"
{ return CACHE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CACHES`

```
#line 53 "lexer.l"
{ return CACHES; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CASE`

```
#line 54 "lexer.l"
{ return CASE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CAST`

```
#line 55 "lexer.l"
{ return CAST; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CATALOG`

```
#line 56 "lexer.l"
{ return CATALOG; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CATALOGS`

```
#line 57 "lexer.l"
{ return CATALOGS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CHECK`

```
#line 58 "lexer.l"
{ return CHECK; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CHECKPOINT`

```
#line 59 "lexer.l"
{ return CHECKPOINT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CHUNK`

```
#line 60 "lexer.l"
{ return CHUNK; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CHUNKS`

```
#line 61 "lexer.l"
{ return CHUNKS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CIRCLE`

```
#line 62 "lexer.l"
{ return CIRCLE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CLEAN`

```
#line 63 "lexer.l"
{ return CLEAN; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `COLLECTION`

```
#line 65 "lexer.l"
{ return COLLECTION; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `COLUMN`

```
#line 66 "lexer.l"
{ return COLUMN; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `COLUMNS`

```
#line 67 "lexer.l"
{ return COLUMNS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `COMMENT`

```
#line 68 "lexer.l"
{ return COMMENT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `COMPACT`

```
#line 69 "lexer.l"
{ return COMPACT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CONFIG`

```
#line 70 "lexer.l"
{ return CONFIGS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CONFIGS`

```
#line 70 "lexer.l"
{ return CONFIGS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CONNECT`

```
#line 72 "lexer.l"
{ return CONNECT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CONSTCOND`

```

#define sqlwrap(yyscanner) (/*CONSTCOND*/1)
#define YY_SKIP_YYWRAP
```

[↑ Back to docs](lexer_cpp_docs.md)

### `COPY`

```
#line 73 "lexer.l"
{ return COPY; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CREATE`

```
#line 74 "lexer.l"
{ return CREATE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `CROSS`

```
#line 75 "lexer.l"
{ return CROSS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Can`

```
			else
				/* Can't grow it, we don't own it. */
				b->yy_ch_buf = NULL;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Character`

```
#line 277 "lexer.l"
{ fprintf(stderr, "[SQL-Lexer-Error] Unknown Character: %c\n", yytext[0]); return 0; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Clear`

```
#line 271 "lexer.l"
{ BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see #170
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Code`

```

/* Code executed at the beginning of each rule, after yytext and yyleng
 * have been set up.
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Consume`

```
				{
				/* Consume the NUL. */
				yy_cp = ++yyg->yy_c_buf_p;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Contrast`

```
		 * (since all states make transitions on EOB to the
		 * end-of-buffer state).  Contrast this with the test
		 * in input().
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Copy`

```

/* Copy whatever the last rule matched to the standard output. */
#ifndef ECHO
```

[↑ Back to docs](lexer_cpp_docs.md)

### `c_str`

```
#line 274 "lexer.l"
{ BEGIN INITIAL; yylval->str_value = strdup(string_buffer.str().c_str()); return STRING; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `call`

```
			 * possible that this happened because the user
			 * just pointed yyin at a new source and called
			 * yylex().  If so, then we have to assure
```

[↑ Back to docs](lexer_cpp_docs.md)

### `called`

```
			 * possible that this happened because the user
			 * just pointed yyin at a new source and called
			 * yylex().  If so, then we have to assure
```

[↑ Back to docs](lexer_cpp_docs.md)

### `can`

```

/* A lexical scanner generated by flex */

```

[↑ Back to docs](lexer_cpp_docs.md)

### `cannot`

```
    if (errno) {
        return fprintf(stderr, "[SQL-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `capacity`

```
    size_t yy_buffer_stack_top; /**< index of top of stack. */
    size_t yy_buffer_stack_max; /**< capacity of stack. */
    YY_BUFFER_STATE * yy_buf...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `care`

```
					{
					/* Note: because we've taken care in
					 * yy_get_next_buffer() to have set up
```

[↑ Back to docs](lexer_cpp_docs.md)

### `case`

```
/* On IA-64, the buffer size is 16k, not 8k.
 * Moreover, YY_BUF_SIZE is 2*YY_READ_BUF_SIZE in the general case.
 * Ditto for the __ia64__ case accord...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `cast`

```

	c = *(unsigned char *) yyg->yy_c_buf_p;	/* cast for 8-bit char's */
	*yyg->yy_c_buf_p = '\0';	/* preserve yytext */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `castless`

```
	 * that use void* generic pointers.  It works with the latter
	 * because both ANSI C and C++ allow castless assignment from
	 * any pointer type to ...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `catch`

```

/* The intent behind this definition is that it'll catch
 * any uses of REJECT which flex missed.
```

[↑ Back to docs](lexer_cpp_docs.md)

### `cause`

```
	 * shouldn't try reading from the input source any more.  We might
	 * still have a bunch of tokens to match, though, because of
	 * possible backing...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `causes`

```

	/* We always need two end-of-buffer characters.  The first causes
	 * a transition to the end-of-buffer state.  The second causes
```

[↑ Back to docs](lexer_cpp_docs.md)

### `chance`

```
 * down here because we want the user's section 1 to have been scanned first.
 * The user has a chance to override it with an option.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `change`

```
	 *
	 * When we actually see the EOF, we change the status to "new"
	 * (via yyrestart()), so that the user can continue scanning by
```

[↑ Back to docs](lexer_cpp_docs.md)

### `char`

```
#else
typedef signed char flex_int8_t;
typedef short int flex_int16_t;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `character`

```

/* The state buf must be large enough to hold one state per character in the main buffer.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `characters`

```
    
/* Return all but the first "n" matched characters back to the input stream. */
#define yyless(n) \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `chars`

```
	 */
	int yy_n_chars;

```

[↑ Back to docs](lexer_cpp_docs.md)

### `clear`

```
			errno=0; \
			clearerr(yyin); \
			} \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `clearerr`

```
			errno=0; \
			clearerr(yyin); \
			} \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `code`

```
	yyg->yytext_ptr = yy_bp; \
/* %% [2.0] code to fiddle yytext and yyleng for yymore() goes here \ */\
	yyleng = (int) (yy_cp - yy_bp); \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `colon`

```

/* No semi-colon after return; correct usage is to write "yyterminate();" -
 * we don't want an extra ';' after the "return" because that will cause
```

[↑ Back to docs](lexer_cpp_docs.md)

### `column`

```

#ifdef yyget_column
#define sqlget_column_ALREADY_DEFINED
```

[↑ Back to docs](lexer_cpp_docs.md)

### `compatibility`

```
 * to BEGIN to return to the state.  The YYSTATE alias is for lex
 * compatibility.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `compiler`

```

/* First, we deal with  platform-specific or compiler-specific issues. */

```

[↑ Back to docs](lexer_cpp_docs.md)

### `compilers`

```
 * we don't want an extra ';' after the "return" because that will cause
 * some compilers to complain about unreachable statements.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `complain`

```
 * we don't want an extra ';' after the "return" because that will cause
 * some compilers to complain about unreachable statements.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `compressed`

```
				{
/* %% [14.0] code to do back-up for compressed tables and set up yy_cp goes here */
				yy_cp = yyg->yy_last_accepting_cpos;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `condition`

```

/* Enter a start condition.  This macro really ought to take a parameter,
 * but we do it the disgusting crufty way forced on us by the ()-less
```

[↑ Back to docs](lexer_cpp_docs.md)

### `conflicts`

```

/* %if-c-only SNIP! this currently causes conflicts with the c++ scanner */
/* yylex_destroy is for both reentrant and non-reentrant scanners. */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `consider`

```

	/* Whether we're considered to be at the beginning of a line.
	 * If so, '^' rules will be active on the next match, otherwise
```

[↑ Back to docs](lexer_cpp_docs.md)

### `considered`

```

	/* Whether we're considered to be at the beginning of a line.
	 * If so, '^' rules will be active on the next match, otherwise
```

[↑ Back to docs](lexer_cpp_docs.md)

### `consistency`

```
			 * yylex().  If so, then we have to assure
			 * consistency between YY_CURRENT_BUFFER and our
			 * globals.  Here is the right place to do so, be...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `const`

```
/* TODO: this is always defined, so inline it */
#define yyconst const

```

[↑ Back to docs](lexer_cpp_docs.md)

### `contain`

```
/* %if-c-only Standard (non-C++) definition */
/* This used to be an fputs(), but since the string might contain NUL's,
 * we now use fwrite().
```

[↑ Back to docs](lexer_cpp_docs.md)

### `continue`

```
	 * When we actually see the EOF, we change the status to "new"
	 * (via yyrestart()), so that the user can continue scanning by
	 * just pointing yyi...
```

[↑ Back to docs](lexer_cpp_docs.md)


## D

### `DATA`

```
#line 76 "lexer.l"
{ return DATA; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DATABASE`

```
#line 77 "lexer.l"
{ return DATABASE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DATABASES`

```
#line 78 "lexer.l"
{ return DATABASES; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DATE`

```
#line 79 "lexer.l"
{ return DATE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DATETIME`

```
#line 80 "lexer.l"
{ return DATETIME; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DAY`

```
#line 81 "lexer.l"
{ return DAY; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DAYS`

```
#line 82 "lexer.l"
{ return DAYS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DECIMAL`

```
#line 85 "lexer.l"
{ return DECIMAL; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DEFAULT`

```
#line 86 "lexer.l"
{ return DEFAULT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DELETE`

```
#line 87 "lexer.l"
{ return DELETE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DELIMITER`

```
#line 88 "lexer.l"
{ return DELIMITER; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DESC`

```
#line 89 "lexer.l"
{ return DESC; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DFA`

```

/* %% [1.5] DFA */

```

[↑ Back to docs](lexer_cpp_docs.md)

### `DISTINCT`

```
#line 83 "lexer.l"
{ return DISTINCT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DOUBLE`

```
#line 84 "lexer.l"
{ return DOUBLE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DOUBLE_VALUE`

```
    yylval->double_value = atof(yytext);
    return DOUBLE_VALUE;
}
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DROP`

```
#line 90 "lexer.l"
{ return DROP; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `DUMP`

```
#line 64 "lexer.l"
{ return DUMP; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Default`

```

/* Default declaration of generated scanner - a define so the user can
 * easily add parameters.
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Defined`

```

/* Defined in main.c */
#ifdef YY_STDINIT
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Destroy`

```

/** Destroy the buffer.
 * @param b a buffer created with yy_create_buffer()
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Discard`

```

/** Discard all buffered characters. On the next scan, YY_INPUT will be called.
 * @param b the buffer state to be flushed, usually @c YY_CURRENT_BUF...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Ditto`

```
 * Moreover, YY_BUF_SIZE is 2*YY_READ_BUF_SIZE in the general case.
 * Ditto for the __ia64__ case accordingly.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Don`

```

/* Done after the current pattern has been matched and before the
 * corresponding action - sets up yytext.
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Done`

```

/* Done after the current pattern has been matched and before the
 * corresponding action - sets up yytext.
```

[↑ Back to docs](lexer_cpp_docs.md)


## E

### `ECHO`

```
/* Copy whatever the last rule matched to the standard output. */
#ifndef ECHO
/* %if-c-only Standard (non-C++) definition */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `EINTR`

```
			{ \
			if( errno != EINTR) \
				{ \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `EINVAL`

```
    if (ptr_yy_globals == NULL){
        errno = EINVAL;
        return 1;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `ELSE`

```
#line 91 "lexer.l"
{ return ELSE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `EMBEDDING`

```
#line 92 "lexer.l"
{ return EMBEDDING; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `END`

```
/* Action number for EOF rule of a given start state. */
#define YY_STATE_EOF(state) (YY_END_OF_BUFFER + state + 1)
/* Special action meaning "start p...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `ENOMEM`

```
    if (*ptr_yy_globals == NULL){
        errno = ENOMEM;
        return 1;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `EOB`

```

#define EOB_ACT_CONTINUE_SCAN 0
#define EOB_ACT_END_OF_FILE 1
```

[↑ Back to docs](lexer_cpp_docs.md)

### `EOB_ACT_CONTINUE_SCAN`

```

#define EOB_ACT_CONTINUE_SCAN 0
#define EOB_ACT_END_OF_FILE 1
```

[↑ Back to docs](lexer_cpp_docs.md)

### `EOB_ACT_END_OF_FILE`

```
#define EOB_ACT_CONTINUE_SCAN 0
#define EOB_ACT_END_OF_FILE 1
#define EOB_ACT_LAST_MATCH 2
```

[↑ Back to docs](lexer_cpp_docs.md)

### `EOB_ACT_LAST_MATCH`

```
#define EOB_ACT_END_OF_FILE 1
#define EOB_ACT_LAST_MATCH 2
    
```

[↑ Back to docs](lexer_cpp_docs.md)

### `EOF`

```
#define YYSTATE YY_START
/* Action number for EOF rule of a given start state. */
#define YY_STATE_EOF(state) (YY_END_OF_BUFFER + state + 1)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `EQUAL`

```
#line 233 "lexer.l"
{ return EQUAL; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `EXCEPT`

```
#line 94 "lexer.l"
{ return EXCEPT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `EXECUTE`

```
#line 96 "lexer.l"
{ return EXECUTE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `EXISTS`

```
#line 97 "lexer.l"
{ return EXISTS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `EXPLAIN`

```
#line 98 "lexer.l"
{ return EXPLAIN; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `EXPORT`

```
#line 99 "lexer.l"
{ return EXPORT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `EXTRACT`

```
#line 95 "lexer.l"
{ return EXTRACT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `End`

```

/* %endif End reentrant structures and macros. */

```

[↑ Back to docs](lexer_cpp_docs.md)

### `Enter`

```

/* Enter a start condition.  This macro really ought to take a parameter,
 * but we do it the disgusting crufty way forced on us by the ()-less
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Error`

```
    if (errno) {
        return fprintf(stderr, "[SQL-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Extend`

```
	if ((yyg->yy_n_chars + number_to_move) > YY_CURRENT_BUFFER_LVALUE->yy_buf_size) {
		/* Extend the array by 50%, plus the number we really need. */
		...
```

[↑ Back to docs](lexer_cpp_docs.md)


## F

### `FALLTHROUGH`

```

					/*FALLTHROUGH*/

```

[↑ Back to docs](lexer_cpp_docs.md)

### `FALSE`

```
#line 100 "lexer.l"
{ return FALSE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `FILE`

```
/* Special action meaning "start processing a new file". */
#define YY_NEW_FILE yyrestart( yyin , yyscanner )
#define YY_END_OF_BUFFER_CHAR 0
```

[↑ Back to docs](lexer_cpp_docs.md)

### `FILES`

```
#line 101 "lexer.l"
{ return FILES; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `FLEXINT_H`

```

#ifndef FLEXINT_H
#define FLEXINT_H
```

[↑ Back to docs](lexer_cpp_docs.md)

### `FLEX_BETA`

```
#if YY_FLEX_SUBMINOR_VERSION > 0
#define FLEX_BETA
#endif
```

[↑ Back to docs](lexer_cpp_docs.md)

### `FLEX_DEBUG`

```

#define FLEX_DEBUG
typedef flex_uint8_t YY_CHAR;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `FLEX_SCANNER`

```

#define FLEX_SCANNER
#define YY_FLEX_MAJOR_VERSION 2
```

[↑ Back to docs](lexer_cpp_docs.md)

### `FLOAT`

```
#line 41 "lexer.l"
{ return BFLOAT16; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `FLOAT16`

```
#line 41 "lexer.l"
{ return BFLOAT16; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `FLUSH`

```
static void yy_init_buffer ( YY_BUFFER_STATE b, FILE *file , yyscan_t yyscanner );
#define YY_FLUSH_BUFFER yy_flush_buffer( YY_CURRENT_BUFFER , yyscan...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `FOLLOWER`

```
#line 105 "lexer.l"
{ return FOLLOWER; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `FORMAT`

```
#line 106 "lexer.l"
{ return FORMAT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `FROM`

```
#line 107 "lexer.l"
{ return FROM; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `FULL`

```
#line 108 "lexer.l"
{ return FULL; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `FUSION`

```
#line 109 "lexer.l"
{ return FUSION; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `First`

```

/* First, we deal with  platform-specific or compiler-specific issues. */

```

[↑ Back to docs](lexer_cpp_docs.md)

### `Flush`

```
		{
		/* Flush out information for old buffer. */
		*yyg->yy_c_buf_p = yyg->yy_hold_char;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `For`

```

/* For convenience, these vars (plus the bison vars far below)
   are macros in the reentrant scanner. */
```

[↑ Back to docs](lexer_cpp_docs.md)


## G

### `GLOBAL`

```
#line 110 "lexer.l"
{ return GLOBAL; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `GREATER_EQ`

```
#line 237 "lexer.l"
{ return GREATER_EQ; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `GROUP`

```
#line 111 "lexer.l"
{ return GROUP; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Get`

```

/* Gets input and stuffs it into "buf".  number of characters read, or YY_NULL,
 * is returned in "result".
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Gets`

```

/* Gets input and stuffs it into "buf".  number of characters read, or YY_NULL,
 * is returned in "result".
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Guarantees`

```
/* Allocates the stack if it does not exist.
 *  Guarantees space for at least one push.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)


## H

### `HAVING`

```
#line 112 "lexer.l"
{ return HAVING; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `HEADER`

```
#line 113 "lexer.l"
{ return HEADER; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `HIGHLIGHT`

```
#line 114 "lexer.l"
{ return HIGHLIGHT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `HISTORY`

```
#line 115 "lexer.l"
{ return HISTORY; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `HOUR`

```
#line 116 "lexer.l"
{ return HOUR; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `HOURS`

```
#line 117 "lexer.l"
{ return HOURS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `HUGEINT`

```
#line 118 "lexer.l"
{ return HUGEINT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Here`

```
			 * consistency between YY_CURRENT_BUFFER and our
			 * globals.  Here is the right place to do so, because
			 * this is the first action (other th...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Holds`

```

/* Holds the entire state of the reentrant scanner. */
struct yyguts_t
```

[↑ Back to docs](lexer_cpp_docs.md)


## I

### `IDENTIFIER`

```
    memcpy(yylval->str_value, (char*)(yytext + 1), str_len - 1);
    return IDENTIFIER;
}
```

[↑ Back to docs](lexer_cpp_docs.md)

### `IGNORE`

```
#line 120 "lexer.l"
{ return IGNORE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `IMPORT`

```
#line 121 "lexer.l"
{ return IMPORT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `INDEX`

```
#line 123 "lexer.l"
{ return INDEX; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `INDEXES`

```
#line 124 "lexer.l"
{ return INDEXES; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `INITIAL`

```

#define INITIAL 0
#define SINGLE_QUOTED_STRING 1
```

[↑ Back to docs](lexer_cpp_docs.md)

### `INNER`

```
#line 125 "lexer.l"
{ return INNER; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `INSERT`

```
#line 126 "lexer.l"
{ return INSERT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `INT`

```

#define  YY_INT_ALIGNED short int

```

[↑ Back to docs](lexer_cpp_docs.md)

### `INT16_MAX`

```
#endif
#ifndef INT16_MAX
#define INT16_MAX              (32767)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `INT16_MIN`

```
#endif
#ifndef INT16_MIN
#define INT16_MIN              (-32767-1)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `INT32_MAX`

```
#endif
#ifndef INT32_MAX
#define INT32_MAX              (2147483647)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `INT32_MIN`

```
#endif
#ifndef INT32_MIN
#define INT32_MIN              (-2147483647-1)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `INT8_MAX`

```
#endif
#ifndef INT8_MAX
#define INT8_MAX               (127)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `INT8_MIN`

```
/* Limits of integral types. */
#ifndef INT8_MIN
#define INT8_MIN               (-128)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `INTEGER`

```
#line 127 "lexer.l"
{ return INTEGER; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `INTERSECT`

```
#line 129 "lexer.l"
{ return INTERSECT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `INTERVAL`

```
#line 130 "lexer.l"
{ return INTERVAL; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `INTO`

```
#line 131 "lexer.l"
{ return INTO; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Immediately`

```

/** Immediately switch to a different input stream.
 * @param input_file A readable stream.
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Include`

```
				b->yy_ch_buf = (char *)
					/* Include room in for 2 EOB chars. */
					yyrealloc( (void *) b->yy_ch_buf,
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Increase`

```

		/* Increase the buffer to prepare for a possible push. */
		yy_size_t grow_size = 8 /* arbitrary grow size */;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Initialization`

```
    struct yyguts_t * yyg = (struct yyguts_t*)yyscanner;
    /* Initialization is the same as for the non-reentrant scanner.
     * This function is c...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Initializes`

```

/* Initializes or reinitializes a buffer.
 * This function is sometimes called more than once on the same buffer,
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Integer`

```
    if (errno) {
        return fprintf(stderr, "[SQL-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Internal`

```
/*
 * Internal utility routines.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)


## J

### `JOIN`

```
#line 133 "lexer.l"
{ return JOIN; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)


## K

### `KEY`

```
#line 134 "lexer.l"
{ return KEY; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)


## L

### `LEADER`

```
#line 135 "lexer.l"
{ return LEADER; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `LEARNER`

```
#line 136 "lexer.l"
{ return LEARNER; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `LEFT`

```
#line 137 "lexer.l"
{ return LEFT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `LESS_EQ`

```
#line 236 "lexer.l"
{ return LESS_EQ; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `LIKE`

```
#line 138 "lexer.l"
{ return LIKE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `LIMIT`

```

/* C99 says to define __STDC_LIMIT_MACROS before including stdint.h,
 * if you want the limit (max/min) macros for int types. 
```

[↑ Back to docs](lexer_cpp_docs.md)

### `LINE`

```
    
    #define YY_LESS_LINENO(n)
    #define YY_LINENO_REWIND_TO(ptr)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `LINTED`

```
#ifndef YY_BREAK
#define YY_BREAK /*LINTED*/break;
#endif
```

[↑ Back to docs](lexer_cpp_docs.md)

### `LOG`

```
#line 56 "lexer.l"
{ return CATALOG; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `LOGS`

```
#line 57 "lexer.l"
{ return CATALOGS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `LONG_VALUE`

```
    }
    return LONG_VALUE;
}
```

[↑ Back to docs](lexer_cpp_docs.md)

### `LSEG`

```
#line 143 "lexer.l"
{ return LSEG; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Leave`

```

    /* By setting to 0xAA, we expose bugs in yy_init_globals. Leave at 0x00 for releases. */
    memset(*ptr_yy_globals,0x00,sizeof(struct yyguts_t))...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Lexer`

```
    if (errno) {
        return fprintf(stderr, "[SQL-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Limits`

```

/* Limits of integral types. */
#ifndef INT8_MIN
```

[↑ Back to docs](lexer_cpp_docs.md)


## M

### `MATCH`

```
#define EOB_ACT_END_OF_FILE 1
#define EOB_ACT_LAST_MATCH 2
    
```

[↑ Back to docs](lexer_cpp_docs.md)

### `MAXSIM`

```
#line 145 "lexer.l"
{ return MAXSIM; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `MEMINDEX`

```
#line 147 "lexer.l"
{ return MEMINDEX; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `MEMORY`

```
#line 146 "lexer.l"
{ return MEMORY; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `MINUTE`

```
#line 148 "lexer.l"
{ return MINUTE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `MINUTES`

```
#line 149 "lexer.l"
{ return MINUTES; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `MONTH`

```
#line 150 "lexer.l"
{ return MONTH; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `MONTHS`

```
#line 151 "lexer.l"
{ return MONTHS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `MULTIVECTOR`

```
#line 152 "lexer.l"
{ return MULTIVECTOR; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Macros`

```

/* Macros after this point can all be overridden by user definitions in
 * section 1.
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Moreover`

```
/* On IA-64, the buffer size is 16k, not 8k.
 * Moreover, YY_BUF_SIZE is 2*YY_READ_BUF_SIZE in the general case.
 * Ditto for the __ia64__ case accord...
```

[↑ Back to docs](lexer_cpp_docs.md)


## N

### `NATURAL`

```
#line 153 "lexer.l"
{ return NATURAL; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `NODE`

```
#line 155 "lexer.l"
{ return NODE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `NODES`

```
#line 156 "lexer.l"
{ return NODES; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `NOT`

```
#line 157 "lexer.l"
{ return NOT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `NOT_EQ`

```
#line 234 "lexer.l"
{ return NOT_EQ; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `NUL`

```
/* Returned upon end-of-file. */
#define YY_NULL 0
/* %ok-for-header */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `NULL`

```
/* Returned upon end-of-file. */
#define YY_NULL 0
/* %ok-for-header */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `NULLABLE`

```
#line 154 "lexer.l"
{ return NULLABLE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Non`

```

/* C99 systems have <inttypes.h>. Non-C99 systems may or may not. */

```

[↑ Back to docs](lexer_cpp_docs.md)

### `Not`

```

    /* User-defined. Not touched by flex. */
    YY_EXTRA_TYPE yyextra_r;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Note`

```

		/* Note that here we test for yy_c_buf_p "<=" to the position
		 * of the first EOB in the buffer, since yy_c_buf_p will
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Number`

```

	/* Number of characters read into yy_ch_buf, not including EOB
	 * characters.
```

[↑ Back to docs](lexer_cpp_docs.md)


## O

### `OBJECT`

```
#line 158 "lexer.l"
{ return OBJECT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `OBJECTS`

```
#line 159 "lexer.l"
{ return OBJECTS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `OFF`

```
		*yy_cp = yyg->yy_hold_char; \
		YY_RESTORE_YY_MORE_OFFSET \
		yyg->yy_c_buf_p = yy_cp = yy_bp + yyless_macro_arg - YY_MORE_ADJ; \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `OFFSET`

```
		*yy_cp = yyg->yy_hold_char; \
		YY_RESTORE_YY_MORE_OFFSET \
		yyg->yy_c_buf_p = yy_cp = yy_bp + yyless_macro_arg - YY_MORE_ADJ; \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `ONLY`

```
/* yylex_init is special because it creates the scanner itself, so it is
 * the ONLY reentrant function that doesn't take the scanner as the last argu...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `OPTIMIZE`

```
#line 163 "lexer.l"
{ return OPTIMIZE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `ORDER`

```
#line 165 "lexer.l"
{ return ORDER; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `OUTER`

```
#line 166 "lexer.l"
{ return OUTER; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Okay`

```

			/* Okay, we're now positioned to make the NUL
			 * transition.  We couldn't have
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Only`

```

	/* Only push if top exists. Otherwise, replace top. */
	if (YY_CURRENT_BUFFER)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Otherwise`

```

	/* Only push if top exists. Otherwise, replace top. */
	if (YY_CURRENT_BUFFER)
```

[↑ Back to docs](lexer_cpp_docs.md)


## P

### `PATH`

```
#line 167 "lexer.l"
{ return PATH; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `PERSISTENCE`

```
#line 168 "lexer.l"
{ return PERSISTENCE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `POINT`

```
#line 59 "lexer.l"
{ return CHECKPOINT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `POLYGON`

```
#line 170 "lexer.l"
{ return POLYGON; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `PREPARE`

```
#line 171 "lexer.l"
{ return PREPARE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `PRIMARY`

```
#line 172 "lexer.l"
{ return PRIMARY; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `PROFILES`

```
#line 173 "lexer.l"
{ return PROFILES; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `PROPERTIES`

```
#line 174 "lexer.l"
{ return PROPERTIES; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Pop`

```

    /* Pop the buffer stack, destroying each element. */
	while(YY_CURRENT_BUFFER){
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Promotes`

```
/* %not-for-header */
/* Promotes a possibly negative, possibly signed char to an
 *   integer in range [0..255] for use as an array index.
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Pushes`

```
/* %if-c-or-c++ */
/** Pushes the new state onto the stack. The new state becomes
 *  the current state. This function will allocate the stack
```

[↑ Back to docs](lexer_cpp_docs.md)


## Q

### `QUERIES`

```
#line 175 "lexer.l"
{ return QUERIES; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `QUERY`

```
#line 176 "lexer.l"
{ return QUERY; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)


## R

### `REAL`

```
#line 177 "lexer.l"
{ return REAL; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `RECOVER`

```
#line 178 "lexer.l"
{ return RECOVER; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `REJECT`

```
/* The intent behind this definition is that it'll catch
 * any uses of REJECT which flex missed.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `REMOVE`

```
#line 181 "lexer.l"
{ return REMOVE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `RENAME`

```
#line 180 "lexer.l"
{ return RENAME; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `RESTORE`

```
		*yy_cp = yyg->yy_hold_char; \
		YY_RESTORE_YY_MORE_OFFSET \
		yyg->yy_c_buf_p = yy_cp = yy_bp + yyless_macro_arg - YY_MORE_ADJ; \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `RIGHT`

```
#line 182 "lexer.l"
{ return RIGHT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `ROWLIMIT`

```
#line 183 "lexer.l"
{ return ROWLIMIT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Read`

```

		/* Read in more data. */
		YY_INPUT( (&YY_CURRENT_BUFFER_LVALUE->yy_ch_buf[number_to_move]),
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Redefine`

```

/* Redefine yyless() so it works in section 3 code. */

```

[↑ Back to docs](lexer_cpp_docs.md)

### `Reentrant`

```

/* %if-c-only Reentrant structure and macros (non-C++). */
/* %if-reentrant */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Removes`

```
/* %if-c-or-c++ */
/** Removes and deletes the top of the stack, if present.
 *  The next element becomes the new top.
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Report`

```

/* Report a fatal error. */
#ifndef YY_FATAL_ERROR
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Reset`

```

					/* Reset buffer status. */
					yyrestart( yyin , yyscanner);
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Return`

```
/* %not-for-header */
/* Returned upon end-of-file. */
#define YY_NULL 0
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Returned`

```
/* %not-for-header */
/* Returned upon end-of-file. */
#define YY_NULL 0
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Returns`

```
 *
 * Returns the top of the stack, or NULL.
 */
```

[↑ Back to docs](lexer_cpp_docs.md)


## S

### `SEARCH`

```
#line 184 "lexer.l"
{ return SEARCH; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `SECOND`

```
#line 185 "lexer.l"
{ return SECOND; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `SECONDS`

```
#line 186 "lexer.l"
{ return SECONDS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `SEGMENT`

```
#line 190 "lexer.l"
{ return SEGMENT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `SEGMENTS`

```
#line 191 "lexer.l"
{ return SEGMENTS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `SELECT`

```
#line 187 "lexer.l"
{ return SELECT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `SESSION`

```
#line 188 "lexer.l"
{ return SESSION; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `SET`

```
		*yy_cp = yyg->yy_hold_char; \
		YY_RESTORE_YY_MORE_OFFSET \
		yyg->yy_c_buf_p = yy_cp = yy_bp + yyless_macro_arg - YY_MORE_ADJ; \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `SHOW`

```
#line 192 "lexer.l"
{ return SHOW; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `SINGLE_QUOTED_STRING`

```
#define INITIAL 0
#define SINGLE_QUOTED_STRING 1

```

[↑ Back to docs](lexer_cpp_docs.md)

### `SIZE_MAX`

```

#ifndef SIZE_MAX
#define SIZE_MAX               (~(size_t)0)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `SMALLINT`

```
#line 193 "lexer.l"
{ return SMALLINT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `SNAPSHOT`

```
#line 194 "lexer.l"
{ return SNAPSHOT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `SNAPSHOTS`

```
#line 195 "lexer.l"
{ return SNAPSHOTS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `SNIP`

```

/* %if-c-only SNIP! this currently causes conflicts with the c++ scanner */
/* yylex_destroy is for both reentrant and non-reentrant scanners. */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `SPARSE`

```
#line 196 "lexer.l"
{ return SPARSE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `SQL`

```
    if (errno) {
        return fprintf(stderr, "[SQL-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `STANDALONE`

```
#line 197 "lexer.l"
{ return STANDALONE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `STRING`

```
#define INITIAL 0
#define SINGLE_QUOTED_STRING 1

```

[↑ Back to docs](lexer_cpp_docs.md)

### `SYSTEM`

```
#line 198 "lexer.l"
{ return SYSTEM; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Same`

```
                          : NULL)
/* Same as previous macro, but useful when we know that the buffer stack is not
 * NULL or when we need an lvalue. F...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Set`

```
/* %if-c-only */
/** Setup the input buffer state to scan directly from a user-specified character buffer.
 * @param base the character buffer
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Setup`

```
/* %if-c-only */
/** Setup the input buffer state to scan directly from a user-specified character buffer.
 * @param base the character buffer
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Size`

```

/* Size of default input buffer. */
#ifndef YY_BUF_SIZE
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Special`

```
#define YY_STATE_EOF(state) (YY_END_OF_BUFFER + state + 1)
/* Special action meaning "start processing a new file". */
#define YY_NEW_FILE yyrestart( ...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Stack`

```
    size_t yy_buffer_stack_max; /**< capacity of stack. */
    YY_BUFFER_STATE * yy_buffer_stack; /**< Stack as an array. */
    char yy_hold_char;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Standard`

```

/* %if-c-only Standard (non-C++) definition */
/* %not-for-header */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Support`

```

		/* Support of yytext. */
		*yy_cp = yyg->yy_hold_char;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Switch`

```

/** Switch to a different input buffer.
 * @param new_buffer The new input buffer.
```

[↑ Back to docs](lexer_cpp_docs.md)


## T

### `TABLE`

```
#line 199 "lexer.l"
{ return TABLE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `TABLES`

```
#line 200 "lexer.l"
{ return TABLES; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `TASKS`

```
#line 201 "lexer.l"
{ return TASKS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `TENSOR`

```
#line 202 "lexer.l"
{ return TENSOR; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `TENSORARRAY`

```
#line 203 "lexer.l"
{ return TENSORARRAY; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `TEXT`

```
#line 204 "lexer.l"
{ return TEXT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `THEN`

```
#line 205 "lexer.l"
{ return THEN; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `TIME`

```
#line 80 "lexer.l"
{ return DATETIME; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `TIMESTAMP`

```
#line 207 "lexer.l"
{ return TIMESTAMP; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `TINYINT`

```
#line 208 "lexer.l"
{ return TINYINT; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `TODO`

```

/* TODO: this is always defined, so inline it */
#define yyconst const
```

[↑ Back to docs](lexer_cpp_docs.md)

### `TRANSACTION`

```
#line 210 "lexer.l"
{ return TRANSACTION; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `TRANSACTIONS`

```
#line 211 "lexer.l"
{ return TRANSACTIONS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `TRUE`

```
#line 212 "lexer.l"
{ return TRUE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `TUPLE`

```
#line 213 "lexer.l"
{ return TUPLE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `That`

```
 * the ONLY reentrant function that doesn't take the scanner as the last argument.
 * That's why we explicitly handle the declaration, instead of usin...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `The`

```
/* Translate the current start state into a value that can be later handed
 * to BEGIN to return to the state.  The YYSTATE alias is for lex
 * compat...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `These`

```
/* Accessor methods to globals.
   These are made visible to non-reentrant scanners for convenience. */

```

[↑ Back to docs](lexer_cpp_docs.md)

### `They`

```
	     base[size-1] != YY_END_OF_BUFFER_CHAR )
		/* They forgot to leave room for the EOB's. */
		return NULL;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `This`

```

/* Enter a start condition.  This macro really ought to take a parameter,
 * but we do it the disgusting crufty way forced on us by the ()-less
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Translate`

```
#define BEGIN yyg->yy_start = 1 + 2 *
/* Translate the current start state into a value that can be later handed
 * to BEGIN to return to the state.  ...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Try`

```

	/* Try to read more data. */

```

[↑ Back to docs](lexer_cpp_docs.md)


## U

### `UINT16_MAX`

```
#endif
#ifndef UINT16_MAX
#define UINT16_MAX             (65535U)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `UINT32_MAX`

```
#endif
#ifndef UINT32_MAX
#define UINT32_MAX             (4294967295U)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `UINT8_MAX`

```
#endif
#ifndef UINT8_MAX
#define UINT8_MAX              (255U)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `UNION`

```
#line 214 "lexer.l"
{ return UNION; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `UNIQUE`

```
#line 215 "lexer.l"
{ return UNIQUE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `UNSIGNED`

```
#line 216 "lexer.l"
{ return UNSIGNED; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `UPDATE`

```
#line 218 "lexer.l"
{ return UPDATE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `USE`

```
 */
#ifndef YY_USER_ACTION
#define YY_USER_ACTION
```

[↑ Back to docs](lexer_cpp_docs.md)

### `USING`

```
#line 217 "lexer.l"
{ return USING; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `UUID`

```
#line 219 "lexer.l"
{ return UUID; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Undo`

```
		{ \
		/* Undo effects of setting up yytext. */ \
        int yyless_macro_arg = (n); \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Unknown`

```
#line 277 "lexer.l"
{ fprintf(stderr, "[SQL-Lexer-Error] Unknown Character: %c\n", yytext[0]); return 0; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Unterminated`

```
#line 275 "lexer.l"
{ fprintf(stderr, "[SQL-Lexer-Error] Unterminated string\n"); return 0; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `User`

```

    /* User-defined. Not touched by flex. */
    YY_EXTRA_TYPE yyextra_r;
```

[↑ Back to docs](lexer_cpp_docs.md)


## V

### `VALUES`

```
#line 221 "lexer.l"
{ return VALUES; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `VARCHAR`

```
#line 224 "lexer.l"
{ return VARCHAR; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `VARIABLE`

```
#line 222 "lexer.l"
{ return VARIABLE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `VARIABLES`

```
#line 223 "lexer.l"
{ return VARIABLES; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `VECTOR`

```
#line 152 "lexer.l"
{ return MULTIVECTOR; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `VIEW`

```
#line 226 "lexer.l"
{ return VIEW; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)


## W

### `WHEN`

```
#line 227 "lexer.l"
{ return WHEN; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `WHERE`

```
#line 228 "lexer.l"
{ return WHERE; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `WITH`

```
#line 229 "lexer.l"
{ return WITH; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `When`

```
#define YY_BUFFER_NORMAL 1
	/* When an EOF's been seen but there's still some text to process
	 * then we mark the buffer as YY_EOF_PENDING, to indica...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Whether`

```

	/* Whether we "own" the buffer - i.e., we know we created it,
	 * and can realloc() it to grow it, and should free() it to
```

[↑ Back to docs](lexer_cpp_docs.md)

### `Why`

```
int yyerror(const char *msg) {
    fprintf(stderr, "[Why here?] %s\n",msg); return 0;
}
```

[↑ Back to docs](lexer_cpp_docs.md)


## Y

### `YEAR`

```
#line 230 "lexer.l"
{ return YEAR; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YEARS`

```
#line 231 "lexer.l"
{ return YEARS; }
	YY_BREAK
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YYLTYPE`

```

    YYLTYPE * yylloc_r;

```

[↑ Back to docs](lexer_cpp_docs.md)

### `YYSTATE`

```
/* Translate the current start state into a value that can be later handed
 * to BEGIN to return to the state.  The YYSTATE alias is for lex
 * compat...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YYSTYPE`

```

    YYSTYPE * yylval_r;

```

[↑ Back to docs](lexer_cpp_docs.md)

### `YYTABLES_NAME`

```
/* %define-yytables   The name for this specific scanner's tables. */
#define YYTABLES_NAME "yytables"
/* %endif */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_AT_BOL`

```
	}
#define YY_AT_BOL() (YY_CURRENT_BUFFER_LVALUE->yy_at_bol)

```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_BREAK`

```
/* Code executed at the end of each rule. */
#ifndef YY_BREAK
#define YY_BREAK /*LINTED*/break;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_BUFFER_EOF_PENDING`

```
	 */
#define YY_BUFFER_EOF_PENDING 2

```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_BUFFER_NEW`

```

#define YY_BUFFER_NEW 0
#define YY_BUFFER_NORMAL 1
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_BUFFER_NORMAL`

```
#define YY_BUFFER_NEW 0
#define YY_BUFFER_NORMAL 1
	/* When an EOF's been seen but there's still some text to process
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_BUFFER_STATE`

```

#ifndef YY_TYPEDEF_YY_BUFFER_STATE
#define YY_TYPEDEF_YY_BUFFER_STATE
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_BUF_SIZE`

```
/* Size of default input buffer. */
#ifndef YY_BUF_SIZE
#ifdef __ia64__
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_CHAR`

```
 */
#define YY_SC_TO_UI(c) ((YY_CHAR) (c))
/* %ok-for-header */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_CURRENT_BUFFER`

```
#define yytext yyg->yytext_r
#define yylineno (YY_CURRENT_BUFFER_LVALUE->yy_bs_lineno)
#define yycolumn (YY_CURRENT_BUFFER_LVALUE->yy_bs_column)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_CURRENT_BUFFER_LVALUE`

```
#define yytext yyg->yytext_r
#define yylineno (YY_CURRENT_BUFFER_LVALUE->yy_bs_lineno)
#define yycolumn (YY_CURRENT_BUFFER_LVALUE->yy_bs_column)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_DECL`

```
 */
#ifndef YY_DECL
#define YY_DECL_IS_OURS 1
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_DECL_IS_OURS`

```
#ifndef YY_DECL
#define YY_DECL_IS_OURS 1
/* %if-c-only Standard (non-C++) definition */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_DO_BEFORE_ACTION`

```
		yyg->yy_c_buf_p = yy_cp = yy_bp + yyless_macro_arg - YY_MORE_ADJ; \
		YY_DO_BEFORE_ACTION; /* set up yytext again */ \
		} \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_END_OF_BUFFER`

```
/* Action number for EOF rule of a given start state. */
#define YY_STATE_EOF(state) (YY_END_OF_BUFFER + state + 1)
/* Special action meaning "start p...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_END_OF_BUFFER_CHAR`

```
#define YY_NEW_FILE yyrestart( yyin , yyscanner )
#define YY_END_OF_BUFFER_CHAR 0

```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_EOF_PENDING`

```
	/* When an EOF's been seen but there's still some text to process
	 * then we mark the buffer as YY_EOF_PENDING, to indicate that we
	 * shouldn't tr...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_EXIT_FAILURE`

```

#ifndef YY_EXIT_FAILURE
#define YY_EXIT_FAILURE 2
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_EXTRA_TYPE`

```

#ifndef YY_EXTRA_TYPE
#define YY_EXTRA_TYPE void *
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_FATAL_ERROR`

```
		if ( c == EOF && ferror( yyin ) ) \
			YY_FATAL_ERROR( "input in flex scanner failed" ); \
		result = n; \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_FLEX_MAJOR_VERSION`

```
#define FLEX_SCANNER
#define YY_FLEX_MAJOR_VERSION 2
#define YY_FLEX_MINOR_VERSION 6
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_FLEX_MINOR_VERSION`

```
#define YY_FLEX_MAJOR_VERSION 2
#define YY_FLEX_MINOR_VERSION 6
#define YY_FLEX_SUBMINOR_VERSION 4
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_FLEX_SUBMINOR_VERSION`

```
#define YY_FLEX_MINOR_VERSION 6
#define YY_FLEX_SUBMINOR_VERSION 4
#if YY_FLEX_SUBMINOR_VERSION > 0
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_FLUSH_BUFFER`

```
static void yy_init_buffer ( YY_BUFFER_STATE b, FILE *file , yyscan_t yyscanner );
#define YY_FLUSH_BUFFER yy_flush_buffer( YY_CURRENT_BUFFER , yyscan...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_INPUT`

```
 */
#ifndef YY_INPUT
#define YY_INPUT(buf,result,max_size) \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_INT_ALIGNED`

```

#define  YY_INT_ALIGNED short int

```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_LESS_LINENO`

```
    
    #define YY_LESS_LINENO(n)
    #define YY_LINENO_REWIND_TO(ptr)
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_LINENO_REWIND_TO`

```
    #define YY_LESS_LINENO(n)
    #define YY_LINENO_REWIND_TO(ptr)
    
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_MORE_ADJ`

```
		YY_RESTORE_YY_MORE_OFFSET \
		yyg->yy_c_buf_p = yy_cp = yy_bp + yyless_macro_arg - YY_MORE_ADJ; \
		YY_DO_BEFORE_ACTION; /* set up yytext again */ \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_NEED_STRLEN`

```

#ifdef YY_NEED_STRLEN
static int yy_flex_strlen ( const char * , yyscan_t yyscanner);
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_NEW_FILE`

```
/* Special action meaning "start processing a new file". */
#define YY_NEW_FILE yyrestart( yyin , yyscanner )
#define YY_END_OF_BUFFER_CHAR 0
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_NO_INPUT`

```
#line 1413 "lexer.cpp"
#define YY_NO_INPUT 1

```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_NO_UNISTD_H`

```

#ifndef YY_NO_UNISTD_H
/* Special case for "unistd.h", since it is non-ANSI. We include it way
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_NO_UNPUT`

```
/* %not-for-header */
#ifndef YY_NO_UNPUT
    
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_NULL`

```
/* Returned upon end-of-file. */
#define YY_NULL 0
/* %ok-for-header */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_NUM_RULES`

```
/* %% [4.0] data tables for the DFA and the user's section 1 definitions go here */
#define YY_NUM_RULES 219
#define YY_END_OF_BUFFER 220
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_READ_BUF_SIZE`

```
/* On IA-64, the buffer size is 16k, not 8k.
 * Moreover, YY_BUF_SIZE is 2*YY_READ_BUF_SIZE in the general case.
 * Ditto for the __ia64__ case accord...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_RESTORE_YY_MORE_OFFSET`

```
		*yy_cp = yyg->yy_hold_char; \
		YY_RESTORE_YY_MORE_OFFSET \
		yyg->yy_c_buf_p = yy_cp = yy_bp + yyless_macro_arg - YY_MORE_ADJ; \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_RULE_SETUP`

```

/* %% [6.0] YY_RULE_SETUP definition goes here */
#define YY_RULE_SETUP \
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_SC_TO_UI`

```
 */
#define YY_SC_TO_UI(c) ((YY_CHAR) (c))
/* %ok-for-header */
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_SKIP_YYWRAP`

```
#define sqlwrap(yyscanner) (/*CONSTCOND*/1)
#define YY_SKIP_YYWRAP

```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_START`

```
 */
#define YY_START ((yyg->yy_start - 1) / 2)
#define YYSTATE YY_START
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_START_STACK_INCR`

```
/* Number of entries by which start-condition stack grows. */
#ifndef YY_START_STACK_INCR
#define YY_START_STACK_INCR 25
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_STATE_BUF_SIZE`

```
 */
#define YY_STATE_BUF_SIZE   ((YY_BUF_SIZE + 2) * sizeof(yy_state_type))

```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_STATE_EOF`

```
/* Action number for EOF rule of a given start state. */
#define YY_STATE_EOF(state) (YY_END_OF_BUFFER + state + 1)
/* Special action meaning "start p...
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_STDINIT`

```
/* Defined in main.c */
#ifdef YY_STDINIT
    yyin = stdin;
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_STRUCT_YY_BUFFER_STATE`

```

#ifndef YY_STRUCT_YY_BUFFER_STATE
#define YY_STRUCT_YY_BUFFER_STATE
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_TYPEDEF_YY_BUFFER_STATE`

```

#ifndef YY_TYPEDEF_YY_BUFFER_STATE
#define YY_TYPEDEF_YY_BUFFER_STATE
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_TYPEDEF_YY_SCANNER_T`

```
/* An opaque pointer. */
#ifndef YY_TYPEDEF_YY_SCANNER_T
#define YY_TYPEDEF_YY_SCANNER_T
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_TYPEDEF_YY_SIZE_T`

```

#ifndef YY_TYPEDEF_YY_SIZE_T
#define YY_TYPEDEF_YY_SIZE_T
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_USER_ACTION`

```
 */
#ifndef YY_USER_ACTION
#define YY_USER_ACTION
```

[↑ Back to docs](lexer_cpp_docs.md)

### `YY_USER_INIT`

```

#ifdef YY_USER_INIT
		YY_USER_INIT;
```

[↑ Back to docs](lexer_cpp_docs.md)


## _

### `_bdebug`

```

void yyset_debug (int  _bdebug , yyscan_t yyscanner)
{
```

[↑ Back to docs](lexer_cpp_docs.md)

### `_column_no`

```

void yyset_column ( int _column_no , yyscan_t yyscanner );

```

[↑ Back to docs](lexer_cpp_docs.md)

### `_in_str`

```

void yyset_in  ( FILE * _in_str , yyscan_t yyscanner );

```

[↑ Back to docs](lexer_cpp_docs.md)

### `_line_number`

```

void yyset_lineno ( int _line_number , yyscan_t yyscanner );

```

[↑ Back to docs](lexer_cpp_docs.md)

### `_out_str`

```

void yyset_out  ( FILE * _out_str , yyscan_t yyscanner );

```

[↑ Back to docs](lexer_cpp_docs.md)

### `_probably_`

```

    /* If b is the current buffer, then yy_init_buffer was _probably_
     * called from yyrestart() or through yy_get_next_buffer.
```

[↑ Back to docs](lexer_cpp_docs.md)

### `_yybytes_len`

```
 * @param yybytes the byte buffer to scan
 * @param _yybytes_len the number of bytes in the buffer pointed to by @a bytes.
 * @param yyscanner The sca...
```

[↑ Back to docs](lexer_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
