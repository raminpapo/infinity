# Keywords Index: udp_client.h

**Source:** `third_party/spdlog/include/spdlog/details/udp_client.h`
**Total Keywords:** 105

---


## A

### `AF_INET`

```

        sockAddr_.sin_family = AF_INET;
        sockAddr_.sin_port = htons(port);
```

[↑ Back to docs](udp_client_h_docs.md)

### `address`

```
            cleanup_();
            throw_spdlog_ex("error: Invalid address!");
        }
```

[↑ Back to docs](udp_client_h_docs.md)

### `and`

```
    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
    void send(const char *data, size_t n_bytes) {
```

[↑ Back to docs](udp_client_h_docs.md)

### `arpa`

```

#include <arpa/inet.h>
#include <cstring>
```

[↑ Back to docs](udp_client_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_client_h_docs.md)

### `Create`

```
        if (socket_ < 0) {
            throw_spdlog_ex("error: Create Socket Failed!");
        }
```

[↑ Back to docs](udp_client_h_docs.md)

### `c_str`

```

        if (::inet_aton(host.c_str(), &sockAddr_.sin_addr) == 0) {
            cleanup_();
```

[↑ Back to docs](udp_client_h_docs.md)

### `char`

```
        if (::setsockopt(socket_, SOL_SOCKET, SO_SNDBUF,
                         reinterpret_cast<const char *>(&option_value), sizeof(option_value))...
```

[↑ Back to docs](udp_client_h_docs.md)

### `class`

```

class udp_client {
    static constexpr int TX_BUFFER_SIZE = 1024 * 10;
```

[↑ Back to docs](udp_client_h_docs.md)

### `cleanup_`

```

    void cleanup_() {
        if (socket_ != -1) {
```

[↑ Back to docs](udp_client_h_docs.md)

### `client`

```

// Helper RAII over unix udp client socket.
// Will throw on construction if the socket creation failed.
```

[↑ Back to docs](udp_client_h_docs.md)

### `close`

```
        if (socket_ != -1) {
            ::close(socket_);
            socket_ = -1;
```

[↑ Back to docs](udp_client_h_docs.md)

### `common`

