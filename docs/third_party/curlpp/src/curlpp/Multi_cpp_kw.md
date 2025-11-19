# Keywords Index: Multi.cpp

**Source:** `third_party/curlpp/src/curlpp/Multi.cpp`
**Total Keywords:** 167

---


## A

### `ACTION`

```
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `AND`

```
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    I...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `ANY`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Multi_cpp_docs.md)

### `ARISING`

```
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
 *    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
 *...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `AUTHORS`

```
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR A...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `above`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Multi_cpp_docs.md)

### `add`

```
void
curlpp::Multi::add(const curlpp::Easy * handle)
{
```

[↑ Back to docs](Multi_cpp_docs.md)

### `all`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Multi_cpp_docs.md)

### `and`

```
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
 *    (c...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `any`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](Multi_cpp_docs.md)

### `associated`

```
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
 *    (c...
```

[↑ Back to docs](Multi_cpp_docs.md)


## B

### `BUT`

```
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    M...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `Barrette`

```
/*
 *    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
 *    
```

[↑ Back to docs](Multi_cpp_docs.md)

### `begin`

```
  {
    std::map<CURL *, const curlpp::Easy *>::iterator handle = mHandles.begin();
    curl_multi_remove_handle(mMultiHandle, handle->second->getHand...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `bool`

```

bool
curlpp::Multi::perform(int * nbHandles)
```

[↑ Back to docs](Multi_cpp_docs.md)


## C

### `CLAIM`

```
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `CONNECTION`

```
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
 *    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
 *...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `CONTRACT`

```
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `COPYRIGHT`

```
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR A...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `CURL`

```
  {
    std::map<CURL *, const curlpp::Easy *>::iterator handle = mHandles.begin();
    curl_multi_remove_handle(mMultiHandle, handle->second->getHand...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `CURLM_CALL_MULTI_PERFORM`

```
  CURLMcode code = curl_multi_add_handle(mMultiHandle, handle->getHandle());
  if(code != CURLM_CALL_MULTI_PERFORM) {
    if(code != CURLM_OK) {
```

[↑ Back to docs](Multi_cpp_docs.md)

### `CURLM_OK`

```
  if(code != CURLM_CALL_MULTI_PERFORM) {
    if(code != CURLM_OK) {
      throw curlpp::RuntimeError(curl_multi_strerror(code));
```

[↑ Back to docs](Multi_cpp_docs.md)

### `CURLMcode`

```
{
  CURLMcode code = curl_multi_add_handle(mMultiHandle, handle->getHandle());
  if(code != CURLM_CALL_MULTI_PERFORM) {
```

[↑ Back to docs](Multi_cpp_docs.md)

### `CURLMsg`

```
{
  CURLMsg * msg; /* for picking up messages with the transfer status */
  
```

[↑ Back to docs](Multi_cpp_docs.md)

### `Copyright`

```
/*
 *    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
 *    
```

[↑ Back to docs](Multi_cpp_docs.md)

### `charge`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](Multi_cpp_docs.md)

### `code`

```
{
  CURLMcode code = curl_multi_add_handle(mMultiHandle, handle->getHandle());
  if(code != CURLM_CALL_MULTI_PERFORM) {
```

[↑ Back to docs](Multi_cpp_docs.md)

### `conditions`

```
 *    and to permit persons to whom the Software is furnished to do so, 
 *    subject to the following conditions:
 *    
```

[↑ Back to docs](Multi_cpp_docs.md)

### `const`

```
  {
    std::map<CURL *, const curlpp::Easy *>::iterator handle = mHandles.begin();
    curl_multi_remove_handle(mMultiHandle, handle->second->getHand...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `copies`

```
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish, distribute, sublicense, and/or sell copies of the Software,
...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `copy`

```
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
 *    (c...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `copyright`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Multi_cpp_docs.md)

### `curl_multi_add_handle`

```
{
  CURLMcode code = curl_multi_add_handle(mMultiHandle, handle->getHandle());
  if(code != CURLM_CALL_MULTI_PERFORM) {
```

[↑ Back to docs](Multi_cpp_docs.md)

### `curl_multi_cleanup`

```

  curl_multi_cleanup(mMultiHandle);
}
```

[↑ Back to docs](Multi_cpp_docs.md)

### `curl_multi_fdset`

```
{
  CURLMcode code = curl_multi_fdset(mMultiHandle, read, write, exc, max);
  if(code != CURLM_CALL_MULTI_PERFORM) {
```

[↑ Back to docs](Multi_cpp_docs.md)

### `curl_multi_info_read`

```
  Msgs result;
  while ((msg = curl_multi_info_read(mMultiHandle, &msgsInQueue)) != NULL) {
    Multi::Info inf;
```

[↑ Back to docs](Multi_cpp_docs.md)

### `curl_multi_init`

```
{
  mMultiHandle = curl_multi_init();
  runtimeAssert("Error when trying to curl_multi_init() a handle", mMultiHandle != NULL);
```

[↑ Back to docs](Multi_cpp_docs.md)

### `curl_multi_perform`

```
{
  CURLMcode code = curl_multi_perform(mMultiHandle, nbHandles);
  if(code == CURLM_CALL_MULTI_PERFORM) {
```

[↑ Back to docs](Multi_cpp_docs.md)

### `curl_multi_remove_handle`

```
    std::map<CURL *, const curlpp::Easy *>::iterator handle = mHandles.begin();
    curl_multi_remove_handle(mMultiHandle, handle->second->getHandle()...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `curl_multi_strerror`

```
    if(code != CURLM_OK) {
      throw curlpp::RuntimeError(curl_multi_strerror(code));
    }
```

[↑ Back to docs](Multi_cpp_docs.md)

### `curlpp`

```
 *    a copy of this software and associated documentation files 
 *    (curlpp), to deal in the Software without restriction, 
 *    including withou...
```

[↑ Back to docs](Multi_cpp_docs.md)


## D

### `DAMAGES`

```
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `DEALINGS`

```
 *    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
 *    SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
 */
```

[↑ Back to docs](Multi_cpp_docs.md)

### `data`

```
    inf.msg = msg->msg;
    inf.code = msg->data.result;
    result.push_back(std::make_pair(mHandles[msg->easy_handle],inf));
```

[↑ Back to docs](Multi_cpp_docs.md)

### `deal`

```
 *    a copy of this software and associated documentation files 
 *    (curlpp), to deal in the Software without restriction, 
 *    including withou...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `distribute`

```
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish, distribute, sublicense, and/or sell copies of the Software,
...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `documentation`

```
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
 *    (c...
```

[↑ Back to docs](Multi_cpp_docs.md)


## E

### `EVENT`

```
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR A...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `EXPRESS`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Multi_cpp_docs.md)

### `Easy`

```

#include "curlpp/Easy.hpp"
#include "curlpp/Exception.hpp"
```

[↑ Back to docs](Multi_cpp_docs.md)

### `Error`

```
  mMultiHandle = curl_multi_init();
  runtimeAssert("Error when trying to curl_multi_init() a handle", mMultiHandle != NULL);
}
```

[↑ Back to docs](Multi_cpp_docs.md)

### `Exception`

```
#include "curlpp/Easy.hpp"
#include "curlpp/Exception.hpp"
#include "curlpp/Multi.hpp"
```

[↑ Back to docs](Multi_cpp_docs.md)

### `easy`

```
{
  // remove all the remaining easy handles
  while (!mHandles.empty()) 
```

[↑ Back to docs](Multi_cpp_docs.md)

### `easy_handle`

```
    inf.code = msg->data.result;
    result.push_back(std::make_pair(mHandles[msg->easy_handle],inf));
  }
```

[↑ Back to docs](Multi_cpp_docs.md)

### `empty`

```
  // remove all the remaining easy handles
  while (!mHandles.empty()) 
  {
```

[↑ Back to docs](Multi_cpp_docs.md)

### `erase`

```
    curl_multi_remove_handle(mMultiHandle, handle->second->getHandle());
    mHandles.erase(handle);
  }
```

[↑ Back to docs](Multi_cpp_docs.md)

### `exc`

```
void
curlpp::Multi::fdset(fd_set * read, fd_set * write, fd_set * exc, int * max)
{
```

[↑ Back to docs](Multi_cpp_docs.md)


## F

### `FITNESS`

```
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    I...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `FOR`

```
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    I...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `FROM`

```
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
 *    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
 *...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `false`

```
  if(code == CURLM_CALL_MULTI_PERFORM) {
    return false;
  }
```

[↑ Back to docs](Multi_cpp_docs.md)

### `fd_set`

```
void
curlpp::Multi::fdset(fd_set * read, fd_set * write, fd_set * exc, int * max)
{
```

[↑ Back to docs](Multi_cpp_docs.md)

### `fdset`

```
void
curlpp::Multi::fdset(fd_set * read, fd_set * write, fd_set * exc, int * max)
{
```

[↑ Back to docs](Multi_cpp_docs.md)

### `files`

```
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
 *    (c...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `following`

```
 *    and to permit persons to whom the Software is furnished to do so, 
 *    subject to the following conditions:
 *    
```

[↑ Back to docs](Multi_cpp_docs.md)

### `for`

```
bool
curlpp::Multi::perform(int * nbHandles)
{
```

[↑ Back to docs](Multi_cpp_docs.md)

### `free`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](Multi_cpp_docs.md)

### `furnished`

```
 *    publish, distribute, sublicense, and/or sell copies of the Software,
 *    and to permit persons to whom the Software is furnished to do so, 
 *...
```

[↑ Back to docs](Multi_cpp_docs.md)


## G

### `granted`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](Multi_cpp_docs.md)


## H

### `HOLDERS`

```
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR A...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `handle`

```
  mMultiHandle = curl_multi_init();
  runtimeAssert("Error when trying to curl_multi_init() a handle", mMultiHandle != NULL);
}
```

[↑ Back to docs](Multi_cpp_docs.md)

### `handles`

```
{
  // remove all the remaining easy handles
  while (!mHandles.empty()) 
```

[↑ Back to docs](Multi_cpp_docs.md)

### `hereby`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](Multi_cpp_docs.md)

### `hpp`

```

#include "curlpp/Easy.hpp"
#include "curlpp/Exception.hpp"
```

[↑ Back to docs](Multi_cpp_docs.md)


## I

### `IMPLIED`

```
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    M...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `INCLUDING`

```
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    M...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `Info`

```
  while ((msg = curl_multi_info_read(mMultiHandle, &msgsInQueue)) != NULL) {
    Multi::Info inf;
    inf.msg = msg->msg;
```

[↑ Back to docs](Multi_cpp_docs.md)

### `include`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Multi_cpp_docs.md)

### `included`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Multi_cpp_docs.md)

### `including`

```
 *    (curlpp), to deal in the Software without restriction, 
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `inf`

```
curlpp::Multi::Msgs
curlpp::Multi::info()
{
```

[↑ Back to docs](Multi_cpp_docs.md)

### `info`

```
curlpp::Multi::Msgs
curlpp::Multi::info()
{
```

[↑ Back to docs](Multi_cpp_docs.md)

### `insert`

```
  }
  mHandles.insert(std::make_pair(handle->getHandle(),handle));
}
```

[↑ Back to docs](Multi_cpp_docs.md)

### `int`

```
bool
curlpp::Multi::perform(int * nbHandles)
{
```

[↑ Back to docs](Multi_cpp_docs.md)

### `iterator`

```
  {
    std::map<CURL *, const curlpp::Easy *>::iterator handle = mHandles.begin();
    curl_multi_remove_handle(mMultiHandle, handle->second->getHand...
```

[↑ Back to docs](Multi_cpp_docs.md)


## J

### `Jean`

```
/*
 *    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
 *    
```

[↑ Back to docs](Multi_cpp_docs.md)


## K

### `KIND`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Multi_cpp_docs.md)


## L

### `LIABILITY`

```
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `LIABLE`

```
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR A...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `LIMITED`

```
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    M...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `LaPierre`

```
/*
 *    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
 *    
```

[↑ Back to docs](Multi_cpp_docs.md)

### `limitation`

```
 *    (curlpp), to deal in the Software without restriction, 
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish...
```

[↑ Back to docs](Multi_cpp_docs.md)


## M

### `MERCHANTABILITY`

```
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    I...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `Msgs`

```

curlpp::Multi::Msgs
curlpp::Multi::info()
```

[↑ Back to docs](Multi_cpp_docs.md)

### `Multi`

```
#include "curlpp/Exception.hpp"
#include "curlpp/Multi.hpp"

```

[↑ Back to docs](Multi_cpp_docs.md)

### `make_pair`

```
  }
  mHandles.insert(std::make_pair(handle->getHandle(),handle));
}
```

[↑ Back to docs](Multi_cpp_docs.md)

### `map`

```
  {
    std::map<CURL *, const curlpp::Easy *>::iterator handle = mHandles.begin();
    curl_multi_remove_handle(mMultiHandle, handle->second->getHand...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `max`

```
void
curlpp::Multi::fdset(fd_set * read, fd_set * write, fd_set * exc, int * max)
{
```

[↑ Back to docs](Multi_cpp_docs.md)

### `merge`

```
 *    (curlpp), to deal in the Software without restriction, 
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `messages`

```
{
  CURLMsg * msg; /* for picking up messages with the transfer status */
  
```

[↑ Back to docs](Multi_cpp_docs.md)

### `modify`

```
 *    (curlpp), to deal in the Software without restriction, 
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `msg`

```
{
  CURLMsg * msg; /* for picking up messages with the transfer status */
  
```

[↑ Back to docs](Multi_cpp_docs.md)


## N

### `NONINFRINGEMENT`

```
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    I...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `NOT`

```
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    M...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `NULL`

```
  mMultiHandle = curl_multi_init();
  runtimeAssert("Error when trying to curl_multi_init() a handle", mMultiHandle != NULL);
}
```

[↑ Back to docs](Multi_cpp_docs.md)

### `notice`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Multi_cpp_docs.md)


## O

### `OTHER`

```
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `OTHERWISE`

```
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
 *    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
 *...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `OUT`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Multi_cpp_docs.md)

### `obtaining`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](Multi_cpp_docs.md)


## P

### `PARTICULAR`

```
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    I...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `PROVIDED`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Multi_cpp_docs.md)

### `PURPOSE`

```
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    I...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `Permission`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](Multi_cpp_docs.md)

### `Philippe`

```
/*
 *    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
 *    
```

[↑ Back to docs](Multi_cpp_docs.md)

### `perform`

```
bool
curlpp::Multi::perform(int * nbHandles)
{
```

[↑ Back to docs](Multi_cpp_docs.md)

### `permission`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Multi_cpp_docs.md)

### `permit`

```
 *    publish, distribute, sublicense, and/or sell copies of the Software,
 *    and to permit persons to whom the Software is furnished to do so, 
 *...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `person`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](Multi_cpp_docs.md)

### `persons`

```
 *    publish, distribute, sublicense, and/or sell copies of the Software,
 *    and to permit persons to whom the Software is furnished to do so, 
 *...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `picking`

```
{
  CURLMsg * msg; /* for picking up messages with the transfer status */
  
```

[↑ Back to docs](Multi_cpp_docs.md)

### `portions`

```
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
 *    
```

[↑ Back to docs](Multi_cpp_docs.md)

### `publish`

```
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish, distribute, sublicense, and/or sell copies of the Software,
...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `push_back`

```
    inf.code = msg->data.result;
    result.push_back(std::make_pair(mHandles[msg->easy_handle],inf));
  }
```

[↑ Back to docs](Multi_cpp_docs.md)


## R

### `RuntimeError`

```
    if(code != CURLM_OK) {
      throw curlpp::RuntimeError(curl_multi_strerror(code));
    }
```

[↑ Back to docs](Multi_cpp_docs.md)

### `read`

```
void
curlpp::Multi::fdset(fd_set * read, fd_set * write, fd_set * exc, int * max)
{
```

[↑ Back to docs](Multi_cpp_docs.md)

### `remaining`

```
{
  // remove all the remaining easy handles
  while (!mHandles.empty()) 
```

[↑ Back to docs](Multi_cpp_docs.md)

### `remove`

```
{
  // remove all the remaining easy handles
  while (!mHandles.empty()) 
```

[↑ Back to docs](Multi_cpp_docs.md)

### `restriction`

```
 *    a copy of this software and associated documentation files 
 *    (curlpp), to deal in the Software without restriction, 
 *    including withou...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `result`

```
  int msgsInQueue;
  Msgs result;
  while ((msg = curl_multi_info_read(mMultiHandle, &msgsInQueue)) != NULL) {
```

[↑ Back to docs](Multi_cpp_docs.md)

### `return`

```
  if(code == CURLM_CALL_MULTI_PERFORM) {
    return false;
  }
```

[↑ Back to docs](Multi_cpp_docs.md)

### `rights`

```
 *    (curlpp), to deal in the Software without restriction, 
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish...
```

[↑ Back to docs](Multi_cpp_docs.md)


## S

### `SHALL`

```
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR A...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `SOFTWARE`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Multi_cpp_docs.md)

### `Software`

```
 *    a copy of this software and associated documentation files 
 *    (curlpp), to deal in the Software without restriction, 
 *    including withou...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `second`

```
    std::map<CURL *, const curlpp::Easy *>::iterator handle = mHandles.begin();
    curl_multi_remove_handle(mMultiHandle, handle->second->getHandle()...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `sell`

```
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish, distribute, sublicense, and/or sell copies of the Software,
...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `shall`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Multi_cpp_docs.md)

### `software`

```
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
 *    (c...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `status`

```
{
  CURLMsg * msg; /* for picking up messages with the transfer status */
  
```

[↑ Back to docs](Multi_cpp_docs.md)

### `std`

```
  {
    std::map<CURL *, const curlpp::Easy *>::iterator handle = mHandles.begin();
    curl_multi_remove_handle(mMultiHandle, handle->second->getHand...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `subject`

```
 *    and to permit persons to whom the Software is furnished to do so, 
 *    subject to the following conditions:
 *    
```

[↑ Back to docs](Multi_cpp_docs.md)

### `sublicense`

```
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish, distribute, sublicense, and/or sell copies of the Software,
...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `substantial`

```
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
 *    
```

[↑ Back to docs](Multi_cpp_docs.md)


## T

### `THE`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Multi_cpp_docs.md)

### `TORT`

```
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
 *    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
 *...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `The`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Multi_cpp_docs.md)

### `the`

```
 *    a copy of this software and associated documentation files 
 *    (curlpp), to deal in the Software without restriction, 
 *    including withou...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `this`

```
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
 *    (c...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `throw`

```
    if(code != CURLM_OK) {
      throw curlpp::RuntimeError(curl_multi_strerror(code));
    }
```

[↑ Back to docs](Multi_cpp_docs.md)

### `transfer`

```
{
  CURLMsg * msg; /* for picking up messages with the transfer status */
  
```

[↑ Back to docs](Multi_cpp_docs.md)

### `true`

```

  return true;
}
```

[↑ Back to docs](Multi_cpp_docs.md)

### `trying`

```
  mMultiHandle = curl_multi_init();
  runtimeAssert("Error when trying to curl_multi_init() a handle", mMultiHandle != NULL);
}
```

[↑ Back to docs](Multi_cpp_docs.md)


## U

### `USE`

```
 *    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
 *    SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
 */
```

[↑ Back to docs](Multi_cpp_docs.md)

### `use`

```
 *    (curlpp), to deal in the Software without restriction, 
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish...
```

[↑ Back to docs](Multi_cpp_docs.md)


## V

### `void`

```

void
curlpp::Multi::add(const curlpp::Easy * handle)
```

[↑ Back to docs](Multi_cpp_docs.md)


## W

### `WARRANTIES`

```
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    M...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `WARRANTY`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Multi_cpp_docs.md)

### `WHETHER`

```
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `WITH`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Multi_cpp_docs.md)

### `WITHOUT`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Multi_cpp_docs.md)

### `when`

```
  mMultiHandle = curl_multi_init();
  runtimeAssert("Error when trying to curl_multi_init() a handle", mMultiHandle != NULL);
}
```

[↑ Back to docs](Multi_cpp_docs.md)

### `while`

```
  // remove all the remaining easy handles
  while (!mHandles.empty()) 
  {
```

[↑ Back to docs](Multi_cpp_docs.md)

### `whom`

```
 *    publish, distribute, sublicense, and/or sell copies of the Software,
 *    and to permit persons to whom the Software is furnished to do so, 
 *...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `with`

```
 *    a copy of this software and associated documentation files 
 *    (curlpp), to deal in the Software without restriction, 
 *    including withou...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `without`

```
 *    a copy of this software and associated documentation files 
 *    (curlpp), to deal in the Software without restriction, 
 *    including withou...
```

[↑ Back to docs](Multi_cpp_docs.md)

### `write`

```
void
curlpp::Multi::fdset(fd_set * read, fd_set * write, fd_set * exc, int * max)
{
```

[↑ Back to docs](Multi_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
