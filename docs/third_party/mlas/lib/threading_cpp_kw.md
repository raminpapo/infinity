# Keywords Index: threading.cpp

**Source:** `third_party/mlas/lib/threading.cpp`
**Total Keywords:** 68

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](threading_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](threading_cpp_docs.md)


## B

### `BUILD_MLAS_NO_ONNXRUNTIME`

```

#if defined(BUILD_MLAS_NO_ONNXRUNTIME)
    MLAS_UNREFERENCED_PARAMETER(ThreadPool);
```

[↑ Back to docs](threading_cpp_docs.md)


## C

### `Context`

```
    MLAS_THREADED_ROUTINE* ThreadedRoutine,
    void* Context,
    ptrdiff_t Iterations,
```

[↑ Back to docs](threading_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](threading_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](threading_cpp_docs.md)

### `const`

```
    MLAS_THREADPOOL * ThreadPool,
    const std::ptrdiff_t Iterations,
    const std::function<void(std::ptrdiff_t tid)>& Work)
```

[↑ Back to docs](threading_cpp_docs.md)

### `cpp`

```

    threading.cpp

```

[↑ Back to docs](threading_cpp_docs.md)


## D

### `defined`

```

#if defined(BUILD_MLAS_NO_ONNXRUNTIME)
    MLAS_UNREFERENCED_PARAMETER(ThreadPool);
```

[↑ Back to docs](threading_cpp_docs.md)

### `directly`

```
    //
    // Execute the routine directly if only one iteration is specified.
    //
```

[↑ Back to docs](threading_cpp_docs.md)


## E

### `Execute`

```
void
MlasExecuteThreaded(
    MLAS_THREADED_ROUTINE* ThreadedRoutine,
```

[↑ Back to docs](threading_cpp_docs.md)

### `else`

```
    }
#else
    //
```

[↑ Back to docs](threading_cpp_docs.md)

### `endif`

```
    });
#endif
}
```

[↑ Back to docs](threading_cpp_docs.md)


## F

### `Fallback`

```
    //
    // Fallback to OpenMP or a serialized implementation.
    //
```

[↑ Back to docs](threading_cpp_docs.md)

### `for`

```

    This module implements platform specific threading support.

```

[↑ Back to docs](threading_cpp_docs.md)

### `function`

```
    const std::ptrdiff_t Iterations,
    const std::function<void(std::ptrdiff_t tid)>& Work)
{
```

[↑ Back to docs](threading_cpp_docs.md)


## I

### `Iterations`

```
    void* Context,
    ptrdiff_t Iterations,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](threading_cpp_docs.md)

### `implementation`

```
    //
    // Fallback to OpenMP or a serialized implementation.
    //
```

[↑ Back to docs](threading_cpp_docs.md)

### `implements`

```

    This module implements platform specific threading support.

```

[↑ Back to docs](threading_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](threading_cpp_docs.md)

### `iteration`

```
    //
    // Execute the routine directly if only one iteration is specified.
    //
```

[↑ Back to docs](threading_cpp_docs.md)

### `iterations`

```
    //
    // Execute the routine for the specified number of iterations.
    //
