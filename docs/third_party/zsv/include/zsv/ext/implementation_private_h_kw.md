# Keywords Index: implementation_private.h

**Source:** `third_party/zsv/include/zsv/ext/implementation_private.h`
**Total Keywords:** 148

---


## A

### `All`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `Any`

```
 *
 * Required. Any sub-command that starts with this id followed by a dash
 * will be passed on to this module
```

[↑ Back to docs](implementation_private_h_docs.md)

### `Arguments`

```
 * @param argc Number of arguments
 * @param argv Arguments
 */
```

[↑ Back to docs](implementation_private_h_docs.md)

### `after`

```
 *
 * Called after obtaining any non-NULL result from `zsv_ext_errstr()`
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `and`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](implementation_private_h_docs.md)

### `any`

```
 *
 * In the case that any of your module functions return zsv_ext_status_error
 * this function is called to obtain your extension's internal error c...
```

[↑ Back to docs](implementation_private_h_docs.md)

### `argc`

```
 *
 * @param argc Number of arguments
 * @param argv Arguments
```

[↑ Back to docs](implementation_private_h_docs.md)

### `arguments`

```
 *
 * @param argc Number of arguments
 * @param argv Arguments
```

[↑ Back to docs](implementation_private_h_docs.md)

### `argv`

```
 * @param argc Number of arguments
 * @param argv Arguments
 */
```

[↑ Back to docs](implementation_private_h_docs.md)


## B

### `begin`

```
 *
 * For example, to implement sub-commands that begin with "my-":
 *   - your function zsv_ext_id() would return "my"
```

[↑ Back to docs](implementation_private_h_docs.md)

### `beginning`

```
/**
 * Help message. Displayed when user enters any command beginning with
 *   `zsv help <module-id>`
```

[↑ Back to docs](implementation_private_h_docs.md)

### `brief`

```
 * @file zsv_ext_private.h
 * @brief ZSV extension implementation specification
 * @defgroup zsv_extension implementation specification
```

[↑ Back to docs](implementation_private_h_docs.md)


## C

### `Called`

```
 *
 * Called once, when your library is loaded
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `Copyright`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](implementation_private_h_docs.md)

### `callbacks`

```
 *
 * @param callbacks Pointer to struct holding zsvlib function pointers
 * @return Zero on success, non-zero on fail
```

[↑ Back to docs](implementation_private_h_docs.md)

### `called`

```
 * In the case that any of your module functions return zsv_ext_status_error
 * this function is called to obtain your extension's internal error code...
```

[↑ Back to docs](implementation_private_h_docs.md)

### `case`

```
 *
 * In the case that any of your module functions return zsv_ext_status_error
 * this function is called to obtain your extension's internal error c...
```

[↑ Back to docs](implementation_private_h_docs.md)

### `char`

```
/**
 * Return a module identifier, which must be a 2-char string
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `code`

```
/**
 * Get your extension's internal error code
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `command`

```
 *
 * Required. Any sub-command that starts with this id followed by a dash
 * will be passed on to this module
```

[↑ Back to docs](implementation_private_h_docs.md)

### `commands`

```
 *
 * For example, to implement sub-commands that begin with "my-":
 *   - your function zsv_ext_id() would return "my"
```

[↑ Back to docs](implementation_private_h_docs.md)

### `const`

```
ZSV_EXT_EXPORT
const char *zsv_ext_id(void);

```

[↑ Back to docs](implementation_private_h_docs.md)

### `context`

```
ZSV_EXT_EXPORT
enum zsv_ext_status zsv_ext_init(struct zsv_ext_callbacks *callbacks, zsv_execution_context ctx);

```

[↑ Back to docs](implementation_private_h_docs.md)

### `contributors`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](implementation_private_h_docs.md)

### `corresponding`

```
 *
 * Your DLL or shared lib filename must correspondingly be "zsvext<id>"
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `correspondingly`

```
 *
 * Your DLL or shared lib filename must correspondingly be "zsvext<id>"
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `ctx`

```
ZSV_EXT_EXPORT
enum zsv_ext_status zsv_ext_init(struct zsv_ext_callbacks *callbacks, zsv_execution_context ctx);

```

[↑ Back to docs](implementation_private_h_docs.md)


## D

### `DLL`

```
 *
 * Your DLL or shared lib filename must correspondingly be "zsvext<id>"
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `Displayed`

```
/**
 * Help message. Displayed when user enters any command beginning with
 *   `zsv help <module-id>`
```

[↑ Back to docs](implementation_private_h_docs.md)

### `dash`

```
 *
 * Required. Any sub-command that starts with this id followed by a dash
 * will be passed on to this module
```

[↑ Back to docs](implementation_private_h_docs.md)

### `defgroup`

```
 * @brief ZSV extension implementation specification
 * @defgroup zsv_extension implementation specification
 * @ingroup ZSV
```

[↑ Back to docs](implementation_private_h_docs.md)

### `defined`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_private_h_docs.md)

### `display`

```
 * @param int Return code from zsv_ext_errcode()
 * @return Error message to display
 */
