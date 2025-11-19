# Keywords Index: expression_lexer.cpp

**Source:** `src/parser/expression_lexer.cpp`
**Total Keywords:** 500

---


## A

### `AND`

```
#line 31 "expression_lexer.l"
{ return AND; }
	YY_BREAK
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `ANSI`

```
#ifndef YY_NO_UNISTD_H
/* Special case for "unistd.h", since it is non-ANSI. We include it way
 * down here because we want the user's section 1 to ha...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `API`

```

/* User-visible API */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Accessor`

```

/* Accessor methods to globals.
   These are made visible to non-reentrant scanners for convenience. */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Action`

```
#define YYSTATE YY_START
/* Action number for EOF rule of a given start state. */
#define YY_STATE_EOF(state) (YY_END_OF_BUFFER + state + 1)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `After`

```
         */
      num_to_alloc = 1; /* After all that talk, this was set to 1 anyways... */
		yyg->yy_buffer_stack = (struct yy_buffer_state**)yyalloc
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Allocate`

```

/** Allocate and initialize an input buffer state.
 * @param file A readable stream.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Allocates`

```
/* %if-c-or-c++ */
/* Allocates the stack if it does not exist.
 *  Guarantees space for at least one push.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Amount`

```

/* Amount of stuff to slurp up with each read. */
#ifndef YY_READ_BUF_SIZE
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `able`

```

/* %if-tables-serialization */
/* %endif */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `about`

```
 * we don't want an extra ';' after the "return" because that will cause
 * some compilers to complain about unreachable statements.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `accepting`

```
    int *yy_start_stack;
    yy_state_type yy_last_accepting_state;
    char* yy_last_accepting_cpos;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `access`

```

/* We provide macros for accessing buffer states in case in the
 * future we want to put the buffer states in a more general
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `accessing`

```

/* We provide macros for accessing buffer states in case in the
 * future we want to put the buffer states in a more general
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `accommodates`

```

	/* The cast to (char *) in the following accommodates both
	 * implementations that use char* generic pointers, and those
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `accordingly`

```
 * Moreover, YY_BUF_SIZE is 2*YY_READ_BUF_SIZE in the general case.
 * Ditto for the __ia64__ case accordingly.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `accumulated`

```
					/* This happens because yy_g_n_b()
					 * sees that we've accumulated a
					 * token and flags that we need to
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `action`

```
#define YY_STATE_EOF(state) (YY_END_OF_BUFFER + state + 1)
/* Special action meaning "start processing a new file". */
#define YY_NEW_FILE yyrestart( ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `actions`

```

do_action:	/* This label is used only to access EOF actions. */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `active`

```

	/* Whether this is an "interactive" input source; if so, and
	 * if we're using stdio for input, then we want to use getc()
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `actually`

```
	 *
	 * When we actually see the EOF, we change the status to "new"
	 * (via yyrestart()), so that the user can continue scanning by
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `add`

```
/* Default declaration of generated scanner - a define so the user can
 * easily add parameters.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `after`

```
	 * if we're using stdio for input, then we want to use getc()
	 * instead of fread(), to make sure we stop fetching input after
	 * each newline.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `again`

```
		yyg->yy_c_buf_p = yy_cp = yy_bp + yyless_macro_arg - YY_MORE_ADJ; \
		YY_DO_BEFORE_ACTION; /* set up yytext again */ \
		} \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `ahead`

```
			 * transition.  We couldn't have
			 * yy_get_previous_state() go ahead and do it
			 * for us because it doesn't know how to deal
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `alias`

```
/* Translate the current start state into a value that can be later handed
 * to BEGIN to return to the state.  The YYSTATE alias is for lex
 * compat...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `all`

```

#ifdef yyalloc
#define expressionalloc_ALREADY_DEFINED
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `allocate`

```
 * @param yyscanner The scanner object.
 * @return the allocated buffer state.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `allocated`

```
 * @param yyscanner The scanner object.
 * @return the allocated buffer state.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `allocation`

```

		/* First allocation is just for 2 elements, since we don't know if this
		 * scanner will even need a stack. We use 2 instead of 1 to avoid an
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `allow`

```
	 * that use void* generic pointers.  It works with the latter
	 * because both ANSI C and C++ allow castless assignment from
	 * any pointer type to ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `already`

```
		 * of the first EOB in the buffer, since yy_c_buf_p will
		 * already have been incremented past the NUL character
		 * (since all states make trans...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `also`

```
 * this is a *pointer* to a scanner, as it will be allocated by this call (and
 * is the reason, too, why this function also must handle its own decla...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `always`

```

/* TODO: this is always defined, so inline it */
#define yyconst const
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `and`

```

/* begin standard C headers. */
/* %if-c-only */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `another`

```
					 * call the scanner after we return the
					 * YY_NULL, it'll still work - another
					 * YY_NULL will get returned.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `any`

```
	 * then we mark the buffer as YY_EOF_PENDING, to indicate that we
	 * shouldn't try reading from the input source any more.  We might
	 * still have ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `anyways`

```
         */
      num_to_alloc = 1; /* After all that talk, this was set to 1 anyways... */
		yyg->yy_buffer_stack = (struct yy_buffer_state**)yyalloc
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `arbitrary`

```
		/* Increase the buffer to prepare for a possible push. */
		yy_size_t grow_size = 8 /* arbitrary grow size */;

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `are`

```
/* For convenience, these vars (plus the bison vars far below)
   are macros in the reentrant scanner. */
#define yyin yyg->yyin_r
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `argument`

```
/* yylex_init is special because it creates the scanner itself, so it is
 * the ONLY reentrant function that doesn't take the scanner as the last argu...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `array`

```
/* Promotes a possibly negative, possibly signed char to an
 *   integer in range [0..255] for use as an array index.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `assignment`

```
	 * that use void* generic pointers.  It works with the latter
	 * because both ANSI C and C++ allow castless assignment from
	 * any pointer type to ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `associated`

```
/** Set the user-defined data. This data is never touched by the scanner.
 * @param user_defined The data to be associated with this scanner.
 * @para...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `assure`

```
			 * just pointed yyin at a new source and called
			 * yylex().  If so, then we have to assure
			 * consistency between YY_CURRENT_BUFFER and our
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `at_bol`

```
	 */
	int yy_at_bol;

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `atof`

```
{
    yylval->double_value = atof(yytext);
    return DOUBLE_VALUE;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `available`

```
 * is the reason, too, why this function also must handle its own declaration).
 * The user defined value in the first argument will be available to y...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `avoid`

```
		/* First allocation is just for 2 elements, since we don't know if this
		 * scanner will even need a stack. We use 2 instead of 1 to avoid an
		 * ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `away`

```
	/* It's okay to grow etc. this buffer, and we should throw it
	 * away when we're done.
	 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## B

### `BEGIN`

```
 * but we do it the disgusting crufty way forced on us by the ()-less
 * definition of BEGIN.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `BETWEEN`

```
#line 33 "expression_lexer.l"
{ return BETWEEN; }
	YY_BREAK
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `BOL`

```
	}
#define YY_AT_BOL() (YY_CURRENT_BUFFER_LVALUE->yy_at_bol)

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Begin`

```
/* %% [1.0] yytext/yyin/yyout/yy_state_type/yylineno etc. def's & init go here */
/* Begin user sect3 */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `But`

```
					 * try matching the token before
					 * proceeding.  But for input(),
					 * there's no matching to consider.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `back`

```
    
/* Return all but the first "n" matched characters back to the input stream. */
#define yyless(n) \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `backing`

```
	 * still have a bunch of tokens to match, though, because of
	 * possible backing-up.
	 *
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `bad`

```
	if ( ! b )
		YY_FATAL_ERROR( "bad buffer in yy_scan_bytes()" );

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `base`

```

YY_BUFFER_STATE yy_scan_buffer ( char *base, yy_size_t size , yyscan_t yyscanner );
YY_BUFFER_STATE yy_scan_string ( const char *yy_str , yyscan_t yy...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `because`

```
	 * shouldn't try reading from the input source any more.  We might
	 * still have a bunch of tokens to match, though, because of
	 * possible backing...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `becomes`

