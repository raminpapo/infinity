# Keywords Index: mkhelp.pl

**Source:** `third_party/curl/src/mkhelp.pl`
**Total Keywords:** 218

---


## A

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `ARGV`

```

if($ARGV[0] eq "-c") {
    $c=1;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `alloc_func`

```
#define BUF_SIZE 0x10000
static voidpf zalloc_func(voidpf opaque, unsigned int items, unsigned int size)
{
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `already`

```

# Yeah, I know, probably 1000 other persons already wrote a script like
# this, but I'll tell ya:
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `and`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `are`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `avail_in`

```
  z.zfree = (free_func)zfree_func;
  z.avail_in = (unsigned int)(sizeof(hugehelpgz) - headerlen);
  z.next_in = (unsigned char *)hugehelpgz + headerle...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `avail_out`

```
    while(1) {
      z.avail_out = BUF_SIZE;
      z.next_out = buf;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `available`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)


## B

### `BUF_SIZE`

```
    print <<EOF
#define BUF_SIZE 0x10000
static voidpf zalloc_func(voidpf opaque, unsigned int items, unsigned int size)
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `bin`

```
#!/usr/bin/env perl
#***************************************************************************
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `blank`

```

my $blank;
for my $n (@out) {
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `break`

```
        if(status == Z_STREAM_END)
          break;
      }
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `buf`

```
}
/* Decompress and send to stdout a gzip-compressed buffer */
void hugehelp(void)
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `buffer`

```
}
/* Decompress and send to stdout a gzip-compressed buffer */
void hugehelp(void)
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `but`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `bytes`

```
     Thanks to this operation, the size of this data shrank from $gzip
     to $gzipped bytes. You can disable the use of compressed help
     texts b...
```

[↑ Back to docs](mkhelp_pl_docs.md)


## C

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `Compress`

```
    {
      require IO::Compress::Gzip;
      IO::Compress::Gzip->import();
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `calloc`

```
  (void) opaque;
  /* not a typo, keep it calloc() */
  return (voidpf) calloc(items, size);
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `can`

```
     Thanks to this operation, the size of this data shrank from $gzip
     to $gzipped bytes. You can disable the use of compressed help
     texts b...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `char`

```
#include "memdebug.h" /* keep this as LAST include */
static const unsigned char hugehelpgz[] = {
  /* This mumbo-jumbo is the huge help text compress...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `check`

```
if($c) {
    # If compression requested, check that the Gzip module is available
    # or else disable compression
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `chomp`

```
for my $n (@out) {
    chomp $n;
    $n =~ s/\\/\\\\/g;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `compressed`

```
static const unsigned char hugehelpgz[] = {
  /* This mumbo-jumbo is the huge help text compressed with gzip.
     Thanks to this operation, the size ...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `compression`

```
if($c) {
    # If compression requested, check that the Gzip module is available
    # or else disable compression
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `const`

```
#include "memdebug.h" /* keep this as LAST include */
static const unsigned char hugehelpgz[] = {
  /* This mumbo-jumbo is the huge help text compress...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `content`

```
{
    my $content = join("", @out);
    my $gzippedContent;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `copies`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `copy`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `copyright`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `curlman`

```
    print <<HEAD
static const char * const curlman[] = {
HEAD
```

[↑ Back to docs](mkhelp_pl_docs.md)


## D

### `DON`

```

# THEY DON'T FIT ME :-)

```

[↑ Back to docs](mkhelp_pl_docs.md)

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `Decompress`

```
}
/* Decompress and send to stdout a gzip-compressed buffer */
void hugehelp(void)
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `data`

```
  /* This mumbo-jumbo is the huge help text compressed with gzip.
     Thanks to this operation, the size of this data shrank from $gzip
     to $gzip...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `define`

```
    print <<EOF
#define BUF_SIZE 0x10000
static voidpf zalloc_func(voidpf opaque, unsigned int items, unsigned int size)
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `die`

```
    IO::Compress::Gzip::gzip(
        \$content, \$gzippedContent, Level => 9, TextFlag => 1, Time=>0) or die "gzip failed:";
    $gzip = length($cont...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `disable`

```
    # If compression requested, check that the Gzip module is available
    # or else disable compression
    $c = eval
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `distribute`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `distributed`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `distribution`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `docs`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)


## E

### `ENDLINE`

```

print <<ENDLINE
  NULL
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `EOF`

```

    print <<EOF
#define BUF_SIZE 0x10000
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `EVER`

```
/*
 * NEVER EVER edit this manually, fix the mkhelp.pl script instead!
 */
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `Error`

```
      else
        break;    /* Error */
    }
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `edit`

```
/*
 * NEVER EVER edit this manually, fix the mkhelp.pl script instead!
 */
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `either`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `else`

```
    # If compression requested, check that the Gzip module is available
    # or else disable compression
    $c = eval
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `endif`

```
    print <<FOOT
#endif /* USE_MANUAL */
FOOT
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `env`

```
#!/usr/bin/env perl
#***************************************************************************
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `eval`

```
    # or else disable compression
    $c = eval
    {
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `exit`

```
foot();
exit;
}
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `express`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)


## F

### `FIT`

```

# THEY DON'T FIT ME :-)

```

[↑ Back to docs](mkhelp_pl_docs.md)

### `FOOT`

```
sub foot {
    print <<FOOT
#endif /* USE_MANUAL */
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `failed`

```
    IO::Compress::Gzip::gzip(
        \$content, \$gzippedContent, Level => 9, TextFlag => 1, Time=>0) or die "gzip failed:";
    $gzip = length($cont...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `fix`

```
/*
 * NEVER EVER edit this manually, fix the mkhelp.pl script instead!
 */
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `foot`

```
    ;
foot();
exit;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `for`

```
    print " ";
    for(split(//, $gzippedContent)) {
        my $num=ord($_);
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `free`

```
}
static void zfree_func(voidpf opaque, voidpf ptr)
{
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `free_func`

```
}
static void zfree_func(voidpf opaque, voidpf ptr)
{
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `from`

```
  /* This mumbo-jumbo is the huge help text compressed with gzip.
     Thanks to this operation, the size of this data shrank from $gzip
     to $gzip...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `furnished`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `fwrite`

```
      if(status == Z_OK || status == Z_STREAM_END) {
        fwrite(buf, BUF_SIZE - z.avail_out, 1, stdout);
        if(status == Z_STREAM_END)
```

[↑ Back to docs](mkhelp_pl_docs.md)


## G

### `Get`

```

# Get readme file as parameter:

```

[↑ Back to docs](mkhelp_pl_docs.md)

### `Gzip`

```
if($c) {
    # If compression requested, check that the Gzip module is available
    # or else disable compression
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `gzip`

```
    my $content = join("", @out);
    my $gzippedContent;
    IO::Compress::Gzip::gzip(
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `gzipped`

```
    my $content = join("", @out);
    my $gzippedContent;
    IO::Compress::Gzip::gzip(
```

[↑ Back to docs](mkhelp_pl_docs.md)


## H

### `HEAD`

```

print <<HEAD
/*
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `have`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `haxx`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `headerlen`

```
  unsigned char *buf;
  int status, headerlen;
  z_stream z;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `help`

```
/*
 * NEVER EVER edit this manually, fix the mkhelp.pl script instead!
 */
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `html`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `https`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `huge`

```
#ifdef USE_MANUAL
#include "tool_hugehelp.h"
HEAD
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `hugehelp`

```
#ifdef USE_MANUAL
#include "tool_hugehelp.h"
HEAD
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `hugehelpgz`

```
#include "memdebug.h" /* keep this as LAST include */
static const unsigned char hugehelpgz[] = {
  /* This mumbo-jumbo is the huge help text compress...
```

[↑ Back to docs](mkhelp_pl_docs.md)


## I

### `Identifier`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `ifdef`

```
 */
#ifdef USE_MANUAL
#include "tool_hugehelp.h"
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `implied`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `import`

```
      require IO::Compress::Gzip;
      IO::Compress::Gzip->import();
      1;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `include`

```
#ifdef USE_MANUAL
#include "tool_hugehelp.h"
HEAD
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `inflate`

```

  if(inflateInit2(&z, -MAX_WBITS) != Z_OK)
    return;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `instead`

```
/*
 * NEVER EVER edit this manually, fix the mkhelp.pl script instead!
 */
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `int`

```

print <<HEAD
/*
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `items`

```
#define BUF_SIZE 0x10000
static voidpf zalloc_func(voidpf opaque, unsigned int items, unsigned int size)
{
```

[↑ Back to docs](mkhelp_pl_docs.md)


## J

### `join`

```
{
    my $content = join("", @out);
    my $gzippedContent;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `jumbo`

```
static const unsigned char hugehelpgz[] = {
  /* This mumbo-jumbo is the huge help text compressed with gzip.
     Thanks to this operation, the size ...
```

[↑ Back to docs](mkhelp_pl_docs.md)


## K

### `KIND`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `keep`

```
#include <zlib.h>
#include "memdebug.h" /* keep this as LAST include */
static const unsigned char hugehelpgz[] = {
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `know`

```

# Yeah, I know, probably 1000 other persons already wrote a script like
# this, but I'll tell ya:
```

[↑ Back to docs](mkhelp_pl_docs.md)


## L

### `LAST`

```
#include <zlib.h>
#include "memdebug.h" /* keep this as LAST include */
static const unsigned char hugehelpgz[] = {
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `Level`

```
    IO::Compress::Gzip::gzip(
        \$content, \$gzippedContent, Level => 9, TextFlag => 1, Time=>0) or die "gzip failed:";
    $gzip = length($cont...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `length`

```
        \$content, \$gzippedContent, Level => 9, TextFlag => 1, Time=>0) or die "gzip failed:";
    $gzip = length($content);
    $gzipped = length($g...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `like`

```

# Yeah, I know, probably 1000 other persons already wrote a script like
# this, but I'll tell ya:
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `line`

```
while (<STDIN>) {
    my $line = $_;
    push @out, $line;
```

[↑ Back to docs](mkhelp_pl_docs.md)


## M

### `MAX_WBITS`

```

  if(inflateInit2(&z, -MAX_WBITS) != Z_OK)
    return;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `Make`

```

  /* Make sure no gzip options are set */
  if(hugehelpgz[3] & 0xfe)
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `malloc`

```

  buf = malloc(BUF_SIZE);
  if(buf) {
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `manually`

```
/*
 * NEVER EVER edit this manually, fix the mkhelp.pl script instead!
 */
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `may`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `memdebug`

```
#include <zlib.h>
#include "memdebug.h" /* keep this as LAST include */
static const unsigned char hugehelpgz[] = {
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `memset`

```
  headerlen = 10;
  memset(&z, 0, sizeof(z_stream));
  z.zalloc = (alloc_func)zalloc_func;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `merge`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `mkhelp`

```
/*
 * NEVER EVER edit this manually, fix the mkhelp.pl script instead!
 */
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `module`

```
if($c) {
    # If compression requested, check that the Gzip module is available
    # or else disable compression
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `mumbo`

```
static const unsigned char hugehelpgz[] = {
  /* This mumbo-jumbo is the huge help text compressed with gzip.
     Thanks to this operation, the size ...
```

[↑ Back to docs](mkhelp_pl_docs.md)


## N

### `NEVER`

```
/*
 * NEVER EVER edit this manually, fix the mkhelp.pl script instead!
 */
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `NOT`

```
     to $gzipped bytes. You can disable the use of compressed help
     texts by NOT passing -c to the mkhelp.pl tool. */
HEAD
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `NULL`

```
print <<ENDLINE
  NULL
};
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `next_in`

```
  z.avail_in = (unsigned int)(sizeof(hugehelpgz) - headerlen);
  z.next_in = (unsigned char *)hugehelpgz + headerlen;

```

[↑ Back to docs](mkhelp_pl_docs.md)

### `next_out`

```
      z.avail_out = BUF_SIZE;
      z.next_out = buf;
      status = inflate(&z, Z_SYNC_FLUSH);
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `not`

```
    };
    print STDERR "Warning: compression requested but Gzip is not available\n" if (!$c)
}
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `num`

```
    for(split(//, $gzippedContent)) {
        my $num=ord($_);
        printf(" 0x%02x,", 0+$num);
```

[↑ Back to docs](mkhelp_pl_docs.md)


## O

### `olen`

```

my $olen=0;
while (<STDIN>) {
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `opaque`

```
#define BUF_SIZE 0x10000
static voidpf zalloc_func(voidpf opaque, unsigned int items, unsigned int size)
{
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `operation`

```
  /* This mumbo-jumbo is the huge help text compressed with gzip.
     Thanks to this operation, the size of this data shrank from $gzip
     to $gzip...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `opt`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `options`

```

  /* Make sure no gzip options are set */
  if(hugehelpgz[3] & 0xfe)
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `ord`

```
    for(split(//, $gzippedContent)) {
        my $num=ord($_);
        printf(" 0x%02x,", 0+$num);
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `other`

```

# Yeah, I know, probably 1000 other persons already wrote a script like
# this, but I'll tell ya:
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `out`

```

push @out, "          _   _ ____  _\n";
push @out, "      ___| | | |  _ \\| |\n";
```

[↑ Back to docs](mkhelp_pl_docs.md)


## P

### `Project`

```
#                                  _   _ ____  _
#  Project                     ___| | | |  _ \| |
#                             / __| | | | |_) | |
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `parameter`

```

# Get readme file as parameter:

```

[↑ Back to docs](mkhelp_pl_docs.md)

### `part`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `passing`

```
     to $gzipped bytes. You can disable the use of compressed help
     texts by NOT passing -c to the mkhelp.pl tool. */
HEAD
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `perl`

```
#!/usr/bin/env perl
#***************************************************************************
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `permit`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `persons`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `print`

```

print <<HEAD
/*
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `printf`

```
        my $num=ord($_);
        printf(" 0x%02x,", 0+$num);
        if(!(++$c % 12)) {
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `probably`

```

# Yeah, I know, probably 1000 other persons already wrote a script like
# this, but I'll tell ya:
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `ptr`

```
}
static void zfree_func(voidpf opaque, voidpf ptr)
{
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `publish`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `push`

```

push @out, "          _   _ ____  _\n";
push @out, "      ___| | | |  _ \\| |\n";
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `puts`

```
  while(curlman[i])
    puts(curlman[i++]);
}
```

[↑ Back to docs](mkhelp_pl_docs.md)


## R

### `readme`

```

# Get readme file as parameter:

```

[↑ Back to docs](mkhelp_pl_docs.md)

### `received`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `requested`

```
if($c) {
    # If compression requested, check that the Gzip module is available
    # or else disable compression
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `require`

```
    {
      require IO::Compress::Gzip;
      IO::Compress::Gzip->import();
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `return`

```
  /* not a typo, keep it calloc() */
  return (voidpf) calloc(items, size);
}
```

[↑ Back to docs](mkhelp_pl_docs.md)


## S

### `SPDX`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `STDERR`

```
    };
    print STDERR "Warning: compression requested but Gzip is not available\n" if (!$c)
}
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `STDIN`

```
my $olen=0;
while (<STDIN>) {
    my $line = $_;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `Software`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `Stenberg`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `script`

```

# Yeah, I know, probably 1000 other persons already wrote a script like
# this, but I'll tell ya:
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `sell`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `send`

```
}
/* Decompress and send to stdout a gzip-compressed buffer */
void hugehelp(void)
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `set`

```

  /* Make sure no gzip options are set */
  if(hugehelpgz[3] & 0xfe)
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `shift`

```
    $c=1;
    shift @ARGV;
}
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `should`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `shrank`

```
  /* This mumbo-jumbo is the huge help text compressed with gzip.
     Thanks to this operation, the size of this data shrank from $gzip
     to $gzip...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `size`

```
  /* This mumbo-jumbo is the huge help text compressed with gzip.
     Thanks to this operation, the size of this data shrank from $gzip
     to $gzip...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `sizeof`

```
  headerlen = 10;
  memset(&z, 0, sizeof(z_stream));
  z.zalloc = (alloc_func)zalloc_func;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `split`

```
    print " ";
    for(split(//, $gzippedContent)) {
        my $num=ord($_);
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `static`

```
#include "memdebug.h" /* keep this as LAST include */
static const unsigned char hugehelpgz[] = {
  /* This mumbo-jumbo is the huge help text compress...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `status`

```
  unsigned char *buf;
  int status, headerlen;
  z_stream z;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `stdout`

```
}
/* Decompress and send to stdout a gzip-compressed buffer */
void hugehelp(void)
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `sub`

```

sub foot {
    print <<FOOT
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `sure`

```

  /* Make sure no gzip options are set */
  if(hugehelpgz[3] & 0xfe)
```

[↑ Back to docs](mkhelp_pl_docs.md)


## T

### `THEY`

```

# THEY DON'T FIT ME :-)

```

[↑ Back to docs](mkhelp_pl_docs.md)

### `TextFlag`

```
    IO::Compress::Gzip::gzip(
        \$content, \$gzippedContent, Level => 9, TextFlag => 1, Time=>0) or die "gzip failed:";
    $gzip = length($cont...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `Thanks`

```
  /* This mumbo-jumbo is the huge help text compressed with gzip.
     Thanks to this operation, the size of this data shrank from $gzip
     to $gzip...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `The`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `This`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `Time`

```
    IO::Compress::Gzip::gzip(
        \$content, \$gzippedContent, Level => 9, TextFlag => 1, Time=>0) or die "gzip failed:";
    $gzip = length($cont...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `tell`

```
# Yeah, I know, probably 1000 other persons already wrote a script like
# this, but I'll tell ya:

```

[↑ Back to docs](mkhelp_pl_docs.md)

### `terms`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `text`

```
static const unsigned char hugehelpgz[] = {
  /* This mumbo-jumbo is the huge help text compressed with gzip.
     Thanks to this operation, the size ...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `texts`

```
     to $gzipped bytes. You can disable the use of compressed help
     texts by NOT passing -c to the mkhelp.pl tool. */
HEAD
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `that`

```
if($c) {
    # If compression requested, check that the Gzip module is available
    # or else disable compression
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `the`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `tool`

```
#ifdef USE_MANUAL
#include "tool_hugehelp.h"
HEAD
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `tool_hugehelp`

```
#ifdef USE_MANUAL
#include "tool_hugehelp.h"
HEAD
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `typo`

```
  (void) opaque;
  /* not a typo, keep it calloc() */
  return (voidpf) calloc(items, size);
```

[↑ Back to docs](mkhelp_pl_docs.md)


## U

### `USE_MANUAL`

```
 */
#ifdef USE_MANUAL
#include "tool_hugehelp.h"
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `unsigned`

```
#include "memdebug.h" /* keep this as LAST include */
static const unsigned char hugehelpgz[] = {
  /* This mumbo-jumbo is the huge help text compress...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `use`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `usr`

```
#!/usr/bin/env perl
#***************************************************************************
```

[↑ Back to docs](mkhelp_pl_docs.md)


## V

### `void`

```
#define BUF_SIZE 0x10000
static voidpf zalloc_func(voidpf opaque, unsigned int items, unsigned int size)
{
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `voidpf`

```
#define BUF_SIZE 0x10000
static voidpf zalloc_func(voidpf opaque, unsigned int items, unsigned int size)
{
```

[↑ Back to docs](mkhelp_pl_docs.md)


## W

### `WARRANTY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `WITHOUT`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `Warning`

```
    };
    print STDERR "Warning: compression requested but Gzip is not available\n" if (!$c)
}
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `which`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `while`

```
my $olen=0;
while (<STDIN>) {
    my $line = $_;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `whom`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `with`

```
static const unsigned char hugehelpgz[] = {
  /* This mumbo-jumbo is the huge help text compressed with gzip.
     Thanks to this operation, the size ...
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `wrote`

```

# Yeah, I know, probably 1000 other persons already wrote a script like
# this, but I'll tell ya:
```

[↑ Back to docs](mkhelp_pl_docs.md)


## Y

### `Yeah`

```

# Yeah, I know, probably 1000 other persons already wrote a script like
# this, but I'll tell ya:
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `You`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `you`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](mkhelp_pl_docs.md)


## Z

### `Z_OK`

```

  if(inflateInit2(&z, -MAX_WBITS) != Z_OK)
    return;
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `Z_STREAM_END`

```
      status = inflate(&z, Z_SYNC_FLUSH);
      if(status == Z_OK || status == Z_STREAM_END) {
        fwrite(buf, BUF_SIZE - z.avail_out, 1, stdout);
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `Z_SYNC_FLUSH`

```
      z.next_out = buf;
      status = inflate(&z, Z_SYNC_FLUSH);
      if(status == Z_OK || status == Z_STREAM_END) {
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `z_stream`

```
  int status, headerlen;
  z_stream z;

```

[↑ Back to docs](mkhelp_pl_docs.md)

### `zalloc`

```
#define BUF_SIZE 0x10000
static voidpf zalloc_func(voidpf opaque, unsigned int items, unsigned int size)
{
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `zalloc_func`

```
#define BUF_SIZE 0x10000
static voidpf zalloc_func(voidpf opaque, unsigned int items, unsigned int size)
{
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `zfree`

```
}
static void zfree_func(voidpf opaque, voidpf ptr)
{
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `zfree_func`

```
}
static void zfree_func(voidpf opaque, voidpf ptr)
{
```

[↑ Back to docs](mkhelp_pl_docs.md)

### `zlib`

```
    print <<HEAD
#include <zlib.h>
#include "memdebug.h" /* keep this as LAST include */
```

[↑ Back to docs](mkhelp_pl_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