```

[↑ Back to docs](implementation_private_h_docs.md)

### `distributed`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_private_h_docs.md)

### `dll`

```
 *   - your function zsv_ext_id() would return "my"
 *   - your library would be named zsvextmy.dll (or .so or .dylib)
 */
```

[↑ Back to docs](implementation_private_h_docs.md)

### `dylib`

```
 *   - your function zsv_ext_id() would return "my"
 *   - your library would be named zsvextmy.dll (or .so or .dylib)
 */
```

[↑ Back to docs](implementation_private_h_docs.md)


## E

### `Error`

```
 * @param context Execution context
 * @return Error code
 */
```

[↑ Back to docs](implementation_private_h_docs.md)

### `Execution`

```
 *
 * @param context Execution context
 * @return Error code
```

[↑ Back to docs](implementation_private_h_docs.md)

### `Exit`

```
/**
 * Exit your module
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `enters`

```
/**
 * Help message. Displayed when user enters any command beginning with
 *   `zsv help <module-id>`
```

[↑ Back to docs](implementation_private_h_docs.md)

### `enum`

```
ZSV_EXT_EXPORT
enum zsv_ext_status zsv_ext_init(struct zsv_ext_callbacks *callbacks, zsv_execution_context ctx);

```

[↑ Back to docs](implementation_private_h_docs.md)

### `err`

```
/**
 * Get your extension's internal error code
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `error`

```
/**
 * Get your extension's internal error code
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `errstr`

```
ZSV_EXT_EXPORT
char *zsv_ext_errstr(zsv_execution_context context, int err);

```

[↑ Back to docs](implementation_private_h_docs.md)

### `example`

```
 *
 * For example, to implement sub-commands that begin with "my-":
 *   - your function zsv_ext_id() would return "my"
```

[↑ Back to docs](implementation_private_h_docs.md)

### `extension`

```
 * @file zsv_ext_private.h
 * @brief ZSV extension implementation specification
 * @defgroup zsv_extension implementation specification
```

[↑ Back to docs](implementation_private_h_docs.md)


## F

### `For`

```
 *
 * For example, to implement sub-commands that begin with "my-":
 *   - your function zsv_ext_id() would return "my"
```

[↑ Back to docs](implementation_private_h_docs.md)

### `Free`

```
/**
 * Free an error message
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `fail`

```
 * @param callbacks Pointer to struct holding zsvlib function pointers
 * @return Zero on success, non-zero on fail
 */
```

[↑ Back to docs](implementation_private_h_docs.md)

### `file`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_private_h_docs.md)

### `filename`

```
 *
 * Your DLL or shared lib filename must correspondingly be "zsvext<id>"
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `followed`

```
 *
 * Required. Any sub-command that starts with this id followed by a dash
 * will be passed on to this module
```

[↑ Back to docs](implementation_private_h_docs.md)

### `from`

```
 * @param context Execution context
 * @param int Return code from zsv_ext_errcode()
 * @return Error message to display
```

[↑ Back to docs](implementation_private_h_docs.md)

### `function`

```
 * For example, to implement sub-commands that begin with "my-":
 *   - your function zsv_ext_id() would return "my"
 *   - your library would be name...
```

[↑ Back to docs](implementation_private_h_docs.md)

### `functions`

```
 *
 * In the case that any of your module functions return zsv_ext_status_error
 * this function is called to obtain your extension's internal error c...
```

