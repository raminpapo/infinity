# Keywords Index: CurlHandle.hpp

**Source:** `third_party/curlpp/include/curlpp/internal/CurlHandle.hpp`
**Total Keywords:** 226

---


## A

### `ACTION`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `AND`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `ANY`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `ARISING`

```
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*   ...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `AUTHORS`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `above`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `all`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `and`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `any`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `are`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `argument`

```
		*
		* The third argument MUST be a pointer to a long, a pointer to a char *, 
		* a pointer to a struct curl_slist * or a pointer to a double.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `associated`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## B

### `BUT`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `Barrette`

```
/*
*    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
*    
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `been`

```
		* Note: if the library does not return an  error,  the
		* buffer may not have been touched. Do not rely on the
		* contents in those cases.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `big`

```
		* helpful  than just the return code from the library.
		* The buffer must be at least CURL_ERROR_SIZE big.
		* Note: if the library does not return...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `buffer`

```

		size_t executeWriteFunctor(char * buffer, size_t size, size_t nitems);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## C

### `CLAIM`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `CONNECTION`

```
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*   ...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `CONTRACT`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `COPYRIGHT`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `CURL`

```

#ifndef CURLPP_CURL_HANDLE_HPP
#define CURLPP_CURL_HANDLE_HPP
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `CURLINFO`

```
		template<typename T>
		void getInfo(CURLINFO info, T & value) const;

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `CURLPP_CURL_HANDLE_HPP`

```

#ifndef CURLPP_CURL_HANDLE_HPP
#define CURLPP_CURL_HANDLE_HPP
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `CURL_ERROR_SIZE`

```
		* helpful  than just the return code from the library.
		* The buffer must be at least CURL_ERROR_SIZE big.
		* Note: if the library does not return...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `CURLcode`

```

		CURLcode executeSslCtxFunctor(void * ssl_ctx);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `CURLoption`

```
		template<typename OptionType>
		void option(CURLoption option, OptionType value);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `CallbackExceptionBase`

```

		void setException(curlpp::CallbackExceptionBase * e);
		void throwException();
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `Calls`

