# Keywords Index: prop.h

**Source:** `third_party/zsv/include/zsv/utils/prop.h`
**Total Keywords:** 169

---


## A

### `abort`

```
struct zsv_prop_handler {
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  in...
```

[↑ Back to docs](prop_h_docs.md)

### `actually`

```
 *                   param is used solely for loading properties and has no
 *                   impact on the data that is actually parsed, which is
...
```

[↑ Back to docs](prop_h_docs.md)

### `also`

```
/**
 * zsv_new_with_properties(): use in lieu of zsv_new() to also merge zsv options
 * with any saved properties (such as rows_to_ignore or header_sp...
```

[↑ Back to docs](prop_h_docs.md)

### `and`

```

struct zsv_prop_handler {
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
```

[↑ Back to docs](prop_h_docs.md)

### `any`

```
 * zsv_new_with_properties(): use in lieu of zsv_new() to also merge zsv options
 * with any saved properties (such as rows_to_ignore or header_span) ...
```

[↑ Back to docs](prop_h_docs.md)

### `are`

```
/**
 * If you are building your own CLI and incorporating zsv CLI commands into it,
 * the `prop` command can be customized by providing your own func...
```

[↑ Back to docs](prop_h_docs.md)


## B

### `building`

```
/**
 * If you are building your own CLI and incorporating zsv CLI commands into it,
 * the `prop` command can be customized by providing your own func...
```

[↑ Back to docs](prop_h_docs.md)

### `but`

```
 * command-line option, the command-line option "wins" (the property value is
 * ignored), but a warning is printed
 *
```

[↑ Back to docs](prop_h_docs.md)


## C

### `CLI`

```
/**
 * If you are building your own CLI and incorporating zsv CLI commands into it,
 * the `prop` command can be customized by providing your own func...
```

[↑ Back to docs](prop_h_docs.md)

### `Clean`

```
/**
 * Clean up
 */
```

[↑ Back to docs](prop_h_docs.md)

### `Create`

```
/**
 * Create a new properties parser
 */
```

[↑ Back to docs](prop_h_docs.md)

### `cache`

```
/**
 * Load cached file properties into a zsp_opts and/or zsv_file_properties struct
 *
```

[↑ Back to docs](prop_h_docs.md)

### `cached`

```
/**
 * Load cached file properties into a zsp_opts and/or zsv_file_properties struct
 *
```

[↑ Back to docs](prop_h_docs.md)

### `call`

```
 * If you provide your own is_prop_file() function and you also want to include any
 * zsv property file, your is_prop_file() can call zsv_is_prop_fil...
```

[↑ Back to docs](prop_h_docs.md)

### `can`

```
 * If you are building your own CLI and incorporating zsv CLI commands into it,
 * the `prop` command can be customized by providing your own function...
```

[↑ Back to docs](prop_h_docs.md)

### `char`

```
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  int (*handler)(void *propert...
```

[↑ Back to docs](prop_h_docs.md)

### `code`

```
struct zsv_prop_handler {
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  in...
```

[↑ Back to docs](prop_h_docs.md)

### `command`

```
 * specified input file. In the event that saved properties conflict with a
 * command-line option, the command-line option "wins" (the property value...
```

[↑ Back to docs](prop_h_docs.md)

### `commands`

```
/**
 * If you are building your own CLI and incorporating zsv CLI commands into it,
 * the `prop` command can be customized by providing your own func...
```

[↑ Back to docs](prop_h_docs.md)

### `common`

```

#include <zsv/common.h>
#include <yajl_helper/yajl_helper.h>
```

[↑ Back to docs](prop_h_docs.md)

### `conflict`

```
 * with any saved properties (such as rows_to_ignore or header_span) for the
 * specified input file. In the event that saved properties conflict with...
```

[↑ Back to docs](prop_h_docs.md)

### `const`

```
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  int (*handler)(void *propert...
```

[↑ Back to docs](prop_h_docs.md)

### `ctx`

```
  int (*handler)(void *property_parser, const char *property_name, struct json_value *value);
  void *ctx;
};
```

[↑ Back to docs](prop_h_docs.md)

### `cust_prop`

```
 * @param opts       parser options. see `zsv_new()`
 * @param cust_prop  optional custom file property handler
 * @param input_path path of file whos...
```

[↑ Back to docs](prop_h_docs.md)

### `custom`

