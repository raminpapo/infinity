# Keywords Index: Exception.hpp

**Source:** `third_party/curlpp/include/curlpp/Exception.hpp`
**Total Keywords:** 213

---


## A

### `ACTION`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `AND`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `ANY`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_hpp_docs.md)

### `ARISING`

```
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*   ...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `AUTHORS`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `above`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `all`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `and`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `any`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_hpp_docs.md)

### `argument`

```
	*
	* This class takes a const std::string & as argument for it's parent: std::runtime_errors. 
	* This class is thrown when curlpp is encountering an...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `arguments`

```
	*
	* It takes a const char * and a CURLcode as arguments. This class is thrown when libcurl is
	* returning an error with a CURLcode, but for runtime...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `associated`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `available`

```
	* This exception is thrown when you try to instantiate an option 
	* that isn't available for your current libcURL version.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)


## B

### `BUT`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `Barrette`

```
/*
*    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
*    
```

[↑ Back to docs](Exception_hpp_docs.md)

### `because`

```
	* curlpp::LibcurlRuntimeError with the reason and the code. It's used 
	* in inline function, because throwing an exception is heavy in binary 
	* co...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `binary`

```
	* curlpp::LibcurlRuntimeError with the reason and the code. It's used 
	* in inline function, because throwing an exception is heavy in binary 
	* co...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `bool`

```

	void runtimeAssert(const std::string & reason, bool isOkay);
	void runtimeAssert(const char * reason, bool isOkay);
```

[↑ Back to docs](Exception_hpp_docs.md)

### `but`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](Exception_hpp_docs.md)


## C

### `CLAIM`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `CONNECTION`

