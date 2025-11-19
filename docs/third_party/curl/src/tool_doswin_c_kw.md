# Keywords Index: tool_doswin.c

**Source:** `third_party/curl/src/tool_doswin.c`
**Total Keywords:** 500

---


## A

### `ADS`

```
be truncated to at least a single character. A filename followed by an
alternate data stream (ADS) cannot be truncated in any case.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `AIR`

```
    /* the devices may be accessible with an extension or ADS, for
       example CON.AIR and 'CON . AIR' and CON:AIR access console */

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `ANSI`

```
   * processing only performed on Win10 >= version 1709 (OS build 16299)
   * Creator's Update. Also, ANSI bold on/off supported since then.
   */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `ASCII`

```
 * (SearchPath is already declared via inclusions done in setup header file)
 * (Use the ASCII version instead of the unicode one!)
 * The order of th...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `AUX`

```
             curl_strnequal(p, "PRN", 3) ||
             curl_strnequal(p, "AUX", 3) ||
             curl_strnequal(p, "NUL", 3)) ? 3 :
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `According`

```
     check errors with EINVAL if the device name is reserved. On Windows
     Vista/7/8 it sets mode S_IFREG (regular file or device). According to
  ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `All`

```

All banned characters are replaced by underscores, for example:
f?*foo => f__foo
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Allow`

```
-----
SANITIZE_ALLOW_COLONS:     Allow colons.
Without this flag colons are sanitized.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Also`

```
   * processing only performed on Win10 >= version 1709 (OS build 16299)
   * Creator's Update. Also, ANSI bold on/off supported since then.
   */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `aa365247`

```
Paths, and Namespaces' section 'Naming Conventions'.
https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247.aspx

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `access`

```

  /* Rename reserved device names that are known to be accessible without \\.\
     Examples: CON => _CON, CON.EXT => CON_EXT, CON:ADS => CON_ADS
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `accessible`

```

  /* Rename reserved device names that are known to be accessible without \\.\
     Examples: CON => _CON, CON.EXT => CON_EXT, CON:ADS => CON_ADS
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `according`

```

This function was implemented according to the guidelines in 'Naming Files,
Paths, and Namespaces' section 'Naming Conventions'.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `actually`

```
 *
 * For WinXP and later search order actually depends on registry value:
 * HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\SafeProcessSearchM...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `ads`

```
Bad* truncate_pos 5:    C:foo       =>  C:foo
Bad truncate_pos 5:     C:\foo:ads  =>  C:\fo
Bad truncate_pos 9:     C:\foo:ads  =>  C:\foo:ad
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `after`

```
    /* The signal handler is set before attempting to change the console mode
       because otherwise a signal would not be caught after the change b...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `algorithms`

```
 * were taken with modification from the DJGPP port of tar 1.12. They use
 * algorithms originally from DJTAR.
 */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `all`