```

void *zsv_properties_parser_get_custom_ctx(void *property_parser);
const unsigned char *zsv_properties_parser_get_filepath(void *property_parser);
```

[↑ Back to docs](prop_h_docs.md)

### `custom_prop`

```
 */
void zsv_set_default_custom_prop_handler(struct zsv_prop_handler custom_prop_handler);

```

[↑ Back to docs](prop_h_docs.md)

### `custom_prop_handler`

```
 */
void zsv_set_default_custom_prop_handler(struct zsv_prop_handler custom_prop_handler);

```

[↑ Back to docs](prop_h_docs.md)

### `customized`

```
 * If you are building your own CLI and incorporating zsv CLI commands into it,
 * the `prop` command can be customized by providing your own function...
```

[↑ Back to docs](prop_h_docs.md)


## D

### `data`

```
 *
 * @param data_filepath            required file path
 * @param opts (optional)          parser options to load
```

[↑ Back to docs](prop_h_docs.md)

### `data_filepath`

```
 *
 * @param data_filepath            required file path
 * @param opts (optional)          parser options to load
```

[↑ Back to docs](prop_h_docs.md)

### `default`

```
/**
 * set or get default custom property handler
 */
```

[↑ Back to docs](prop_h_docs.md)

### `define`

```
#ifndef ZSV_PROP_H
#define ZSV_PROP_H

```

[↑ Back to docs](prop_h_docs.md)

### `depth`

```
 *                             is a property file. If NULL, is set to zsv_is_prop_file
 * @param max_depth   : maximum depth of any property file. if ...
```

[↑ Back to docs](prop_h_docs.md)

### `determined`

```
 *                   impact on the data that is actually parsed, which is
 *                   determined by opts->stream
 * @param handle_out returns...
```

[↑ Back to docs](prop_h_docs.md)

### `determining`

```
 * the `prop` command can be customized by providing your own function
 * for determining whether a file in the property cache is a property file,
 * ...
```

[↑ Back to docs](prop_h_docs.md)

### `dirs`

```

#include "dirs.h"

```

[↑ Back to docs](prop_h_docs.md)


## E

### `endif`

```
int zsv_is_prop_file(struct zsv_foreach_dirent_handle *h, size_t depth);
#endif

```

[↑ Back to docs](prop_h_docs.md)

### `entry`

```
 *
 * @param is_prop_file: your function, that returns non-zero if the given file entry
 *                             is a property file. If NULL, is...
```

[↑ Back to docs](prop_h_docs.md)

### `enum`

```
struct zsv_file_properties {
  enum zsv_status stat;
  unsigned int skip;
```

[↑ Back to docs](prop_h_docs.md)

### `error`

```
struct zsv_prop_handler {
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  in...
```

[↑ Back to docs](prop_h_docs.md)

### `event`

```
 * with any saved properties (such as rows_to_ignore or header_span) for the
 * specified input file. In the event that saved properties conflict with...
```

[↑ Back to docs](prop_h_docs.md)


## F

### `Finished`

```
/**
 * Finished parsing
 */
```

[↑ Back to docs](prop_h_docs.md)

### `fail`

```
 *                   determined by opts->stream
 * @param handle_out returns zsv parser handle, or NULL on fail
 */
```

[↑ Back to docs](prop_h_docs.md)

### `file`

```

struct zsv_file_properties {
  enum zsv_status stat;
```

[↑ Back to docs](prop_h_docs.md)

### `flags`

```

  // flags used by parser only to indicate whether property was specified
  unsigned int skip_specified : 1;
```

[↑ Back to docs](prop_h_docs.md)

### `for`

```
 * zsv_new_with_properties(): use in lieu of zsv_new() to also merge zsv options
 * with any saved properties (such as rows_to_ignore or header_span) ...
```

[↑ Back to docs](prop_h_docs.md)

### `function`

```
 * If you are building your own CLI and incorporating zsv CLI commands into it,
 * the `prop` command can be customized by providing your own function...
```

[↑ Back to docs](prop_h_docs.md)


## G

### `get`

```

void *zsv_properties_parser_get_custom_ctx(void *property_parser);
const unsigned char *zsv_properties_parser_get_filepath(void *property_parser);
```

[↑ Back to docs](prop_h_docs.md)

### `given`

```
 *
 * @param is_prop_file: your function, that returns non-zero if the given file entry
 *                             is a property file. If NULL, is...
```

