# Keywords Index: arpa_telnet.h

**Source:** `third_party/curl/lib/arpa_telnet.h`
**Total Keywords:** 224

---


## A

### `ABORT`

```
{
  "EOF",  "SUSP",  "ABORT", "EOR",  "SE",
  "NOP",  "DMARK", "BRK",   "IP",   "AO",
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `AHEAD`

```
{
  "BINARY",      "ECHO",           "RCP",           "SUPPRESS GO AHEAD",
  "NAME",        "STATUS",         "TIMING MARK",   "RCTE",
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `ASCII`

```
  "NAOHTD",      "NAOFFD",         "NAOVTS",        "NAOVTD",
  "NAOLFD",      "EXTEND ASCII",   "LOGOUT",        "BYTE MACRO",
  "DE TERMINAL", "SUPD...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `AUTHENTICATION`

```
  "TERM SPEED",  "LFLOW",          "LINEMODE",      "XDISPLOC",
  "OLD-ENVIRON", "AUTHENTICATION", "ENCRYPT",       "NEW-ENVIRON"
};
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `AYT`

```
  "NOP",  "DMARK", "BRK",   "IP",   "AO",
  "AYT",  "EC",    "EL",    "GA",   "SB",
  "WILL", "WONT",  "DO",    "DONT", "IAC"
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `About`

```
#define CURL_TELOPT_TTYPE   24  /* Terminal TYPE */
#define CURL_TELOPT_NAWS    31  /* Negotiate About Window Size */
#define CURL_TELOPT_XDISPLOC 35 ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Add`

```
/*
 * Telnet option defines. Add more here if in need.
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Ahead`

```
#define CURL_TELOPT_ECHO     1  /* just echo! */
#define CURL_TELOPT_SGA      3  /* Suppress Go Ahead */
#define CURL_TELOPT_EXOPL  255  /* EXtended O...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## B

### `BINARY`

```
 */
#define CURL_TELOPT_BINARY   0  /* binary 8bit data */
#define CURL_TELOPT_ECHO     1  /* just echo! */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `BRK`

```
  "EOF",  "SUSP",  "ABORT", "EOR",  "SE",
  "NOP",  "DMARK", "BRK",   "IP",   "AO",
  "AYT",  "EC",    "EL",    "GA",   "SB",
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `BYTE`

```
  "NAOHTD",      "NAOFFD",         "NAOVTS",        "NAOVTD",
  "NAOLFD",      "EXTEND ASCII",   "LOGOUT",        "BYTE MACRO",
  "DE TERMINAL", "SUPD...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `binary`

```
 */
#define CURL_TELOPT_BINARY   0  /* binary 8bit data */
#define CURL_TELOPT_ECHO     1  /* just echo! */
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_DISABLE_TELNET`

```
 ***************************************************************************/
#ifndef CURL_DISABLE_TELNET
/*
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#ifndef CURL_DISABLE_VERBOSE_STRINGS
/*
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_DM`

```
#define CURL_NOP  241 /* No OPeration */
#define CURL_DM   242 /* Data Mark */
#define CURL_GA   249 /* Go Ahead, reverse the line */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_DO`

```
#define CURL_WONT 252 /* Our side will not use this option */
#define CURL_DO   253 /* DO use this option! */
#define CURL_DONT 254 /* DON'T use this ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_DONT`

```
#define CURL_DO   253 /* DO use this option! */
#define CURL_DONT 254 /* DON'T use this option! */
#define CURL_IAC  255 /* Interpret As Command */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_GA`

```
#define CURL_DM   242 /* Data Mark */
#define CURL_GA   249 /* Go Ahead, reverse the line */
#define CURL_SB   250 /* SuBnegotiation */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_IAC`

```
#define CURL_DONT 254 /* DON'T use this option! */
#define CURL_IAC  255 /* Interpret As Command */

```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_NEW_ENV_VALUE`

```
#define CURL_NEW_ENV_VAR   0
#define CURL_NEW_ENV_VALUE 1

```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_NEW_ENV_VAR`