[↑ Back to docs](implementation_private_h_docs.md)


## G

### `Get`

```
/**
 * Get your extension's internal error code
 *
```

[↑ Back to docs](implementation_private_h_docs.md)


## H

### `Help`

```
/**
 * Help message. Displayed when user enters any command beginning with
 *   `zsv help <module-id>`
```

[↑ Back to docs](implementation_private_h_docs.md)

### `help`

```
 * Help message. Displayed when user enters any command beginning with
 *   `zsv help <module-id>`
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `holding`

```
 *
 * @param callbacks Pointer to struct holding zsvlib function pointers
 * @return Zero on success, non-zero on fail
```

[↑ Back to docs](implementation_private_h_docs.md)

### `https`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](implementation_private_h_docs.md)


## I

### `Initialize`

```
/**
 * Initialize your module
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `identifier`

```
/**
 * Return a module identifier, which must be a 2-char string
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `implement`

```
 * @file zsv_ext_private.h
 * @brief ZSV extension implementation specification
 * @defgroup zsv_extension implementation specification
```

[↑ Back to docs](implementation_private_h_docs.md)

### `implementation`

```
 * @file zsv_ext_private.h
 * @brief ZSV extension implementation specification
 * @defgroup zsv_extension implementation specification
```

[↑ Back to docs](implementation_private_h_docs.md)

### `ingroup`

```
 * @defgroup zsv_extension implementation specification
 * @ingroup ZSV
 * @{
```

[↑ Back to docs](implementation_private_h_docs.md)

### `int`

```
 *
 * @param callbacks Pointer to struct holding zsvlib function pointers
 * @return Zero on success, non-zero on fail
```

[↑ Back to docs](implementation_private_h_docs.md)

### `internal`

```
/**
 * Get your extension's internal error code
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `is`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_private_h_docs.md)


## L

### `License`

```
/**
 * License message. Displayed when user enters any command beginning with
 *   `zsv license <module-id>`
```

[↑ Back to docs](implementation_private_h_docs.md)

### `Liquidaty`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](implementation_private_h_docs.md)

### `lib`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](implementation_private_h_docs.md)

### `library`

```
 *   - your function zsv_ext_id() would return "my"
 *   - your library would be named zsvextmy.dll (or .so or .dylib)
 */
```

[↑ Back to docs](implementation_private_h_docs.md)

### `license`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_private_h_docs.md)

### `licenses`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](implementation_private_h_docs.md)

### `loaded`

```
 *
 * Called once, when your library is loaded
 *
```

[↑ Back to docs](implementation_private_h_docs.md)


## M

### `MIT`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](implementation_private_h_docs.md)

### `message`

```
/**
 * Get an error message
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `module`

```
/**
 * Return a module identifier, which must be a 2-char string
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `must`

```
/**
 * Return a module identifier, which must be a 2-char string
 *
```

[↑ Back to docs](implementation_private_h_docs.md)


## N

### `NULL`

```
 *
 * Called after obtaining any non-NULL result from `zsv_ext_errstr()`
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `Number`

```
 *
 * @param argc Number of arguments
 * @param argv Arguments
```

[↑ Back to docs](implementation_private_h_docs.md)

### `named`

```
 *   - your function zsv_ext_id() would return "my"
 *   - your library would be named zsvextmy.dll (or .so or .dylib)
 */
```

[↑ Back to docs](implementation_private_h_docs.md)

### `non`

```
 * @param callbacks Pointer to struct holding zsvlib function pointers
 * @return Zero on success, non-zero on fail
 */
```

[↑ Back to docs](implementation_private_h_docs.md)


## O

### `obtain`

```
 * In the case that any of your module functions return zsv_ext_status_error
 * this function is called to obtain your extension's internal error code...
```

[↑ Back to docs](implementation_private_h_docs.md)

### `obtaining`

```
 *
 * Called after obtaining any non-NULL result from `zsv_ext_errstr()`
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `once`

```
 *
 * Called once, when your library is loaded
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `opensource`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](implementation_private_h_docs.md)

### `org`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](implementation_private_h_docs.md)


## P

### `Pointer`

```
 *
 * @param callbacks Pointer to struct holding zsvlib function pointers
 * @return Zero on success, non-zero on fail