[↑ Back to docs](prop_h_docs.md)


## H

### `handle`

```

struct zsv_prop_handler {
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
```

[↑ Back to docs](prop_h_docs.md)

### `handle_out`

```
 *                   determined by opts->stream
 * @param handle_out returns zsv parser handle, or NULL on fail
 */
```

[↑ Back to docs](prop_h_docs.md)

### `handler`

```

struct zsv_prop_handler {
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
```

[↑ Back to docs](prop_h_docs.md)

### `has`

```
 * @param input_path path of file whose zsv properties should be loaded. this
 *                   param is used solely for loading properties and has...
```

[↑ Back to docs](prop_h_docs.md)

### `header_span`

```
  unsigned int skip;
  unsigned int header_span;

```

[↑ Back to docs](prop_h_docs.md)

### `header_span_specified`

```
  unsigned int skip_specified : 1;
  unsigned int header_span_specified : 1;
  unsigned int _ : 6;
```

[↑ Back to docs](prop_h_docs.md)


## I

### `ifndef`

```
#ifndef ZSV_PROP_H
#define ZSV_PROP_H
```

[↑ Back to docs](prop_h_docs.md)

### `ignored`

```
 * command-line option, the command-line option "wins" (the property value is
 * ignored), but a warning is printed
 *
```

[↑ Back to docs](prop_h_docs.md)

### `impact`

```
 *                   param is used solely for loading properties and has no
 *                   impact on the data that is actually parsed, which is
...
```

[↑ Back to docs](prop_h_docs.md)

### `include`

```

#include <zsv/common.h>
#include <yajl_helper/yajl_helper.h>
```

[↑ Back to docs](prop_h_docs.md)

### `incorporating`

```
/**
 * If you are building your own CLI and incorporating zsv CLI commands into it,
 * the `prop` command can be customized by providing your own func...
```

[↑ Back to docs](prop_h_docs.md)

### `indicate`

```

  // flags used by parser only to indicate whether property was specified
  unsigned int skip_specified : 1;
```

[↑ Back to docs](prop_h_docs.md)

### `input`

```
 * with any saved properties (such as rows_to_ignore or header_span) for the
 * specified input file. In the event that saved properties conflict with...
```

[↑ Back to docs](prop_h_docs.md)

### `input_path`

```
 * @param cust_prop  optional custom file property handler
 * @param input_path path of file whose zsv properties should be loaded. this
 *           ...
```

[↑ Back to docs](prop_h_docs.md)

### `int`

```
  enum zsv_status stat;
  unsigned int skip;
  unsigned int header_span;
```

[↑ Back to docs](prop_h_docs.md)

### `internal`

```

struct zsv_dir_filter; /* opaque structure for internal use */
struct zsv_dir_filter *zsv_prop_get_or_set_is_prop_file(int (*is_prop_file)(struct zsv...
```

[↑ Back to docs](prop_h_docs.md)

### `into`

```
/**
 * Load cached file properties into a zsp_opts and/or zsv_file_properties struct
 *
```

[↑ Back to docs](prop_h_docs.md)

### `is_prop_file`

```
 * for determining whether a file in the property cache is a property file,
 * which can be set using zsv_prop_get_or_set_is_prop_file()
 *
```

[↑ Back to docs](prop_h_docs.md)


## J

### `json_value`

```
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  int (*handler)(void *propert...
```

[↑ Back to docs](prop_h_docs.md)


## L

### `Load`

```
/**
 * Load cached file properties into a zsp_opts and/or zsv_file_properties struct
 *
```

[↑ Back to docs](prop_h_docs.md)

### `lieu`

```
/**
 * zsv_new_with_properties(): use in lieu of zsv_new() to also merge zsv options
 * with any saved properties (such as rows_to_ignore or header_sp...
```

[↑ Back to docs](prop_h_docs.md)

### `line`

```
 * specified input file. In the event that saved properties conflict with a
 * command-line option, the command-line option "wins" (the property value...
```

[↑ Back to docs](prop_h_docs.md)

### `load`

```
 * @param data_filepath            required file path
 * @param opts (optional)          parser options to load
 * @param custom_prop              cus...
```

[↑ Back to docs](prop_h_docs.md)

### `loaded`

```
 * @param cust_prop  optional custom file property handler
 * @param input_path path of file whose zsv properties should be loaded. this
 *           ...
```

