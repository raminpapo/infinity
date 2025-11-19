# Keywords Index: SmartPtr.hpp

**Source:** `third_party/curlpp/include/utilspp/SmartPtr.hpp`
**Total Keywords:** 146

---


## A

### `ACTION`

```
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `AND`

```
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    I...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `ANY`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `ARISING`

```
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
 *    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
 *...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `AUTHORS`

```
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR A...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `above`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `all`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `and`

```
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
 *    (c...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `any`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `associated`

```
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
 *    (c...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## B

### `BUT`

```
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    M...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `Barrette`

```
/*
 *    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
 *    
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `body`

```
  public:
    CountingBody(ContentType * body) : mBody(body)
    {}
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `bool`

```

    bool operator==(const SharedPtr & other) const
    {
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## C

### `CLAIM`

```
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `CONNECTION`

```
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
 *    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
 *...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `CONTRACT`

```
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `COPYRIGHT`

```
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR A...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `ContentType`

```
  
  template <typename ContentType, typename CountPolicy = FastCount>
  class CountingBody : public utilspp::NonCopyable
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `Copyright`

```
/*
 *    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
 *    
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `CountPolicy`

```
  
  template <typename ContentType, typename CountPolicy = FastCount>
  class CountingBody : public utilspp::NonCopyable
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `CountingBody`

```
  template <typename ContentType, typename CountPolicy = FastCount>
  class CountingBody : public utilspp::NonCopyable
  {
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `CountingBodyPolicy`

```

  template <typename ContentType, typename CountingBodyPolicy = CountingBody>
  class SharedPtr
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `CountingPolicy`

```
  public:
    SharedPtr() : mContent(new CountingPolicy<ContentType>(NULL))
    {}
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `charge`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `class`

```
  template <typename Type = unsigned int>
  class FastCount
  {
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `conditions`

```
 *    and to permit persons to whom the Software is furnished to do so, 
 *    subject to the following conditions:
 *    
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `const`

```

    SharedPtr(const SharedPtr & other) : mContent(other.mContent)
    {
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `contain`

```

#define NULL_BODY_ERROR "the smart pointer contain a NULL pointer"

```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `content`

```

    explicit SharedPtr(ContentType * content) : mContent(new CountingBodyPolicy<ContentType>(content))
    {}
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `copies`

```
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish, distribute, sublicense, and/or sell copies of the Software,
...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `copy`

```
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
 *    (c...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `copyright`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `count`

```
  public:
    FastCount(Type count = 1) : mCount(count)
    {}
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `curlpp`

```
 *    a copy of this software and associated documentation files 
 *    (curlpp), to deal in the Software without restriction, 
 *    including withou...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## D

### `DAMAGES`

```
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `DEALINGS`

```
 *    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
 *    SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
 */
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `deal`

```
 *    a copy of this software and associated documentation files 
 *    (curlpp), to deal in the Software without restriction, 
 *    including withou...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `dec`

```

    void dec()
    {
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `define`

```
#ifndef UTILSPP_SMARTPTR_HPP
#define UTILSPP_SMARTPTR_HPP

```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `delete`

```
      if (mCount <= 0) {
	delete this;
      }
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `distribute`

```
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish, distribute, sublicense, and/or sell copies of the Software,
...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `documentation`

```
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
 *    (c...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## E

### `EVENT`

```
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR A...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `EXPRESS`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `explicit`

```

    explicit SharedPtr(ContentType * content) : mContent(new CountingBodyPolicy<ContentType>(content))
    {}
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## F

### `FITNESS`

```
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    I...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `FOR`

```
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    I...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `FROM`

```
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
 *    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
 *...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `FastCount`

```
  template <typename Type = unsigned int>
  class FastCount
  {
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `files`

```
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
 *    (c...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `following`

```
 *    and to permit persons to whom the Software is furnished to do so, 
 *    subject to the following conditions:
 *    
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `free`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `furnished`

```
 *    publish, distribute, sublicense, and/or sell copies of the Software,
 *    and to permit persons to whom the Software is furnished to do so, 
 *...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## G

### `get`

```

    ContentType * get()
    {
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `granted`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## H

### `HOLDERS`

```
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR A...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `hereby`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `hpp`

```
#include <stdexcept>
#include "NonCopyable.hpp"

```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## I

### `IMPLIED`

```
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    M...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `INCLUDING`

```
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    M...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `ifndef`

```

#ifndef UTILSPP_SMARTPTR_HPP
#define UTILSPP_SMARTPTR_HPP
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `inc`

```
 *    (curlpp), to deal in the Software without restriction, 
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `include`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `included`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `including`

```
 *    (curlpp), to deal in the Software without restriction, 
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `int`

```

#define NULL_BODY_ERROR "the smart pointer contain a NULL pointer"

```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## J

### `Jean`

```
/*
 *    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
 *    
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## K

### `KIND`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## L

### `LIABILITY`

```
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `LIABLE`

```
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR A...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `LIMITED`

```
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    M...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `LaPierre`

```
/*
 *    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
 *    
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `limitation`

```
 *    (curlpp), to deal in the Software without restriction, 
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## M

### `MERCHANTABILITY`

```
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    I...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `merge`

```
 *    (curlpp), to deal in the Software without restriction, 
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `modify`

```
 *    (curlpp), to deal in the Software without restriction, 
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## N

### `NONINFRINGEMENT`

```
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    I...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `NOT`

```
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    M...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `NULL`

```

#define NULL_BODY_ERROR "the smart pointer contain a NULL pointer"

```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `NULL_BODY_ERROR`

```

#define NULL_BODY_ERROR "the smart pointer contain a NULL pointer"

```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `NonCopyable`

```
#include <stdexcept>
#include "NonCopyable.hpp"

```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `namespace`

```

namespace utilspp
{
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `new`

```
  public:
    SharedPtr() : mContent(new CountingPolicy<ContentType>(NULL))
    {}
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `notice`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## O

### `OTHER`

```
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `OTHERWISE`

```
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
 *    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
 *...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `OUT`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `obtaining`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `operator`

```

    FastCount & operator++()
    {
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `other`

```

    SharedPtr(const SharedPtr & other) : mContent(other.mContent)
    {
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## P

### `PARTICULAR`

```
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    I...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `PROVIDED`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `PURPOSE`

```
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    I...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `Permission`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `Philippe`

```
/*
 *    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
 *    
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `permission`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `permit`

```
 *    publish, distribute, sublicense, and/or sell copies of the Software,
 *    and to permit persons to whom the Software is furnished to do so, 
 *...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `person`

```
 *    
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `persons`

```
 *    publish, distribute, sublicense, and/or sell copies of the Software,
 *    and to permit persons to whom the Software is furnished to do so, 
 *...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `pointer`

```

#define NULL_BODY_ERROR "the smart pointer contain a NULL pointer"

```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `portions`

```
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
 *    
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `private`

```

  private:
    Type mCount;
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `protected`

```

  protected:
    ~CountingBody()
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `public`

```
  {
  public:
    FastCount(Type count = 1) : mCount(count)
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `publish`

```
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish, distribute, sublicense, and/or sell copies of the Software,
...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## R

### `restriction`

```
 *    a copy of this software and associated documentation files 
 *    (curlpp), to deal in the Software without restriction, 
 *    including withou...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `return`

```
      mCount++;
      return *this;
    }
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `rights`

```
 *    (curlpp), to deal in the Software without restriction, 
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `runtime_error`

```
      if(mContent->get() == NULL) {
	throw std::runtime_error(NULL_BODY_ERROR);
      }
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## S

### `SHALL`

```
 *    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR A...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `SOFTWARE`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `SharedPtr`

```
  template <typename ContentType, typename CountingBodyPolicy = CountingBody>
  class SharedPtr
  {
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `Software`

```
 *    a copy of this software and associated documentation files 
 *    (curlpp), to deal in the Software without restriction, 
 *    including withou...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `sell`

```
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish, distribute, sublicense, and/or sell copies of the Software,
...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `shall`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `smart`

```

#define NULL_BODY_ERROR "the smart pointer contain a NULL pointer"

```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `software`

```
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
 *    (c...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `std`

```

#include <stdexcept>
#include "NonCopyable.hpp"
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `stdexcept`

```

#include <stdexcept>
#include "NonCopyable.hpp"
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `subject`

```
 *    and to permit persons to whom the Software is furnished to do so, 
 *    subject to the following conditions:
 *    
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `sublicense`

```
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish, distribute, sublicense, and/or sell copies of the Software,
...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `substantial`

```
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
 *    
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## T

### `THE`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `TORT`

```
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
 *    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
 *...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `The`

```
 *    
 *    The above copyright notice and this permission notice shall be included
 *    in all copies or substantial portions of the Software.
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `Type`

```

  template <typename Type = unsigned int>
  class FastCount
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `template`

```

  template <typename Type = unsigned int>
  class FastCount
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `the`

```
 *    a copy of this software and associated documentation files 
 *    (curlpp), to deal in the Software without restriction, 
 *    including withou...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `this`

```
 *    Permission is hereby granted, free of charge, to any person obtaining
 *    a copy of this software and associated documentation files 
 *    (c...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `throw`

```
      if(mContent->get() == NULL) {
	throw std::runtime_error(NULL_BODY_ERROR);
      }
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `typename`

```

  template <typename Type = unsigned int>
  class FastCount
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## U

### `USE`

```
 *    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
 *    SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
 */
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `UTILSPP_SMARTPTR_HPP`

```

#ifndef UTILSPP_SMARTPTR_HPP
#define UTILSPP_SMARTPTR_HPP
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `unsigned`

```

  template <typename Type = unsigned int>
  class FastCount
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `use`

```
 *    (curlpp), to deal in the Software without restriction, 
 *    including without limitation the rights to use, copy, modify, merge,
 *    publish...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `utilspp`

```

namespace utilspp
{
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## V

### `void`

```

    void inc()
    {
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


## W

### `WARRANTIES`

```
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
 *    M...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `WARRANTY`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `WHETHER`

```
 *    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
 *    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `WITH`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `WITHOUT`

```
 *    
 *    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 *    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `whom`

```
 *    publish, distribute, sublicense, and/or sell copies of the Software,
 *    and to permit persons to whom the Software is furnished to do so, 
 *...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)

### `without`

```
 *    a copy of this software and associated documentation files 
 *    (curlpp), to deal in the Software without restriction, 
 *    including withou...
```

[↑ Back to docs](SmartPtr_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
