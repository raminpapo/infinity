# Keywords Index: cURLpp.cpp

**Source:** `third_party/curlpp/src/curlpp/cURLpp.cpp`
**Total Keywords:** 57

---


## B

### `buffer`

```
{
   std::string buffer;
   char* p = curl_escape(url.c_str(), (int)url.size());
```

[↑ Back to docs](cURLpp_cpp_docs.md)


## C

### `CURLcode`

```
{
  CURLcode code;
  code = curl_global_init(flags);
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `Cleanup`

```

curlpp::Cleanup::Cleanup()
{
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `c_str`

```
   std::string buffer;
   char* p = curl_escape(url.c_str(), (int)url.size());
   if(!p) {
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `cannot`

```
  code = curl_global_init(flags);
  libcurlRuntimeAssert("cannot initialize curlpp", code);
}
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `char`

```
   std::string buffer;
   char* p = curl_escape(url.c_str(), (int)url.size());
   if(!p) {
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `code`

```
{
  CURLcode code;
  code = curl_global_init(flags);
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `const`

```
std::string 
curlpp::escape(const std::string & url)
{
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `cstdlib`

```

#include <cstdlib>

```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `curl_escape`

```
   std::string buffer;
   char* p = curl_escape(url.c_str(), (int)url.size());
   if(!p) {
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `curl_free`

```
     buffer = p;
     curl_free(p);
   }
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `curl_getdate`

```
{
  time_t return_value = curl_getdate(date.c_str(), now);
   if(!return_value)
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `curl_getenv`

```
   std::string buffer;
   char* p = curl_getenv(name.c_str());
   if (!p)
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `curl_global_cleanup`

```
{
  curl_global_cleanup();
}
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `curl_global_init`

```
  CURLcode code;
  code = curl_global_init(flags);
  libcurlRuntimeAssert("cannot initialize curlpp", code);
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `curl_unescape`

```
   std::string buffer;
   char* p = curl_unescape(url.c_str(), (int)url.size());
   if (!p)
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `curl_version`

```
{
  char* p = curl_version();
   if (!p)
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `curlpp`

```
#include "curlpp/cURLpp.hpp"
#include "curlpp/Exception.hpp"
```

[↑ Back to docs](cURLpp_cpp_docs.md)


## D

### `date`

```
time_t 
curlpp::getdate(const std::string & date, time_t * now)
{
```

[↑ Back to docs](cURLpp_cpp_docs.md)


## E

### `Exception`

```
#include "curlpp/cURLpp.hpp"
#include "curlpp/Exception.hpp"

```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `else`

```
   }
   else {
     buffer = p;
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `environnement`

```
   {
      throw RuntimeError("unable to get the environnement string"); //we got an error
   }
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `error`

```
   if(!p) {
      throw std::runtime_error("unable to escape the string"); //we got an error
   }
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `escape`

```
std::string 
curlpp::escape(const std::string & url)
{
```

[↑ Back to docs](cURLpp_cpp_docs.md)


## F

### `flags`

```

void curlpp::initialize(long flags)
{
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `free`

```
     buffer = p;
     curl_free(p);
   }
```

[↑ Back to docs](cURLpp_cpp_docs.md)


## G

### `get`

```
std::string
curlpp::getenv(const std::string & name)
{
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `getdate`

```
time_t 
curlpp::getdate(const std::string & date, time_t * now)
{
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `getenv`

```
std::string
curlpp::getenv(const std::string & name)
{
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `got`

```
   if(!p) {
      throw std::runtime_error("unable to escape the string"); //we got an error
   }
```

[↑ Back to docs](cURLpp_cpp_docs.md)


## H

### `hpp`

```
#include "curlpp/cURLpp.hpp"
#include "curlpp/Exception.hpp"
```

[↑ Back to docs](cURLpp_cpp_docs.md)


## I

### `include`

```
#include "curlpp/cURLpp.hpp"
#include "curlpp/Exception.hpp"
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `initialize`

```

void curlpp::initialize(long flags)
{
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `int`

```
   std::string buffer;
   char* p = curl_escape(url.c_str(), (int)url.size());
   if(!p) {
```

[↑ Back to docs](cURLpp_cpp_docs.md)


## L

### `libcURLInstance`

```
	
  struct libcURLInstance
  {
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `libcurl`

```
  code = curl_global_init(flags);
  libcurlRuntimeAssert("cannot initialize curlpp", code);
}
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `long`

```

void curlpp::initialize(long flags)
{
```

[↑ Back to docs](cURLpp_cpp_docs.md)


## N

### `name`

```

namespace 
{
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `namespace`

```

namespace 
{
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `now`

```
time_t 
curlpp::getdate(const std::string & date, time_t * now)
{
```

[↑ Back to docs](cURLpp_cpp_docs.md)


## R

### `RuntimeError`

```
   {
      throw RuntimeError("unable to escape the string"); //we got an error
   }
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `return`

```
   }
   return buffer;
}
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `return_value`

```
{
  time_t return_value = curl_getdate(date.c_str(), now);
   if(!return_value)
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `runtime_error`

```
   if(!p) {
      throw std::runtime_error("unable to escape the string"); //we got an error
   }
```

[↑ Back to docs](cURLpp_cpp_docs.md)


## S

### `size`

```
   std::string buffer;
   char* p = curl_escape(url.c_str(), (int)url.size());
   if(!p) {
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `std`

```

#include <cstdlib>

```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `string`

```

std::string 
curlpp::escape(const std::string & url)
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `struct`

```
	
  struct libcURLInstance
  {
```

[↑ Back to docs](cURLpp_cpp_docs.md)


## T

### `terminate`

```
    ~libcURLInstance()
      { curlpp::terminate(); }
  };
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `the`

```
   if(!p) {
      throw std::runtime_error("unable to escape the string"); //we got an error
   }
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `throw`

```
   if(!p) {
      throw std::runtime_error("unable to escape the string"); //we got an error
   }
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `time_t`

```

time_t 
curlpp::getdate(const std::string & date, time_t * now)
```

[↑ Back to docs](cURLpp_cpp_docs.md)


## U

### `unable`

```
   if(!p) {
      throw std::runtime_error("unable to escape the string"); //we got an error
   }
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `unescape`

```
std::string
curlpp::unescape(const std::string & url)
{
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `url`

```
#include "curlpp/cURLpp.hpp"
#include "curlpp/Exception.hpp"
```

[↑ Back to docs](cURLpp_cpp_docs.md)


## V

### `version`

```
{
  char* p = curl_version();
   if (!p)
```

[↑ Back to docs](cURLpp_cpp_docs.md)

### `void`

```

void curlpp::initialize(long flags)
{
```

[↑ Back to docs](cURLpp_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