```

  target = malloc(len + 1);
  if(!target)
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `allocated`

```
  do {
    char *path; /* points to stack allocated buffer */
    struct curl_slist *temp;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `allow`

```

  /* remove trailing spaces and periods if not allowing paths */
  if(!(flags & SANITIZE_ALLOW_PATH) && len) {
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `allowed`

```
that some path information may pass through. For example drive letter names
(C:, D:, etc) are allowed to pass through. For sanitizing a filename use
s...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `allowing`

```

  /* remove trailing spaces and periods if not allowing paths */
  if(!(flags & SANITIZE_ALLOW_PATH) && len) {
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `alone`

```
         and a filename cannot have more than a single dot. We leave the
         first non-leading dot alone, unless it comes too close to the
      ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `along`

```
 *  4. Windows Directory (e.g. C:\Windows)
 *  5. all directories along %PATH%
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `already`

```
 * Function to find CACert bundle on a Win32 platform using SearchPath.
 * (SearchPath is already declared via inclusions done in setup header file)
 ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `alternate`

```
be truncated to at least a single character. A filename followed by an
alternate data stream (ADS) cannot be truncated in any case.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `always`

```
#ifdef _WIN32
#  define _use_lfn(f) (1)   /* long filenames always available */
#elif !defined(__DJGPP__) || (__DJGPP__ < 2)  /* DJGPP 2.0 has _use_lf...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `ambiguous`

```

* C:foo is ambiguous, C could end up being a drive or file therefore something
  like C:superlongfilename cannot be truncated.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `any`

```
Without this flag if the sanitized filename or path will be too long an error
occurs. With this flag the filename --and not any other parts of the pat...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `application`

```
 * The order of the directories it searches is:
 *  1. application's directory
 *  2. current working directory
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `arg`

```
{
  char *p, *target;
  size_t len;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `argument`

```
/*
 * Disable program default argument globbing. We do it on our own.
 */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `aspx`

```
Paths, and Namespaces' section 'Naming Conventions'.
https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247.aspx

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `atexit`

```
        tool_term_has_bold = true;
        atexit(restore_terminal);
      }
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `attempting`

```
  else {
    /* The signal handler is set before attempting to change the console mode
       because otherwise a signal would not be caught after the...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)


## B

### `BOOL`

```
 */
static BOOL WINAPI signal_handler(DWORD type)
{
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Bad`

```
Good truncate_pos 5:    C:\foo      =>  C:\fo
Bad* truncate_pos 5:    C:foo       =>  C:foo
Bad truncate_pos 5:     C:\foo:ads  =>  C:\fo
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `backend`

```
CURLcode FindWin32CACert(struct OperationConfig *config,
                         curl_sslbackend backend,
                         const TCHAR *bundl...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `banned`

```

All banned characters are replaced by underscores, for example:
f?*foo => f__foo
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `bar`

```
f:foo::$DATA => f_foo__$DATA
f:\foo:bar => f__foo_bar
f:\foo:bar => f:\foo:bar   (flag SANITIZE_ALLOW_PATH)
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `base`

```
   * to rename such files. */
  char *p, *base;
  char fname[PATH_MAX];
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `basename`

```
  fname[PATH_MAX-1] = '\0';
  base = basename(fname);

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `because`

```
    /* The signal handler is set before attempting to change the console mode
       because otherwise a signal would not be caught after the change b...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `become`

```
         first non-leading dot alone, unless it comes too close to the
         beginning of the name: we want sh.lex.c to become sh_lex.c, not
      ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `before`

```
  else {
    /* The signal handler is set before attempting to change the console mode
       because otherwise a signal would not be caught after the...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `beginning`

```
         first non-leading dot alone, unless it comes too close to the
         beginning of the name: we want sh.lex.c to become sh_lex.c, not
      ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `behavior`

```
     Vista/7/8 it sets mode S_IFREG (regular file or device). According to
     MSDN stat doc the latter behavior is correct, but that does not help u...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `being`

```

* C:foo is ambiguous, C could end up being a drive or file therefore something
  like C:superlongfilename cannot be truncated.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `best`

```
  /* We could have a file whose name is a device on MS-DOS. Trying to
   * retrieve such a file would fail at best and wedge us at worst. We need
   *...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `blen`

```
    /* Prepend a '_' */
    size_t blen = strlen(base);
    if(blen) {
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `bold`

```

bool tool_term_has_bold;

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `bool`

```

bool tool_term_has_bold;

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `break`

```
        *p = '_';
        break;
      }
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `buf`

```
#ifdef MSDOS
  struct_stat st_buf;
#endif
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `buffer`

```
  do {
    char *path; /* points to stack allocated buffer */
    struct curl_slist *temp;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `build`

```
   * Note: VT mode flag can be set on any version of Windows, but VT
   * processing only performed on Win10 >= version 1709 (OS build 16299)
   * Cre...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `bundle`

```
/*
 * Function to find CACert bundle on a Win32 platform using SearchPath.
 * (SearchPath is already declared via inclusions done in setup header file...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `bundle_file`

```
                         curl_sslbackend backend,
                         const TCHAR *bundle_file)
{
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `bytes`

```
#ifdef UNICODE
    /* sizeof(mod.szExePath) is the max total bytes of wchars. the max total
       bytes of multibyte chars will not be more than twic...
```

[↑ Back to docs](tool_doswin_c_docs.md)


## C

### `CACert`

```
/*
 * Function to find CACert bundle on a Win32 platform using SearchPath.
 * (SearchPath is already declared via inclusions done in setup header file...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CLOCK`

```
             curl_strnequal(p, "NUL", 3)) ? 3 :
            (curl_strnequal(p, "CLOCK$", 6)) ? 6 :
            (curl_strnequal(p, "COM", 3) || curl_st...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `COM`

```
SANITIZE_ALLOW_RESERVED:   Allow reserved device names.
Without this flag a reserved device name is renamed (COM1 => _COM1) unless it
is in a UNC pref...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `COM1`

```
SANITIZE_ALLOW_RESERVED:   Allow reserved device names.
Without this flag a reserved device name is renamed (COM1 => _COM1) unless it
is in a UNC pref...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CON`

```
  /* Rename reserved device names that are known to be accessible without \\.\
     Examples: CON => _CON, CON.EXT => CON_EXT, CON:ADS => CON_ADS
    ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CON_ADS`

```
  /* Rename reserved device names that are known to be accessible without \\.\
     Examples: CON => _CON, CON.EXT => CON_EXT, CON:ADS => CON_ADS
    ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CON_EXT`

```
  /* Rename reserved device names that are known to be accessible without \\.\
     Examples: CON => _CON, CON.EXT => CON_EXT, CON:ADS => CON_ADS
    ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CP_ACP`

```
    char buffer[sizeof(mod.szExePath) * 2];
    if(!WideCharToMultiByte(CP_ACP, 0, mod.szExePath, -1,
                            buffer, sizeof(buffe...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CTRL_BREAK_EVENT`

```
{
  if(type == CTRL_C_EVENT || type == CTRL_BREAK_EVENT)
    restore_terminal();
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CTRL_C_EVENT`

```
{
  if(type == CTRL_C_EVENT || type == CTRL_BREAK_EVENT)
    restore_terminal();
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CURLE_OK`

```
{
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
      if(!config->cacert)
        result = CURLE_OUT_OF_MEMORY;
    }
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CURLOPT_CAINFO`

```
   * ignored. We allow setting CA location for schannel only when explicitly
   * specified by the user via CURLOPT_CAINFO / --cacert.
   */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CURLSSLBACKEND_SCHANNEL`

```
   */
  if(feature_ssl && backend != CURLSSLBACKEND_SCHANNEL) {

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CURL_WINDOWS_APP`

```

#ifdef CURL_WINDOWS_APP
  (void)config;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CURLcode`

```

CURLcode FindWin32CACert(struct OperationConfig *config,
                         curl_sslbackend backend,
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CloseHandle`

```
  if(hnd != INVALID_HANDLE_VALUE)
    CloseHandle(hnd);
  return slist;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Control`

```
 * For WinXP and later search order actually depends on registry value:
 * HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\SafeProcessSearchMode...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Conventions`

```
This function was implemented according to the guidelines in 'Naming Files,
Paths, and Namespaces' section 'Naming Conventions'.
https://msdn.microsof...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Copy`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CreateToolhelp32Snapshot`

```
  do {
    hnd = CreateToolhelp32Snapshot(TH32CS_SNAPMODULE, 0);
  } while(hnd == INVALID_HANDLE_VALUE && GetLastError() == ERROR_BAD_LENGTH);
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Creator`

```
   * processing only performed on Win10 >= version 1709 (OS build 16299)
   * Creator's Update. Also, ANSI bold on/off supported since then.
   */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Curl_safefree`

```
      char *mstr = curlx_convert_tchar_to_UTF8(buf);
      Curl_safefree(config->cacert);
      if(mstr)
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `CurrentControlSet`

```
 * For WinXP and later search order actually depends on registry value:
 * HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\SafeProcessSearchMode...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `cacert`

```
   * ignored. We allow setting CA location for schannel only when explicitly
   * specified by the user via CURLOPT_CAINFO / --cacert.
   */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `called`

```
{
  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `calls`

```
/* This is the console signal handler.
 * The system calls it in a separate thread.
 */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `can`

```
#  else
#    define S_ISCHR(m) (0) /* cannot tell if file is a device */
#  endif
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `cannot`

```
#  else
#    define S_ISCHR(m) (0) /* cannot tell if file is a device */
#  endif
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `case`

```
be truncated to at least a single character. A filename followed by an
alternate data stream (ADS) cannot be truncated in any case.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `caught`

```
    /* The signal handler is set before attempting to change the console mode
       because otherwise a signal would not be caught after the change b...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `cert`

```
#else
  /* Search and set cert file only if libcurl supports SSL.
   *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `change`

```
{
  if(InterlockedExchange(&TerminalSettings.valid, (LONG)FALSE))
    SetConsoleMode(TerminalSettings.hStdOut, TerminalSettings.dwOutputMode);
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `char`

```
#ifndef UNITTESTS
static SANITIZEcode truncate_dryrun(const char *path,
                                    const size_t truncate_pos);
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `character`

```

All banned characters are replaced by underscores, for example:
f?*foo => f__foo
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `characters`

```

All banned characters are replaced by underscores, for example:
f?*foo => f__foo
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `chars`

```
  char dos_name[PATH_MAX];
  static const char illegal_chars_dos[] = ".+, ;=[]" /* illegal in DOS */
    "|<>/\\\":?*"; /* illegal in DOS & W95 */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `check`

```
  if(*s) {
    /* dos_name is truncated, check that truncation requirements are met,
       specifically truncating a filename suffixed by an alternat...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `checks`

```

  /* This is the legacy portion from rename_if_dos_device_name that checks for
     reserved device names. It only works on MSDOS. On Windows XP the ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `cleanup`

```

  goto cleanup;

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `clip`

```
  if(!(flags & SANITIZE_ALLOW_PATH) && len) {
    char *clip = NULL;

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `close`

```
         and a filename cannot have more than a single dot. We leave the
         first non-leading dot alone, unless it comes too close to the
      ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `colons`

```
-----
SANITIZE_ALLOW_COLONS:     Allow colons.
Without this flag colons are sanitized.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `com`

```
Paths, and Namespaces' section 'Naming Conventions'.
https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247.aspx

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `comes`

```
         and a filename cannot have more than a single dot. We leave the
         first non-leading dot alone, unless it comes too close to the
      ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `config`

```

CURLcode FindWin32CACert(struct OperationConfig *config,
                         curl_sslbackend backend,
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `console`

```
    /* the devices may be accessible with an extension or ADS, for
       example CON.AIR and 'CON . AIR' and CON:AIR access console */

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `const`

```
#ifndef UNITTESTS
static SANITIZEcode truncate_dryrun(const char *path,
                                    const size_t truncate_pos);
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `contain`

```

  /* Ignore UNC prefixed paths, they are allowed to contain a reserved name. */
#ifndef MSDOS
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `continue`

```
      *p = '_';
      continue;
    }
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `control`

```

  /* replace control characters and other banned characters */
  for(; *p; ++p) {
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `correct`

```
     Vista/7/8 it sets mode S_IFREG (regular file or device). According to
     MSDN stat doc the latter behavior is correct, but that does not help u...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `could`

```

* C:foo is ambiguous, C could end up being a drive or file therefore something
  like C:superlongfilename cannot be truncated.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `curl_slist`

```
 */
struct curl_slist *GetLoadedModulePaths(void)
{
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `curl_slist_append`

```
#endif
    temp = curl_slist_append(slist, path);
    if(!temp)
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `curl_slist_free_all`

```
error:
  curl_slist_free_all(slist);
  slist = NULL;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `curl_sslbackend`

```
CURLcode FindWin32CACert(struct OperationConfig *config,
                         curl_sslbackend backend,
                         const TCHAR *bundl...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `curl_strnequal`

```
    size_t p_len;
    int x = (curl_strnequal(p, "CON", 3) ||
             curl_strnequal(p, "PRN", 3) ||
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `curlx`

```

#include "curlx.h"
#include "memdebug.h" /* keep this as LAST include */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `curlx_unicodefree`

```
        config->cacert = strdup(mstr);
      curlx_unicodefree(mstr);
      if(!config->cacert)
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `curlx_verify_windows_version`

```
                     &TerminalSettings.dwOutputMode) ||
     !curlx_verify_windows_version(10, 0, 16299, PLATFORM_WINNT,
                             ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `current`

```
 *  1. application's directory
 *  2. current working directory
 *  3. Windows System directory (e.g. C:\Windows\System32)
```

[↑ Back to docs](tool_doswin_c_docs.md)


## D

### `DATA`

```
f?*foo => f__foo
f:foo::$DATA => f_foo__$DATA
f:\foo:bar => f__foo_bar
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `DJGPP`

```
#  define _use_lfn(f) (1)   /* long filenames always available */
#elif !defined(__DJGPP__) || (__DJGPP__ < 2)  /* DJGPP 2.0 has _use_lfn() */
#  defi...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `DJTAR`

```
 * were taken with modification from the DJGPP port of tar 1.12. They use
 * algorithms originally from DJTAR.
 */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `DOS`

```

#if defined(_WIN32) || defined(MSDOS)

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `DWORD`

```

    DWORD res_len;
    TCHAR buf[PATH_MAX];
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Directory`

```
 *  3. Windows System directory (e.g. C:\Windows\System32)
 *  4. Windows Directory (e.g. C:\Windows)
 *  5. all directories along %PATH%
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Disable`

```
/*
 * Disable program default argument globbing. We do it on our own.
 */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Dots`

```
        *d = *s;
      /* Dots are special: DOS does not allow them as the leading character,
         and a filename cannot have more than a single d...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `data`

```
be truncated to at least a single character. A filename followed by an
alternate data stream (ADS) cannot be truncated in any case.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `declarations`

```
                                                       int flags);
#endif /* !UNITTESTS (static declarations used if no unit tests) */

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `declared`

```
 * Function to find CACert bundle on a Win32 platform using SearchPath.
 * (SearchPath is already declared via inclusions done in setup header file)
 ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `default`

```
/*
 * Disable program default argument globbing. We do it on our own.
 */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `define`

```

#if defined(_WIN32) || defined(MSDOS)

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `defined`

```

#if defined(_WIN32) || defined(MSDOS)

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `depends`

```
 *
 * For WinXP and later search order actually depends on registry value:
 * HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\SafeProcessSearchM...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `desktop`

```
Paths, and Namespaces' section 'Naming Conventions'.
https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247.aspx

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `device`

```
#  else
#    define S_ISCHR(m) (0) /* cannot tell if file is a device */
#  endif
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `devices`

```

    /* the devices may be accessible with an extension or ADS, for
       example CON.AIR and 'CON . AIR' and CON:AIR access console */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `directories`

```
 * (Use the ASCII version instead of the unicode one!)
 * The order of the directories it searches is:
 *  1. application's directory
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `directory`

```
 * The order of the directories it searches is:
 *  1. application's directory
 *  2. current working directory
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `discount`

```
    /* The maximum length of a filename. FILENAME_MAX is often the same as
       PATH_MAX, in other words it is 260 and does not discount the path
  ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `dlimit`

```
  char *d = dos_name;
  const char *const dlimit = dos_name + sizeof(dos_name) - 1;
  const char *illegal_aliens = illegal_chars_dos;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `doc`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `does`

```
    /* The maximum length of a filename. FILENAME_MAX is often the same as
       PATH_MAX, in other words it is 260 and does not discount the path
  ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `done`

```
 * Function to find CACert bundle on a Win32 platform using SearchPath.
 * (SearchPath is already declared via inclusions done in setup header file)
 ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `dos`

```
#include "tool_bname.h"
#include "tool_doswin.h"

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `dos_name`

```
{
  char dos_name[PATH_MAX];
  static const char illegal_chars_dos[] = ".+, ;=[]" /* illegal in DOS */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `dot`

```
  static const char *illegal_chars_w95 = &illegal_chars_dos[8];
  int idx, dot_idx;
  const char *s = file_name;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `dot_idx`

```
  static const char *illegal_chars_w95 = &illegal_chars_dos[8];
  int idx, dot_idx;
  const char *s = file_name;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `drive`

```

* C:foo is ambiguous, C could end up being a drive or file therefore something
  like C:superlongfilename cannot be truncated.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `dry`

```
#ifndef UNITTESTS
static SANITIZEcode truncate_dryrun(const char *path,
                                    const size_t truncate_pos);
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `during`

```
{
  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
```

[↑ Back to docs](tool_doswin_c_docs.md)


## E

### `EINVAL`

```
     reserved device names. It only works on MSDOS. On Windows XP the stat
     check errors with EINVAL if the device name is reserved. On Windows
  ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `ENABLE_VIRTUAL_TERMINAL_PROCESSING`

```

#ifndef ENABLE_VIRTUAL_TERMINAL_PROCESSING
#define ENABLE_VIRTUAL_TERMINAL_PROCESSING 0x0004
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `ERROR_BAD_LENGTH`

```
    hnd = CreateToolhelp32Snapshot(TH32CS_SNAPMODULE, 0);
  } while(hnd == INVALID_HANDLE_VALUE && GetLastError() == ERROR_BAD_LENGTH);

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `EXT`

```
  /* Rename reserved device names that are known to be accessible without \\.\
     Examples: CON => _CON, CON.EXT => CON_EXT, CON:ADS => CON_ADS
    ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Enable`

```
  /*
   * Enable VT (Virtual Terminal) output.
   * Note: VT mode flag can be set on any version of Windows, but VT
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Error`

```
Bad truncate_pos 7:     C:\foo\     =>  C:\foo\
Error truncate_pos 7:   C:\foo      =>  (pos out of range)
Bad truncate_pos 1:     C:\foo\     =>  C
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Examples`

```
  /* Rename reserved device names that are known to be accessible without \\.\
     Examples: CON => _CON, CON.EXT => CON_EXT, CON:ADS => CON_ADS
    ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Extra`

```
/*
Extra sanitization MSDOS for file_name.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `elif`

```
#  define _use_lfn(f) (1)   /* long filenames always available */
#elif !defined(__DJGPP__) || (__DJGPP__ < 2)  /* DJGPP 2.0 has _use_lfn() */
#  defi...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `else`

```
#    define S_ISCHR(m) (((m) & S_IFMT) == S_IFCHR)
#  else
#    define S_ISCHR(m) (0) /* cannot tell if file is a device */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `end`

```
#  include <libgen.h>
#endif

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `endif`

```
#  include <libgen.h>
#endif

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `entire`

```
       specifically truncating a filename suffixed by an alternate data stream
       or truncating the entire filename is not allowed. */
    if(!(fl...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `error`

```
SANITIZE_ALLOW_TRUNCATE:   Allow truncating a long filename.
Without this flag if the sanitized filename or path will be too long an error
occurs. Wit...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `errors`

```
     reserved device names. It only works on MSDOS. On Windows XP the stat
     check errors with EINVAL if the device name is reserved. On Windows
  ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `ery`

```
        else if(dot_idx >= 0) {
          if(dot_idx < 5) { /* 5 is a heuristic ad-hoc'ery */
            d[dot_idx - idx] = '_'; /* replace previous ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `etc`

```
that some path information may pass through. For example drive letter names
(C:, D:, etc) are allowed to pass through. For sanitizing a filename use
s...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `example`

```

All banned characters are replaced by underscores, for example:
f?*foo => f__foo
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `exit`

```
#ifndef CURL_WINDOWS_APP
/* The terminal settings to restore on exit */
static struct TerminalSettings {
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `explicitly`

```
   * If Schannel is the selected SSL backend then these locations are
   * ignored. We allow setting CA location for schannel only when explicitly
   ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `extension`

```

    /* the devices may be accessible with an extension or ADS, for
       example CON.AIR and 'CON . AIR' and CON:AIR access console */
```

[↑ Back to docs](tool_doswin_c_docs.md)


## F

### `FALSE`

```
{
  if(InterlockedExchange(&TerminalSettings.valid, (LONG)FALSE))
    SetConsoleMode(TerminalSettings.hStdOut, TerminalSettings.dwOutputMode);
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `FILENAME_MAX`

```
  else
    /* The maximum length of a filename. FILENAME_MAX is often the same as
       PATH_MAX, in other words it is 260 and does not discount the ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Failure`

```
Success: (SANITIZE_ERR_OK) *sanitized points to a sanitized copy of file_name.
Failure: (!= SANITIZE_ERR_OK) *sanitized is NULL.
*/
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Filenames`

```
Test if truncating a path to a file will leave at least a single character in
the filename. Filenames suffixed by an alternate data stream cannot be
t...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Files`

```

This function was implemented according to the guidelines in 'Naming Files,
Paths, and Namespaces' section 'Naming Conventions'.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `FindWin32CACert`

```

CURLcode FindWin32CACert(struct OperationConfig *config,
                         curl_sslbackend backend,
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Flags`

```

Flags
-----
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `For`

```
Warning: This is an MSDOS legacy function and was purposely written in a way
that some path information may pass through. For example drive letter nam...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Function`

```
/*
 * Function to find CACert bundle on a Win32 platform using SearchPath.
 * (SearchPath is already declared via inclusions done in setup header file...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `f__foo`

```
All banned characters are replaced by underscores, for example:
f?*foo => f__foo
f:foo::$DATA => f_foo__$DATA
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `f__foo_bar`

```
f:foo::$DATA => f_foo__$DATA
f:\foo:bar => f__foo_bar
f:\foo:bar => f:\foo:bar   (flag SANITIZE_ALLOW_PATH)
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `f_foo__`

```
f?*foo => f__foo
f:foo::$DATA => f_foo__$DATA
f:\foo:bar => f__foo_bar
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `fail`

```
  /* We could have a file whose name is a device on MS-DOS. Trying to
   * retrieve such a file would fail at best and wedge us at worst. We need
   *...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `false`

```
  else
    tool_isVistaOrGreater = false;

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `fcntl`

```
#elif defined(__DJGPP__)
#  include <fcntl.h>                /* _use_lfn(f) prototype */
#endif
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `feature_ssl`

```
   */
  if(feature_ssl && backend != CURLSSLBACKEND_SCHANNEL) {

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `file_name`

```
#ifdef MSDOS
static SANITIZEcode msdosify(char **const sanitized, const char *file_name,
                             int flags);
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `filename`

```
#ifdef _WIN32
#  define _use_lfn(f) (1)   /* long filenames always available */
#elif !defined(__DJGPP__) || (__DJGPP__ < 2)  /* DJGPP 2.0 has _use_lf...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `filenames`

```
#ifdef _WIN32
#  define _use_lfn(f) (1)   /* long filenames always available */
#elif !defined(__DJGPP__) || (__DJGPP__ < 2)  /* DJGPP 2.0 has _use_lf...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `files`

```
   * retrieve such a file would fail at best and wedge us at worst. We need
   * to rename such files. */
  char *p, *base;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `find`

```
/*
 * Function to find CACert bundle on a Win32 platform using SearchPath.
 * (SearchPath is already declared via inclusions done in setup header file...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `first`

```
         and a filename cannot have more than a single dot. We leave the
         first non-leading dot alone, unless it comes too close to the
      ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `flag`

```
static SANITIZEcode msdosify(char **const sanitized, const char *file_name,
                             int flags);
#endif
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `flags`

```
static SANITIZEcode msdosify(char **const sanitized, const char *file_name,
                             int flags);
#endif
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `fname`

```
  char *p, *base;
  char fname[PATH_MAX];
#ifdef MSDOS
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `followed`

```
occurs. With this flag the filename --and not any other parts of the path-- may
be truncated to at least a single character. A filename followed by an...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `foo`

```
All banned characters are replaced by underscores, for example:
f?*foo => f__foo
f:foo::$DATA => f_foo__$DATA
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `for`

```

All banned characters are replaced by underscores, for example:
f?*foo => f__foo
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `free`

```
  sc = msdosify(&p, target, flags);
  free(target);
  if(sc)
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `from`

```
/* The functions msdosify, rename_if_dos_device_name and __crt0_glob_function
 * were taken with modification from the DJGPP port of tar 1.12. They us...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `full`

```

/* Get a list of all loaded modules with full paths.
 * Returns slist on success or NULL on error.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `function`

```

This function was implemented according to the guidelines in 'Naming Files,
Paths, and Namespaces' section 'Naming Conventions'.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `functions`

```

/* The functions msdosify, rename_if_dos_device_name and __crt0_glob_function
 * were taken with modification from the DJGPP port of tar 1.12. They u...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)


## G

### `Get`

```

  /* Get past the drive letter, if any. */
  if(s[0] >= 'A' && s[0] <= 'z' && s[1] == ':') {
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `GetConsoleMode`

```
  if(TerminalSettings.hStdOut == INVALID_HANDLE_VALUE ||
     !GetConsoleMode(TerminalSettings.hStdOut,
                     &TerminalSettings.dwOutpu...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `GetLastError`

```
    hnd = CreateToolhelp32Snapshot(TH32CS_SNAPMODULE, 0);
  } while(hnd == INVALID_HANDLE_VALUE && GetLastError() == ERROR_BAD_LENGTH);

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `GetLoadedModulePaths`

```
 */
struct curl_slist *GetLoadedModulePaths(void)
{
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `GetStdHandle`

```
{
  TerminalSettings.hStdOut = GetStdHandle(STD_OUTPUT_HANDLE);

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Good`

```

Good truncate_pos 9:    C:\foo\bar  =>  C:\foo\ba
Good truncate_pos 6:    C:\foo      =>  C:\foo
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `globbing`

```
/*
 * Disable program default argument globbing. We do it on our own.
 */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `goto`

```
  if(hnd == INVALID_HANDLE_VALUE)
    goto error;

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `guidelines`

```

This function was implemented according to the guidelines in 'Naming Files,
Paths, and Namespaces' section 'Naming Conventions'.
```

[↑ Back to docs](tool_doswin_c_docs.md)


## H

### `HANDLE`

```
{
  HANDLE hnd = INVALID_HANDLE_VALUE;
  MODULEENTRY32 mod = {0};
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `HAVE_BASENAME`

```

#if defined(HAVE_LIBGEN_H) && defined(HAVE_BASENAME)
#  include <libgen.h>
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `HAVE_LIBGEN_H`

```

#if defined(HAVE_LIBGEN_H) && defined(HAVE_BASENAME)
#  include <libgen.h>
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `HKLM`

```
 * For WinXP and later search order actually depends on registry value:
 * HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\SafeProcessSearchMode...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `handler`

```

/* This is the console signal handler.
 * The system calls it in a separate thread.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `has`

```
#  define _use_lfn(f) (1)   /* long filenames always available */
#elif !defined(__DJGPP__) || (__DJGPP__ < 2)  /* DJGPP 2.0 has _use_lfn() */
#  defi...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `header`

```
 * Function to find CACert bundle on a Win32 platform using SearchPath.
 * (SearchPath is already declared via inclusions done in setup header file)
 ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `help`

```
#  include <stdlib.h>
#  include <tlhelp32.h>
#  include "tool_cfgable.h"
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `heuristic`

```
        else if(dot_idx >= 0) {
          if(dot_idx < 5) { /* 5 is a heuristic ad-hoc'ery */
            d[dot_idx - idx] = '_'; /* replace previous ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `hnd`

```
{
  HANDLE hnd = INVALID_HANDLE_VALUE;
  MODULEENTRY32 mod = {0};
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `hoc`

```
        else if(dot_idx >= 0) {
          if(dot_idx < 5) { /* 5 is a heuristic ad-hoc'ery */
            d[dot_idx - idx] = '_'; /* replace previous ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)


## I

### `INVALID_HANDLE_VALUE`

```
{
  HANDLE hnd = INVALID_HANDLE_VALUE;
  MODULEENTRY32 mod = {0};
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Ignore`

```

  /* Ignore UNC prefixed paths, they are allowed to contain a reserved name. */
#ifndef MSDOS
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `InterlockedExchange`

```
{
  if(InterlockedExchange(&TerminalSettings.valid, (LONG)FALSE))
    SetConsoleMode(TerminalSettings.hStdOut, TerminalSettings.dwOutputMode);
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `identify`

```
     MSDN stat doc the latter behavior is correct, but that does not help us
     identify whether it is a reserved device name and not a regular
    ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `idx`

```
  static const char *illegal_chars_w95 = &illegal_chars_dos[8];
  int idx, dot_idx;
  const char *s = file_name;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `ifdef`

```

#ifdef _WIN32
#  include <stdlib.h>
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `ifndef`

```

#ifndef S_ISCHR
#  ifdef S_IFCHR
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `ignored`

```
   * If Schannel is the selected SSL backend then these locations are
   * ignored. We allow setting CA location for schannel only when explicitly
   ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `illegal`

```
  char dos_name[PATH_MAX];
  static const char illegal_chars_dos[] = ".+, ;=[]" /* illegal in DOS */
    "|<>/\\\":?*"; /* illegal in DOS & W95 */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `illegal_aliens`

```
  const char *const dlimit = dos_name + sizeof(dos_name) - 1;
  const char *illegal_aliens = illegal_chars_dos;
  size_t len = sizeof(illegal_chars_do...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `illegal_chars_dos`

```
  char dos_name[PATH_MAX];
  static const char illegal_chars_dos[] = ".+, ;=[]" /* illegal in DOS */
    "|<>/\\\":?*"; /* illegal in DOS & W95 */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `illegal_chars_w95`

```
    "|<>/\\\":?*"; /* illegal in DOS & W95 */
  static const char *illegal_chars_w95 = &illegal_chars_dos[8];
  int idx, dot_idx;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `implemented`

```

This function was implemented according to the guidelines in 'Naming Files,
Paths, and Namespaces' section 'Naming Conventions'.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `inclusions`

```
 * Function to find CACert bundle on a Win32 platform using SearchPath.
 * (SearchPath is already declared via inclusions done in setup header file)
 ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `information`

```
       PATH_MAX, in other words it is 260 and does not discount the path
       information therefore we should not use it. */
    max_sanitized_len =...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `init`

```

static void init_terminal(void)
{
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `init_terminal`

```

static void init_terminal(void)
{
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `initialization`

```
  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
  if(curlx_verify_wi...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `installed`

```
       because otherwise a signal would not be caught after the change but
       before the handler was installed. */
    (void)InterlockedExchange(&...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `instead`

```
 * (SearchPath is already declared via inclusions done in setup header file)
 * (Use the ASCII version instead of the unicode one!)
 * The order of th...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `int`

```
static SANITIZEcode msdosify(char **const sanitized, const char *file_name,
                             int flags);
#endif
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `its`

```
  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
  if(curlx_verify_wi...
```

[↑ Back to docs](tool_doswin_c_docs.md)


## J

### `just`

```

    /* if fname was just modified then the basename pointer must be updated */
    if(p == fname)
```

[↑ Back to docs](tool_doswin_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `keep`

```
#include "curlx.h"
#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `known`

```

  /* Rename reserved device names that are known to be accessible without \\.\
     Examples: CON => _CON, CON.EXT => CON_EXT, CON:ADS => CON_ADS
```

[↑ Back to docs](tool_doswin_c_docs.md)


## L

### `LARGE_INTEGER`

```

LARGE_INTEGER tool_freq;
bool tool_isVistaOrGreater;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `LAST`

```
#include "curlx.h"
#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `LONG`

```
  DWORD dwOutputMode;
  LONG valid;
} TerminalSettings;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `LPT`

```
            (curl_strnequal(p, "CLOCK$", 6)) ? 6 :
            (curl_strnequal(p, "COM", 3) || curl_strnequal(p, "LPT", 3)) ?
              (('1' <= p...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `later`

```
 *
 * For WinXP and later search order actually depends on registry value:
 * HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\SafeProcessSearchM...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `latter`

```
     Vista/7/8 it sets mode S_IFREG (regular file or device). According to
     MSDN stat doc the latter behavior is correct, but that does not help u...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `leading`

```
        *d = *s;
      /* Dots are special: DOS does not allow them as the leading character,
         and a filename cannot have more than a single d...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `least`

```
occurs. With this flag the filename --and not any other parts of the path-- may
be truncated to at least a single character. A filename followed by an...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `leave`

```
/*
Test if truncating a path to a file will leave at least a single character in
the filename. Filenames suffixed by an alternate data stream cannot b...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `legacy`

```

Warning: This is an MSDOS legacy function and was purposely written in a way
that some path information may pass through. For example drive letter na...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `len`

```
#ifdef _WIN32
#  define _use_lfn(f) (1)   /* long filenames always available */
#elif !defined(__DJGPP__) || (__DJGPP__ < 2)  /* DJGPP 2.0 has _use_lf...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `length`

```
  else
    /* The maximum length of a filename. FILENAME_MAX is often the same as
       PATH_MAX, in other words it is 260 and does not discount the ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `letter`

```
Warning: This is an MSDOS legacy function and was purposely written in a way
that some path information may pass through. For example drive letter nam...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `lex`

```
         first non-leading dot alone, unless it comes too close to the
         beginning of the name: we want sh.lex.c to become sh_lex.c, not
      ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `libcurl`

```
#else
  /* Search and set cert file only if libcurl supports SSL.
   *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `libg`

```
#if defined(HAVE_LIBGEN_H) && defined(HAVE_BASENAME)
#  include <libgen.h>
#endif
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `libgen`

```
#if defined(HAVE_LIBGEN_H) && defined(HAVE_BASENAME)
#  include <libgen.h>
#endif
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `library`

```
Paths, and Namespaces' section 'Naming Conventions'.
https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247.aspx

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `like`

```
* C:foo is ambiguous, C could end up being a drive or file therefore something
  like C:superlongfilename cannot be truncated.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `list`

```

/* Get a list of all loaded modules with full paths.
 * Returns slist on success or NULL on error.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `literal`

```
  if((flags & SANITIZE_ALLOW_PATH) && !strncmp(target, "\\\\?\\", 4))
    /* Skip the literal path prefix \\?\ */
    p = target + 4;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `loaded`

```

/* Get a list of all loaded modules with full paths.
 * Returns slist on success or NULL on error.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `location`

```
   *
   * If Schannel is the selected SSL backend then these locations are
   * ignored. We allow setting CA location for schannel only when explicitl...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `locations`

```
   *
   * If Schannel is the selected SSL backend then these locations are
   * ignored. We allow setting CA location for schannel only when explicitl...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `long`

```
#ifdef _WIN32
#  define _use_lfn(f) (1)   /* long filenames always available */
#elif !defined(__DJGPP__) || (__DJGPP__ < 2)  /* DJGPP 2.0 has _use_lf...
```

[↑ Back to docs](tool_doswin_c_docs.md)


## M

### `MAX_PATH`

```
#  undef  PATH_MAX
#  define PATH_MAX MAX_PATH
#endif
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `MODULEENTRY32`

```
  HANDLE hnd = INVALID_HANDLE_VALUE;
  MODULEENTRY32 mod = {0};
  struct curl_slist *slist = NULL;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `MSDN`

```
     Vista/7/8 it sets mode S_IFREG (regular file or device). According to
     MSDN stat doc the latter behavior is correct, but that does not help u...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `MSDOS`

```

#if defined(_WIN32) || defined(MSDOS)

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Manager`

```
 * For WinXP and later search order actually depends on registry value:
 * HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\SafeProcessSearchMode...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Module32First`

```

  if(!Module32First(hnd, &mod))
    goto error;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Module32Next`

```
    slist = temp;
  } while(Module32Next(hnd, &mod));

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `malloc`

```

  target = malloc(len + 1);
  if(!target)
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `match`

```
    }
    else if(p[x]) /* no match */
      continue;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `max`

```
  SANITIZEcode sc;
  size_t max_sanitized_len;

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `max_sanitized_len`

```
  SANITIZEcode sc;
  size_t max_sanitized_len;

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `maximum`

```
  else
    /* The maximum length of a filename. FILENAME_MAX is often the same as
       PATH_MAX, in other words it is 260 and does not discount the ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `memchr`

```
  for(idx = 0, dot_idx = -1; *s && d < dlimit; s++, d++) {
    if(memchr(illegal_aliens, *s, len)) {

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `memcpy`

```
          else {
            memcpy(d, "plus", 4);
            d += 3;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `memdebug`

```
#include "curlx.h"
#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `memmove`

```
    }
    memmove(p + 1, p, p_len + 1);
    p[0] = '_';
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `met`

```

* C:foo is ambiguous, C could end up being a drive or file therefore something
  like C:superlongfilename cannot be truncated.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `microsoft`

```
Paths, and Namespaces' section 'Naming Conventions'.
https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247.aspx

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `mod`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `mode`

```
     check errors with EINVAL if the device name is reserved. On Windows
     Vista/7/8 it sets mode S_IFREG (regular file or device). According to
  ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `modification`

```
/* The functions msdosify, rename_if_dos_device_name and __crt0_glob_function
 * were taken with modification from the DJGPP port of tar 1.12. They us...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `modified`

```
the filename. Filenames suffixed by an alternate data stream cannot be
truncated. This performs a dry run, nothing is modified.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `modules`

```

/* Get a list of all loaded modules with full paths.
 * Returns slist on success or NULL on error.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `more`

```
      /* Dots are special: DOS does not allow them as the leading character,
         and a filename cannot have more than a single dot. We leave the
...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `msdn`

```
Paths, and Namespaces' section 'Naming Conventions'.
https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247.aspx

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `msdosify`

```
#ifdef MSDOS
static SANITIZEcode msdosify(char **const sanitized, const char *file_name,
                             int flags);
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `mstr`

```
    if(res_len > 0) {
      char *mstr = curlx_convert_tchar_to_UTF8(buf);
      Curl_safefree(config->cacert);
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `multibyte`

```
    /* sizeof(mod.szExePath) is the max total bytes of wchars. the max total
       bytes of multibyte chars will not be more than twice that. */
    ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `must`

```

    /* if fname was just modified then the basename pointer must be updated */
    if(p == fname)
```

[↑ Back to docs](tool_doswin_c_docs.md)


## N

### `NUL`

```
Success: (SANITIZE_ERR_OK) *sanitized points to a sanitized copy of file_name.
Failure: (!= SANITIZE_ERR_OK) *sanitized is NULL.
*/
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `NULL`

```
Success: (SANITIZE_ERR_OK) *sanitized points to a sanitized copy of file_name.
Failure: (!= SANITIZE_ERR_OK) *sanitized is NULL.
*/
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Namespaces`

```
This function was implemented according to the guidelines in 'Naming Files,
Paths, and Namespaces' section 'Naming Conventions'.
https://msdn.microsof...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Naming`

```

This function was implemented according to the guidelines in 'Naming Files,
Paths, and Namespaces' section 'Naming Conventions'.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Note`

```
   * Enable VT (Virtual Terminal) output.
   * Note: VT mode flag can be set on any version of Windows, but VT
   * processing only performed on Win10...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `name`

```

#include "tool_bname.h"
#include "tool_doswin.h"
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `names`

```
#ifdef _WIN32
#  define _use_lfn(f) (1)   /* long filenames always available */
#elif !defined(__DJGPP__) || (__DJGPP__ < 2)  /* DJGPP 2.0 has _use_lf...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `need`

```
  /* We could have a file whose name is a device on MS-DOS. Trying to
   * retrieve such a file would fail at best and wedge us at worst. We need
   *...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `never`

```
#elif !defined(__DJGPP__) || (__DJGPP__ < 2)  /* DJGPP 2.0 has _use_lfn() */
#  define _use_lfn(f) (0)  /* long filenames never available */
#elif def...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `non`

```
         and a filename cannot have more than a single dot. We leave the
         first non-leading dot alone, unless it comes too close to the
      ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `not`

```
#  else
#    define S_ISCHR(m) (0) /* cannot tell if file is a device */
#  endif
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `nothing`

```
the filename. Filenames suffixed by an alternate data stream cannot be
truncated. This performs a dry run, nothing is modified.

```

[↑ Back to docs](tool_doswin_c_docs.md)


## O

### `OperationConfig`

```

CURLcode FindWin32CACert(struct OperationConfig *config,
                         curl_sslbackend backend,
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `occurs`

```
Without this flag if the sanitized filename or path will be too long an error
occurs. With this flag the filename --and not any other parts of the pat...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `off`

```
   * processing only performed on Win10 >= version 1709 (OS build 16299)
   * Creator's Update. Also, ANSI bold on/off supported since then.
   */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `often`

```
  else
    /* The maximum length of a filename. FILENAME_MAX is often the same as
       PATH_MAX, in other words it is 260 and does not discount the ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `once`

```
{
  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `one`

```
         and a filename cannot have more than a single dot. We leave the
         first non-leading dot alone, unless it comes too close to the
      ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `only`

```
  /* This is the legacy portion from rename_if_dos_device_name that checks for
     reserved device names. It only works on MSDOS. On Windows XP the s...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `order`

```
 * (Use the ASCII version instead of the unicode one!)
 * The order of the directories it searches is:
 *  1. application's directory
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `originally`

```
 * were taken with modification from the DJGPP port of tar 1.12. They use
 * algorithms originally from DJTAR.
 */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `other`

```
Without this flag if the sanitized filename or path will be too long an error
occurs. With this flag the filename --and not any other parts of the pat...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `otherwise`

```
    /* The signal handler is set before attempting to change the console mode
       because otherwise a signal would not be caught after the change b...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `our`

```
/*
 * Disable program default argument globbing. We do it on our own.
 */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `out`

```
SANITIZE_ALLOW_COLONS:     Allow colons.
Without this flag colons are sanitized.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `output`

```
  /*
   * Enable VT (Virtual Terminal) output.
   * Note: VT mode flag can be set on any version of Windows, but VT
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `own`

```

  /* Rename reserved device names that are known to be accessible without \\.\
     Examples: CON => _CON, CON.EXT => CON_EXT, CON:ADS => CON_ADS
```

[↑ Back to docs](tool_doswin_c_docs.md)


## P

### `PATH`

```
#ifdef _WIN32
#  undef  PATH_MAX
#  define PATH_MAX MAX_PATH
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `PATH_MAX`

```
#ifdef _WIN32
#  undef  PATH_MAX
#  define PATH_MAX MAX_PATH
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `PLATFORM_WINNT`

```
                     &TerminalSettings.dwOutputMode) ||
     !curlx_verify_windows_version(10, 0, 16299, PLATFORM_WINNT,
                             ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `PRN`

```
    int x = (curl_strnequal(p, "CON", 3) ||
             curl_strnequal(p, "PRN", 3) ||
             curl_strnequal(p, "AUX", 3) ||
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Paths`

```
This function was implemented according to the guidelines in 'Naming Files,
Paths, and Namespaces' section 'Naming Conventions'.
https://msdn.microsof...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Prepend`

```

    /* Prepend a '_' */
    if(strlen(fname) == PATH_MAX-1) {
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `p_len`

```
  for(p = fname; p; p = (p == fname && fname != base ? base : NULL)) {
    size_t p_len;
    int x = (curl_strnequal(p, "CON", 3) ||
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `parts`

```
Without this flag if the sanitized filename or path will be too long an error
occurs. With this flag the filename --and not any other parts of the pat...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `pass`

```
Warning: This is an MSDOS legacy function and was purposely written in a way
that some path information may pass through. For example drive letter nam...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `past`

```

  /* Get past the drive letter, if any. */
  if(s[0] >= 'A' && s[0] <= 'z' && s[1] == ':') {
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `path`

```
#ifndef UNITTESTS
static SANITIZEcode truncate_dryrun(const char *path,
                                    const size_t truncate_pos);
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `paths`

```

  /* remove trailing spaces and periods if not allowing paths */
  if(!(flags & SANITIZE_ALLOW_PATH) && len) {
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `performed`

```
   * Note: VT mode flag can be set on any version of Windows, but VT
   * processing only performed on Win10 >= version 1709 (OS build 16299)
   * Cre...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `performs`

```
the filename. Filenames suffixed by an alternate data stream cannot be
truncated. This performs a dry run, nothing is modified.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `periods`

```

  /* remove trailing spaces and periods if not allowing paths */
  if(!(flags & SANITIZE_ALLOW_PATH) && len) {
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `platform`

```
/*
 * Function to find CACert bundle on a Win32 platform using SearchPath.
 * (SearchPath is already declared via inclusions done in setup header file...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `plus`

```
          else {
            memcpy(d, "plus", 4);
            d += 3;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `pointer`

```

    /* if fname was just modified then the basename pointer must be updated */
    if(p == fname)
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `points`

```

Success: (SANITIZE_ERR_OK) *sanitized points to a sanitized copy of file_name.
Failure: (!= SANITIZE_ERR_OK) *sanitized is NULL.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `port`

```
/* The functions msdosify, rename_if_dos_device_name and __crt0_glob_function
 * were taken with modification from the DJGPP port of tar 1.12. They us...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `portion`

```

  /* This is the legacy portion from rename_if_dos_device_name that checks for
     reserved device names. It only works on MSDOS. On Windows XP the ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `pos`

```
static SANITIZEcode truncate_dryrun(const char *path,
                                    const size_t truncate_pos);
#ifdef MSDOS
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `prefix`

```
Without this flag a reserved device name is renamed (COM1 => _COM1) unless it
is in a UNC prefixed path.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `prefixed`

```
Without this flag a reserved device name is renamed (COM1 => _COM1) unless it
is in a UNC prefixed path.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `previous`

```
          if(dot_idx < 5) { /* 5 is a heuristic ad-hoc'ery */
            d[dot_idx - idx] = '_'; /* replace previous dot */
            *d = '.';
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `processing`

```
   * Note: VT mode flag can be set on any version of Windows, but VT
   * processing only performed on Win10 >= version 1709 (OS build 16299)
   * Cre...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `program`

```
/*
 * Disable program default argument globbing. We do it on our own.
 */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `prototype`

```
#elif defined(__DJGPP__)
#  include <fcntl.h>                /* _use_lfn(f) prototype */
#endif
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `ptr`

```
    TCHAR buf[PATH_MAX];
    TCHAR *ptr = NULL;

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `purposely`

```

Warning: This is an MSDOS legacy function and was purposely written in a way
that some path information may pass through. For example drive letter na...
```

[↑ Back to docs](tool_doswin_c_docs.md)


## Q

### `QueryPerformanceFrequency`

```

  QueryPerformanceFrequency(&tool_freq);

```

[↑ Back to docs](tool_doswin_c_docs.md)


## R

### `Rename`

```
/*
Rename file_name if it is a reserved dos device name.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Returns`

```

Returns
SANITIZE_ERR_OK: Good -- 'path' can be truncated
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `range`

```
Bad truncate_pos 7:     C:\foo\     =>  C:\foo\
Error truncate_pos 7:   C:\foo      =>  (pos out of range)
Bad truncate_pos 1:     C:\foo\     =>  C
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `registry`

```
 *
 * For WinXP and later search order actually depends on registry value:
 * HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\SafeProcessSearchM...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `regular`

```
     check errors with EINVAL if the device name is reserved. On Windows
     Vista/7/8 it sets mode S_IFREG (regular file or device). According to
  ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `remove`

```

  /* remove trailing spaces and periods if not allowing paths */
  if(!(flags & SANITIZE_ALLOW_PATH) && len) {
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `rename`

```
#endif
static SANITIZEcode rename_if_reserved_dos_device_name(char **const sanitized,
                                                       const cha...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `rename_if_dos_device_name`

```

/* The functions msdosify, rename_if_dos_device_name and __crt0_glob_function
 * were taken with modification from the DJGPP port of tar 1.12. They u...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `rename_if_reserved_dos_device_name`

```
#endif
static SANITIZEcode rename_if_reserved_dos_device_name(char **const sanitized,
                                                       const cha...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `renamed`

```
SANITIZE_ALLOW_RESERVED:   Allow reserved device names.
Without this flag a reserved device name is renamed (COM1 => _COM1) unless it
is in a UNC pref...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `replace`

```

All banned characters are replaced by underscores, for example:
f?*foo => f__foo
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `replaced`

```

All banned characters are replaced by underscores, for example:
f?*foo => f__foo
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `requirements`

```
  if(*s) {
    /* dos_name is truncated, check that truncation requirements are met,
       specifically truncating a filename suffixed by an alternat...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `res_len`

```

    DWORD res_len;
    TCHAR buf[PATH_MAX];
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `reserved`

```
#endif
static SANITIZEcode rename_if_reserved_dos_device_name(char **const sanitized,
                                                       const cha...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `restore`

```
#ifndef CURL_WINDOWS_APP
/* The terminal settings to restore on exit */
static struct TerminalSettings {
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `restore_terminal`

```

static void restore_terminal(void)
{
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `retrieve`

```
  /* We could have a file whose name is a device on MS-DOS. Trying to
   * retrieve such a file would fail at best and wedge us at worst. We need
   *...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `return`

```
  if(!sanitized)
    return SANITIZE_ERR_BAD_ARGUMENT;

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `routine`

```
  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
  if(curlx_verify_wi...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `run`

```
#ifndef UNITTESTS
static SANITIZEcode truncate_dryrun(const char *path,
                                    const size_t truncate_pos);
```

[↑ Back to docs](tool_doswin_c_docs.md)


## S

### `SANITIZE_ALLOW_COLONS`

```
-----
SANITIZE_ALLOW_COLONS:     Allow colons.
Without this flag colons are sanitized.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `SANITIZE_ALLOW_PATH`

```
f:\foo:bar => f__foo_bar
f:\foo:bar => f:\foo:bar   (flag SANITIZE_ALLOW_PATH)

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `SANITIZE_ALLOW_RESERVED`

```

SANITIZE_ALLOW_RESERVED:   Allow reserved device names.
Without this flag a reserved device name is renamed (COM1 => _COM1) unless it
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `SANITIZE_ALLOW_TRUNCATE`

```

SANITIZE_ALLOW_TRUNCATE:   Allow truncating a long filename.
Without this flag if the sanitized filename or path will be too long an error
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `SANITIZE_ERR_BAD_ARGUMENT`

```
  if(!sanitized)
    return SANITIZE_ERR_BAD_ARGUMENT;

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `SANITIZE_ERR_INVALID_PATH`

```
       truncate_dryrun(file_name, max_sanitized_len))
      return SANITIZE_ERR_INVALID_PATH;

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `SANITIZE_ERR_OK`

```

Success: (SANITIZE_ERR_OK) *sanitized points to a sanitized copy of file_name.
Failure: (!= SANITIZE_ERR_OK) *sanitized is NULL.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `SANITIZE_ERR_OUT_OF_MEMORY`

```
  if(!target)
    return SANITIZE_ERR_OUT_OF_MEMORY;

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `SANITIZEcode`

```
#ifndef UNITTESTS
static SANITIZEcode truncate_dryrun(const char *path,
                                    const size_t truncate_pos);
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `SSL`

```
#else
  /* Search and set cert file only if libcurl supports SSL.
   *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `STD_OUTPUT_HANDLE`

```
{
  TerminalSettings.hStdOut = GetStdHandle(STD_OUTPUT_HANDLE);

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `SYSTEM`

```
 * For WinXP and later search order actually depends on registry value:
 * HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\SafeProcessSearchMode...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `S_IFCHR`

```
#ifndef S_ISCHR
#  ifdef S_IFCHR
#    define S_ISCHR(m) (((m) & S_IFMT) == S_IFCHR)
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `S_IFMT`

```
#  ifdef S_IFCHR
#    define S_ISCHR(m) (((m) & S_IFMT) == S_IFCHR)
#  else
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `S_IFREG`

```
     check errors with EINVAL if the device name is reserved. On Windows
     Vista/7/8 it sets mode S_IFREG (regular file or device). According to
  ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `S_ISCHR`

```

#ifndef S_ISCHR
#  ifdef S_IFCHR
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `SafeProcessSearchMode`

```
 * For WinXP and later search order actually depends on registry value:
 * HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\SafeProcessSearchMode...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Sanitize`

```
/*
Sanitize a file or path name.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Schannel`

```
   *
   * If Schannel is the selected SSL backend then these locations are
   * ignored. We allow setting CA location for schannel only when explicitl...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Search`

```
/*
 * Function to find CACert bundle on a Win32 platform using SearchPath.
 * (SearchPath is already declared via inclusions done in setup header file...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `SearchPath`

```
/*
 * Function to find CACert bundle on a Win32 platform using SearchPath.
 * (SearchPath is already declared via inclusions done in setup header file...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Session`

```
 * For WinXP and later search order actually depends on registry value:
 * HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\SafeProcessSearchMode...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `SetConsoleCtrlHandler`

```
    (void)InterlockedExchange(&TerminalSettings.valid, (LONG)TRUE);
    if(SetConsoleCtrlHandler(signal_handler, TRUE)) {
      if(SetConsoleMode(Term...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `SetConsoleMode`

```
  if(InterlockedExchange(&TerminalSettings.valid, (LONG)FALSE))
    SetConsoleMode(TerminalSettings.hStdOut, TerminalSettings.dwOutputMode);
}
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Skip`

```
  if((flags & SANITIZE_ALLOW_PATH) && !strncmp(target, "\\\\?\\", 4))
    /* Skip the literal path prefix \\?\ */
    p = target + 4;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Success`

```

Success: (SANITIZE_ERR_OK) *sanitized points to a sanitized copy of file_name.
Failure: (!= SANITIZE_ERR_OK) *sanitized is NULL.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Support`

```

  /* Support for Windows 9X VFAT systems, when available. */
  if(_use_lfn(file_name)) {
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `System`

```
 *  2. current working directory
 *  3. Windows System directory (e.g. C:\Windows\System32)
 *  4. Windows Directory (e.g. C:\Windows)
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `System32`

```
 *  2. current working directory
 *  3. Windows System directory (e.g. C:\Windows\System32)
 *  4. Windows Directory (e.g. C:\Windows)
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `same`

```
  else
    /* The maximum length of a filename. FILENAME_MAX is often the same as
       PATH_MAX, in other words it is 260 and does not discount the ...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `sanitization`

```
/*
Extra sanitization MSDOS for file_name.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `sanitize_file_name`

```
*/
SANITIZEcode sanitize_file_name(char **const sanitized, const char *file_name,
                                int flags)
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `sanitized`

```
#ifdef MSDOS
static SANITIZEcode msdosify(char **const sanitized, const char *file_name,
                             int flags);
```

[↑ Back to docs](tool_doswin_c_docs.md)


## T

### `TCHAR`

```
                         curl_sslbackend backend,
                         const TCHAR *bundle_file)
{
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `TEXT`

```

    buf[0] = TEXT('\0');

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `TH32CS_SNAPMODULE`

```
  do {
    hnd = CreateToolhelp32Snapshot(TH32CS_SNAPMODULE, 0);
  } while(hnd == INVALID_HANDLE_VALUE && GetLastError() == ERROR_BAD_LENGTH);
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `TRUE`

```
       before the handler was installed. */
    (void)InterlockedExchange(&TerminalSettings.valid, (LONG)TRUE);
    if(SetConsoleCtrlHandler(signal_ha...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Terminal`

```
/* The terminal settings to restore on exit */
static struct TerminalSettings {
  HANDLE hStdOut;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `TerminalSettings`

```
/* The terminal settings to restore on exit */
static struct TerminalSettings {
  HANDLE hStdOut;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Test`

```
/*
Test if truncating a path to a file will leave at least a single character in
the filename. Filenames suffixed by an alternate data stream cannot b...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `They`

```
/* The functions msdosify, rename_if_dos_device_name and __crt0_glob_function
 * were taken with modification from the DJGPP port of tar 1.12. They us...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Trying`

```
{
  /* We could have a file whose name is a device on MS-DOS. Trying to
   * retrieve such a file would fail at best and wedge us at worst. We need
```

[↑ Back to docs](tool_doswin_c_docs.md)


## U

### `UNC`

```
Without this flag a reserved device name is renamed (COM1 => _COM1) unless it
is in a UNC prefixed path.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `UNICODE`

```

#ifdef UNICODE
    /* sizeof(mod.szExePath) is the max total bytes of wchars. the max total
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `UNITTESTS`

```

#ifndef UNITTESTS
static SANITIZEcode truncate_dryrun(const char *path,
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Update`

```
   * processing only performed on Win10 >= version 1709 (OS build 16299)
   * Creator's Update. Also, ANSI bold on/off supported since then.
   */
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Use`

```
 * (SearchPath is already declared via inclusions done in setup header file)
 * (Use the ASCII version instead of the unicode one!)
 * The order of th...
```

[↑ Back to docs](tool_doswin_c_docs.md)


## V

### `VERSION_GREATER_THAN_EQUAL`

```
     !curlx_verify_windows_version(10, 0, 16299, PLATFORM_WINNT,
                                   VERSION_GREATER_THAN_EQUAL))
    return;
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `VFAT`

```

  /* Support for Windows 9X VFAT systems, when available. */
  if(_use_lfn(file_name)) {
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Virtual`

```
  /*
   * Enable VT (Virtual Terminal) output.
   * Note: VT mode flag can be set on any version of Windows, but VT
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Vista`

```
     check errors with EINVAL if the device name is reserved. On Windows
     Vista/7/8 it sets mode S_IFREG (regular file or device). According to
  ...
```

[↑ Back to docs](tool_doswin_c_docs.md)


## W

### `W95`

```
  static const char illegal_chars_dos[] = ".+, ;=[]" /* illegal in DOS */
    "|<>/\\\":?*"; /* illegal in DOS & W95 */
  static const char *illegal_c...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `WINAPI`

```
 */
static BOOL WINAPI signal_handler(DWORD type)
{
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Warning`

```

Warning: This is an MSDOS legacy function and was purposely written in a way
that some path information may pass through. For example drive letter na...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `WideCharToMultiByte`

```
    char buffer[sizeof(mod.szExePath) * 2];
    if(!WideCharToMultiByte(CP_ACP, 0, mod.szExePath, -1,
                            buffer, sizeof(buffe...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Win10`

```
   * Note: VT mode flag can be set on any version of Windows, but VT
   * processing only performed on Win10 >= version 1709 (OS build 16299)
   * Cre...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Win32`

```
/*
 * Function to find CACert bundle on a Win32 platform using SearchPath.
 * (SearchPath is already declared via inclusions done in setup header file...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `WinXP`

```
 *
 * For WinXP and later search order actually depends on registry value:
 * HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\SafeProcessSearchM...
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Windows`

```

  /* Support for Windows 9X VFAT systems, when available. */
  if(_use_lfn(file_name)) {
```

[↑ Back to docs](tool_doswin_c_docs.md)

### `With`

```
SANITIZE_ALLOW_COLONS:     Allow colons.
Without this flag colons are sanitized.

```

[↑ Back to docs](tool_doswin_c_docs.md)

### `Without`

```
SANITIZE_ALLOW_COLONS:     Allow colons.
Without this flag colons are sanitized.

```

[↑ Back to docs](tool_doswin_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_c_docs.md)


## _

### `_use_lfn`

```
#ifdef _WIN32
#  define _use_lfn(f) (1)   /* long filenames always available */
#elif !defined(__DJGPP__) || (__DJGPP__ < 2)  /* DJGPP 2.0 has _use_lf...
```

[↑ Back to docs](tool_doswin_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