```
		/**
		* Calls curl_easy_perform on the handle and throws exceptions on errors.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `Copyright`

```
/*
*    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
*    
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `CurlHandle`

```

	class CurlHandle
	{
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `cURLpp`

```

namespace cURLpp = curlpp;

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `calls`

```
		/**
		* Simply calls curl_easy_reset on the handle.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `cases`

```
		* buffer may not have been touched. Do not rely on the
		* contents in those cases.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `char`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `charge`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `class`

```

	class CurlHandle
	{
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `clone`

```

		std::unique_ptr<CurlHandle> clone() const;

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `code`

```

		CURLcode executeSslCtxFunctor(void * ssl_ctx);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `conditions`

```
*    and to permit persons to whom the Software is furnished to do so, 
*    subject to the following conditions:
*    
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `const`

```

		std::unique_ptr<CurlHandle> clone() const;

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `contents`

```
		* buffer may not have been touched. Do not rely on the
		* contents in those cases.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `copies`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `copy`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `copyright`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `curl`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `curl_easy_perform`

```
		/**
		* Calls curl_easy_perform on the handle and throws exceptions on errors.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `curl_easy_reset`

```
		/**
		* Simply calls curl_easy_reset on the handle.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `curl_easy_setopt`

```
		/**
		* Calls curl_easy_setopt on the option.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `curl_infotype`

```

		int executeDebugFunctor(curl_infotype, char *, size_t);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `curl_slist`

```
		* The third argument MUST be a pointer to a long, a pointer to a char *, 
		* a pointer to a struct curl_slist * or a pointer to a double.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `curlpp`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## D

### `DAMAGES`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `DEALINGS`

```
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*    SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `DebugFunctionFunctor`

```

		void setDebugFunctor(curlpp::types::DebugFunctionFunctor functor)
		{
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `deal`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `define`

```
#ifndef CURLPP_CURL_HANDLE_HPP
#define CURLPP_CURL_HANDLE_HPP

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `distribute`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `dlnow`

```
		int executeProgressFunctor(double dltotal, 
																double dlnow, 
																double ultotal, 
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `dltotal`

```

		int executeProgressFunctor(double dltotal, 
																double dlnow, 
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `documentation`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `does`

```
		* The buffer must be at least CURL_ERROR_SIZE big.
		* Note: if the library does not return an  error,  the
		* buffer may not have been touched. Do...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `doing`

```
		* DO NOT use this, unless you REALLY know what you
		* are doing.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `double`

```
		* The third argument MUST be a pointer to a long, a pointer to a char *, 
		* a pointer to a struct curl_slist * or a pointer to a double.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## E

### `EVENT`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `EXPRESS`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `Exception`

```

#include "../Exception.hpp"
#include "../Types.hpp"
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `endif`

```

#endif // #ifndef CURLPP_CURL_HANDLE_HPP

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `error`

```
		/**
		* Calls curl_easy_perform on the handle and throws exceptions on errors.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `errors`

```
		/**
		* Calls curl_easy_perform on the handle and throws exceptions on errors.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `exceptions`

```
		/**
		* Calls curl_easy_perform on the handle and throws exceptions on errors.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `execute`

```
		template<typename FunctorType>
		typename FunctorType::ResultType execute(FunctorType functor, typename FunctorType::ParamList params);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## F

### `FITNESS`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `FOR`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `FROM`

```
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*   ...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `FunctorType`

```

		template<typename FunctorType>
		typename FunctorType::ResultType execute(FunctorType functor, typename FunctorType::ParamList params);
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `files`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `following`

```
*    and to permit persons to whom the Software is furnished to do so, 
*    subject to the following conditions:
*    
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `for`

```
	/**
	* Wrapper for CURL * handle.
	*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `free`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `from`

```
		/**
		* Request internal information from the curl session with this function.
		*
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `function`

```
		/**
		* This function will return the CURL * handle.
		*
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `functor`

```
		template<typename FunctorType>
		typename FunctorType::ResultType execute(FunctorType functor, typename FunctorType::ParamList params);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `furnished`

```
*    publish, distribute, sublicense, and/or sell copies of the Software,
*    and to permit persons to whom the Software is furnished to do so, 
*   ...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## G

### `granted`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## H

### `HOLDERS`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `handle`

```
	/**
	* Wrapper for CURL * handle.
	*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `have`

```
		* Note: if the library does not return an  error,  the
		* buffer may not have been touched. Do not rely on the
		* contents in those cases.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `helpful`

```
		* human readable error messages in. This may  be  more
		* helpful  than just the return code from the library.
		* The buffer must be at least CURL...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `hereby`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `hpp`

```

#include "../Exception.hpp"
#include "../Types.hpp"
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `human`

```
		* Pass a char * to a buffer that the libcURL may store
		* human readable error messages in. This may  be  more
		* helpful  than just the return co...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## I

### `IMPLIED`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `INCLUDING`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `ifndef`

```

#ifndef CURLPP_CURL_HANDLE_HPP
#define CURLPP_CURL_HANDLE_HPP
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `include`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `included`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `including`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `info`

```
		/**
		* Request internal information from the curl session with this function.
		*
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `information`

```
		/**
		* Request internal information from the curl session with this function.
		*
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `inl`

```

#include "CurlHandle.inl"

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `int`

```

namespace internal
{
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `internal`

```

namespace internal
{
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## J

### `Jean`

```
/*
*    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
*    
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `just`

```
		* human readable error messages in. This may  be  more
		* helpful  than just the return code from the library.
		* The buffer must be at least CURL...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## K

### `KIND`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `know`

```
		*
		* DO NOT use this, unless you REALLY know what you
		* are doing.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## L

### `LIABILITY`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `LIABLE`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `LIMITED`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `LaPierre`

```
/*
*    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
*    
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `least`

```
		* helpful  than just the return code from the library.
		* The buffer must be at least CURL_ERROR_SIZE big.
		* Note: if the library does not return...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `library`

```
		* human readable error messages in. This may  be  more
		* helpful  than just the return code from the library.
		* The buffer must be at least CURL...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `limitation`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `long`

```
		*
		* The third argument MUST be a pointer to a long, a pointer to a char *, 
		* a pointer to a struct curl_slist * or a pointer to a double.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## M

### `MERCHANTABILITY`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `MUST`

```
		*
		* The third argument MUST be a pointer to a long, a pointer to a char *, 
		* a pointer to a struct curl_slist * or a pointer to a double.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `may`

```
		*
		* Pass a char * to a buffer that the libcURL may store
		* human readable error messages in. This may  be  more
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `memory`

```

#include <memory>

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `merge`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `messages`

```
		/**
		* Provides libcURL a space to store error messages.
		*
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `modify`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `more`

```
		* Pass a char * to a buffer that the libcURL may store
		* human readable error messages in. This may  be  more
		* helpful  than just the return co...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `must`

```
		* helpful  than just the return code from the library.
		* The buffer must be at least CURL_ERROR_SIZE big.
		* Note: if the library does not return...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## N

### `NONINFRINGEMENT`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `NOT`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `Note`

```
		* The buffer must be at least CURL_ERROR_SIZE big.
		* Note: if the library does not return an  error,  the
		* buffer may not have been touched. Do...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `namespace`

```

namespace curlpp
{
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `nitems`

```

		size_t executeWriteFunctor(char * buffer, size_t size, size_t nitems);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `not`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `notice`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## O

### `OTHER`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `OTHERWISE`

```
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*   ...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `OUT`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `OptionType`

```
		*/
		template<typename OptionType>
		void option(CURLoption option, OptionType value);
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `obtaining`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `operator`