```
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*   ...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `CONTRACT`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `COPYRIGHT`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `CURLE_OK`

```
	/**
	* if CURLcode is not equal to CURLE_OK, it throws a 
	* curlpp::LibcurlRuntimeError with the reason and the code. It's used 
```

[↑ Back to docs](Exception_hpp_docs.md)

### `CURLPP_EXCEPTION_HPP`

```

#ifndef CURLPP_EXCEPTION_HPP
#define CURLPP_EXCEPTION_HPP
```

[↑ Back to docs](Exception_hpp_docs.md)

### `CURLcode`

```
	*
	* It takes a const char * and a CURLcode as arguments. This class is thrown when libcurl is
	* returning an error with a CURLcode, but for runtime...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `CallbackException`

```

	class CallbackExceptionBase : public curlpp::RuntimeError
	{
```

[↑ Back to docs](Exception_hpp_docs.md)

### `CallbackExceptionBase`

```

	class CallbackExceptionBase : public curlpp::RuntimeError
	{
```

[↑ Back to docs](Exception_hpp_docs.md)

### `Copyright`

```
/*
*    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
*    
```

[↑ Back to docs](Exception_hpp_docs.md)

### `cURLpp`

```

namespace cURLpp = curlpp;

```

[↑ Back to docs](Exception_hpp_docs.md)

### `call`

```
	* This exception is thrown when an exception is thrown within
	* a callback without the curlpp::raiseException function.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `callback`

```
	* This exception is thrown when an exception is thrown within
	* a callback without the curlpp::raiseException function.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `callbacks`

```
	* This exception is thrown by the curlpp::raiseException function.
	* It's used to throw exceptions within callbacks
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `called`

```
	/**
	* This function is the function to be called within callbacks
	* if you want an exception to be thrown at the 
```

[↑ Back to docs](Exception_hpp_docs.md)

### `char`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_hpp_docs.md)

### `charge`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_hpp_docs.md)

### `class`

```
	/**
	* This class is a parent to all curlpp's RuntimeErrors.
	*
```

[↑ Back to docs](Exception_hpp_docs.md)

### `clone`

```
		virtual void throwMe() = 0;
		virtual CallbackExceptionBase * clone() = 0;

```

[↑ Back to docs](Exception_hpp_docs.md)

### `code`

```
	*
	* It takes a const char * and a CURLcode as arguments. This class is thrown when libcurl is
	* returning an error with a CURLcode, but for runtime...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `conditions`

```
*    and to permit persons to whom the Software is furnished to do so, 
*    subject to the following conditions:
*    
```

[↑ Back to docs](Exception_hpp_docs.md)

### `considerations`

```
	* This class is thrown when curlpp is encountering an error, but for runtime 
	* considerations, "unpredictable" by the library user.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `const`

```
	*
	* This class takes a const std::string & as argument for it's parent: std::runtime_errors. 
	* This class is thrown when curlpp is encountering an...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `copies`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `copy`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `copyright`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `curl`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `curlpp`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `current`

```
	* This exception is thrown when you try to instantiate an option 
	* that isn't available for your current libcURL version.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)


## D

### `DAMAGES`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `DEALINGS`

```
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*    SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `deal`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `define`

```
#ifndef CURLPP_EXCEPTION_HPP
#define CURLPP_EXCEPTION_HPP

```

[↑ Back to docs](Exception_hpp_docs.md)

### `derived`

```
	/**
	* This is a class derived from curlpp::RuntimeError.
	*
```

[↑ Back to docs](Exception_hpp_docs.md)

### `distribute`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `documentation`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `don`

```
	* in inline function, because throwing an exception is heavy in binary 
	* code, something we don't want in inline functions.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)


## E

### `EVENT`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `EXPRESS`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_hpp_docs.md)

### `Easy`

```
	* if you want an exception to be thrown at the 
	* curlpp::Easy::perform function call level.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `ExceptionType`

```

	template<typename ExceptionType>
	class CallbackException : public CallbackExceptionBase
```

[↑ Back to docs](Exception_hpp_docs.md)

### `encountering`

```
	* This class takes a const std::string & as argument for it's parent: std::runtime_errors. 
	* This class is thrown when curlpp is encountering an er...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `endif`

```

#endif // #ifndef CURLPP_EXCEPTION_HPP

```

[↑ Back to docs](Exception_hpp_docs.md)

### `equal`

```
	/**
	* if CURLcode is not equal to CURLE_OK, it throws a 
	* curlpp::LibcurlRuntimeError with the reason and the code. It's used 
```

[↑ Back to docs](Exception_hpp_docs.md)

### `error`

```
	*
	* This class takes a const std::string & as argument for it's parent: std::runtime_errors. 
	* This class is thrown when curlpp is encountering an...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `exception`

```
	/**
	* This exception is thrown when you try to retreive a value for an
	* unset option.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `exceptions`

```
	* This exception is thrown by the curlpp::raiseException function.
	* It's used to throw exceptions within callbacks
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)


## F

### `FITNESS`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `FOR`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `FROM`

```
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*   ...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `false`

```
	/**
	* if isOkay is false, it throws a curlpp::RuntimeError 
	* with the reason. It's used in inline function, because throwing 
```

[↑ Back to docs](Exception_hpp_docs.md)

### `files`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `following`

```
*    and to permit persons to whom the Software is furnished to do so, 
*    subject to the following conditions:
*    
```

[↑ Back to docs](Exception_hpp_docs.md)

### `for`

```
	*
	* This class takes a const std::string & as argument for it's parent: std::runtime_errors. 
	* This class is thrown when curlpp is encountering an...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `free`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_hpp_docs.md)

### `from`

```
	/**
	* This is a class derived from curlpp::RuntimeError.
	*
```

[↑ Back to docs](Exception_hpp_docs.md)

### `function`

```
	* This exception is thrown when an exception is thrown within
	* a callback without the curlpp::raiseException function.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `functions`

```
	* in inline function, because throwing an exception is heavy in binary 
	* code, something we don't want in inline functions.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `furnished`

```
*    publish, distribute, sublicense, and/or sell copies of the Software,
*    and to permit persons to whom the Software is furnished to do so, 
*   ...
```

[↑ Back to docs](Exception_hpp_docs.md)


## G

### `granted`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_hpp_docs.md)


## H

### `HOLDERS`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `heavy`

```
	* curlpp::LibcurlRuntimeError with the reason and the code. It's used 
	* in inline function, because throwing an exception is heavy in binary 
	* co...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `hereby`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_hpp_docs.md)


## I

### `IMPLIED`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `INCLUDING`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `ifndef`

```

#ifndef CURLPP_EXCEPTION_HPP
#define CURLPP_EXCEPTION_HPP
```

[↑ Back to docs](Exception_hpp_docs.md)

### `include`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `included`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `including`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `inline`

```
	* curlpp::LibcurlRuntimeError with the reason and the code. It's used 
	* in inline function, because throwing an exception is heavy in binary 
	* co...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `instantiate`

```
	/**
	* This exception is thrown when you try to instantiate an option 
	* that isn't available for your current libcURL version.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `is`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_hpp_docs.md)

### `is_true`

```
	/**
	* if is_true is false, it throws a curlpp::LogicError with 
	* the reason. It's used in inline function, because throwing 
```

[↑ Back to docs](Exception_hpp_docs.md)

### `isn`

```
	* This exception is thrown when you try to instantiate an option 
	* that isn't available for your current libcURL version.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)


## J

### `Jean`

```
/*
*    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
*    
```

[↑ Back to docs](Exception_hpp_docs.md)


## K

### `KIND`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_hpp_docs.md)


## L

### `LIABILITY`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `LIABLE`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `LIMITED`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `LaPierre`

```
/*
*    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
*    
```

[↑ Back to docs](Exception_hpp_docs.md)

### `LibcurlLogicError`

```

	class LibcurlLogicError : public curlpp::LogicError
	{
```

[↑ Back to docs](Exception_hpp_docs.md)

### `LibcurlRuntimeError`

```

	class LibcurlRuntimeError : public curlpp::RuntimeError
	{
```

[↑ Back to docs](Exception_hpp_docs.md)

### `LogicError`

```

	class LogicError : public std::logic_error
	{
```

[↑ Back to docs](Exception_hpp_docs.md)

### `level`

```
	* if you want an exception to be thrown at the 
	* curlpp::Easy::perform function call level.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `libcurl`

```
	*
	* It takes a const char * and a CURLcode as arguments. This class is thrown when libcurl is
	* returning an error with a CURLcode, but for runtime...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `library`

```
	* This class is thrown when curlpp is encountering an error, but for runtime 
	* considerations, "unpredictable" by the library user.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `limitation`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `logic`

```
	* This class takes a const std::string & as argument for it's parent: std::runtime_errors. 
	* This class is thrown when curlpp is encountering an er...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `logic_error`

```

	class LogicError : public std::logic_error
	{
```

[↑ Back to docs](Exception_hpp_docs.md)


## M

### `MERCHANTABILITY`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `means`

```
	* This class is thrown when curlpp is encountering an error, but for logic 
	* considerations, "predictable" by the library user. Predictable means 
...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `merge`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `missusing`

```
	* considerations, "predictable" by the library user. Predictable means 
	* that the library user is missusing the library.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `modify`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](Exception_hpp_docs.md)


## N

### `NONINFRINGEMENT`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `NOT`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `NotAvailable`

```

	class NotAvailable : public curlpp::LogicError
	{
```

[↑ Back to docs](Exception_hpp_docs.md)

### `namespace`

```

namespace curlpp
{
```

[↑ Back to docs](Exception_hpp_docs.md)

### `new`

```
		{
			return new _CE(*this);
		}
```

[↑ Back to docs](Exception_hpp_docs.md)

### `not`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `notice`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_hpp_docs.md)


## O

### `OTHER`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `OTHERWISE`

```
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*   ...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `OUT`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_hpp_docs.md)

### `obtaining`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_hpp_docs.md)

### `option`

```
	* This exception is thrown when you try to retreive a value for an
	* unset option.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `other`

```
		CallbackExceptionBase();
		CallbackExceptionBase(const CallbackExceptionBase & other);

```

[↑ Back to docs](Exception_hpp_docs.md)


## P

### `PARTICULAR`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `PROVIDED`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_hpp_docs.md)

### `PURPOSE`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `Permission`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_hpp_docs.md)

### `Philippe`

```
/*
*    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
*    
```

[↑ Back to docs](Exception_hpp_docs.md)

### `Predictable`

```
	* This class is thrown when curlpp is encountering an error, but for logic 
	* considerations, "predictable" by the library user. Predictable means 
...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `parent`

```
	/**
	* This class is a parent to all curlpp's RuntimeErrors.
	*
```

[↑ Back to docs](Exception_hpp_docs.md)

### `perform`

```
	* if you want an exception to be thrown at the 
	* curlpp::Easy::perform function call level.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `permission`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `permit`

```
*    publish, distribute, sublicense, and/or sell copies of the Software,
*    and to permit persons to whom the Software is furnished to do so, 
*   ...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `person`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_hpp_docs.md)

### `persons`

```
*    publish, distribute, sublicense, and/or sell copies of the Software,
*    and to permit persons to whom the Software is furnished to do so, 
*   ...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `portions`

```
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
*    
```

[↑ Back to docs](Exception_hpp_docs.md)

### `predictable`

```
	* This class is thrown when curlpp is encountering an error, but for runtime 
	* considerations, "unpredictable" by the library user.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `private`

```

	private:

```

[↑ Back to docs](Exception_hpp_docs.md)

### `protected`

```

	protected:

```

[↑ Back to docs](Exception_hpp_docs.md)

### `public`

```

	class RuntimeError : public std::runtime_error
	{
```

[↑ Back to docs](Exception_hpp_docs.md)

### `publish`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](Exception_hpp_docs.md)


## R

### `Returns`

```
		/**
		* Returns the CURLcode that libcurl returned.
		*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `RuntimeError`

```
	/**
	* This class is a parent to all curlpp's RuntimeErrors.
	*
```

[↑ Back to docs](Exception_hpp_docs.md)

### `RuntimeErrors`

```
	/**
	* This class is a parent to all curlpp's RuntimeErrors.
	*
```

[↑ Back to docs](Exception_hpp_docs.md)

### `reason`

```
	
		RuntimeError(const char * reason);
		RuntimeError(const std::string & string);
```

[↑ Back to docs](Exception_hpp_docs.md)

### `restriction`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `retreive`

```
	/**
	* This exception is thrown when you try to retreive a value for an
	* unset option.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `return`

```
	* It takes a const char * and a CURLcode as arguments. This class is thrown when libcurl is
	* returning an error with a CURLcode, but for runtime co...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `returned`

```
		/**
		* Returns the CURLcode that libcurl returned.
		*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `returning`

```
	* It takes a const char * and a CURLcode as arguments. This class is thrown when libcurl is
	* returning an error with a CURLcode, but for runtime co...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `rights`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `runtime`

```
	*
	* This class takes a const std::string & as argument for it's parent: std::runtime_errors. 
	* This class is thrown when curlpp is encountering an...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `runtime_error`

```
	*
	* This class takes a const std::string & as argument for it's parent: std::runtime_errors. 
	* This class is thrown when curlpp is encountering an...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `runtime_errors`

```
	*
	* This class takes a const std::string & as argument for it's parent: std::runtime_errors. 
	* This class is thrown when curlpp is encountering an...
```

[↑ Back to docs](Exception_hpp_docs.md)


## S

### `SHALL`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `SOFTWARE`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_hpp_docs.md)

### `Software`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `sell`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `shall`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `software`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `something`

```
	* in inline function, because throwing an exception is heavy in binary 
	* code, something we don't want in inline functions.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `std`

```
#include <string>
#include <stdexcept>

```

[↑ Back to docs](Exception_hpp_docs.md)

### `stdexcept`

```
#include <string>
#include <stdexcept>

```

[↑ Back to docs](Exception_hpp_docs.md)

### `string`

```

#include <string>
#include <stdexcept>
```

[↑ Back to docs](Exception_hpp_docs.md)

### `subject`

```
*    and to permit persons to whom the Software is furnished to do so, 
*    subject to the following conditions:
*    
```

[↑ Back to docs](Exception_hpp_docs.md)

### `sublicense`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `substantial`

```
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
*    
```

[↑ Back to docs](Exception_hpp_docs.md)


## T

### `T`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `THE`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_hpp_docs.md)

### `TORT`

```
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*   ...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `The`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `This`

```
	/**
	* This class is a parent to all curlpp's RuntimeErrors.
	*
```

[↑ Back to docs](Exception_hpp_docs.md)

### `takes`

```
	*
	* This class takes a const std::string & as argument for it's parent: std::runtime_errors. 
	* This class is thrown when curlpp is encountering an...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `template`

```

	template<typename ExceptionType>
	class CallbackException : public CallbackExceptionBase
```

[↑ Back to docs](Exception_hpp_docs.md)

### `that`

```
	* considerations, "predictable" by the library user. Predictable means 
	* that the library user is missusing the library.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `the`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `this`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `throw`

```
	* This class takes a const std::string & as argument for it's parent: std::runtime_errors. 
	* This class is thrown when curlpp is encountering an er...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `throwing`

```
	* curlpp::LibcurlRuntimeError with the reason and the code. It's used 
	* in inline function, because throwing an exception is heavy in binary 
	* co...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `thrown`

```
	* This class takes a const std::string & as argument for it's parent: std::runtime_errors. 
	* This class is thrown when curlpp is encountering an er...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `throws`

```
	/**
	* if CURLcode is not equal to CURLE_OK, it throws a 
	* curlpp::LibcurlRuntimeError with the reason and the code. It's used 
```

[↑ Back to docs](Exception_hpp_docs.md)

### `to`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](Exception_hpp_docs.md)

### `try`

```
	/**
	* This exception is thrown when you try to retreive a value for an
	* unset option.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `typedef`

```

		typedef CallbackException<ExceptionType> _CE;

```

[↑ Back to docs](Exception_hpp_docs.md)

### `typename`

```

	template<typename ExceptionType>
	class CallbackException : public CallbackExceptionBase
```

[↑ Back to docs](Exception_hpp_docs.md)


## U

### `USE`

```
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*    SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `UnknowException`

```

	class UnknowException : public curlpp::RuntimeError
	{
```

[↑ Back to docs](Exception_hpp_docs.md)

### `UnsetOption`

```

	class UnsetOption : public curlpp::RuntimeError
	{
```

[↑ Back to docs](Exception_hpp_docs.md)

### `unpredictable`

```
	* This class is thrown when curlpp is encountering an error, but for runtime 
	* considerations, "unpredictable" by the library user.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `unset`

```
	* This exception is thrown when you try to retreive a value for an
	* unset option.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `use`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `used`

```
	* This exception is thrown by the curlpp::raiseException function.
	* It's used to throw exceptions within callbacks
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `user`

```
	* This class is thrown when curlpp is encountering an error, but for runtime 
	* considerations, "unpredictable" by the library user.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)


## V

### `value`

```
	/**
	* This exception is thrown when you try to retreive a value for an
	* unset option.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `version`

```
	* This exception is thrown when you try to instantiate an option 
	* that isn't available for your current libcURL version.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)

### `virtual`

```
		RuntimeError(const std::string & string);
		virtual ~RuntimeError() throw();

```

[↑ Back to docs](Exception_hpp_docs.md)

### `void`

```

		virtual void throwMe() = 0;
		virtual CallbackExceptionBase * clone() = 0;
```

[↑ Back to docs](Exception_hpp_docs.md)


## W

### `WARRANTIES`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `WARRANTY`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_hpp_docs.md)

### `WHETHER`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `WITH`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_hpp_docs.md)

### `WITHOUT`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](Exception_hpp_docs.md)

### `want`

```
	* This function is the function to be called within callbacks
	* if you want an exception to be thrown at the 
	* curlpp::Easy::perform function call...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `when`

```
	* This class takes a const std::string & as argument for it's parent: std::runtime_errors. 
	* This class is thrown when curlpp is encountering an er...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `whom`

```
*    publish, distribute, sublicense, and/or sell copies of the Software,
*    and to permit persons to whom the Software is furnished to do so, 
*   ...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `with`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](Exception_hpp_docs.md)

### `within`

```
	/**
	* This exception is thrown when an exception is thrown within
	* a callback without the curlpp::raiseException function.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `without`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](Exception_hpp_docs.md)


## Y

### `you`

```
	/**
	* This exception is thrown when you try to retreive a value for an
	* unset option.
```

[↑ Back to docs](Exception_hpp_docs.md)

### `your`

```
	* This exception is thrown when you try to instantiate an option 
	* that isn't available for your current libcURL version.
	*/
```

[↑ Back to docs](Exception_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
