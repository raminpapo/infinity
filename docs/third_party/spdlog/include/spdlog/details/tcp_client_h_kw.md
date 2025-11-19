# Keywords Index: tcp_client.h

**Source:** `third_party/spdlog/include/spdlog/details/tcp_client.h`
**Total Keywords:** 150

---


## A

### `AF_UNSPEC`

```
        memset(&hints, 0, sizeof(struct addrinfo));
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_s...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `AI_NUMERICSERV`

```
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flags = AI_NUMERICSERV;  // port passed as as numeric value
        hints.ai_protoco...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `address`

```

        // Try each address until we successfully connect(2).
        int last_errno = 0;
```

[↑ Back to docs](tcp_client_h_docs.md)

### `addrinfo`

```
        close();
        struct addrinfo hints {};
        memset(&hints, 0, sizeof(struct addrinfo));
```

[↑ Back to docs](tcp_client_h_docs.md)

### `addrinfo_result`

```
        auto port_str = std::to_string(port);
        struct addrinfo *addrinfo_result;
        auto rv = ::getaddrinfo(host.c_str(), port_str.c_str()...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `ai_addr`

```
            }
            rv = ::connect(socket_, rp->ai_addr, rp->ai_addrlen);
            if (rv == 0) {
```

[↑ Back to docs](tcp_client_h_docs.md)

### `ai_addrlen`

```
            }
            rv = ::connect(socket_, rp->ai_addr, rp->ai_addrlen);
            if (rv == 0) {
```

[↑ Back to docs](tcp_client_h_docs.md)

### `ai_family`

```
        memset(&hints, 0, sizeof(struct addrinfo));
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_s...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `ai_flags`

```
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flags = AI_NUMERICSERV;  // port passed as as numeric value
        hints.ai_protoco...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `ai_next`

```
        int last_errno = 0;
        for (auto *rp = addrinfo_result; rp != nullptr; rp = rp->ai_next) {
#if defined(SOCK_CLOEXEC)
```

[↑ Back to docs](tcp_client_h_docs.md)

### `ai_protocol`

```
        hints.ai_flags = AI_NUMERICSERV;  // port passed as as numeric value
        hints.ai_protocol = 0;

```

[↑ Back to docs](tcp_client_h_docs.md)

### `ai_socktype`

```
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flag...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `and`

```
        memset(&hints, 0, sizeof(struct addrinfo));
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_s...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `any`

```

            if (write_result == 0)  // (probably should not happen but in any case..)
            {
```

[↑ Back to docs](tcp_client_h_docs.md)

### `are`

```
#if !defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
    #error "tcp_sink would raise SIGPIPE since neither SO_NOSIGPIPE nor MSG_NOSIGNAL are availabl...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `arpa`

```

#include <arpa/inet.h>
#include <netdb.h>
```

[↑ Back to docs](tcp_client_h_docs.md)

### `auto`

```

        auto port_str = std::to_string(port);
        struct addrinfo *addrinfo_result;
```

[↑ Back to docs](tcp_client_h_docs.md)

### `available`

```

        // prevent sigpipe on systems where MSG_NOSIGNAL is not available
#if defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
```

[↑ Back to docs](tcp_client_h_docs.md)


## B

### `bool`

```
public:
    bool is_connected() const { return socket_ != -1; }

```

[↑ Back to docs](tcp_client_h_docs.md)

### `break`

```
            if (rv == 0) {
                break;
            }
```

[↑ Back to docs](tcp_client_h_docs.md)

### `but`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_client_h_docs.md)

### `bytes_sent`

```
    void send(const char *data, size_t n_bytes) {
        size_t bytes_sent = 0;
        while (bytes_sent < n_bytes) {
```

[↑ Back to docs](tcp_client_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_client_h_docs.md)

### `c_str`

```
        struct addrinfo *addrinfo_result;
        auto rv = ::getaddrinfo(host.c_str(), port_str.c_str(), &hints, &addrinfo_result);
        if (rv !=...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `case`

```

            if (write_result == 0)  // (probably should not happen but in any case..)
            {
```

[↑ Back to docs](tcp_client_h_docs.md)

### `char`

```
        int enable_flag = 1;
        ::setsockopt(socket_, IPPROTO_TCP, TCP_NODELAY, reinterpret_cast<char *>(&enable_flag),
                     size...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `class`

```
namespace details {
class tcp_client {
    int socket_ = -1;
```

[↑ Back to docs](tcp_client_h_docs.md)

### `client`

```
#ifdef _WIN32
    #error include tcp_client-windows.h instead
#endif
```

[↑ Back to docs](tcp_client_h_docs.md)

### `close`

```

    void close() {
        if (is_connected()) {
```

[↑ Back to docs](tcp_client_h_docs.md)

### `common`

```
// tcp client helper
#include <spdlog/common.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](tcp_client_h_docs.md)

### `connect`

```
public:
    bool is_connected() const { return socket_ != -1; }

```

[↑ Back to docs](tcp_client_h_docs.md)

### `connection`

```
    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
    void send(const char *data, size_t n_bytes) {
```

[↑ Back to docs](tcp_client_h_docs.md)

### `const`

```
public:
    bool is_connected() const { return socket_ != -1; }

```

[↑ Back to docs](tcp_client_h_docs.md)

### `continue`

```
                last_errno = errno;
                continue;
            }
```

[↑ Back to docs](tcp_client_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_client_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client_h_docs.md)

### `data`

```

    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
```

[↑ Back to docs](tcp_client_h_docs.md)

### `defined`

```
        for (auto *rp = addrinfo_result; rp != nullptr; rp = rp->ai_next) {
#if defined(SOCK_CLOEXEC)
            const int flags = SOCK_CLOEXEC;
```

[↑ Back to docs](tcp_client_h_docs.md)

### `details`

```
#include <spdlog/common.h>
#include <spdlog/details/os.h>

```

[↑ Back to docs](tcp_client_h_docs.md)


## E

### `each`

```

        // Try each address until we successfully connect(2).
        int last_errno = 0;
```

[↑ Back to docs](tcp_client_h_docs.md)

### `else`

```
            const int flags = SOCK_CLOEXEC;
#else
            const int flags = 0;
```

[↑ Back to docs](tcp_client_h_docs.md)

### `enable_flag`

```
        // set TCP_NODELAY
        int enable_flag = 1;
        ::setsockopt(socket_, IPPROTO_TCP, TCP_NODELAY, reinterpret_cast<char *>(&enable_flag)...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `endif`

```
    #error include tcp_client-windows.h instead
#endif

```

[↑ Back to docs](tcp_client_h_docs.md)

### `errno`

```
        // Try each address until we successfully connect(2).
        int last_errno = 0;
        for (auto *rp = addrinfo_result; rp != nullptr; rp =...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `error`

```
#ifdef _WIN32
    #error include tcp_client-windows.h instead
#endif
```

[↑ Back to docs](tcp_client_h_docs.md)

### `exactly`

```

    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
```

[↑ Back to docs](tcp_client_h_docs.md)


## F

### `failed`

```
        if (rv != 0) {
            throw_spdlog_ex(fmt_lib::format("::getaddrinfo failed: {}", gai_strerror(rv)));
        }
```

[↑ Back to docs](tcp_client_h_docs.md)

### `failure`

```

    // try to connect or throw on failure
    void connect(const std::string &host, int port) {
```

[↑ Back to docs](tcp_client_h_docs.md)

### `flags`

```
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flags = AI_NUMERICSERV;  // port passed as as numeric value
        hints.ai_protoco...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `fmt_lib`

```
        if (rv != 0) {
            throw_spdlog_ex(fmt_lib::format("::getaddrinfo failed: {}", gai_strerror(rv)));
        }
```

[↑ Back to docs](tcp_client_h_docs.md)

### `for`

```
        if (rv != 0) {
            throw_spdlog_ex(fmt_lib::format("::getaddrinfo failed: {}", gai_strerror(rv)));
        }
```

[↑ Back to docs](tcp_client_h_docs.md)

### `format`

```
        if (rv != 0) {
            throw_spdlog_ex(fmt_lib::format("::getaddrinfo failed: {}", gai_strerror(rv)));
        }
```

[↑ Back to docs](tcp_client_h_docs.md)

### `freeaddrinfo`

```
        }
        ::freeaddrinfo(addrinfo_result);
        if (socket_ == -1) {
```

[↑ Back to docs](tcp_client_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_client_h_docs.md)

### `gai_strerror`

```
        if (rv != 0) {
            throw_spdlog_ex(fmt_lib::format("::getaddrinfo failed: {}", gai_strerror(rv)));
        }
```

[↑ Back to docs](tcp_client_h_docs.md)

### `getaddrinfo`

```
        struct addrinfo *addrinfo_result;
        auto rv = ::getaddrinfo(host.c_str(), port_str.c_str(), &hints, &addrinfo_result);
        if (rv !=...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `given`

```

    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
```

[↑ Back to docs](tcp_client_h_docs.md)


## H

### `happen`

```

            if (write_result == 0)  // (probably should not happen but in any case..)
            {
```

[↑ Back to docs](tcp_client_h_docs.md)

### `helper`

```

// tcp client helper
#include <spdlog/common.h>
```

[↑ Back to docs](tcp_client_h_docs.md)

### `hints`

```
        close();
        struct addrinfo hints {};
        memset(&hints, 0, sizeof(struct addrinfo));
```

[↑ Back to docs](tcp_client_h_docs.md)

### `host`

```
    // try to connect or throw on failure
    void connect(const std::string &host, int port) {
        close();
```

[↑ Back to docs](tcp_client_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client_h_docs.md)


## I

### `IPPROTO_TCP`

```
        int enable_flag = 1;
        ::setsockopt(socket_, IPPROTO_TCP, TCP_NODELAY, reinterpret_cast<char *>(&enable_flag),
                     size...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `IPv4`

```
        memset(&hints, 0, sizeof(struct addrinfo));
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_s...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `IPv6`

```
        memset(&hints, 0, sizeof(struct addrinfo));
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_s...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `ifdef`

```

#ifdef _WIN32
    #error include tcp_client-windows.h instead
```

[↑ Back to docs](tcp_client_h_docs.md)

### `include`

```
#ifdef _WIN32
    #error include tcp_client-windows.h instead
#endif
```

[↑ Back to docs](tcp_client_h_docs.md)

### `inet`

```

#include <arpa/inet.h>
#include <netdb.h>
```

[↑ Back to docs](tcp_client_h_docs.md)

### `instead`

```
#ifdef _WIN32
    #error include tcp_client-windows.h instead
#endif
```

[↑ Back to docs](tcp_client_h_docs.md)

### `int`

```
class tcp_client {
    int socket_ = -1;

```

[↑ Back to docs](tcp_client_h_docs.md)

### `is_connected`

```
public:
    bool is_connected() const { return socket_ != -1; }

```

[↑ Back to docs](tcp_client_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client_h_docs.md)

### `last_errno`

```
        // Try each address until we successfully connect(2).
        int last_errno = 0;
        for (auto *rp = addrinfo_result; rp != nullptr; rp =...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client_h_docs.md)

### `MSG_NOSIGNAL`

```

        // prevent sigpipe on systems where MSG_NOSIGNAL is not available
#if defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
```

[↑ Back to docs](tcp_client_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_client_h_docs.md)

### `memset`

```
        struct addrinfo hints {};
        memset(&hints, 0, sizeof(struct addrinfo));
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, ...
```

[↑ Back to docs](tcp_client_h_docs.md)


## N

### `n_bytes`

```

    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
```

[↑ Back to docs](tcp_client_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](tcp_client_h_docs.md)

### `neither`

```
#if !defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
    #error "tcp_sink would raise SIGPIPE since neither SO_NOSIGPIPE nor MSG_NOSIGNAL are availabl...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `netdb`

```
#include <arpa/inet.h>
#include <netdb.h>
#include <netinet/in.h>
```

[↑ Back to docs](tcp_client_h_docs.md)

### `netinet`

```
#include <netdb.h>
#include <netinet/in.h>
#include <netinet/tcp.h>
```

[↑ Back to docs](tcp_client_h_docs.md)

### `nor`

```
#if !defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
    #error "tcp_sink would raise SIGPIPE since neither SO_NOSIGPIPE nor MSG_NOSIGNAL are availabl...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `not`

```

        // prevent sigpipe on systems where MSG_NOSIGNAL is not available
#if defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
```

[↑ Back to docs](tcp_client_h_docs.md)

### `nullptr`

```
        int last_errno = 0;
        for (auto *rp = addrinfo_result; rp != nullptr; rp = rp->ai_next) {
#if defined(SOCK_CLOEXEC)
```

[↑ Back to docs](tcp_client_h_docs.md)

### `numeric`

```
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flags = AI_NUMERICSERV;  // port passed as as numeric value
        hints.ai_protoco...
```

[↑ Back to docs](tcp_client_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](tcp_client_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client_h_docs.md)


## P

### `passed`

```
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flags = AI_NUMERICSERV;  // port passed as as numeric value
        hints.ai_protoco...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `port`

```
    // try to connect or throw on failure
    void connect(const std::string &host, int port) {
        close();
```

[↑ Back to docs](tcp_client_h_docs.md)

### `port_str`

```

        auto port_str = std::to_string(port);
        struct addrinfo *addrinfo_result;
```

[↑ Back to docs](tcp_client_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](tcp_client_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_client_h_docs.md)

### `prevent`

```

        // prevent sigpipe on systems where MSG_NOSIGNAL is not available
#if defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
```

[↑ Back to docs](tcp_client_h_docs.md)

### `probably`

```

            if (write_result == 0)  // (probably should not happen but in any case..)
            {
```

[↑ Back to docs](tcp_client_h_docs.md)

### `public`

```

public:
    bool is_connected() const { return socket_ != -1; }
```

[↑ Back to docs](tcp_client_h_docs.md)


## R

### `raise`

```
#if !defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
    #error "tcp_sink would raise SIGPIPE since neither SO_NOSIGPIPE nor MSG_NOSIGNAL are availabl...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `reinterpret_cast`

```
        int enable_flag = 1;
        ::setsockopt(socket_, IPPROTO_TCP, TCP_NODELAY, reinterpret_cast<char *>(&enable_flag),
                     size...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `return`

```
public:
    bool is_connected() const { return socket_ != -1; }

```

[↑ Back to docs](tcp_client_h_docs.md)


## S

### `SIGPIPE`

```
        // prevent sigpipe on systems where MSG_NOSIGNAL is not available
#if defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
        ::setsockopt(soc...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `SOCK_CLOEXEC`

```
        for (auto *rp = addrinfo_result; rp != nullptr; rp = rp->ai_next) {
#if defined(SOCK_CLOEXEC)
            const int flags = SOCK_CLOEXEC;
```

[↑ Back to docs](tcp_client_h_docs.md)

### `SOCK_STREAM`

```
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flag...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `SOL_SOCKET`

```
#if defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
        ::setsockopt(socket_, SOL_SOCKET, SO_NOSIGPIPE, reinterpret_cast<char *>(&enable_flag),
  ...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `SO_NOSIGPIPE`

```
        // prevent sigpipe on systems where MSG_NOSIGNAL is not available
#if defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
        ::setsockopt(soc...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `Send`

```

    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
```

[↑ Back to docs](tcp_client_h_docs.md)

### `send`

```
    // On error close the connection and throw.
    void send(const char *data, size_t n_bytes) {
        size_t bytes_sent = 0;
```

[↑ Back to docs](tcp_client_h_docs.md)

### `send_flags`

```
#if defined(MSG_NOSIGNAL)
            const int send_flags = MSG_NOSIGNAL;
#else
```

[↑ Back to docs](tcp_client_h_docs.md)

### `set`

```
        struct addrinfo hints {};
        memset(&hints, 0, sizeof(struct addrinfo));
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, ...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `setsockopt`

```
        int enable_flag = 1;
        ::setsockopt(socket_, IPPROTO_TCP, TCP_NODELAY, reinterpret_cast<char *>(&enable_flag),
                     size...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `should`

```

            if (write_result == 0)  // (probably should not happen but in any case..)
            {
```

[↑ Back to docs](tcp_client_h_docs.md)

### `sigpipe`

```

        // prevent sigpipe on systems where MSG_NOSIGNAL is not available
#if defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
```

[↑ Back to docs](tcp_client_h_docs.md)

### `since`

```
#if !defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
    #error "tcp_sink would raise SIGPIPE since neither SO_NOSIGPIPE nor MSG_NOSIGNAL are availabl...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `size_t`

```
    // On error close the connection and throw.
    void send(const char *data, size_t n_bytes) {
        size_t bytes_sent = 0;
```

[↑ Back to docs](tcp_client_h_docs.md)

### `sizeof`

```
        struct addrinfo hints {};
        memset(&hints, 0, sizeof(struct addrinfo));
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, ...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `socket`

```
#include <netinet/tcp.h>
#include <sys/socket.h>
#include <unistd.h>
```

[↑ Back to docs](tcp_client_h_docs.md)

### `socket_`

```
class tcp_client {
    int socket_ = -1;

```

[↑ Back to docs](tcp_client_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_client_h_docs.md)

### `static_cast`

```
            }
            bytes_sent += static_cast<size_t>(write_result);
        }
```

[↑ Back to docs](tcp_client_h_docs.md)

### `std`

```
#include <sys/socket.h>
#include <unistd.h>

```

[↑ Back to docs](tcp_client_h_docs.md)

### `string`

```

#include <string>

```

[↑ Back to docs](tcp_client_h_docs.md)

### `struct`

```
        close();
        struct addrinfo hints {};
        memset(&hints, 0, sizeof(struct addrinfo));
```

[↑ Back to docs](tcp_client_h_docs.md)

### `successfully`

```

        // Try each address until we successfully connect(2).
        int last_errno = 0;
```

[↑ Back to docs](tcp_client_h_docs.md)

### `sys`

```
#include <netinet/tcp.h>
#include <sys/socket.h>
#include <unistd.h>
```

[↑ Back to docs](tcp_client_h_docs.md)

### `systems`

```

        // prevent sigpipe on systems where MSG_NOSIGNAL is not available
#if defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
```

[↑ Back to docs](tcp_client_h_docs.md)


## T

### `TCP`

```
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flag...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `TCP_NODELAY`

```

        // set TCP_NODELAY
        int enable_flag = 1;
```

[↑ Back to docs](tcp_client_h_docs.md)

### `Try`

```

        // Try each address until we successfully connect(2).
        int last_errno = 0;
```

[↑ Back to docs](tcp_client_h_docs.md)

### `tcp`

```
#ifdef _WIN32
    #error include tcp_client-windows.h instead
#endif
```

[↑ Back to docs](tcp_client_h_docs.md)

### `tcp_client`

```
#ifdef _WIN32
    #error include tcp_client-windows.h instead
#endif
```

[↑ Back to docs](tcp_client_h_docs.md)

### `tcp_sink`

```
#if !defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
    #error "tcp_sink would raise SIGPIPE since neither SO_NOSIGPIPE nor MSG_NOSIGNAL are availabl...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client_h_docs.md)

### `throw`

```

    // try to connect or throw on failure
    void connect(const std::string &host, int port) {
```

[↑ Back to docs](tcp_client_h_docs.md)

### `throw_spdlog_ex`

```
        if (rv != 0) {
            throw_spdlog_ex(fmt_lib::format("::getaddrinfo failed: {}", gai_strerror(rv)));
        }
```

[↑ Back to docs](tcp_client_h_docs.md)

### `to_string`

```

        auto port_str = std::to_string(port);
        struct addrinfo *addrinfo_result;
```

[↑ Back to docs](tcp_client_h_docs.md)

### `try`

```

    // try to connect or throw on failure
    void connect(const std::string &host, int port) {
```

[↑ Back to docs](tcp_client_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client_h_docs.md)

### `unistd`

```
#include <sys/socket.h>
#include <unistd.h>

```

[↑ Back to docs](tcp_client_h_docs.md)

### `until`

```

        // Try each address until we successfully connect(2).
        int last_errno = 0;
```

[↑ Back to docs](tcp_client_h_docs.md)


## V

### `value`

```
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flags = AI_NUMERICSERV;  // port passed as as numeric value
        hints.ai_protoco...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `void`

```

    void close() {
        if (is_connected()) {
```

[↑ Back to docs](tcp_client_h_docs.md)


## W

### `where`

```

        // prevent sigpipe on systems where MSG_NOSIGNAL is not available
#if defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
```

[↑ Back to docs](tcp_client_h_docs.md)

### `while`

```
        size_t bytes_sent = 0;
        while (bytes_sent < n_bytes) {
#if defined(MSG_NOSIGNAL)
```

[↑ Back to docs](tcp_client_h_docs.md)

### `windows`

```
#ifdef _WIN32
    #error include tcp_client-windows.h instead
#endif
```

[↑ Back to docs](tcp_client_h_docs.md)

### `with`

```
        memset(&hints, 0, sizeof(struct addrinfo));
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_s...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `work`

```
        memset(&hints, 0, sizeof(struct addrinfo));
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_s...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `would`

```
#if !defined(SO_NOSIGPIPE) && !defined(MSG_NOSIGNAL)
    #error "tcp_sink would raise SIGPIPE since neither SO_NOSIGPIPE nor MSG_NOSIGNAL are availabl...
```

[↑ Back to docs](tcp_client_h_docs.md)

### `write`

```
#endif
            auto write_result =
                ::send(socket_, data + bytes_sent, n_bytes - bytes_sent, send_flags);
```

[↑ Back to docs](tcp_client_h_docs.md)

### `write_result`

```
#endif
            auto write_result =
                ::send(socket_, data + bytes_sent, n_bytes - bytes_sent, send_flags);
```

[↑ Back to docs](tcp_client_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
