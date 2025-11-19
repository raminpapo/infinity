# Keywords Index: Exception.cpp

**Source:** `third_party/curlpp/src/curlpp/Exception.cpp`
**Total Keywords:** 136

---


## A

### `ACTION`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `AND`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `ANY`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_cpp_docs.md)

### `ARISING`

```
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*   ...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `AUTHORS`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `above`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_cpp_docs.md)

### `all`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_cpp_docs.md)

### `and`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `any`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_cpp_docs.md)

### `associated`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `available`

```
curlpp::NotAvailable::NotAvailable()
    : curlpp::LogicError("This option was not available at compile time.")
{};
```

[↑ Back to docs](Exception_cpp_docs.md)


## B

### `BUT`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `Barrette`

```
/*
*    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
*    
```

[↑ Back to docs](Exception_cpp_docs.md)

### `bool`

```

void curlpp::runtimeAssert(const std::string & reason, bool isOkay)
{
```

[↑ Back to docs](Exception_cpp_docs.md)


## C

### `CLAIM`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `CONNECTION`

```
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*   ...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `CONTRACT`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `COPYRIGHT`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `CURLE_OK`

```
{
  if (code != CURLE_OK)
    throw curlpp::LibcurlRuntimeError(reason, code);
```

[↑ Back to docs](Exception_cpp_docs.md)

### `CURLcode`

```

curlpp::LibcurlRuntimeError::LibcurlRuntimeError(const std::string & reason, CURLcode code)
    : curlpp::RuntimeError(reason)
```

[↑ Back to docs](Exception_cpp_docs.md)

### `CallbackExceptionBase`

```

curlpp::CallbackExceptionBase::CallbackExceptionBase() 
  : RuntimeError("Exception thrown within a callback")
```

[↑ Back to docs](Exception_cpp_docs.md)

### `Copyright`

```
/*
*    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
*    
```

[↑ Back to docs](Exception_cpp_docs.md)

### `c_str`

```
{
  curlpp::libcurlRuntimeAssert(reason.c_str(), code);
}
```

[↑ Back to docs](Exception_cpp_docs.md)

### `callback`

```
curlpp::UnknowException::UnknowException() 
  : curlpp::RuntimeError("An unknown exception was thrown within a callback")
{}
```

[↑ Back to docs](Exception_cpp_docs.md)

### `char`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_cpp_docs.md)

### `charge`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_cpp_docs.md)

### `code`

```

curlpp::LibcurlRuntimeError::LibcurlRuntimeError(const std::string & reason, CURLcode code)
    : curlpp::RuntimeError(reason)
```

[↑ Back to docs](Exception_cpp_docs.md)

### `compile`

```
curlpp::NotAvailable::NotAvailable()
    : curlpp::LogicError("This option was not available at compile time.")
{};
```

[↑ Back to docs](Exception_cpp_docs.md)

### `conditions`

```
*    and to permit persons to whom the Software is furnished to do so, 
*    subject to the following conditions:
*    
```

[↑ Back to docs](Exception_cpp_docs.md)

### `const`

```

curlpp::RuntimeError::RuntimeError(const char * reason)
  : std::runtime_error(std::string(reason))
```

[↑ Back to docs](Exception_cpp_docs.md)

### `copies`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `copy`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `copyright`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_cpp_docs.md)

### `curlpp`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](Exception_cpp_docs.md)


## D

### `DAMAGES`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `DEALINGS`

```
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*    SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
*/
```

[↑ Back to docs](Exception_cpp_docs.md)

### `deal`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `distribute`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `documentation`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](Exception_cpp_docs.md)


## E

### `EVENT`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `EXPRESS`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_cpp_docs.md)

### `Exception`

```

#include "curlpp/Exception.hpp"

```

[↑ Back to docs](Exception_cpp_docs.md)

### `exception`

```
curlpp::UnknowException::UnknowException() 
  : curlpp::RuntimeError("An unknown exception was thrown within a callback")
{}
```

[↑ Back to docs](Exception_cpp_docs.md)


## F

### `FITNESS`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `FOR`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `FROM`

```
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*   ...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `files`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `following`