```
/* %if-c-or-c++ */
/** Pushes the new state onto the stack. The new state becomes
 *  the current state. This function will allocate the stack
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `been`

```
#define YY_BUFFER_NORMAL 1
	/* When an EOF's been seen but there's still some text to process
	 * then we mark the buffer as YY_EOF_PENDING, to indica...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `before`

```

/* C99 says to define __STDC_LIMIT_MACROS before including stdint.h,
 * if you want the limit (max/min) macros for int types. 
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `begin`

```

/* begin standard C headers. */
/* %if-c-only */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `beginning`

```

	/* Whether we're considered to be at the beginning of a line.
	 * If so, '^' rules will be active on the next match, otherwise
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `behind`

```

/* The intent behind this definition is that it'll catch
 * any uses of REJECT which flex missed.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `below`

```

/* For convenience, these vars (plus the bison vars far below)
   are macros in the reentrant scanner. */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `between`

```
			 * yylex().  If so, then we have to assure
			 * consistency between YY_CURRENT_BUFFER and our
			 * globals.  Here is the right place to do so, be...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `bison`

```

/* For convenience, these vars (plus the bison vars far below)
   are macros in the reentrant scanner. */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `bit`

```

	c = *(unsigned char *) yyg->yy_c_buf_p;	/* cast for 8-bit char's */
	*yyg->yy_c_buf_p = '\0';	/* preserve yytext */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `block`

```

	/* This block is copied from yy_switch_to_buffer. */
	if ( YY_CURRENT_BUFFER )
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `body`

```

	/* TODO. We should be able to replace this entire function body
	 * with
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `both`

```
/* %if-c-only SNIP! this currently causes conflicts with the c++ scanner */
/* yylex_destroy is for both reentrant and non-reentrant scanners. */
int ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `break`

```
				YY_FATAL_ERROR( "input in flex scanner failed" ); \
				break; \
				} \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `bridge`

```

/* %if-bison-bridge */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `buf`

```
/* %if-c-only */
#ifdef yy_create_buffer
#define expression_create_buffer_ALREADY_DEFINED
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `buffer`

```
/* %if-c-only */
#ifdef yy_create_buffer
#define expression_create_buffer_ALREADY_DEFINED
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `buffered`

```

/** Discard all buffered characters. On the next scan, YY_INPUT will be called.
 * @param b the buffer state to be flushed, usually @c YY_CURRENT_BUF...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `bugs`

```

    /* By setting to 0xAA, we expose bugs in yy_init_globals. Leave at 0x00 for releases. */
    memset(*ptr_yy_globals,0x00,sizeof(struct yyguts_t))...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `build`

```
			 * with the possibility of jamming (and we don't
			 * want to build jamming into it because then it
			 * will run more slowly).
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `bunch`

```
	 * shouldn't try reading from the input source any more.  We might
	 * still have a bunch of tokens to match, though, because of
	 * possible backing...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `but`

```
#if defined(__GNUC__) && __GNUC__ >= 3
#define yynoreturn __attribute__((__noreturn__))
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `byte`

```

#ifdef yy_scan_bytes
#define expression_scan_bytes_ALREADY_DEFINED
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `bytes`

```

#ifdef yy_scan_bytes
#define expression_scan_bytes_ALREADY_DEFINED
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## C

### `C99`

```

/* C99 systems have <inttypes.h>. Non-C99 systems may or may not. */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `CONSTCOND`

```

#define expressionwrap(yyscanner) (/*CONSTCOND*/1)
#define YY_SKIP_YYWRAP
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Can`

```
			else
				/* Can't grow it, we don't own it. */
				b->yy_ch_buf = NULL;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Character`

```
#line 87 "expression_lexer.l"
{ fprintf(stderr, "[EXPRESSION-Lexer-Error] Unknown Character: %c\n", yytext[0]); return 0; }
	YY_BREAK
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Clear`

```
#line 81 "expression_lexer.l"
{ BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see #170
	YY_BR...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Code`

```

/* Code executed at the beginning of each rule, after yytext and yyleng
 * have been set up.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Consume`

```
				{
				/* Consume the NUL. */
				yy_cp = ++yyg->yy_c_buf_p;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Contrast`

```
		 * (since all states make transitions on EOB to the
		 * end-of-buffer state).  Contrast this with the test
		 * in input().
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Copy`

```

/* Copy whatever the last rule matched to the standard output. */
#ifndef ECHO
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `c_str`

```
#line 84 "expression_lexer.l"
{ BEGIN INITIAL; yylval->str_value = strdup(string_buffer.str().c_str()); return STRING; }
	YY_BREAK
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `call`

```
			 * possible that this happened because the user
			 * just pointed yyin at a new source and called
			 * yylex().  If so, then we have to assure
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `called`

```
			 * possible that this happened because the user
			 * just pointed yyin at a new source and called
			 * yylex().  If so, then we have to assure
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `can`

