# Keywords Index: tcp_client-windows.h

**Source:** `third_party/spdlog/include/spdlog/details/tcp_client-windows.h`
**Total Keywords:** 152

---


## A

### `AF_UNSPEC`

```

        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_socktype = SOCK_STREAM;  // TCP
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `AI_NUMERICSERV`

```
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flags = AI_NUMERICSERV;  // port passed as as numeric value
        hints.ai_protoco...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `AdvApi32`

```
#pragma comment(lib, "Mswsock.lib")
#pragma comment(lib, "AdvApi32.lib")

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `address`

```

        // Try each address until we successfully connect(2).

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `addrinfo`

```
        }
        struct addrinfo hints {};
        ZeroMemory(&hints, sizeof(hints));
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `addrinfo_result`

```
        auto port_str = std::to_string(port);
        struct addrinfo *addrinfo_result;
        auto rv = ::getaddrinfo(host.c_str(), port_str.c_str()...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `ai_addr`

```
            }
            if (::connect(socket_, rp->ai_addr, (int)rp->ai_addrlen) == 0) {
                break;
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `ai_addrlen`

```
            }
            if (::connect(socket_, rp->ai_addr, (int)rp->ai_addrlen) == 0) {
                break;
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `ai_family`

```

        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_socktype = SOCK_STREAM;  // TCP
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `ai_flags`

```
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flags = AI_NUMERICSERV;  // port passed as as numeric value
        hints.ai_protoco...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `ai_next`

```

        for (auto *rp = addrinfo_result; rp != nullptr; rp = rp->ai_next) {
            socket_ = socket(rp->ai_family, rp->ai_socktype, rp->ai_proto...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `ai_protocol`

```
        hints.ai_flags = AI_NUMERICSERV;  // port passed as as numeric value
        hints.ai_protocol = 0;

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `ai_socktype`

```
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flag...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `and`

```

        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_socktype = SOCK_STREAM;  // TCP
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `any`

```

            if (write_result == 0)  // (probably should not happen but in any case..)
            {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `auto`

```
        WSADATA wsaData;
        auto rv = WSAStartup(MAKEWORD(2, 2), &wsaData);
        if (rv != 0) {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## B

### `bool`

```

    bool is_connected() const { return socket_ != INVALID_SOCKET; }

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `break`

```
            if (::connect(socket_, rp->ai_addr, (int)rp->ai_addrlen) == 0) {
                break;
            } else {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `buf`

```
    static void throw_winsock_error_(const std::string &msg, int last_error) {
        char buf[512];
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYS...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `but`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `bytes_sent`

```
    void send(const char *data, size_t n_bytes) {
        size_t bytes_sent = 0;
        while (bytes_sent < n_bytes) {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `c_str`

```
        struct addrinfo *addrinfo_result;
        auto rv = ::getaddrinfo(host.c_str(), port_str.c_str(), &hints, &addrinfo_result);
        int last_...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `case`

```

            if (write_result == 0)  // (probably should not happen but in any case..)
            {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `char`

```
    static void throw_winsock_error_(const std::string &msg, int last_error) {
        char buf[512];
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYS...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `class`

```
namespace details {
class tcp_client {
    SOCKET socket_ = INVALID_SOCKET;
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `client`

```
#define WIN32_LEAN_AND_MEAN
// tcp client helper
#include <spdlog/common.h>
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `close`

```
    ~tcp_client() {
        close();
        ::WSACleanup();
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `closesocket`

```
    void close() {
        ::closesocket(socket_);
        socket_ = INVALID_SOCKET;
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `comment`

```

#pragma comment(lib, "Ws2_32.lib")
#pragma comment(lib, "Mswsock.lib")
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `common`

```
// tcp client helper
#include <spdlog/common.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `connect`

```

    bool is_connected() const { return socket_ != INVALID_SOCKET; }

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `connection`

```
    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
    void send(const char *data, size_t n_bytes) {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `const`

```

    static void throw_winsock_error_(const std::string &msg, int last_error) {
        char buf[512];
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `continue`

```
                WSACleanup();
                continue;
            }
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `data`

```

    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `define`

```

#define WIN32_LEAN_AND_MEAN
// tcp client helper
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `details`

```
#include <spdlog/common.h>
#include <spdlog/details/os.h>

```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## E

### `each`

```

        // Try each address until we successfully connect(2).

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `else`

```
                break;
            } else {
                last_error = ::WSAGetLastError();
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `enable_flag`

```
        // set TCP_NODELAY
        int enable_flag = 1;
        ::setsockopt(socket_, IPPROTO_TCP, TCP_NODELAY, reinterpret_cast<char *>(&enable_flag)...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `error`

```
        if (rv != 0) {
            throw_winsock_error_("WSAStartup failed", ::WSAGetLastError());
        }
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `exactly`

```

    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## F

### `FORMAT_MESSAGE_FROM_SYSTEM`

```
        char buf[512];
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS, NULL,
                         last_error,...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `FORMAT_MESSAGE_IGNORE_INSERTS`

```
        char buf[512];
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS, NULL,
                         last_error,...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `FormatMessageA`

```
        char buf[512];
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS, NULL,
                         last_error,...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `failed`

```
        if (rv != 0) {
            throw_winsock_error_("WSAStartup failed", ::WSAGetLastError());
        }
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `failure`

```

    // try to connect or throw on failure
    void connect(const std::string &host, int port) {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `fmt_lib`

```

        throw_spdlog_ex(fmt_lib::format("tcp_sink - {}: {}", msg, buf));
    }
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `for`

```

        throw_spdlog_ex(fmt_lib::format("tcp_sink - {}: {}", msg, buf));
    }
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `format`

```

        throw_spdlog_ex(fmt_lib::format("tcp_sink - {}: {}", msg, buf));
    }
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `freeaddrinfo`

```
        }
        ::freeaddrinfo(addrinfo_result);
        if (socket_ == INVALID_SOCKET) {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `getaddrinfo`

```
        struct addrinfo *addrinfo_result;
        auto rv = ::getaddrinfo(host.c_str(), port_str.c_str(), &hints, &addrinfo_result);
        int last_...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `given`

```

    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## H

### `happen`

```

            if (write_result == 0)  // (probably should not happen but in any case..)
            {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `helper`

```
#define WIN32_LEAN_AND_MEAN
// tcp client helper
#include <spdlog/common.h>
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `hints`

```
        }
        struct addrinfo hints {};
        ZeroMemory(&hints, sizeof(hints));
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `host`

```
    // try to connect or throw on failure
    void connect(const std::string &host, int port) {
        if (is_connected()) {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## I

### `INVALID_SOCKET`

```
class tcp_client {
    SOCKET socket_ = INVALID_SOCKET;

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `IPPROTO_TCP`

```
        int enable_flag = 1;
        ::setsockopt(socket_, IPPROTO_TCP, TCP_NODELAY, reinterpret_cast<char *>(&enable_flag),
                     size...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `IPv4`

```

        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_socktype = SOCK_STREAM;  // TCP
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `IPv6`

```

        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_socktype = SOCK_STREAM;  // TCP
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `include`

```
// tcp client helper
#include <spdlog/common.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `init_winsock_`

```

    static void init_winsock_() {
        WSADATA wsaData;
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `int`

```

    static void throw_winsock_error_(const std::string &msg, int last_error) {
        char buf[512];
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `is_connected`

```

    bool is_connected() const { return socket_ != INVALID_SOCKET; }

```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## L

### `LANG_NEUTRAL`

```
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS, NULL,
                         last_error, MAKELANGID(LANG_NEUTRA...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `last_error`

```

    static void throw_winsock_error_(const std::string &msg, int last_error) {
        char buf[512];
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `lib`

```
#include <stdio.h>
#include <stdlib.h>
#include <string>
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## M

### `MAKELANGID`

```
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS, NULL,
                         last_error, MAKELANGID(LANG_NEUTRA...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `MAKEWORD`

```
        WSADATA wsaData;
        auto rv = WSAStartup(MAKEWORD(2, 2), &wsaData);
        if (rv != 0) {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `Mswsock`

```
#pragma comment(lib, "Ws2_32.lib")
#pragma comment(lib, "Mswsock.lib")
#pragma comment(lib, "AdvApi32.lib")
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `msg`

```

    static void throw_winsock_error_(const std::string &msg, int last_error) {
        char buf[512];
```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## N

### `NULL`

```
        char buf[512];
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS, NULL,
                         last_error,...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `n_bytes`

```

    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `not`

```

            if (write_result == 0)  // (probably should not happen but in any case..)
            {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `nullptr`

```

        for (auto *rp = addrinfo_result; rp != nullptr; rp = rp->ai_next) {
            socket_ = socket(rp->ai_family, rp->ai_socktype, rp->ai_proto...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `numeric`

```
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flags = AI_NUMERICSERV;  // port passed as as numeric value
        hints.ai_protoco...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## P

### `passed`

```
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flags = AI_NUMERICSERV;  // port passed as as numeric value
        hints.ai_protoco...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `port`

```
    // try to connect or throw on failure
    void connect(const std::string &host, int port) {
        if (is_connected()) {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `port_str`

```

        auto port_str = std::to_string(port);
        struct addrinfo *addrinfo_result;
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `probably`

```

            if (write_result == 0)  // (probably should not happen but in any case..)
            {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `public`

```

public:
    tcp_client() { init_winsock_(); }
```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## R

### `reinterpret_cast`

```
        int enable_flag = 1;
        ::setsockopt(socket_, IPPROTO_TCP, TCP_NODELAY, reinterpret_cast<char *>(&enable_flag),
                     size...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `return`

```

    bool is_connected() const { return socket_ != INVALID_SOCKET; }

```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## S

### `SOCKET`

```
class tcp_client {
    SOCKET socket_ = INVALID_SOCKET;

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `SOCKET_ERROR`

```
                ::send(socket_, data + bytes_sent, (int)(n_bytes - bytes_sent), send_flags);
            if (write_result == SOCKET_ERROR) {
         ...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `SOCK_STREAM`

```
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flag...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `SUBLANG_DEFAULT`

```
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS, NULL,
                         last_error, MAKELANGID(LANG_NEUTRA...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `Send`

```

    // Send exactly n_bytes of the given data.
    // On error close the connection and throw.
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `send`

```
    // On error close the connection and throw.
    void send(const char *data, size_t n_bytes) {
        size_t bytes_sent = 0;
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `send_flags`

```
        while (bytes_sent < n_bytes) {
            const int send_flags = 0;
            auto write_result =
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `set`

```

        // set TCP_NODELAY
        int enable_flag = 1;
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `setsockopt`

```
        int enable_flag = 1;
        ::setsockopt(socket_, IPPROTO_TCP, TCP_NODELAY, reinterpret_cast<char *>(&enable_flag),
                     size...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `should`

```

            if (write_result == 0)  // (probably should not happen but in any case..)
            {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `size_t`

```
    // On error close the connection and throw.
    void send(const char *data, size_t n_bytes) {
        size_t bytes_sent = 0;
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `sizeof`

```
                         last_error, MAKELANGID(LANG_NEUTRAL, SUBLANG_DEFAULT), buf,
                         (sizeof(buf) / sizeof(char)), NULL);

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `socket`

```
class tcp_client {
    SOCKET socket_ = INVALID_SOCKET;

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `socket_`

```
class tcp_client {
    SOCKET socket_ = INVALID_SOCKET;

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `static`

```

    static void init_winsock_() {
        WSADATA wsaData;
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `static_cast`

```
            }
            bytes_sent += static_cast<size_t>(write_result);
        }
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `std`

```

#include <stdio.h>
#include <stdlib.h>
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `stdio`

```

#include <stdio.h>
#include <stdlib.h>
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `stdlib`

```
#include <stdio.h>
#include <stdlib.h>
#include <string>
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `string`

```
#include <stdlib.h>
#include <string>
#include <windows.h>
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `struct`

```
        }
        struct addrinfo hints {};
        ZeroMemory(&hints, sizeof(hints));
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `successfully`

```

        // Try each address until we successfully connect(2).

```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## T

### `TCP`

```
        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flag...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `TCP_NODELAY`

```

        // set TCP_NODELAY
        int enable_flag = 1;
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `Try`

```

        // Try each address until we successfully connect(2).

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `tcp`

```
#define WIN32_LEAN_AND_MEAN
// tcp client helper
#include <spdlog/common.h>
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `tcp_client`

```
namespace details {
class tcp_client {
    SOCKET socket_ = INVALID_SOCKET;
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `tcp_sink`

```

        throw_spdlog_ex(fmt_lib::format("tcp_sink - {}: {}", msg, buf));
    }
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `throw`

```
        if (rv != 0) {
            throw_winsock_error_("WSAStartup failed", ::WSAGetLastError());
        }
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `throw_spdlog_ex`

```

        throw_spdlog_ex(fmt_lib::format("tcp_sink - {}: {}", msg, buf));
    }
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `throw_winsock_error_`

```
        if (rv != 0) {
            throw_winsock_error_("WSAStartup failed", ::WSAGetLastError());
        }
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `to_string`

```

        auto port_str = std::to_string(port);
        struct addrinfo *addrinfo_result;
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `try`

```

    // try to connect or throw on failure
    void connect(const std::string &host, int port) {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `until`

```

        // Try each address until we successfully connect(2).

```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## V

### `value`

```
        hints.ai_socktype = SOCK_STREAM;  // TCP
        hints.ai_flags = AI_NUMERICSERV;  // port passed as as numeric value
        hints.ai_protoco...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `void`

```

    static void init_winsock_() {
        WSADATA wsaData;
```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## W

### `WIN32_LEAN_AND_MEAN`

```

#define WIN32_LEAN_AND_MEAN
// tcp client helper
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `WSACleanup`

```
        close();
        ::WSACleanup();
    }
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `WSADATA`

```
    static void init_winsock_() {
        WSADATA wsaData;
        auto rv = WSAStartup(MAKEWORD(2, 2), &wsaData);
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `WSAGetLastError`

```
        if (rv != 0) {
            throw_winsock_error_("WSAStartup failed", ::WSAGetLastError());
        }
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `WSAStartup`

```
        WSADATA wsaData;
        auto rv = WSAStartup(MAKEWORD(2, 2), &wsaData);
        if (rv != 0) {
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `Ws2_32`

```

#pragma comment(lib, "Ws2_32.lib")
#pragma comment(lib, "Mswsock.lib")
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `while`

```
        size_t bytes_sent = 0;
        while (bytes_sent < n_bytes) {
            const int send_flags = 0;
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `windows`

```
#include <string>
#include <windows.h>
#include <winsock2.h>
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `winsock2`

```
#include <windows.h>
#include <winsock2.h>
#include <ws2tcpip.h>
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `with`

```

        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_socktype = SOCK_STREAM;  // TCP
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `work`

```

        hints.ai_family = AF_UNSPEC;      // To work with IPv4, IPv6, and so on
        hints.ai_socktype = SOCK_STREAM;  // TCP
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `write_result`

```
            const int send_flags = 0;
            auto write_result =
                ::send(socket_, data + bytes_sent, (int)(n_bytes - bytes_sent), ...
```

[↑ Back to docs](tcp_client-windows_h_docs.md)

### `ws2tcpip`

```
#include <winsock2.h>
#include <ws2tcpip.h>

```

[↑ Back to docs](tcp_client-windows_h_docs.md)


## Z

### `ZeroMemory`

```
        struct addrinfo hints {};
        ZeroMemory(&hints, sizeof(hints));

```

[↑ Back to docs](tcp_client-windows_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