[↑ Back to docs](prop_h_docs.md)

### `loading`

```
 * @param input_path path of file whose zsv properties should be loaded. this
 *                   param is used solely for loading properties and has...
```

[↑ Back to docs](prop_h_docs.md)


## M

### `max_depth`

```
 *                             is a property file. If NULL, is set to zsv_is_prop_file
 * @param max_depth   : maximum depth of any property file. if ...
```

[↑ Back to docs](prop_h_docs.md)

### `maximum`

```
 *                             is a property file. If NULL, is set to zsv_is_prop_file
 * @param max_depth   : maximum depth of any property file. if ...
```

[↑ Back to docs](prop_h_docs.md)

### `merge`

```
/**
 * zsv_new_with_properties(): use in lieu of zsv_new() to also merge zsv options
 * with any saved properties (such as rows_to_ignore or header_sp...
```

[↑ Back to docs](prop_h_docs.md)


## N

### `NULL`

```
 *                   determined by opts->stream
 * @param handle_out returns zsv parser handle, or NULL on fail
 */
```

[↑ Back to docs](prop_h_docs.md)

### `new`

```
/**
 * Create a new properties parser
 */
```

[↑ Back to docs](prop_h_docs.md)

### `non`

```
struct zsv_prop_handler {
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  in...
```

[↑ Back to docs](prop_h_docs.md)


## O

### `only`

```

  // flags used by parser only to indicate whether property was specified
  unsigned int skip_specified : 1;
```

[↑ Back to docs](prop_h_docs.md)

### `opaque`

```

struct zsv_dir_filter; /* opaque structure for internal use */
struct zsv_dir_filter *zsv_prop_get_or_set_is_prop_file(int (*is_prop_file)(struct zsv...
```

[↑ Back to docs](prop_h_docs.md)

### `option`

```
 * @param data_filepath            required file path
 * @param opts (optional)          parser options to load
 * @param custom_prop              cus...
```

[↑ Back to docs](prop_h_docs.md)

### `optional`

```
 * @param data_filepath            required file path
 * @param opts (optional)          parser options to load
 * @param custom_prop              cus...
```

[↑ Back to docs](prop_h_docs.md)

### `options`

```
 * @param data_filepath            required file path
 * @param opts (optional)          parser options to load
 * @param custom_prop              cus...
```

[↑ Back to docs](prop_h_docs.md)

### `opts`

```
const unsigned char *zsv_properties_parser_get_filepath(void *property_parser);
struct zsv_opts *zsv_properties_parser_get_opts(void *property_parser_...
```

[↑ Back to docs](prop_h_docs.md)

### `own`

```
/**
 * If you are building your own CLI and incorporating zsv CLI commands into it,
 * the `prop` command can be customized by providing your own func...
```

[↑ Back to docs](prop_h_docs.md)


## P

### `param`

```
 *
 * @param data_filepath            required file path
 * @param opts (optional)          parser options to load
```

[↑ Back to docs](prop_h_docs.md)

### `parsed`

```
 *                   param is used solely for loading properties and has no
 *                   impact on the data that is actually parsed, which is
...
```

[↑ Back to docs](prop_h_docs.md)

### `parser`

```

  // flags used by parser only to indicate whether property was specified
  unsigned int skip_specified : 1;
```

[↑ Back to docs](prop_h_docs.md)

### `parsing`

```
/**
 * Finished parsing
 */
```

[↑ Back to docs](prop_h_docs.md)

### `path`

```
void *zsv_properties_parser_get_custom_ctx(void *property_parser);
const unsigned char *zsv_properties_parser_get_filepath(void *property_parser);
str...
```

[↑ Back to docs](prop_h_docs.md)

### `printed`

```
 * command-line option, the command-line option "wins" (the property value is
 * ignored), but a warning is printed
 *
```

[↑ Back to docs](prop_h_docs.md)

### `processing`

```
struct zsv_prop_handler {
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  in...
```

[↑ Back to docs](prop_h_docs.md)

### `prop`

```

struct zsv_file_properties {
  enum zsv_status stat;
```

[↑ Back to docs](prop_h_docs.md)

### `properties`

```

struct zsv_file_properties {
  enum zsv_status stat;
```

[↑ Back to docs](prop_h_docs.md)

### `property`