```
*    and to permit persons to whom the Software is furnished to do so, 
*    subject to the following conditions:
*    
```

[↑ Back to docs](Exception_cpp_docs.md)

### `free`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_cpp_docs.md)

### `furnished`

```
*    publish, distribute, sublicense, and/or sell copies of the Software,
*    and to permit persons to whom the Software is furnished to do so, 
*   ...
```

[↑ Back to docs](Exception_cpp_docs.md)


## G

### `granted`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_cpp_docs.md)


## H

### `HOLDERS`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `hereby`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_cpp_docs.md)

### `hpp`

```

#include "curlpp/Exception.hpp"

```

[↑ Back to docs](Exception_cpp_docs.md)


## I

### `IMPLIED`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `INCLUDING`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `include`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_cpp_docs.md)

### `included`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_cpp_docs.md)

### `including`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](Exception_cpp_docs.md)


## J

### `Jean`

```
/*
*    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
*    
```

[↑ Back to docs](Exception_cpp_docs.md)


## K

### `KIND`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_cpp_docs.md)


## L

### `LIABILITY`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `LIABLE`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `LIMITED`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `LaPierre`

```
/*
*    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
*    
```

[↑ Back to docs](Exception_cpp_docs.md)

### `LibcurlLogicError`

```

curlpp::LibcurlLogicError::LibcurlLogicError(const std::string & reason, CURLcode code)
    : curlpp::LogicError(reason)
```

[↑ Back to docs](Exception_cpp_docs.md)

### `LibcurlRuntimeError`

```

curlpp::LibcurlRuntimeError::LibcurlRuntimeError(const std::string & reason, CURLcode code)
    : curlpp::RuntimeError(reason)
```

[↑ Back to docs](Exception_cpp_docs.md)

### `LogicError`

```

curlpp::LogicError::~LogicError() throw()
{}
```

[↑ Back to docs](Exception_cpp_docs.md)

### `limitation`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `logic_error`

```
curlpp::LogicError::LogicError(const char * reason)
    : std::logic_error(std::string(reason))
{}
```

[↑ Back to docs](Exception_cpp_docs.md)


## M

### `MERCHANTABILITY`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `merge`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `modify`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](Exception_cpp_docs.md)


## N

### `NONINFRINGEMENT`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `NOT`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `NotAvailable`

```

curlpp::NotAvailable::NotAvailable()
    : curlpp::LogicError("This option was not available at compile time.")
```

[↑ Back to docs](Exception_cpp_docs.md)

### `not`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_cpp_docs.md)

### `notice`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_cpp_docs.md)


## O

### `OTHER`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `OTHERWISE`

```
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*   ...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `OUT`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_cpp_docs.md)

### `obtaining`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_cpp_docs.md)

### `option`

```
curlpp::NotAvailable::NotAvailable()
    : curlpp::LogicError("This option was not available at compile time.")
{};
```

[↑ Back to docs](Exception_cpp_docs.md)

### `other`

```
    
curlpp::CallbackExceptionBase::CallbackExceptionBase(const CallbackExceptionBase & other) 
  : RuntimeError(other)