```
#define CURL_TELOPT_NEW_ENVIRON 39  /* NEW ENVIRONment variables */
#define CURL_NEW_ENV_VAR   0
#define CURL_NEW_ENV_VALUE 1
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_NOP`

```
#define CURL_SE   240 /* Sub negotiation End */
#define CURL_NOP  241 /* No OPeration */
#define CURL_DM   242 /* Data Mark */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_NTELOPTS`

```

#define CURL_NTELOPTS 40

```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_SB`

```
#define CURL_GA   249 /* Go Ahead, reverse the line */
#define CURL_SB   250 /* SuBnegotiation */
#define CURL_WILL 251 /* Our side WILL use this opti...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_SE`

```
#define CURL_xEOF 236 /* End Of File */
#define CURL_SE   240 /* Sub negotiation End */
#define CURL_NOP  241 /* No OPeration */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELCMD`

```

#define CURL_TELCMD_MINIMUM CURL_xEOF /* the first one */
#define CURL_TELCMD_MAXIMUM CURL_IAC  /* surprise, 255 is the last one! ;-) */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELCMD_MAXIMUM`

```
#define CURL_TELCMD_MINIMUM CURL_xEOF /* the first one */
#define CURL_TELCMD_MAXIMUM CURL_IAC  /* surprise, 255 is the last one! ;-) */

```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELCMD_MINIMUM`

```

#define CURL_TELCMD_MINIMUM CURL_xEOF /* the first one */
#define CURL_TELCMD_MAXIMUM CURL_IAC  /* surprise, 255 is the last one! ;-) */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELCMD_OK`

```

#define CURL_TELCMD_OK(x) ( ((unsigned int)(x) >= CURL_TELCMD_MINIMUM) && \
                       ((unsigned int)(x) <= CURL_TELCMD_MAXIMUM) )
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELOPT`

```
 */
#define CURL_TELOPT_BINARY   0  /* binary 8bit data */
#define CURL_TELOPT_ECHO     1  /* just echo! */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELOPT_BINARY`

```
 */
#define CURL_TELOPT_BINARY   0  /* binary 8bit data */
#define CURL_TELOPT_ECHO     1  /* just echo! */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELOPT_ECHO`

```
#define CURL_TELOPT_BINARY   0  /* binary 8bit data */
#define CURL_TELOPT_ECHO     1  /* just echo! */
#define CURL_TELOPT_SGA      3  /* Suppress Go...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELOPT_EXOPL`

```
#define CURL_TELOPT_SGA      3  /* Suppress Go Ahead */
#define CURL_TELOPT_EXOPL  255  /* EXtended OPtions List */
#define CURL_TELOPT_TTYPE   24  /*...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELOPT_MAXIMUM`

```

#define CURL_TELOPT_MAXIMUM CURL_TELOPT_NEW_ENVIRON

```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELOPT_NAWS`

```
#define CURL_TELOPT_TTYPE   24  /* Terminal TYPE */
#define CURL_TELOPT_NAWS    31  /* Negotiate About Window Size */
#define CURL_TELOPT_XDISPLOC 35 ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELOPT_NEW_ENVIRON`

```

#define CURL_TELOPT_NEW_ENVIRON 39  /* NEW ENVIRONment variables */
#define CURL_NEW_ENV_VAR   0
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELOPT_OK`

```

#define CURL_TELOPT_OK(x) ((x) <= CURL_TELOPT_MAXIMUM)

```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELOPT_SGA`

```
#define CURL_TELOPT_ECHO     1  /* just echo! */
#define CURL_TELOPT_SGA      3  /* Suppress Go Ahead */
#define CURL_TELOPT_EXOPL  255  /* EXtended O...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELOPT_TTYPE`

```
#define CURL_TELOPT_EXOPL  255  /* EXtended OPtions List */
#define CURL_TELOPT_TTYPE   24  /* Terminal TYPE */
#define CURL_TELOPT_NAWS    31  /* Neg...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELOPT_XDISPLOC`