```

[↑ Back to docs](implementation_private_h_docs.md)

### `param`

```
 *
 * @param callbacks Pointer to struct holding zsvlib function pointers
 * @return Zero on success, non-zero on fail
```

[↑ Back to docs](implementation_private_h_docs.md)

### `part`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_private_h_docs.md)

### `passed`

```
 * Required. Any sub-command that starts with this id followed by a dash
 * will be passed on to this module
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `pointers`

```
 *
 * @param callbacks Pointer to struct holding zsvlib function pointers
 * @return Zero on success, non-zero on fail
```

[↑ Back to docs](implementation_private_h_docs.md)


## R

### `Required`

```
 *
 * Required. Any sub-command that starts with this id followed by a dash
 * will be passed on to this module
```

[↑ Back to docs](implementation_private_h_docs.md)

### `Return`

```
/**
 * Return a module identifier, which must be a 2-char string
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `reserved`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `result`

```
 *
 * Called after obtaining any non-NULL result from `zsv_ext_errstr()`
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `return`

```
 * For example, to implement sub-commands that begin with "my-":
 *   - your function zsv_ext_id() would return "my"
 *   - your library would be name...
```

[↑ Back to docs](implementation_private_h_docs.md)

### `returned`

```
 * this function is called to obtain the message corresponding to the internal
 * error code returned by zsv_ext_errcode()
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `rights`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](implementation_private_h_docs.md)


## S

### `shared`

```
 *
 * Your DLL or shared lib filename must correspondingly be "zsvext<id>"
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `specification`

```
 * @file zsv_ext_private.h
 * @brief ZSV extension implementation specification
 * @defgroup zsv_extension implementation specification
```

[↑ Back to docs](implementation_private_h_docs.md)

### `starts`

```
 *
 * Required. Any sub-command that starts with this id followed by a dash
 * will be passed on to this module
```

[↑ Back to docs](implementation_private_h_docs.md)

### `string`

```
/**
 * Return a module identifier, which must be a 2-char string
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `struct`

```
 *
 * @param callbacks Pointer to struct holding zsvlib function pointers
 * @return Zero on success, non-zero on fail
```

[↑ Back to docs](implementation_private_h_docs.md)

### `sub`

```
 *
 * Required. Any sub-command that starts with this id followed by a dash
 * will be passed on to this module
```

[↑ Back to docs](implementation_private_h_docs.md)

### `success`

```
 * @param callbacks Pointer to struct holding zsvlib function pointers
 * @return Zero on success, non-zero on fail
 */
```

[↑ Back to docs](implementation_private_h_docs.md)


## T

### `The`

```
 *
 * @param errstr The string returned from zsv_ext_errstr()
 */
```

[↑ Back to docs](implementation_private_h_docs.md)

### `This`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_private_h_docs.md)

### `that`

```
 *
 * Required. Any sub-command that starts with this id followed by a dash
 * will be passed on to this module
```

[↑ Back to docs](implementation_private_h_docs.md)

### `the`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](implementation_private_h_docs.md)

### `this`

```
 *
 * Required. Any sub-command that starts with this id followed by a dash
 * will be passed on to this module
```

[↑ Back to docs](implementation_private_h_docs.md)


## U

### `under`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](implementation_private_h_docs.md)

### `unloaded`

```
 *
 * Called once, when your library is unloaded
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `user`

```
/**
 * Help message. Displayed when user enters any command beginning with
 *   `zsv help <module-id>`
```

[↑ Back to docs](implementation_private_h_docs.md)


## V

### `Version`

```
/**
 * Version message. Displayed when user enters any command beginning with
 *   `zsv version <module-id>`
```

[↑ Back to docs](implementation_private_h_docs.md)

### `version`

```
 * Version message. Displayed when user enters any command beginning with
 *   `zsv version <module-id>`
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `void`

```
ZSV_EXT_EXPORT
const char *zsv_ext_id(void);

```

[↑ Back to docs](implementation_private_h_docs.md)


## W

### `when`

```
 *
 * Called once, when your library is loaded
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `which`

```
/**
 * Return a module identifier, which must be a 2-char string
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `will`

```
 * Required. Any sub-command that starts with this id followed by a dash
 * will be passed on to this module
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `with`

```
 *
 * Required. Any sub-command that starts with this id followed by a dash
 * will be passed on to this module
```

