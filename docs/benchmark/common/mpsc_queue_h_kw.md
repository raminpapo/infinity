# Keywords Index: mpsc_queue.h

**Source:** `benchmark/common/mpsc_queue.h`
**Total Keywords:** 301

---


## A

### `ACTION`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `AND`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `ANY`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `ARISING`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `AUTHORS`

```
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTH...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Adas`

```
//
// This MPSC queue comes from Dolev Adas
// https://arxiv.org/abs/2010.14189
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `abort`

```
    if (ret != 0) {
        abort();
    }
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `above`

```
//
// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `abs`

```
// This MPSC queue comes from Dolev Adas
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Cons...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `adding`

```
                n->is_set_.store(1, std::memory_order_relaxed); // need this to signal the thread that the data is ready
                if (index == ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `again`

```
                                if (scanN->is_set_.load(std::memory_order_acquire) ==
                                    1) { // there is another ele...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `align`

```
#define NODE_SIZE 1620
static inline void *align_malloc(size_t align, size_t size) {
    void *ptr;
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `align_malloc`

```
#define NODE_SIZE 1620
static inline void *align_malloc(size_t align, size_t size) {
    void *ptr;
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `alignas`

```

        alignas(CACHE_LINE_SIZE) Node curr_buffer_[NODE_SIZE];

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `all`

```
//
// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `allocate`

```
                BufferList *next_ = (temp_tail->next_).load(std::memory_order_acquire);
                if (next_ == NULL) { // we do not have a next_...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `allocating`

```
                n->is_set_.store(1, std::memory_order_relaxed); // need this to signal the thread that the data is ready
                if (index == ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `amount`

```
            unsigned int prev_size =
                buffer_size_ * (temp_tail->position_in_queue_ - 1); // the amount of items in the queue without t...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `and`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `another`

```
                                if (scanN->is_set_.load(std::memory_order_acquire) ==
                                    1) { // there is another ele...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `any`

```
// MIT License
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `are`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `array`

```
    unsigned int buffer_size_;
    BufferList *head_of_queue_; // the first array that contains data for the thread that takes elements from the queue...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `arxiv`

```
// This MPSC queue comes from Dolev Adas
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Cons...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `associated`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `atomic`

```

#include <atomic>
#include <iostream>
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## B

### `BUT`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `BufferList`

```

    struct BufferList {
        BufferList() : next_(NULL), prev_(NULL), head_(0), position_in_queue_(0) {}
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `back`

```
        unsigned int location = tail_.fetch_add(1, std::memory_order_seq_cst);
        bool go_back = false;
        while (true) {
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `beginning`

```
    std::atomic<BufferList *>
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elemen...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `bool`

```
    // return false if the queue is empty
    bool dequeue(T &data) {
        while (true) {
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `break`

```
                            if (n->is_set_.load(std::memory_order_acquire) == 1) {
                                break;
                            ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `buffer`

```
        BufferList() : next_(NULL), prev_(NULL), head_(0), position_in_queue_(0) {}
        BufferList(unsigned int buffer_size_z) : next_(NULL), prev...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `buffer_size_`

```
        BufferList() : next_(NULL), prev_(NULL), head_(0), position_in_queue_(0) {}
        BufferList(unsigned int buffer_size_z) : next_(NULL), prev...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `buffer_size_z`

```
        BufferList() : next_(NULL), prev_(NULL), head_(0), position_in_queue_(0) {}
        BufferList(unsigned int buffer_size_z) : next_(NULL), prev...
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## C

### `CACHE_LINE_SIZE`

```
#define QUEUE_PAGE_SIZE 4096
#define CACHE_LINE_SIZE 64
#define NODE_SIZE 1620
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `CAS`

```
                            .compare_exchange_strong(Nullptr,
                                                     newArr)) { //	if (CAS(tail_of_queue...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `CLAIM`

```
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTH...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `CONNECTION`

```
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
// OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEAL...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `CONTRACT`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `COPYRIGHT`

```
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTH...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Consumer`

```
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Consumer Queue
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Copyright`

```
// Copyright (c) 2020 Dolev
// MIT License
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `cache_line_pad`

```

    typedef char cache_line_pad[64];

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `can`

```

                            //************* scan****************************
                            BufferList *scanhead_of_queue = head_of_queu...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `cas`

```
                        free(newArr);
                        // if several threads try simultaneously and the cas fail one succeed - delete the rest
...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `char`

```
// MIT License
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `charge`

```
// MIT License
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `class`

```

template <class T>
class MPSCQueue {
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `comes`

```
//
// This MPSC queue comes from Dolev Adas
// https://arxiv.org/abs/2010.14189
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `compare_exchange_strong`

```

                    if (!(temp_tail->next_).compare_exchange_strong(Nullptr, newArr)) {
                        free(newArr);
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `conditions`

```
// copies of the Software, and to permit persons to whom the Software is
// furnished to do so, subject to the following conditions:
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `const`

```

        Node(const Node &n) {
            data_ = n.data_;
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `consumer`

```
    unsigned int buffer_size_;
    BufferList *head_of_queue_; // the first array that contains data for the thread that takes elements from the queue...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `contains`

```
    unsigned int buffer_size_;
    BufferList *head_of_queue_; // the first array that contains data for the thread that takes elements from the queue...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `continue`

```
                    head_of_queue_->head_++;
                    continue;
                }
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `copies`

```
// to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
// copies of the Software, and to permit persons to whom the Software is
...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `copy`

```
// MIT License
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `copyright`

```
//
// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `curr_buffer_`

```
        BufferList(unsigned int buffer_size_z) : next_(NULL), prev_(NULL), head_(0), position_in_queue_(1) {
            memset(curr_buffer_, 0, NODE_...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `current`

```
                return false;
            } else if (head_of_queue_->head_ < buffer_size_) { // there is elements in the current array.
              ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## D

### `DAMAGES`

```
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTH...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `DEALINGS`

```
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
// OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEAL...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Dolev`

```
// Copyright (c) 2020 Dolev
// MIT License
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `data`

```
    struct Node {
        Node() : data_(), is_set_(0) {}

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `data_`

```
    struct Node {
        Node() : data_(), is_set_(0) {}

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `deal`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `define`

```

#define QUEUE_PAGE_SIZE 4096
#define CACHE_LINE_SIZE 64
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `delete`

```
                                (temphead - 1) == temphead_of_queue->head_) { // if we moved to a new buffer ,we need to move forward the head_ so in
...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `dequeue`

```
    // return false if the queue is empty
    bool dequeue(T &data) {
        while (true) {
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `distribute`

```
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/o...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `documentation`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## E

### `EVENT`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `EXPRESS`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Efficient`

```
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Consumer Queue
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `elelemts`

```

        unsigned int head_; // we have one thread that takes out elelemts and it is the only one that moves the head_

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `element`

```
    unsigned int buffer_size_;
    BufferList *head_of_queue_; // the first array that contains data for the thread that takes elements from the queue...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `elements`

```
    unsigned int buffer_size_;
    BufferList *head_of_queue_; // the first array that contains data for the thread that takes elements from the queue...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `else`

```
                return false;
            } else if (head_of_queue_->head_ < buffer_size_) { // there is elements in the current array.
              ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `empty`

```

        std::atomic<char> is_set_; // if the node and its data are valid.  0- empty  , 1- set , 2 - handled
    };
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `end`

```
                                 scanhead++) {
                                if (scanhead >= buffer_size_) { // we reach the end of the buffer -move...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `enqueue`

```

    void enqueue(T const &data) {

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `evicted`

```
                                    1) { // there is another element that is set - the scan start again until him
                                    ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## F

### `FITNESS`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `FOR`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `FROM`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Fast`

```
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Consumer Queue
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Free`

```
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Consumer Queue
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `fail`

```
                        free(newArr);
                        // if several threads try simultaneously and the cas fail one succeed - delete the rest
...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `false`

```

    // return false if the queue is empty
    bool dequeue(T &data) {
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `fetch_add`

```
        BufferList *temp_tail;
        unsigned int location = tail_.fetch_add(1, std::memory_order_seq_cst);
        bool go_back = false;
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `files`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `first`

```
    unsigned int buffer_size_;
    BufferList *head_of_queue_; // the first array that contains data for the thread that takes elements from the queue...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `flag_buffer_all_handeld`

```
                unsigned int temphead = temphead_of_queue->head_;
                bool flag_move_to_new_buffer = false, flag_buffer_all_handeld = true...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `flag_move_to_new_buffer`

```
                unsigned int temphead = temphead_of_queue->head_;
                bool flag_move_to_new_buffer = false, flag_buffer_all_handeld = true...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `fold`

```
                        if (flag_buffer_all_handeld &&
                            flag_move_to_new_buffer) { // we want to "fold" the queue - if ther...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `following`

```
// copies of the Software, and to permit persons to whom the Software is
// furnished to do so, subject to the following conditions:
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `for`

```
    unsigned int buffer_size_;
    BufferList *head_of_queue_; // the first array that contains data for the thread that takes elements from the queue...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `forward`

```
                            if (flag_move_to_new_buffer &&
                                (temphead - 1) == temphead_of_queue->head_) { // if we move...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `free`

```
// MIT License
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `from`

```
//
// This MPSC queue comes from Dolev Adas
// https://arxiv.org/abs/2010.14189
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `furnished`

```
// copies of the Software, and to permit persons to whom the Software is
// furnished to do so, subject to the following conditions:
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## G

### `global`

```
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elements into (for the producers)
  ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `global_size`

```

            unsigned int global_size = buffer_size_ + prev_size; // the amount of items in the queue

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `go_back`

```
        unsigned int location = tail_.fetch_add(1, std::memory_order_seq_cst);
        bool go_back = false;
        while (true) {
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `got`

```
                        if (flag_buffer_all_handeld &&
                            flag_move_to_new_buffer) { // we want to "fold" the queue - if ther...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `granted`

```
// MIT License
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## H

### `HOLDERS`

```
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTH...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `handled`

```

        std::atomic<char> is_set_; // if the node and its data are valid.  0- empty  , 1- set , 2 - handled
    };
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `have`

```

        unsigned int head_; // we have one thread that takes out elelemts and it is the only one that moves the head_

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `head_`

```
    struct BufferList {
        BufferList() : next_(NULL), prev_(NULL), head_(0), position_in_queue_(0) {}
        BufferList(unsigned int buffer_siz...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `head_of_queue_`

```
    unsigned int buffer_size_;
    BufferList *head_of_queue_; // the first array that contains data for the thread that takes elements from the queue...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `hereby`

```
// MIT License
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `him`

```
                                if (scanN->is_set_.load(std::memory_order_acquire) ==
                                    1) { // there is another ele...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `https`

```
// This MPSC queue comes from Dolev Adas
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Cons...
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## I

### `IMPLIED`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `INCLUDING`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `include`

```
//
// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `included`

```
//
// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `including`

```
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `index`

```
            if (prev_size <= location && location < global_size) { // we are in the right buffer
                int index = location - prev_size;

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `inline`

```
#define NODE_SIZE 1620
static inline void *align_malloc(size_t align, size_t size) {
    void *ptr;
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `insert`

```
    std::atomic<BufferList *>
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elemen...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `int`

```
    void *ptr;
    int ret = posix_memalign(&ptr, align, size);
    if (ret != 0) {
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `into`

```
    std::atomic<BufferList *>
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elemen...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `iostream`

```
#include <atomic>
#include <iostream>
#include <stdlib.h>
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `is_set`

```
    struct Node {
        Node() : data_(), is_set_(0) {}

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `is_set_`

```
    struct Node {
        Node() : data_(), is_set_(0) {}

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `item`

```
                                    1) { // there is another element that is set - the scan start again until him
                                    ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `items`

```
            unsigned int prev_size =
                buffer_size_ * (temp_tail->position_in_queue_ - 1); // the amount of items in the queue without t...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `its`

```

        std::atomic<char> is_set_; // if the node and its data are valid.  0- empty  , 1- set , 2 - handled
    };
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## J

### `Jiffy`

```
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Consumer Queue
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## K

### `KIND`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `keep`

```
                        if (flag_buffer_all_handeld &&
                            flag_move_to_new_buffer) { // we want to "fold" the queue - if ther...
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## L

### `LIABILITY`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `LIABLE`

```
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTH...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `LIMITED`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `License`

```
// Copyright (c) 2020 Dolev
// MIT License
// Permission is hereby granted, free of charge, to any person obtaining a copy
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `last`

```
    std::atomic<BufferList *>
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elemen...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `limitation`

```
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `line`

```
#define NODE_SIZE 1620
static inline void *align_malloc(size_t align, size_t size) {
    void *ptr;
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `load`

```

        while (head_of_queue_->next_.load(std::memory_order_acquire) != NULL) {
            BufferList *next = head_of_queue_->next_.load(std::memory...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `location`

```
        BufferList *temp_tail;
        unsigned int location = tail_.fetch_add(1, std::memory_order_seq_cst);
        bool go_back = false;
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `look`

```
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elements into (for the producers)
  ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## M

### `MERCHANTABILITY`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `MIT`

```
// Copyright (c) 2020 Dolev
// MIT License
// Permission is hereby granted, free of charge, to any person obtaining a copy
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `MPSC`

```
//
// This MPSC queue comes from Dolev Adas
// https://arxiv.org/abs/2010.14189
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `MPSCQueue`

```
template <class T>
class MPSCQueue {
private:
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Memory`

```
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Consumer Queue
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Multi`

```
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Consumer Queue
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `memory_order_acquire`

```

        while (head_of_queue_->next_.load(std::memory_order_acquire) != NULL) {
            BufferList *next = head_of_queue_->next_.load(std::memory...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `memory_order_relaxed`

```
                n->data_ = data;
                n->is_set_.store(1, std::memory_order_relaxed); // need this to signal the thread that the data is re...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `memory_order_release`

```
                            data = tn->data_;
                            tn->is_set_.store(2, std::memory_order_release); // set taken
              ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `memory_order_seq_cst`

```
        while (true) {
            BufferList *temp_tail = tail_of_queue_.load(std::memory_order_seq_cst);
            unsigned int prev_size = buffer...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `memset`

```
        BufferList(unsigned int buffer_size_z) : next_(NULL), prev_(NULL), head_(0), position_in_queue_(1) {
            memset(curr_buffer_, 0, NODE_...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `merge`

```
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/o...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `modify`

```
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/o...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `move`

```

        unsigned int head_; // we have one thread that takes out elelemts and it is the only one that moves the head_

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `moved`

```
                            if (flag_move_to_new_buffer &&
                                (temphead - 1) == temphead_of_queue->head_) { // if we move...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `moves`

```

        unsigned int head_; // we have one thread that takes out elelemts and it is the only one that moves the head_

```

[↑ Back to docs](mpsc_queue_h_docs.md)


## N

### `NODE_SIZE`

```
#define CACHE_LINE_SIZE 64
#define NODE_SIZE 1620
static inline void *align_malloc(size_t align, size_t size) {
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `NONINFRINGEMENT`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `NOT`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `NULL`

```
    struct BufferList {
        BufferList() : next_(NULL), prev_(NULL), head_(0), position_in_queue_(0) {}
        BufferList(unsigned int buffer_siz...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Node`

```
private:
    struct Node {
        Node() : data_(), is_set_(0) {}
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Nullptr`

```
                    BufferList *newArr = new (buffer) BufferList(buffer_size_, temp_tail->position_in_queue_ + 1, temp_tail);
                    Buff...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `need`

```
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elements into (for the producers)
  ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `new`

```
        void *buffer = align_malloc(QUEUE_PAGE_SIZE, sizeof(BufferList));
        head_of_queue_ = new (buffer) BufferList(buffer_size_);
        tail...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `next`

```
    struct BufferList {
        BufferList() : next_(NULL), prev_(NULL), head_(0), position_in_queue_(0) {}
        BufferList(unsigned int buffer_siz...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `next_`

```
    struct BufferList {
        BufferList() : next_(NULL), prev_(NULL), head_(0), position_in_queue_(0) {}
        BufferList(unsigned int buffer_siz...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `node`

```

        std::atomic<char> is_set_; // if the node and its data are valid.  0- empty  , 1- set , 2 - handled
    };
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `not`

```
//
// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `notice`

```
//
// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `null`

```
                    tail_of_queue_.compare_exchange_strong(temp_tail,
                                                           next_); // if it is n...
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## O

### `OTHER`

```
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTH...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `OTHERWISE`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `OUT`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `obtaining`

```
// MIT License
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `once`

```
//
#pragma once

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `one`

```

        unsigned int head_; // we have one thread that takes out elelemts and it is the only one that moves the head_

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `only`

```

        unsigned int head_; // we have one thread that takes out elelemts and it is the only one that moves the head_

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `org`

```
// This MPSC queue comes from Dolev Adas
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Cons...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `out`

```
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## P

### `PARTICULAR`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `PROVIDED`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `PURPOSE`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Permission`

```
// MIT License
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Producers`

```
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Consumer Queue
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `permission`

```
//
// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `permit`

```
// to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
// copies of the Software, and to permit persons to whom the Software is
...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `person`

```
// MIT License
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `persons`

```
// to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
// copies of the Software, and to permit persons to whom the Software is
...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `place`

```
                            if (temphead_of_queue == tail_of_queue_.load(std::memory_order_acquire))
                                return false; // ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `points`

```

            temp_tail = tail_of_queue_.load(std::memory_order_acquire); // points to the last buffer in queue

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `portions`

```
// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `position_in_queue`

```
    struct BufferList {
        BufferList() : next_(NULL), prev_(NULL), head_(0), position_in_queue_(0) {}
        BufferList(unsigned int buffer_siz...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `position_in_queue_`

```
    struct BufferList {
        BufferList() : next_(NULL), prev_(NULL), head_(0), position_in_queue_(0) {}
        BufferList(unsigned int buffer_siz...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `posix_memalign`

```
    void *ptr;
    int ret = posix_memalign(&ptr, align, size);
    if (ret != 0) {
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `pragma`

```
//
#pragma once

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `prev`

```
    struct BufferList {
        BufferList() : next_(NULL), prev_(NULL), head_(0), position_in_queue_(0) {}
        BufferList(unsigned int buffer_siz...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `prev_`

```
    struct BufferList {
        BufferList() : next_(NULL), prev_(NULL), head_(0), position_in_queue_(0) {}
        BufferList(unsigned int buffer_siz...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `prev_size`

```
            BufferList *temp_tail = tail_of_queue_.load(std::memory_order_seq_cst);
            unsigned int prev_size = buffer_size_ * (temp_tail->po...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `private`

```
class MPSCQueue {
private:
    struct Node {
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `process`

```
                            n->is_set_.load(std::memory_order_acquire) ==
                                0) { // the data is valid and the element in...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `producers`

```
    std::atomic<BufferList *>
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elemen...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `ptr`

```
static inline void *align_malloc(size_t align, size_t size) {
    void *ptr;
    int ret = posix_memalign(&ptr, align, size);
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `public`

```

public:
    MPSCQueue(unsigned int size) : buffer_size_(NODE_SIZE), tail_of_queue_(NULL), tail_(0) {
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `publish`

```
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/o...
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## Q

### `QUEUE_PAGE_SIZE`

```

#define QUEUE_PAGE_SIZE 4096
#define CACHE_LINE_SIZE 64
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Queue`

```
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Consumer Queue
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `queue`

```
//
// This MPSC queue comes from Dolev Adas
// https://arxiv.org/abs/2010.14189
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## R

### `reach`

```
                                 scanhead++) {
                                if (scanhead >= buffer_size_) { // we reach the end of the buffer -move...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `ready`

```
                n->data_ = data;
                n->is_set_.store(1, std::memory_order_relaxed); // need this to signal the thread that the data is re...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `rest`

```
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `restriction`

```
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `ret`

```
    void *ptr;
    int ret = posix_memalign(&ptr, align, size);
    if (ret != 0) {
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `return`

```
    }
    return ptr;
}
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `right`

```
// Copyright (c) 2020 Dolev
// MIT License
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `rights`

```
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## S

### `SHALL`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `SOFTWARE`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Single`

```
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Consumer Queue
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Software`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `State`

```

                //---------------------------n->is_set.load() == State::empty-------------------------------------
                if (n->is_set_.loa...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `scan`

```

                            //************* scan****************************
                            BufferList *scanhead_of_queue = head_of_queu...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `scanhead`

```
                            //************* scan****************************
                            BufferList *scanhead_of_queue = head_of_queue...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `scanhead_of_queue`

```
                            //************* scan****************************
                            BufferList *scanhead_of_queue = head_of_queue...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `sell`

```
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/o...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `set`

```
    struct Node {
        Node() : data_(), is_set_(0) {}

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `several`

```
                        free(newArr);
                        // if several threads try simultaneously and the cas fail one succeed - delete the rest
...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `shall`

```
//
// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `signal`

```
                n->data_ = data;
                n->is_set_.store(1, std::memory_order_relaxed); // need this to signal the thread that the data is re...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `simultaneously`

```
                        free(newArr);
                        // if several threads try simultaneously and the cas fail one succeed - delete the rest
...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `single`

```
    unsigned int buffer_size_;
    BufferList *head_of_queue_; // the first array that contains data for the thread that takes elements from the queue...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `size`

```
#define NODE_SIZE 1620
static inline void *align_malloc(size_t align, size_t size) {
    void *ptr;
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `size_t`

```
#define NODE_SIZE 1620
static inline void *align_malloc(size_t align, size_t size) {
    void *ptr;
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `sizeof`

```
        BufferList(unsigned int buffer_size_z) : next_(NULL), prev_(NULL), head_(0), position_in_queue_(1) {
            memset(curr_buffer_, 0, NODE_...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `software`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `start`

```

        unsigned int position_in_queue_; // start with 1
    };
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `static`

```
#define NODE_SIZE 1620
static inline void *align_malloc(size_t align, size_t size) {
    void *ptr;
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `std`

```
#include <iostream>
#include <stdlib.h>
#include <string.h>
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `stdlib`

```
#include <iostream>
#include <stdlib.h>
#include <string.h>
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `still`

```
                            n->is_set_.load(std::memory_order_acquire) ==
                                0) { // the data is valid and the element in...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `store`

```
                            data = tn->data_;
                            tn->is_set_.store(2, std::memory_order_release); // set taken
              ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `string`

```
#include <stdlib.h>
#include <string.h>
#include <thread>
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `struct`

```
private:
    struct Node {
        Node() : data_(), is_set_(0) {}
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `stuck`

```
                        if (flag_buffer_all_handeld &&
                            flag_move_to_new_buffer) { // we want to "fold" the queue - if ther...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `subject`

```
// copies of the Software, and to permit persons to whom the Software is
// furnished to do so, subject to the following conditions:
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `sublicense`

```
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/o...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `substantial`

```
// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `succeed`

```
                        free(newArr);
                        // if several threads try simultaneously and the cas fail one succeed - delete the rest
...
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## T

### `T`

```
// Copyright (c) 2020 Dolev
// MIT License
// Permission is hereby granted, free of charge, to any person obtaining a copy
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `THE`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `TORT`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `The`

```
//
// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `This`

```
//
// This MPSC queue comes from Dolev Adas
// https://arxiv.org/abs/2010.14189
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `tail`

```
    std::atomic<BufferList *>
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elemen...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `tail_`

```
    std::atomic<BufferList *>
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elemen...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `tail_of_queue_`

```
    std::atomic<BufferList *>
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elemen...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `take`

```

        unsigned int head_; // we have one thread that takes out elelemts and it is the only one that moves the head_

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `taken`

```
                            data = tn->data_;
                            tn->is_set_.store(2, std::memory_order_release); // set taken
              ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `takes`

```

        unsigned int head_; // we have one thread that takes out elelemts and it is the only one that moves the head_

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `temp_tail`

```
        while (true) {
            BufferList *temp_tail = tail_of_queue_.load(std::memory_order_seq_cst);
            unsigned int prev_size = buffer...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `temphead`

```

                BufferList *temphead_of_queue = head_of_queue_;
                unsigned int temphead = temphead_of_queue->head_;
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `temphead_of_queue`

```

                BufferList *temphead_of_queue = head_of_queue_;
                unsigned int temphead = temphead_of_queue->head_;
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `template`

```

template <class T>
class MPSCQueue {
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `that`

```

        unsigned int head_; // we have one thread that takes out elelemts and it is the only one that moves the head_

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `the`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `there`

```
                return false;
            } else if (head_of_queue_->head_ < buffer_size_) { // there is elements in the current array.
              ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `this`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `thread`

```
#include <string.h>
#include <thread>

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `threads`

```
                        free(newArr);
                        // if several threads try simultaneously and the cas fail one succeed - delete the rest
...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `true`

```
    bool dequeue(T &data) {
        while (true) {
            BufferList *temp_tail = tail_of_queue_.load(std::memory_order_seq_cst);
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `try`

```

                while (n->is_set_.load(std::memory_order_acquire) == 0) { // is not set yet - try to take out set elements that are next_ in line

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `typedef`

```

    typedef char cache_line_pad[64];

```

[↑ Back to docs](mpsc_queue_h_docs.md)


## U

### `USE`

```
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
// OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEAL...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `uint_fast64_t`

```
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elements into (for the producers)
  ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `unsigned`

```
        BufferList() : next_(NULL), prev_(NULL), head_(0), position_in_queue_(0) {}
        BufferList(unsigned int buffer_size_z) : next_(NULL), prev...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `until`

```
                                if (scanN->is_set_.load(std::memory_order_acquire) ==
                                    1) { // there is another ele...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `upfront`

```
                            flag_move_to_new_buffer) { // we want to "fold" the queue - if there is a thread that got stuck - we want to keep only
   ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `use`

```
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/o...
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## V

### `valid`

```

        std::atomic<char> is_set_; // if the node and its data are valid.  0- empty  , 1- set , 2 - handled
    };
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `void`

```
#define NODE_SIZE 1620
static inline void *align_malloc(size_t align, size_t size) {
    void *ptr;
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## W

### `WARRANTIES`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `WARRANTY`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `WHETHER`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `WITH`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `WITHOUT`

```
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTAB...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `Wait`

```
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Consumer Queue
//
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `wait`

```
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elements into (for the producers)
  ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `want`

```
                        if (flag_buffer_all_handeld &&
                            flag_move_to_new_buffer) { // we want to "fold" the queue - if ther...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `where`

```
                            if (next_ == NULL)
                                return false; // if we do not have where to move

```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `which`

```
    std::atomic<BufferList *>
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elemen...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `while`

```

        while (head_of_queue_->next_.load(std::memory_order_acquire) != NULL) {
            BufferList *next = head_of_queue_->next_.load(std::memory...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `whom`

```
// to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
// copies of the Software, and to permit persons to whom the Software is
...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `will`

```
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elements into (for the producers)
  ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `with`

```
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)

### `without`

```
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation ...
```

[↑ Back to docs](mpsc_queue_h_docs.md)


## Y

### `yet`

```

                while (n->is_set_.load(std::memory_order_acquire) == 0) { // is not set yet - try to take out set elements that are next_ in line

```

[↑ Back to docs](mpsc_queue_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
