# Keywords Index: formdata.c

**Source:** `third_party/curl/lib/formdata.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](formdata_c_docs.md)

### `API`

```
#include "formdata.h"
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_FORM_API)

```

[↑ Back to docs](formdata_c_docs.md)

### `AddFormInfo`

```
 *
 * AddFormInfo()
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `AddHttpPost`

```
 *
 * AddHttpPost()
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `Adds`

```
 *
 * Adds an HttpPost structure to the list, if parent_post is given becomes
 * a subpost of parent_post instead of a direct list element.
```

[↑ Back to docs](formdata_c_docs.md)

### `Always`

```

  /* Always deallocate FormInfo linked list nodes without touching node
     fields given that these have either been deallocated or are owned
```

[↑ Back to docs](formdata_c_docs.md)

### `accepted`

```
          current_form->buffer = buffer; /* store for the moment */
          current_form->value = buffer; /* make it non-NULL to be accepted
       ...
```

[↑ Back to docs](formdata_c_docs.md)

### `accordingly`

```
    /* go through the list, check for completeness and if everything is
     * alright add the HttpPost item otherwise set return_value accordingly */...
```

[↑ Back to docs](formdata_c_docs.md)

### `add`

```
 * Simple name/value pair with copied contents:
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
 * CURLFORM_COPYCONTENTS, "value", CURLFORM_...