```

  // flags used by parser only to indicate whether property was specified
  unsigned int skip_specified : 1;
```

[↑ Back to docs](prop_h_docs.md)

### `property_name`

```
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  int (*handler)(void *propert...
```

[↑ Back to docs](prop_h_docs.md)

### `property_parser`

```
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  int (*handler)(void *propert...
```

[↑ Back to docs](prop_h_docs.md)

### `property_parser_`

```
const unsigned char *zsv_properties_parser_get_filepath(void *property_parser);
struct zsv_opts *zsv_properties_parser_get_opts(void *property_parser_...
```

[↑ Back to docs](prop_h_docs.md)

### `provide`

```
/**
 * If you provide your own is_prop_file() function and you also want to include any
 * zsv property file, your is_prop_file() can call zsv_is_prop...
```

[↑ Back to docs](prop_h_docs.md)

### `providing`

```
 * If you are building your own CLI and incorporating zsv CLI commands into it,
 * the `prop` command can be customized by providing your own function...
```

[↑ Back to docs](prop_h_docs.md)


## R

### `required`

```
 *
 * @param data_filepath            required file path
 * @param opts (optional)          parser options to load
```

[↑ Back to docs](prop_h_docs.md)

### `return`

```
struct zsv_prop_handler {
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  in...
```

[↑ Back to docs](prop_h_docs.md)

### `returns`

```
 *                   determined by opts->stream
 * @param handle_out returns zsv parser handle, or NULL on fail
 */
```

[↑ Back to docs](prop_h_docs.md)

### `rows_to_ignore`

```
 * zsv_new_with_properties(): use in lieu of zsv_new() to also merge zsv options
 * with any saved properties (such as rows_to_ignore or header_span) ...
```

[↑ Back to docs](prop_h_docs.md)


## S

### `saved`

```
 * zsv_new_with_properties(): use in lieu of zsv_new() to also merge zsv options
 * with any saved properties (such as rows_to_ignore or header_span) ...
```

[↑ Back to docs](prop_h_docs.md)

### `see`

```
 *
 * @param opts       parser options. see `zsv_new()`
 * @param cust_prop  optional custom file property handler
```

[↑ Back to docs](prop_h_docs.md)

### `set`

```
/**
 * set or get default custom property handler
 */
```

[↑ Back to docs](prop_h_docs.md)

### `should`

```
struct zsv_prop_handler {
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  in...
```

[↑ Back to docs](prop_h_docs.md)

### `size_t`

```
struct zsv_dir_filter; /* opaque structure for internal use */
struct zsv_dir_filter *zsv_prop_get_or_set_is_prop_file(int (*is_prop_file)(struct zsv_...
```

[↑ Back to docs](prop_h_docs.md)

### `skip`

```
  enum zsv_status stat;
  unsigned int skip;
  unsigned int header_span;
```

[↑ Back to docs](prop_h_docs.md)

### `skip_specified`

```
  // flags used by parser only to indicate whether property was specified
  unsigned int skip_specified : 1;
  unsigned int header_span_specified : 1;
```

[↑ Back to docs](prop_h_docs.md)

### `solely`

```
 * @param input_path path of file whose zsv properties should be loaded. this
 *                   param is used solely for loading properties and has...
```

[↑ Back to docs](prop_h_docs.md)

### `specified`

```

  // flags used by parser only to indicate whether property was specified
  unsigned int skip_specified : 1;
```

[↑ Back to docs](prop_h_docs.md)

### `stat`

```
struct zsv_file_properties {
  enum zsv_status stat;
  unsigned int skip;
```

[↑ Back to docs](prop_h_docs.md)

### `stream`

```
 *                   impact on the data that is actually parsed, which is
 *                   determined by opts->stream
 * @param handle_out returns...
```

[↑ Back to docs](prop_h_docs.md)

### `struct`

```

struct zsv_file_properties {
  enum zsv_status stat;
```

[↑ Back to docs](prop_h_docs.md)

### `structure`

```

struct zsv_dir_filter; /* opaque structure for internal use */
struct zsv_dir_filter *zsv_prop_get_or_set_is_prop_file(int (*is_prop_file)(struct zsv...
```

[↑ Back to docs](prop_h_docs.md)

### `success`

```
struct zsv_prop_handler {
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  in...
```

[↑ Back to docs](prop_h_docs.md)

### `such`

