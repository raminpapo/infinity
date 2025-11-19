# Keywords Index: spinlock.cppm

**Source:** `src/common/utility/spinlock.cppm`
**Total Keywords:** 430

---


## A

### `ANY`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Apache`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Attempt`

```

    // Attempt to acquire writer permission. Return false if we didn't get it.
    bool try_lock() noexcept {
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `about`

```
 *  For a spinlock, SpinLock is a reasonable choice.  (See the note
 *  about for why a spin lock is frequently a bad idea generally.)
 *  SpinLock ha...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `accessed`

```
 * Note that the unfairness here is extreme: if the lock is
 * continually accessed for read, writers will never get a chance.  If
 * the lock can be ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `accesses`

```
 *
 *    The lock will not grant any new shared (read) accesses while a thread
 *    attempting to acquire the lock in write mode is blocked. (That is...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `acq_rel`

```

    void unlock_upgrade() noexcept { bits_.fetch_add(-UPGRADED, std::memory_order::acq_rel); }

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `acquire`

```
 *    The lock will not grant any new shared (read) accesses while a thread
 *    attempting to acquire the lock in write mode is blocked. (That is,
 ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `acquires`

```
 *    until these N threads release the lock and then the blocked thread
 *    acquires and releases the exclusive lock.) This also applies for
 *    ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `affiliates`

```
/*
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `agreed`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `allow`

```
 *
 *    RWTicketSpinLock<32> only allows up to 2^8 - 1 concurrent
 *    readers and writers.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `allows`

```
 *
 *    RWTicketSpinLock<32> only allows up to 2^8 - 1 concurrent
 *    readers and writers.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `almost`

```
 * In short, spinlocks in preemptive multi-tasking operating systems
 * have serious problems and fast mutexes like SharedMutex are almost
 * certainl...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `already`

```
 *    acquires and releases the exclusive lock.) This also applies for
 *    attempts to reacquire the lock in shared mode by threads that already
 * ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `also`

```
 *  threads gets larger, SpinLock can still be very competitive in
 *  READ, although it is slower on WRITE, and also inherently unfair
 *  to writers...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `although`

```
 *  threads gets larger, SpinLock can still be very competitive in
 *  READ, although it is slower on WRITE, and also inherently unfair
 *  to writers...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `and`

```
/*
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `another`

```
        // Note: when failed, we cannot flip the UPGRADED bit back,
        // as in this case there is either another upgrade lock or a write lock.
 ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `any`

```
/*
 * N.B. You most likely do _not_ want to use SpinLock or any other
 * kind of spinlock.  Use SharedMutex instead.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `anyway`

```
 * the lock can be that highly contended this class is probably not an
 * ideal choice anyway.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `apache`

```
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `applicable`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `application`

```
 *  RWTicketSpinLock shows more balanced READ/WRITE performance.  If
 *  your application really needs a lot more threads, and a
 *  higher-priority w...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `applies`

```
 *    until these N threads release the lock and then the blocked thread
 *    acquires and releases the exclusive lock.) This also applies for
 *    ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `are`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `articles`

```
 *
 *  Ref: http://locklessinc.com/articles/locks
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `atomic`

```

    // unlock upgrade and read lock atomically
    void unlock_upgrade_and_lock_shared() noexcept { bits_.fetch_add(READER - UPGRADED, std::memory_or...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `atomically`

```

    // unlock upgrade and read lock atomically
    void unlock_upgrade_and_lock_shared() noexcept { bits_.fetch_add(READER - UPGRADED, std::memory_or...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `attempting`

```
 *    The lock will not grant any new shared (read) accesses while a thread
 *    attempting to acquire the lock in write mode is blocked. (That is,
 ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `attempts`

```
 *    attempting to acquire the lock in write mode is blocked. (That is,
 *    if the lock is held in shared mode by N threads, and a thread attempts
...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `author`

```
 *
 * @author Xin Liu <xliux@fb.com>
 */
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `average`

```
2. Contention Benchmark      90% read  10% write
Benchmark                    hits       average    min       max        sigma
-----------------------...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `avoid`

```
    // for existing readers to finish and release their read locks. This
    // helps avoid starving writers (promoted from upgraders).
    bool try_l...
```

[↑ Back to docs](spinlock_cppm_docs.md)


## B

### `BASIS`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `BM_PThreadRWMutexRead`

```
+30.2% BM_RWTicketSpinLock64FavorWriterWrite 100000  2.325 ms  23.25 ns  41.02M
+ 175% BM_PThreadRWMutexRead                 100000  4.917 ms  49.17 n...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `BM_PThreadRWMutexWrite`

```
+ 175% BM_PThreadRWMutexRead                 100000  4.917 ms  49.17 ns   19.4M
+ 166% BM_PThreadRWMutexWrite                100000  4.757 ms  47.57 n...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `BM_RWSpinLockRead`

```
-------------------------------------------------------------------------------
*      BM_RWSpinLockRead                     100000  1.786 ms  17.86 n...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `BM_RWSpinLockWrite`

```
*      BM_RWSpinLockRead                     100000  1.786 ms  17.86 ns   53.4M
+30.5% BM_RWSpinLockWrite                    100000  2.331 ms  23.31 n...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `BM_RWTicketSpinLock32FavorWriterRead`

```
+96.0% BM_RWTicketSpinLock64Write            100000    3.5 ms     35 ns  27.25M
+85.7% BM_RWTicketSpinLock32FavorWriterRead  100000  3.317 ms  33.17 n...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `BM_RWTicketSpinLock32FavorWriterWrite`

```
+85.7% BM_RWTicketSpinLock32FavorWriterRead  100000  3.317 ms  33.17 ns  28.75M
+29.7% BM_RWTicketSpinLock32FavorWriterWrite 100000  2.316 ms  23.16 n...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `BM_RWTicketSpinLock32Read`

```
+30.5% BM_RWSpinLockWrite                    100000  2.331 ms  23.31 ns  40.91M
+85.7% BM_RWTicketSpinLock32Read             100000  3.317 ms  33.17 n...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `BM_RWTicketSpinLock32Write`

```
+85.7% BM_RWTicketSpinLock32Read             100000  3.317 ms  33.17 ns  28.75M
+96.0% BM_RWTicketSpinLock32Write            100000    3.5 ms     35 n...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `BM_RWTicketSpinLock64FavorWriterRead`

```
+29.7% BM_RWTicketSpinLock32FavorWriterWrite 100000  2.316 ms  23.16 ns  41.18M
+85.3% BM_RWTicketSpinLock64FavorWriterRead  100000  3.309 ms  33.09 n...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `BM_RWTicketSpinLock64FavorWriterWrite`

```
+85.3% BM_RWTicketSpinLock64FavorWriterRead  100000  3.309 ms  33.09 ns  28.82M
+30.2% BM_RWTicketSpinLock64FavorWriterWrite 100000  2.325 ms  23.25 n...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `BM_RWTicketSpinLock64Read`

```
+96.0% BM_RWTicketSpinLock32Write            100000    3.5 ms     35 ns  27.25M
+85.6% BM_RWTicketSpinLock64Read             100000  3.315 ms  33.15 n...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `BM_RWTicketSpinLock64Write`

```
+85.6% BM_RWTicketSpinLock64Read             100000  3.315 ms  33.15 ns  28.77M
+96.0% BM_RWTicketSpinLock64Write            100000    3.5 ms     35 n...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Benchmark`

```
========================================================================
Benchmark on (Intel(R) Xeon(R) CPU  L5630  @ 2.13GHz)  8 cores(16 HTs)
======...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Both`

```
 *
 *  Both locks here are faster than pthread_rwlock and have very low
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `back`

```

        // Note: when failed, we cannot flip the UPGRADED bit back,
        // as in this case there is either another upgrade lock or a write lock.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `bad`

```
 *  For a spinlock, SpinLock is a reasonable choice.  (See the note
 *  about for why a spin lock is frequently a bad idea generally.)
 *  SpinLock ha...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `balanced`

```
 *
 *  RWTicketSpinLock shows more balanced READ/WRITE performance.  If
 *  your application really needs a lot more threads, and a
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `based`

```
 *  are very compact (4/8 bytes), so are suitable for per-instance
 *  based locking, particularly when contention is not expected.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `because`

```
 * have serious problems and fast mutexes like SharedMutex are almost
 * certainly the better choice, because letting the OS scheduler put a
 * thread...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `benchmark`

```
------------------------------------------------------------------------------
1. Single thread benchmark (read/write lock + unlock overhead)
Benchmar...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `better`

```
 * have serious problems and fast mutexes like SharedMutex are almost
 * certainly the better choice, because letting the OS scheduler put a
 * thread...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `bit`

```
public:
    constexpr SpinLock() : bits_(0) {}

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `bits`

```
public:
    constexpr SpinLock() : bits_(0) {}

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `bits_`

```
public:
    constexpr SpinLock() : bits_(0) {}

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `block`

```
 * than wasting a timeslice repeatedly querying a lock held by a
 * thread that's blocked, and you can't prevent userspace
 * programs blocking.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `blocked`

```
 * than wasting a timeslice repeatedly querying a lock held by a
 * thread that's blocked, and you can't prevent userspace
 * programs blocking.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `blocking`

```
 * thread that's blocked, and you can't prevent userspace
 * programs blocking.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `bool`

```
    // Attempt to acquire writer permission. Return false if we didn't get it.
    bool try_lock() noexcept {
        i32 expect = 0;
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `both`

```

    // Writer is responsible for clearing up both the UPGRADED and WRITER bits.
    void unlock() noexcept {
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `builtin`

```

#include "builtin.h"

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `but`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `bytes`

```
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
 *  are very compact (4/8 bytes), so are suitable for per-instance
 *  based lo...
```

[↑ Back to docs](spinlock_cppm_docs.md)


## C

### `CONDITIONS`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `CPU`

```
 *  performance when the number of competing threads is less than or
 *  equal to the number of logical CPUs.  Even as the number of
 *  threads gets ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `CPUs`

```
 *  performance when the number of competing threads is less than or
 *  equal to the number of logical CPUs.  Even as the number of
 *  threads gets ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Caveats`

```
 *
 *  Caveats:
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Concept`

```

    // Lockable Concept
    void lock() noexcept {
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Contention`

```
------------------------------------------------------------------------------
2. Contention Benchmark      90% read  10% write
Benchmark             ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Copyright`

```
/*
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `can`

```
 * than wasting a timeslice repeatedly querying a lock held by a
 * thread that's blocked, and you can't prevent userspace
 * programs blocking.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `cannot`

```

        // Note: when failed, we cannot flip the UPGRADED bit back,
        // as in this case there is either another upgrade lock or a write lock.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `case`

```
        // fetch_add is considerably (100%) faster than compare_exchange,
        // so here we are optimizing for the common (lock success) case.
   ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `certainly`

```
 * have serious problems and fast mutexes like SharedMutex are almost
 * certainly the better choice, because letting the OS scheduler put a
 * thread...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `chance`

```
 * Note that the unfairness here is extreme: if the lock is
 * continually accessed for read, writers will never get a chance.  If
 * the lock can be ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `choice`

```
 * have serious problems and fast mutexes like SharedMutex are almost
 * certainly the better choice, because letting the OS scheduler put a
 * thread...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `class`

```
 * continually accessed for read, writers will never get a chance.  If
 * the lock can be that highly contended this class is probably not an
 * ideal...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `cleared`

```
        // as in this case there is either another upgrade lock or a write lock.
        // If it's a write lock, the bit will get cleared up when tha...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `clearing`

```

    // Writer is responsible for clearing up both the UPGRADED and WRITER bits.
    void unlock() noexcept {
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `com`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `common`

```
        // fetch_add is considerably (100%) faster than compare_exchange,
        // so here we are optimizing for the common (lock success) case.
   ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `compact`

```
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
 *  are very compact (4/8 bytes), so are suitable for per-instance
 *  based lo...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `comparable`

```
 *  about for why a spin lock is frequently a bad idea generally.)
 *  SpinLock has minimal overhead, and comparable contention
 *  performance when t...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `compare_exchange`

```
        i32 expect = 0;
        return bits_.compare_exchange_strong(expect, WRITER, std::memory_order::acq_rel);
    }
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `compare_exchange_strong`

```
        i32 expect = 0;
        return bits_.compare_exchange_strong(expect, WRITER, std::memory_order::acq_rel);
    }
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `competing`

```
 *  SpinLock has minimal overhead, and comparable contention
 *  performance when the number of competing threads is less than or
 *  equal to the num...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `competitive`

```
 *  equal to the number of logical CPUs.  Even as the number of
 *  threads gets larger, SpinLock can still be very competitive in
 *  READ, although ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `compliance`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `concepts`

```
 * It currently implements most of the Lockable, SharedLockable and
 * UpgradeLockable concepts except the TimedLockable related locking/unlocking
 * ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `concurrent`

```
 *
 *    RWTicketSpinLock<32> only allows up to 2^8 - 1 concurrent
 *    readers and writers.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `considerably`

```
    bool try_lock_shared() noexcept {
        // fetch_add is considerably (100%) faster than compare_exchange,
        // so here we are optimizing f...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `const`

```
public:
    constexpr SpinLock() : bits_(0) {}

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `constexpr`

```
public:
    constexpr SpinLock() : bits_(0) {}

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `contended`

```
 * continually accessed for read, writers will never get a chance.  If
 * the lock can be that highly contended this class is probably not an
 * ideal...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `contention`

```
 *  are very compact (4/8 bytes), so are suitable for per-instance
 *  based locking, particularly when contention is not expected.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `continually`

```
 * Note that the unfairness here is extreme: if the lock is
 * continually accessed for read, writers will never get a chance.  If
 * the lock can be ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `copy`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `cores`

```
========================================================================
Benchmark on (Intel(R) Xeon(R) CPU  L5630  @ 2.13GHz)  8 cores(16 HTs)
======...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `creating`

```
 * a nice writer and don't expect a lot of write/read contention, or
 * when you need small rwlocks since you are creating a large number
 * of them.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `currently`

```
 *
 * It currently implements most of the Lockable, SharedLockable and
 * UpgradeLockable concepts except the TimedLockable related locking/unlocking
```

[↑ Back to docs](spinlock_cppm_docs.md)


## D

### `Downgrade`

```

    // Downgrade the lock from writer status to reader status.
    void unlock_and_lock_shared() noexcept {
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `debugging`

```

    // mainly for debugging purposes.
    [[nodiscard]] i32 bits() const noexcept { return bits_.load(std::memory_order::acquire); }
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `delete`

```

    SpinLock(SpinLock const &) = delete;

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `didn`

```

    // Attempt to acquire writer permission. Return false if we didn't get it.
    bool try_lock() noexcept {
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `distributed`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `don`

```
 *  Both locks here are faster than pthread_rwlock and have very low
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
 *  are ve...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `done`

```
        // as in this case there is either another upgrade lock or a write lock.
        // If it's a write lock, the bit will get cleared up when tha...
```

[↑ Back to docs](spinlock_cppm_docs.md)


## E

### `Even`

```
 *  performance when the number of competing threads is less than or
 *  equal to the number of logical CPUs.  Even as the number of
 *  threads gets ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `either`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `else`

```
 *    if the lock is held in shared mode by N threads, and a thread attempts
 *    to acquire it in write mode, no one else can acquire it in shared m...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `enum`

```
export class SpinLock {
    enum : i32 { READER = 4, UPGRADED = 2, WRITER = 1 };

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `equal`

```
 *  performance when the number of competing threads is less than or
 *  equal to the number of logical CPUs.  Even as the number of
 *  threads gets ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `even`

```
 * than wasting a timeslice repeatedly querying a lock held by a
 * thread that's blocked, and you can't prevent userspace
 * programs blocking.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `except`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `exclusive`

```
 *    until these N threads release the lock and then the blocked thread
 *    acquires and releases the exclusive lock.) This also applies for
 *    ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `existing`

```
    // its intention to write and block any new readers while waiting
    // for existing readers to finish and release their read locks. This
    // ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `expect`

```
 *  are very compact (4/8 bytes), so are suitable for per-instance
 *  based locking, particularly when contention is not expected.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `expected`

```
 *  are very compact (4/8 bytes), so are suitable for per-instance
 *  based locking, particularly when contention is not expected.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `explicit`

```
public:
    explicit ScopedSpinLock(SpinLock &lock) : lock_(lock) { lock_.lock(); }

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `export`

```

export module infinity_core:spinlock;

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `express`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `extreme`

```
 *
 * Note that the unfairness here is extreme: if the lock is
 * continually accessed for read, writers will never get a chance.  If
```

[↑ Back to docs](spinlock_cppm_docs.md)


## F

### `Facebook`

```
/*
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `For`

```
 *
 *  For a spinlock, SpinLock is a reasonable choice.  (See the note
 *  about for why a spin lock is frequently a bad idea generally.)
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `fail`

```

    // Try to get reader permission on the lock. This can fail if we
    // find out someone is a writer or upgrader.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `failed`

```

        // Note: when failed, we cannot flip the UPGRADED bit back,
        // as in this case there is either another upgrade lock or a write lock.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `false`

```

    // Attempt to acquire writer permission. Return false if we didn't get it.
    bool try_lock() noexcept {
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `fast`

```
 * In short, spinlocks in preemptive multi-tasking operating systems
 * have serious problems and fast mutexes like SharedMutex are almost
 * certainl...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `faster`

```
 *
 *  Both locks here are faster than pthread_rwlock and have very low
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `fetch_add`

```

    void unlock_shared() noexcept { bits_.fetch_add(-READER, std::memory_order::release); }

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `fetch_and`

```
        static_assert(READER > WRITER + UPGRADED, "wrong bits!");
        bits_.fetch_and(~(WRITER | UPGRADED), std::memory_order::release);
    }
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `fetch_or`

```
        // the same time when other threads are trying do try_lock_upgrade().
        bits_.fetch_or(UPGRADED, std::memory_order::acquire);
        bi...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `file`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `find`

```
    // Try to get reader permission on the lock. This can fail if we
    // find out someone is a writer or upgrader.
    // Setting the UPGRADED bit ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `finish`

```
    // its intention to write and block any new readers while waiting
    // for existing readers to finish and release their read locks. This
    // ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `flip`

```

        // Note: when failed, we cannot flip the UPGRADED bit back,
        // as in this case there is either another upgrade lock or a write lock.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `for`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `frequently`

```
 *  For a spinlock, SpinLock is a reasonable choice.  (See the note
 *  about for why a spin lock is frequently a bad idea generally.)
 *  SpinLock ha...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `from`

```

    // Downgrade the lock from writer status to reader status.
    void unlock_and_lock_shared() noexcept {
```

[↑ Back to docs](spinlock_cppm_docs.md)


## G

### `GCC`

```
 *
 *    RWTicketSpinLock locks can only be used with GCC on x86/x86-64
 *    based systems.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `generally`

```
 *  For a spinlock, SpinLock is a reasonable choice.  (See the note
 *  about for why a spin lock is frequently a bad idea generally.)
 *  SpinLock ha...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `get`

```
 *  equal to the number of logical CPUs.  Even as the number of
 *  threads gets larger, SpinLock can still be very competitive in
 *  READ, although ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `gets`

```
 *  equal to the number of logical CPUs.  Even as the number of
 *  threads gets larger, SpinLock can still be very competitive in
 *  READ, although ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `governing`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `grant`

```
 *
 *    The lock will not grant any new shared (read) accesses while a thread
 *    attempting to acquire the lock in write mode is blocked. (That is...
```

[↑ Back to docs](spinlock_cppm_docs.md)


## H

### `HTs`

```
========================================================================
Benchmark on (Intel(R) Xeon(R) CPU  L5630  @ 2.13GHz)  8 cores(16 HTs)
======...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `handles`

```
 *
 *    SpinLock handles 2^30 - 1 concurrent readers.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `has`

```
 *  about for why a spin lock is frequently a bad idea generally.)
 *  SpinLock has minimal overhead, and comparable contention
 *  performance when t...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `have`

```
 * In short, spinlocks in preemptive multi-tasking operating systems
 * have serious problems and fast mutexes like SharedMutex are almost
 * certainl...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `held`

```
 * thread to sleep is better for system responsiveness and throughput
 * than wasting a timeslice repeatedly querying a lock held by a
 * thread that'...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `helps`

```
    // for existing readers to finish and release their read locks. This
    // helps avoid starving writers (promoted from upgraders).
    bool try_l...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `here`

```
 *
 *  Both locks here are faster than pthread_rwlock and have very low
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `higher`

```
 *  your application really needs a lot more threads, and a
 *  higher-priority writer, prefer one of the RWTicketSpinLock locks.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `highly`

```
 * continually accessed for read, writers will never get a chance.  If
 * the lock can be that highly contended this class is probably not an
 * ideal...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `hits`

```
2. Contention Benchmark      90% read  10% write
Benchmark                    hits       average    min       max        sigma
-----------------------...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `hold`

```
 *    attempts to reacquire the lock in shared mode by threads that already
 *    hold it in shared mode, making the lock non-reentrant.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `http`

```
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)


## I

### `Inc`

```
/*
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Intel`

```
========================================================================
Benchmark on (Intel(R) Xeon(R) CPU  L5630  @ 2.13GHz)  8 cores(16 HTs)
======...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Iters`

```
1. Single thread benchmark (read/write lock + unlock overhead)
Benchmark                                    Iters   Total t    t/iter iter/sec
-------...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `i32`

```
export class SpinLock {
    enum : i32 { READER = 4, UPGRADED = 2, WRITER = 1 };

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `idea`

```
 *  For a spinlock, SpinLock is a reasonable choice.  (See the note
 *  about for why a spin lock is frequently a bad idea generally.)
 *  SpinLock ha...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `ideal`

```
 * the lock can be that highly contended this class is probably not an
 * ideal choice anyway.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `implementations`

```
 *
 * Two Read-Write spin lock implementations.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `implements`

```
 *
 * It currently implements most of the Lockable, SharedLockable and
 * UpgradeLockable concepts except the TimedLockable related locking/unlocking
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `implied`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `include`

```

#include "builtin.h"

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `indicate`

```
    // find out someone is a writer or upgrader.
    // Setting the UPGRADED bit would allow a writer-to-be to indicate
    // its intention to write ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `infinity`

```

export module infinity_core:spinlock;

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:spinlock;

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `inherently`

```
 *  threads gets larger, SpinLock can still be very competitive in
 *  READ, although it is slower on WRITE, and also inherently unfair
 *  to writers...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `instance`

```
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
 *  are very compact (4/8 bytes), so are suitable for per-instance
 *  based lo...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `instead`

```
 * N.B. You most likely do _not_ want to use SpinLock or any other
 * kind of spinlock.  Use SharedMutex instead.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `intention`

```
    // Setting the UPGRADED bit would allow a writer-to-be to indicate
    // its intention to write and block any new readers while waiting
    // fo...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `interfaces`

```
 * UpgradeLockable concepts except the TimedLockable related locking/unlocking
 * interfaces.
 */
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `is`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `is_locked`

```

    bool is_locked() const { return locked_; }

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `iter`

```
 *  READ, although it is slower on WRITE, and also inherently unfair
 *  to writers.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `its`

```
/*
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)


## K

### `KIND`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `kernel`

```
 *
 * Spinlocks in an operating system kernel make much more sense than
 * they do in userspace.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `kind`

```
 * N.B. You most likely do _not_ want to use SpinLock or any other
 * kind of spinlock.  Use SharedMutex instead.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)


## L

### `L5630`

```
========================================================================
Benchmark on (Intel(R) Xeon(R) CPU  L5630  @ 2.13GHz)  8 cores(16 HTs)
======...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `LICENSE`

```
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `License`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Licensed`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Liu`

```
 *
 * @author Xin Liu <xliux@fb.com>
 */
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Lockable`

```
 *
 * It currently implements most of the Lockable, SharedLockable and
 * UpgradeLockable concepts except the TimedLockable related locking/unlocking
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `language`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `large`

```
 *  equal to the number of logical CPUs.  Even as the number of
 *  threads gets larger, SpinLock can still be very competitive in
 *  READ, although ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `larger`

```
 *  equal to the number of logical CPUs.  Even as the number of
 *  threads gets larger, SpinLock can still be very competitive in
 *  READ, although ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `law`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `less`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `letting`

```
 * have serious problems and fast mutexes like SharedMutex are almost
 * certainly the better choice, because letting the OS scheduler put a
 * thread...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `licenses`

```
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `like`

```
/*
 * N.B. You most likely do _not_ want to use SpinLock or any other
 * kind of spinlock.  Use SharedMutex instead.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `likely`

```
/*
 * N.B. You most likely do _not_ want to use SpinLock or any other
 * kind of spinlock.  Use SharedMutex instead.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `limitations`

```
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `load`

```
    // mainly for debugging purposes.
    [[nodiscard]] i32 bits() const noexcept { return bits_.load(std::memory_order::acquire); }

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `lock`

```
 * N.B. You most likely do _not_ want to use SpinLock or any other
 * kind of spinlock.  Use SharedMutex instead.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `lock_`

```
 *    RWTicketSpinLock<..., true> (kFavorWriter = true, that is, strict
 *    writer priority) is NOT reentrant, even for lock_shared().
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `lock_shared`

```
 *    RWTicketSpinLock<..., true> (kFavorWriter = true, that is, strict
 *    writer priority) is NOT reentrant, even for lock_shared().
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `lock_upgrade`

```
    // UpgradeLockable Concept
    void lock_upgrade() noexcept {
        while (!try_lock_upgrade()) {
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `locked_`

```
export struct ScopedTryLock {
    ScopedTryLock(SpinLock &lock) : lock_(lock) { locked_ = lock_.try_lock(); }

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `locking`

```
 * thread that's blocked, and you can't prevent userspace
 * programs blocking.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `locklessinc`

```
 *
 *  Ref: http://locklessinc.com/articles/locks
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `locks`

```
 *
 * In short, spinlocks in preemptive multi-tasking operating systems
 * have serious problems and fast mutexes like SharedMutex are almost
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `logical`

```
 *  performance when the number of competing threads is less than or
 *  equal to the number of logical CPUs.  Even as the number of
 *  threads gets ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `lot`

```
 *  RWTicketSpinLock shows more balanced READ/WRITE performance.  If
 *  your application really needs a lot more threads, and a
 *  higher-priority w...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `low`

```
 *
 *  Both locks here are faster than pthread_rwlock and have very low
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
```

[↑ Back to docs](spinlock_cppm_docs.md)


## M

### `mainly`

```

    // mainly for debugging purposes.
    [[nodiscard]] i32 bits() const noexcept { return bits_.load(std::memory_order::acquire); }
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `make`

```
 *
 * Spinlocks in an operating system kernel make much more sense than
 * they do in userspace.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `making`

```
 *    attempts to reacquire the lock in shared mode by threads that already
 *    hold it in shared mode, making the lock non-reentrant.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `max`

```
2. Contention Benchmark      90% read  10% write
Benchmark                    hits       average    min       max        sigma
-----------------------...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `may`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `memory_order`

```
        static_assert(READER > WRITER + UPGRADED, "wrong bits!");
        bits_.fetch_and(~(WRITER | UPGRADED), std::memory_order::release);
    }
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `might`

```
    void unlock_and_lock_upgrade() noexcept {
        // need to do it in two steps here -- as the UPGRADED bit might be OR-ed at
        // the same ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `min`

```
 *  about for why a spin lock is frequently a bad idea generally.)
 *  SpinLock has minimal overhead, and comparable contention
 *  performance when t...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `minimal`

```
 *  about for why a spin lock is frequently a bad idea generally.)
 *  SpinLock has minimal overhead, and comparable contention
 *  performance when t...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `mode`

```
 *    The lock will not grant any new shared (read) accesses while a thread
 *    attempting to acquire the lock in write mode is blocked. (That is,
 ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `more`

```
 *
 * Spinlocks in an operating system kernel make much more sense than
 * they do in userspace.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `most`

```
/*
 * N.B. You most likely do _not_ want to use SpinLock or any other
 * kind of spinlock.  Use SharedMutex instead.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `much`

```
 *
 * Spinlocks in an operating system kernel make much more sense than
 * they do in userspace.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `multi`

```
 *
 * In short, spinlocks in preemptive multi-tasking operating systems
 * have serious problems and fast mutexes like SharedMutex are almost
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `mutexes`

```
 * In short, spinlocks in preemptive multi-tasking operating systems
 * have serious problems and fast mutexes like SharedMutex are almost
 * certainl...
```

[↑ Back to docs](spinlock_cppm_docs.md)


## N

### `NOT`

```
 *    RWTicketSpinLock<..., true> (kFavorWriter = true, that is, strict
 *    writer priority) is NOT reentrant, even for lock_shared().
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Note`

```
 *
 * Note that the unfairness here is extreme: if the lock is
 * continually accessed for read, writers will never get a chance.  If
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `need`

```
 *  RWTicketSpinLock shows more balanced READ/WRITE performance.  If
 *  your application really needs a lot more threads, and a
 *  higher-priority w...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `needs`

```
 *  RWTicketSpinLock shows more balanced READ/WRITE performance.  If
 *  your application really needs a lot more threads, and a
 *  higher-priority w...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `never`

```
 * Note that the unfairness here is extreme: if the lock is
 * continually accessed for read, writers will never get a chance.  If
 * the lock can be ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `new`

```
 *
 *    The lock will not grant any new shared (read) accesses while a thread
 *    attempting to acquire the lock in write mode is blocked. (That is...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `nice`

```
 * A simple, small (4-bytes), but unfair rwlock.  Use it when you want
 * a nice writer and don't expect a lot of write/read contention, or
 * when yo...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `nodiscard`

```
    // mainly for debugging purposes.
    [[nodiscard]] i32 bits() const noexcept { return bits_.load(std::memory_order::acquire); }

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `noexcept`

```
    // Lockable Concept
    void lock() noexcept {
        while (!try_lock()) {
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `non`

```
 *    attempts to reacquire the lock in shared mode by threads that already
 *    hold it in shared mode, making the lock non-reentrant.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `not`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `note`

```
 *
 *  For a spinlock, SpinLock is a reasonable choice.  (See the note
 *  about for why a spin lock is frequently a bad idea generally.)
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `number`

```
 *  SpinLock has minimal overhead, and comparable contention
 *  performance when the number of competing threads is less than or
 *  equal to the num...
```

[↑ Back to docs](spinlock_cppm_docs.md)


## O

### `obtain`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `one`

```
 *  your application really needs a lot more threads, and a
 *  higher-priority writer, prefer one of the RWTicketSpinLock locks.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `only`

```
 *
 *    RWTicketSpinLock locks can only be used with GCC on x86/x86-64
 *    based systems.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `operating`

```
 *
 * In short, spinlocks in preemptive multi-tasking operating systems
 * have serious problems and fast mutexes like SharedMutex are almost
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `operator`

```

    SpinLock &operator=(SpinLock const &) = delete;

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `optimizing`

```
        // fetch_add is considerably (100%) faster than compare_exchange,
        // so here we are optimizing for the common (lock success) case.
   ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `org`

```
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `other`

```
/*
 * N.B. You most likely do _not_ want to use SpinLock or any other
 * kind of spinlock.  Use SharedMutex instead.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `out`

```
 *  For a spinlock, SpinLock is a reasonable choice.  (See the note
 *  about for why a spin lock is frequently a bad idea generally.)
 *  SpinLock ha...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `overhead`

```
 *  Both locks here are faster than pthread_rwlock and have very low
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
 *  are ve...
```

[↑ Back to docs](spinlock_cppm_docs.md)


## P

### `PAUSE`

```
        while (!try_lock()) {
            PAUSE;
        }
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `particularly`

```
 *  are very compact (4/8 bytes), so are suitable for per-instance
 *  based locking, particularly when contention is not expected.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `per`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `performance`

```
 *  SpinLock has minimal overhead, and comparable contention
 *  performance when the number of competing threads is less than or
 *  equal to the num...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `permission`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `permissions`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `preemptive`

```
 *
 * In short, spinlocks in preemptive multi-tasking operating systems
 * have serious problems and fast mutexes like SharedMutex are almost
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `prefer`

```
 *  your application really needs a lot more threads, and a
 *  higher-priority writer, prefer one of the RWTicketSpinLock locks.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `prevent`

```
 * than wasting a timeslice repeatedly querying a lock held by a
 * thread that's blocked, and you can't prevent userspace
 * programs blocking.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `priority`

```
 *  your application really needs a lot more threads, and a
 *  higher-priority writer, prefer one of the RWTicketSpinLock locks.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `private`

```

private:
    std::atomic<i32> bits_;
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `probably`

```
 * continually accessed for read, writers will never get a chance.  If
 * the lock can be that highly contended this class is probably not an
 * ideal...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `problems`

```
 * In short, spinlocks in preemptive multi-tasking operating systems
 * have serious problems and fast mutexes like SharedMutex are almost
 * certainl...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `programs`

```
 * thread that's blocked, and you can't prevent userspace
 * programs blocking.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `promoted`

```
    // for existing readers to finish and release their read locks. This
    // helps avoid starving writers (promoted from upgraders).
    bool try_l...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `pthread_rwlock`

```
 *
 *  Both locks here are faster than pthread_rwlock and have very low
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `pthread_rwlock_t`

```
RWTicketSpinLock Read        769571     215ns      78ns      33.4us     251ns
pthread_rwlock_t Write       84248      2.48us     99ns      269us      ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `public`

```

public:
    constexpr SpinLock() : bits_(0) {}
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `purposes`

```

    // mainly for debugging purposes.
    [[nodiscard]] i32 bits() const noexcept { return bits_.load(std::memory_order::acquire); }
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `put`

```
 * have serious problems and fast mutexes like SharedMutex are almost
 * certainly the better choice, because letting the OS scheduler put a
 * thread...
```

[↑ Back to docs](spinlock_cppm_docs.md)


## Q

### `querying`

```
 * thread to sleep is better for system responsiveness and throughput
 * than wasting a timeslice repeatedly querying a lock held by a
 * thread that'...
```

[↑ Back to docs](spinlock_cppm_docs.md)


## R

### `READ`

```
 *  threads gets larger, SpinLock can still be very competitive in
 *  READ, although it is slower on WRITE, and also inherently unfair
 *  to writers...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `READER`

```
export class SpinLock {
    enum : i32 { READER = 4, UPGRADED = 2, WRITER = 1 };

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `RWTicketSpinLock`

```
 *
 *  RWTicketSpinLock shows more balanced READ/WRITE performance.  If
 *  your application really needs a lot more threads, and a
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Read`

```
 *
 * Two Read-Write spin lock implementations.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Ref`

```
 *
 *  Ref: http://locklessinc.com/articles/locks
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Return`

```

    // Attempt to acquire writer permission. Return false if we didn't get it.
    bool try_lock() noexcept {
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `reacquire`

```
 *    acquires and releases the exclusive lock.) This also applies for
 *    attempts to reacquire the lock in shared mode by threads that already
 * ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `read`

```
 * certainly the better choice, because letting the OS scheduler put a
 * thread to sleep is better for system responsiveness and throughput
 * than w...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `reader`

```
 *    RWTicketSpinLock<32> only allows up to 2^8 - 1 concurrent
 *    readers and writers.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `readers`

```
 *    RWTicketSpinLock<32> only allows up to 2^8 - 1 concurrent
 *    readers and writers.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `really`

```
 *  RWTicketSpinLock shows more balanced READ/WRITE performance.  If
 *  your application really needs a lot more threads, and a
 *  higher-priority w...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `reasonable`

```
 *
 *  For a spinlock, SpinLock is a reasonable choice.  (See the note
 *  about for why a spin lock is frequently a bad idea generally.)
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `reentrant`

```
 *    RWTicketSpinLock<..., true> (kFavorWriter = true, that is, strict
 *    writer priority) is NOT reentrant, even for lock_shared().
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `related`

```
 * It currently implements most of the Lockable, SharedLockable and
 * UpgradeLockable concepts except the TimedLockable related locking/unlocking
 * ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `release`

```
 *    to acquire it in write mode, no one else can acquire it in shared mode
 *    until these N threads release the lock and then the blocked thread
...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `releases`

```
 *    until these N threads release the lock and then the blocked thread
 *    acquires and releases the exclusive lock.) This also applies for
 *    ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `repeatedly`

```
 * thread to sleep is better for system responsiveness and throughput
 * than wasting a timeslice repeatedly querying a lock held by a
 * thread that'...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `required`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `responsible`

```

    // Writer is responsible for clearing up both the UPGRADED and WRITER bits.
    void unlock() noexcept {
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `responsiveness`

```
 * certainly the better choice, because letting the OS scheduler put a
 * thread to sleep is better for system responsiveness and throughput
 * than w...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `return`

```
        i32 expect = 0;
        return bits_.compare_exchange_strong(expect, WRITER, std::memory_order::acq_rel);
    }
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `rwlock`

```
 *
 *  Both locks here are faster than pthread_rwlock and have very low
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `rwlocks`

```
 * a nice writer and don't expect a lot of write/read contention, or
 * when you need small rwlocks since you are creating a large number
 * of them.
```

[↑ Back to docs](spinlock_cppm_docs.md)


## S

### `ScopedSpinLock`

```

export class ScopedSpinLock {
public:
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `ScopedTryLock`

```

export struct ScopedTryLock {
    ScopedTryLock(SpinLock &lock) : lock_(lock) { locked_ = lock_.try_lock(); }
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `See`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Setting`

```
    // find out someone is a writer or upgrader.
    // Setting the UPGRADED bit would allow a writer-to-be to indicate
    // its intention to write ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `SharedLockable`

```
 *
 * It currently implements most of the Lockable, SharedLockable and
 * UpgradeLockable concepts except the TimedLockable related locking/unlocking
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `SharedMutex`

```
 * N.B. You most likely do _not_ want to use SpinLock or any other
 * kind of spinlock.  Use SharedMutex instead.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Single`

```
------------------------------------------------------------------------------
1. Single thread benchmark (read/write lock + unlock overhead)
Benchmar...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `SpinLock`

```
/*
 * N.B. You most likely do _not_ want to use SpinLock or any other
 * kind of spinlock.  Use SharedMutex instead.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Spinlocks`

```
 *
 * Spinlocks in an operating system kernel make much more sense than
 * they do in userspace.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `same`

```
        // need to do it in two steps here -- as the UPGRADED bit might be OR-ed at
        // the same time when other threads are trying do try_lock...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `scheduler`

```
 * have serious problems and fast mutexes like SharedMutex are almost
 * certainly the better choice, because letting the OS scheduler put a
 * thread...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `sec`

```
1. Single thread benchmark (read/write lock + unlock overhead)
Benchmark                                    Iters   Total t    t/iter iter/sec
-------...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `sense`

```
 *
 * Spinlocks in an operating system kernel make much more sense than
 * they do in userspace.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `serious`

```
 * In short, spinlocks in preemptive multi-tasking operating systems
 * have serious problems and fast mutexes like SharedMutex are almost
 * certainl...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `shared`

```
 *    RWTicketSpinLock<..., true> (kFavorWriter = true, that is, strict
 *    writer priority) is NOT reentrant, even for lock_shared().
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `short`

```
 *
 * In short, spinlocks in preemptive multi-tasking operating systems
 * have serious problems and fast mutexes like SharedMutex are almost
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `shows`

```
 *
 *  RWTicketSpinLock shows more balanced READ/WRITE performance.  If
 *  your application really needs a lot more threads, and a
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `sigma`

```
2. Contention Benchmark      90% read  10% write
Benchmark                    hits       average    min       max        sigma
-----------------------...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `simple`

```
/*
 * A simple, small (4-bytes), but unfair rwlock.  Use it when you want
 * a nice writer and don't expect a lot of write/read contention, or
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `since`

```
 * a nice writer and don't expect a lot of write/read contention, or
 * when you need small rwlocks since you are creating a large number
 * of them.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `sleep`

```
 * certainly the better choice, because letting the OS scheduler put a
 * thread to sleep is better for system responsiveness and throughput
 * than w...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `slower`

```
 *  threads gets larger, SpinLock can still be very competitive in
 *  READ, although it is slower on WRITE, and also inherently unfair
 *  to writers...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `small`

```
/*
 * A simple, small (4-bytes), but unfair rwlock.  Use it when you want
 * a nice writer and don't expect a lot of write/read contention, or
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `software`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `someone`

```
    // Try to get reader permission on the lock. This can fail if we
    // find out someone is a writer or upgrader.
    // Setting the UPGRADED bit ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `specific`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `spin`

```
 * N.B. You most likely do _not_ want to use SpinLock or any other
 * kind of spinlock.  Use SharedMutex instead.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `spinlock`

```
 * N.B. You most likely do _not_ want to use SpinLock or any other
 * kind of spinlock.  Use SharedMutex instead.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `spinlocks`

```
 *
 * In short, spinlocks in preemptive multi-tasking operating systems
 * have serious problems and fast mutexes like SharedMutex are almost
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `starving`

```
    // for existing readers to finish and release their read locks. This
    // helps avoid starving writers (promoted from upgraders).
    bool try_l...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `static_assert`

```
    void unlock() noexcept {
        static_assert(READER > WRITER + UPGRADED, "wrong bits!");
        bits_.fetch_and(~(WRITER | UPGRADED), std::memo...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `status`

```

    // Downgrade the lock from writer status to reader status.
    void unlock_and_lock_shared() noexcept {
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `std`

```
        static_assert(READER > WRITER + UPGRADED, "wrong bits!");
        bits_.fetch_and(~(WRITER | UPGRADED), std::memory_order::release);
    }
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `steps`

```
    void unlock_and_lock_upgrade() noexcept {
        // need to do it in two steps here -- as the UPGRADED bit might be OR-ed at
        // the same ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `still`

```
 *  equal to the number of logical CPUs.  Even as the number of
 *  threads gets larger, SpinLock can still be very competitive in
 *  READ, although ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `strict`

```
 *
 *    RWTicketSpinLock<..., true> (kFavorWriter = true, that is, strict
 *    writer priority) is NOT reentrant, even for lock_shared().
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `struct`

```

export struct ScopedTryLock {
    ScopedTryLock(SpinLock &lock) : lock_(lock) { locked_ = lock_.try_lock(); }
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `success`

```
        // fetch_add is considerably (100%) faster than compare_exchange,
        // so here we are optimizing for the common (lock success) case.
   ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `suitable`

```
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
 *  are very compact (4/8 bytes), so are suitable for per-instance
 *  based lo...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `system`

```
 *
 * In short, spinlocks in preemptive multi-tasking operating systems
 * have serious problems and fast mutexes like SharedMutex are almost
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `systems`

```
 *
 * In short, spinlocks in preemptive multi-tasking operating systems
 * have serious problems and fast mutexes like SharedMutex are almost
```

[↑ Back to docs](spinlock_cppm_docs.md)


## T

### `That`

```
 *    The lock will not grant any new shared (read) accesses while a thread
 *    attempting to acquire the lock in write mode is blocked. (That is,
 ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `The`

```
 *  Both locks here are faster than pthread_rwlock and have very low
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
 *  are ve...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `They`

```
 *  Both locks here are faster than pthread_rwlock and have very low
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
 *  are ve...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `This`

```
 *    until these N threads release the lock and then the blocked thread
 *    acquires and releases the exclusive lock.) This also applies for
 *    ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `TimedLockable`

```
 * It currently implements most of the Lockable, SharedLockable and
 * UpgradeLockable concepts except the TimedLockable related locking/unlocking
 * ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Total`

```
1. Single thread benchmark (read/write lock + unlock overhead)
Benchmark                                    Iters   Total t    t/iter iter/sec
-------...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Try`

```

    // Try to get reader permission on the lock. This can fail if we
    // find out someone is a writer or upgrader.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Two`

```
 *
 * Two Read-Write spin lock implementations.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `tasking`

```
 *
 * In short, spinlocks in preemptive multi-tasking operating systems
 * have serious problems and fast mutexes like SharedMutex are almost
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `than`

```
 * thread to sleep is better for system responsiveness and throughput
 * than wasting a timeslice repeatedly querying a lock held by a
 * thread that'...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `that`

```
 * than wasting a timeslice repeatedly querying a lock held by a
 * thread that's blocked, and you can't prevent userspace
 * programs blocking.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `the`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `their`

```
    // its intention to write and block any new readers while waiting
    // for existing readers to finish and release their read locks. This
    // ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `them`

```
 * when you need small rwlocks since you are creating a large number
 * of them.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `then`

```
 *    to acquire it in write mode, no one else can acquire it in shared mode
 *    until these N threads release the lock and then the blocked thread
...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `there`

```
        // Note: when failed, we cannot flip the UPGRADED bit back,
        // as in this case there is either another upgrade lock or a write lock.
 ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `these`

```
 *    to acquire it in write mode, no one else can acquire it in shared mode
 *    until these N threads release the lock and then the blocked thread
...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `they`

```
 * Spinlocks in an operating system kernel make much more sense than
 * they do in userspace.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `this`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `thread`

```
 * certainly the better choice, because letting the OS scheduler put a
 * thread to sleep is better for system responsiveness and throughput
 * than w...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `threads`

```
 *  SpinLock has minimal overhead, and comparable contention
 *  performance when the number of competing threads is less than or
 *  equal to the num...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `throughput`

```
 * certainly the better choice, because letting the OS scheduler put a
 * thread to sleep is better for system responsiveness and throughput
 * than w...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `time`

```
 * thread to sleep is better for system responsiveness and throughput
 * than wasting a timeslice repeatedly querying a lock held by a
 * thread that'...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `timeslice`

```
 * thread to sleep is better for system responsiveness and throughput
 * than wasting a timeslice repeatedly querying a lock held by a
 * thread that'...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `true`

```
 *
 *    RWTicketSpinLock<..., true> (kFavorWriter = true, that is, strict
 *    writer priority) is NOT reentrant, even for lock_shared().
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `try`

```
    void lock() noexcept {
        while (!try_lock()) {
            PAUSE;
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `try_lock`

```
    void lock() noexcept {
        while (!try_lock()) {
            PAUSE;
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `try_lock_shared`

```
    void lock_shared() noexcept {
        while (!try_lock_shared()) {
            PAUSE;
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `try_lock_upgrade`

```
    void lock_upgrade() noexcept {
        while (!try_lock_upgrade()) {
            PAUSE;
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `try_unlock_upgrade_and_lock`

```
    void unlock_upgrade_and_lock() noexcept {
        while (!try_unlock_upgrade_and_lock()) {
            PAUSE;
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `trying`

```
        // need to do it in two steps here -- as the UPGRADED bit might be OR-ed at
        // the same time when other threads are trying do try_lock...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `two`

```
    void unlock_and_lock_upgrade() noexcept {
        // need to do it in two steps here -- as the UPGRADED bit might be OR-ed at
        // the same ...
```

[↑ Back to docs](spinlock_cppm_docs.md)


## U

### `UPGRADED`

```
export class SpinLock {
    enum : i32 { READER = 4, UPGRADED = 2, WRITER = 1 };

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Unless`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `UpgradeLockable`

```
 * It currently implements most of the Lockable, SharedLockable and
 * UpgradeLockable concepts except the TimedLockable related locking/unlocking
 * ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Use`

```
 * N.B. You most likely do _not_ want to use SpinLock or any other
 * kind of spinlock.  Use SharedMutex instead.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `under`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `unfair`

```
 *  threads gets larger, SpinLock can still be very competitive in
 *  READ, although it is slower on WRITE, and also inherently unfair
 *  to writers...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `unfairness`

```
 *
 * Note that the unfairness here is extreme: if the lock is
 * continually accessed for read, writers will never get a chance.  If
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `unlock`

```
------------------------------------------------------------------------------
1. Single thread benchmark (read/write lock + unlock overhead)
Benchmar...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `unlock_and_lock_shared`

```
    // Downgrade the lock from writer status to reader status.
    void unlock_and_lock_shared() noexcept {
        bits_.fetch_add(READER, std::memor...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `unlock_and_lock_upgrade`

```
    // write unlock and upgrade lock atomically
    void unlock_and_lock_upgrade() noexcept {
        // need to do it in two steps here -- as the UPG...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `unlock_shared`

```

    void unlock_shared() noexcept { bits_.fetch_add(-READER, std::memory_order::release); }

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `unlock_upgrade`

```

    void unlock_upgrade() noexcept { bits_.fetch_add(-UPGRADED, std::memory_order::acq_rel); }

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `unlock_upgrade_and_lock`

```
    // unlock upgrade and try to acquire write lock
    void unlock_upgrade_and_lock() noexcept {
        while (!try_unlock_upgrade_and_lock()) {
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `unlock_upgrade_and_lock_shared`

```
    // unlock upgrade and read lock atomically
    void unlock_upgrade_and_lock_shared() noexcept { bits_.fetch_add(READER - UPGRADED, std::memory_ord...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `unlocking`

```
 * It currently implements most of the Lockable, SharedLockable and
 * UpgradeLockable concepts except the TimedLockable related locking/unlocking
 * ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `until`

```
 *    to acquire it in write mode, no one else can acquire it in shared mode
 *    until these N threads release the lock and then the blocked thread
...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `upgradable`

```

    // try to acquire an upgradable lock.
    bool try_lock_upgrade() noexcept {
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `upgrade`

```
    // UpgradeLockable Concept
    void lock_upgrade() noexcept {
        while (!try_lock_upgrade()) {
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `upgrader`

```
    // Try to get reader permission on the lock. This can fail if we
    // find out someone is a writer or upgrader.
    // Setting the UPGRADED bit ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `upgraders`

```
    // for existing readers to finish and release their read locks. This
    // helps avoid starving writers (promoted from upgraders).
    bool try_l...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `use`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `used`

```
 *
 *    RWTicketSpinLock locks can only be used with GCC on x86/x86-64
 *    based systems.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `userspace`

```
 * than wasting a timeslice repeatedly querying a lock held by a
 * thread that's blocked, and you can't prevent userspace
 * programs blocking.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `usually`

```
 *  Both locks here are faster than pthread_rwlock and have very low
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
 *  are ve...
```

[↑ Back to docs](spinlock_cppm_docs.md)


## V

### `Version`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `value`

```
        // so here we are optimizing for the common (lock success) case.
        i32 value = bits_.fetch_add(READER, std::memory_order::acquire);
    ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `very`

```
 *
 *  Both locks here are faster than pthread_rwlock and have very low
 *  overhead (usually 20-30ns).  They don't use any system mutexes and
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `void`

```
    // Lockable Concept
    void lock() noexcept {
        while (!try_lock()) {
```

[↑ Back to docs](spinlock_cppm_docs.md)


## W

### `WARRANTIES`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `WITHOUT`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `WRITE`

```
 *  threads gets larger, SpinLock can still be very competitive in
 *  READ, although it is slower on WRITE, and also inherently unfair
 *  to writers...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `WRITER`

```
export class SpinLock {
    enum : i32 { READER = 4, UPGRADED = 2, WRITER = 1 };

```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Write`

```
 *
 * Two Read-Write spin lock implementations.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Writer`

```
 *
 *    RWTicketSpinLock<..., true> (kFavorWriter = true, that is, strict
 *    writer priority) is NOT reentrant, even for lock_shared().
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `waiting`

```
    // Setting the UPGRADED bit would allow a writer-to-be to indicate
    // its intention to write and block any new readers while waiting
    // fo...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `want`

```
/*
 * N.B. You most likely do _not_ want to use SpinLock or any other
 * kind of spinlock.  Use SharedMutex instead.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `wasting`

```
 * thread to sleep is better for system responsiveness and throughput
 * than wasting a timeslice repeatedly querying a lock held by a
 * thread that'...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `when`

```
 *  are very compact (4/8 bytes), so are suitable for per-instance
 *  based locking, particularly when contention is not expected.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `while`

```
 *
 *    The lock will not grant any new shared (read) accesses while a thread
 *    attempting to acquire the lock in write mode is blocked. (That is...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `why`

```
 *  For a spinlock, SpinLock is a reasonable choice.  (See the note
 *  about for why a spin lock is frequently a bad idea generally.)
 *  SpinLock ha...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `will`

```
 *
 *    The lock will not grant any new shared (read) accesses while a thread
 *    attempting to acquire the lock in write mode is blocked. (That is...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `with`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `would`

```
    // find out someone is a writer or upgrader.
    // Setting the UPGRADED bit would allow a writer-to-be to indicate
    // its intention to write ...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `write`

```
 *  READ, although it is slower on WRITE, and also inherently unfair
 *  to writers.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `writer`

```
 *  READ, although it is slower on WRITE, and also inherently unfair
 *  to writers.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `writers`

```
 *  READ, although it is slower on WRITE, and also inherently unfair
 *  to writers.
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `writing`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `wrong`

```
    void unlock() noexcept {
        static_assert(READER > WRITER + UPGRADED, "wrong bits!");
        bits_.fetch_and(~(WRITER | UPGRADED), std::memo...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `www`

```
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)


## X

### `Xeon`

```
========================================================================
Benchmark on (Intel(R) Xeon(R) CPU  L5630  @ 2.13GHz)  8 cores(16 HTs)
======...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `Xin`

```
 *
 * @author Xin Liu <xliux@fb.com>
 */
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `x86`

```
 *
 *    RWTicketSpinLock locks can only be used with GCC on x86/x86-64
 *    based systems.
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `xliux`

```
 *
 * @author Xin Liu <xliux@fb.com>
 */
```

[↑ Back to docs](spinlock_cppm_docs.md)


## Y

### `You`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `you`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](spinlock_cppm_docs.md)

### `your`

```
 *  RWTicketSpinLock shows more balanced READ/WRITE performance.  If
 *  your application really needs a lot more threads, and a
 *  higher-priority w...
```

[↑ Back to docs](spinlock_cppm_docs.md)


## _

### `_not_`

```
/*
 * N.B. You most likely do _not_ want to use SpinLock or any other
 * kind of spinlock.  Use SharedMutex instead.
```

[↑ Back to docs](spinlock_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