```

[↑ Back to docs](formdata_c_docs.md)

### `advance`

```

      forms++; /* advance this to next entry */
      if(CURLFORM_END == option) {
```

[↑ Back to docs](formdata_c_docs.md)

### `after`

```
 * While you may have only one byte array for each name, multiple filenames
 * are allowed (and because of this feature CURLFORM_END is needed after
 ...
```

[↑ Back to docs](formdata_c_docs.md)

### `alignment`

```
      {
        /* this "cast increases required alignment of target type" but
           we consider it OK anyway */
```

[↑ Back to docs](formdata_c_docs.md)

### `all`

```
 *
 * Returns newly allocated HttpPost on success and NULL if malloc failed.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `allocate`

```
 *
 * Returns newly allocated HttpPost on success and NULL if malloc failed.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `allocated`

```
 *
 * Returns newly allocated HttpPost on success and NULL if malloc failed.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `allocation`

```
 * CURL_FORMADD_OK             on success
 * CURL_FORMADD_MEMORY         if the FormInfo allocation fails
 * CURL_FORMADD_OPTION_TWICE   if one option...
```

[↑ Back to docs](formdata_c_docs.md)

### `allowed`

```
 * While you may have only one byte array for each name, multiple filenames
 * are allowed (and because of this feature CURLFORM_END is needed after
 ...
```

[↑ Back to docs](formdata_c_docs.md)

### `already`

```
      /* On error, free allocated fields for nodes of the FormInfo linked
         list which are not already owned by the httppost linked list
      ...
```

[↑ Back to docs](formdata_c_docs.md)

### `alright`

```
    /* go through the list, check for completeness and if everything is
     * alright add the HttpPost item otherwise set return_value accordingly */...
```

[↑ Back to docs](formdata_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_c_docs.md)

### `anyway`

```
        /* this "cast increases required alignment of target type" but
           we consider it OK anyway */
        struct curl_slist *list = array_...
```

[↑ Back to docs](formdata_c_docs.md)

### `app`

```
 *
 * Stores a formpost parameter and builds the appropriate linked list.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `append`

```
int curl_formget(struct curl_httppost *form, void *arg,
                 curl_formget_callback append)
{
```

[↑ Back to docs](formdata_c_docs.md)

### `appropriate`

```
 *
 * Stores a formpost parameter and builds the appropriate linked list.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_c_docs.md)

### `arg`

```
     array that we got passed to us. If FALSE we are parsing the input
     va_list arguments. */
  bool array_state = FALSE;
```

[↑ Back to docs](formdata_c_docs.md)

### `argument`

```
     array that we got passed to us. If FALSE we are parsing the input
     va_list arguments. */
  bool array_state = FALSE;
```

[↑ Back to docs](formdata_c_docs.md)

### `arguments`

```
     array that we got passed to us. If FALSE we are parsing the input
     va_list arguments. */
  bool array_state = FALSE;
```

[↑ Back to docs](formdata_c_docs.md)

### `array`

```
 *
 * Has two principal functionalities: using files and byte arrays as
 * post parts. Byte arrays are either copied or just the pointer is stored
```

[↑ Back to docs](formdata_c_docs.md)

### `array_state`

```
     va_list arguments. */
  bool array_state = FALSE;

```

[↑ Back to docs](formdata_c_docs.md)

### `array_value`

```
  struct curl_forms *forms = NULL;
  char *array_value = NULL; /* value read from an array */

```

[↑ Back to docs](formdata_c_docs.md)

### `arrays`

```
 *
 * Has two principal functionalities: using files and byte arrays as
 * post parts. Byte arrays are either copied or just the pointer is stored
```

[↑ Back to docs](formdata_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `avoid`

```
  if((bufferlength > LONG_MAX) || (namelength > LONG_MAX))
    /* avoid overflow in typecasts below */
    return NULL;
```

[↑ Back to docs](formdata_c_docs.md)

### `avoided`

```
               to result as expected. This feature has been kept for backward
               compatibility: use of "-" pseudo filename should be avoid...
```

[↑ Back to docs](formdata_c_docs.md)


## B

### `Break`

```
  /*
   * Loop through all the options set. Break if we have an error to report.
   */
```

[↑ Back to docs](formdata_c_docs.md)

### `Byte`

```
 * Has two principal functionalities: using files and byte arrays as
 * post parts. Byte arrays are either copied or just the pointer is stored
 * (as...
```

[↑ Back to docs](formdata_c_docs.md)

### `backward`

```
               particular, freopen(stdin) by the caller is not guaranteed
               to result as expected. This feature has been kept for backwar...
```

[↑ Back to docs](formdata_c_docs.md)

### `bad`

```
        /* Note that there is small risk that form->name is NULL here if the
           app passed in a bad combo, so we better check for that first. ...
```

[↑ Back to docs](formdata_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](formdata_c_docs.md)

### `because`

```
 * While you may have only one byte array for each name, multiple filenames
 * are allowed (and because of this feature CURLFORM_END is needed after
 ...
```

[↑ Back to docs](formdata_c_docs.md)

### `becomes`

```
 *
 * Adds an HttpPost structure to the list, if parent_post is given becomes
 * a subpost of parent_post instead of a direct list element.
```

[↑ Back to docs](formdata_c_docs.md)

### `been`

```
  /* Always deallocate FormInfo linked list nodes without touching node
     fields given that these have either been deallocated or are owned
     no...
```

[↑ Back to docs](formdata_c_docs.md)

### `behavior`

```
         va_arg() because CURLformoption might be a smaller type than int and
         might cause compiler warnings and wrong behavior. */
      opti...
```

[↑ Back to docs](formdata_c_docs.md)

### `below`

```
  if((bufferlength > LONG_MAX) || (namelength > LONG_MAX))
    /* avoid overflow in typecasts below */
    return NULL;
```

[↑ Back to docs](formdata_c_docs.md)

### `better`

```
        /* Note that there is small risk that form->name is NULL here if the
           app passed in a bad combo, so we better check for that first. ...
```

[↑ Back to docs](formdata_c_docs.md)

### `bool`

```
     va_list arguments. */
  bool array_state = FALSE;

```

[↑ Back to docs](formdata_c_docs.md)

### `break`

```
      if(CURLFORM_END == option)
        break;
    }
```

[↑ Back to docs](formdata_c_docs.md)

### `buffer`

```
            char *value, curl_off_t contentslength,
            char *buffer, size_t bufferlength,
            char *contenttype,
```

[↑ Back to docs](formdata_c_docs.md)

### `bufferlength`

```
            char *value, curl_off_t contentslength,
            char *buffer, size_t bufferlength,
            char *contenttype,
```

[↑ Back to docs](formdata_c_docs.md)

### `builds`

```
 *
 * Stores a formpost parameter and builds the appropriate linked list.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_c_docs.md)

### `byte`

```
 *
 * Has two principal functionalities: using files and byte arrays as
 * post parts. Byte arrays are either copied or just the pointer is stored
```

[↑ Back to docs](formdata_c_docs.md)

### `bytes`

```
      if(form->name && form->namelength) {
        /* Name should not contain nul bytes. */
        size_t i;
```

[↑ Back to docs](formdata_c_docs.md)


## C

### `CONTENTTYPE`

```
 *
 * storing a filename (CONTENTTYPE is optional!):
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
```

[↑ Back to docs](formdata_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
      if(nread == CURL_READFUNC_ABORT)
        result = CURLE_ABORTED_BY_CALLBACK;
    }
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLE_OK`

```
{
  CURLcode result = CURLE_OK;
  curl_mime *form = NULL;
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!zname)
    return CURLE_OUT_OF_MEMORY;
  res = curl_mime_name(part, zname);
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLE_READ_ERROR`

```
    if(nread > sizeof(buffer) || append(arg, buffer, nread) != nread) {
      result = CURLE_READ_ERROR;
      if(nread == CURL_READFUNC_ABORT)
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_ARRAY`

```
    switch(option) {
    case CURLFORM_ARRAY:
      if(array_state)
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_BUFFER`

```

    case CURLFORM_BUFFERPTR:
      current_form->flags |= HTTPPOST_PTRBUFFER|HTTPPOST_BUFFER;
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_BUFFERLENGTH`

```

    case CURLFORM_BUFFERLENGTH:
      if(current_form->bufferlength)
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_BUFFERPTR`

```

    case CURLFORM_BUFFERPTR:
      current_form->flags |= HTTPPOST_PTRBUFFER|HTTPPOST_BUFFER;
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_CONTENTHEADER`

```
      }
    case CURLFORM_CONTENTHEADER:
      {
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_CONTENTLEN`

```

    case CURLFORM_CONTENTLEN:
      current_form->flags |= CURL_HTTPPOST_LARGE;
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_CONTENTSLENGTH`

```
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
 * CURLFORM_PTRCONTENTS, ptr, CURLFORM_CONTENTSLENGTH, 10, CURLFORM_END);
 * (if CURLFORM_CO...
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_CONTENTTYPE`

```
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
 * CURLFORM_FILE, "filename1", CURLFORM_CONTENTTYPE, "plain/text",
 * CURLFORM_END);
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_COPYCONTENTS`

```
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
 * CURLFORM_COPYCONTENTS, "value", CURLFORM_END);
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_COPYNAME`

```
 * Simple name/value pair with copied contents:
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
 * CURLFORM_COPYCONTENTS, "value", CURLFORM_...
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_END`

```
 * While you may have only one byte array for each name, multiple filenames
 * are allowed (and because of this feature CURLFORM_END is needed after
 ...
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_FILE`

```
 * are allowed (and because of this feature CURLFORM_END is needed after
 * using CURLFORM_FILE).
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_FILECONTENT`

```
      /* Get contents from a given filename */
    case CURLFORM_FILECONTENT:
      if(current_form->flags & (HTTPPOST_PTRCONTENTS|HTTPPOST_READFILE))
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_FILENAME`

```
      }
    case CURLFORM_FILENAME:
    case CURLFORM_BUFFER:
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_NAMELENGTH`

```
      break;
    case CURLFORM_NAMELENGTH:
      if(current_form->namelength)
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_PTRCONTENTS`

```
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
 * CURLFORM_PTRCONTENTS, ptr, CURLFORM_CONTENTSLENGTH, 10, CURLFORM_END);
 * (if CURLFORM_CO...
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_PTRNAME`

```
       */
    case CURLFORM_PTRNAME:
      current_form->flags |= HTTPPOST_PTRNAME; /* fall through */
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORM_STREAM`

```

    case CURLFORM_STREAM:
      current_form->flags |= HTTPPOST_CALLBACK;
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLFORMcode`

```
static
CURLFORMcode FormAdd(struct curl_httppost **httppost,
                     struct curl_httppost **last_post,
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_DISABLE_FORM_API`

```
#include "formdata.h"
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_FORM_API)

```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_DISABLE_HTTP`

```
#include "formdata.h"
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_FORM_API)

```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_FORMADD_DISABLED`

```
  (void)last_post;
  return CURL_FORMADD_DISABLED;
}
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_FORMADD_ILLEGAL_ARRAY`

```
 * CURL_FORMADD_MEMORY         if some allocation for string copying failed.
 * CURL_FORMADD_ILLEGAL_ARRAY  if an illegal option is used in an array
 ...
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_FORMADD_INCOMPLETE`

```
 * CURL_FORMADD_UNKNOWN_OPTION if an unknown option was used
 * CURL_FORMADD_INCOMPLETE     if the some FormInfo is not complete (or error)
 * CURL_FO...
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_FORMADD_MEMORY`

```
 * CURL_FORMADD_OK             on success
 * CURL_FORMADD_MEMORY         if the FormInfo allocation fails
 * CURL_FORMADD_OPTION_TWICE   if one option...
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_FORMADD_NULL`

```
 * CURL_FORMADD_OPTION_TWICE   if one option is given twice for one Form
 * CURL_FORMADD_NULL           if a null pointer was given for a char
 * CURL...
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_FORMADD_OK`

```
 * Returns:
 * CURL_FORMADD_OK             on success
 * CURL_FORMADD_MEMORY         if the FormInfo allocation fails
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_FORMADD_OPTION_TWICE`

```
 * CURL_FORMADD_MEMORY         if the FormInfo allocation fails
 * CURL_FORMADD_OPTION_TWICE   if one option is given twice for one Form
 * CURL_FORMA...
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_FORMADD_UNKNOWN_OPTION`

```
 * CURL_FORMADD_MEMORY         if the allocation of a FormInfo struct failed
 * CURL_FORMADD_UNKNOWN_OPTION if an unknown option was used
 * CURL_FORM...
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_HTTPPOST_BUFFER`

```
#define HTTPPOST_CALLBACK CURL_HTTPPOST_CALLBACK
#define HTTPPOST_BUFFER CURL_HTTPPOST_BUFFER

```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_HTTPPOST_CALLBACK`

```
#define HTTPPOST_PTRBUFFER CURL_HTTPPOST_PTRBUFFER
#define HTTPPOST_CALLBACK CURL_HTTPPOST_CALLBACK
#define HTTPPOST_BUFFER CURL_HTTPPOST_BUFFER
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_HTTPPOST_FILENAME`

```
#define HTTPPOST_PTRNAME CURL_HTTPPOST_PTRNAME
#define HTTPPOST_FILENAME CURL_HTTPPOST_FILENAME
#define HTTPPOST_PTRCONTENTS CURL_HTTPPOST_PTRCONTENTS
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_HTTPPOST_LARGE`

```
    post->userp = userp;
    post->flags = flags | CURL_HTTPPOST_LARGE;
  }
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_HTTPPOST_PTRBUFFER`

```
#define HTTPPOST_READFILE CURL_HTTPPOST_READFILE
#define HTTPPOST_PTRBUFFER CURL_HTTPPOST_PTRBUFFER
#define HTTPPOST_CALLBACK CURL_HTTPPOST_CALLBACK
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_HTTPPOST_PTRCONTENTS`

```
#define HTTPPOST_FILENAME CURL_HTTPPOST_FILENAME
#define HTTPPOST_PTRCONTENTS CURL_HTTPPOST_PTRCONTENTS
#define HTTPPOST_READFILE CURL_HTTPPOST_READFI...
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_HTTPPOST_PTRNAME`

```

#define HTTPPOST_PTRNAME CURL_HTTPPOST_PTRNAME
#define HTTPPOST_FILENAME CURL_HTTPPOST_FILENAME
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_HTTPPOST_READFILE`

```
#define HTTPPOST_PTRCONTENTS CURL_HTTPPOST_PTRCONTENTS
#define HTTPPOST_READFILE CURL_HTTPPOST_READFILE
#define HTTPPOST_PTRBUFFER CURL_HTTPPOST_PTRBU...
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_READFUNC_ABORT`

```
      result = CURLE_READ_ERROR;
      if(nread == CURL_READFUNC_ABORT)
        result = CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](formdata_c_docs.md)

### `CURL_ZERO_TERMINATED`

```
          if(!clen)
            uclen = CURL_ZERO_TERMINATED;
          else
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLcode`

```
{
  CURLcode result;
  curl_mimepart toppart;
```

[↑ Back to docs](formdata_c_docs.md)

### `CURLformoption`

```
  struct curl_httppost *post = NULL;
  CURLformoption option;
  struct curl_forms *forms = NULL;
```

[↑ Back to docs](formdata_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `Create`

```
    for(file = post; !result && file; file = file->more) {
      /* Create the part. */
      part = curl_mime_addpart(multipart);
```

[↑ Back to docs](formdata_c_docs.md)

### `Curl_easy`

```

#include "urldata.h" /* for struct Curl_easy */
#include "mime.h"
```

[↑ Back to docs](formdata_c_docs.md)

### `Curl_getformdata`

```
  Curl_mime_initpart(&toppart); /* default form is empty */
  result = Curl_getformdata(NULL, &toppart, form, NULL);
  if(!result)
```

[↑ Back to docs](formdata_c_docs.md)

### `Curl_memdup`

```
          /* copy name (without strdup; possibly not null-terminated) */
          form->name = Curl_memdup0(form->name, form->namelength?
           ...
```

[↑ Back to docs](formdata_c_docs.md)

### `Curl_memdup0`

```
          /* copy name (without strdup; possibly not null-terminated) */
          form->name = Curl_memdup0(form->name, form->namelength?
           ...
```

[↑ Back to docs](formdata_c_docs.md)

### `Curl_mime_cleanpart`

```

  Curl_mime_cleanpart(&toppart);
  return (int) result;
```

[↑ Back to docs](formdata_c_docs.md)

### `Curl_mime_contenttype`

```
        char const *type;
        type = Curl_mime_contenttype(f);
        if(!type)
```

[↑ Back to docs](formdata_c_docs.md)

### `Curl_mime_initpart`

```

  Curl_mime_initpart(&toppart); /* default form is empty */
  result = Curl_getformdata(NULL, &toppart, form, NULL);
```

[↑ Back to docs](formdata_c_docs.md)

### `Curl_mime_prepare_headers`

```
  if(!result)
    result = Curl_mime_prepare_headers(NULL, &toppart, "multipart/form-data",
                                       NULL, MIMESTRATEGY_...
```

[↑ Back to docs](formdata_c_docs.md)

### `Curl_mime_read`

```
    char buffer[8192];
    size_t nread = Curl_mime_read(buffer, 1, sizeof(buffer), &toppart);

```

[↑ Back to docs](formdata_c_docs.md)

### `Curl_safefree`

```
      if(ptr->name_alloc) {
        Curl_safefree(ptr->name);
        ptr->name_alloc = FALSE;
```

[↑ Back to docs](formdata_c_docs.md)

### `call`

```
    return NULL;
  post = calloc(1, sizeof(struct curl_httppost));
  if(post) {
```

[↑ Back to docs](formdata_c_docs.md)

### `callback`

```
int curl_formget(struct curl_httppost *form, void *arg,
                 curl_formget_callback append)
{
```

[↑ Back to docs](formdata_c_docs.md)

### `caller`

```
            /* There are a few cases where the code below will not work; in
               particular, freopen(stdin) by the caller is not guaranteed
...
```

[↑ Back to docs](formdata_c_docs.md)

### `calling`

```

/* wrap call to fseeko so it matches the calling convention of callback */
static int fseeko_wrapper(void *stream, curl_off_t offset, int whence)
```

[↑ Back to docs](formdata_c_docs.md)

### `calloc`

```
    return NULL;
  post = calloc(1, sizeof(struct curl_httppost));
  if(post) {
```

[↑ Back to docs](formdata_c_docs.md)

### `cannot`

```
 * CURL_FORMADD_INCOMPLETE     if the some FormInfo is not complete (or error)
 * CURL_FORMADD_MEMORY         if an HttpPost struct cannot be allocate...
```

[↑ Back to docs](formdata_c_docs.md)

### `care`

```

/* Set mime part name, taking care of non null-terminated name string. */
static CURLcode setname(curl_mimepart *part, const char *name, size_t len)
```

[↑ Back to docs](formdata_c_docs.md)

### `case`

```
#include "vtls/vtls.h"
#include "strcase.h"
#include "sendf.h"
```

[↑ Back to docs](formdata_c_docs.md)

### `cases`

```
          if(!strcmp(file->contents, "-")) {
            /* There are a few cases where the code below will not work; in
               particular, fr...
```

[↑ Back to docs](formdata_c_docs.md)

### `cast`

```
  if((bufferlength > LONG_MAX) || (namelength > LONG_MAX))
    /* avoid overflow in typecasts below */
    return NULL;
```

[↑ Back to docs](formdata_c_docs.md)

### `cause`

```
 * While you may have only one byte array for each name, multiple filenames
 * are allowed (and because of this feature CURLFORM_END is needed after
 ...
```

[↑ Back to docs](formdata_c_docs.md)

### `chain`

```
 * curl_formfree() is an external function to free up a whole form post
 * chain
 */
```

[↑ Back to docs](formdata_c_docs.md)

### `char`

```
static struct curl_httppost *
AddHttpPost(char *name, size_t namelength,
            char *value, curl_off_t contentslength,
```

[↑ Back to docs](formdata_c_docs.md)

### `characters`

```
                          HTTPPOST_CALLBACK)) && form->value) {
        /* copy value (without strdup; possibly contains null characters) */
        s...
```

[↑ Back to docs](formdata_c_docs.md)

### `check`

```
  if(CURL_FORMADD_OK == return_value) {
    /* go through the list, check for completeness and if everything is
     * alright add the HttpPost item o...
```

[↑ Back to docs](formdata_c_docs.md)

### `clen`

```
        /* copy value (without strdup; possibly contains null characters) */
        size_t clen  = (size_t) form->contentslength;
        if(!clen)
```

[↑ Back to docs](formdata_c_docs.md)

### `code`

```
static
CURLFORMcode FormAdd(struct curl_httppost **httppost,
                     struct curl_httppost **last_post,
```

[↑ Back to docs](formdata_c_docs.md)

### `combo`

```
        /* Note that there is small risk that form->name is NULL here if the
           app passed in a bad combo, so we better check for that first. ...
```

[↑ Back to docs](formdata_c_docs.md)

### `compatibility`

```
               to result as expected. This feature has been kept for backward
               compatibility: use of "-" pseudo filename should be avoid...
```

[↑ Back to docs](formdata_c_docs.md)

### `compiler`

```
         va_arg() because CURLformoption might be a smaller type than int and
         might cause compiler warnings and wrong behavior. */
      opti...
```

[↑ Back to docs](formdata_c_docs.md)

### `complete`

```
 * CURL_FORMADD_UNKNOWN_OPTION if an unknown option was used
 * CURL_FORMADD_INCOMPLETE     if the some FormInfo is not complete (or error)
 * CURL_FO...
```

[↑ Back to docs](formdata_c_docs.md)

### `completeness`

```
  if(CURL_FORMADD_OK == return_value) {
    /* go through the list, check for completeness and if everything is
     * alright add the HttpPost item o...
```

[↑ Back to docs](formdata_c_docs.md)

### `consider`

```
        /* this "cast increases required alignment of target type" but
           we consider it OK anyway */
        struct curl_slist *list = array_...
```

[↑ Back to docs](formdata_c_docs.md)

### `const`

```
  CURLFORMcode return_value = CURL_FORMADD_OK;
  const char *prevtype = NULL;
  struct curl_httppost *post = NULL;
```

[↑ Back to docs](formdata_c_docs.md)

### `contain`

```
      if(form->name && form->namelength) {
        /* Name should not contain nul bytes. */
        size_t i;
```

[↑ Back to docs](formdata_c_docs.md)

### `contains`

```
                          HTTPPOST_CALLBACK)) && form->value) {
        /* copy value (without strdup; possibly contains null characters) */
        s...
```

[↑ Back to docs](formdata_c_docs.md)

### `content`

```
AddHttpPost(char *name, size_t namelength,
            char *value, curl_off_t contentslength,
            char *buffer, size_t bufferlength,
```

[↑ Back to docs](formdata_c_docs.md)

### `contentheader`

```
    post->contenttype = contenttype;
    post->contentheader = contentHeader;
    post->showfilename = showfilename;
```

[↑ Back to docs](formdata_c_docs.md)

### `contentlen`

```
    post->contents = value;
    post->contentlen = contentslength;
    post->buffer = buffer;
```

[↑ Back to docs](formdata_c_docs.md)

### `contents`

```
AddHttpPost(char *name, size_t namelength,
            char *value, curl_off_t contentslength,
            char *buffer, size_t bufferlength,
```

[↑ Back to docs](formdata_c_docs.md)

### `contentslength`

```
AddHttpPost(char *name, size_t namelength,
            char *value, curl_off_t contentslength,
            char *buffer, size_t bufferlength,
```

[↑ Back to docs](formdata_c_docs.md)

### `contenttype`

```
            char *buffer, size_t bufferlength,
            char *contenttype,
            long flags,
```

[↑ Back to docs](formdata_c_docs.md)

### `contenttype_alloc`

```
                else {
                  form->contenttype_alloc = TRUE;
                  current_form = form;
```

[↑ Back to docs](formdata_c_docs.md)

### `continue`

```
        array_state = FALSE;
        continue;
      }
```

[↑ Back to docs](formdata_c_docs.md)

### `convention`

```

/* wrap call to fseeko so it matches the calling convention of callback */
static int fseeko_wrapper(void *stream, curl_off_t offset, int whence)
```

[↑ Back to docs](formdata_c_docs.md)

### `converts`

```
/*
 * Curl_getformdata() converts a linked list of "meta data" into a mime
 * structure. The input list is in 'post', while the output is stored in
```

[↑ Back to docs](formdata_c_docs.md)

### `copied`

```
 * Has two principal functionalities: using files and byte arrays as
 * post parts. Byte arrays are either copied or just the pointer is stored
 * (as...
```

[↑ Back to docs](formdata_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](formdata_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `copying`

```
 * CURL_FORMADD_MEMORY         if an HttpPost struct cannot be allocated
 * CURL_FORMADD_MEMORY         if some allocation for string copying failed.
...
```

[↑ Back to docs](formdata_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `create`

```
  for(; !result && post; post = post->next) {
    /* If we have more than a file here, create a mime subpart and fill it. */
    curl_mime *multipart ...
```

[↑ Back to docs](formdata_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_formadd`

```
 * Simple name/value pair with copied contents:
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
 * CURLFORM_COPYCONTENTS, "value", CURLFORM_...
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_formfree`

```
/*
 * curl_formfree() is an external function to free up a whole form post
 * chain
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_formget`

```
/*
 * curl_formget()
 * Serialize a curl_httppost struct.
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_formget_callback`

```
int curl_formget(struct curl_httppost *form, void *arg,
                 curl_formget_callback append)
{
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_forms`

```
  CURLformoption option;
  struct curl_forms *forms = NULL;
  char *array_value = NULL; /* value read from an array */
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_httppost`

```
 ***************************************************************************/
static struct curl_httppost *
AddHttpPost(char *name, size_t namelength,
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_mime`

```
  CURLcode result;
  curl_mimepart toppart;

```

[↑ Back to docs](formdata_c_docs.md)

### `curl_mime_addpart`

```
    if(post->more) {
      part = curl_mime_addpart(form);
      if(!part)
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_mime_data`

```
               compatibility: use of "-" pseudo filename should be avoided. */
            result = curl_mime_data_cb(part, (curl_off_t) -1,
         ...
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_mime_data_cb`

```
               compatibility: use of "-" pseudo filename should be avoided. */
            result = curl_mime_data_cb(part, (curl_off_t) -1,
         ...
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_mime_filedata`

```
          else
            result = curl_mime_filedata(part, file->contents);
          if(!result && (post->flags & HTTPPOST_READFILE))
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_mime_filename`

```
          if(!result && (post->flags & HTTPPOST_READFILE))
            result = curl_mime_filename(part, NULL);
        }
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_mime_headers`

```
      if(!result)
        result = curl_mime_headers(part, file->contentheader, 0);

```

[↑ Back to docs](formdata_c_docs.md)

### `curl_mime_init`

```

  form = curl_mime_init(data);
  if(!form)
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_mime_name`

```
  if(!name || !len)
    return curl_mime_name(part, name);
  zname = Curl_memdup0(name, len);
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_mime_subparts`

```
  if(!result)
    result = curl_mime_subparts(finalform, form);

```

[↑ Back to docs](formdata_c_docs.md)

### `curl_mime_type`

```
      if(!result && file->contenttype)
        result = curl_mime_type(part, file->contenttype);

```

[↑ Back to docs](formdata_c_docs.md)

### `curl_mimepart`

```
  CURLcode result;
  curl_mimepart toppart;

```

[↑ Back to docs](formdata_c_docs.md)

### `curl_off_t`

```
AddHttpPost(char *name, size_t namelength,
            char *value, curl_off_t contentslength,
            char *buffer, size_t bufferlength,
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_read_callback`

```
                          struct curl_httppost *post,
                          curl_read_callback fread_func)
{
```

[↑ Back to docs](formdata_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](formdata_c_docs.md)

### `curl_slist`

```
            long flags,
            struct curl_slist *contentHeader,
            char *showfilename, char *userp,
```

[↑ Back to docs](formdata_c_docs.md)

### `current_form`

```
{
  struct FormInfo *first_form, *current_form, *form = NULL;
  CURLFORMcode return_value = CURL_FORMADD_OK;
```

[↑ Back to docs](formdata_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `data`

```

#include "formdata.h"
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_FORM_API)
```

[↑ Back to docs](formdata_c_docs.md)

### `deallocate`

```
    /* On error, free allocated fields for all nodes of the FormInfo linked
       list without deallocating nodes. List nodes are deallocated later o...
```

[↑ Back to docs](formdata_c_docs.md)

### `deallocated`

```
    /* On error, free allocated fields for all nodes of the FormInfo linked
       list without deallocating nodes. List nodes are deallocated later o...
```

[↑ Back to docs](formdata_c_docs.md)

### `deallocating`

```
    /* On error, free allocated fields for all nodes of the FormInfo linked
       list without deallocating nodes. List nodes are deallocated later o...
```

[↑ Back to docs](formdata_c_docs.md)

### `default`

```
      }
    default:
      return_value = CURL_FORMADD_UNKNOWN_OPTION;
```

[↑ Back to docs](formdata_c_docs.md)

### `define`

```
#include "formdata.h"
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_FORM_API)

```

[↑ Back to docs](formdata_c_docs.md)

### `defined`

```
#include "formdata.h"
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_FORM_API)

```

[↑ Back to docs](formdata_c_docs.md)

### `derive`

```
          current_form->value = userp; /* this is not strictly true but we
                                          derive a value from this later on...
```

[↑ Back to docs](formdata_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_c_docs.md)

### `direct`

```
 * Adds an HttpPost structure to the list, if parent_post is given becomes
 * a subpost of parent_post instead of a direct list element.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `disabled`

```
#else
/* if disabled */
CURLFORMcode curl_formadd(struct curl_httppost **httppost,
```

[↑ Back to docs](formdata_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](formdata_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_c_docs.md)


## E

### `Examples`

```
 *
 * Examples:
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `each`

```
 *
 * While you may have only one byte array for each name, multiple filenames
 * are allowed (and because of this feature CURLFORM_END is needed afte...
```

[↑ Back to docs](formdata_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `element`

```
 * Adds an HttpPost structure to the list, if parent_post is given becomes
 * a subpost of parent_post instead of a direct list element.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `elif`

```
  return fseeko(stream, (off_t)offset, whence);
#elif defined(HAVE__FSEEKI64)
  return _fseeki64(stream, (__int64)offset, whence);
```

[↑ Back to docs](formdata_c_docs.md)

### `else`

```
  }
  else
    return NULL;
```

[↑ Back to docs](formdata_c_docs.md)

### `empty`

```

  Curl_mime_initpart(&toppart); /* default form is empty */
  result = Curl_getformdata(NULL, &toppart, form, NULL);
```

[↑ Back to docs](formdata_c_docs.md)

### `end`

```
#include <libgen.h>
#endif

```

[↑ Back to docs](formdata_c_docs.md)

### `endif`

```
#include <libgen.h>
#endif

```

[↑ Back to docs](formdata_c_docs.md)

### `entry`

```

      forms++; /* advance this to next entry */
      if(CURLFORM_END == option) {
```

[↑ Back to docs](formdata_c_docs.md)

### `error`

```
 * CURL_FORMADD_UNKNOWN_OPTION if an unknown option was used
 * CURL_FORMADD_INCOMPLETE     if the some FormInfo is not complete (or error)
 * CURL_FO...
```

[↑ Back to docs](formdata_c_docs.md)

### `errors`

```
 * This function will not do a failf() for the potential memory failures but
 * should for all other errors it spots. Just note that this function MAY...
```

[↑ Back to docs](formdata_c_docs.md)

### `everything`

```
  if(CURL_FORMADD_OK == return_value) {
    /* go through the list, check for completeness and if everything is
     * alright add the HttpPost item o...
```

[↑ Back to docs](formdata_c_docs.md)

### `expected`

```
               particular, freopen(stdin) by the caller is not guaranteed
               to result as expected. This feature has been kept for backwar...
```

[↑ Back to docs](formdata_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `external`

```
/*
 * curl_formfree() is an external function to free up a whole form post
 * chain
```

[↑ Back to docs](formdata_c_docs.md)


## F

### `FALLTHROUGH`

```

      FALLTHROUGH();
    case CURLFORM_COPYNAME:
```

[↑ Back to docs](formdata_c_docs.md)

### `FALSE`

```
  /* This is a state variable, that if TRUE means that we are parsing an
     array that we got passed to us. If FALSE we are parsing the input
     v...
```

[↑ Back to docs](formdata_c_docs.md)

### `FILE_CONTENTTYPE_DEFAULT`

```
        if(!type)
          type = FILE_CONTENTTYPE_DEFAULT;

```

[↑ Back to docs](formdata_c_docs.md)

### `Form`

```
 *
 * AddFormInfo()
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `FormAdd`

```
 *
 * FormAdd()
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `FormInfo`

```
 *
 * AddFormInfo()
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `failed`

```
 *
 * Returns newly allocated HttpPost on success and NULL if malloc failed.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `failf`

```
 *
 * This function will not do a failf() for the potential memory failures but
 * should for all other errors it spots. Just note that this function ...
```

[↑ Back to docs](formdata_c_docs.md)

### `fails`

```
 * CURL_FORMADD_OK             on success
 * CURL_FORMADD_MEMORY         if the FormInfo allocation fails
 * CURL_FORMADD_OPTION_TWICE   if one option...
```

[↑ Back to docs](formdata_c_docs.md)

### `failures`

```
 *
 * This function will not do a failf() for the potential memory failures but
 * should for all other errors it spots. Just note that this function ...
```

[↑ Back to docs](formdata_c_docs.md)

### `fake`

```
    free(form->contenttype); /* free the content type */
    free(form->showfilename); /* free the faked filename */
    free(form);       /* free the...
```

[↑ Back to docs](formdata_c_docs.md)

### `faked`

```
    free(form->contenttype); /* free the content type */
    free(form->showfilename); /* free the faked filename */
    free(form);       /* free the...
```

[↑ Back to docs](formdata_c_docs.md)

### `fall`

```
    case CURLFORM_PTRNAME:
      current_form->flags |= HTTPPOST_PTRNAME; /* fall through */

```

[↑ Back to docs](formdata_c_docs.md)

### `feature`

```
 * While you may have only one byte array for each name, multiple filenames
 * are allowed (and because of this feature CURLFORM_END is needed after
 ...
```

[↑ Back to docs](formdata_c_docs.md)

### `few`

```
          if(!strcmp(file->contents, "-")) {
            /* There are a few cases where the code below will not work; in
               particular, fr...
```

[↑ Back to docs](formdata_c_docs.md)

### `field`

```
  if(CURL_FORMADD_OK != return_value) {
    /* On error, free allocated fields for all nodes of the FormInfo linked
       list without deallocating n...
```

[↑ Back to docs](formdata_c_docs.md)

### `fields`

```
  if(CURL_FORMADD_OK != return_value) {
    /* On error, free allocated fields for all nodes of the FormInfo linked
       list without deallocating n...
```

[↑ Back to docs](formdata_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_c_docs.md)

### `filename`

```
            struct curl_slist *contentHeader,
            char *showfilename, char *userp,
            struct curl_httppost *parent_post,
```

[↑ Back to docs](formdata_c_docs.md)

### `filename1`

```
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
 * CURLFORM_FILE, "filename1", CURLFORM_CONTENTTYPE, "plain/text",
 * CURLFORM_END);
```

[↑ Back to docs](formdata_c_docs.md)

### `filename2`

```
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
 * CURLFORM_FILE, "filename1", CURLFORM_FILE, "filename2", CURLFORM_END);
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `filenames`

```
 *
 * While you may have only one byte array for each name, multiple filenames
 * are allowed (and because of this feature CURLFORM_END is needed afte...
```

[↑ Back to docs](formdata_c_docs.md)

### `files`

```
#include "warnless.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](formdata_c_docs.md)

### `fill`

```
  /*
   * We need to allocate the first struct to fill in.
   */
```

[↑ Back to docs](formdata_c_docs.md)

### `finalform`

```
 * structure. The input list is in 'post', while the output is stored in
 * mime part at '*finalform'.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `fine`

```
#include "formdata.h"
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_FORM_API)

```

[↑ Back to docs](formdata_c_docs.md)

### `first`

```
{
  struct FormInfo *first_form, *current_form, *form = NULL;
  CURLFORMcode return_value = CURL_FORMADD_OK;
```

[↑ Back to docs](formdata_c_docs.md)

### `first_form`

```
{
  struct FormInfo *first_form, *current_form, *form = NULL;
  CURLFORMcode return_value = CURL_FORMADD_OK;
```

[↑ Back to docs](formdata_c_docs.md)

### `flags`

```
            char *contenttype,
            long flags,
            struct curl_slist *contentHeader,
```

[↑ Back to docs](formdata_c_docs.md)

### `fname`

```
            if(filename) {
              char *fname = strdup(filename);
              if(!fname)
```

[↑ Back to docs](formdata_c_docs.md)

### `following`

```
  do {
    next = form->next;  /* the following form line */

```

[↑ Back to docs](formdata_c_docs.md)

### `for`

```

#include "formdata.h"
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_FORM_API)
```

[↑ Back to docs](formdata_c_docs.md)

### `form`

```

#include "formdata.h"
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_FORM_API)
```

[↑ Back to docs](formdata_c_docs.md)

### `form_info`

```
 *
 * Adds a FormInfo structure to the list presented by parent_form_info.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `formdata`

```

#include "formdata.h"
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_FORM_API)
```

[↑ Back to docs](formdata_c_docs.md)

### `formpost`

```
 *
 * Stores a formpost parameter and builds the appropriate linked list.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `forms`

```
  CURLformoption option;
  struct curl_forms *forms = NULL;
  char *array_value = NULL; /* value read from an array */
```

[↑ Back to docs](formdata_c_docs.md)

### `fread`

```
                          struct curl_httppost *post,
                          curl_read_callback fread_func)
{
```

[↑ Back to docs](formdata_c_docs.md)

### `fread_func`

```
                          struct curl_httppost *post,
                          curl_read_callback fread_func)
{
```

[↑ Back to docs](formdata_c_docs.md)

### `free`

```
                if(!form) {
                  free(fname);
                  return_value = CURL_FORMADD_MEMORY;
```

[↑ Back to docs](formdata_c_docs.md)

### `freopen`

```
            /* There are a few cases where the code below will not work; in
               particular, freopen(stdin) by the caller is not guaranteed
...
```

[↑ Back to docs](formdata_c_docs.md)

### `from`

```
  struct curl_forms *forms = NULL;
  char *array_value = NULL; /* value read from an array */

```

[↑ Back to docs](formdata_c_docs.md)

### `fseek`

```

/* wrap call to fseeko so it matches the calling convention of callback */
static int fseeko_wrapper(void *stream, curl_off_t offset, int whence)
```

[↑ Back to docs](formdata_c_docs.md)

### `fseeko`

```

/* wrap call to fseeko so it matches the calling convention of callback */
static int fseeko_wrapper(void *stream, curl_off_t offset, int whence)
```

[↑ Back to docs](formdata_c_docs.md)

### `fseeko_wrapper`

```
/* wrap call to fseeko so it matches the calling convention of callback */
static int fseeko_wrapper(void *stream, curl_off_t offset, int whence)
{
```

[↑ Back to docs](formdata_c_docs.md)

### `function`

```
 *
 * Has two principal functionalities: using files and byte arrays as
 * post parts. Byte arrays are either copied or just the pointer is stored
```

[↑ Back to docs](formdata_c_docs.md)

### `functionalities`

```
 *
 * Has two principal functionalities: using files and byte arrays as
 * post parts. Byte arrays are either copied or just the pointer is stored
```

[↑ Back to docs](formdata_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](formdata_c_docs.md)


## G

### `Generate`

```

    /* Generate all the part contents. */
    for(file = post; !result && file; file = file->more) {
```

[↑ Back to docs](formdata_c_docs.md)

### `Get`

```

      /* Get contents from a given filename */
    case CURLFORM_FILECONTENT:
```

[↑ Back to docs](formdata_c_docs.md)

### `get`

```
    if(array_state && forms) {
      /* get the upcoming option from the given array */
      option = forms->option;
```

[↑ Back to docs](formdata_c_docs.md)

### `gets`

```
    else {
      /* This is not array-state, get next option. This gets an 'int' with
         va_arg() because CURLformoption might be a smaller type...
```

[↑ Back to docs](formdata_c_docs.md)

### `given`

```
 *
 * Adds an HttpPost structure to the list, if parent_post is given becomes
 * a subpost of parent_post instead of a direct list element.
```

[↑ Back to docs](formdata_c_docs.md)

### `got`

```
  /* This is a state variable, that if TRUE means that we are parsing an
     array that we got passed to us. If FALSE we are parsing the input
     v...
```

[↑ Back to docs](formdata_c_docs.md)

### `guaranteed`

```
            /* There are a few cases where the code below will not work; in
               particular, freopen(stdin) by the caller is not guaranteed
...
```

[↑ Back to docs](formdata_c_docs.md)


## H

### `HAVE_BASENAME`

```

#if defined(HAVE_LIBGEN_H) && defined(HAVE_BASENAME)
#include <libgen.h>
```

[↑ Back to docs](formdata_c_docs.md)

### `HAVE_DECL_FSEEKO`

```
{
#if defined(HAVE_FSEEKO) && defined(HAVE_DECL_FSEEKO)
  return fseeko(stream, (off_t)offset, whence);
```

[↑ Back to docs](formdata_c_docs.md)

### `HAVE_FSEEKO`

```
{
#if defined(HAVE_FSEEKO) && defined(HAVE_DECL_FSEEKO)
  return fseeko(stream, (off_t)offset, whence);
```

[↑ Back to docs](formdata_c_docs.md)

### `HAVE_LIBGEN_H`

```

#if defined(HAVE_LIBGEN_H) && defined(HAVE_BASENAME)
#include <libgen.h>
```

[↑ Back to docs](formdata_c_docs.md)

### `HAVE__FSEEKI64`

```
  return fseeko(stream, (off_t)offset, whence);
#elif defined(HAVE__FSEEKI64)
  return _fseeki64(stream, (__int64)offset, whence);
```

[↑ Back to docs](formdata_c_docs.md)

### `HTTPPOST_BUFFER`

```
#define HTTPPOST_CALLBACK CURL_HTTPPOST_CALLBACK
#define HTTPPOST_BUFFER CURL_HTTPPOST_BUFFER

```

[↑ Back to docs](formdata_c_docs.md)

### `HTTPPOST_CALLBACK`

```
#define HTTPPOST_PTRBUFFER CURL_HTTPPOST_PTRBUFFER
#define HTTPPOST_CALLBACK CURL_HTTPPOST_CALLBACK
#define HTTPPOST_BUFFER CURL_HTTPPOST_BUFFER
```

[↑ Back to docs](formdata_c_docs.md)

### `HTTPPOST_FILENAME`

```
#define HTTPPOST_PTRNAME CURL_HTTPPOST_PTRNAME
#define HTTPPOST_FILENAME CURL_HTTPPOST_FILENAME
#define HTTPPOST_PTRCONTENTS CURL_HTTPPOST_PTRCONTENTS
```

[↑ Back to docs](formdata_c_docs.md)

### `HTTPPOST_PTRBUFFER`

```
#define HTTPPOST_READFILE CURL_HTTPPOST_READFILE
#define HTTPPOST_PTRBUFFER CURL_HTTPPOST_PTRBUFFER
#define HTTPPOST_CALLBACK CURL_HTTPPOST_CALLBACK
```

[↑ Back to docs](formdata_c_docs.md)

### `HTTPPOST_PTRCONTENTS`

```
#define HTTPPOST_FILENAME CURL_HTTPPOST_FILENAME
#define HTTPPOST_PTRCONTENTS CURL_HTTPPOST_PTRCONTENTS
#define HTTPPOST_READFILE CURL_HTTPPOST_READFI...
```

[↑ Back to docs](formdata_c_docs.md)

### `HTTPPOST_PTRNAME`

```

#define HTTPPOST_PTRNAME CURL_HTTPPOST_PTRNAME
#define HTTPPOST_FILENAME CURL_HTTPPOST_FILENAME
```

[↑ Back to docs](formdata_c_docs.md)

### `HTTPPOST_READFILE`

```
#define HTTPPOST_PTRCONTENTS CURL_HTTPPOST_PTRCONTENTS
#define HTTPPOST_READFILE CURL_HTTPPOST_READFILE
#define HTTPPOST_PTRBUFFER CURL_HTTPPOST_PTRBU...
```

[↑ Back to docs](formdata_c_docs.md)

### `Has`

```
 *
 * Has two principal functionalities: using files and byte arrays as
 * post parts. Byte arrays are either copied or just the pointer is stored
```

[↑ Back to docs](formdata_c_docs.md)

### `HttpPost`

```
 *
 * AddHttpPost()
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `has`

```
               particular, freopen(stdin) by the caller is not guaranteed
               to result as expected. This feature has been kept for backwar...
```

[↑ Back to docs](formdata_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `headers`

```
  if(!result)
    result = Curl_mime_prepare_headers(NULL, &toppart, "multipart/form-data",
                                       NULL, MIMESTRATEGY_...
```

[↑ Back to docs](formdata_c_docs.md)

### `here`

```
 *
 * name/value pair where only the content pointer is remembered:
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
```

[↑ Back to docs](formdata_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `httppost`

```
 ***************************************************************************/
static struct curl_httppost *
AddHttpPost(char *name, size_t namelength,
```

[↑ Back to docs](formdata_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `illegal`

```
 * CURL_FORMADD_MEMORY         if some allocation for string copying failed.
 * CURL_FORMADD_ILLEGAL_ARRAY  if an illegal option is used in an array
 ...
```

[↑ Back to docs](formdata_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](formdata_c_docs.md)

### `increases`

```
      {
        /* this "cast increases required alignment of target type" but
           we consider it OK anyway */
```

[↑ Back to docs](formdata_c_docs.md)

### `input`

```
  /* This is a state variable, that if TRUE means that we are parsing an
     array that we got passed to us. If FALSE we are parsing the input
     v...
```

[↑ Back to docs](formdata_c_docs.md)

### `instead`

```
 * Adds an HttpPost structure to the list, if parent_post is given becomes
 * a subpost of parent_post instead of a direct list element.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](formdata_c_docs.md)

### `into`

```
/*
 * Curl_getformdata() converts a linked list of "meta data" into a mime
 * structure. The input list is in 'post', while the output is stored in
```

[↑ Back to docs](formdata_c_docs.md)

### `item`

```
    /* go through the list, check for completeness and if everything is
     * alright add the HttpPost item otherwise set return_value accordingly */...
```

[↑ Back to docs](formdata_c_docs.md)


## J

### `Just`

```
 * This function will not do a failf() for the potential memory failures but
 * should for all other errors it spots. Just note that this function MAY...
```

[↑ Back to docs](formdata_c_docs.md)

### `just`

```
 * Has two principal functionalities: using files and byte arrays as
 * post parts. Byte arrays are either copied or just the pointer is stored
 * (as...
```

[↑ Back to docs](formdata_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `kept`

```
               particular, freopen(stdin) by the caller is not guaranteed
               to result as expected. This feature has been kept for backwar...
```

[↑ Back to docs](formdata_c_docs.md)


## L

### `LONG_MAX`

```
    namelength = strlen(name);
  if((bufferlength > LONG_MAX) || (namelength > LONG_MAX))
    /* avoid overflow in typecasts below */
```

[↑ Back to docs](formdata_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `List`

```
    /* On error, free allocated fields for all nodes of the FormInfo linked
       list without deallocating nodes. List nodes are deallocated later o...
```

[↑ Back to docs](formdata_c_docs.md)

### `Loop`

```
  /*
   * Loop through all the options set. Break if we have an error to report.
   */
```

[↑ Back to docs](formdata_c_docs.md)

### `last`

```
#include "warnless.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](formdata_c_docs.md)

### `last_post`

```
            struct curl_httppost **httppost,
            struct curl_httppost **last_post)
{
```

[↑ Back to docs](formdata_c_docs.md)

### `later`

```
          current_form->value = userp; /* this is not strictly true but we
                                          derive a value from this later on...
```

[↑ Back to docs](formdata_c_docs.md)

### `len`

```
static struct curl_httppost *
AddHttpPost(char *name, size_t namelength,
            char *value, curl_off_t contentslength,
```

[↑ Back to docs](formdata_c_docs.md)

### `libgen`

```
#if defined(HAVE_LIBGEN_H) && defined(HAVE_BASENAME)
#include <libgen.h>
#endif
```

[↑ Back to docs](formdata_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_c_docs.md)

### `line`

```
  do {
    next = form->next;  /* the following form line */

```

[↑ Back to docs](formdata_c_docs.md)

### `linked`

```
 *
 * Stores a formpost parameter and builds the appropriate linked list.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `list`

```
 *
 * Adds an HttpPost structure to the list, if parent_post is given becomes
 * a subpost of parent_post instead of a direct list element.
```

[↑ Back to docs](formdata_c_docs.md)

### `long`

```
            char *contenttype,
            long flags,
            struct curl_slist *contentHeader,
```

[↑ Back to docs](formdata_c_docs.md)


## M

### `MAY`

```
 * This function will not do a failf() for the potential memory failures but
 * should for all other errors it spots. Just note that this function MAY...
```

[↑ Back to docs](formdata_c_docs.md)

### `MIMESTRATEGY_FORM`

```
    result = Curl_mime_prepare_headers(NULL, &toppart, "multipart/form-data",
                                       NULL, MIMESTRATEGY_FORM);

```

[↑ Back to docs](formdata_c_docs.md)

### `make`

```
  else {
    /* make the previous point to this */
    if(*last_post)
```

[↑ Back to docs](formdata_c_docs.md)

### `malloc`

```
 *
 * Returns newly allocated HttpPost on success and NULL if malloc failed.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `matches`

```

/* wrap call to fseeko so it matches the calling convention of callback */
static int fseeko_wrapper(void *stream, curl_off_t offset, int whence)
```

[↑ Back to docs](formdata_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_c_docs.md)

### `means`

```

  /* This is a state variable, that if TRUE means that we are parsing an
     array that we got passed to us. If FALSE we are parsing the input
```

[↑ Back to docs](formdata_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](formdata_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](formdata_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_c_docs.md)

### `meta`

```
/*
 * Curl_getformdata() converts a linked list of "meta data" into a mime
 * structure. The input list is in 'post', while the output is stored in
```

[↑ Back to docs](formdata_c_docs.md)

### `might`

```
      /* This is not array-state, get next option. This gets an 'int' with
         va_arg() because CURLformoption might be a smaller type than int a...
```

[↑ Back to docs](formdata_c_docs.md)

### `mime`

```
#include "urldata.h" /* for struct Curl_easy */
#include "mime.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](formdata_c_docs.md)

### `missing`

```
 * CURLFORM_PTRCONTENTS, ptr, CURLFORM_CONTENTSLENGTH, 10, CURLFORM_END);
 * (if CURLFORM_CONTENTSLENGTH is missing strlen () is used)
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_c_docs.md)

### `moment`

```
        if(name)
          current_form->name = name; /* store for the moment */
        else
```

[↑ Back to docs](formdata_c_docs.md)

### `more`

```
  if(parent_post) {
    /* now, point our 'more' to the original 'more' */
    post->more = parent_post->more;
```

[↑ Back to docs](formdata_c_docs.md)

### `move`

```

    /* then move the original 'more' to point to ourselves */
    parent_post->more = post;
```

[↑ Back to docs](formdata_c_docs.md)

### `multipart`

```
/*
 * curl_formadd() is a public API to add a section to the multipart formpost.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `multiple`

```
 *
 * While you may have only one byte array for each name, multiple filenames
 * are allowed (and because of this feature CURLFORM_END is needed afte...
```

[↑ Back to docs](formdata_c_docs.md)


## N

### `NULL`

```
 *
 * Returns newly allocated HttpPost on success and NULL if malloc failed.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `Name`

```
      /*
       * Set the Name property.
       */
```

[↑ Back to docs](formdata_c_docs.md)

### `Note`

```
         (form == first_form) ) {
        /* Note that there is small risk that form->name is NULL here if the
           app passed in a bad combo, s...
```

[↑ Back to docs](formdata_c_docs.md)

### `Nothing`

```
  (void)form;
  /* Nothing to do. */
}
```

[↑ Back to docs](formdata_c_docs.md)

### `name`

```
static struct curl_httppost *
AddHttpPost(char *name, size_t namelength,
            char *value, curl_off_t contentslength,
```

[↑ Back to docs](formdata_c_docs.md)

### `name_alloc`

```
          else
            current_form->showfilename_alloc = TRUE;
        }
```

[↑ Back to docs](formdata_c_docs.md)

### `namelength`

```
static struct curl_httppost *
AddHttpPost(char *name, size_t namelength,
            char *value, curl_off_t contentslength,
```

[↑ Back to docs](formdata_c_docs.md)

### `need`

```
 * While you may have only one byte array for each name, multiple filenames
 * are allowed (and because of this feature CURLFORM_END is needed after
 ...
```

[↑ Back to docs](formdata_c_docs.md)

### `needed`

```
 * While you may have only one byte array for each name, multiple filenames
 * are allowed (and because of this feature CURLFORM_END is needed after
 ...
```

[↑ Back to docs](formdata_c_docs.md)

### `newly`

```
 *
 * Returns newly allocated HttpPost on success and NULL if malloc failed.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `next`

```
    if(*last_post)
      (*last_post)->next = post;
    else
```

[↑ Back to docs](formdata_c_docs.md)

### `node`

```
  if(CURL_FORMADD_OK != return_value) {
    /* On error, free allocated fields for all nodes of the FormInfo linked
       list without deallocating n...
```

[↑ Back to docs](formdata_c_docs.md)

### `nodes`

```
  if(CURL_FORMADD_OK != return_value) {
    /* On error, free allocated fields for all nodes of the FormInfo linked
       list without deallocating n...
```

[↑ Back to docs](formdata_c_docs.md)

### `non`

```
          current_form->buffer = buffer; /* store for the moment */
          current_form->value = buffer; /* make it non-NULL to be accepted
       ...
```

[↑ Back to docs](formdata_c_docs.md)

### `not`

```
 * post parts. Byte arrays are either copied or just the pointer is stored
 * (as the user requests) while for files only the filename and not the
 * ...
```

[↑ Back to docs](formdata_c_docs.md)

### `note`

```
 * This function will not do a failf() for the potential memory failures but
 * should for all other errors it spots. Just note that this function MAY...
```

[↑ Back to docs](formdata_c_docs.md)

### `now`

```
  if(parent_post) {
    /* now, point our 'more' to the original 'more' */
    post->more = parent_post->more;
```

[↑ Back to docs](formdata_c_docs.md)

### `nread`

```
    char buffer[8192];
    size_t nread = Curl_mime_read(buffer, 1, sizeof(buffer), &toppart);

```

[↑ Back to docs](formdata_c_docs.md)

### `nul`

```
 * CURL_FORMADD_OPTION_TWICE   if one option is given twice for one Form
 * CURL_FORMADD_NULL           if a null pointer was given for a char
 * CURL...
```

[↑ Back to docs](formdata_c_docs.md)

### `null`

```
 * CURL_FORMADD_OPTION_TWICE   if one option is given twice for one Form
 * CURL_FORMADD_NULL           if a null pointer was given for a char
 * CURL...
```

[↑ Back to docs](formdata_c_docs.md)


## O

### `off_t`

```
AddHttpPost(char *name, size_t namelength,
            char *value, curl_off_t contentslength,
            char *buffer, size_t bufferlength,
```

[↑ Back to docs](formdata_c_docs.md)

### `offset`

```
/* wrap call to fseeko so it matches the calling convention of callback */
static int fseeko_wrapper(void *stream, curl_off_t offset, int whence)
{
```

[↑ Back to docs](formdata_c_docs.md)

### `one`

```
 *
 * While you may have only one byte array for each name, multiple filenames
 * are allowed (and because of this feature CURLFORM_END is needed afte...
```

[↑ Back to docs](formdata_c_docs.md)

### `only`

```
 * post parts. Byte arrays are either copied or just the pointer is stored
 * (as the user requests) while for files only the filename and not the
 * ...
```

[↑ Back to docs](formdata_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_c_docs.md)

### `option`

```
 *
 * storing a filename (CONTENTTYPE is optional!):
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
```

[↑ Back to docs](formdata_c_docs.md)

### `optional`

```
 *
 * storing a filename (CONTENTTYPE is optional!):
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
```

[↑ Back to docs](formdata_c_docs.md)

### `options`

```
  /*
   * Loop through all the options set. Break if we have an error to report.
   */
```

[↑ Back to docs](formdata_c_docs.md)

### `order`

```
#include "warnless.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](formdata_c_docs.md)

### `original`

```
  if(parent_post) {
    /* now, point our 'more' to the original 'more' */
    post->more = parent_post->more;
```

[↑ Back to docs](formdata_c_docs.md)

### `other`

```
    /* go through the list, check for completeness and if everything is
     * alright add the HttpPost item otherwise set return_value accordingly */...
```

[↑ Back to docs](formdata_c_docs.md)

### `otherwise`

```
    /* go through the list, check for completeness and if everything is
     * alright add the HttpPost item otherwise set return_value accordingly */...
```

[↑ Back to docs](formdata_c_docs.md)

### `our`

```
  if(parent_post) {
    /* now, point our 'more' to the original 'more' */
    post->more = parent_post->more;
```

[↑ Back to docs](formdata_c_docs.md)

### `ourselves`

```

    /* then move the original 'more' to point to ourselves */
    parent_post->more = post;
```

[↑ Back to docs](formdata_c_docs.md)

### `out`

```
    /* On error, free allocated fields for all nodes of the FormInfo linked
       list without deallocating nodes. List nodes are deallocated later o...
```

[↑ Back to docs](formdata_c_docs.md)

### `output`

```
 * Curl_getformdata() converts a linked list of "meta data" into a mime
 * structure. The input list is in 'post', while the output is stored in
 * mi...
```

[↑ Back to docs](formdata_c_docs.md)

### `overflow`

```
  if((bufferlength > LONG_MAX) || (namelength > LONG_MAX))
    /* avoid overflow in typecasts below */
    return NULL;
```

[↑ Back to docs](formdata_c_docs.md)

### `owned`

```
      /* On error, free allocated fields for nodes of the FormInfo linked
         list which are not already owned by the httppost linked list
      ...
```

[↑ Back to docs](formdata_c_docs.md)


## P

### `Process`

```

  /* Process each top part. */
  for(; !result && post; post = post->next) {
```

[↑ Back to docs](formdata_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](formdata_c_docs.md)

### `pair`

```
 *
 * Simple name/value pair with copied contents:
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
```

[↑ Back to docs](formdata_c_docs.md)

### `param`

```
 *
 * Stores a formpost parameter and builds the appropriate linked list.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `parameter`

```
 *
 * Stores a formpost parameter and builds the appropriate linked list.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `params`

```
                     struct curl_httppost **last_post,
                     va_list params)
{
```

[↑ Back to docs](formdata_c_docs.md)

### `parent_form_info`

```
 *
 * Adds a FormInfo structure to the list presented by parent_form_info.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `parent_post`

```
 *
 * Adds an HttpPost structure to the list, if parent_post is given becomes
 * a subpost of parent_post instead of a direct list element.
```

[↑ Back to docs](formdata_c_docs.md)

### `parsing`

```

  /* This is a state variable, that if TRUE means that we are parsing an
     array that we got passed to us. If FALSE we are parsing the input
```

[↑ Back to docs](formdata_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_c_docs.md)

### `particular`

```
            /* There are a few cases where the code below will not work; in
               particular, freopen(stdin) by the caller is not guaranteed
...
```

[↑ Back to docs](formdata_c_docs.md)

### `parts`

```
 * Has two principal functionalities: using files and byte arrays as
 * post parts. Byte arrays are either copied or just the pointer is stored
 * (as...
```

[↑ Back to docs](formdata_c_docs.md)

### `passed`

```
  /* This is a state variable, that if TRUE means that we are parsing an
     array that we got passed to us. If FALSE we are parsing the input
     v...
```

[↑ Back to docs](formdata_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](formdata_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](formdata_c_docs.md)

### `plain`

```
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
 * CURLFORM_FILE, "filename1", CURLFORM_CONTENTTYPE, "plain/text",
 * CURLFORM_END);
```

[↑ Back to docs](formdata_c_docs.md)

### `point`

```
  if(parent_post) {
    /* now, point our 'more' to the original 'more' */
    post->more = parent_post->more;
```

[↑ Back to docs](formdata_c_docs.md)

### `pointer`

```
 * Has two principal functionalities: using files and byte arrays as
 * post parts. Byte arrays are either copied or just the pointer is stored
 * (as...
```

[↑ Back to docs](formdata_c_docs.md)

### `possibly`

```
        if(form->name) {
          /* copy name (without strdup; possibly not null-terminated) */
          form->name = Curl_memdup0(form->name, form...
```

[↑ Back to docs](formdata_c_docs.md)

### `post`

```
 *
 * Adds an HttpPost structure to the list, if parent_post is given becomes
 * a subpost of parent_post instead of a direct list element.
```

[↑ Back to docs](formdata_c_docs.md)

### `potential`

```
 *
 * This function will not do a failf() for the potential memory failures but
 * should for all other errors it spots. Just note that this function ...
```

[↑ Back to docs](formdata_c_docs.md)

### `presented`

```
 *
 * Adds a FormInfo structure to the list presented by parent_form_info.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `previous`

```
  else {
    /* make the previous point to this */
    if(*last_post)
```

[↑ Back to docs](formdata_c_docs.md)

### `prevtype`

```
  CURLFORMcode return_value = CURL_FORMADD_OK;
  const char *prevtype = NULL;
  struct curl_httppost *post = NULL;
```

[↑ Back to docs](formdata_c_docs.md)

### `principal`

```
 *
 * Has two principal functionalities: using files and byte arrays as
 * post parts. Byte arrays are either copied or just the pointer is stored
```

[↑ Back to docs](formdata_c_docs.md)

### `property`

```
      /*
       * Set the Name property.
       */
```

[↑ Back to docs](formdata_c_docs.md)

### `pseudo`

```
               to result as expected. This feature has been kept for backward
               compatibility: use of "-" pseudo filename should be avoid...
```

[↑ Back to docs](formdata_c_docs.md)

### `ptr`

```
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
 * CURLFORM_PTRCONTENTS, ptr, CURLFORM_CONTENTSLENGTH, 10, CURLFORM_END);
 * (if CURLFORM_CO...
```

[↑ Back to docs](formdata_c_docs.md)

### `public`

```
/*
 * curl_formadd() is a public API to add a section to the multipart formpost.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_c_docs.md)


## R

### `Returns`

```
 *
 * Returns newly allocated HttpPost on success and NULL if malloc failed.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `rand`

```
#include "strdup.h"
#include "rand.h"
#include "warnless.h"
```

[↑ Back to docs](formdata_c_docs.md)

### `read`

```
  struct curl_forms *forms = NULL;
  char *array_value = NULL; /* value read from an array */

```

[↑ Back to docs](formdata_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_c_docs.md)

### `recurse`

```

    /* recurse to sub-contents */
    curl_formfree(form->more);
```

[↑ Back to docs](formdata_c_docs.md)

### `remembered`

```
 *
 * name/value pair where only the content pointer is remembered:
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
```

[↑ Back to docs](formdata_c_docs.md)

### `report`

```
  /*
   * Loop through all the options set. Break if we have an error to report.
   */
```

[↑ Back to docs](formdata_c_docs.md)

### `requests`

```
 * post parts. Byte arrays are either copied or just the pointer is stored
 * (as the user requests) while for files only the filename and not the
 * ...
```

[↑ Back to docs](formdata_c_docs.md)

### `required`

```
      {
        /* this "cast increases required alignment of target type" but
           we consider it OK anyway */
```

[↑ Back to docs](formdata_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `result`

```
  va_list arg;
  CURLFORMcode result;
  va_start(arg, last_post);
```

[↑ Back to docs](formdata_c_docs.md)

### `return`

```
    /* avoid overflow in typecasts below */
    return NULL;
  post = calloc(1, sizeof(struct curl_httppost));
```

[↑ Back to docs](formdata_c_docs.md)

### `return_value`

```
  struct FormInfo *first_form, *current_form, *form = NULL;
  CURLFORMcode return_value = CURL_FORMADD_OK;
  const char *prevtype = NULL;
```

[↑ Back to docs](formdata_c_docs.md)

### `risk`

```
         (form == first_form) ) {
        /* Note that there is small risk that form->name is NULL here if the
           app passed in a bad combo, s...
```

[↑ Back to docs](formdata_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `Serialize`

```
 * curl_formget()
 * Serialize a curl_httppost struct.
 * Returns 0 on success.
```

[↑ Back to docs](formdata_c_docs.md)

### `Set`

```
      /*
       * Set the Name property.
       */
```

[↑ Back to docs](formdata_c_docs.md)

### `Simple`

```
 *
 * Simple name/value pair with copied contents:
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
```

[↑ Back to docs](formdata_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](formdata_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `Stores`

```
 *
 * Stores a formpost parameter and builds the appropriate linked list.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `section`

```
/*
 * curl_formadd() is a public API to add a section to the multipart formpost.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `see`

```

    /* first see if we have more parts of the array param */
    if(array_state && forms) {
```

[↑ Back to docs](formdata_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_c_docs.md)

### `sendf`

```
#include "strcase.h"
#include "sendf.h"
#include "strdup.h"
```

[↑ Back to docs](formdata_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](formdata_c_docs.md)

### `setname`

```
/* Set mime part name, taking care of non null-terminated name string. */
static CURLcode setname(curl_mimepart *part, const char *name, size_t len)
{
```

[↑ Back to docs](formdata_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_c_docs.md)

### `showfilename`

```
            struct curl_slist *contentHeader,
            char *showfilename, char *userp,
            struct curl_httppost *parent_post,
```

[↑ Back to docs](formdata_c_docs.md)

### `showfilename_alloc`

```
          else
            current_form->showfilename_alloc = TRUE;
        }
```

[↑ Back to docs](formdata_c_docs.md)

### `size`

```
static struct curl_httppost *
AddHttpPost(char *name, size_t namelength,
            char *value, curl_off_t contentslength,
```

[↑ Back to docs](formdata_c_docs.md)

### `size_t`

```
static struct curl_httppost *
AddHttpPost(char *name, size_t namelength,
            char *value, curl_off_t contentslength,
```

[↑ Back to docs](formdata_c_docs.md)

### `sizeof`

```
    return NULL;
  post = calloc(1, sizeof(struct curl_httppost));
  if(post) {
```

[↑ Back to docs](formdata_c_docs.md)

### `small`

```
      /* This is not array-state, get next option. This gets an 'int' with
         va_arg() because CURLformoption might be a smaller type than int a...
```

[↑ Back to docs](formdata_c_docs.md)

### `smaller`

```
      /* This is not array-state, get next option. This gets an 'int' with
         va_arg() because CURLformoption might be a smaller type than int a...
```

[↑ Back to docs](formdata_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_c_docs.md)

### `some`

```
 * CURL_FORMADD_UNKNOWN_OPTION if an unknown option was used
 * CURL_FORMADD_INCOMPLETE     if the some FormInfo is not complete (or error)
 * CURL_FO...
```

[↑ Back to docs](formdata_c_docs.md)

### `spots`

```
 * This function will not do a failf() for the potential memory failures but
 * should for all other errors it spots. Just note that this function MAY...
```

[↑ Back to docs](formdata_c_docs.md)

### `state`

```

  /* This is a state variable, that if TRUE means that we are parsing an
     array that we got passed to us. If FALSE we are parsing the input
```

[↑ Back to docs](formdata_c_docs.md)

### `static`

```
 ***************************************************************************/
static struct curl_httppost *
AddHttpPost(char *name, size_t namelength,
```

[↑ Back to docs](formdata_c_docs.md)

### `stdin`

```
            /* There are a few cases where the code below will not work; in
               particular, freopen(stdin) by the caller is not guaranteed
...
```

[↑ Back to docs](formdata_c_docs.md)

### `store`

```
 * Has two principal functionalities: using files and byte arrays as
 * post parts. Byte arrays are either copied or just the pointer is stored
 * (as...
```

[↑ Back to docs](formdata_c_docs.md)

### `stored`

```
 * Has two principal functionalities: using files and byte arrays as
 * post parts. Byte arrays are either copied or just the pointer is stored
 * (as...
```

[↑ Back to docs](formdata_c_docs.md)

### `storing`

```
 *
 * storing a filename (CONTENTTYPE is optional!):
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
```

[↑ Back to docs](formdata_c_docs.md)

### `strcase`

```
#include "vtls/vtls.h"
#include "strcase.h"
#include "sendf.h"
```

[↑ Back to docs](formdata_c_docs.md)

### `strcmp`

```
        if(post->flags & (HTTPPOST_FILENAME | HTTPPOST_READFILE)) {
          if(!strcmp(file->contents, "-")) {
            /* There are a few cases ...
```

[↑ Back to docs](formdata_c_docs.md)

### `strdup`

```
#include "sendf.h"
#include "strdup.h"
#include "rand.h"
```

[↑ Back to docs](formdata_c_docs.md)

### `stream`

```
/* wrap call to fseeko so it matches the calling convention of callback */
static int fseeko_wrapper(void *stream, curl_off_t offset, int whence)
{
```

[↑ Back to docs](formdata_c_docs.md)

### `strictly`

```
          current_form->userp = userp;
          current_form->value = userp; /* this is not strictly true but we
                                    ...
```

[↑ Back to docs](formdata_c_docs.md)

### `string`

```
 * CURL_FORMADD_MEMORY         if an HttpPost struct cannot be allocated
 * CURL_FORMADD_MEMORY         if some allocation for string copying failed.
...
```

[↑ Back to docs](formdata_c_docs.md)

### `strlen`

```
  if(!namelength && name)
    namelength = strlen(name);
  if((bufferlength > LONG_MAX) || (namelength > LONG_MAX))
```

[↑ Back to docs](formdata_c_docs.md)

### `struct`

```

#include "urldata.h" /* for struct Curl_easy */
#include "mime.h"
```

[↑ Back to docs](formdata_c_docs.md)

### `structure`

```
 *
 * Adds an HttpPost structure to the list, if parent_post is given becomes
 * a subpost of parent_post instead of a direct list element.
```

[↑ Back to docs](formdata_c_docs.md)

### `sub`

```
 * Adds an HttpPost structure to the list, if parent_post is given becomes
 * a subpost of parent_post instead of a direct list element.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `subpart`

```
  if(!result)
    result = curl_mime_subparts(finalform, form);

```

[↑ Back to docs](formdata_c_docs.md)

### `subpost`

```
 * Adds an HttpPost structure to the list, if parent_post is given becomes
 * a subpost of parent_post instead of a direct list element.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `success`

```
 *
 * Returns newly allocated HttpPost on success and NULL if malloc failed.
 *
```

[↑ Back to docs](formdata_c_docs.md)

### `support`

```
      if(array_state)
        /* we do not support an array from within an array */
        return_value = CURL_FORMADD_ILLEGAL_ARRAY;
```

[↑ Back to docs](formdata_c_docs.md)

### `switch`

```

    switch(option) {
    case CURLFORM_ARRAY:
```

[↑ Back to docs](formdata_c_docs.md)


## T

### `TRUE`

```

  /* This is a state variable, that if TRUE means that we are parsing an
     array that we got passed to us. If FALSE we are parsing the input
```

[↑ Back to docs](formdata_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_c_docs.md)

### `There`

```
          if(!strcmp(file->contents, "-")) {
            /* There are a few cases where the code below will not work; in
               particular, fr...
```

[↑ Back to docs](formdata_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_c_docs.md)

### `taking`

```

/* Set mime part name, taking care of non null-terminated name string. */
static CURLcode setname(curl_mimepart *part, const char *name, size_t len)
```

[↑ Back to docs](formdata_c_docs.md)

### `target`

```
      {
        /* this "cast increases required alignment of target type" but
           we consider it OK anyway */
```

[↑ Back to docs](formdata_c_docs.md)

### `terminated`

```
        if(form->name) {
          /* copy name (without strdup; possibly not null-terminated) */
          form->name = Curl_memdup0(form->name, form...
```

[↑ Back to docs](formdata_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_c_docs.md)

### `text`

```
 * curl_formadd (&post, &last, CURLFORM_COPYNAME, "name",
 * CURLFORM_FILE, "filename1", CURLFORM_CONTENTTYPE, "plain/text",
 * CURLFORM_END);
```

[↑ Back to docs](formdata_c_docs.md)

### `than`

```
      /* This is not array-state, get next option. This gets an 'int' with
         va_arg() because CURLformoption might be a smaller type than int a...
```

[↑ Back to docs](formdata_c_docs.md)

### `that`

```

  /* This is a state variable, that if TRUE means that we are parsing an
     array that we got passed to us. If FALSE we are parsing the input
```

[↑ Back to docs](formdata_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_c_docs.md)

### `then`

```

    /* then move the original 'more' to point to ourselves */
    parent_post->more = post;
```

[↑ Back to docs](formdata_c_docs.md)

### `there`

```
         (form == first_form) ) {
        /* Note that there is small risk that form->name is NULL here if the
           app passed in a bad combo, s...
```

[↑ Back to docs](formdata_c_docs.md)

### `these`

```
  /* Always deallocate FormInfo linked list nodes without touching node
     fields given that these have either been deallocated or are owned
     no...
```

[↑ Back to docs](formdata_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_c_docs.md)

### `through`

```
  /*
   * Loop through all the options set. Break if we have an error to report.
   */
```

[↑ Back to docs](formdata_c_docs.md)

### `to`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_c_docs.md)

### `top`

```
  CURLcode result;
  curl_mimepart toppart;

```

[↑ Back to docs](formdata_c_docs.md)

### `toppart`

```
  CURLcode result;
  curl_mimepart toppart;

```

[↑ Back to docs](formdata_c_docs.md)

### `touching`

```

  /* Always deallocate FormInfo linked list nodes without touching node
     fields given that these have either been deallocated or are owned
```

[↑ Back to docs](formdata_c_docs.md)

### `true`

```
          current_form->userp = userp;
          current_form->value = userp; /* this is not strictly true but we
                                    ...
```

[↑ Back to docs](formdata_c_docs.md)

### `twice`

```
 * CURL_FORMADD_MEMORY         if the FormInfo allocation fails
 * CURL_FORMADD_OPTION_TWICE   if one option is given twice for one Form
 * CURL_FORMA...
```

[↑ Back to docs](formdata_c_docs.md)

### `two`

```
 *
 * Has two principal functionalities: using files and byte arrays as
 * post parts. Byte arrays are either copied or just the pointer is stored
```

[↑ Back to docs](formdata_c_docs.md)

### `type`

```
            char *buffer, size_t bufferlength,
            char *contenttype,
            long flags,
```

[↑ Back to docs](formdata_c_docs.md)

### `typecasts`

```
  if((bufferlength > LONG_MAX) || (namelength > LONG_MAX))
    /* avoid overflow in typecasts below */
    return NULL;
```

[↑ Back to docs](formdata_c_docs.md)


## U

### `uclen`

```
        else {
          size_t uclen;
          if(!clen)
```

[↑ Back to docs](formdata_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](formdata_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](formdata_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](formdata_c_docs.md)

### `While`

```
 *
 * While you may have only one byte array for each name, multiple filenames
 * are allowed (and because of this feature CURLFORM_END is needed afte...
```

[↑ Back to docs](formdata_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_c_docs.md)


## _

### `_fseeki64`

```
#elif defined(HAVE__FSEEKI64)
  return _fseeki64(stream, (__int64)offset, whence);
#else
```

[↑ Back to docs](formdata_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