```
 * zsv_new_with_properties(): use in lieu of zsv_new() to also merge zsv options
 * with any saved properties (such as rows_to_ignore or header_span) ...
```

[↑ Back to docs](prop_h_docs.md)


## T

### `that`

```
 * with any saved properties (such as rows_to_ignore or header_span) for the
 * specified input file. In the event that saved properties conflict with...
```

[↑ Back to docs](prop_h_docs.md)

### `the`

```

  // flags used by parser only to indicate whether property was specified
  unsigned int skip_specified : 1;
```

[↑ Back to docs](prop_h_docs.md)

### `this`

```
 * @param cust_prop  optional custom file property handler
 * @param input_path path of file whose zsv properties should be loaded. this
 *           ...
```

[↑ Back to docs](prop_h_docs.md)


## U

### `unsigned`

```
  enum zsv_status stat;
  unsigned int skip;
  unsigned int header_span;
```

[↑ Back to docs](prop_h_docs.md)

### `use`

```

  // flags used by parser only to indicate whether property was specified
  unsigned int skip_specified : 1;
```

[↑ Back to docs](prop_h_docs.md)

### `used`

```

  // flags used by parser only to indicate whether property was specified
  unsigned int skip_specified : 1;
```

[↑ Back to docs](prop_h_docs.md)

### `using`

```
 * for determining whether a file in the property cache is a property file,
 * which can be set using zsv_prop_get_or_set_is_prop_file()
 *
```

[↑ Back to docs](prop_h_docs.md)


## V

### `value`

```
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  int (*handler)(void *propert...
```

[↑ Back to docs](prop_h_docs.md)

### `void`

```
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  int (*handler)(void *propert...
```

[↑ Back to docs](prop_h_docs.md)


## W

### `want`

```
/**
 * If you provide your own is_prop_file() function and you also want to include any
 * zsv property file, your is_prop_file() can call zsv_is_prop...
```

[↑ Back to docs](prop_h_docs.md)

### `warning`

```
 * command-line option, the command-line option "wins" (the property value is
 * ignored), but a warning is printed
 *
```

[↑ Back to docs](prop_h_docs.md)

### `was`

```

  // flags used by parser only to indicate whether property was specified
  unsigned int skip_specified : 1;
```

[↑ Back to docs](prop_h_docs.md)

### `whether`

```

  // flags used by parser only to indicate whether property was specified
  unsigned int skip_specified : 1;
```

[↑ Back to docs](prop_h_docs.md)

### `which`

```
 *                   param is used solely for loading properties and has no
 *                   impact on the data that is actually parsed, which is
...
```

[↑ Back to docs](prop_h_docs.md)

### `whose`

```
 * @param cust_prop  optional custom file property handler
 * @param input_path path of file whose zsv properties should be loaded. this
 *           ...
```

[↑ Back to docs](prop_h_docs.md)

### `will`

```
struct zsv_prop_handler {
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  in...
```

[↑ Back to docs](prop_h_docs.md)

### `wins`

```
 * specified input file. In the event that saved properties conflict with a
 * command-line option, the command-line option "wins" (the property value...
```

[↑ Back to docs](prop_h_docs.md)

### `with`

```
 * @param custom_prop              custom property handler
 * @return struct zsv_file_properties, with .stat set to zsv_status_ok on success
 */
```

[↑ Back to docs](prop_h_docs.md)


## Y

### `yajl_helper`

```
#include <zsv/common.h>
#include <yajl_helper/yajl_helper.h>

```

[↑ Back to docs](prop_h_docs.md)

### `you`

```
/**
 * If you are building your own CLI and incorporating zsv CLI commands into it,
 * the `prop` command can be customized by providing your own func...
```

[↑ Back to docs](prop_h_docs.md)

### `your`

```
/**
 * If you are building your own CLI and incorporating zsv CLI commands into it,
 * the `prop` command can be customized by providing your own func...
```

[↑ Back to docs](prop_h_docs.md)


## Z

### `ZSV_PROP_H`

```
#ifndef ZSV_PROP_H
#define ZSV_PROP_H
```

[↑ Back to docs](prop_h_docs.md)

### `zero`

```
struct zsv_prop_handler {
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
  in...
```

[↑ Back to docs](prop_h_docs.md)

### `zsp_opts`

```
/**
 * Load cached file properties into a zsp_opts and/or zsv_file_properties struct
 *
```