```
#include <netinet/udp.h>
#include <spdlog/common.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](udp_client_h_docs.md)

### `connection`

```
    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
    void send(const char *data, size_t n_bytes) {
```

[↑ Back to docs](udp_client_h_docs.md)

### `const`

```
// Helper RAII over unix udp client socket.
// Will throw on construction if the socket creation failed.

```

[↑ Back to docs](udp_client_h_docs.md)

### `constexpr`

```
class udp_client {
    static constexpr int TX_BUFFER_SIZE = 1024 * 10;
    int socket_ = -1;
```

[↑ Back to docs](udp_client_h_docs.md)

### `construction`

```
// Helper RAII over unix udp client socket.
// Will throw on construction if the socket creation failed.

```

[↑ Back to docs](udp_client_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_client_h_docs.md)

### `creation`

```
// Helper RAII over unix udp client socket.
// Will throw on construction if the socket creation failed.

```

[↑ Back to docs](udp_client_h_docs.md)

### `cstring`

```
#include <arpa/inet.h>
#include <cstring>
#include <netdb.h>
```

[↑ Back to docs](udp_client_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client_h_docs.md)

### `data`

```

    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
```

[↑ Back to docs](udp_client_h_docs.md)

### `details`

```
#include <spdlog/common.h>
#include <spdlog/details/os.h>
#include <sys/socket.h>
```

[↑ Back to docs](udp_client_h_docs.md)


## E

### `endif`

```
    #error "include udp_client-windows.h instead"
#endif

```

[↑ Back to docs](udp_client_h_docs.md)

### `errno`

```
            -1) {
            throw_spdlog_ex("sendto(2) failed", errno);
        }
```

[↑ Back to docs](udp_client_h_docs.md)

### `error`

```
#ifdef _WIN32
    #error "include udp_client-windows.h instead"
#endif
```

[↑ Back to docs](udp_client_h_docs.md)

### `exactly`

```

    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
```

[↑ Back to docs](udp_client_h_docs.md)


## F

### `Failed`

```
        if (socket_ < 0) {
            throw_spdlog_ex("error: Create Socket Failed!");
        }
```

[↑ Back to docs](udp_client_h_docs.md)

### `failed`

```
// Helper RAII over unix udp client socket.
// Will throw on construction if the socket creation failed.

```

[↑ Back to docs](udp_client_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_client_h_docs.md)

### `given`

```

    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
```

[↑ Back to docs](udp_client_h_docs.md)


## H

### `Helper`

```

// Helper RAII over unix udp client socket.
// Will throw on construction if the socket creation failed.
```

[↑ Back to docs](udp_client_h_docs.md)

### `host`

```
public:
    udp_client(const std::string &host, uint16_t port) {
        socket_ = ::socket(PF_INET, SOCK_DGRAM, 0);
```

[↑ Back to docs](udp_client_h_docs.md)

### `htons`

```
        sockAddr_.sin_family = AF_INET;
        sockAddr_.sin_port = htons(port);

```

[↑ Back to docs](udp_client_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client_h_docs.md)


## I

### `Invalid`

```
            cleanup_();
            throw_spdlog_ex("error: Invalid address!");
        }
```

[↑ Back to docs](udp_client_h_docs.md)

### `ifdef`

```

#ifdef _WIN32
    #error "include udp_client-windows.h instead"
```

[↑ Back to docs](udp_client_h_docs.md)

### `include`

```
#ifdef _WIN32
    #error "include udp_client-windows.h instead"
#endif
```

[↑ Back to docs](udp_client_h_docs.md)

### `inet`

```

#include <arpa/inet.h>
#include <cstring>
```

[↑ Back to docs](udp_client_h_docs.md)

### `inet_aton`

```

        if (::inet_aton(host.c_str(), &sockAddr_.sin_addr) == 0) {
            cleanup_();
```

[↑ Back to docs](udp_client_h_docs.md)

### `instead`

```
#ifdef _WIN32
    #error "include udp_client-windows.h instead"
#endif
```

[↑ Back to docs](udp_client_h_docs.md)

### `int`

```
class udp_client {
    static constexpr int TX_BUFFER_SIZE = 1024 * 10;
    int socket_ = -1;
```

[↑ Back to docs](udp_client_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_client_h_docs.md)

### `memset`

```

        ::memset(sockAddr_.sin_zero, 0x00, sizeof(sockAddr_.sin_zero));
    }
```

[↑ Back to docs](udp_client_h_docs.md)


## N

### `n_bytes`

```

    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
```

[↑ Back to docs](udp_client_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](udp_client_h_docs.md)

### `netdb`

```
#include <cstring>
#include <netdb.h>
#include <netinet/in.h>
```

[↑ Back to docs](udp_client_h_docs.md)

### `netinet`

```
#include <netdb.h>
#include <netinet/in.h>
#include <netinet/udp.h>
```

[↑ Back to docs](udp_client_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](udp_client_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client_h_docs.md)

### `option_value`

```

        int option_value = TX_BUFFER_SIZE;
        if (::setsockopt(socket_, SOL_SOCKET, SO_SNDBUF,
```

[↑ Back to docs](udp_client_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client_h_docs.md)

### `over`

```

// Helper RAII over unix udp client socket.
// Will throw on construction if the socket creation failed.
```

[↑ Back to docs](udp_client_h_docs.md)


## P

### `PF_INET`

```
    udp_client(const std::string &host, uint16_t port) {
        socket_ = ::socket(PF_INET, SOCK_DGRAM, 0);
        if (socket_ < 0) {
```

[↑ Back to docs](udp_client_h_docs.md)

### `port`

```
public:
    udp_client(const std::string &host, uint16_t port) {
        socket_ = ::socket(PF_INET, SOCK_DGRAM, 0);
```

[↑ Back to docs](udp_client_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](udp_client_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_client_h_docs.md)

### `public`

```

public:
    udp_client(const std::string &host, uint16_t port) {
```

[↑ Back to docs](udp_client_h_docs.md)


## R

### `RAII`

```

// Helper RAII over unix udp client socket.
// Will throw on construction if the socket creation failed.
```

[↑ Back to docs](udp_client_h_docs.md)

### `reinterpret_cast`

```
        if (::setsockopt(socket_, SOL_SOCKET, SO_SNDBUF,
                         reinterpret_cast<const char *>(&option_value), sizeof(option_value))...
```

[↑ Back to docs](udp_client_h_docs.md)

### `return`

```

    int fd() const { return socket_; }

```

[↑ Back to docs](udp_client_h_docs.md)


## S

### `SOCK_DGRAM`

```
    udp_client(const std::string &host, uint16_t port) {
        socket_ = ::socket(PF_INET, SOCK_DGRAM, 0);
        if (socket_ < 0) {
```

[↑ Back to docs](udp_client_h_docs.md)

### `SOL_SOCKET`

```
        int option_value = TX_BUFFER_SIZE;
        if (::setsockopt(socket_, SOL_SOCKET, SO_SNDBUF,
                         reinterpret_cast<const ch...
```

[↑ Back to docs](udp_client_h_docs.md)

### `SO_SNDBUF`

```
        int option_value = TX_BUFFER_SIZE;
        if (::setsockopt(socket_, SOL_SOCKET, SO_SNDBUF,
                         reinterpret_cast<const ch...
```

[↑ Back to docs](udp_client_h_docs.md)

### `Send`

```

    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
```

[↑ Back to docs](udp_client_h_docs.md)

### `Socket`

```
        if (socket_ < 0) {
            throw_spdlog_ex("error: Create Socket Failed!");
        }
```

[↑ Back to docs](udp_client_h_docs.md)

### `send`

```
    // On error close the connection and throw.
    void send(const char *data, size_t n_bytes) {
        ssize_t toslen = 0;
```

[↑ Back to docs](udp_client_h_docs.md)

### `sendto`

```
        socklen_t tolen = sizeof(struct sockaddr);
        if ((toslen = ::sendto(socket_, data, n_bytes, 0, (struct sockaddr *)&sockAddr_, tolen)) ==...
```

[↑ Back to docs](udp_client_h_docs.md)

### `setsockopt`

```
        int option_value = TX_BUFFER_SIZE;
        if (::setsockopt(socket_, SOL_SOCKET, SO_SNDBUF,
                         reinterpret_cast<const ch...
```

[↑ Back to docs](udp_client_h_docs.md)

### `sin_addr`

```

        if (::inet_aton(host.c_str(), &sockAddr_.sin_addr) == 0) {
            cleanup_();
```

[↑ Back to docs](udp_client_h_docs.md)

### `sin_family`

```

        sockAddr_.sin_family = AF_INET;
        sockAddr_.sin_port = htons(port);
```

[↑ Back to docs](udp_client_h_docs.md)

### `sin_port`

```
        sockAddr_.sin_family = AF_INET;
        sockAddr_.sin_port = htons(port);

```

[↑ Back to docs](udp_client_h_docs.md)

### `sin_zero`

```

        ::memset(sockAddr_.sin_zero, 0x00, sizeof(sockAddr_.sin_zero));
    }
```

[↑ Back to docs](udp_client_h_docs.md)

### `size_t`

```
    // On error close the connection and throw.
    void send(const char *data, size_t n_bytes) {
        ssize_t toslen = 0;
```

[↑ Back to docs](udp_client_h_docs.md)

### `sizeof`

```
        if (::setsockopt(socket_, SOL_SOCKET, SO_SNDBUF,
                         reinterpret_cast<const char *>(&option_value), sizeof(option_value))...
```

[↑ Back to docs](udp_client_h_docs.md)

### `sockaddr`

```
    int socket_ = -1;
    struct sockaddr_in sockAddr_;

```

[↑ Back to docs](udp_client_h_docs.md)

### `sockaddr_in`

```
    int socket_ = -1;
    struct sockaddr_in sockAddr_;

```

[↑ Back to docs](udp_client_h_docs.md)

### `socket`

```

// Helper RAII over unix udp client socket.
// Will throw on construction if the socket creation failed.
```

[↑ Back to docs](udp_client_h_docs.md)

### `socket_`

```
    static constexpr int TX_BUFFER_SIZE = 1024 * 10;
    int socket_ = -1;
    struct sockaddr_in sockAddr_;
```

[↑ Back to docs](udp_client_h_docs.md)

### `socklen_t`

```
        ssize_t toslen = 0;
        socklen_t tolen = sizeof(struct sockaddr);
        if ((toslen = ::sendto(socket_, data, n_bytes, 0, (struct socka...
```

[↑ Back to docs](udp_client_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_client_h_docs.md)

### `ssize_t`

```
    void send(const char *data, size_t n_bytes) {
        ssize_t toslen = 0;
        socklen_t tolen = sizeof(struct sockaddr);
```

[↑ Back to docs](udp_client_h_docs.md)

### `static`

```
class udp_client {
    static constexpr int TX_BUFFER_SIZE = 1024 * 10;
    int socket_ = -1;
```

[↑ Back to docs](udp_client_h_docs.md)

### `std`

```
#include <sys/socket.h>
#include <unistd.h>

```

[↑ Back to docs](udp_client_h_docs.md)

### `string`

```
#include <arpa/inet.h>
#include <cstring>
#include <netdb.h>
```

[↑ Back to docs](udp_client_h_docs.md)

### `struct`

```
// Helper RAII over unix udp client socket.
// Will throw on construction if the socket creation failed.

```

[↑ Back to docs](udp_client_h_docs.md)

### `sys`

```
#include <spdlog/details/os.h>
#include <sys/socket.h>
#include <unistd.h>
```

[↑ Back to docs](udp_client_h_docs.md)


## T

### `TX_BUFFER_SIZE`

```
class udp_client {
    static constexpr int TX_BUFFER_SIZE = 1024 * 10;
    int socket_ = -1;
```

[↑ Back to docs](udp_client_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client_h_docs.md)

### `throw`

```
// Helper RAII over unix udp client socket.
// Will throw on construction if the socket creation failed.

```

[↑ Back to docs](udp_client_h_docs.md)

### `throw_spdlog_ex`

```
        if (socket_ < 0) {
            throw_spdlog_ex("error: Create Socket Failed!");
        }
```

[↑ Back to docs](udp_client_h_docs.md)

### `tolen`

```
        ssize_t toslen = 0;
        socklen_t tolen = sizeof(struct sockaddr);
        if ((toslen = ::sendto(socket_, data, n_bytes, 0, (struct socka...
```

[↑ Back to docs](udp_client_h_docs.md)

### `toslen`

```
    void send(const char *data, size_t n_bytes) {
        ssize_t toslen = 0;
        socklen_t tolen = sizeof(struct sockaddr);
```

[↑ Back to docs](udp_client_h_docs.md)


## U

### `udp`

```

// Helper RAII over unix udp client socket.
// Will throw on construction if the socket creation failed.
```

[↑ Back to docs](udp_client_h_docs.md)

### `udp_client`

```
#ifdef _WIN32
    #error "include udp_client-windows.h instead"
#endif
```

[↑ Back to docs](udp_client_h_docs.md)

### `uint16_t`

```
public:
    udp_client(const std::string &host, uint16_t port) {
        socket_ = ::socket(PF_INET, SOCK_DGRAM, 0);
```

[↑ Back to docs](udp_client_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client_h_docs.md)

### `unistd`

```
#include <sys/socket.h>
#include <unistd.h>

```

[↑ Back to docs](udp_client_h_docs.md)

### `unix`

```

// Helper RAII over unix udp client socket.
// Will throw on construction if the socket creation failed.
```

[↑ Back to docs](udp_client_h_docs.md)


## V

### `void`

```

    void cleanup_() {
        if (socket_ != -1) {
```

[↑ Back to docs](udp_client_h_docs.md)


## W

### `Will`

```
// Helper RAII over unix udp client socket.
// Will throw on construction if the socket creation failed.

```

[↑ Back to docs](udp_client_h_docs.md)

### `windows`

```
#ifdef _WIN32
    #error "include udp_client-windows.h instead"
#endif
```

[↑ Back to docs](udp_client_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
