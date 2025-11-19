# Keywords Index: win_eventlog_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/win_eventlog_sink.h`
**Total Keywords:** 302

---


## A

### `according`

```
    win_eventlog_sink(std::string const &source,
                      DWORD event_id = 1000 /* according to mscoree.dll */)
        : source_(source)...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `also`

```
//
// You can also specify a custom message file if needed.
// Please refer to Event Log functions descriptions in MSDN for more details on custom mes...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `and`

```
// 1. <log_name>    should be replaced with your log name (e.g. your application name)
// 2. <source_name> should be replaced with the specific source...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `anyway`

```
// setup procedure. The snippet below uses mscoree.dll as the message file as it exists on most of
// the Windows systems anyway and happens to contai...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `application`

```
// following modifications:
// 1. <log_name>    should be replaced with your log name (e.g. your application name)
// 2. <source_name> should be repla...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `as_sid`

```
        result.buffer_.resize(sid_length);
        if (!::CopySid(sid_length, (PSID)result.as_sid(), psid)) {
            SPDLOG_THROW(win32_error("Co...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `auto`

```
        local_alloc_t format_message_result{};
        auto format_message_succeeded =
            ::FormatMessageA(FORMAT_MESSAGE_ALLOCATE_BUFFER | F...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## B

### `base_sink`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `below`

```

// Writing to Windows Event Log requires the registry entries below to be present, with the
// following modifications:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `better`

```
//
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscor...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `bool`

```

        bool succeeded;
        memory_buf_t formatted;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `buf`

```
struct sid_t {
    std::vector<char> buffer_;

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `buffer`

```
struct sid_t {
    std::vector<char> buffer_;

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `buffer_`

```
struct sid_t {
    std::vector<char> buffer_;

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `but`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## C

### `CloseHandle`

```

            ~process_token_t() { ::CloseHandle(token_handle_); }

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `CopySid`

```
        result.buffer_.resize(sid_length);
        if (!::CopySid(sid_length, (PSID)result.as_sid(), psid)) {
            SPDLOG_THROW(win32_error("Co...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `CurrentControlSet`

```

[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\EventLog\<log_name>]

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `c_str`

```
        if (!hEventLog_) {
            hEventLog_ = ::RegisterEventSourceA(nullptr, source_.c_str());
            if (!hEventLog_ || hEventLog_ == (HA...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `can`

```
//
// You can also specify a custom message file if needed.
// Please refer to Event Log functions descriptions in MSDN for more details on custom mes...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `case`

```
        switch (msg.level) {
            case level::trace:
            case level::debug:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `catch`

```
            current_user_sid_ = internal::sid_t::get_current_user_sid();
        } catch (...) {
            // get_current_user_sid() is unlikely to ...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `char`

```
struct sid_t {
    std::vector<char> buffer_;

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class win_eventlog_sink : public base_sink<Mutex> {
private:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `code`

```
struct win32_error : public spdlog_ex {
    /** Formats an error report line: "user-message: error-code (system message)" */
    static std::string fo...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `const`

```

    local_alloc_t(local_alloc_t const &) = delete;
    local_alloc_t &operator=(local_alloc_t const &) = delete;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `contain`

```
// setup procedure. The snippet below uses mscoree.dll as the message file as it exists on most of
// the Windows systems anyway and happens to contai...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `contents`

```

    /** Retrieves pointer to the internal buffer contents as SID* */
    SID *as_sid() const { return buffer_.empty() ? nullptr : (SID *)buffer_.data...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `copy`

```

    /** creates a wrapped SID copy */
    static sid_t duplicate_sid(PSID psid) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `create`

```

    /** creates a wrapped SID copy */
    static sid_t duplicate_sid(PSID psid) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `creates`

```

    /** creates a wrapped SID copy */
    static sid_t duplicate_sid(PSID psid) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `critical`

```
            case level::err:
            case level::critical:
            case level::off:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `current`

```

    /** Get SID for the current user */
    static sid_t get_current_user_sid() {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `current_process_token`

```

        } current_process_token(
            ::GetCurrentProcess());  // GetCurrentProcess returns pseudohandle, no leak here!
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `current_user_sid`

```
    /** Get SID for the current user */
    static sid_t get_current_user_sid() {
        /* create and init RAII holder for process token */
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `current_user_sid_`

```
    HANDLE hEventLog_{NULL};
    internal::sid_t current_user_sid_;
    std::string source_;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `custom`

```
//
// You can also specify a custom message file if needed.
// Please refer to Event Log functions descriptions in MSDN for more details on custom mes...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## D

### `DWORD`

```
    /** Formats an error report line: "user-message: error-code (system message)" */
    static std::string format(std::string const &user_message, DW...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `DeregisterEventSource`

```
    ~win_eventlog_sink() {
        if (hEventLog_) DeregisterEventSource(hEventLog_);
    }
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `data`

```
    /** Retrieves pointer to the internal buffer contents as SID* */
    SID *as_sid() const { return buffer_.empty() ? nullptr : (SID *)buffer_.data(...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `debug`

```
            case level::trace:
            case level::debug:
                return EVENTLOG_SUCCESS;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `default`

```

            default:
                return EVENTLOG_INFORMATION_TYPE;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `delete`

```

    local_alloc_t(local_alloc_t const &) = delete;
    local_alloc_t &operator=(local_alloc_t const &) = delete;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `descriptions`

```
// You can also specify a custom message file if needed.
// Please refer to Event Log functions descriptions in MSDN for more details on custom messag...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `details`

```
// You can also specify a custom message file if needed.
// Please refer to Event Log functions descriptions in MSDN for more details on custom messag...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `dll`

```
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscoree....
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `does`

```
        } catch (...) {
            // get_current_user_sid() is unlikely to fail and if it does, we can still proceed
            // without current_...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `duplicate_sid`

```
    /** creates a wrapped SID copy */
    static sid_t duplicate_sid(PSID psid) {
        if (!::IsValidSid(psid)) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `duplicated`

```
// 2. <source_name> should be replaced with the specific source name and the key should be
// duplicated for
//                  each source used in t...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `dword`

```
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\EventLog\<log_name>\<source_name>]
"TypesSupported"=dword:00000007
"EventMessageFile"=hex(2):25,...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## E

### `ERROR_ACCESS_DENIED`

```
            hEventLog_ = ::RegisterEventSourceA(nullptr, source_.c_str());
            if (!hEventLog_ || hEventLog_ == (HANDLE)ERROR_ACCESS_DENIED) {...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `ERROR_INSUFFICIENT_BUFFER`

```

        // Get the required size, this is expected to fail with ERROR_INSUFFICIENT_BUFFER and return
        // the token size
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `EVENTLOG_ERROR_TYPE`

```
            case level::off:
                return EVENTLOG_ERROR_TYPE;

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `EVENTLOG_INFORMATION_TYPE`

```
            case level::info:
                return EVENTLOG_INFORMATION_TYPE;

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `EVENTLOG_SUCCESS`

```
            case level::debug:
                return EVENTLOG_SUCCESS;

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `EVENTLOG_WARNING_TYPE`

```
            case level::warn:
                return EVENTLOG_WARNING_TYPE;

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Editor`

```

Windows Registry Editor Version 5.00

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Event`

```

// Writing to Windows Event Log requires the registry entries below to be present, with the
// following modifications:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `EventLog`

```

[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\EventLog\<log_name>]

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `EventMessageFile`

```
"TypesSupported"=dword:00000007
"EventMessageFile"=hex(2):25,00,73,00,79,00,73,00,74,00,65,00,6d,00,72,00,6f,\
  00,6f,00,74,00,25,00,5c,00,53,00,79,0...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `each`

```
// duplicated for
//                  each source used in the application
//
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `elevation`

```
//
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscor...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `else`

```
            event_id_, current_user_sid_.as_sid(), 1, 0, &lp_wstr, nullptr));
#else
        LPCSTR lp_str = formatted.data();
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `empty`

```
    /** Retrieves pointer to the internal buffer contents as SID* */
    SID *as_sid() const { return buffer_.empty() ? nullptr : (SID *)buffer_.data(...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `endif`

```
            event_id_, current_user_sid_.as_sid(), 1, 0, &lp_str, nullptr));
#endif

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `entries`

```

// Writing to Windows Event Log requires the registry entries below to be present, with the
// following modifications:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `err`

```

/** Windows error */
struct win32_error : public spdlog_ex {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `error`

```

/** Windows error */
struct win32_error : public spdlog_ex {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `error_code`

```
    /** Formats an error report line: "user-message: error-code (system message)" */
    static std::string format(std::string const &user_message, DW...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `event`

```

namespace win_eventlog {

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `event_id`

```
    std::string source_;
    DWORD event_id_;

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `event_id_`

```
    std::string source_;
    DWORD event_id_;

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `event_log_handle`

```

    HANDLE event_log_handle() {
        if (!hEventLog_) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `eventlog`

```

namespace win_eventlog {

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `exists`

```
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscoree....
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `expected`

```

        // Get the required size, this is expected to fail with ERROR_INSUFFICIENT_BUFFER and return
        // the token size
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `explicit`

```

    explicit win32_error(std::string const &func_name, DWORD error = GetLastError())
        : spdlog_ex(format(func_name, error)) {}
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## F

### `FORMAT_MESSAGE_ALLOCATE_BUFFER`

```
        auto format_message_succeeded =
            ::FormatMessageA(FORMAT_MESSAGE_ALLOCATE_BUFFER | FORMAT_MESSAGE_FROM_SYSTEM |
                   ...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `FORMAT_MESSAGE_FROM_SYSTEM`

```
        auto format_message_succeeded =
            ::FormatMessageA(FORMAT_MESSAGE_ALLOCATE_BUFFER | FORMAT_MESSAGE_FROM_SYSTEM |
                   ...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `FORMAT_MESSAGE_IGNORE_INSERTS`

```
            ::FormatMessageA(FORMAT_MESSAGE_ALLOCATE_BUFFER | FORMAT_MESSAGE_FROM_SYSTEM |
                                 FORMAT_MESSAGE_IGNORE_INSE...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `FormatMessageA`

```
        auto format_message_succeeded =
            ::FormatMessageA(FORMAT_MESSAGE_ALLOCATE_BUFFER | FORMAT_MESSAGE_FROM_SYSTEM |
                   ...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Formats`

```
struct win32_error : public spdlog_ex {
    /** Formats an error report line: "user-message: error-code (system message)" */
    static std::string fo...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `fail`

```

        // Get the required size, this is expected to fail with ERROR_INSUFFICIENT_BUFFER and return
        // the token size
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `file`

```
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscoree....
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `files`

```
// Please refer to Event Log functions descriptions in MSDN for more details on custom message
// files.

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `flush_`

```

    void flush_() override {}

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `fmt_lib`

```
        if (format_message_succeeded && format_message_result.hlocal_) {
            system_message = fmt_lib::format(" ({})", (LPSTR)format_message_r...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `following`

```
// Writing to Windows Event Log requires the registry entries below to be present, with the
// following modifications:
// 1. <log_name>    should be ...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `for`

```
// 2. <source_name> should be replaced with the specific source name and the key should be
// duplicated for
//                  each source used in t...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `format`

```
    /** Formats an error report line: "user-message: error-code (system message)" */
    static std::string format(std::string const &user_message, DW...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `format_message_result`

```

        local_alloc_t format_message_result{};
        auto format_message_succeeded =
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `format_message_succeeded`

```
        local_alloc_t format_message_result{};
        auto format_message_succeeded =
            ::FormatMessageA(FORMAT_MESSAGE_ALLOCATE_BUFFER | F...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `formatted`

```
        bool succeeded;
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `formatter_`

```
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
        formatted.push_back('\0');
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `func_name`

```

    explicit win32_error(std::string const &func_name, DWORD error = GetLastError())
        : spdlog_ex(format(func_name, error)) {}
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `functions`

```
// You can also specify a custom message file if needed.
// Please refer to Event Log functions descriptions in MSDN for more details on custom messag...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Get`

```
    /** Formats an error report line: "user-message: error-code (system message)" */
    static std::string format(std::string const &user_message, DW...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `GetCurrentProcess`

```
        } current_process_token(
            ::GetCurrentProcess());  // GetCurrentProcess returns pseudohandle, no leak here!

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `GetLastError`

```
    /** Formats an error report line: "user-message: error-code (system message)" */
    static std::string format(std::string const &user_message, DW...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `GetLengthSid`

```

        auto const sid_length{::GetLengthSid(psid)};

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `GetTokenInformation`

```
        DWORD tusize = 0;
        if (::GetTokenInformation(current_process_token.token_handle_, TokenUser, NULL, 0,
                                 ...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `get`

```
    /** Get SID for the current user */
    static sid_t get_current_user_sid() {
        /* create and init RAII holder for process token */
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `get_current_user_sid`

```
    /** Get SID for the current user */
    static sid_t get_current_user_sid() {
        /* create and init RAII holder for process token */
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `get_event_category`

```

    static WORD get_event_category(details::log_msg const &msg) { return (WORD)msg.level; }
};
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `get_event_type`

```
struct eventlog {
    static WORD get_event_type(details::log_msg const &msg) {
        switch (msg.level) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## H

### `HANDLE`

```
        struct process_token_t {
            HANDLE token_handle_ = INVALID_HANDLE_VALUE;
            explicit process_token_t(HANDLE process) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `HKEY_LOCAL_MACHINE`

```

[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\EventLog\<log_name>]

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `HLOCAL`

```
struct local_alloc_t {
    HLOCAL hlocal_;

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `happens`

```
// setup procedure. The snippet below uses mscoree.dll as the message file as it exists on most of
// the Windows systems anyway and happens to contai...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `have`

```
            // get_current_user_sid() is unlikely to fail and if it does, we can still proceed
            // without current_user_sid but in the even...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `here`

```
        } current_process_token(
            ::GetCurrentProcess());  // GetCurrentProcess returns pseudohandle, no leak here!

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `hex`

```
"TypesSupported"=dword:00000007
"EventMessageFile"=hex(2):25,00,73,00,79,00,73,00,74,00,65,00,6d,00,72,00,6f,\
  00,6f,00,74,00,25,00,5c,00,53,00,79,0...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `hlocal_`

```
struct local_alloc_t {
    HLOCAL hlocal_;

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `holder`

```
    static sid_t get_current_user_sid() {
        /* create and init RAII holder for process token */
        struct process_token_t {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## I

### `INVALID_HANDLE_VALUE`

```
        struct process_token_t {
            HANDLE token_handle_ = INVALID_HANDLE_VALUE;
            explicit process_token_t(HANDLE process) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `IsValidSid`

```
    static sid_t duplicate_sid(PSID psid) {
        if (!::IsValidSid(psid)) {
            throw_spdlog_ex("sid_t::sid_t(): invalid SID received");
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `identifiers`

```

/** Wrapper for security identifiers (SID) on Windows */
struct sid_t {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `ifdef`

```

#ifdef SPDLOG_WCHAR_TO_UTF8_SUPPORT
        wmemory_buf_t buf;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `include`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `info`

```

            case level::info:
                return EVENTLOG_INFORMATION_TYPE;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `init`

```
    static sid_t get_current_user_sid() {
        /* create and init RAII holder for process token */
        struct process_token_t {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `internal`

```

namespace internal {

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `invalid`

```
        if (!::IsValidSid(psid)) {
            throw_spdlog_ex("sid_t::sid_t(): invalid SID received");
        }
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## K

### `key`

```
// 1. <log_name>    should be replaced with your log name (e.g. your application name)
// 2. <source_name> should be replaced with the specific source...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `kind`

```
//
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscor...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## L

### `LANG_NEUTRAL`

```
                                 FORMAT_MESSAGE_IGNORE_INSERTS,
                             nullptr, error_code, MAKELANGID(LANG_NEUTRAL, SUBLANG_DEF...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `LPCSTR`

```
#else
        LPCSTR lp_str = formatted.data();
        succeeded = static_cast<bool>(::ReportEventA(
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `LPCWSTR`

```

        LPCWSTR lp_wstr = buf.data();
        succeeded = static_cast<bool>(::ReportEventW(
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `LPSTR`

```
                             nullptr, error_code, MAKELANGID(LANG_NEUTRAL, SUBLANG_DEFAULT),
                             (LPSTR)&format_message_resul...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `LPVOID`

```
        if (!::GetTokenInformation(current_process_token.token_handle_, TokenUser,
                                   (LPVOID)buffer.data(), tusize, &...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `LocalFree`

```
        if (hlocal_) {
            LocalFree(hlocal_);
        }
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Log`

```

// Writing to Windows Event Log requires the registry entries below to be present, with the
// following modifications:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `leak`

```
        } current_process_token(
            ::GetCurrentProcess());  // GetCurrentProcess returns pseudohandle, no leak here!

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `level`

```
    static WORD get_event_type(details::log_msg const &msg) {
        switch (msg.level) {
            case level::trace:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `line`

```
struct win32_error : public spdlog_ex {
    /** Formats an error report line: "user-message: error-code (system message)" */
    static std::string fo...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `local_alloc_t`

```

struct local_alloc_t {
    HLOCAL hlocal_;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `log_msg`

```
struct eventlog {
    static WORD get_event_type(details::log_msg const &msg) {
        switch (msg.level) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `log_name`

```
// following modifications:
// 1. <log_name>    should be replaced with your log name (e.g. your application name)
// 2. <source_name> should be repla...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `lp_str`

```
#else
        LPCSTR lp_str = formatted.data();
        succeeded = static_cast<bool>(::ReportEventA(
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `lp_wstr`

```

        LPCWSTR lp_wstr = buf.data();
        succeeded = static_cast<bool>(::ReportEventW(
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## M

### `MAKELANGID`

```
                                 FORMAT_MESSAGE_IGNORE_INSERTS,
                             nullptr, error_code, MAKELANGID(LANG_NEUTRAL, SUBLANG_DEF...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `MSDN`

```
// You can also specify a custom message file if needed.
// Please refer to Event Log functions descriptions in MSDN for more details on custom messag...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Mutex`

```
 */
template <typename Mutex>
class win_eventlog_sink : public base_sink<Mutex> {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `memory_buf_t`

```
        bool succeeded;
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `message`

```
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscoree....
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `modifications`

```
// Writing to Windows Event Log requires the registry entries below to be present, with the
// following modifications:
// 1. <log_name>    should be ...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `more`

```
// You can also specify a custom message file if needed.
// Please refer to Event Log functions descriptions in MSDN for more details on custom messag...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `most`

```
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscoree....
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `mscoree`

```
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscoree....
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `msg`

```
struct eventlog {
    static WORD get_event_type(details::log_msg const &msg) {
        switch (msg.level) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `mutex`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## N

### `NULL`

```
        DWORD tusize = 0;
        if (::GetTokenInformation(current_process_token.token_handle_, TokenUser, NULL, 0,
                                 ...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `name`

```
// following modifications:
// 1. <log_name>    should be replaced with your log name (e.g. your application name)
// 2. <source_name> should be repla...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `needed`

```
// setup procedure. The snippet below uses mscoree.dll as the message file as it exists on most of
// the Windows systems anyway and happens to contai...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `null_mutex`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `nullptr`

```

    SPDLOG_CONSTEXPR local_alloc_t() SPDLOG_NOEXCEPT : hlocal_(nullptr) {}

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## O

### `OpenProcessToken`

```
            explicit process_token_t(HANDLE process) {
                if (!::OpenProcessToken(process, TOKEN_QUERY, &token_handle_)) {
              ...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `off`

```
            case level::critical:
            case level::off:
                return EVENTLOG_ERROR_TYPE;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `operator`

```
    local_alloc_t(local_alloc_t const &) = delete;
    local_alloc_t &operator=(local_alloc_t const &) = delete;

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `override`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        using namespace internal;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## P

### `PSID`

```
    /** creates a wrapped SID copy */
    static sid_t duplicate_sid(PSID psid) {
        if (!::IsValidSid(psid)) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Please`

```
// You can also specify a custom message file if needed.
// Please refer to Event Log functions descriptions in MSDN for more details on custom messag...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `part`

```
//
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscor...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `pointer`

```

    /** Retrieves pointer to the internal buffer contents as SID* */
    SID *as_sid() const { return buffer_.empty() ? nullptr : (SID *)buffer_.data...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `private`

```
class win_eventlog_sink : public base_sink<Mutex> {
private:
    HANDLE hEventLog_{NULL};
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `procedure`

```
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscoree....
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `proceed`

```
        } catch (...) {
            // get_current_user_sid() is unlikely to fail and if it does, we can still proceed
            // without current_...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `process`

```
    static sid_t get_current_user_sid() {
        /* create and init RAII holder for process token */
        struct process_token_t {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `process_token_t`

```
        /* create and init RAII holder for process token */
        struct process_token_t {
            HANDLE token_handle_ = INVALID_HANDLE_VALUE;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `pseudohandle`

```
        } current_process_token(
            ::GetCurrentProcess());  // GetCurrentProcess returns pseudohandle, no leak here!

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `psid`

```
    /** creates a wrapped SID copy */
    static sid_t duplicate_sid(PSID psid) {
        if (!::IsValidSid(psid)) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `public`

```
/** Windows error */
struct win32_error : public spdlog_ex {
    /** Formats an error report line: "user-message: error-code (system message)" */
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `push_back`

```
        base_sink<Mutex>::formatter_->format(msg, formatted);
        formatted.push_back('\0');

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## R

### `RAII`

```
    static sid_t get_current_user_sid() {
        /* create and init RAII holder for process token */
        struct process_token_t {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `RegisterEventSource`

```
        if (!hEventLog_) {
            hEventLog_ = ::RegisterEventSourceA(nullptr, source_.c_str());
            if (!hEventLog_ || hEventLog_ == (HA...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `RegisterEventSourceA`

```
        if (!hEventLog_) {
            hEventLog_ = ::RegisterEventSourceA(nullptr, source_.c_str());
            if (!hEventLog_ || hEventLog_ == (HA...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Registry`

```

Windows Registry Editor Version 5.00

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `ReportEvent`

```
        LPCWSTR lp_wstr = buf.data();
        succeeded = static_cast<bool>(::ReportEventW(
            event_log_handle(), eventlog::get_event_type(m...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `ReportEventA`

```
        LPCSTR lp_str = formatted.data();
        succeeded = static_cast<bool>(::ReportEventA(
            event_log_handle(), eventlog::get_event_ty...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `ReportEventW`

```
        LPCWSTR lp_wstr = buf.data();
        succeeded = static_cast<bool>(::ReportEventW(
            event_log_handle(), eventlog::get_event_type(m...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Retrieves`

```

    /** Retrieves pointer to the internal buffer contents as SID* */
    SID *as_sid() const { return buffer_.empty() ? nullptr : (SID *)buffer_.data...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `received`

```
        if (!::IsValidSid(psid)) {
            throw_spdlog_ex("sid_t::sid_t(): invalid SID received");
        }
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `record`

```
            // get_current_user_sid() is unlikely to fail and if it does, we can still proceed
            // without current_user_sid but in the even...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `refer`

```
// You can also specify a custom message file if needed.
// Please refer to Event Log functions descriptions in MSDN for more details on custom messag...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `registry`

```

// Writing to Windows Event Log requires the registry entries below to be present, with the
// following modifications:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `replaced`

```
// following modifications:
// 1. <log_name>    should be replaced with your log name (e.g. your application name)
// 2. <source_name> should be repla...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `report`

```
struct win32_error : public spdlog_ex {
    /** Formats an error report line: "user-message: error-code (system message)" */
    static std::string fo...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `require`

```

// Writing to Windows Event Log requires the registry entries below to be present, with the
// following modifications:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `required`

```

        // Get the required size, this is expected to fail with ERROR_INSUFFICIENT_BUFFER and return
        // the token size
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `requires`

```

// Writing to Windows Event Log requires the registry entries below to be present, with the
// following modifications:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `resize`

```
        sid_t result;
        result.buffer_.resize(sid_length);
        if (!::CopySid(sid_length, (PSID)result.as_sid(), psid)) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `resource`

```
// setup procedure. The snippet below uses mscoree.dll as the message file as it exists on most of
// the Windows systems anyway and happens to contai...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `result`

```

        local_alloc_t format_message_result{};
        auto format_message_succeeded =
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `return`

```

        return fmt_lib::format("{}: {}{}", user_message, error_code, system_message);
    }
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `returns`

```
        } current_process_token(
            ::GetCurrentProcess());  // GetCurrentProcess returns pseudohandle, no leak here!

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## S

### `SID`

```

/** Wrapper for security identifiers (SID) on Windows */
struct sid_t {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `SPDLOG_CONSTEXPR`

```

    SPDLOG_CONSTEXPR local_alloc_t() SPDLOG_NOEXCEPT : hlocal_(nullptr) {}

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `SPDLOG_NOEXCEPT`

```

    SPDLOG_CONSTEXPR local_alloc_t() SPDLOG_NOEXCEPT : hlocal_(nullptr) {}

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `SPDLOG_THROW`

```
        if (!::CopySid(sid_length, (PSID)result.as_sid(), psid)) {
            SPDLOG_THROW(win32_error("CopySid"));
        }
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `SPDLOG_WCHAR_TO_UTF8_SUPPORT`

```

#ifdef SPDLOG_WCHAR_TO_UTF8_SUPPORT
        wmemory_buf_t buf;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `SUBLANG_DEFAULT`

```
                                 FORMAT_MESSAGE_IGNORE_INSERTS,
                             nullptr, error_code, MAKELANGID(LANG_NEUTRAL, SUBLANG_DEF...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `SYSTEM`

```

[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\EventLog\<log_name>]

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Services`

```

[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\EventLog\<log_name>]

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Sid`

```
    static sid_t duplicate_sid(PSID psid) {
        if (!::IsValidSid(psid)) {
            throw_spdlog_ex("sid_t::sid_t(): invalid SID received");
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Since`

```
//
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscor...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `security`

```

/** Wrapper for security identifiers (SID) on Windows */
struct sid_t {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `setup`

```
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscoree....
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `should`

```
// following modifications:
// 1. <log_name>    should be replaced with your log name (e.g. your application name)
// 2. <source_name> should be repla...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `sid_length`

```

        auto const sid_length{::GetLengthSid(psid)};

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `sid_t`

```
/** Wrapper for security identifiers (SID) on Windows */
struct sid_t {
    std::vector<char> buffer_;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `sink`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        using namespace internal;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `sinks`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `size`

```
        sid_t result;
        result.buffer_.resize(sid_length);
        if (!::CopySid(sid_length, (PSID)result.as_sid(), psid)) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `size_t`

```
        // get user token
        std::vector<unsigned char> buffer(static_cast<size_t>(tusize));
        if (!::GetTokenInformation(current_process_t...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `snippet`

```
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscoree....
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `source`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `source_`

```
// 1. <log_name>    should be replaced with your log name (e.g. your application name)
// 2. <source_name> should be replaced with the specific source...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `source_name`

```
// 1. <log_name>    should be replaced with your log name (e.g. your application name)
// 2. <source_name> should be replaced with the specific source...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `spdlog_ex`

```
/** Windows error */
struct win32_error : public spdlog_ex {
    /** Formats an error report line: "user-message: error-code (system message)" */
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `specific`

```
// 1. <log_name>    should be replaced with your log name (e.g. your application name)
// 2. <source_name> should be replaced with the specific source...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `specify`

```
//
// You can also specify a custom message file if needed.
// Please refer to Event Log functions descriptions in MSDN for more details on custom mes...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `static`

```
    /** Formats an error report line: "user-message: error-code (system message)" */
    static std::string format(std::string const &user_message, DW...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `static_cast`

```
        // get user token
        std::vector<unsigned char> buffer(static_cast<size_t>(tusize));
        if (!::GetTokenInformation(current_process_t...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `std`

```
    /** Formats an error report line: "user-message: error-code (system message)" */
    static std::string format(std::string const &user_message, DW...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `still`

```
        } catch (...) {
            // get_current_user_sid() is unlikely to fail and if it does, we can still proceed
            // without current_...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `stored`

```

        // create a wrapper of the SID data as stored in the user token
        return sid_t::duplicate_sid(((TOKEN_USER *)buffer.data())->User.Sid);
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `string`

```
#include <mutex>
#include <string>
#include <vector>
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `string_view_t`

```
        wmemory_buf_t buf;
        details::os::utf8_to_wstrbuf(string_view_t(formatted.data(), formatted.size()), buf);

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `struct`

```

struct local_alloc_t {
    HLOCAL hlocal_;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `succeeded`

```
        local_alloc_t format_message_result{};
        auto format_message_succeeded =
            ::FormatMessageA(FORMAT_MESSAGE_ALLOCATE_BUFFER | F...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `switch`

```
    static WORD get_event_type(details::log_msg const &msg) {
        switch (msg.level) {
            case level::trace:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `system`

```
// setup procedure. The snippet below uses mscoree.dll as the message file as it exists on most of
// the Windows systems anyway and happens to contai...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `system_message`

```
    static std::string format(std::string const &user_message, DWORD error_code = GetLastError()) {
        std::string system_message;

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `systems`

```
// setup procedure. The snippet below uses mscoree.dll as the message file as it exists on most of
// the Windows systems anyway and happens to contai...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## T

### `TOKEN_QUERY`

```
            explicit process_token_t(HANDLE process) {
                if (!::OpenProcessToken(process, TOKEN_QUERY, &token_handle_)) {
              ...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `TOKEN_USER`

```
        // create a wrapper of the SID data as stored in the user token
        return sid_t::duplicate_sid(((TOKEN_USER *)buffer.data())->User.Sid);
...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `The`

```
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscoree....
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `TokenUser`

```
        DWORD tusize = 0;
        if (::GetTokenInformation(current_process_token.token_handle_, TokenUser, NULL, 0,
                                 ...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `TypesSupported`

```
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\EventLog\<log_name>\<source_name>]
"TypesSupported"=dword:00000007
"EventMessageFile"=hex(2):25,...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `template`

```
 */
template <typename Mutex>
class win_eventlog_sink : public base_sink<Mutex> {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `this`

```
//
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscor...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `throw_spdlog_ex`

```
        if (!::IsValidSid(psid)) {
            throw_spdlog_ex("sid_t::sid_t(): invalid SID received");
        }
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `token`

```
    static sid_t get_current_user_sid() {
        /* create and init RAII holder for process token */
        struct process_token_t {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `token_handle_`

```
        struct process_token_t {
            HANDLE token_handle_ = INVALID_HANDLE_VALUE;
            explicit process_token_t(HANDLE process) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `trace`

```
        switch (msg.level) {
            case level::trace:
            case level::debug:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `try`

```

// Writing to Windows Event Log requires the registry entries below to be present, with the
// following modifications:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `tusize`

```
        // the token size
        DWORD tusize = 0;
        if (::GetTokenInformation(current_process_token.token_handle_, TokenUser, NULL, 0,
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `typename`

```
 */
template <typename Mutex>
class win_eventlog_sink : public base_sink<Mutex> {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `typically`

```
//
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscor...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## U

### `User`

```
        DWORD tusize = 0;
        if (::GetTokenInformation(current_process_token.token_handle_, TokenUser, NULL, 0,
                                 ...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `unlikely`

```
        } catch (...) {
            // get_current_user_sid() is unlikely to fail and if it does, we can still proceed
            // without current_...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `unsigned`

```
        // get user token
        std::vector<unsigned char> buffer(static_cast<size_t>(tusize));
        if (!::GetTokenInformation(current_process_t...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `used`

```
// duplicated for
//                  each source used in the application
//
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `user`

```
struct win32_error : public spdlog_ex {
    /** Formats an error report line: "user-message: error-code (system message)" */
    static std::string fo...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `user_message`

```
    /** Formats an error report line: "user-message: error-code (system message)" */
    static std::string format(std::string const &user_message, DW...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `uses`

```
// Since typically modifications of this kind require elevation, it's better to do it as a part of
// setup procedure. The snippet below uses mscoree....
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `using`

```
    void sink_it_(const details::log_msg &msg) override {
        using namespace internal;

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `utf8_to_wstrbuf`

```
        wmemory_buf_t buf;
        details::os::utf8_to_wstrbuf(string_view_t(formatted.data(), formatted.size()), buf);

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## V

### `Version`

```

Windows Registry Editor Version 5.00

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `vector`

```
#include <string>
#include <vector>

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `void`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        using namespace internal;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## W

### `WORD`

```
    /** Formats an error report line: "user-message: error-code (system message)" */
    static std::string format(std::string const &user_message, DW...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Windows`

```

// Writing to Windows Event Log requires the registry entries below to be present, with the
// following modifications:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Wrapper`

```

/** Wrapper for security identifiers (SID) on Windows */
struct sid_t {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `Writing`

```

// Writing to Windows Event Log requires the registry entries below to be present, with the
// following modifications:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `warn`

```

            case level::warn:
                return EVENTLOG_WARNING_TYPE;
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `will`

```
            // get_current_user_sid() is unlikely to fail and if it does, we can still proceed
            // without current_user_sid but in the even...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `win32_error`

```
/** Windows error */
struct win32_error : public spdlog_ex {
    /** Formats an error report line: "user-message: error-code (system message)" */
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `win_eventlog`

```

namespace win_eventlog {

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `win_eventlog_sink`

```
template <typename Mutex>
class win_eventlog_sink : public base_sink<Mutex> {
private:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `win_eventlog_sink_mt`

```

using win_eventlog_sink_mt = win_eventlog::win_eventlog_sink<std::mutex>;
using win_eventlog_sink_st = win_eventlog::win_eventlog_sink<details::null_...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `win_eventlog_sink_st`

```
using win_eventlog_sink_mt = win_eventlog::win_eventlog_sink<std::mutex>;
using win_eventlog_sink_st = win_eventlog::win_eventlog_sink<details::null_m...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `winbase`

```
#include <spdlog/details/windows_include.h>
#include <winbase.h>

```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `windows_include`

```

#include <spdlog/details/windows_include.h>
#include <winbase.h>
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `with`

```

// Writing to Windows Event Log requires the registry entries below to be present, with the
// following modifications:
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `without`

```
            // get_current_user_sid() is unlikely to fail and if it does, we can still proceed
            // without current_user_sid but in the even...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `wmemory_buf_t`

```
#ifdef SPDLOG_WCHAR_TO_UTF8_SUPPORT
        wmemory_buf_t buf;
        details::os::utf8_to_wstrbuf(string_view_t(formatted.data(), formatted.size()),...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `wrapped`

```

    /** creates a wrapped SID copy */
    static sid_t duplicate_sid(PSID psid) {
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `wrapper`

```

        // create a wrapper of the SID data as stored in the user token
        return sid_t::duplicate_sid(((TOKEN_USER *)buffer.data())->User.Sid);
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


## Y

### `You`

```
//
// You can also specify a custom message file if needed.
// Please refer to Event Log functions descriptions in MSDN for more details on custom mes...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)

### `your`

```
// following modifications:
// 1. <log_name>    should be replaced with your log name (e.g. your application name)
// 2. <source_name> should be repla...
```

[↑ Back to docs](win_eventlog_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