[↑ Back to docs](prop_h_docs.md)

### `zsv`

```

#include <zsv/common.h>
#include <yajl_helper/yajl_helper.h>
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_cache_load_props`

```
 */
struct zsv_file_properties zsv_cache_load_props(const char *data_filepath, struct zsv_opts *opts,
                                                ...
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_clear_default_custom_prop_handler`

```

void zsv_clear_default_custom_prop_handler(void);

```

[↑ Back to docs](prop_h_docs.md)

### `zsv_dir_filter`

```

struct zsv_dir_filter; /* opaque structure for internal use */
struct zsv_dir_filter *zsv_prop_get_or_set_is_prop_file(int (*is_prop_file)(struct zsv...
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_file_properties`

```

struct zsv_file_properties {
  enum zsv_status stat;
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_foreach_dirent_handle`

```
struct zsv_dir_filter; /* opaque structure for internal use */
struct zsv_dir_filter *zsv_prop_get_or_set_is_prop_file(int (*is_prop_file)(struct zsv_...
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_get_default_custom_prop_handler`

```

struct zsv_prop_handler zsv_get_default_custom_prop_handler(void);

```

[↑ Back to docs](prop_h_docs.md)

### `zsv_is_prop_file`

```
 * @param is_prop_file: your function, that returns non-zero if the given file entry
 *                             is a property file. If NULL, is se...
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_new`

```
/**
 * zsv_new_with_properties(): use in lieu of zsv_new() to also merge zsv options
 * with any saved properties (such as rows_to_ignore or header_sp...
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_new_with_properties`

```
/**
 * zsv_new_with_properties(): use in lieu of zsv_new() to also merge zsv options
 * with any saved properties (such as rows_to_ignore or header_sp...
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_opts`

```
const unsigned char *zsv_properties_parser_get_filepath(void *property_parser);
struct zsv_opts *zsv_properties_parser_get_opts(void *property_parser_...
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_parser`

```
enum zsv_status zsv_new_with_properties(struct zsv_opts *opts, struct zsv_prop_handler *custom_prop,
                                        const cha...
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_prop_get_or_set_is_prop_file`

```
 * for determining whether a file in the property cache is a property file,
 * which can be set using zsv_prop_get_or_set_is_prop_file()
 *
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_prop_handler`

```

struct zsv_prop_handler {
  // handler should return 0 on success or non-zero on error. a non-zero return code will abort the property processing
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_properties_parse_complete`

```
 */
enum zsv_status zsv_properties_parse_complete(struct zsv_properties_parser *parser);

```

[↑ Back to docs](prop_h_docs.md)

### `zsv_properties_parser`

```

void *zsv_properties_parser_get_custom_ctx(void *property_parser);
const unsigned char *zsv_properties_parser_get_filepath(void *property_parser);
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_properties_parser_destroy`

```
 */
enum zsv_status zsv_properties_parser_destroy(struct zsv_properties_parser *parser);

```

[↑ Back to docs](prop_h_docs.md)

### `zsv_properties_parser_get_custom_ctx`

```

void *zsv_properties_parser_get_custom_ctx(void *property_parser);
const unsigned char *zsv_properties_parser_get_filepath(void *property_parser);
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_properties_parser_get_filepath`

```
void *zsv_properties_parser_get_custom_ctx(void *property_parser);
const unsigned char *zsv_properties_parser_get_filepath(void *property_parser);
str...
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_properties_parser_get_opts`

```
const unsigned char *zsv_properties_parser_get_filepath(void *property_parser);
struct zsv_opts *zsv_properties_parser_get_opts(void *property_parser_...
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_properties_parser_new`

```
struct zsv_properties_parser;
struct zsv_properties_parser *zsv_properties_parser_new(const unsigned char *path,
                                     ...
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_set_default_custom_prop_handler`

```
 */
void zsv_set_default_custom_prop_handler(struct zsv_prop_handler custom_prop_handler);

```

[↑ Back to docs](prop_h_docs.md)

### `zsv_status`

```
struct zsv_file_properties {
  enum zsv_status stat;
  unsigned int skip;
```

[↑ Back to docs](prop_h_docs.md)

### `zsv_status_ok`

```
 * @param custom_prop              custom property handler
 * @return struct zsv_file_properties, with .stat set to zsv_status_ok on success
 */
```

[↑ Back to docs](prop_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