```
		CurlHandle(const CurlHandle & other);
		CurlHandle & operator=(const CurlHandle & other);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `option`

```
		/**
		* Calls curl_easy_setopt on the option.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `other`

```

		CurlHandle(const CurlHandle & other);
		CurlHandle & operator=(const CurlHandle & other);
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## P

### `PARTICULAR`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `PROVIDED`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `PURPOSE`

```
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN N...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `ParamList`

```
		template<typename FunctorType>
		typename FunctorType::ResultType execute(FunctorType functor, typename FunctorType::ParamList params);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `Pass`

```
		*
		* Pass a char * to a buffer that the libcURL may store
		* human readable error messages in. This may  be  more
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `Permission`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `Philippe`

```
/*
*    Copyright (c) <2002-2009> <Jean-Philippe Barrette-LaPierre>
*    
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `ProgressFunctionFunctor`

```

		void setProgressFunctor(curlpp::types::ProgressFunctionFunctor functor)
		{
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `Provides`

```
		/**
		* Provides libcURL a space to store error messages.
		*
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `params`

```
		template<typename FunctorType>
		typename FunctorType::ResultType execute(FunctorType functor, typename FunctorType::ParamList params);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `perform`

```
		/**
		* Calls curl_easy_perform on the handle and throws exceptions on errors.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `permission`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `permit`

```
*    publish, distribute, sublicense, and/or sell copies of the Software,
*    and to permit persons to whom the Software is furnished to do so, 
*   ...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `person`

```
*    
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `persons`

```
*    publish, distribute, sublicense, and/or sell copies of the Software,
*    and to permit persons to whom the Software is furnished to do so, 
*   ...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `pointer`

```
		*
		* The third argument MUST be a pointer to a long, a pointer to a char *, 
		* a pointer to a struct curl_slist * or a pointer to a double.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `portions`

```
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
*    
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `private`

```

	private:

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `public`

```

	public:

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `publish`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## R

### `REALLY`

```
		*
		* DO NOT use this, unless you REALLY know what you
		* are doing.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `ReadFunctionFunctor`

```

		void setReadFunctor(curlpp::types::ReadFunctionFunctor functor)
		{
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `Request`

```
		/**
		* Request internal information from the curl session with this function.
		*
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `ResultType`

```
		template<typename FunctorType>
		typename FunctorType::ResultType execute(FunctorType functor, typename FunctorType::ParamList params);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `readable`

```
		* Pass a char * to a buffer that the libcURL may store
		* human readable error messages in. This may  be  more
		* helpful  than just the return co...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `rely`

```
		* Note: if the library does not return an  error,  the
		* buffer may not have been touched. Do not rely on the
		* contents in those cases.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `reset`

```
		/**
		* Simply calls curl_easy_reset on the handle.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `restriction`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `return`

```
		/**
		* This function will return the CURL * handle.
		*
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `rights`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## S

### `SHALL`

```
*    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. 
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `SOFTWARE`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `Simply`

```
		/**
		* Simply calls curl_easy_reset on the handle.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `Software`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `SslCtxFunctionFunctor`

```

		void setSslCtxFunctor(curlpp::types::SslCtxFunctionFunctor functor)
		{
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `sell`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `session`

```
		/**
		* Request internal information from the curl session with this function.
		*
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `shall`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `size`

```

		size_t executeWriteFunctor(char * buffer, size_t size, size_t nitems);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `size_t`

```

		size_t executeWriteFunctor(char * buffer, size_t size, size_t nitems);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `software`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `space`

```

namespace curlpp
{
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `ssl_ctx`

```

		CURLcode executeSslCtxFunctor(void * ssl_ctx);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `std`

```

		std::unique_ptr<CurlHandle> clone() const;

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `store`

```
		/**
		* Provides libcURL a space to store error messages.
		*
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `struct`

```
		* The third argument MUST be a pointer to a long, a pointer to a char *, 
		* a pointer to a struct curl_slist * or a pointer to a double.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `subject`

```
*    and to permit persons to whom the Software is furnished to do so, 
*    subject to the following conditions:
*    
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `sublicense`

```
*    including without limitation the rights to use, copy, modify, merge,
*    publish, distribute, sublicense, and/or sell copies of the Software,
* ...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `substantial`

```
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
*    
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## T

### `THE`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `TORT`

```
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*   ...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `The`

```
*    
*    The above copyright notice and this permission notice shall be included
*    in all copies or substantial portions of the Software.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `This`

```
		/**
		* This function will return the CURL * handle.
		*
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `Types`

```
#include "../Exception.hpp"
#include "../Types.hpp"

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `template`

```
		*/
		template<typename OptionType>
		void option(CURLoption option, OptionType value);
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `than`