```
#define CURL_TELOPT_NAWS    31  /* Negotiate About Window Size */
#define CURL_TELOPT_XDISPLOC 35 /* X DISPlay LOCation */

```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELQUAL_INFO`

```
#define CURL_TELQUAL_SEND 1
#define CURL_TELQUAL_INFO 2
#define CURL_TELQUAL_NAME 3
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELQUAL_IS`

```

#define CURL_TELQUAL_IS   0
#define CURL_TELQUAL_SEND 1
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELQUAL_NAME`

```
#define CURL_TELQUAL_INFO 2
#define CURL_TELQUAL_NAME 3

```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_TELQUAL_SEND`

```
#define CURL_TELQUAL_IS   0
#define CURL_TELQUAL_SEND 1
#define CURL_TELQUAL_INFO 2
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_WILL`

```
#define CURL_SB   250 /* SuBnegotiation */
#define CURL_WILL 251 /* Our side WILL use this option */
#define CURL_WONT 252 /* Our side will not use th...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_WONT`

```
#define CURL_WILL 251 /* Our side WILL use this option */
#define CURL_WONT 252 /* Our side will not use this option */
#define CURL_DO   253 /* DO us...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `CURL_xEOF`

```
 */
#define CURL_xEOF 236 /* End Of File */
#define CURL_SE   240 /* Sub negotiation End */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Command`

```
#define CURL_DONT 254 /* DON'T use this option! */
#define CURL_IAC  255 /* Interpret As Command */

```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `char`

```
 */
static const char * const telnetoptions[]=
{
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `const`

```
 */