[↑ Back to docs](implementation_private_h_docs.md)

### `would`

```
 * For example, to implement sub-commands that begin with "my-":
 *   - your function zsv_ext_id() would return "my"
 *   - your library would be name...
```

[↑ Back to docs](implementation_private_h_docs.md)


## Y

### `Your`

```
 *
 * Your DLL or shared lib filename must correspondingly be "zsvext<id>"
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `your`

```
 * For example, to implement sub-commands that begin with "my-":
 *   - your function zsv_ext_id() would return "my"
 *   - your library would be name...
```

[↑ Back to docs](implementation_private_h_docs.md)


## Z

### `ZSV`

```
 * @file zsv_ext_private.h
 * @brief ZSV extension implementation specification
 * @defgroup zsv_extension implementation specification
```

[↑ Back to docs](implementation_private_h_docs.md)

### `ZSV_EXT_EXPORT`

```
 */
ZSV_EXT_EXPORT
const char *zsv_ext_id(void);
```

[↑ Back to docs](implementation_private_h_docs.md)

### `Zero`

```
 * @param callbacks Pointer to struct holding zsvlib function pointers
 * @return Zero on success, non-zero on fail
 */
```

[↑ Back to docs](implementation_private_h_docs.md)

### `zero`

```
 * @param callbacks Pointer to struct holding zsvlib function pointers
 * @return Zero on success, non-zero on fail
 */
```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv_execution_context`

```
ZSV_EXT_EXPORT
enum zsv_ext_status zsv_ext_init(struct zsv_ext_callbacks *callbacks, zsv_execution_context ctx);

```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv_ext_callbacks`

```
ZSV_EXT_EXPORT
enum zsv_ext_status zsv_ext_init(struct zsv_ext_callbacks *callbacks, zsv_execution_context ctx);

```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv_ext_errcode`

```
ZSV_EXT_EXPORT
int zsv_ext_errcode(zsv_execution_context context);

```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv_ext_errfree`

```
ZSV_EXT_EXPORT
void zsv_ext_errfree(char *errstr);

```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv_ext_errstr`

```
ZSV_EXT_EXPORT
char *zsv_ext_errstr(zsv_execution_context context, int err);

```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv_ext_exit`

```
ZSV_EXT_EXPORT
enum zsv_ext_status zsv_ext_exit(void);

```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv_ext_help`

```
ZSV_EXT_EXPORT
const char *const *zsv_ext_help(int argc, const char *argv[]);

```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv_ext_id`

```
 * For example, to implement sub-commands that begin with "my-":
 *   - your function zsv_ext_id() would return "my"
 *   - your library would be name...
```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv_ext_init`

```
ZSV_EXT_EXPORT
enum zsv_ext_status zsv_ext_init(struct zsv_ext_callbacks *callbacks, zsv_execution_context ctx);

```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv_ext_license`

```
ZSV_EXT_EXPORT
const char *const *zsv_ext_license(void);

```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv_ext_private`

```
/**
 * @file zsv_ext_private.h
 * @brief ZSV extension implementation specification
```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv_ext_status`

```
ZSV_EXT_EXPORT
enum zsv_ext_status zsv_ext_init(struct zsv_ext_callbacks *callbacks, zsv_execution_context ctx);

```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv_ext_status_error`

```
 *
 * In the case that any of your module functions return zsv_ext_status_error
 * this function is called to obtain your extension's internal error c...
```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv_ext_version`

```
ZSV_EXT_EXPORT
const char *const *zsv_ext_version(void);

```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsv_extension`

```
 * @brief ZSV extension implementation specification
 * @defgroup zsv_extension implementation specification
 * @ingroup ZSV
```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsvext`

```
 *
 * Your DLL or shared lib filename must correspondingly be "zsvext<id>"
 *
```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsvextmy`

```
 *   - your function zsv_ext_id() would return "my"
 *   - your library would be named zsvextmy.dll (or .so or .dylib)
 */
```

[↑ Back to docs](implementation_private_h_docs.md)

### `zsvlib`

```
 *
 * @param callbacks Pointer to struct holding zsvlib function pointers
 * @return Zero on success, non-zero on fail
```

[↑ Back to docs](implementation_private_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