```
		* human readable error messages in. This may  be  more
		* helpful  than just the return code from the library.
		* The buffer must be at least CURL...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `that`

```
		*
		* Pass a char * to a buffer that the libcURL may store
		* human readable error messages in. This may  be  more
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `the`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `third`

```
		*
		* The third argument MUST be a pointer to a long, a pointer to a char *, 
		* a pointer to a struct curl_slist * or a pointer to a double.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `this`

```
*    Permission is hereby granted, free of charge, to any person obtaining
*    a copy of this software and associated documentation files 
*    (curl...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `those`

```
		* buffer may not have been touched. Do not rely on the
		* contents in those cases.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `throws`

```
		/**
		* Calls curl_easy_perform on the handle and throws exceptions on errors.
		*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `touched`

```
		* Note: if the library does not return an  error,  the
		* buffer may not have been touched. Do not rely on the
		* contents in those cases.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `typename`

```
		*/
		template<typename OptionType>
		void option(CURLoption option, OptionType value);
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `types`

```

		void setWriteFunctor(curlpp::types::WriteFunctionFunctor functor)
		{
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## U

### `USE`

```
*    TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
*    SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `ulnow`

```
																double ultotal, 
																double ulnow);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `ultotal`

```
																double dlnow, 
																double ultotal, 
																double ulnow);
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `unique_ptr`

```

		std::unique_ptr<CurlHandle> clone() const;

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `unless`

```
		*
		* DO NOT use this, unless you REALLY know what you
		* are doing.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `use`

```
*    (curlpp), to deal in the Software without restriction, 
*    including without limitation the rights to use, copy, modify, merge,
*    publish, d...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## V

### `value`

```
		template<typename OptionType>
		void option(CURLoption option, OptionType value);

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `virtual`

```

		virtual ~CurlHandle();

```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `void`

```
		*/
		void perform();

```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## W

### `WARRANTIES`

```
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
*    MERC...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `WARRANTY`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `WHETHER`

```
*    IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY 
*    CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, 
...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `WITH`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `WITHOUT`

```
*    
*    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
*    OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `Wrapper`

```
	/**
	* Wrapper for CURL * handle.
	*/
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `WriteFunctionFunctor`

```

		void setWriteFunctor(curlpp::types::WriteFunctionFunctor functor)
		{
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `what`

```
		*
		* DO NOT use this, unless you REALLY know what you
		* are doing.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `whom`

```
*    publish, distribute, sublicense, and/or sell copies of the Software,
*    and to permit persons to whom the Software is furnished to do so, 
*   ...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `will`

```
		/**
		* This function will return the CURL * handle.
		*
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `with`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)

### `without`

```
*    a copy of this software and associated documentation files 
*    (curlpp), to deal in the Software without restriction, 
*    including without l...
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


## Y

### `you`

```
		*
		* DO NOT use this, unless you REALLY know what you
		* are doing.
```

[↑ Back to docs](CurlHandle_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