```

[↑ Back to docs](Exception_cpp_docs.md)


## P

### `PARTICULAR`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `PROVIDED`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_cpp_docs.md)

### `PURPOSE`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `Permission`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_cpp_docs.md)

### `Philippe`

```
/*
*    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
*    
```

[↑ Back to docs](Exception_cpp_docs.md)

### `permission`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_cpp_docs.md)

### `permit`

```
*    publish, distribute, sublicense, and/or sell copies of the Software,
*    and to permit persons to whom the Software is furnished to do so, 
*   ...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `person`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_cpp_docs.md)

### `persons`

```
*    publish, distribute, sublicense, and/or sell copies of the Software,
*    and to permit persons to whom the Software is furnished to do so, 
*   ...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `portions`

```
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
*    
```

[↑ Back to docs](Exception_cpp_docs.md)

### `publish`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](Exception_cpp_docs.md)


## R

### `RuntimeError`

```

curlpp::RuntimeError::~RuntimeError() throw()
{}
```

[↑ Back to docs](Exception_cpp_docs.md)

### `reason`

```

curlpp::RuntimeError::RuntimeError(const char * reason)
  : std::runtime_error(std::string(reason))
```

[↑ Back to docs](Exception_cpp_docs.md)

### `restriction`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `return`

```
{
   return mCode;
}
```

[↑ Back to docs](Exception_cpp_docs.md)

### `rights`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `runtime_error`

```
curlpp::RuntimeError::RuntimeError(const char * reason)
  : std::runtime_error(std::string(reason))
{}
```

[↑ Back to docs](Exception_cpp_docs.md)


## S

### `SHALL`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `SOFTWARE`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_cpp_docs.md)

### `Software`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `sell`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `shall`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_cpp_docs.md)

### `software`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `std`

```
curlpp::RuntimeError::RuntimeError(const char * reason)
  : std::runtime_error(std::string(reason))
{}
```

[↑ Back to docs](Exception_cpp_docs.md)

### `string`

```
curlpp::RuntimeError::RuntimeError(const char * reason)
  : std::runtime_error(std::string(reason))
{}
```

[↑ Back to docs](Exception_cpp_docs.md)

### `subject`

```
*    and to permit persons to whom the Software is furnished to do so, 
*    subject to the following conditions:
*    
```

[↑ Back to docs](Exception_cpp_docs.md)

### `sublicense`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `substantial`

```
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
*    
```

[↑ Back to docs](Exception_cpp_docs.md)


## T

### `THE`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_cpp_docs.md)

### `TORT`

```
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*   ...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `The`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_cpp_docs.md)

### `This`

```
curlpp::NotAvailable::NotAvailable()
    : curlpp::LogicError("This option was not available at compile time.")
{};
```

[↑ Back to docs](Exception_cpp_docs.md)

### `the`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `this`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `throw`

```

curlpp::RuntimeError::~RuntimeError() throw()
{}
```

[↑ Back to docs](Exception_cpp_docs.md)

### `thrown`

```
curlpp::UnknowException::UnknowException() 
  : curlpp::RuntimeError("An unknown exception was thrown within a callback")
{}
```

[↑ Back to docs](Exception_cpp_docs.md)

### `time`

```

curlpp::RuntimeError::~RuntimeError() throw()
{}
```

[↑ Back to docs](Exception_cpp_docs.md)


## U

### `USE`

```
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*    SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
*/
```

[↑ Back to docs](Exception_cpp_docs.md)

### `UnknowException`

```

curlpp::UnknowException::UnknowException() 
  : curlpp::RuntimeError("An unknown exception was thrown within a callback")
```

[↑ Back to docs](Exception_cpp_docs.md)

### `UnsetOption`

```

curlpp::UnsetOption::UnsetOption(const std::string & reason)
    : curlpp::RuntimeError(reason)
```

[↑ Back to docs](Exception_cpp_docs.md)

### `unknown`

```
curlpp::UnknowException::UnknowException() 
  : curlpp::RuntimeError("An unknown exception was thrown within a callback")
{}
```

[↑ Back to docs](Exception_cpp_docs.md)

### `use`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](Exception_cpp_docs.md)


## V

### `void`

```

void curlpp::libcurlRuntimeAssert(const std::string & reason, CURLcode code)
{
```

[↑ Back to docs](Exception_cpp_docs.md)


## W

### `WARRANTIES`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `WARRANTY`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_cpp_docs.md)

### `WHETHER`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `WITH`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_cpp_docs.md)

### `WITHOUT`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_cpp_docs.md)

### `was`

```
curlpp::NotAvailable::NotAvailable()
    : curlpp::LogicError("This option was not available at compile time.")
{};
```

[↑ Back to docs](Exception_cpp_docs.md)

### `whom`

```
*    publish, distribute, sublicense, and/or sell copies of the Software,
*    and to permit persons to whom the Software is furnished to do so, 
*   ...
```

[↑ Back to docs](Exception_cpp_docs.md)

### `within`

```
curlpp::UnknowException::UnknowException() 
  : curlpp::RuntimeError("An unknown exception was thrown within a callback")
{}
```

[↑ Back to docs](Exception_cpp_docs.md)

### `without`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](Exception_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