```

[↑ Back to docs](threading_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](threading_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](threading_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](threading_cpp_docs.md)

### `MLAS_THREADED_ROUTINE`

```
MlasExecuteThreaded(
    MLAS_THREADED_ROUTINE* ThreadedRoutine,
    void* Context,
```

[↑ Back to docs](threading_cpp_docs.md)

### `MLAS_THREADPOOL`

```
    ptrdiff_t Iterations,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](threading_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
#if defined(BUILD_MLAS_NO_ONNXRUNTIME)
    MLAS_UNREFERENCED_PARAMETER(ThreadPool);

```

[↑ Back to docs](threading_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](threading_cpp_docs.md)

### `MlasExecuteThreaded`

```
void
MlasExecuteThreaded(
    MLAS_THREADED_ROUTINE* ThreadedRoutine,
```

[↑ Back to docs](threading_cpp_docs.md)

### `MlasTryBatchParallel`

```
void
MlasTryBatchParallel(
	MLAS_THREADPOOL * ThreadPool,
```

[↑ Back to docs](threading_cpp_docs.md)

### `MlasTrySimpleParallel`

```
void
MlasTrySimpleParallel(
    MLAS_THREADPOOL * ThreadPool,
```

[↑ Back to docs](threading_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](threading_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](threading_cpp_docs.md)

### `module`

```

    This module implements platform specific threading support.

```

[↑ Back to docs](threading_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](threading_cpp_docs.md)

### `number`

```
    //
    // Execute the routine for the specified number of iterations.
    //
```

[↑ Back to docs](threading_cpp_docs.md)


## O

### `OpenMP`

```
    //
    // Fallback to OpenMP or a serialized implementation.
    //
```

[↑ Back to docs](threading_cpp_docs.md)

### `object`

```
    //
    // Schedule the threaded iterations using the thread pool object.
    //
```

[↑ Back to docs](threading_cpp_docs.md)

### `one`

```
    //
    // Execute the routine directly if only one iteration is specified.
    //
```

[↑ Back to docs](threading_cpp_docs.md)

### `only`

```
    //
    // Execute the routine directly if only one iteration is specified.
    //
```

[↑ Back to docs](threading_cpp_docs.md)


## P

### `platform`

```

    This module implements platform specific threading support.

```

[↑ Back to docs](threading_cpp_docs.md)

### `pool`

```
    //
    // Schedule the threaded iterations using the thread pool object.
    //
```

[↑ Back to docs](threading_cpp_docs.md)

### `ptrdiff_t`

```
    void* Context,
    ptrdiff_t Iterations,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](threading_cpp_docs.md)


## R

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](threading_cpp_docs.md)

### `return`

```
        ThreadedRoutine(Context, 0);
        return;
    }
```

[↑ Back to docs](threading_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](threading_cpp_docs.md)

### `routine`

```
    //
    // Execute the routine directly if only one iteration is specified.
    //
```

[↑ Back to docs](threading_cpp_docs.md)


## S

### `Schedule`

```
    //
    // Schedule the threaded iterations using the thread pool object.
    //
```

[↑ Back to docs](threading_cpp_docs.md)

### `serialized`

```
    //
    // Fallback to OpenMP or a serialized implementation.
    //
```

[↑ Back to docs](threading_cpp_docs.md)

### `specific`

```

    This module implements platform specific threading support.

```

[↑ Back to docs](threading_cpp_docs.md)

### `specified`

```
    //
    // Execute the routine directly if only one iteration is specified.
    //
```

[↑ Back to docs](threading_cpp_docs.md)

### `std`

```
    MLAS_THREADPOOL * ThreadPool,
    const std::ptrdiff_t Iterations,
    const std::function<void(std::ptrdiff_t tid)>& Work)
```

[↑ Back to docs](threading_cpp_docs.md)

### `support`

```

    This module implements platform specific threading support.

```

[↑ Back to docs](threading_cpp_docs.md)


## T

### `This`

```

    This module implements platform specific threading support.

```

[↑ Back to docs](threading_cpp_docs.md)

### `ThreadPool`

```
    ptrdiff_t Iterations,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](threading_cpp_docs.md)

### `ThreadedRoutine`

```
MlasExecuteThreaded(
    MLAS_THREADED_ROUTINE* ThreadedRoutine,
    void* Context,
```

[↑ Back to docs](threading_cpp_docs.md)

### `TryBatchParallelFor`

```

    MLAS_THREADPOOL::TryBatchParallelFor(ThreadPool, Iterations, Work, 0);
#endif
```

[↑ Back to docs](threading_cpp_docs.md)

### `TrySimpleParallelFor`

```

    MLAS_THREADPOOL::TrySimpleParallelFor(ThreadPool, Iterations, [&](ptrdiff_t tid) {
        ThreadedRoutine(Context, tid);
```

[↑ Back to docs](threading_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](threading_cpp_docs.md)

### `thread`

```

    threading.cpp

```

[↑ Back to docs](threading_cpp_docs.md)

### `threaded`

```
    //
    // Schedule the threaded iterations using the thread pool object.
    //
```

[↑ Back to docs](threading_cpp_docs.md)

### `threading`

```

    threading.cpp

```

[↑ Back to docs](threading_cpp_docs.md)

### `tid`

```
    //
    for (ptrdiff_t tid = 0; tid < Iterations; tid++) {
        ThreadedRoutine(Context, tid);
```

[↑ Back to docs](threading_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](threading_cpp_docs.md)

### `using`

```
    //
    // Schedule the threaded iterations using the thread pool object.
    //
```

[↑ Back to docs](threading_cpp_docs.md)


## V

### `void`

```

void
MlasExecuteThreaded(
```

[↑ Back to docs](threading_cpp_docs.md)


## W

### `Work`

```
    const std::ptrdiff_t Iterations,
    const std::function<void(std::ptrdiff_t tid)>& Work)
{
```

[↑ Back to docs](threading_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