static const char * const telnetoptions[]=
{
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## D

### `DISPlay`

```
#define CURL_TELOPT_NAWS    31  /* Negotiate About Window Size */
#define CURL_TELOPT_XDISPLOC 35 /* X DISPlay LOCation */

```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `DMARK`

```
  "EOF",  "SUSP",  "ABORT", "EOR",  "SE",
  "NOP",  "DMARK", "BRK",   "IP",   "AO",
  "AYT",  "EC",    "EL",    "GA",   "SB",
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `DON`

```
#define CURL_DO   253 /* DO use this option! */
#define CURL_DONT 254 /* DON'T use this option! */
#define CURL_IAC  255 /* Interpret As Command */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `DONT`

```
#define CURL_DO   253 /* DO use this option! */
#define CURL_DONT 254 /* DON'T use this option! */
#define CURL_IAC  255 /* Interpret As Command */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Data`

```
#define CURL_NOP  241 /* No OPeration */
#define CURL_DM   242 /* Data Mark */
#define CURL_GA   249 /* Go Ahead, reverse the line */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `data`

```
 */
#define CURL_TELOPT_BINARY   0  /* binary 8bit data */
#define CURL_TELOPT_ECHO     1  /* just echo! */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_ARPA_TELNET_H
#define HEADER_CURL_ARPA_TELNET_H
/***************************************************************************
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `defines`

```
/*
 * Telnet option defines. Add more here if in need.
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## E

### `ECHO`

```
#define CURL_TELOPT_BINARY   0  /* binary 8bit data */
#define CURL_TELOPT_ECHO     1  /* just echo! */
#define CURL_TELOPT_SGA      3  /* Suppress Go...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `ENCRYPT`

```
  "TERM SPEED",  "LFLOW",          "LINEMODE",      "XDISPLOC",
  "OLD-ENVIRON", "AUTHENTICATION", "ENCRYPT",       "NEW-ENVIRON"
};
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `END`

```
  "NAOHTD",      "NAOFFD",         "NAOVTS",        "NAOVTD",
  "NAOLFD",      "EXTEND ASCII",   "LOGOUT",        "BYTE MACRO",
  "DE TERMINAL", "SUPD...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `ENVIRON`

```

#define CURL_TELOPT_NEW_ENVIRON 39  /* NEW ENVIRONment variables */
#define CURL_NEW_ENV_VAR   0
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `ENVIRONment`

```

#define CURL_TELOPT_NEW_ENVIRON 39  /* NEW ENVIRONment variables */
#define CURL_NEW_ENV_VAR   0
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `EOF`

```
 */
#define CURL_xEOF 236 /* End Of File */
#define CURL_SE   240 /* Sub negotiation End */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `EOR`

```
{
  "EOF",  "SUSP",  "ABORT", "EOR",  "SE",
  "NOP",  "DMARK", "BRK",   "IP",   "AO",
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `EXTEND`

```
  "NAOHTD",      "NAOFFD",         "NAOVTS",        "NAOVTD",
  "NAOLFD",      "EXTEND ASCII",   "LOGOUT",        "BYTE MACRO",
  "DE TERMINAL", "SUPD...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `EXtended`

```
#define CURL_TELOPT_SGA      3  /* Suppress Go Ahead */
#define CURL_TELOPT_EXOPL  255  /* EXtended OPtions List */
#define CURL_TELOPT_TTYPE   24  /*...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `End`

```
 */
#define CURL_xEOF 236 /* End Of File */
#define CURL_SE   240 /* Sub negotiation End */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `echo`

```
#define CURL_TELOPT_BINARY   0  /* binary 8bit data */
#define CURL_TELOPT_ECHO     1  /* just echo! */
#define CURL_TELOPT_SGA      3  /* Suppress Go...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `else`

```
#define CURL_TELOPT(x)    telnetoptions[x]
#else
#define CURL_TELOPT(x)    ""
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `endif`

```
#define CURL_TELOPT(x)    ""
#endif

```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## F

### `File`

```
 */
#define CURL_xEOF 236 /* End Of File */
#define CURL_SE   240 /* Sub negotiation End */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `First`

```
/*
 * First some defines
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `first`

```

#define CURL_TELCMD_MINIMUM CURL_xEOF /* the first one */
#define CURL_TELCMD_MAXIMUM CURL_IAC  /* surprise, 255 is the last one! ;-) */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## H

### `HEADER_CURL_ARPA_TELNET_H`

```
#ifndef HEADER_CURL_ARPA_TELNET_H
#define HEADER_CURL_ARPA_TELNET_H
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `here`

```
/*
 * Telnet option defines. Add more here if in need.
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## I

### `IAC`

```
#define CURL_DONT 254 /* DON'T use this option! */
#define CURL_IAC  255 /* Interpret As Command */

```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Interpret`

```
#define CURL_DONT 254 /* DON'T use this option! */
#define CURL_IAC  255 /* Interpret As Command */

```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_ARPA_TELNET_H
#define HEADER_CURL_ARPA_TELNET_H
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `int`

```

#define CURL_TELCMD_OK(x) ( ((unsigned int)(x) >= CURL_TELCMD_MINIMUM) && \
                       ((unsigned int)(x) <= CURL_TELCMD_MAXIMUM) )
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## J

### `just`

```
#define CURL_TELOPT_BINARY   0  /* binary 8bit data */
#define CURL_TELOPT_ECHO     1  /* just echo! */
#define CURL_TELOPT_SGA      3  /* Suppress Go...
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## L

### `LFLOW`

```
  "TTYLOC",      "3270 REGIME",    "X3 PAD",        "NAWS",
  "TERM SPEED",  "LFLOW",          "LINEMODE",      "XDISPLOC",
  "OLD-ENVIRON", "AUTHENTI...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `LINEMODE`

```
  "TTYLOC",      "3270 REGIME",    "X3 PAD",        "NAWS",
  "TERM SPEED",  "LFLOW",          "LINEMODE",      "XDISPLOC",
  "OLD-ENVIRON", "AUTHENTI...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `LOCATION`

```
  "NAOLFD",      "EXTEND ASCII",   "LOGOUT",        "BYTE MACRO",
  "DE TERMINAL", "SUPDUP",         "SUPDUP OUTPUT", "SEND LOCATION",
  "TERM TYPE", ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `LOCation`

```
#define CURL_TELOPT_NAWS    31  /* Negotiate About Window Size */
#define CURL_TELOPT_XDISPLOC 35 /* X DISPlay LOCation */

```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `LOGOUT`

```
  "NAOHTD",      "NAOFFD",         "NAOVTS",        "NAOVTD",
  "NAOLFD",      "EXTEND ASCII",   "LOGOUT",        "BYTE MACRO",
  "DE TERMINAL", "SUPD...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `List`

```
#define CURL_TELOPT_SGA      3  /* Suppress Go Ahead */
#define CURL_TELOPT_EXOPL  255  /* EXtended OPtions List */
#define CURL_TELOPT_TTYPE   24  /*...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `last`

```
#define CURL_TELCMD_MINIMUM CURL_xEOF /* the first one */
#define CURL_TELCMD_MAXIMUM CURL_IAC  /* surprise, 255 is the last one! ;-) */

```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `line`

```
#define CURL_DM   242 /* Data Mark */
#define CURL_GA   249 /* Go Ahead, reverse the line */
#define CURL_SB   250 /* SuBnegotiation */
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## M

### `MACRO`

```
  "NAOHTD",      "NAOFFD",         "NAOVTS",        "NAOVTD",
  "NAOLFD",      "EXTEND ASCII",   "LOGOUT",        "BYTE MACRO",
  "DE TERMINAL", "SUPD...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `MARK`

```
  "BINARY",      "ECHO",           "RCP",           "SUPPRESS GO AHEAD",
  "NAME",        "STATUS",         "TIMING MARK",   "RCTE",
  "NAOL",        ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `MARKING`

```
  "DE TERMINAL", "SUPDUP",         "SUPDUP OUTPUT", "SEND LOCATION",
  "TERM TYPE",   "END OF RECORD",  "TACACS UID",    "OUTPUT MARKING",
  "TTYLOC",...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Mark`

```
#define CURL_NOP  241 /* No OPeration */
#define CURL_DM   242 /* Data Mark */
#define CURL_GA   249 /* Go Ahead, reverse the line */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `more`

```
/*
 * Telnet option defines. Add more here if in need.
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## N

### `NAME`

```
  "BINARY",      "ECHO",           "RCP",           "SUPPRESS GO AHEAD",
  "NAME",        "STATUS",         "TIMING MARK",   "RCTE",
  "NAOL",        ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `NAOCRD`

```
  "NAME",        "STATUS",         "TIMING MARK",   "RCTE",
  "NAOL",        "NAOP",           "NAOCRD",        "NAOHTS",
  "NAOHTD",      "NAOFFD",  ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `NAOFFD`

```
  "NAOL",        "NAOP",           "NAOCRD",        "NAOHTS",
  "NAOHTD",      "NAOFFD",         "NAOVTS",        "NAOVTD",
  "NAOLFD",      "EXTEND A...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `NAOHTD`

```
  "NAOL",        "NAOP",           "NAOCRD",        "NAOHTS",
  "NAOHTD",      "NAOFFD",         "NAOVTS",        "NAOVTD",
  "NAOLFD",      "EXTEND A...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `NAOHTS`

```
  "NAME",        "STATUS",         "TIMING MARK",   "RCTE",
  "NAOL",        "NAOP",           "NAOCRD",        "NAOHTS",
  "NAOHTD",      "NAOFFD",  ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `NAOL`

```
  "NAME",        "STATUS",         "TIMING MARK",   "RCTE",
  "NAOL",        "NAOP",           "NAOCRD",        "NAOHTS",
  "NAOHTD",      "NAOFFD",  ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `NAOLFD`

```
  "NAOHTD",      "NAOFFD",         "NAOVTS",        "NAOVTD",
  "NAOLFD",      "EXTEND ASCII",   "LOGOUT",        "BYTE MACRO",
  "DE TERMINAL", "SUPD...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `NAOP`

```
  "NAME",        "STATUS",         "TIMING MARK",   "RCTE",
  "NAOL",        "NAOP",           "NAOCRD",        "NAOHTS",
  "NAOHTD",      "NAOFFD",  ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `NAOVTD`

```
  "NAOL",        "NAOP",           "NAOCRD",        "NAOHTS",
  "NAOHTD",      "NAOFFD",         "NAOVTS",        "NAOVTD",
  "NAOLFD",      "EXTEND A...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `NAOVTS`

```
  "NAOL",        "NAOP",           "NAOCRD",        "NAOHTS",
  "NAOHTD",      "NAOFFD",         "NAOVTS",        "NAOVTD",
  "NAOLFD",      "EXTEND A...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `NAWS`

```
#define CURL_TELOPT_TTYPE   24  /* Terminal TYPE */
#define CURL_TELOPT_NAWS    31  /* Negotiate About Window Size */
#define CURL_TELOPT_XDISPLOC 35 ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `NEW`

```

#define CURL_TELOPT_NEW_ENVIRON 39  /* NEW ENVIRONment variables */
#define CURL_NEW_ENV_VAR   0
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `NOP`

```
#define CURL_SE   240 /* Sub negotiation End */
#define CURL_NOP  241 /* No OPeration */
#define CURL_DM   242 /* Data Mark */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Negotiate`

```
#define CURL_TELOPT_TTYPE   24  /* Terminal TYPE */
#define CURL_TELOPT_NAWS    31  /* Negotiate About Window Size */
#define CURL_TELOPT_XDISPLOC 35 ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `need`

```
/*
 * Telnet option defines. Add more here if in need.
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `negotiation`

```
#define CURL_xEOF 236 /* End Of File */
#define CURL_SE   240 /* Sub negotiation End */
#define CURL_NOP  241 /* No OPeration */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `not`

```
#define CURL_WILL 251 /* Our side WILL use this option */
#define CURL_WONT 252 /* Our side will not use this option */
#define CURL_DO   253 /* DO us...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `numbers`

```
/*
 * Then those numbers represented as strings:
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## O

### `OLD`

```
  "TERM SPEED",  "LFLOW",          "LINEMODE",      "XDISPLOC",
  "OLD-ENVIRON", "AUTHENTICATION", "ENCRYPT",       "NEW-ENVIRON"
};
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `OPeration`

```
#define CURL_SE   240 /* Sub negotiation End */
#define CURL_NOP  241 /* No OPeration */
#define CURL_DM   242 /* Data Mark */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `OPtions`

```
#define CURL_TELOPT_SGA      3  /* Suppress Go Ahead */
#define CURL_TELOPT_EXOPL  255  /* EXtended OPtions List */
#define CURL_TELOPT_TTYPE   24  /*...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `OUTPUT`

```
  "NAOLFD",      "EXTEND ASCII",   "LOGOUT",        "BYTE MACRO",
  "DE TERMINAL", "SUPDUP",         "SUPDUP OUTPUT", "SEND LOCATION",
  "TERM TYPE", ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Our`

```
#define CURL_SB   250 /* SuBnegotiation */
#define CURL_WILL 251 /* Our side WILL use this option */
#define CURL_WONT 252 /* Our side will not use th...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `one`

```

#define CURL_TELCMD_MINIMUM CURL_xEOF /* the first one */
#define CURL_TELCMD_MAXIMUM CURL_IAC  /* surprise, 255 is the last one! ;-) */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `option`

```
/*
 * Telnet option defines. Add more here if in need.
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `options`

```
/*
 * The telnet options represented as strings
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## P

### `PAD`

```
  "TERM TYPE",   "END OF RECORD",  "TACACS UID",    "OUTPUT MARKING",
  "TTYLOC",      "3270 REGIME",    "X3 PAD",        "NAWS",
  "TERM SPEED",  "LF...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## R

### `RCP`

```
{
  "BINARY",      "ECHO",           "RCP",           "SUPPRESS GO AHEAD",
  "NAME",        "STATUS",         "TIMING MARK",   "RCTE",
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `RCTE`

```
  "BINARY",      "ECHO",           "RCP",           "SUPPRESS GO AHEAD",
  "NAME",        "STATUS",         "TIMING MARK",   "RCTE",
  "NAOL",        ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `RECORD`

```
  "DE TERMINAL", "SUPDUP",         "SUPDUP OUTPUT", "SEND LOCATION",
  "TERM TYPE",   "END OF RECORD",  "TACACS UID",    "OUTPUT MARKING",
  "TTYLOC",...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `REGIME`

```
  "TERM TYPE",   "END OF RECORD",  "TACACS UID",    "OUTPUT MARKING",
  "TTYLOC",      "3270 REGIME",    "X3 PAD",        "NAWS",
  "TERM SPEED",  "LF...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `represented`

```
/*
 * The telnet options represented as strings
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `reverse`

```
#define CURL_DM   242 /* Data Mark */
#define CURL_GA   249 /* Go Ahead, reverse the line */
#define CURL_SB   250 /* SuBnegotiation */
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## S

### `SEND`

```
  "NAOLFD",      "EXTEND ASCII",   "LOGOUT",        "BYTE MACRO",
  "DE TERMINAL", "SUPDUP",         "SUPDUP OUTPUT", "SEND LOCATION",
  "TERM TYPE", ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `SPEED`

```
  "TTYLOC",      "3270 REGIME",    "X3 PAD",        "NAWS",
  "TERM SPEED",  "LFLOW",          "LINEMODE",      "XDISPLOC",
  "OLD-ENVIRON", "AUTHENTI...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `STATUS`

```
  "BINARY",      "ECHO",           "RCP",           "SUPPRESS GO AHEAD",
  "NAME",        "STATUS",         "TIMING MARK",   "RCTE",
  "NAOL",        ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `SUPDUP`

```
  "NAOLFD",      "EXTEND ASCII",   "LOGOUT",        "BYTE MACRO",
  "DE TERMINAL", "SUPDUP",         "SUPDUP OUTPUT", "SEND LOCATION",
  "TERM TYPE", ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `SUPPRESS`

```
{
  "BINARY",      "ECHO",           "RCP",           "SUPPRESS GO AHEAD",
  "NAME",        "STATUS",         "TIMING MARK",   "RCTE",
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `SUSP`

```
{
  "EOF",  "SUSP",  "ABORT", "EOR",  "SE",
  "NOP",  "DMARK", "BRK",   "IP",   "AO",
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Size`

```
#define CURL_TELOPT_TTYPE   24  /* Terminal TYPE */
#define CURL_TELOPT_NAWS    31  /* Negotiate About Window Size */
#define CURL_TELOPT_XDISPLOC 35 ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `SuBnegotiation`

```
#define CURL_GA   249 /* Go Ahead, reverse the line */
#define CURL_SB   250 /* SuBnegotiation */
#define CURL_WILL 251 /* Our side WILL use this opti...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Sub`

```
#define CURL_xEOF 236 /* End Of File */
#define CURL_SE   240 /* Sub negotiation End */
#define CURL_NOP  241 /* No OPeration */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Suppress`

```
#define CURL_TELOPT_ECHO     1  /* just echo! */
#define CURL_TELOPT_SGA      3  /* Suppress Go Ahead */
#define CURL_TELOPT_EXOPL  255  /* EXtended O...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `side`

```
#define CURL_SB   250 /* SuBnegotiation */
#define CURL_WILL 251 /* Our side WILL use this option */
#define CURL_WONT 252 /* Our side will not use th...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `some`

```
/*
 * First some defines
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `static`

```
 */
static const char * const telnetoptions[]=
{
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `strings`

```
/*
 * The telnet options represented as strings
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `surprise`

```
#define CURL_TELCMD_MINIMUM CURL_xEOF /* the first one */
#define CURL_TELCMD_MAXIMUM CURL_IAC  /* surprise, 255 is the last one! ;-) */

```

[↑ Back to docs](arpa_telnet_h_docs.md)


## T

### `TACACS`

```
  "DE TERMINAL", "SUPDUP",         "SUPDUP OUTPUT", "SEND LOCATION",
  "TERM TYPE",   "END OF RECORD",  "TACACS UID",    "OUTPUT MARKING",
  "TTYLOC",...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `TERM`

```
  "NAOLFD",      "EXTEND ASCII",   "LOGOUT",        "BYTE MACRO",
  "DE TERMINAL", "SUPDUP",         "SUPDUP OUTPUT", "SEND LOCATION",
  "TERM TYPE", ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `TERMINAL`

```
  "NAOLFD",      "EXTEND ASCII",   "LOGOUT",        "BYTE MACRO",
  "DE TERMINAL", "SUPDUP",         "SUPDUP OUTPUT", "SEND LOCATION",
  "TERM TYPE", ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `TIMING`

```
  "BINARY",      "ECHO",           "RCP",           "SUPPRESS GO AHEAD",
  "NAME",        "STATUS",         "TIMING MARK",   "RCTE",
  "NAOL",        ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `TTYLOC`

```
  "TERM TYPE",   "END OF RECORD",  "TACACS UID",    "OUTPUT MARKING",
  "TTYLOC",      "3270 REGIME",    "X3 PAD",        "NAWS",
  "TERM SPEED",  "LF...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `TYPE`

```
#define CURL_TELOPT_EXOPL  255  /* EXtended OPtions List */
#define CURL_TELOPT_TTYPE   24  /* Terminal TYPE */
#define CURL_TELOPT_NAWS    31  /* Neg...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Telnet`

```
/*
 * Telnet option defines. Add more here if in need.
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Terminal`

```
#define CURL_TELOPT_EXOPL  255  /* EXtended OPtions List */
#define CURL_TELOPT_TTYPE   24  /* Terminal TYPE */
#define CURL_TELOPT_NAWS    31  /* Neg...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Then`

```
/*
 * Then those numbers represented as strings:
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `telnet`

```
/*
 * The telnet options represented as strings
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `telnetcmds`

```
 */
static const char * const telnetcmds[]=
{
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `telnetoptions`

```
 */
static const char * const telnetoptions[]=
{
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `those`

```
/*
 * Then those numbers represented as strings:
 */
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## U

### `UID`

```
  "DE TERMINAL", "SUPDUP",         "SUPDUP OUTPUT", "SEND LOCATION",
  "TERM TYPE",   "END OF RECORD",  "TACACS UID",    "OUTPUT MARKING",
  "TTYLOC",...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `unsigned`

```

#define CURL_TELCMD_OK(x) ( ((unsigned int)(x) >= CURL_TELCMD_MINIMUM) && \
                       ((unsigned int)(x) <= CURL_TELCMD_MAXIMUM) )
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## V

### `variables`

```

#define CURL_TELOPT_NEW_ENVIRON 39  /* NEW ENVIRONment variables */
#define CURL_NEW_ENV_VAR   0
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `WILL`

```
#define CURL_SB   250 /* SuBnegotiation */
#define CURL_WILL 251 /* Our side WILL use this option */
#define CURL_WONT 252 /* Our side will not use th...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `WONT`

```
#define CURL_WILL 251 /* Our side WILL use this option */
#define CURL_WONT 252 /* Our side will not use this option */
#define CURL_DO   253 /* DO us...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `Window`

```
#define CURL_TELOPT_TTYPE   24  /* Terminal TYPE */
#define CURL_TELOPT_NAWS    31  /* Negotiate About Window Size */
#define CURL_TELOPT_XDISPLOC 35 ...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `will`

```
#define CURL_WILL 251 /* Our side WILL use this option */
#define CURL_WONT 252 /* Our side will not use this option */
#define CURL_DO   253 /* DO us...
```

[↑ Back to docs](arpa_telnet_h_docs.md)


## X

### `XDISPLOC`

```
#define CURL_TELOPT_NAWS    31  /* Negotiate About Window Size */
#define CURL_TELOPT_XDISPLOC 35 /* X DISPlay LOCation */

```

[↑ Back to docs](arpa_telnet_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](arpa_telnet_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](arpa_telnet_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
