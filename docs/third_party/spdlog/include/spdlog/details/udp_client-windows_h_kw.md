# Keywords Index: udp_client-windows.h

**Source:** `third_party/spdlog/include/spdlog/details/udp_client-windows.h`
**Total Keywords:** 123

---


## A

### `AdvApi32`

```
    #pragma comment(lib, "Mswsock.lib")
    #pragma comment(lib, "AdvApi32.lib")
#endif
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `addr_`

```
    SOCKET socket_ = INVALID_SOCKET;
    sockaddr_in addr_ = {};

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `address`

```
            ::WSACleanup();
            throw_winsock_error_("error: Invalid address!", last_error);
        }
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `auto`

```
        WSADATA wsaData;
        auto rv = ::WSAStartup(MAKEWORD(2, 2), &wsaData);
        if (rv != 0) {
```

[↑ Back to docs](udp_client-windows_h_docs.md)


## B

### `buf`

```
    static void throw_winsock_error_(const std::string &msg, int last_error) {
        char buf[512];
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYS...
```

[↑ Back to docs](udp_client-windows_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `Create`

```
            ::WSACleanup();
            throw_winsock_error_("error: Create Socket failed", last_error);
        }
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `c_str`

```
        addr_.sin_addr.s_addr = INADDR_ANY;
        if (InetPtonA(PF_INET, host.c_str(), &addr_.sin_addr.s_addr) != 1) {
            int last_error = ...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `char`

```
    static void throw_winsock_error_(const std::string &msg, int last_error) {
        char buf[512];
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYS...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `class`

```
namespace details {
class udp_client {
    static constexpr int TX_BUFFER_SIZE = 1024 * 10;
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `cleanup_`

```

    void cleanup_() {
        if (socket_ != INVALID_SOCKET) {
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `client`

```

// Helper RAII over winsock udp client socket.
// Will throw on construction if socket creation failed.
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `closesocket`

```
        if (socket_ != INVALID_SOCKET) {
            ::closesocket(socket_);
        }
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `comment`

```
#if defined(_MSC_VER)
    #pragma comment(lib, "Ws2_32.lib")
    #pragma comment(lib, "Mswsock.lib")
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `const`

```
// Helper RAII over winsock udp client socket.
// Will throw on construction if socket creation failed.

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `constexpr`

```
class udp_client {
    static constexpr int TX_BUFFER_SIZE = 1024 * 10;
    SOCKET socket_ = INVALID_SOCKET;
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `construction`

```
// Helper RAII over winsock udp client socket.
// Will throw on construction if socket creation failed.

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `creation`

```
// Helper RAII over winsock udp client socket.
// Will throw on construction if socket creation failed.

```

[↑ Back to docs](udp_client-windows_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `data`

```

    void send(const char *data, size_t n_bytes) {
        socklen_t tolen = sizeof(struct sockaddr);
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `defined`

```

#if defined(_MSC_VER)
    #pragma comment(lib, "Ws2_32.lib")
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `details`

```
#include <spdlog/common.h>
#include <spdlog/details/os.h>
#include <spdlog/details/windows_include.h>
```

[↑ Back to docs](udp_client-windows_h_docs.md)


## E

### `endif`

```
    #pragma comment(lib, "AdvApi32.lib")
#endif

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `errno`

```
                     tolen) == -1) {
            throw_spdlog_ex("sendto(2) failed", errno);
        }
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `error`

```
        if (rv != 0) {
            throw_winsock_error_("WSAStartup failed", ::WSAGetLastError());
        }
```

[↑ Back to docs](udp_client-windows_h_docs.md)


## F

### `FORMAT_MESSAGE_FROM_SYSTEM`

```
        char buf[512];
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS, NULL,
                         last_error,...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `FORMAT_MESSAGE_IGNORE_INSERTS`

```
        char buf[512];
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS, NULL,
                         last_error,...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `Failed`

```
            cleanup_();
            throw_winsock_error_("error: setsockopt(SO_SNDBUF) Failed!", last_error);
        }
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `FormatMessageA`

```
        char buf[512];
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS, NULL,
                         last_error,...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `failed`

```
// Helper RAII over winsock udp client socket.
// Will throw on construction if socket creation failed.

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `fmt_lib`

```

        throw_spdlog_ex(fmt_lib::format("udp_sink - {}: {}", msg, buf));
    }
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `format`

```

        throw_spdlog_ex(fmt_lib::format("udp_sink - {}: {}", msg, buf));
    }
```

[↑ Back to docs](udp_client-windows_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_client-windows_h_docs.md)


## H

### `Helper`

```

// Helper RAII over winsock udp client socket.
// Will throw on construction if socket creation failed.
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `host`

```
public:
    udp_client(const std::string &host, uint16_t port) {
        init_winsock_();
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `htons`

```
        addr_.sin_family = PF_INET;
        addr_.sin_port = htons(port);
        addr_.sin_addr.s_addr = INADDR_ANY;
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client-windows_h_docs.md)


## I

### `INADDR_ANY`

```
        addr_.sin_port = htons(port);
        addr_.sin_addr.s_addr = INADDR_ANY;
        if (InetPtonA(PF_INET, host.c_str(), &addr_.sin_addr.s_addr)...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `INVALID_SOCKET`

```
    static constexpr int TX_BUFFER_SIZE = 1024 * 10;
    SOCKET socket_ = INVALID_SOCKET;
    sockaddr_in addr_ = {};
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `InetPtonA`

```
        addr_.sin_addr.s_addr = INADDR_ANY;
        if (InetPtonA(PF_INET, host.c_str(), &addr_.sin_addr.s_addr) != 1) {
            int last_error = ...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `Invalid`

```
            ::WSACleanup();
            throw_winsock_error_("error: Invalid address!", last_error);
        }
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `include`

```

#include <spdlog/common.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `init_winsock_`

```

    static void init_winsock_() {
        WSADATA wsaData;
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `int`

```
class udp_client {
    static constexpr int TX_BUFFER_SIZE = 1024 * 10;
    SOCKET socket_ = INVALID_SOCKET;
```

[↑ Back to docs](udp_client-windows_h_docs.md)


## L

### `LANG_NEUTRAL`

```
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS, NULL,
                         last_error, MAKELANGID(LANG_NEUTRA...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `last_error`

```

    static void throw_winsock_error_(const std::string &msg, int last_error) {
        char buf[512];
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `lib`

```
#include <stdio.h>
#include <stdlib.h>
#include <string>
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client-windows_h_docs.md)


## M

### `MAKELANGID`

```
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS, NULL,
                         last_error, MAKELANGID(LANG_NEUTRA...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `MAKEWORD`

```
        WSADATA wsaData;
        auto rv = ::WSAStartup(MAKEWORD(2, 2), &wsaData);
        if (rv != 0) {
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `Mswsock`

```
    #pragma comment(lib, "Ws2_32.lib")
    #pragma comment(lib, "Mswsock.lib")
    #pragma comment(lib, "AdvApi32.lib")
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `msg`

```

    static void throw_winsock_error_(const std::string &msg, int last_error) {
        char buf[512];
```

[↑ Back to docs](udp_client-windows_h_docs.md)


## N

### `NULL`

```
        char buf[512];
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS, NULL,
                         last_error,...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `n_bytes`

```

    void send(const char *data, size_t n_bytes) {
        socklen_t tolen = sizeof(struct sockaddr);
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](udp_client-windows_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `option_value`

```

        int option_value = TX_BUFFER_SIZE;
        if (::setsockopt(socket_, SOL_SOCKET, SO_SNDBUF,
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `over`

```

// Helper RAII over winsock udp client socket.
// Will throw on construction if socket creation failed.
```

[↑ Back to docs](udp_client-windows_h_docs.md)


## P

### `PF_INET`

```

        addr_.sin_family = PF_INET;
        addr_.sin_port = htons(port);
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `port`

```
public:
    udp_client(const std::string &host, uint16_t port) {
        init_winsock_();
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `public`

```

public:
    udp_client(const std::string &host, uint16_t port) {
```

[↑ Back to docs](udp_client-windows_h_docs.md)


## R

### `RAII`

```

// Helper RAII over winsock udp client socket.
// Will throw on construction if socket creation failed.
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `reinterpret_cast`

```
        if (::setsockopt(socket_, SOL_SOCKET, SO_SNDBUF,
                         reinterpret_cast<const char *>(&option_value), sizeof(option_value))...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `return`

```

    SOCKET fd() const { return socket_; }

```

[↑ Back to docs](udp_client-windows_h_docs.md)


## S

### `SOCKET`

```
    static constexpr int TX_BUFFER_SIZE = 1024 * 10;
    SOCKET socket_ = INVALID_SOCKET;
    sockaddr_in addr_ = {};
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `SOCK_DGRAM`

```

        socket_ = ::socket(PF_INET, SOCK_DGRAM, 0);
        if (socket_ == INVALID_SOCKET) {
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `SOL_SOCKET`

```
        int option_value = TX_BUFFER_SIZE;
        if (::setsockopt(socket_, SOL_SOCKET, SO_SNDBUF,
                         reinterpret_cast<const ch...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `SO_SNDBUF`

```
        int option_value = TX_BUFFER_SIZE;
        if (::setsockopt(socket_, SOL_SOCKET, SO_SNDBUF,
                         reinterpret_cast<const ch...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `SUBLANG_DEFAULT`

```
        ::FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS, NULL,
                         last_error, MAKELANGID(LANG_NEUTRA...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `Socket`

```
            ::WSACleanup();
            throw_winsock_error_("error: Create Socket failed", last_error);
        }
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `s_addr`

```
        addr_.sin_port = htons(port);
        addr_.sin_addr.s_addr = INADDR_ANY;
        if (InetPtonA(PF_INET, host.c_str(), &addr_.sin_addr.s_addr)...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `send`

```

    void send(const char *data, size_t n_bytes) {
        socklen_t tolen = sizeof(struct sockaddr);
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `sendto`

```
        socklen_t tolen = sizeof(struct sockaddr);
        if (::sendto(socket_, data, static_cast<int>(n_bytes), 0, (struct sockaddr *)&addr_,
      ...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `setsockopt`

```
        int option_value = TX_BUFFER_SIZE;
        if (::setsockopt(socket_, SOL_SOCKET, SO_SNDBUF,
                         reinterpret_cast<const ch...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `sin_addr`

```
        addr_.sin_port = htons(port);
        addr_.sin_addr.s_addr = INADDR_ANY;
        if (InetPtonA(PF_INET, host.c_str(), &addr_.sin_addr.s_addr)...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `sin_family`

```

        addr_.sin_family = PF_INET;
        addr_.sin_port = htons(port);
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `sin_port`

```
        addr_.sin_family = PF_INET;
        addr_.sin_port = htons(port);
        addr_.sin_addr.s_addr = INADDR_ANY;
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `size_t`

```

    void send(const char *data, size_t n_bytes) {
        socklen_t tolen = sizeof(struct sockaddr);
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `sizeof`

```
                         last_error, MAKELANGID(LANG_NEUTRAL, SUBLANG_DEFAULT), buf,
                         (sizeof(buf) / sizeof(char)), NULL);

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `sockaddr`

```
    SOCKET socket_ = INVALID_SOCKET;
    sockaddr_in addr_ = {};

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `sockaddr_in`

```
    SOCKET socket_ = INVALID_SOCKET;
    sockaddr_in addr_ = {};

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `socket`

```

// Helper RAII over winsock udp client socket.
// Will throw on construction if socket creation failed.
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `socket_`

```
    static constexpr int TX_BUFFER_SIZE = 1024 * 10;
    SOCKET socket_ = INVALID_SOCKET;
    sockaddr_in addr_ = {};
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `socklen_t`

```
    void send(const char *data, size_t n_bytes) {
        socklen_t tolen = sizeof(struct sockaddr);
        if (::sendto(socket_, data, static_cast<i...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `static`

```
class udp_client {
    static constexpr int TX_BUFFER_SIZE = 1024 * 10;
    SOCKET socket_ = INVALID_SOCKET;
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `static_cast`

```
        socklen_t tolen = sizeof(struct sockaddr);
        if (::sendto(socket_, data, static_cast<int>(n_bytes), 0, (struct sockaddr *)&addr_,
      ...
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `std`

```
#include <spdlog/details/windows_include.h>
#include <stdio.h>
#include <stdlib.h>
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `stdio`

```
#include <spdlog/details/windows_include.h>
#include <stdio.h>
#include <stdlib.h>
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `stdlib`

```
#include <stdio.h>
#include <stdlib.h>
#include <string>
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `string`

```
#include <stdlib.h>
#include <string>
#include <winsock2.h>
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `struct`

```
// Helper RAII over winsock udp client socket.
// Will throw on construction if socket creation failed.

```

[↑ Back to docs](udp_client-windows_h_docs.md)


## T

### `TX_BUFFER_SIZE`

```
class udp_client {
    static constexpr int TX_BUFFER_SIZE = 1024 * 10;
    SOCKET socket_ = INVALID_SOCKET;
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `throw`

```
// Helper RAII over winsock udp client socket.
// Will throw on construction if socket creation failed.

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `throw_spdlog_ex`

```

        throw_spdlog_ex(fmt_lib::format("udp_sink - {}: {}", msg, buf));
    }
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `throw_winsock_error_`

```
        if (rv != 0) {
            throw_winsock_error_("WSAStartup failed", ::WSAGetLastError());
        }
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `tolen`

```
    void send(const char *data, size_t n_bytes) {
        socklen_t tolen = sizeof(struct sockaddr);
        if (::sendto(socket_, data, static_cast<i...
```

[↑ Back to docs](udp_client-windows_h_docs.md)


## U

### `udp`

```

// Helper RAII over winsock udp client socket.
// Will throw on construction if socket creation failed.
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `udp_client`

```
namespace details {
class udp_client {
    static constexpr int TX_BUFFER_SIZE = 1024 * 10;
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `udp_sink`

```

        throw_spdlog_ex(fmt_lib::format("udp_sink - {}: {}", msg, buf));
    }
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `uint16_t`

```
public:
    udp_client(const std::string &host, uint16_t port) {
        init_winsock_();
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](udp_client-windows_h_docs.md)


## V

### `void`

```

    static void init_winsock_() {
        WSADATA wsaData;
```

[↑ Back to docs](udp_client-windows_h_docs.md)


## W

### `WSACleanup`

```
        socket_ = INVALID_SOCKET;
        ::WSACleanup();
    }
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `WSADATA`

```
    static void init_winsock_() {
        WSADATA wsaData;
        auto rv = ::WSAStartup(MAKEWORD(2, 2), &wsaData);
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `WSAGetLastError`

```
        if (rv != 0) {
            throw_winsock_error_("WSAStartup failed", ::WSAGetLastError());
        }
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `WSAStartup`

```
        WSADATA wsaData;
        auto rv = ::WSAStartup(MAKEWORD(2, 2), &wsaData);
        if (rv != 0) {
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `Will`

```
// Helper RAII over winsock udp client socket.
// Will throw on construction if socket creation failed.

```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `Ws2_32`

```
#if defined(_MSC_VER)
    #pragma comment(lib, "Ws2_32.lib")
    #pragma comment(lib, "Mswsock.lib")
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `windows_include`

```
#include <spdlog/details/os.h>
#include <spdlog/details/windows_include.h>
#include <stdio.h>
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `winsock`

```

// Helper RAII over winsock udp client socket.
// Will throw on construction if socket creation failed.
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `winsock2`

```
#include <string>
#include <winsock2.h>
#include <ws2tcpip.h>
```

[↑ Back to docs](udp_client-windows_h_docs.md)

### `ws2tcpip`

```
#include <winsock2.h>
#include <ws2tcpip.h>

```

[↑ Back to docs](udp_client-windows_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
