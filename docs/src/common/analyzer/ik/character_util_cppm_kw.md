# Keywords Index: character_util.cppm

**Source:** `src/common/analyzer/ik/character_util.cppm`
**Total Keywords:** 69

---


## B

### `Basic`

```
        while (!utf16_view.empty()) {
            if (utf16_view[0] < 0xD800 || utf16_view[0] > 0xDFFF) { // Basic Multilingual Plane
                ...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `bool`

```

    static bool IsChinese(const wchar_t &ch) {
        if ((ch >= 0x4E00 && ch <= 0x9FFF) ||   //
```

[↑ Back to docs](character_util_cppm_docs.md)

### `byte`

```
        // std::wstring_convert<std::codecvt_utf8_utf16<wchar_t>, wchar_t> converter;
        // return converter.from_bytes(utf8_str);
        std::w...
```

[↑ Back to docs](character_util_cppm_docs.md)


## C

### `CHAR_ARABIC`

```
    static const int CHAR_USELESS = 0;
    static const int CHAR_ARABIC = 0x00000001;
    static const int CHAR_ENGLISH = 0x00000002;
```

[↑ Back to docs](character_util_cppm_docs.md)

### `CHAR_CHINESE`

```
    static const int CHAR_ENGLISH = 0x00000002;
    static const int CHAR_CHINESE = 0x00000004;
    static const int CHAR_OTHER_CJK = 0x00000008;
```

[↑ Back to docs](character_util_cppm_docs.md)

### `CHAR_ENGLISH`

```
    static const int CHAR_ARABIC = 0x00000001;
    static const int CHAR_ENGLISH = 0x00000002;
    static const int CHAR_CHINESE = 0x00000004;
```

[↑ Back to docs](character_util_cppm_docs.md)

### `CHAR_OTHER_CJK`

```
    static const int CHAR_CHINESE = 0x00000004;
    static const int CHAR_OTHER_CJK = 0x00000008;

```

[↑ Back to docs](character_util_cppm_docs.md)

### `CHAR_USELESS`

```
public:
    static const int CHAR_USELESS = 0;
    static const int CHAR_ARABIC = 0x00000001;
```

[↑ Back to docs](character_util_cppm_docs.md)

### `CharacterUtil`

```

export class CharacterUtil {
public:
```

[↑ Back to docs](character_util_cppm_docs.md)

### `char`

```
export module infinity_core:character_util;

```

[↑ Back to docs](character_util_cppm_docs.md)

### `character`

```
export module infinity_core:character_util;

```

[↑ Back to docs](character_util_cppm_docs.md)

### `character_util`

```
export module infinity_core:character_util;

```

[↑ Back to docs](character_util_cppm_docs.md)

### `class`

```

export class CharacterUtil {
public:
```

[↑ Back to docs](character_util_cppm_docs.md)

### `code_point`

```
                    throw std::invalid_argument("Invalid UTF-8 sequence");
                u32 code_point = ((utf8_view[0] & 0x07) << 18) | ((utf8_vie...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `codecvt_utf8_utf16`

```
    static std::wstring UTF8ToUTF16(const std::string &utf8_str) {
        // std::wstring_convert<std::codecvt_utf8_utf16<wchar_t>, wchar_t> converte...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `const`

```
public:
    static const int CHAR_USELESS = 0;
    static const int CHAR_ARABIC = 0x00000001;
```

[↑ Back to docs](character_util_cppm_docs.md)

### `converter`

```
    static std::wstring UTF8ToUTF16(const std::string &utf8_str) {
        // std::wstring_convert<std::codecvt_utf8_utf16<wchar_t>, wchar_t> converte...
```

[↑ Back to docs](character_util_cppm_docs.md)


## E

### `else`

```
            return CHAR_ARABIC;
        } else if ((input >= L'a' && input <= L'z') || (input >= L'A' && input <= L'Z')) {
            return CHAR_ENG...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `empty`

```
        std::string_view utf8_view(utf8_str);
        while (!utf8_view.empty()) {
            if ((utf8_view[0] & 0x80) == 0) { // 1-byte character
```

[↑ Back to docs](character_util_cppm_docs.md)

### `export`

```
export module infinity_core:character_util;

```

[↑ Back to docs](character_util_cppm_docs.md)


## F

### `false`

```
            return true;
        return false;
    }
```

[↑ Back to docs](character_util_cppm_docs.md)

### `from_bytes`

```
        // std::wstring_convert<std::codecvt_utf8_utf16<wchar_t>, wchar_t> converter;
        // return converter.from_bytes(utf8_str);
        std::w...
```

[↑ Back to docs](character_util_cppm_docs.md)


## I

### `IdentifyCharType`

```
    }
    static int IdentifyCharType(const wchar_t input) {
        if (input >= L'0' && input <= L'9') {
```

[↑ Back to docs](character_util_cppm_docs.md)

### `Invalid`

```
                if (utf8_view.size() < 2)
                    throw std::invalid_argument("Invalid UTF-8 sequence");
                utf16_str.push_ba...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `IsCJK`

```

    static bool IsCJK(const wchar_t unicode) {
        return ((unicode >= 0x4E00 && unicode <= 0x9FCF) ||   // CJK統合漢字
```

[↑ Back to docs](character_util_cppm_docs.md)

### `IsChinese`

```

    static bool IsChinese(const wchar_t &ch) {
        if ((ch >= 0x4E00 && ch <= 0x9FFF) ||   //
```

[↑ Back to docs](character_util_cppm_docs.md)

### `IsJK`

```

    static bool IsJK(int unicode) {
        return ((unicode >= 0x3190 && unicode <= 0x319F) || // 漢文用の記号
```

[↑ Back to docs](character_util_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](character_util_cppm_docs.md)

### `infinity`

```
export module infinity_core:character_util;

```

[↑ Back to docs](character_util_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:character_util;

```

[↑ Back to docs](character_util_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](character_util_cppm_docs.md)

### `input`

```
    }
    static int IdentifyCharType(const wchar_t input) {
        if (input >= L'0' && input <= L'9') {
```

[↑ Back to docs](character_util_cppm_docs.md)

### `int`

```
public:
    static const int CHAR_USELESS = 0;
    static const int CHAR_ARABIC = 0x00000001;
```

[↑ Back to docs](character_util_cppm_docs.md)

### `invalid_argument`

```
                if (utf8_view.size() < 2)
                    throw std::invalid_argument("Invalid UTF-8 sequence");
                utf16_str.push_ba...
```

[↑ Back to docs](character_util_cppm_docs.md)


## K

### `Korean`

```
                (unicode >= 0xFF61 && unicode <= 0xFF9F) || // 半角カタカナ
                (unicode >= 0x1100 && unicode <= 0x11F9) || // Korean
          ...
```

[↑ Back to docs](character_util_cppm_docs.md)


## L

### `lowercase`

```

    static wchar_t Regularize(wchar_t input, bool lowercase) {
        if (input == 12288) {
```

[↑ Back to docs](character_util_cppm_docs.md)


## M

### `Multilingual`

```
        while (!utf16_view.empty()) {
            if (utf16_view[0] < 0xD800 || utf16_view[0] > 0xDFFF) { // Basic Multilingual Plane
                ...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `module`

```
export module infinity_core:character_util;

```

[↑ Back to docs](character_util_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](character_util_cppm_docs.md)


## P

### `Plane`

```
        while (!utf16_view.empty()) {
            if (utf16_view[0] < 0xD800 || utf16_view[0] > 0xDFFF) { // Basic Multilingual Plane
                ...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `public`

```
export class CharacterUtil {
public:
    static const int CHAR_USELESS = 0;
```

[↑ Back to docs](character_util_cppm_docs.md)

### `push_back`

```
            if ((utf8_view[0] & 0x80) == 0) { // 1-byte character
                utf16_str.push_back(static_cast<wchar_t>(utf8_view[0]));
           ...
```

[↑ Back to docs](character_util_cppm_docs.md)


## R

### `Regularize`

```

    static wchar_t Regularize(wchar_t input, bool lowercase) {
        if (input == 12288) {
```

[↑ Back to docs](character_util_cppm_docs.md)

### `remove_prefix`

```
                utf16_str.push_back(static_cast<wchar_t>(utf8_view[0]));
                utf8_view.remove_prefix(1);
            } else if ((utf8_view...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `return`

```
            (ch >= 0x2F800 && ch <= 0x2FA1F))
            return true;
        return false;
```

[↑ Back to docs](character_util_cppm_docs.md)


## S

### `sequence`

```
                if (utf8_view.size() < 2)
                    throw std::invalid_argument("Invalid UTF-8 sequence");
                utf16_str.push_ba...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `size`

```
            } else if ((utf8_view[0] & 0xE0) == 0xC0) { // 2-byte character
                if (utf8_view.size() < 2)
                    throw std::i...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `static`

```
public:
    static const int CHAR_USELESS = 0;
    static const int CHAR_ARABIC = 0x00000001;
```

[↑ Back to docs](character_util_cppm_docs.md)

### `static_cast`

```
            if ((utf8_view[0] & 0x80) == 0) { // 1-byte character
                utf16_str.push_back(static_cast<wchar_t>(utf8_view[0]));
           ...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](character_util_cppm_docs.md)

### `string`

```

    static std::wstring UTF8ToUTF16(const std::string &utf8_str) {
        // std::wstring_convert<std::codecvt_utf8_utf16<wchar_t>, wchar_t> convert...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `string_view`

```
        std::wstring utf16_str;
        std::string_view utf8_view(utf8_str);
        while (!utf8_view.empty()) {
```

[↑ Back to docs](character_util_cppm_docs.md)


## T

### `throw`

```
                if (utf8_view.size() < 2)
                    throw std::invalid_argument("Invalid UTF-8 sequence");
                utf16_str.push_ba...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `to_bytes`

```
        // std::wstring_convert<std::codecvt_utf8_utf16<wchar_t>, wchar_t> converter;
        // return converter.to_bytes(utf16_str);
        std::st...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `true`

```
            (ch >= 0x2F800 && ch <= 0x2FA1F))
            return true;
        return false;
```

[↑ Back to docs](character_util_cppm_docs.md)


## U

### `UTF`

```

    static std::wstring UTF8ToUTF16(const std::string &utf8_str) {
        // std::wstring_convert<std::codecvt_utf8_utf16<wchar_t>, wchar_t> convert...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `UTF16ToUTF8`

```

    static std::string UTF16ToUTF8(const std::wstring &utf16_str) {
        // std::wstring_convert<std::codecvt_utf8_utf16<wchar_t>, wchar_t> conver...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `UTF8ToUTF16`

```

    static std::wstring UTF8ToUTF16(const std::string &utf8_str) {
        // std::wstring_convert<std::codecvt_utf8_utf16<wchar_t>, wchar_t> convert...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `u32`

```
                    throw std::invalid_argument("Invalid UTF-8 sequence");
                u32 code_point = ((utf8_view[0] & 0x07) << 18) | ((utf8_vie...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `unicode`

```

    static bool IsJK(int unicode) {
        return ((unicode >= 0x3190 && unicode <= 0x319F) || // 漢文用の記号
```

[↑ Back to docs](character_util_cppm_docs.md)

### `utf16_str`

```
        // return converter.from_bytes(utf8_str);
        std::wstring utf16_str;
        std::string_view utf8_view(utf8_str);
```

[↑ Back to docs](character_util_cppm_docs.md)

### `utf16_view`

```
        std::string utf8_str;
        std::wstring_view utf16_view(utf16_str);
        while (!utf16_view.empty()) {
```

[↑ Back to docs](character_util_cppm_docs.md)

### `utf8_str`

```

    static std::wstring UTF8ToUTF16(const std::string &utf8_str) {
        // std::wstring_convert<std::codecvt_utf8_utf16<wchar_t>, wchar_t> convert...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `utf8_view`

```
        std::wstring utf16_str;
        std::string_view utf8_view(utf8_str);
        while (!utf8_view.empty()) {
```

[↑ Back to docs](character_util_cppm_docs.md)


## W

### `wchar_t`

```

    static bool IsChinese(const wchar_t &ch) {
        if ((ch >= 0x4E00 && ch <= 0x9FFF) ||   //
```

[↑ Back to docs](character_util_cppm_docs.md)

### `while`

```
        std::string_view utf8_view(utf8_str);
        while (!utf8_view.empty()) {
            if ((utf8_view[0] & 0x80) == 0) { // 1-byte character
```

[↑ Back to docs](character_util_cppm_docs.md)

### `wstring`

```

    static std::wstring UTF8ToUTF16(const std::string &utf8_str) {
        // std::wstring_convert<std::codecvt_utf8_utf16<wchar_t>, wchar_t> convert...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `wstring_convert`

```
    static std::wstring UTF8ToUTF16(const std::string &utf8_str) {
        // std::wstring_convert<std::codecvt_utf8_utf16<wchar_t>, wchar_t> converte...
```

[↑ Back to docs](character_util_cppm_docs.md)

### `wstring_view`

```
        std::string utf8_str;
        std::wstring_view utf16_view(utf16_str);
        while (!utf16_view.empty()) {
```

[↑ Back to docs](character_util_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