```

/* A lexical scanner generated by flex */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `cannot`

```
    if (errno) {
        return fprintf(stderr, "[EXPRESSION-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `capacity`

```
    size_t yy_buffer_stack_top; /**< index of top of stack. */
    size_t yy_buffer_stack_max; /**< capacity of stack. */
    YY_BUFFER_STATE * yy_buf...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `care`

```
					{
					/* Note: because we've taken care in
					 * yy_get_next_buffer() to have set up
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `case`

```
/* On IA-64, the buffer size is 16k, not 8k.
 * Moreover, YY_BUF_SIZE is 2*YY_READ_BUF_SIZE in the general case.
 * Ditto for the __ia64__ case accord...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `cast`

```

	c = *(unsigned char *) yyg->yy_c_buf_p;	/* cast for 8-bit char's */
	*yyg->yy_c_buf_p = '\0';	/* preserve yytext */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `castless`

```
	 * that use void* generic pointers.  It works with the latter
	 * because both ANSI C and C++ allow castless assignment from
	 * any pointer type to ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `catch`

```

/* The intent behind this definition is that it'll catch
 * any uses of REJECT which flex missed.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `cause`

```
	 * shouldn't try reading from the input source any more.  We might
	 * still have a bunch of tokens to match, though, because of
	 * possible backing...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `causes`

```

	/* We always need two end-of-buffer characters.  The first causes
	 * a transition to the end-of-buffer state.  The second causes
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `chance`

```
 * down here because we want the user's section 1 to have been scanned first.
 * The user has a chance to override it with an option.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `change`

```
	 *
	 * When we actually see the EOF, we change the status to "new"
	 * (via yyrestart()), so that the user can continue scanning by
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `char`

```
#else
typedef signed char flex_int8_t;
typedef short int flex_int16_t;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `character`

```

/* The state buf must be large enough to hold one state per character in the main buffer.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `characters`

```
    
/* Return all but the first "n" matched characters back to the input stream. */
#define yyless(n) \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `chars`

```
	 */
	int yy_n_chars;

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `clear`

```
			errno=0; \
			clearerr(yyin); \
			} \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `clearerr`

```
			errno=0; \
			clearerr(yyin); \
			} \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `code`

```
	yyg->yytext_ptr = yy_bp; \
/* %% [2.0] code to fiddle yytext and yyleng for yymore() goes here \ */\
	yyleng = (int) (yy_cp - yy_bp); \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `colon`

```

/* No semi-colon after return; correct usage is to write "yyterminate();" -
 * we don't want an extra ';' after the "return" because that will cause
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `column`

```

#ifdef yyget_column
#define expressionget_column_ALREADY_DEFINED
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `compatibility`

```
 * to BEGIN to return to the state.  The YYSTATE alias is for lex
 * compatibility.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `compiler`

```

/* First, we deal with  platform-specific or compiler-specific issues. */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `compilers`

```
 * we don't want an extra ';' after the "return" because that will cause
 * some compilers to complain about unreachable statements.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `complain`

```
 * we don't want an extra ';' after the "return" because that will cause
 * some compilers to complain about unreachable statements.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `compressed`

```
				{
/* %% [14.0] code to do back-up for compressed tables and set up yy_cp goes here */
				yy_cp = yyg->yy_last_accepting_cpos;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `condition`

```

/* Enter a start condition.  This macro really ought to take a parameter,
 * but we do it the disgusting crufty way forced on us by the ()-less
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `conflicts`

```

/* %if-c-only SNIP! this currently causes conflicts with the c++ scanner */
/* yylex_destroy is for both reentrant and non-reentrant scanners. */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `consider`

```

	/* Whether we're considered to be at the beginning of a line.
	 * If so, '^' rules will be active on the next match, otherwise
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `considered`

```

	/* Whether we're considered to be at the beginning of a line.
	 * If so, '^' rules will be active on the next match, otherwise
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `consistency`

```
			 * yylex().  If so, then we have to assure
			 * consistency between YY_CURRENT_BUFFER and our
			 * globals.  Here is the right place to do so, be...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `const`

```
/* TODO: this is always defined, so inline it */
#define yyconst const

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `contain`

```
/* %if-c-only Standard (non-C++) definition */
/* This used to be an fputs(), but since the string might contain NUL's,
 * we now use fwrite().
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `continue`

```
	 * When we actually see the EOF, we change the status to "new"
	 * (via yyrestart()), so that the user can continue scanning by
	 * just pointing yyi...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `convenience`

```

/* For convenience, these vars (plus the bison vars far below)
   are macros in the reentrant scanner. */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `convention`

```
/* yylex_init_extra has the same functionality as yylex_init, but follows the
 * convention of taking the scanner as the last argument. Note however, ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `conversions`

```
	 * because both ANSI C and C++ allow castless assignment from
	 * any pointer type to void*, and deal with argument conversions
	 * as though doing a...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `convert`

```
					 * there's no matching to consider.
					 * So convert the EOB_ACT_LAST_MATCH
					 * to EOB_ACT_END_OF_FILE.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `copied`

```

	/* This block is copied from yy_switch_to_buffer. */
	if ( YY_CURRENT_BUFFER )
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `copy`

```
	*yy_cp = '\0'; \
/* %% [3.0] code to copy yytext_ptr to yytext[] goes here, if %array \ */\
	yyg->yy_c_buf_p = yy_cp;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `correct`

```

/* No semi-colon after return; correct usage is to write "yyterminate();" -
 * we don't want an extra ';' after the "return" because that will cause
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `corresponding`

```
/* Done after the current pattern has been matched and before the
 * corresponding action - sets up yytext.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `couldn`

```
			/* Okay, we're now positioned to make the NUL
			 * transition.  We couldn't have
			 * yy_get_previous_state() go ahead and do it
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `count`

```

    int yy_bs_lineno; /**< The line count. */
    int yy_bs_column; /**< The column count. */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `cpp`

```
#line 2 "expression_lexer.cpp"

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `created`

```

	/* Whether we "own" the buffer - i.e., we know we created it,
	 * and can realloc() it to grow it, and should free() it to
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `creates`

```

/* yylex_init is special because it creates the scanner itself, so it is
 * the ONLY reentrant function that doesn't take the scanner as the last arg...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `crufty`

```
/* Enter a start condition.  This macro really ought to take a parameter,
 * but we do it the disgusting crufty way forced on us by the ()-less
 * def...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `current`

```
#define BEGIN yyg->yy_start = 1 + 2 *
/* Translate the current start state into a value that can be later handed
 * to BEGIN to return to the state.  ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `current_state`

```
static yy_state_type yy_get_previous_state ( yyscan_t yyscanner );
static yy_state_type yy_try_NUL_trans ( yy_state_type current_state  , yyscan_t yys...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `currently`

```

/* %if-c-only SNIP! this currently causes conflicts with the c++ scanner */
/* yylex_destroy is for both reentrant and non-reentrant scanners. */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## D

### `DFA`

```

/* %% [1.5] DFA */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `DOUBLE_VALUE`

```
    yylval->double_value = atof(yytext);
    return DOUBLE_VALUE;
}
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Default`

```

/* Default declaration of generated scanner - a define so the user can
 * easily add parameters.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Defined`

```

/* Defined in main.c */
#ifdef YY_STDINIT
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Destroy`

```

/** Destroy the buffer.
 * @param b a buffer created with yy_create_buffer()
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Discard`

```

/** Discard all buffered characters. On the next scan, YY_INPUT will be called.
 * @param b the buffer state to be flushed, usually @c YY_CURRENT_BUF...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Ditto`

```
 * Moreover, YY_BUF_SIZE is 2*YY_READ_BUF_SIZE in the general case.
 * Ditto for the __ia64__ case accordingly.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Don`

```

/* Done after the current pattern has been matched and before the
 * corresponding action - sets up yytext.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Done`

```

/* Done after the current pattern has been matched and before the
 * corresponding action - sets up yytext.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `data`

```
	yyg->yy_c_buf_p = yy_cp;
/* %% [4.0] data tables for the DFA and the user's section 1 definitions go here */
#define YY_NUM_RULES 29
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `deal`

```

/* First, we deal with  platform-specific or compiler-specific issues. */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `debug`

```

#ifdef yyget_debug
#define expressionget_debug_ALREADY_DEFINED
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `debug_flag`

```

void yyset_debug ( int debug_flag , yyscan_t yyscanner );

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `declaration`

```

/* Default declaration of generated scanner - a define so the user can
 * easily add parameters.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `declarations`

```
	{
/* %% [7.0] user's declarations go here */
#line 27 "expression_lexer.l"
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `declared`

```

    /* The rest are the same as the globals declared in the non-reentrant scanner. */
    FILE *yyin_r, *yyout_r;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `def`

```

#define  YY_INT_ALIGNED short int

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `default`

```

/* Size of default input buffer. */
#ifndef YY_BUF_SIZE
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `define`

```

#define  YY_INT_ALIGNED short int

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `defined`

```

#if defined (__STDC_VERSION__) && __STDC_VERSION__ >= 199901L

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `definition`

```
/* %if-c-or-c++ */
/* flex integer type definitions */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `definitions`

```
/* %if-c-or-c++ */
/* flex integer type definitions */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `delete`

```

#ifdef yy_delete_buffer
#define expression_delete_buffer_ALREADY_DEFINED
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `deletes`

```
/* %if-c-or-c++ */
/** Removes and deletes the top of the stack, if present.
 *  The next element becomes the new top.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `depending`

```
	int yy_is_jam;
    struct yyguts_t * yyg = (struct yyguts_t*)yyscanner; /* This var may be unused depending upon options. */
/* %% [17.0] code to fin...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `dest`

```

#ifdef yylex_destroy
#define expressionlex_destroy_ALREADY_DEFINED
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `destroying`

```

    /* Pop the buffer stack, destroying each element. */
	while(YY_CURRENT_BUFFER){
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `did`

```
    int yy_start;
    int yy_did_buffer_switch_on_eof;
    int yy_start_stack_ptr;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `different`

```

/** Immediately switch to a different input stream.
 * @param input_file A readable stream.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `directly`

```
/* %if-c-only */
/** Setup the input buffer state to scan directly from a user-specified character buffer.
 * @param base the character buffer
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `discard`

```

/** Set the input stream. This does not discard the current
 * input buffer.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `disgusting`

```
/* Enter a start condition.  This macro really ought to take a parameter,
 * but we do it the disgusting crufty way forced on us by the ()-less
 * def...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `do_action`

```

do_action:	/* This label is used only to access EOF actions. */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `does`

```
/* %not-for-header */
/** The main scanner function which does all the work.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `doesn`

```
			 * yy_get_previous_state() go ahead and do it
			 * for us because it doesn't know how to deal
			 * with the possibility of jamming (and we don't
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `doing`

```
#define YY_INPUT(buf,result,max_size) \
/* %% [5.0] fread()/read() definition of YY_INPUT goes here unless we're doing C++ \ */\
	if ( YY_CURRENT_BUFF...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `don`

```
/* No semi-colon after return; correct usage is to write "yyterminate();" -
 * we don't want an extra ';' after the "return" because that will cause
 ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `done`

```
	/* It's okay to grow etc. this buffer, and we should throw it
	 * away when we're done.
	 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `double_value`

```
{
    yylval->double_value = atof(yytext);
    return DOUBLE_VALUE;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `doubt`

```
 * @param file A readable stream.
 * @param size The character buffer size in bytes. When in doubt, use @c YY_BUF_SIZE.
 * @param yyscanner The scanne...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `down`

```
/* Special case for "unistd.h", since it is non-ANSI. We include it way
 * down here because we want the user's section 1 to have been scanned first.
...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `dummy_yyguts`

```
{
    struct yyguts_t dummy_yyguts;

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `during`

```

	/* We don't actually know whether we did this switch during
	 * EOF (yywrap()) processing, but the only time this flag
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `dynamic`

```
		if ( ! YY_CURRENT_BUFFER_LVALUE->yy_ch_buf )
			YY_FATAL_ERROR( "out of dynamic memory in yy_get_next_buffer()" );
		/* "- 2" to take care of EOB's ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## E

### `ECHO`

```
/* Copy whatever the last rule matched to the standard output. */
#ifndef ECHO
/* %if-c-only Standard (non-C++) definition */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `EINTR`

```
			{ \
			if( errno != EINTR) \
				{ \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `EINVAL`

```
    if (ptr_yy_globals == NULL){
        errno = EINVAL;
        return 1;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `ENOMEM`

```
    if (*ptr_yy_globals == NULL){
        errno = ENOMEM;
        return 1;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `EOB`

```

#define EOB_ACT_CONTINUE_SCAN 0
#define EOB_ACT_END_OF_FILE 1
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `EOB_ACT_CONTINUE_SCAN`

```

#define EOB_ACT_CONTINUE_SCAN 0
#define EOB_ACT_END_OF_FILE 1
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `EOB_ACT_END_OF_FILE`

```
#define EOB_ACT_CONTINUE_SCAN 0
#define EOB_ACT_END_OF_FILE 1
#define EOB_ACT_LAST_MATCH 2
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `EOB_ACT_LAST_MATCH`

```
#define EOB_ACT_END_OF_FILE 1
#define EOB_ACT_LAST_MATCH 2
    
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `EOF`

```
#define YYSTATE YY_START
/* Action number for EOF rule of a given start state. */
#define YY_STATE_EOF(state) (YY_END_OF_BUFFER + state + 1)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `EQUAL`

```
#line 43 "expression_lexer.l"
{ return EQUAL; }
	YY_BREAK
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `EXPRESSION`

```
    if (errno) {
        return fprintf(stderr, "[EXPRESSION-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `End`

```

/* %endif End reentrant structures and macros. */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Enter`

```

/* Enter a start condition.  This macro really ought to take a parameter,
 * but we do it the disgusting crufty way forced on us by the ()-less
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Error`

```
    if (errno) {
        return fprintf(stderr, "[EXPRESSION-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Extend`

```
	if ((yyg->yy_n_chars + number_to_move) > YY_CURRENT_BUFFER_LVALUE->yy_buf_size) {
		/* Extend the array by 50%, plus the number we really need. */
		...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `each`

```
	 * instead of fread(), to make sure we stop fetching input after
	 * each newline.
	 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `easily`

```
/* Default declaration of generated scanner - a define so the user can
 * easily add parameters.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `effects`

```
		{ \
		/* Undo effects of setting up yytext. */ \
        int yyless_macro_arg = (n); \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `element`

```
/* %not-for-header */
/* %tables-yydmap generated elements */
/* %endif */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `elements`

```
/* %not-for-header */
/* %tables-yydmap generated elements */
/* %endif */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `else`

```
#define expression_create_buffer_ALREADY_DEFINED
#else
#define yy_create_buffer expression_create_buffer
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `end`

```
/* %if-not-reentrant */
/* %endif */
/* %endif */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `endif`

```
/* %if-not-reentrant */
/* %endif */
/* %endif */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `enough`

```

/* The state buf must be large enough to hold one state per character in the main buffer.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `entire`

```

/* Holds the entire state of the reentrant scanner. */
struct yyguts_t
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `entries`

```

/* Number of entries by which start-condition stack grows. */
#ifndef YY_START_STACK_INCR
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `eol`

```
case 1:
/* rule 1 can match eol */
YY_RULE_SETUP
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `errno`

```
#include <string.h>
#include <errno.h>
#include <stdlib.h>
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `error`

```
static int yy_get_next_buffer ( yyscan_t yyscanner );
static void yynoreturn yy_fatal_error ( const char* msg , yyscan_t yyscanner );

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `etc`

```
	/* Whether this is an "interactive" input source; if so, and
	 * if we're using stdio for input, then we want to use getc()
	 * instead of fread(), t...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `even`

```
		/* First allocation is just for 2 elements, since we don't know if this
		 * scanner will even need a stack. We use 2 instead of 1 to avoid an
		 * ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `executed`

```

/* Code executed at the beginning of each rule, after yytext and yyleng
 * have been set up.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `exist`

```

	/* Only push if top exists. Otherwise, replace top. */
	if (YY_CURRENT_BUFFER)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `exists`

```

	/* Only push if top exists. Otherwise, replace top. */
	if (YY_CURRENT_BUFFER)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `exit`

```
	fprintf( stderr, "%s\n", msg );
	exit( YY_EXIT_FAILURE );
}
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `explicitly`

```
 * the ONLY reentrant function that doesn't take the scanner as the last argument.
 * That's why we explicitly handle the declaration, instead of usin...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expose`

```

    /* By setting to 0xAA, we expose bugs in yy_init_globals. Leave at 0x00 for releases. */
    memset(*ptr_yy_globals,0x00,sizeof(struct yyguts_t))...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expression_create_buffer`

```
#ifdef yy_create_buffer
#define expression_create_buffer_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expression_delete_buffer`

```
#ifdef yy_delete_buffer
#define expression_delete_buffer_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expression_flush_buffer`

```
#ifdef yy_flush_buffer
#define expression_flush_buffer_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expression_init_buffer`

```
#ifdef yy_init_buffer
#define expression_init_buffer_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expression_lexer`

```
#line 2 "expression_lexer.cpp"

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expression_load_buffer_state`

```
#ifdef yy_load_buffer_state
#define expression_load_buffer_state_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expression_parser`

```

#include "expression_parser.h"
#include "expression_parser_result.h"
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expression_parser_result`

```
#include "expression_parser.h"
#include "expression_parser_result.h"
import std;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expression_scan_buffer`

```
#ifdef yy_scan_buffer
#define expression_scan_buffer_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expression_scan_bytes`

```
#ifdef yy_scan_bytes
#define expression_scan_bytes_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expression_scan_string`

```
#ifdef yy_scan_string
#define expression_scan_string_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expression_switch_to_buffer`

```
#ifdef yy_switch_to_buffer
#define expression_switch_to_buffer_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionalloc`

```
#ifdef yyalloc
#define expressionalloc_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionensure_buffer_stack`

```
#ifdef yyensure_buffer_stack
#define expressionensure_buffer_stack_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionerror`

```

int expressionerror(const char *msg) {
    fprintf(stderr, "[Why here?] %s\n",msg); return 0;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionfree`

```
#ifdef yyfree
#define expressionfree_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionget_column`

```
#ifdef yyget_column
#define expressionget_column_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionget_debug`

```
#ifdef yyget_debug
#define expressionget_debug_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionget_extra`

```
#ifdef yyget_extra
#define expressionget_extra_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionget_in`

```
#ifdef yyget_in
#define expressionget_in_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionget_leng`

```
#ifdef yyget_leng
#define expressionget_leng_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionget_lineno`

```
#ifdef yyget_lineno
#define expressionget_lineno_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionget_lloc`

```
#ifdef yyget_lloc
#define expressionget_lloc_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionget_lval`

```
#ifdef yyget_lval
#define expressionget_lval_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionget_out`

```
#ifdef yyget_out
#define expressionget_out_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionget_text`

```
#ifdef yyget_text
#define expressionget_text_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionlex`

```
#ifdef yylex
#define expressionlex_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionlex_destroy`

```
#ifdef yylex_destroy
#define expressionlex_destroy_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionlex_init`

```
#ifdef yylex_init
#define expressionlex_init_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionlex_init_extra`

```
#ifdef yylex_init_extra
#define expressionlex_init_extra_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionpop_buffer_state`

```
#ifdef yypop_buffer_state
#define expressionpop_buffer_state_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionpush_buffer_state`

```
#ifdef yypush_buffer_state
#define expressionpush_buffer_state_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionrealloc`

```
#ifdef yyrealloc
#define expressionrealloc_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionrestart`

```
#ifdef yyrestart
#define expressionrestart_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionset_column`

```
#ifdef yyset_column
#define expressionset_column_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionset_debug`

```
#ifdef yyset_debug
#define expressionset_debug_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionset_extra`

```
#ifdef yyset_extra
#define expressionset_extra_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionset_in`

```
#ifdef yyset_in
#define expressionset_in_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionset_lineno`

```
#ifdef yyset_lineno
#define expressionset_lineno_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionset_lloc`

```
#ifdef yyset_lloc
#define expressionset_lloc_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionset_lval`

```
#ifdef yyset_lval
#define expressionset_lval_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionset_out`

```
#ifdef yyset_out
#define expressionset_out_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `expressionwrap`

```
#ifdef yywrap
#define expressionwrap_ALREADY_DEFINED
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `extern`

```
#ifdef __cplusplus
extern "C" int yywrap ( yyscan_t yyscanner );
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `extra`

```

#ifdef yylex_init_extra
#define expressionlex_init_extra_ALREADY_DEFINED
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## F

### `FALLTHROUGH`

```

					/*FALLTHROUGH*/

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `FALSE`

```
#line 34 "expression_lexer.l"
{ return FALSE; }
	YY_BREAK
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `FILE`

```
/* Special action meaning "start processing a new file". */
#define YY_NEW_FILE yyrestart( yyin , yyscanner )
#define YY_END_OF_BUFFER_CHAR 0
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `FLEXINT_H`

```

#ifndef FLEXINT_H
#define FLEXINT_H
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `FLEX_BETA`

```
#if YY_FLEX_SUBMINOR_VERSION > 0
#define FLEX_BETA
#endif
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `FLEX_DEBUG`

```

#define FLEX_DEBUG
typedef flex_uint8_t YY_CHAR;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `FLEX_SCANNER`

```

#define FLEX_SCANNER
#define YY_FLEX_MAJOR_VERSION 2
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `First`

```

/* First, we deal with  platform-specific or compiler-specific issues. */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Flush`

```
		{
		/* Flush out information for old buffer. */
		*yyg->yy_c_buf_p = yyg->yy_hold_char;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `For`

```

/* For convenience, these vars (plus the bison vars far below)
   are macros in the reentrant scanner. */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `failed`

```
		if ( c == EOF && ferror( yyin ) ) \
			YY_FATAL_ERROR( "input in flex scanner failed" ); \
		result = n; \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `far`

```

/* For convenience, these vars (plus the bison vars far below)
   are macros in the reentrant scanner. */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `fatal`

```
static int yy_get_next_buffer ( yyscan_t yyscanner );
static void yynoreturn yy_fatal_error ( const char* msg , yyscan_t yyscanner );

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `ferror`

```
			buf[n++] = (char) c; \
		if ( c == EOF && ferror( yyin ) ) \
			YY_FATAL_ERROR( "input in flex scanner failed" ); \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `fetching`

```
	 * if we're using stdio for input, then we want to use getc()
	 * instead of fread(), to make sure we stop fetching input after
	 * each newline.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `fiddle`

```
	yyg->yytext_ptr = yy_bp; \
/* %% [2.0] code to fiddle yytext and yyleng for yymore() goes here \ */\
	yyleng = (int) (yy_cp - yy_bp); \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `field`

```
 * The user defined value in the first argument will be available to yyalloc in
 * the yyextra field.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `file`

```
/* %not-for-header */
/* Returned upon end-of-file. */
#define YY_NULL 0
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `fill`

```

	/* Whether to try to fill the input buffer when we reach the
	 * end of it.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `final`

```
			/* We matched a single character, the EOB, so
			 * treat this as a final EOF.
			 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `find`

```

/* %% [9.0] code to set up and find next match goes here */
		yy_current_state = yyg->yy_start;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `first`

```
    
/* Return all but the first "n" matched characters back to the input stream. */
#define yyless(n) \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `flag`

```
    char *yytext_r;
    int yy_more_flag;
    int yy_more_len;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `flags`

```
					 * sees that we've accumulated a
					 * token and flags that we need to
					 * try matching the token before
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `flex`

```

/* A lexical scanner generated by flex */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `flex_int16_t`

```
typedef uint8_t flex_uint8_t;
typedef int16_t flex_int16_t;
typedef uint16_t flex_uint16_t;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `flex_int32_t`

```
typedef uint16_t flex_uint16_t;
typedef int32_t flex_int32_t;
typedef uint32_t flex_uint32_t;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `flex_int8_t`

```
#include <inttypes.h>
typedef int8_t flex_int8_t;
typedef uint8_t flex_uint8_t;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `flex_uint16_t`

```
typedef int16_t flex_int16_t;
typedef uint16_t flex_uint16_t;
typedef int32_t flex_int32_t;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `flex_uint32_t`

```
typedef int32_t flex_int32_t;
typedef uint32_t flex_uint32_t;
#else
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `flex_uint8_t`

```
typedef int8_t flex_int8_t;
typedef uint8_t flex_uint8_t;
typedef int16_t flex_int16_t;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `flushed`

```
/** Discard all buffered characters. On the next scan, YY_INPUT will be called.
 * @param b the buffer state to be flushed, usually @c YY_CURRENT_BUFF...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `following`

```

	/* The cast to (char *) in the following accommodates both
	 * implementations that use char* generic pointers, and those
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `follows`

```

/* yylex_init_extra has the same functionality as yylex_init, but follows the
 * convention of taking the scanner as the last argument. Note however,...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `for`

```

/* %not-for-header */
/* %if-c-only */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `force`

```
/* Enter a start condition.  This macro really ought to take a parameter,
 * but we do it the disgusting crufty way forced on us by the ()-less
 * def...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `forced`

```
/* Enter a start condition.  This macro really ought to take a parameter,
 * but we do it the disgusting crufty way forced on us by the ()-less
 * def...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `forgot`

```
	     base[size-1] != YY_END_OF_BUFFER_CHAR )
		/* They forgot to leave room for the EOB's. */
		return NULL;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `found`

```
		YY_FATAL_ERROR(
			"fatal flex scanner internal error--no action found" );
	} /* end of action switch */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `fprintf`

```
			if ( yy_act == 0 )
				fprintf( stderr, "--scanner backing up\n" );
			else if ( yy_act < 29 )
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `fputs`

```
/* %if-c-only Standard (non-C++) definition */
/* This used to be an fputs(), but since the string might contain NUL's,
 * we now use fwrite().
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `fread`

```
	 * if we're using stdio for input, then we want to use getc()
	 * instead of fread(), to make sure we stop fetching input after
	 * each newline.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `free`

```

#ifdef yyfree
#define expressionfree_ALREADY_DEFINED
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `from`

```
	 * then we mark the buffer as YY_EOF_PENDING, to indicate that we
	 * shouldn't try reading from the input source any more.  We might
	 * still have ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `full`

```
    
	/* Get memory for full buffer, including space for trailing EOB's. */
	n = (yy_size_t) (_yybytes_len + 2);
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `function`

```
/* %not-for-header */
/** The main scanner function which does all the work.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `functionality`

```

/* yylex_init_extra has the same functionality as yylex_init, but follows the
 * convention of taking the scanner as the last argument. Note however,...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `functions`

```

/* Accessor  methods (get/set functions) to struct members. */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `future`

```
/* We provide macros for accessing buffer states in case in the
 * future we want to put the buffer states in a more general
 * "scanner state".
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `fwrite`

```
/* This used to be an fputs(), but since the string might contain NUL's,
 * we now use fwrite().
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## G

### `GREATER_EQ`

```
#line 47 "expression_lexer.l"
{ return GREATER_EQ; }
	YY_BREAK
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Get`

```

/* Gets input and stuffs it into "buf".  number of characters read, or YY_NULL,
 * is returned in "result".
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Gets`

```

/* Gets input and stuffs it into "buf".  number of characters read, or YY_NULL,
 * is returned in "result".
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Guarantees`

```
/* Allocates the stack if it does not exist.
 *  Guarantees space for at least one push.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `general`

```
/* On IA-64, the buffer size is 16k, not 8k.
 * Moreover, YY_BUF_SIZE is 2*YY_READ_BUF_SIZE in the general case.
 * Ditto for the __ia64__ case accord...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `generated`

```

/* A lexical scanner generated by flex */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `generic`

```
	/* The cast to (char *) in the following accommodates both
	 * implementations that use char* generic pointers, and those
	 * that use void* generic ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `get`

```

#ifdef yyget_debug
#define expressionget_debug_ALREADY_DEFINED
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `getc`

```
	/* Whether this is an "interactive" input source; if so, and
	 * if we're using stdio for input, then we want to use getc()
	 * instead of fread(), t...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `given`

```
#define YYSTATE YY_START
/* Action number for EOF rule of a given start state. */
#define YY_STATE_EOF(state) (YY_END_OF_BUFFER + state + 1)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `globals`

```

    /* The rest are the same as the globals declared in the non-reentrant scanner. */
    FILE *yyin_r, *yyout_r;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `goes`

```
	yyg->yytext_ptr = yy_bp; \
/* %% [2.0] code to fiddle yytext and yyleng for yymore() goes here \ */\
	yyleng = (int) (yy_cp - yy_bp); \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `goto`

```
			yy_current_state = yyg->yy_last_accepting_state;
			goto yy_find_action;

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `grow`

```
	/* Whether we "own" the buffer - i.e., we know we created it,
	 * and can realloc() it to grow it, and should free() it to
	 * delete it.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `grow_size`

```
		/* Increase the buffer to prepare for a possible push. */
		yy_size_t grow_size = 8 /* arbitrary grow size */;

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `grows`

```

/* Number of entries by which start-condition stack grows. */
#ifndef YY_START_STACK_INCR
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `guaranteed`

```
	if ( YY_CURRENT_BUFFER_LVALUE->yy_buffer_status == YY_BUFFER_EOF_PENDING )
		/* don't do the read, it's not guaranteed to return an EOF,
		 * just fo...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## H

### `Here`

```
			 * consistency between YY_CURRENT_BUFFER and our
			 * globals.  Here is the right place to do so, because
			 * this is the first action (other th...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Holds`

```

/* Holds the entire state of the reentrant scanner. */
struct yyguts_t
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `handed`

```
#define BEGIN yyg->yy_start = 1 + 2 *
/* Translate the current start state into a value that can be later handed
 * to BEGIN to return to the state.  ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `handle`

```
 * the ONLY reentrant function that doesn't take the scanner as the last argument.
 * That's why we explicitly handle the declaration, instead of usin...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `happened`

```
			/* We're scanning a new file or input source.  It's
			 * possible that this happened because the user
			 * just pointed yyin at a new source and ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `happens`

```
				case EOB_ACT_LAST_MATCH:
					/* This happens because yy_g_n_b()
					 * sees that we've accumulated a
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `has`

```

/* Done after the current pattern has been matched and before the
 * corresponding action - sets up yytext.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `have`

```

/* C99 systems have <inttypes.h>. Non-C99 systems may or may not. */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `header`

```

/* %not-for-header */
/* %if-c-only */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `headers`

```

/* begin standard C headers. */
/* %if-c-only */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `here`

```
#define YY_BUFFER_NORMAL 1
	/* When an EOF's been seen but there's still some text to process
	 * then we mark the buffer as YY_EOF_PENDING, to indica...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `hit`

```
		 * If this occurs *before* the EOB characters, then it's a
		 * valid NUL; if not, then we've hit the end of the buffer.
		 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `hold`

```

/* The state buf must be large enough to hold one state per character in the main buffer.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `hoser`

```
					 * yy_c_buf_p so that if some total
					 * hoser (like flex itself) wants to
					 * call the scanner after we return the
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `how`

```
			 * yy_get_previous_state() go ahead and do it
			 * for us because it doesn't know how to deal
			 * with the possibility of jamming (and we don't
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `however`

```
/* yylex_init_extra has the same functionality as yylex_init, but follows the
 * convention of taking the scanner as the last argument. Note however, ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## I

### `IDENTIFIER`

```
    memcpy(yylval->str_value, (char*)(yytext + 1), str_len - 1);
    return IDENTIFIER;
}
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `INITIAL`

```

#define INITIAL 0
#define SINGLE_QUOTED_STRING 1
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `INT16_MAX`

```
#endif
#ifndef INT16_MAX
#define INT16_MAX              (32767)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `INT16_MIN`

```
#endif
#ifndef INT16_MIN
#define INT16_MIN              (-32767-1)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `INT32_MAX`

```
#endif
#ifndef INT32_MAX
#define INT32_MAX              (2147483647)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `INT32_MIN`

```
#endif
#ifndef INT32_MIN
#define INT32_MIN              (-2147483647-1)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `INT8_MAX`

```
#endif
#ifndef INT8_MAX
#define INT8_MAX               (127)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `INT8_MIN`

```
/* Limits of integral types. */
#ifndef INT8_MIN
#define INT8_MIN               (-128)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Immediately`

```

/** Immediately switch to a different input stream.
 * @param input_file A readable stream.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Include`

```
				b->yy_ch_buf = (char *)
					/* Include room in for 2 EOB chars. */
					yyrealloc( (void *) b->yy_ch_buf,
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Increase`

```

		/* Increase the buffer to prepare for a possible push. */
		yy_size_t grow_size = 8 /* arbitrary grow size */;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Initialization`

```
    struct yyguts_t * yyg = (struct yyguts_t*)yyscanner;
    /* Initialization is the same as for the non-reentrant scanner.
     * This function is c...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Initializes`

```

/* Initializes or reinitializes a buffer.
 * This function is sometimes called more than once on the same buffer,
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Integer`

```
    if (errno) {
        return fprintf(stderr, "[EXPRESSION-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Internal`

```
/*
 * Internal utility routines.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## L

### `LESS_EQ`

```
#line 46 "expression_lexer.l"
{ return LESS_EQ; }
	YY_BREAK
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `LIKE`

```
#line 37 "expression_lexer.l"
{ return LIKE; }
	YY_BREAK
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `LINTED`

```
#ifndef YY_BREAK
#define YY_BREAK /*LINTED*/break;
#endif
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `LONG_VALUE`

```
    }
    return LONG_VALUE;
}
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Leave`

```

    /* By setting to 0xAA, we expose bugs in yy_init_globals. Leave at 0x00 for releases. */
    memset(*ptr_yy_globals,0x00,sizeof(struct yyguts_t))...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Lexer`

```
    if (errno) {
        return fprintf(stderr, "[EXPRESSION-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Limits`

```

/* Limits of integral types. */
#ifndef INT8_MIN
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## M

### `Macros`

```

/* Macros after this point can all be overridden by user definitions in
 * section 1.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Moreover`

```
/* On IA-64, the buffer size is 16k, not 8k.
 * Moreover, YY_BUF_SIZE is 2*YY_READ_BUF_SIZE in the general case.
 * Ditto for the __ia64__ case accord...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## N

### `NOT`

```
#line 38 "expression_lexer.l"
{ return NOT; }
	YY_BREAK
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `NOT_EQ`

```
#line 44 "expression_lexer.l"
{ return NOT_EQ; }
	YY_BREAK
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `NUL`

```
/* Returned upon end-of-file. */
#define YY_NULL 0
/* %ok-for-header */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `NULL`

```
/* Returned upon end-of-file. */
#define YY_NULL 0
/* %ok-for-header */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `NULLABLE`

```
#line 39 "expression_lexer.l"
{ return NULLABLE; }
	YY_BREAK
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Non`

```

/* C99 systems have <inttypes.h>. Non-C99 systems may or may not. */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Not`

```

    /* User-defined. Not touched by flex. */
    YY_EXTRA_TYPE yyextra_r;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Note`

```

		/* Note that here we test for yy_c_buf_p "<=" to the position
		 * of the first EOB in the buffer, since yy_c_buf_p will
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Number`

```

	/* Number of characters read into yy_ch_buf, not including EOB
	 * characters.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## O

### `ONLY`

```
/* yylex_init is special because it creates the scanner itself, so it is
 * the ONLY reentrant function that doesn't take the scanner as the last argu...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Okay`

```

			/* Okay, we're now positioned to make the NUL
			 * transition.  We couldn't have
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Only`

```

	/* Only push if top exists. Otherwise, replace top. */
	if (YY_CURRENT_BUFFER)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Otherwise`

```

	/* Only push if top exists. Otherwise, replace top. */
	if (YY_CURRENT_BUFFER)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## P

### `Pop`

```

    /* Pop the buffer stack, destroying each element. */
	while(YY_CURRENT_BUFFER){
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Promotes`

```
/* %not-for-header */
/* Promotes a possibly negative, possibly signed char to an
 *   integer in range [0..255] for use as an array index.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Pushes`

```
/* %if-c-or-c++ */
/** Pushes the new state onto the stack. The new state becomes
 *  the current state. This function will allocate the stack
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## R

### `REJECT`

```
/* The intent behind this definition is that it'll catch
 * any uses of REJECT which flex missed.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Read`

```

		/* Read in more data. */
		YY_INPUT( (&YY_CURRENT_BUFFER_LVALUE->yy_ch_buf[number_to_move]),
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Redefine`

```

/* Redefine yyless() so it works in section 3 code. */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Reentrant`

```

/* %if-c-only Reentrant structure and macros (non-C++). */
/* %if-reentrant */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Removes`

```
/* %if-c-or-c++ */
/** Removes and deletes the top of the stack, if present.
 *  The next element becomes the new top.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Report`

```

/* Report a fatal error. */
#ifndef YY_FATAL_ERROR
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Reset`

```

					/* Reset buffer status. */
					yyrestart( yyin , yyscanner);
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Return`

```
/* %not-for-header */
/* Returned upon end-of-file. */
#define YY_NULL 0
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Returned`

```
/* %not-for-header */
/* Returned upon end-of-file. */
#define YY_NULL 0
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Returns`

```
 *
 * Returns the top of the stack, or NULL.
 */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## S

### `SINGLE_QUOTED_STRING`

```
#define INITIAL 0
#define SINGLE_QUOTED_STRING 1

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `SIZE_MAX`

```

#ifndef SIZE_MAX
#define SIZE_MAX               (~(size_t)0)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `SNIP`

```

/* %if-c-only SNIP! this currently causes conflicts with the c++ scanner */
/* yylex_destroy is for both reentrant and non-reentrant scanners. */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `STRING`

```
#define INITIAL 0
#define SINGLE_QUOTED_STRING 1

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Same`

```
                          : NULL)
/* Same as previous macro, but useful when we know that the buffer stack is not
 * NULL or when we need an lvalue. F...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Set`

```
/* %if-c-only */
/** Setup the input buffer state to scan directly from a user-specified character buffer.
 * @param base the character buffer
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Setup`

```
/* %if-c-only */
/** Setup the input buffer state to scan directly from a user-specified character buffer.
 * @param base the character buffer
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Size`

```

/* Size of default input buffer. */
#ifndef YY_BUF_SIZE
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Special`

```
#define YY_STATE_EOF(state) (YY_END_OF_BUFFER + state + 1)
/* Special action meaning "start processing a new file". */
#define YY_NEW_FILE yyrestart( ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Stack`

```
    size_t yy_buffer_stack_max; /**< capacity of stack. */
    YY_BUFFER_STATE * yy_buffer_stack; /**< Stack as an array. */
    char yy_hold_char;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Standard`

```

/* %if-c-only Standard (non-C++) definition */
/* %not-for-header */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Support`

```

		/* Support of yytext. */
		*yy_cp = yyg->yy_hold_char;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Switch`

```

/** Switch to a different input buffer.
 * @param new_buffer The new input buffer.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## T

### `TODO`

```

/* TODO: this is always defined, so inline it */
#define yyconst const
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `TRUE`

```
#line 41 "expression_lexer.l"
{ return TRUE; }
	YY_BREAK
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `That`

```
 * the ONLY reentrant function that doesn't take the scanner as the last argument.
 * That's why we explicitly handle the declaration, instead of usin...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `The`

```
/* Translate the current start state into a value that can be later handed
 * to BEGIN to return to the state.  The YYSTATE alias is for lex
 * compat...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `These`

```
/* Accessor methods to globals.
   These are made visible to non-reentrant scanners for convenience. */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `They`

```
	     base[size-1] != YY_END_OF_BUFFER_CHAR )
		/* They forgot to leave room for the EOB's. */
		return NULL;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `This`

```

/* Enter a start condition.  This macro really ought to take a parameter,
 * but we do it the disgusting crufty way forced on us by the ()-less
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Translate`

```
#define BEGIN yyg->yy_start = 1 + 2 *
/* Translate the current start state into a value that can be later handed
 * to BEGIN to return to the state.  ...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Try`

```

	/* Try to read more data. */

```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## U

### `UINT16_MAX`

```
#endif
#ifndef UINT16_MAX
#define UINT16_MAX             (65535U)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `UINT32_MAX`

```
#endif
#ifndef UINT32_MAX
#define UINT32_MAX             (4294967295U)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `UINT8_MAX`

```
#endif
#ifndef UINT8_MAX
#define UINT8_MAX              (255U)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Undo`

```
		{ \
		/* Undo effects of setting up yytext. */ \
        int yyless_macro_arg = (n); \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Unknown`

```
#line 87 "expression_lexer.l"
{ fprintf(stderr, "[EXPRESSION-Lexer-Error] Unknown Character: %c\n", yytext[0]); return 0; }
	YY_BREAK
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Unterminated`

```
#line 85 "expression_lexer.l"
{ fprintf(stderr, "[EXPRESSION-Lexer-Error] Unterminated string\n"); return 0; }
	YY_BREAK
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `User`

```

    /* User-defined. Not touched by flex. */
    YY_EXTRA_TYPE yyextra_r;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## W

### `When`

```
#define YY_BUFFER_NORMAL 1
	/* When an EOF's been seen but there's still some text to process
	 * then we mark the buffer as YY_EOF_PENDING, to indica...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Whether`

```

	/* Whether we "own" the buffer - i.e., we know we created it,
	 * and can realloc() it to grow it, and should free() it to
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `Why`

```
int expressionerror(const char *msg) {
    fprintf(stderr, "[Why here?] %s\n",msg); return 0;
}
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## Y

### `YYLTYPE`

```

    YYLTYPE * yylloc_r;

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YYSTATE`

```
/* Translate the current start state into a value that can be later handed
 * to BEGIN to return to the state.  The YYSTATE alias is for lex
 * compat...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YYSTYPE`

```

    YYSTYPE * yylval_r;

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YYTABLES_NAME`

```
/* %define-yytables   The name for this specific scanner's tables. */
#define YYTABLES_NAME "yytables"
/* %endif */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_AT_BOL`

```
	}
#define YY_AT_BOL() (YY_CURRENT_BUFFER_LVALUE->yy_at_bol)

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_BREAK`

```
/* Code executed at the end of each rule. */
#ifndef YY_BREAK
#define YY_BREAK /*LINTED*/break;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_BUFFER_EOF_PENDING`

```
	 */
#define YY_BUFFER_EOF_PENDING 2

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_BUFFER_NEW`

```

#define YY_BUFFER_NEW 0
#define YY_BUFFER_NORMAL 1
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_BUFFER_NORMAL`

```
#define YY_BUFFER_NEW 0
#define YY_BUFFER_NORMAL 1
	/* When an EOF's been seen but there's still some text to process
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_BUFFER_STATE`

```

#ifndef YY_TYPEDEF_YY_BUFFER_STATE
#define YY_TYPEDEF_YY_BUFFER_STATE
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_BUF_SIZE`

```
/* Size of default input buffer. */
#ifndef YY_BUF_SIZE
#ifdef __ia64__
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_CHAR`

```
 */
#define YY_SC_TO_UI(c) ((YY_CHAR) (c))
/* %ok-for-header */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_CURRENT_BUFFER`

```
#define yytext yyg->yytext_r
#define yylineno (YY_CURRENT_BUFFER_LVALUE->yy_bs_lineno)
#define yycolumn (YY_CURRENT_BUFFER_LVALUE->yy_bs_column)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_CURRENT_BUFFER_LVALUE`

```
#define yytext yyg->yytext_r
#define yylineno (YY_CURRENT_BUFFER_LVALUE->yy_bs_lineno)
#define yycolumn (YY_CURRENT_BUFFER_LVALUE->yy_bs_column)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_DECL`

```
 */
#ifndef YY_DECL
#define YY_DECL_IS_OURS 1
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_DECL_IS_OURS`

```
#ifndef YY_DECL
#define YY_DECL_IS_OURS 1
/* %if-c-only Standard (non-C++) definition */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_DO_BEFORE_ACTION`

```
		yyg->yy_c_buf_p = yy_cp = yy_bp + yyless_macro_arg - YY_MORE_ADJ; \
		YY_DO_BEFORE_ACTION; /* set up yytext again */ \
		} \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_END_OF_BUFFER`

```
/* Action number for EOF rule of a given start state. */
#define YY_STATE_EOF(state) (YY_END_OF_BUFFER + state + 1)
/* Special action meaning "start p...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_END_OF_BUFFER_CHAR`

```
#define YY_NEW_FILE yyrestart( yyin , yyscanner )
#define YY_END_OF_BUFFER_CHAR 0

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_EOF_PENDING`

```
	/* When an EOF's been seen but there's still some text to process
	 * then we mark the buffer as YY_EOF_PENDING, to indicate that we
	 * shouldn't tr...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_EXIT_FAILURE`

```

#ifndef YY_EXIT_FAILURE
#define YY_EXIT_FAILURE 2
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_EXTRA_TYPE`

```

#ifndef YY_EXTRA_TYPE
#define YY_EXTRA_TYPE void *
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_FATAL_ERROR`

```
		if ( c == EOF && ferror( yyin ) ) \
			YY_FATAL_ERROR( "input in flex scanner failed" ); \
		result = n; \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_FLEX_MAJOR_VERSION`

```
#define FLEX_SCANNER
#define YY_FLEX_MAJOR_VERSION 2
#define YY_FLEX_MINOR_VERSION 6
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_FLEX_MINOR_VERSION`

```
#define YY_FLEX_MAJOR_VERSION 2
#define YY_FLEX_MINOR_VERSION 6
#define YY_FLEX_SUBMINOR_VERSION 4
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_FLEX_SUBMINOR_VERSION`

```
#define YY_FLEX_MINOR_VERSION 6
#define YY_FLEX_SUBMINOR_VERSION 4
#if YY_FLEX_SUBMINOR_VERSION > 0
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_FLUSH_BUFFER`

```
static void yy_init_buffer ( YY_BUFFER_STATE b, FILE *file , yyscan_t yyscanner );
#define YY_FLUSH_BUFFER yy_flush_buffer( YY_CURRENT_BUFFER , yyscan...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_INPUT`

```
 */
#ifndef YY_INPUT
#define YY_INPUT(buf,result,max_size) \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_INT_ALIGNED`

```

#define  YY_INT_ALIGNED short int

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_LESS_LINENO`

```
    
    #define YY_LESS_LINENO(n)
    #define YY_LINENO_REWIND_TO(ptr)
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_LINENO_REWIND_TO`

```
    #define YY_LESS_LINENO(n)
    #define YY_LINENO_REWIND_TO(ptr)
    
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_MORE_ADJ`

```
		YY_RESTORE_YY_MORE_OFFSET \
		yyg->yy_c_buf_p = yy_cp = yy_bp + yyless_macro_arg - YY_MORE_ADJ; \
		YY_DO_BEFORE_ACTION; /* set up yytext again */ \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_NEED_STRLEN`

```

#ifdef YY_NEED_STRLEN
static int yy_flex_strlen ( const char * , yyscan_t yyscanner);
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_NEW_FILE`

```
/* Special action meaning "start processing a new file". */
#define YY_NEW_FILE yyrestart( yyin , yyscanner )
#define YY_END_OF_BUFFER_CHAR 0
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_NO_INPUT`

```
#line 814 "expression_lexer.cpp"
#define YY_NO_INPUT 1

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_NO_UNISTD_H`

```

#ifndef YY_NO_UNISTD_H
/* Special case for "unistd.h", since it is non-ANSI. We include it way
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_NO_UNPUT`

```
/* %not-for-header */
#ifndef YY_NO_UNPUT
    
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_NULL`

```
/* Returned upon end-of-file. */
#define YY_NULL 0
/* %ok-for-header */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_NUM_RULES`

```
/* %% [4.0] data tables for the DFA and the user's section 1 definitions go here */
#define YY_NUM_RULES 29
#define YY_END_OF_BUFFER 30
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_READ_BUF_SIZE`

```
/* On IA-64, the buffer size is 16k, not 8k.
 * Moreover, YY_BUF_SIZE is 2*YY_READ_BUF_SIZE in the general case.
 * Ditto for the __ia64__ case accord...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_RESTORE_YY_MORE_OFFSET`

```
		*yy_cp = yyg->yy_hold_char; \
		YY_RESTORE_YY_MORE_OFFSET \
		yyg->yy_c_buf_p = yy_cp = yy_bp + yyless_macro_arg - YY_MORE_ADJ; \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_RULE_SETUP`

```

/* %% [6.0] YY_RULE_SETUP definition goes here */
#define YY_RULE_SETUP \
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_SC_TO_UI`

```
 */
#define YY_SC_TO_UI(c) ((YY_CHAR) (c))
/* %ok-for-header */
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_SKIP_YYWRAP`

```
#define expressionwrap(yyscanner) (/*CONSTCOND*/1)
#define YY_SKIP_YYWRAP

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_START`

```
 */
#define YY_START ((yyg->yy_start - 1) / 2)
#define YYSTATE YY_START
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_START_STACK_INCR`

```
/* Number of entries by which start-condition stack grows. */
#ifndef YY_START_STACK_INCR
#define YY_START_STACK_INCR 25
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_STATE_BUF_SIZE`

```
 */
#define YY_STATE_BUF_SIZE   ((YY_BUF_SIZE + 2) * sizeof(yy_state_type))

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_STATE_EOF`

```
/* Action number for EOF rule of a given start state. */
#define YY_STATE_EOF(state) (YY_END_OF_BUFFER + state + 1)
/* Special action meaning "start p...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_STDINIT`

```
/* Defined in main.c */
#ifdef YY_STDINIT
    yyin = stdin;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_STRUCT_YY_BUFFER_STATE`

```

#ifndef YY_STRUCT_YY_BUFFER_STATE
#define YY_STRUCT_YY_BUFFER_STATE
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_TYPEDEF_YY_BUFFER_STATE`

```

#ifndef YY_TYPEDEF_YY_BUFFER_STATE
#define YY_TYPEDEF_YY_BUFFER_STATE
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_TYPEDEF_YY_SCANNER_T`

```
/* An opaque pointer. */
#ifndef YY_TYPEDEF_YY_SCANNER_T
#define YY_TYPEDEF_YY_SCANNER_T
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_TYPEDEF_YY_SIZE_T`

```

#ifndef YY_TYPEDEF_YY_SIZE_T
#define YY_TYPEDEF_YY_SIZE_T
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_USER_ACTION`

```
 */
#ifndef YY_USER_ACTION
#define YY_USER_ACTION
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `YY_USER_INIT`

```

#ifdef YY_USER_INIT
		YY_USER_INIT;
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


## _

### `_bdebug`

```

void yyset_debug (int  _bdebug , yyscan_t yyscanner)
{
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `_column_no`

```

void yyset_column ( int _column_no , yyscan_t yyscanner );

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `_in_str`

```

void yyset_in  ( FILE * _in_str , yyscan_t yyscanner );

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `_line_number`

```

void yyset_lineno ( int _line_number , yyscan_t yyscanner );

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `_out_str`

```

void yyset_out  ( FILE * _out_str , yyscan_t yyscanner );

```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `_probably_`

```

    /* If b is the current buffer, then yy_init_buffer was _probably_
     * called from yyrestart() or through yy_get_next_buffer.
```

[↑ Back to docs](expression_lexer_cpp_docs.md)

### `_yybytes_len`

```
 * @param yybytes the byte buffer to scan
 * @param _yybytes_len the number of bytes in the buffer pointed to by @a bytes.
 * @param yyscanner The sca...
```

[↑ Back to docs](expression_lexer_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
