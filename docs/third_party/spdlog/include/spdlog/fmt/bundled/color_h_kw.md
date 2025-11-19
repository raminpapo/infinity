# Keywords Index: color.h

**Source:** `third_party/spdlog/include/spdlog/fmt/bundled/color.h`
**Total Keywords:** 443

---


## A

### `ANSI`

```
/**
 * Formats a string and prints it to the specified file stream using ANSI
 * escape sequences to specify text formatting.
```

[↑ Back to docs](color_h_docs.md)

### `ASCII`

```
      uint32_t value = text_color.value();
      // Background ASCII codes are the same as the foreground ones but with
      // 10 more.
```

[↑ Back to docs](color_h_docs.md)

### `All`

```
// Copyright (c) 2018 - present, Victor Zverovich and fmt contributors
// All rights reserved.
//
```

[↑ Back to docs](color_h_docs.md)

### `above`

```
  // ├──┤
  // │24│─┬── discriminator for the above value. 00 if unset, 01 if it's
  // │25│─┘   an RGB color, or 11 if it's a terminal color (10 is u...
```

[↑ Back to docs](color_h_docs.md)

### `account`

```
  //
  // We must take into account the possible carry bit from the bits
  // before the discriminator. The only potentially problematic case is
```

[↑ Back to docs](color_h_docs.md)

### `adding`

```
  //
  // We do that check by adding the styles. Consider what adding does to each
  // possible pair of discriminators:
```

[↑ Back to docs](color_h_docs.md)

### `alice_blue`

```
enum class color : uint32_t {
  alice_blue = 0xF0F8FF,               // rgb(240,248,255)
  antique_white = 0xFAEBD7,            // rgb(250,235,215)
```

[↑ Back to docs](color_h_docs.md)

### `all`

```
  // We must take into account the possible carry bit from the bits
  // before the discriminator. The only potentially problematic case is
  // 11 + ...
```

[↑ Back to docs](color_h_docs.md)

### `always`

```
  // ├──┤
  // │26│──── overflow bit, always zero (see below)
  // ├──┤
```

[↑ Back to docs](color_h_docs.md)

### `and`

```
//
// Copyright (c) 2018 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](color_h_docs.md)

### `another`

```
                                  const char* esc) noexcept {
    // If we have a terminal color, we need to output another escape code
    // sequenc...
```

[↑ Back to docs](color_h_docs.md)

### `ansi_color_escape`

```

template <typename Char> struct ansi_color_escape {
  FMT_CONSTEXPR ansi_color_escape(color_type text_color,
```

[↑ Back to docs](color_h_docs.md)

### `answer`

```
 * std::string message = fmt::format(fmt::emphasis::bold | fg(fmt::color::red),
 *                                   "The answer is {}", 42);
 * ```
```

[↑ Back to docs](color_h_docs.md)

### `antique_white`

```
  alice_blue = 0xF0F8FF,               // rgb(240,248,255)
  antique_white = 0xFAEBD7,            // rgb(250,235,215)
  aqua = 0x00FFFF,              ...
```

[↑ Back to docs](color_h_docs.md)

### `any`

```
  // When ORing, we must throw if, for either the foreground or background,
  // one style specifies a terminal color and the other specifies any colo...
```

[↑ Back to docs](color_h_docs.md)

### `append`

```
  auto reset_color = string_view("\x1b[0m");
  buffer.append(reset_color.begin(), reset_color.end());
}
```

[↑ Back to docs](color_h_docs.md)

### `applied`

```
  //
  // This test can be applied to both colors simultaneously.

```

[↑ Back to docs](color_h_docs.md)

### `aqua`

```
  antique_white = 0xFAEBD7,            // rgb(250,235,215)
  aqua = 0x00FFFF,                     // rgb(0,255,255)
  aquamarine = 0x7FFFD4,          ...
```

[↑ Back to docs](color_h_docs.md)

### `aquamarine`

```
  aqua = 0x00FFFF,                     // rgb(0,255,255)
  aquamarine = 0x7FFFD4,               // rgb(127,255,212)
  azure = 0xF0FFFF,               ...
```

[↑ Back to docs](color_h_docs.md)

### `are`

```
  // └──┘
  // The overflow bits are there to make operator|= efficient.
  // When ORing, we must throw if, for either the foreground or background,
```

[↑ Back to docs](color_h_docs.md)

### `arg`

```

template <typename T> struct styled_arg : view {
  const T& value;
```

[↑ Back to docs](color_h_docs.md)

### `args`

```
void vformat_to(buffer<Char>& buf, text_style ts, basic_string_view<Char> fmt,
                basic_format_args<buffered_context<Char>> args) {
  if ...
```

[↑ Back to docs](color_h_docs.md)

### `argument`

```
/**
 * Formats arguments and returns the result as a string using ANSI escape
 * sequences to specify text formatting.
```

[↑ Back to docs](color_h_docs.md)

### `arguments`

```
/**
 * Formats arguments and returns the result as a string using ANSI escape
 * sequences to specify text formatting.
```

[↑ Back to docs](color_h_docs.md)

### `auto`

```

  constexpr auto is_terminal_color() const noexcept -> bool {
    return (value_ & (1 << 25)) != 0;
```

[↑ Back to docs](color_h_docs.md)

### `azure`

```
  aquamarine = 0x7FFFD4,               // rgb(127,255,212)
  azure = 0xF0FFFF,                    // rgb(240,255,255)
  beige = 0xF5F5DC,             ...
```

[↑ Back to docs](color_h_docs.md)


## B

### `Background`

```
      uint32_t value = text_color.value();
      // Background ASCII codes are the same as the foreground ones but with
      // 10 more.
```

[↑ Back to docs](color_h_docs.md)

### `Bingo`

```
  // In the last two cases, the ones we want to catch, the third bit——the
  // overflow bit——is set. Bingo.
  //
```

[↑ Back to docs](color_h_docs.md)

### `back_inserter`

```
 *     std::vector<char> out;
 *     fmt::format_to(std::back_inserter(out),
 *                    fmt::emphasis::bold | fg(fmt::color::red), "{}", 42...
```

[↑ Back to docs](color_h_docs.md)

### `background`

```

/// A text style consisting of foreground and background colors and emphasis.
class text_style {
```

[↑ Back to docs](color_h_docs.md)

### `basic_format_args`

```
void vformat_to(buffer<Char>& buf, text_style ts, basic_string_view<Char> fmt,
                basic_format_args<buffered_context<Char>> args) {
  if ...
```

[↑ Back to docs](color_h_docs.md)

### `basic_string_view`

```
  FMT_CONSTEXPR20 auto end() const noexcept -> const Char* {
    return buffer + basic_string_view<Char>(buffer).size();
  }
```

[↑ Back to docs](color_h_docs.md)

### `because`

```
  // 11 + 00 = 011 (a carry bit would make it 100, not good!), but a carry
  // bit is impossible in that case, because 00 (unset color) means the
  /...
```

[↑ Back to docs](color_h_docs.md)

### `before`

```
  // We must take into account the possible carry bit from the bits
  // before the discriminator. The only potentially problematic case is
  // 11 + ...
```

[↑ Back to docs](color_h_docs.md)

### `begin`

```

  FMT_CONSTEXPR auto begin() const noexcept -> const Char* { return buffer; }
  FMT_CONSTEXPR20 auto end() const noexcept -> const Char* {
```

[↑ Back to docs](color_h_docs.md)

### `beige`

```
  azure = 0xF0FFFF,                    // rgb(240,255,255)
  beige = 0xF5F5DC,                    // rgb(245,245,220)
  bisque = 0xFFE4C4,            ...
```

[↑ Back to docs](color_h_docs.md)

### `below`

```
  // ├──┤
  // │26│──── overflow bit, always zero (see below)
  // ├──┤
```

[↑ Back to docs](color_h_docs.md)

### `bisque`

```
  beige = 0xF5F5DC,                    // rgb(245,245,220)
  bisque = 0xFFE4C4,                   // rgb(255,228,196)
  black = 0x000000,             ...
```

[↑ Back to docs](color_h_docs.md)

### `bit`

```

// A bit-packed variant of an RGB color, a terminal color, or unset color.
// see text_style for the bit-packing scheme.
```

[↑ Back to docs](color_h_docs.md)

### `bits`

```
  // └──┘
  // The overflow bits are there to make operator|= efficient.
  // When ORing, we must throw if, for either the foreground or background,
```

[↑ Back to docs](color_h_docs.md)

### `black`

```
  bisque = 0xFFE4C4,                   // rgb(255,228,196)
  black = 0x000000,                    // rgb(0,0,0)
  blanched_almond = 0xFFEBCD,         ...
```

[↑ Back to docs](color_h_docs.md)

### `blanched_almond`

```
  black = 0x000000,                    // rgb(0,0,0)
  blanched_almond = 0xFFEBCD,          // rgb(255,235,205)
  blue = 0x0000FF,                    ...
```

[↑ Back to docs](color_h_docs.md)

### `blink`

```
  underline = 1 << 3,
  blink = 1 << 4,
  reverse = 1 << 5,
```

[↑ Back to docs](color_h_docs.md)

### `blue`

```
enum class color : uint32_t {
  alice_blue = 0xF0F8FF,               // rgb(240,248,255)
  antique_white = 0xFAEBD7,            // rgb(250,235,215)
```

[↑ Back to docs](color_h_docs.md)

### `blue_violet`

```
  blue = 0x0000FF,                     // rgb(0,0,255)
  blue_violet = 0x8A2BE2,              // rgb(138,43,226)
  brown = 0xA52A2A,                  ...
```

[↑ Back to docs](color_h_docs.md)

### `bold`

```
enum class emphasis : uint8_t {
  bold = 1,
  faint = 1 << 1,
```

[↑ Back to docs](color_h_docs.md)

### `bool`

```

  constexpr auto is_terminal_color() const noexcept -> bool {
    return (value_ & (1 << 25)) != 0;
```

[↑ Back to docs](color_h_docs.md)

### `both`

```
  //
  // This test can be applied to both colors simultaneously.

```

[↑ Back to docs](color_h_docs.md)

### `bright_black`

```
  white,
  bright_black = 90,
  bright_red,
```

[↑ Back to docs](color_h_docs.md)

### `bright_blue`

```
  bright_yellow,
  bright_blue,
  bright_magenta,
```

[↑ Back to docs](color_h_docs.md)

### `bright_cyan`

```
  bright_magenta,
  bright_cyan,
  bright_white
```

[↑ Back to docs](color_h_docs.md)

### `bright_green`

```
  bright_red,
  bright_green,
  bright_yellow,
```

[↑ Back to docs](color_h_docs.md)

### `bright_magenta`

```
  bright_blue,
  bright_magenta,
  bright_cyan,
```

[↑ Back to docs](color_h_docs.md)

### `bright_red`

```
  bright_black = 90,
  bright_red,
  bright_green,
```

[↑ Back to docs](color_h_docs.md)

### `bright_white`

```
  bright_cyan,
  bright_white
};
```

[↑ Back to docs](color_h_docs.md)

### `bright_yellow`

```
  bright_green,
  bright_yellow,
  bright_blue,
```

[↑ Back to docs](color_h_docs.md)

### `brown`

```
  blue_violet = 0x8A2BE2,              // rgb(138,43,226)
  brown = 0xA52A2A,                    // rgb(165,42,42)
  burly_wood = 0xDEB887,           ...
```

[↑ Back to docs](color_h_docs.md)

### `buf`

```
      size_t index = 0;
      buffer[index++] = static_cast<Char>('\x1b');
      buffer[index++] = static_cast<Char>('[');
```

[↑ Back to docs](color_h_docs.md)

### `buffer`

```
      size_t index = 0;
      buffer[index++] = static_cast<Char>('\x1b');
      buffer[index++] = static_cast<Char>('[');
```

[↑ Back to docs](color_h_docs.md)

### `buffered_context`

```
void vformat_to(buffer<Char>& buf, text_style ts, basic_string_view<Char> fmt,
                basic_format_args<buffered_context<Char>> args) {
  if ...
```

[↑ Back to docs](color_h_docs.md)

### `burly_wood`

```
  brown = 0xA52A2A,                    // rgb(165,42,42)
  burly_wood = 0xDEB887,               // rgb(222,184,135)
  cadet_blue = 0x5F9EA0,          ...
```

[↑ Back to docs](color_h_docs.md)

### `but`

```
//
// Copyright (c) 2018 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](color_h_docs.md)


## C

### `Char`

```

template <typename Char> struct ansi_color_escape {
  FMT_CONSTEXPR ansi_color_escape(color_type text_color,
```

[↑ Back to docs](color_h_docs.md)

### `Consider`

```
  //
  // We do that check by adding the styles. Consider what adding does to each
  // possible pair of discriminators:
```

[↑ Back to docs](color_h_docs.md)

### `Copyright`

```
//
// Copyright (c) 2018 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](color_h_docs.md)

### `Creates`

```

/// Creates a text style from the foreground (text) color.
FMT_CONSTEXPR inline auto fg(detail::color_type foreground) noexcept
```

[↑ Back to docs](color_h_docs.md)

### `cadet_blue`

```
  burly_wood = 0xDEB887,               // rgb(222,184,135)
  cadet_blue = 0x5F9EA0,               // rgb(95,158,160)
  chartreuse = 0x7FFF00,         ...
```

[↑ Back to docs](color_h_docs.md)

### `can`

```
  //
  // This test can be applied to both colors simultaneously.

```

[↑ Back to docs](color_h_docs.md)

### `carry`

```
  //
  // We must take into account the possible carry bit from the bits
  // before the discriminator. The only potentially problematic case is
```

[↑ Back to docs](color_h_docs.md)

### `case`

```
  //    11 + 11 = 110 (!!)
  // In the last two cases, the ones we want to catch, the third bit——the
  // overflow bit——is set. Bingo.
```

[↑ Back to docs](color_h_docs.md)

### `cases`

```
  //    11 + 11 = 110 (!!)
  // In the last two cases, the ones we want to catch, the third bit——the
  // overflow bit——is set. Bingo.
```

[↑ Back to docs](color_h_docs.md)

### `catch`

```
  //    11 + 11 = 110 (!!)
  // In the last two cases, the ones we want to catch, the third bit——the
  // overflow bit——is set. Bingo.
```

[↑ Back to docs](color_h_docs.md)

### `char`

```
  cadet_blue = 0x5F9EA0,               // rgb(95,158,160)
  chartreuse = 0x7FFF00,               // rgb(127,255,0)
  chocolate = 0xD2691E,            ...
```

[↑ Back to docs](color_h_docs.md)

### `chartreuse`

```
  cadet_blue = 0x5F9EA0,               // rgb(95,158,160)
  chartreuse = 0x7FFF00,               // rgb(127,255,0)
  chocolate = 0xD2691E,            ...
```

[↑ Back to docs](color_h_docs.md)

### `check`

```
  //
  // We do that check by adding the styles. Consider what adding does to each
  // possible pair of discriminators:
```

[↑ Back to docs](color_h_docs.md)

### `chocolate`

```
  chartreuse = 0x7FFF00,               // rgb(127,255,0)
  chocolate = 0xD2691E,                // rgb(210,105,30)
  coral = 0xFF7F50,                ...
```

[↑ Back to docs](color_h_docs.md)

### `class`

```

enum class color : uint32_t {
  alice_blue = 0xF0F8FF,               // rgb(240,248,255)
```

[↑ Back to docs](color_h_docs.md)

### `code`

```
                                  const char* esc) noexcept {
    // If we have a terminal color, we need to output another escape code
    // sequenc...
```

[↑ Back to docs](color_h_docs.md)

### `codes`

```
      uint32_t value = text_color.value();
      // Background ASCII codes are the same as the foreground ones but with
      // 10 more.
```

[↑ Back to docs](color_h_docs.md)

### `color`

```
// Formatting library for C++ - color support
//
```

[↑ Back to docs](color_h_docs.md)

### `color_type`

```
// see text_style for the bit-packing scheme.
struct color_type {
  constexpr color_type() noexcept = default;
```

[↑ Back to docs](color_h_docs.md)

### `colors`

```

// rgb is a struct for red, green and blue colors.
// Using the name "rgb" makes some editors show the color in a tooltip.
```

[↑ Back to docs](color_h_docs.md)

### `conceal`

```
  reverse = 1 << 5,
  conceal = 1 << 6,
  strikethrough = 1 << 7,
```

[↑ Back to docs](color_h_docs.md)

### `consisting`

```

/// A text style consisting of foreground and background colors and emphasis.
class text_style {
```

[↑ Back to docs](color_h_docs.md)

### `const`

```
struct rgb {
  constexpr rgb() : r(0), g(0), b(0) {}
  constexpr rgb(uint8_t r_, uint8_t g_, uint8_t b_) : r(r_), g(g_), b(b_) {}
```

[↑ Back to docs](color_h_docs.md)

### `constexpr`

```
struct rgb {
  constexpr rgb() : r(0), g(0), b(0) {}
  constexpr rgb(uint8_t r_, uint8_t g_, uint8_t b_) : r(r_), g(g_), b(b_) {}
```

[↑ Back to docs](color_h_docs.md)

### `continue`

```
    for (size_t i = 0; i < num_emphases; ++i) {
      if (!em_codes[i]) continue;
      buffer[index++] = static_cast<Char>('\x1b');
```

[↑ Back to docs](color_h_docs.md)

### `contributors`

```
//
// Copyright (c) 2018 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](color_h_docs.md)

### `copy`

```
      auto emphasis = detail::make_emphasis<Char>(ts.get_emphasis());
      out = detail::copy<Char>(emphasis.begin(), emphasis.end(), out);
    }
```

[↑ Back to docs](color_h_docs.md)

### `coral`

```
  chocolate = 0xD2691E,                // rgb(210,105,30)
  coral = 0xFF7F50,                    // rgb(255,127,80)
  cornflower_blue = 0x6495ED,     ...
```

[↑ Back to docs](color_h_docs.md)

### `cornflower_blue`

```
  coral = 0xFF7F50,                    // rgb(255,127,80)
  cornflower_blue = 0x6495ED,          // rgb(100,149,237)
  cornsilk = 0xFFF8DC,           ...
```

[↑ Back to docs](color_h_docs.md)

### `cornsilk`

```
  cornflower_blue = 0x6495ED,          // rgb(100,149,237)
  cornsilk = 0xFFF8DC,                 // rgb(255,248,220)
  crimson = 0xDC143C,           ...
```

[↑ Back to docs](color_h_docs.md)

### `crimson`

```
  cornsilk = 0xFFF8DC,                 // rgb(255,248,220)
  crimson = 0xDC143C,                  // rgb(220,20,60)
  cyan = 0x00FFFF,                ...
```

[↑ Back to docs](color_h_docs.md)

### `ctx`

```
  template <typename FormatContext>
  auto format(const detail::styled_arg<T>& arg, FormatContext& ctx) const
      -> decltype(ctx.out()) {
```

[↑ Back to docs](color_h_docs.md)

### `cyan`

```
  crimson = 0xDC143C,                  // rgb(220,20,60)
  cyan = 0x00FFFF,                     // rgb(0,255,255)
  dark_blue = 0x00008B,             ...
```

[↑ Back to docs](color_h_docs.md)


## D

### `dark_blue`

```
  cyan = 0x00FFFF,                     // rgb(0,255,255)
  dark_blue = 0x00008B,                // rgb(0,0,139)
  dark_cyan = 0x008B8B,               ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_cyan`

```
  dark_blue = 0x00008B,                // rgb(0,0,139)
  dark_cyan = 0x008B8B,                // rgb(0,139,139)
  dark_golden_rod = 0xB8860B,         ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_golden_rod`

```
  dark_cyan = 0x008B8B,                // rgb(0,139,139)
  dark_golden_rod = 0xB8860B,          // rgb(184,134,11)
  dark_gray = 0xA9A9A9,            ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_gray`

```
  dark_golden_rod = 0xB8860B,          // rgb(184,134,11)
  dark_gray = 0xA9A9A9,                // rgb(169,169,169)
  dark_green = 0x006400,         ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_green`

```
  dark_gray = 0xA9A9A9,                // rgb(169,169,169)
  dark_green = 0x006400,               // rgb(0,100,0)
  dark_khaki = 0xBDB76B,            ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_khaki`

```
  dark_green = 0x006400,               // rgb(0,100,0)
  dark_khaki = 0xBDB76B,               // rgb(189,183,107)
  dark_magenta = 0x8B008B,          ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_magenta`

```
  dark_khaki = 0xBDB76B,               // rgb(189,183,107)
  dark_magenta = 0x8B008B,             // rgb(139,0,139)
  dark_olive_green = 0x556B2F,    ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_olive_green`

```
  dark_magenta = 0x8B008B,             // rgb(139,0,139)
  dark_olive_green = 0x556B2F,         // rgb(85,107,47)
  dark_orange = 0xFF8C00,           ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_orange`

```
  dark_olive_green = 0x556B2F,         // rgb(85,107,47)
  dark_orange = 0xFF8C00,              // rgb(255,140,0)
  dark_orchid = 0x9932CC,           ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_orchid`

```
  dark_orange = 0xFF8C00,              // rgb(255,140,0)
  dark_orchid = 0x9932CC,              // rgb(153,50,204)
  dark_red = 0x8B0000,             ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_red`

```
  dark_orchid = 0x9932CC,              // rgb(153,50,204)
  dark_red = 0x8B0000,                 // rgb(139,0,0)
  dark_salmon = 0xE9967A,            ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_salmon`

```
  dark_red = 0x8B0000,                 // rgb(139,0,0)
  dark_salmon = 0xE9967A,              // rgb(233,150,122)
  dark_sea_green = 0x8FBC8F,        ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_sea_green`

```
  dark_salmon = 0xE9967A,              // rgb(233,150,122)
  dark_sea_green = 0x8FBC8F,           // rgb(143,188,143)
  dark_slate_blue = 0x483D8B,   ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_slate_blue`

```
  dark_sea_green = 0x8FBC8F,           // rgb(143,188,143)
  dark_slate_blue = 0x483D8B,          // rgb(72,61,139)
  dark_slate_gray = 0x2F4F4F,     ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_slate_gray`

```
  dark_slate_blue = 0x483D8B,          // rgb(72,61,139)
  dark_slate_gray = 0x2F4F4F,          // rgb(47,79,79)
  dark_turquoise = 0x00CED1,         ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_turquoise`

```
  dark_slate_gray = 0x2F4F4F,          // rgb(47,79,79)
  dark_turquoise = 0x00CED1,           // rgb(0,206,209)
  dark_violet = 0x9400D3,            ...
```

[↑ Back to docs](color_h_docs.md)

### `dark_violet`

```
  dark_turquoise = 0x00CED1,           // rgb(0,206,209)
  dark_violet = 0x9400D3,              // rgb(148,0,211)
  deep_pink = 0xFF1493,             ...
```

[↑ Back to docs](color_h_docs.md)

### `decltype`

```
  auto format(const detail::styled_arg<T>& arg, FormatContext& ctx) const
      -> decltype(ctx.out()) {
    const auto& ts = arg.style;
```

[↑ Back to docs](color_h_docs.md)

### `deep_pink`

```
  dark_violet = 0x9400D3,              // rgb(148,0,211)
  deep_pink = 0xFF1493,                // rgb(255,20,147)
  deep_sky_blue = 0x00BFFF,        ...
```

[↑ Back to docs](color_h_docs.md)

### `deep_sky_blue`

```
  deep_pink = 0xFF1493,                // rgb(255,20,147)
  deep_sky_blue = 0x00BFFF,            // rgb(0,191,255)
  dim_gray = 0x696969,             ...
```

[↑ Back to docs](color_h_docs.md)

### `default`

```
struct color_type {
  constexpr color_type() noexcept = default;
  constexpr color_type(color rgb_color) noexcept
```

[↑ Back to docs](color_h_docs.md)

### `define`

```
#ifndef FMT_COLOR_H_
#define FMT_COLOR_H_

```

[↑ Back to docs](color_h_docs.md)

### `delimiter`

```
  static FMT_CONSTEXPR void to_esc(uint8_t c, Char* out,
                                   char delimiter) noexcept {
    out[0] = static_cast<Char>(...
```

[↑ Back to docs](color_h_docs.md)

### `detail`

```

namespace detail {

```

[↑ Back to docs](color_h_docs.md)

### `dim_gray`

```
  deep_sky_blue = 0x00BFFF,            // rgb(0,191,255)
  dim_gray = 0x696969,                 // rgb(105,105,105)
  dodger_blue = 0x1E90FF,         ...
```

[↑ Back to docs](color_h_docs.md)

### `discriminator`

```
  // ├──┤
  // │24│─┬── discriminator for the above value. 00 if unset, 01 if it's
  // │25│─┘   an RGB color, or 11 if it's a terminal color (10 is u...
```

[↑ Back to docs](color_h_docs.md)

### `discriminators`

```
  // We do that check by adding the styles. Consider what adding does to each
  // possible pair of discriminators:
  //    00 + 00 = 000
```

[↑ Back to docs](color_h_docs.md)

### `dodger_blue`

```
  dim_gray = 0x696969,                 // rgb(105,105,105)
  dodger_blue = 0x1E90FF,              // rgb(30,144,255)
  fire_brick = 0xB22222,         ...
```

[↑ Back to docs](color_h_docs.md)

### `does`

```
  //
  // We do that check by adding the styles. Consider what adding does to each
  // possible pair of discriminators:
```

[↑ Back to docs](color_h_docs.md)


## E

### `Elapsed`

```
 *     fmt::print(fmt::emphasis::bold | fg(fmt::color::red),
 *                "Elapsed time: {0:.2f} seconds", 1.23);
 */
```

[↑ Back to docs](color_h_docs.md)

### `Example`

```
 *
 * **Example**:
 *
```

[↑ Back to docs](color_h_docs.md)

### `each`

```
  papaya_whip = 0xFFEFD5,              // rgb(255,239,213)
  peach_puff = 0xFFDAB9,               // rgb(255,218,185)
  peru = 0xCD853F,              ...
```

[↑ Back to docs](color_h_docs.md)

### `editors`

```
// rgb is a struct for red, green and blue colors.
// Using the name "rgb" makes some editors show the color in a tooltip.
struct rgb {
```

[↑ Back to docs](color_h_docs.md)

### `efficient`

```
  // └──┘
  // The overflow bits are there to make operator|= efficient.
  // When ORing, we must throw if, for either the foreground or background,
```

[↑ Back to docs](color_h_docs.md)

### `either`

```
  // The overflow bits are there to make operator|= efficient.
  // When ORing, we must throw if, for either the foreground or background,
  // one st...
```

[↑ Back to docs](color_h_docs.md)

### `em_codes`

```
  FMT_CONSTEXPR ansi_color_escape(emphasis em) noexcept {
    uint8_t em_codes[num_emphases] = {};
    if (has_emphasis(em, emphasis::bold)) em_codes[...
```

[↑ Back to docs](color_h_docs.md)

### `emphases`

```
  // │54│─┐
  // │..│ ├── emphases
  // │61│─┘
```

[↑ Back to docs](color_h_docs.md)

### `emphasis`

```

enum class emphasis : uint8_t {
  bold = 1,
```

[↑ Back to docs](color_h_docs.md)

### `end`

```
  khaki = 0xF0E68C,                    // rgb(240,230,140)
  lavender = 0xE6E6FA,                 // rgb(230,230,250)
  lavender_blush = 0xFFF0F5,    ...
```

[↑ Back to docs](color_h_docs.md)

### `endif`

```

#endif  // FMT_COLOR_H_

```

[↑ Back to docs](color_h_docs.md)

### `enum`

```

enum class color : uint32_t {
  alice_blue = 0xF0F8FF,               // rgb(240,248,255)
```

[↑ Back to docs](color_h_docs.md)

### `esc`

```

template <typename Char> struct ansi_color_escape {
  FMT_CONSTEXPR ansi_color_escape(color_type text_color,
```

[↑ Back to docs](color_h_docs.md)

### `escape`

```

template <typename Char> struct ansi_color_escape {
  FMT_CONSTEXPR ansi_color_escape(color_type text_color,
```

[↑ Back to docs](color_h_docs.md)


## F

### `FILE`

```

inline void vprint(FILE* f, text_style ts, string_view fmt, format_args args) {
  auto buf = memory_buffer();
```

[↑ Back to docs](color_h_docs.md)

### `FMT_ASSERT`

```
  FMT_CONSTEXPR auto get_foreground() const noexcept -> detail::color_type {
    FMT_ASSERT(has_foreground(), "no foreground specified for this style"...
```

[↑ Back to docs](color_h_docs.md)

### `FMT_BEGIN_EXPORT`

```
FMT_BEGIN_NAMESPACE
FMT_BEGIN_EXPORT

```

[↑ Back to docs](color_h_docs.md)

### `FMT_BEGIN_NAMESPACE`

```

FMT_BEGIN_NAMESPACE
FMT_BEGIN_EXPORT
```

[↑ Back to docs](color_h_docs.md)

### `FMT_COLOR_H_`

```

#ifndef FMT_COLOR_H_
#define FMT_COLOR_H_
```

[↑ Back to docs](color_h_docs.md)

### `FMT_CONSTEXPR`

```
 public:
  FMT_CONSTEXPR text_style(emphasis em = emphasis()) noexcept
      : style_(static_cast<uint64_t>(em) << 54) {}
```

[↑ Back to docs](color_h_docs.md)

### `FMT_CONSTEXPR20`

```
  FMT_CONSTEXPR auto begin() const noexcept -> const Char* { return buffer; }
  FMT_CONSTEXPR20 auto end() const noexcept -> const Char* {
    return ...
```

[↑ Back to docs](color_h_docs.md)

### `FMT_ENABLE_IF`

```
template <typename OutputIt,
          FMT_ENABLE_IF(detail::is_output_iterator<OutputIt, char>::value)>
auto vformat_to(OutputIt out, text_style ts, ...
```

[↑ Back to docs](color_h_docs.md)

### `FMT_END_EXPORT`

```

FMT_END_EXPORT
FMT_END_NAMESPACE
```

[↑ Back to docs](color_h_docs.md)

### `FMT_END_NAMESPACE`

```
FMT_END_EXPORT
FMT_END_NAMESPACE

```

[↑ Back to docs](color_h_docs.md)

### `FMT_STRING`

```
  detail::vformat_to(buf, ts, fmt, args);
  print(f, FMT_STRING("{}"), string_view(buf.begin(), buf.size()));
}
```

[↑ Back to docs](color_h_docs.md)

### `For`

```
// Formatting library for C++ - color support
//
```

[↑ Back to docs](color_h_docs.md)

### `FormatContext`

```
struct formatter<detail::styled_arg<T>, Char> : formatter<T, Char> {
  template <typename FormatContext>
  auto format(const detail::styled_arg<T>& ar...
```

[↑ Back to docs](color_h_docs.md)

### `Formats`

```
/**
 * Formats a string and prints it to the specified file stream using ANSI
 * escape sequences to specify text formatting.
```

[↑ Back to docs](color_h_docs.md)

### `Formatting`

```
// Formatting library for C++ - color support
//
```

[↑ Back to docs](color_h_docs.md)

### `faint`

```
  bold = 1,
  faint = 1 << 1,
  italic = 1 << 2,
```

[↑ Back to docs](color_h_docs.md)

### `false`

```

    bool has_style = false;
    if (ts.has_emphasis()) {
```

[↑ Back to docs](color_h_docs.md)

### `file`

```
/**
 * Formats a string and prints it to the specified file stream using ANSI
 * escape sequences to specify text formatting.
```

[↑ Back to docs](color_h_docs.md)

### `fire_brick`

```
  dodger_blue = 0x1E90FF,              // rgb(30,144,255)
  fire_brick = 0xB22222,               // rgb(178,34,34)
  floral_white = 0xFFFAF0,         ...
```

[↑ Back to docs](color_h_docs.md)

### `floral_white`

```
  fire_brick = 0xB22222,               // rgb(178,34,34)
  floral_white = 0xFFFAF0,             // rgb(255,250,240)
  forest_green = 0x228B22,        ...
```

[↑ Back to docs](color_h_docs.md)

### `fmt`

```
//
// Copyright (c) 2018 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](color_h_docs.md)

### `follows`

```
class text_style {
  // The information is packed as follows:
  // ┌──┐
```

[↑ Back to docs](color_h_docs.md)

### `for`

```
// Formatting library for C++ - color support
//
```

[↑ Back to docs](color_h_docs.md)

### `foreground`

```

/// A text style consisting of foreground and background colors and emphasis.
class text_style {
```

[↑ Back to docs](color_h_docs.md)

### `forest_green`

```
  floral_white = 0xFFFAF0,             // rgb(255,250,240)
  forest_green = 0x228B22,             // rgb(34,139,34)
  fuchsia = 0xFF00FF,             ...
```

[↑ Back to docs](color_h_docs.md)

### `format`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](color_h_docs.md)

### `format_args`

```
void vformat_to(buffer<Char>& buf, text_style ts, basic_string_view<Char> fmt,
                basic_format_args<buffered_context<Char>> args) {
  if ...
```

[↑ Back to docs](color_h_docs.md)

### `format_string`

```
template <typename... T>
void print(FILE* f, text_style ts, format_string<T...> fmt, T&&... args) {
  vprint(f, ts, fmt.str, vargs<T...>{{args...}});
```

[↑ Back to docs](color_h_docs.md)

### `format_to`

```
template <typename Char>
void vformat_to(buffer<Char>& buf, text_style ts, basic_string_view<Char> fmt,
                basic_format_args<buffered_con...
```

[↑ Back to docs](color_h_docs.md)

### `formatted`

```
/**
 * Returns an argument that will be formatted using ANSI escape sequences,
 * to be used in a formatting function.
```

[↑ Back to docs](color_h_docs.md)

### `formatter`

```
template <typename T, typename Char>
struct formatter<detail::styled_arg<T>, Char> : formatter<T, Char> {
  template <typename FormatContext>
```

[↑ Back to docs](color_h_docs.md)

### `formatting`

```
 * Formats a string and prints it to the specified file stream using ANSI
 * escape sequences to specify text formatting.
 *
```

[↑ Back to docs](color_h_docs.md)

### `forward`

```
void print(text_style ts, format_string<T...> fmt, T&&... args) {
  return print(stdout, ts, fmt, std::forward<T>(args)...);
}
```

[↑ Back to docs](color_h_docs.md)

### `friend`

```

  friend FMT_CONSTEXPR auto operator|(text_style lhs, text_style rhs)
      -> text_style {
```

[↑ Back to docs](color_h_docs.md)

### `from`

```
  //
  // We must take into account the possible carry bit from the bits
  // before the discriminator. The only potentially problematic case is
```

[↑ Back to docs](color_h_docs.md)

### `fuchsia`

```
  forest_green = 0x228B22,             // rgb(34,139,34)
  fuchsia = 0xFF00FF,                  // rgb(255,0,255)
  gainsboro = 0xDCDCDC,             ...
```

[↑ Back to docs](color_h_docs.md)

### `function`

```
 * Returns an argument that will be formatted using ANSI escape sequences,
 * to be used in a formatting function.
 *
```

[↑ Back to docs](color_h_docs.md)


## G

### `gainsboro`

```
  fuchsia = 0xFF00FF,                  // rgb(255,0,255)
  gainsboro = 0xDCDCDC,                // rgb(220,220,220)
  ghost_white = 0xF8F8FF,         ...
```

[↑ Back to docs](color_h_docs.md)

### `get_background`

```
  }
  FMT_CONSTEXPR auto get_background() const noexcept -> detail::color_type {
    FMT_ASSERT(has_background(), "no background specified for this st...
```

[↑ Back to docs](color_h_docs.md)

### `get_buffer`

```
    -> OutputIt {
  auto&& buf = detail::get_buffer<char>(out);
  detail::vformat_to(buf, ts, fmt, args);
```

[↑ Back to docs](color_h_docs.md)

### `get_emphasis`

```
  }
  FMT_CONSTEXPR auto get_emphasis() const noexcept -> emphasis {
    FMT_ASSERT(has_emphasis(), "no emphasis specified for this style");
```

[↑ Back to docs](color_h_docs.md)

### `get_foreground`

```
  }
  FMT_CONSTEXPR auto get_foreground() const noexcept -> detail::color_type {
    FMT_ASSERT(has_foreground(), "no foreground specified for this st...
```

[↑ Back to docs](color_h_docs.md)

### `get_iterator`

```
  detail::vformat_to(buf, ts, fmt, args);
  return detail::get_iterator(buf, out);
}
```

[↑ Back to docs](color_h_docs.md)

### `ghost_white`

```
  gainsboro = 0xDCDCDC,                // rgb(220,220,220)
  ghost_white = 0xF8F8FF,              // rgb(248,248,255)
  gold = 0xFFD700,              ...
```

[↑ Back to docs](color_h_docs.md)

### `given`

```

/// Formats a string with the given text_style and writes the output to `out`.
template <typename OutputIt,
```

[↑ Back to docs](color_h_docs.md)

### `gold`

```
  dark_cyan = 0x008B8B,                // rgb(0,139,139)
  dark_golden_rod = 0xB8860B,          // rgb(184,134,11)
  dark_gray = 0xA9A9A9,            ...
```

[↑ Back to docs](color_h_docs.md)

### `golden_rod`

```
  dark_cyan = 0x008B8B,                // rgb(0,139,139)
  dark_golden_rod = 0xB8860B,          // rgb(184,134,11)
  dark_gray = 0xA9A9A9,            ...
```

[↑ Back to docs](color_h_docs.md)

### `good`

```
  // before the discriminator. The only potentially problematic case is
  // 11 + 00 = 011 (a carry bit would make it 100, not good!), but a carry
  /...
```

[↑ Back to docs](color_h_docs.md)

### `gray`

```
  dark_golden_rod = 0xB8860B,          // rgb(184,134,11)
  dark_gray = 0xA9A9A9,                // rgb(169,169,169)
  dark_green = 0x006400,         ...
```

[↑ Back to docs](color_h_docs.md)

### `green`

```
  dark_gray = 0xA9A9A9,                // rgb(169,169,169)
  dark_green = 0x006400,               // rgb(0,100,0)
  dark_khaki = 0xBDB76B,            ...
```

[↑ Back to docs](color_h_docs.md)

### `green_yellow`

```
  green = 0x008000,                    // rgb(0,128,0)
  green_yellow = 0xADFF2F,             // rgb(173,255,47)
  honey_dew = 0xF0FFF0,              ...
```

[↑ Back to docs](color_h_docs.md)


## H

### `has_background`

```
  }
  FMT_CONSTEXPR auto has_background() const noexcept -> bool {
    return (style_ & (1ULL << 51)) != 0;
```

[↑ Back to docs](color_h_docs.md)

### `has_emphasis`

```
  }
  FMT_CONSTEXPR auto has_emphasis() const noexcept -> bool {
    return (style_ >> 54) != 0;
```

[↑ Back to docs](color_h_docs.md)

### `has_foreground`

```

  FMT_CONSTEXPR auto has_foreground() const noexcept -> bool {
    return (style_ & (1 << 24)) != 0;
```

[↑ Back to docs](color_h_docs.md)

### `has_style`

```

    bool has_style = false;
    if (ts.has_emphasis()) {
```

[↑ Back to docs](color_h_docs.md)

### `have`

```
                                  const char* esc) noexcept {
    // If we have a terminal color, we need to output another escape code
    // sequenc...
```

[↑ Back to docs](color_h_docs.md)

### `hex`

```
  constexpr rgb(uint8_t r_, uint8_t g_, uint8_t b_) : r(r_), g(g_), b(b_) {}
  constexpr rgb(uint32_t hex)
      : r((hex >> 16) & 0xFF), g((hex >> 8)...
```

[↑ Back to docs](color_h_docs.md)

### `honey_dew`

```
  green_yellow = 0xADFF2F,             // rgb(173,255,47)
  honey_dew = 0xF0FFF0,                // rgb(240,255,240)
  hot_pink = 0xFF69B4,           ...
```

[↑ Back to docs](color_h_docs.md)

### `hot_pink`

```
  honey_dew = 0xF0FFF0,                // rgb(240,255,240)
  hot_pink = 0xFF69B4,                 // rgb(255,105,180)
  indian_red = 0xCD5C5C,        ...
```

[↑ Back to docs](color_h_docs.md)


## I

### `ifndef`

```

#ifndef FMT_COLOR_H_
#define FMT_COLOR_H_
```

[↑ Back to docs](color_h_docs.md)

### `impossible`

```
  // 11 + 00 = 011 (a carry bit would make it 100, not good!), but a carry
  // bit is impossible in that case, because 00 (unset color) means the
  /...
```

[↑ Back to docs](color_h_docs.md)

### `include`

```

#include "format.h"

```

[↑ Back to docs](color_h_docs.md)

### `index`

```

      size_t index = 0;
      buffer[index++] = static_cast<Char>('\x1b');
```

[↑ Back to docs](color_h_docs.md)

### `indian_red`

```
  hot_pink = 0xFF69B4,                 // rgb(255,105,180)
  indian_red = 0xCD5C5C,               // rgb(205,92,92)
  indigo = 0x4B0082,              ...
```

[↑ Back to docs](color_h_docs.md)

### `indigo`

```
  indian_red = 0xCD5C5C,               // rgb(205,92,92)
  indigo = 0x4B0082,                   // rgb(75,0,130)
  ivory = 0xFFFFF0,                  ...
```

[↑ Back to docs](color_h_docs.md)

### `information`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](color_h_docs.md)

### `inline`

```
/// Creates a text style from the foreground (text) color.
FMT_CONSTEXPR inline auto fg(detail::color_type foreground) noexcept
    -> text_style {
```

[↑ Back to docs](color_h_docs.md)

### `int`

```

enum class color : uint32_t {
  alice_blue = 0xF0F8FF,               // rgb(240,248,255)
```

[↑ Back to docs](color_h_docs.md)

### `into`

```
  //
  // We must take into account the possible carry bit from the bits
  // before the discriminator. The only potentially problematic case is
```

[↑ Back to docs](color_h_docs.md)

### `is_background`

```
    if (text_color.is_terminal_color()) {
      bool is_background = esc == string_view("\x1b[48;2;");
      uint32_t value = text_color.value();
```

[↑ Back to docs](color_h_docs.md)

### `is_output_iterator`

```
template <typename OutputIt,
          FMT_ENABLE_IF(detail::is_output_iterator<OutputIt, char>::value)>
auto vformat_to(OutputIt out, text_style ts, ...
```

[↑ Back to docs](color_h_docs.md)

### `is_terminal_color`

```

  constexpr auto is_terminal_color() const noexcept -> bool {
    return (value_ & (1 << 25)) != 0;
```

[↑ Back to docs](color_h_docs.md)

### `italic`

```
  faint = 1 << 1,
  italic = 1 << 2,
  underline = 1 << 3,
```

[↑ Back to docs](color_h_docs.md)

### `iterator`

```
template <typename OutputIt,
          FMT_ENABLE_IF(detail::is_output_iterator<OutputIt, char>::value)>
auto vformat_to(OutputIt out, text_style ts, ...
```

[↑ Back to docs](color_h_docs.md)

### `ivory`

```
  indigo = 0x4B0082,                   // rgb(75,0,130)
  ivory = 0xFFFFF0,                    // rgb(255,255,240)
  khaki = 0xF0E68C,                ...
```

[↑ Back to docs](color_h_docs.md)


## K

### `khaki`

```
  dark_green = 0x006400,               // rgb(0,100,0)
  dark_khaki = 0xBDB76B,               // rgb(189,183,107)
  dark_magenta = 0x8B008B,          ...
```

[↑ Back to docs](color_h_docs.md)


## L

### `last`

```
  //    11 + 11 = 110 (!!)
  // In the last two cases, the ones we want to catch, the third bit——the
  // overflow bit——is set. Bingo.
```

[↑ Back to docs](color_h_docs.md)

### `lavender`

```
  khaki = 0xF0E68C,                    // rgb(240,230,140)
  lavender = 0xE6E6FA,                 // rgb(230,230,250)
  lavender_blush = 0xFFF0F5,    ...
```

[↑ Back to docs](color_h_docs.md)

### `lavender_blush`

```
  lavender = 0xE6E6FA,                 // rgb(230,230,250)
  lavender_blush = 0xFFF0F5,           // rgb(255,240,245)
  lawn_green = 0x7CFC00,        ...
```

[↑ Back to docs](color_h_docs.md)

### `lawn_green`

```
  lavender_blush = 0xFFF0F5,           // rgb(255,240,245)
  lawn_green = 0x7CFC00,               // rgb(124,252,0)
  lemon_chiffon = 0xFFFACD,       ...
```

[↑ Back to docs](color_h_docs.md)

### `lemon_chiffon`

```
  lawn_green = 0x7CFC00,               // rgb(124,252,0)
  lemon_chiffon = 0xFFFACD,            // rgb(255,250,205)
  light_blue = 0xADD8E6,          ...
```

[↑ Back to docs](color_h_docs.md)

### `lhs`

```

  friend FMT_CONSTEXPR auto operator|(text_style lhs, text_style rhs)
      -> text_style {
```

[↑ Back to docs](color_h_docs.md)

### `library`

```
// Formatting library for C++ - color support
//
```

[↑ Back to docs](color_h_docs.md)

### `license`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](color_h_docs.md)

### `light_blue`

```
  lemon_chiffon = 0xFFFACD,            // rgb(255,250,205)
  light_blue = 0xADD8E6,               // rgb(173,216,230)
  light_coral = 0xF08080,       ...
```

[↑ Back to docs](color_h_docs.md)

### `light_coral`

```
  light_blue = 0xADD8E6,               // rgb(173,216,230)
  light_coral = 0xF08080,              // rgb(240,128,128)
  light_cyan = 0xE0FFFF,        ...
```

[↑ Back to docs](color_h_docs.md)

### `light_cyan`

```
  light_coral = 0xF08080,              // rgb(240,128,128)
  light_cyan = 0xE0FFFF,               // rgb(224,255,255)
  light_golden_rod_yellow = 0xFA...
```

[↑ Back to docs](color_h_docs.md)

### `light_golden_rod_yellow`

```
  light_cyan = 0xE0FFFF,               // rgb(224,255,255)
  light_golden_rod_yellow = 0xFAFAD2,  // rgb(250,250,210)
  light_gray = 0xD3D3D3,        ...
```

[↑ Back to docs](color_h_docs.md)

### `light_gray`

```
  light_golden_rod_yellow = 0xFAFAD2,  // rgb(250,250,210)
  light_gray = 0xD3D3D3,               // rgb(211,211,211)
  light_green = 0x90EE90,       ...
```

[↑ Back to docs](color_h_docs.md)

### `light_green`

```
  light_gray = 0xD3D3D3,               // rgb(211,211,211)
  light_green = 0x90EE90,              // rgb(144,238,144)
  light_pink = 0xFFB6C1,        ...
```

[↑ Back to docs](color_h_docs.md)

### `light_pink`

```
  light_green = 0x90EE90,              // rgb(144,238,144)
  light_pink = 0xFFB6C1,               // rgb(255,182,193)
  light_salmon = 0xFFA07A,      ...
```

[↑ Back to docs](color_h_docs.md)

### `light_salmon`

```
  light_pink = 0xFFB6C1,               // rgb(255,182,193)
  light_salmon = 0xFFA07A,             // rgb(255,160,122)
  light_sea_green = 0x20B2AA,   ...
```

[↑ Back to docs](color_h_docs.md)

### `light_sea_green`

```
  light_salmon = 0xFFA07A,             // rgb(255,160,122)
  light_sea_green = 0x20B2AA,          // rgb(32,178,170)
  light_sky_blue = 0x87CEFA,     ...
```

[↑ Back to docs](color_h_docs.md)

### `light_sky_blue`

```
  light_sea_green = 0x20B2AA,          // rgb(32,178,170)
  light_sky_blue = 0x87CEFA,           // rgb(135,206,250)
  light_slate_gray = 0x778899,   ...
```

[↑ Back to docs](color_h_docs.md)

### `light_slate_gray`

```
  light_sky_blue = 0x87CEFA,           // rgb(135,206,250)
  light_slate_gray = 0x778899,         // rgb(119,136,153)
  light_steel_blue = 0xB0C4DE,  ...
```

[↑ Back to docs](color_h_docs.md)

### `light_steel_blue`

```
  light_slate_gray = 0x778899,         // rgb(119,136,153)
  light_steel_blue = 0xB0C4DE,         // rgb(176,196,222)
  light_yellow = 0xFFFFE0,      ...
```

[↑ Back to docs](color_h_docs.md)

### `light_yellow`

```
  light_steel_blue = 0xB0C4DE,         // rgb(176,196,222)
  light_yellow = 0xFFFFE0,             // rgb(255,255,224)
  lime = 0x00FF00,              ...
```

[↑ Back to docs](color_h_docs.md)

### `lime`

```
  light_yellow = 0xFFFFE0,             // rgb(255,255,224)
  lime = 0x00FF00,                     // rgb(0,255,0)
  lime_green = 0x32CD32,            ...
```

[↑ Back to docs](color_h_docs.md)

### `lime_green`

```
  lime = 0x00FF00,                     // rgb(0,255,0)
  lime_green = 0x32CD32,               // rgb(50,205,50)
  linen = 0xFAF0E6,                   ...
```

[↑ Back to docs](color_h_docs.md)

### `linen`

```
  lime_green = 0x32CD32,               // rgb(50,205,50)
  linen = 0xFAF0E6,                    // rgb(250,240,230)
  magenta = 0xFF00FF,             ...
```

[↑ Back to docs](color_h_docs.md)


## M

### `magenta`

```
  dark_khaki = 0xBDB76B,               // rgb(189,183,107)
  dark_magenta = 0x8B008B,             // rgb(139,0,139)
  dark_olive_green = 0x556B2F,    ...
```

[↑ Back to docs](color_h_docs.md)

### `make`

```
// rgb is a struct for red, green and blue colors.
// Using the name "rgb" makes some editors show the color in a tooltip.
struct rgb {
```

[↑ Back to docs](color_h_docs.md)

### `make_background_color`

```
template <typename Char>
FMT_CONSTEXPR auto make_background_color(color_type background) noexcept
    -> ansi_color_escape<Char> {
```

[↑ Back to docs](color_h_docs.md)

### `make_emphasis`

```
template <typename Char>
FMT_CONSTEXPR auto make_emphasis(emphasis em) noexcept
    -> ansi_color_escape<Char> {
```

[↑ Back to docs](color_h_docs.md)

### `make_foreground_color`

```
template <typename Char>
FMT_CONSTEXPR auto make_foreground_color(color_type foreground) noexcept
    -> ansi_color_escape<Char> {
```

[↑ Back to docs](color_h_docs.md)

### `makes`

```
// rgb is a struct for red, green and blue colors.
// Using the name "rgb" makes some editors show the color in a tooltip.
struct rgb {
```

[↑ Back to docs](color_h_docs.md)

### `maroon`

```
  magenta = 0xFF00FF,                  // rgb(255,0,255)
  maroon = 0x800000,                   // rgb(128,0,0)
  medium_aquamarine = 0x66CDAA,       ...
```

[↑ Back to docs](color_h_docs.md)

### `mask`

```
  }
  static FMT_CONSTEXPR auto has_emphasis(emphasis em, emphasis mask) noexcept
      -> bool {
```

[↑ Back to docs](color_h_docs.md)

### `means`

```
  // 11 + 00 = 011 (a carry bit would make it 100, not good!), but a carry
  // bit is impossible in that case, because 00 (unset color) means the
  /...
```

[↑ Back to docs](color_h_docs.md)

### `medium_aquamarine`

```
  maroon = 0x800000,                   // rgb(128,0,0)
  medium_aquamarine = 0x66CDAA,        // rgb(102,205,170)
  medium_blue = 0x0000CD,           ...
```

[↑ Back to docs](color_h_docs.md)

### `medium_blue`

```
  medium_aquamarine = 0x66CDAA,        // rgb(102,205,170)
  medium_blue = 0x0000CD,              // rgb(0,0,205)
  medium_orchid = 0xBA55D3,         ...
```

[↑ Back to docs](color_h_docs.md)

### `medium_orchid`

```
  medium_blue = 0x0000CD,              // rgb(0,0,205)
  medium_orchid = 0xBA55D3,            // rgb(186,85,211)
  medium_purple = 0x9370DB,          ...
```

[↑ Back to docs](color_h_docs.md)

### `medium_purple`

```
  medium_orchid = 0xBA55D3,            // rgb(186,85,211)
  medium_purple = 0x9370DB,            // rgb(147,112,219)
  medium_sea_green = 0x3CB371,   ...
```

[↑ Back to docs](color_h_docs.md)

### `medium_sea_green`

```
  medium_purple = 0x9370DB,            // rgb(147,112,219)
  medium_sea_green = 0x3CB371,         // rgb(60,179,113)
  medium_slate_blue = 0x7B68EE,  ...
```

[↑ Back to docs](color_h_docs.md)

### `medium_slate_blue`

```
  medium_sea_green = 0x3CB371,         // rgb(60,179,113)
  medium_slate_blue = 0x7B68EE,        // rgb(123,104,238)
  medium_spring_green = 0x00FA9A,...
```

[↑ Back to docs](color_h_docs.md)

### `medium_spring_green`

```
  medium_slate_blue = 0x7B68EE,        // rgb(123,104,238)
  medium_spring_green = 0x00FA9A,      // rgb(0,250,154)
  medium_turquoise = 0x48D1CC,    ...
```

[↑ Back to docs](color_h_docs.md)

### `medium_turquoise`

```
  medium_spring_green = 0x00FA9A,      // rgb(0,250,154)
  medium_turquoise = 0x48D1CC,         // rgb(72,209,204)
  medium_violet_red = 0xC71585,    ...
```

[↑ Back to docs](color_h_docs.md)

### `medium_violet_red`

```
  medium_turquoise = 0x48D1CC,         // rgb(72,209,204)
  medium_violet_red = 0xC71585,        // rgb(199,21,133)
  midnight_blue = 0x191970,       ...
```

[↑ Back to docs](color_h_docs.md)

### `memory_buffer`

```
inline void vprint(FILE* f, text_style ts, string_view fmt, format_args args) {
  auto buf = memory_buffer();
  detail::vformat_to(buf, ts, fmt, args)...
```

[↑ Back to docs](color_h_docs.md)

### `message`

```
 * #include <fmt/color.h>
 * std::string message = fmt::format(fmt::emphasis::bold | fg(fmt::color::red),
 *                                   "The an...
```

[↑ Back to docs](color_h_docs.md)

### `midnight_blue`

```
  medium_violet_red = 0xC71585,        // rgb(199,21,133)
  midnight_blue = 0x191970,            // rgb(25,25,112)
  mint_cream = 0xF5FFFA,           ...
```

[↑ Back to docs](color_h_docs.md)

### `mint_cream`

```
  midnight_blue = 0x191970,            // rgb(25,25,112)
  mint_cream = 0xF5FFFA,               // rgb(245,255,250)
  misty_rose = 0xFFE4E1,          ...
```

[↑ Back to docs](color_h_docs.md)

### `misty_rose`

```
  mint_cream = 0xF5FFFA,               // rgb(245,255,250)
  misty_rose = 0xFFE4E1,               // rgb(255,228,225)
  moccasin = 0xFFE4B5,          ...
```

[↑ Back to docs](color_h_docs.md)

### `moccasin`

```
  misty_rose = 0xFFE4E1,               // rgb(255,228,225)
  moccasin = 0xFFE4B5,                 // rgb(255,228,181)
  navajo_white = 0xFFDEAD,      ...
```

[↑ Back to docs](color_h_docs.md)

### `more`

```
      // Background ASCII codes are the same as the foreground ones but with
      // 10 more.
      if (is_background) value += 10u;
```

[↑ Back to docs](color_h_docs.md)

### `must`

```
  // The overflow bits are there to make operator|= efficient.
  // When ORing, we must throw if, for either the foreground or background,
  // one st...
```

[↑ Back to docs](color_h_docs.md)


## N

### `name`

```
// rgb is a struct for red, green and blue colors.
// Using the name "rgb" makes some editors show the color in a tooltip.
struct rgb {
```

[↑ Back to docs](color_h_docs.md)

### `namespace`

```

namespace detail {

```

[↑ Back to docs](color_h_docs.md)

### `navajo_white`

```
  moccasin = 0xFFE4B5,                 // rgb(255,228,181)
  navajo_white = 0xFFDEAD,             // rgb(255,222,173)
  navy = 0x000080,              ...
```

[↑ Back to docs](color_h_docs.md)

### `navy`

```
  navajo_white = 0xFFDEAD,             // rgb(255,222,173)
  navy = 0x000080,                     // rgb(0,0,128)
  old_lace = 0xFDF5E6,              ...
```

[↑ Back to docs](color_h_docs.md)

### `need`

```
                                  const char* esc) noexcept {
    // If we have a terminal color, we need to output another escape code
    // sequenc...
```

[↑ Back to docs](color_h_docs.md)

### `noexcept`

```
struct color_type {
  constexpr color_type() noexcept = default;
  constexpr color_type(color rgb_color) noexcept
```

[↑ Back to docs](color_h_docs.md)

### `not`

```
  // before the discriminator. The only potentially problematic case is
  // 11 + 00 = 011 (a carry bit would make it 100, not good!), but a carry
  /...
```

[↑ Back to docs](color_h_docs.md)

### `num_emphases`

```
  FMT_CONSTEXPR ansi_color_escape(emphasis em) noexcept {
    uint8_t em_codes[num_emphases] = {};
    if (has_emphasis(em, emphasis::bold)) em_codes[...
```

[↑ Back to docs](color_h_docs.md)


## O

### `ORing`

```
  // The overflow bits are there to make operator|= efficient.
  // When ORing, we must throw if, for either the foreground or background,
  // one st...
```

[↑ Back to docs](color_h_docs.md)

### `OutputIt`

```
/// Formats a string with the given text_style and writes the output to `out`.
template <typename OutputIt,
          FMT_ENABLE_IF(detail::is_output_...
```

[↑ Back to docs](color_h_docs.md)

### `old_lace`

```
  navy = 0x000080,                     // rgb(0,0,128)
  old_lace = 0xFDF5E6,                 // rgb(253,245,230)
  olive = 0x808000,                 ...
```

[↑ Back to docs](color_h_docs.md)

### `olive`

```
  dark_magenta = 0x8B008B,             // rgb(139,0,139)
  dark_olive_green = 0x556B2F,         // rgb(85,107,47)
  dark_orange = 0xFF8C00,           ...
```

[↑ Back to docs](color_h_docs.md)

### `olive_drab`

```
  olive = 0x808000,                    // rgb(128,128,0)
  olive_drab = 0x6B8E23,               // rgb(107,142,35)
  orange = 0xFFA500,               ...
```

[↑ Back to docs](color_h_docs.md)

### `one`

```
  green_yellow = 0xADFF2F,             // rgb(173,255,47)
  honey_dew = 0xF0FFF0,                // rgb(240,255,240)
  hot_pink = 0xFF69B4,           ...
```

[↑ Back to docs](color_h_docs.md)

### `ones`

```
  //    11 + 11 = 110 (!!)
  // In the last two cases, the ones we want to catch, the third bit——the
  // overflow bit——is set. Bingo.
```

[↑ Back to docs](color_h_docs.md)

### `only`

```
  // We must take into account the possible carry bit from the bits
  // before the discriminator. The only potentially problematic case is
  // 11 + ...
```

[↑ Back to docs](color_h_docs.md)

### `operator`

```
  // └──┘
  // The overflow bits are there to make operator|= efficient.
  // When ORing, we must throw if, for either the foreground or background,
```

[↑ Back to docs](color_h_docs.md)

### `orange`

```
  dark_olive_green = 0x556B2F,         // rgb(85,107,47)
  dark_orange = 0xFF8C00,              // rgb(255,140,0)
  dark_orchid = 0x9932CC,           ...
```

[↑ Back to docs](color_h_docs.md)

### `orange_red`

```
  orange = 0xFFA500,                   // rgb(255,165,0)
  orange_red = 0xFF4500,               // rgb(255,69,0)
  orchid = 0xDA70D6,                 ...
```

[↑ Back to docs](color_h_docs.md)

### `orchid`

```
  dark_orange = 0xFF8C00,              // rgb(255,140,0)
  dark_orchid = 0x9932CC,              // rgb(153,50,204)
  dark_red = 0x8B0000,             ...
```

[↑ Back to docs](color_h_docs.md)

### `other`

```
  // When ORing, we must throw if, for either the foreground or background,
  // one style specifies a terminal color and the other specifies any colo...
```

[↑ Back to docs](color_h_docs.md)

### `out`

```
                                  const char* esc) noexcept {
    // If we have a terminal color, we need to output another escape code
    // sequenc...
```

[↑ Back to docs](color_h_docs.md)

### `output`

```
                                  const char* esc) noexcept {
    // If we have a terminal color, we need to output another escape code
    // sequenc...
```

[↑ Back to docs](color_h_docs.md)

### `overflow`

```
  // ├──┤
  // │26│──── overflow bit, always zero (see below)
  // ├──┤
```

[↑ Back to docs](color_h_docs.md)


## P

### `packed`

```

// A bit-packed variant of an RGB color, a terminal color, or unset color.
// see text_style for the bit-packing scheme.
```

[↑ Back to docs](color_h_docs.md)

### `packing`

```
// A bit-packed variant of an RGB color, a terminal color, or unset color.
// see text_style for the bit-packing scheme.
struct color_type {
```

[↑ Back to docs](color_h_docs.md)

### `pair`

```
  // We do that check by adding the styles. Consider what adding does to each
  // possible pair of discriminators:
  //    00 + 00 = 000
```

[↑ Back to docs](color_h_docs.md)

### `pale_golden_rod`

```
  orchid = 0xDA70D6,                   // rgb(218,112,214)
  pale_golden_rod = 0xEEE8AA,          // rgb(238,232,170)
  pale_green = 0x98FB98,        ...
```

[↑ Back to docs](color_h_docs.md)

### `pale_green`

```
  pale_golden_rod = 0xEEE8AA,          // rgb(238,232,170)
  pale_green = 0x98FB98,               // rgb(152,251,152)
  pale_turquoise = 0xAFEEEE,    ...
```

[↑ Back to docs](color_h_docs.md)

### `pale_turquoise`

```
  pale_green = 0x98FB98,               // rgb(152,251,152)
  pale_turquoise = 0xAFEEEE,           // rgb(175,238,238)
  pale_violet_red = 0xDB7093,   ...
```

[↑ Back to docs](color_h_docs.md)

### `pale_violet_red`

```
  pale_turquoise = 0xAFEEEE,           // rgb(175,238,238)
  pale_violet_red = 0xDB7093,          // rgb(219,112,147)
  papaya_whip = 0xFFEFD5,       ...
```

[↑ Back to docs](color_h_docs.md)

### `papaya_whip`

```
  pale_violet_red = 0xDB7093,          // rgb(219,112,147)
  papaya_whip = 0xFFEFD5,              // rgb(255,239,213)
  peach_puff = 0xFFDAB9,        ...
```

[↑ Back to docs](color_h_docs.md)

### `past`

```
 * Formats arguments with the given text style, writes the result to the output
 * iterator `out` and returns the iterator past the end of the output ...
```

[↑ Back to docs](color_h_docs.md)

### `peach_puff`

```
  papaya_whip = 0xFFEFD5,              // rgb(255,239,213)
  peach_puff = 0xFFDAB9,               // rgb(255,218,185)
  peru = 0xCD853F,              ...
```

[↑ Back to docs](color_h_docs.md)

### `peru`

```
  peach_puff = 0xFFDAB9,               // rgb(255,218,185)
  peru = 0xCD853F,                     // rgb(205,133,63)
  pink = 0xFFC0CB,               ...
```

[↑ Back to docs](color_h_docs.md)

### `pink`

```
  dark_violet = 0x9400D3,              // rgb(148,0,211)
  deep_pink = 0xFF1493,                // rgb(255,20,147)
  deep_sky_blue = 0x00BFFF,        ...
```

[↑ Back to docs](color_h_docs.md)

### `plum`

```
  pink = 0xFFC0CB,                     // rgb(255,192,203)
  plum = 0xDDA0DD,                     // rgb(221,160,221)
  powder_blue = 0xB0E0E6,       ...
```

[↑ Back to docs](color_h_docs.md)

### `possible`

```
  // We do that check by adding the styles. Consider what adding does to each
  // possible pair of discriminators:
  //    00 + 00 = 000
```

[↑ Back to docs](color_h_docs.md)

### `potentially`

```
  // We must take into account the possible carry bit from the bits
  // before the discriminator. The only potentially problematic case is
  // 11 + ...
```

[↑ Back to docs](color_h_docs.md)

### `powder_blue`

```
  plum = 0xDDA0DD,                     // rgb(221,160,221)
  powder_blue = 0xB0E0E6,              // rgb(176,224,230)
  purple = 0x800080,            ...
```

[↑ Back to docs](color_h_docs.md)

### `precede`

```
  // bit is impossible in that case, because 00 (unset color) means the
  // 24 bits that precede the discriminator are all zero.
  //
```

[↑ Back to docs](color_h_docs.md)

### `present`

```
//
// Copyright (c) 2018 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](color_h_docs.md)

### `print`

```

inline void vprint(FILE* f, text_style ts, string_view fmt, format_args args) {
  auto buf = memory_buffer();
```

[↑ Back to docs](color_h_docs.md)

### `prints`

```
/**
 * Formats a string and prints it to the specified file stream using ANSI
 * escape sequences to specify text formatting.
```

[↑ Back to docs](color_h_docs.md)

### `private`

```

 private:
  FMT_CONSTEXPR text_style(uint64_t style) noexcept : style_(style) {}
```

[↑ Back to docs](color_h_docs.md)

### `problematic`

```
  // We must take into account the possible carry bit from the bits
  // before the discriminator. The only potentially problematic case is
  // 11 + ...
```

[↑ Back to docs](color_h_docs.md)

### `public`

```

 public:
  FMT_CONSTEXPR text_style(emphasis em = emphasis()) noexcept
```

[↑ Back to docs](color_h_docs.md)

### `purple`

```
  medium_orchid = 0xBA55D3,            // rgb(186,85,211)
  medium_purple = 0x9370DB,            // rgb(147,112,219)
  medium_sea_green = 0x3CB371,   ...
```

[↑ Back to docs](color_h_docs.md)


## R

### `RGB`

```

// A bit-packed variant of an RGB color, a terminal color, or unset color.
// see text_style for the bit-packing scheme.
```

[↑ Back to docs](color_h_docs.md)

### `Returns`

```
/**
 * Returns an argument that will be formatted using ANSI escape sequences,
 * to be used in a formatting function.
```

[↑ Back to docs](color_h_docs.md)

### `range`

```
  dark_olive_green = 0x556B2F,         // rgb(85,107,47)
  dark_orange = 0xFF8C00,              // rgb(255,140,0)
  dark_orchid = 0x9932CC,           ...
```

[↑ Back to docs](color_h_docs.md)

### `rebecca_purple`

```
  purple = 0x800080,                   // rgb(128,0,128)
  rebecca_purple = 0x663399,           // rgb(102,51,153)
  red = 0xFF0000,                  ...
```

[↑ Back to docs](color_h_docs.md)

### `red`

```
  dark_orchid = 0x9932CC,              // rgb(153,50,204)
  dark_red = 0x8B0000,                 // rgb(139,0,0)
  dark_salmon = 0xE9967A,            ...
```

[↑ Back to docs](color_h_docs.md)

### `refer`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](color_h_docs.md)

### `remove_cvref_t`

```
FMT_CONSTEXPR auto styled(const T& value, text_style ts)
    -> detail::styled_arg<remove_cvref_t<T>> {
  return detail::styled_arg<remove_cvref_t<T>>...
```

[↑ Back to docs](color_h_docs.md)

### `report_error`

```
    if (((style_ + rhs.style_) & ((1ULL << 26) | (1ULL << 53))) != 0)
      report_error("can't OR a terminal color");
    style_ |= rhs.style_;
```

[↑ Back to docs](color_h_docs.md)

### `reserved`

```
// Copyright (c) 2018 - present, Victor Zverovich and fmt contributors
// All rights reserved.
//
```

[↑ Back to docs](color_h_docs.md)

### `reset_color`

```

template <typename Char> inline void reset_color(buffer<Char>& buffer) {
  auto reset_color = string_view("\x1b[0m");
```

[↑ Back to docs](color_h_docs.md)

### `result`

```
/**
 * Formats arguments and returns the result as a string using ANSI escape
 * sequences to specify text formatting.
```

[↑ Back to docs](color_h_docs.md)

### `return`

```
  constexpr auto is_terminal_color() const noexcept -> bool {
    return (value_ & (1 << 25)) != 0;
  }
```

[↑ Back to docs](color_h_docs.md)

### `returns`

```
/**
 * Formats arguments and returns the result as a string using ANSI escape
 * sequences to specify text formatting.
```

[↑ Back to docs](color_h_docs.md)

### `reverse`

```
  blink = 1 << 4,
  reverse = 1 << 5,
  conceal = 1 << 6,
```

[↑ Back to docs](color_h_docs.md)

### `rgb`

```
enum class color : uint32_t {
  alice_blue = 0xF0F8FF,               // rgb(240,248,255)
  antique_white = 0xFAEBD7,            // rgb(250,235,215)
```

[↑ Back to docs](color_h_docs.md)

### `rgb_color`

```
  constexpr color_type() noexcept = default;
  constexpr color_type(color rgb_color) noexcept
      : value_(static_cast<uint32_t>(rgb_color) | (1 << ...
```

[↑ Back to docs](color_h_docs.md)

### `rhs`

```

  FMT_CONSTEXPR auto operator|=(text_style rhs) -> text_style& {
    if (((style_ + rhs.style_) & ((1ULL << 26) | (1ULL << 53))) != 0)
```

[↑ Back to docs](color_h_docs.md)

### `rights`

```
// Copyright (c) 2018 - present, Victor Zverovich and fmt contributors
// All rights reserved.
//
```

[↑ Back to docs](color_h_docs.md)

### `rosy_brown`

```
  red = 0xFF0000,                      // rgb(255,0,0)
  rosy_brown = 0xBC8F8F,               // rgb(188,143,143)
  royal_blue = 0x4169E1,            ...
```

[↑ Back to docs](color_h_docs.md)

### `royal_blue`

```
  rosy_brown = 0xBC8F8F,               // rgb(188,143,143)
  royal_blue = 0x4169E1,               // rgb(65,105,225)
  saddle_brown = 0x8B4513,       ...
```

[↑ Back to docs](color_h_docs.md)


## S

### `saddle_brown`

```
  royal_blue = 0x4169E1,               // rgb(65,105,225)
  saddle_brown = 0x8B4513,             // rgb(139,69,19)
  salmon = 0xFA8072,               ...
```

[↑ Back to docs](color_h_docs.md)

### `salmon`

```
  dark_red = 0x8B0000,                 // rgb(139,0,0)
  dark_salmon = 0xE9967A,              // rgb(233,150,122)
  dark_sea_green = 0x8FBC8F,        ...
```

[↑ Back to docs](color_h_docs.md)

### `same`

```
  // ├──┤ │
  // │51│ ├── background color (same format as the foreground color)
  // │52│ │
```

[↑ Back to docs](color_h_docs.md)

### `sandy_brown`

```
  salmon = 0xFA8072,                   // rgb(250,128,114)
  sandy_brown = 0xF4A460,              // rgb(244,164,96)
  sea_green = 0x2E8B57,          ...
```

[↑ Back to docs](color_h_docs.md)

### `scheme`

```
// A bit-packed variant of an RGB color, a terminal color, or unset color.
// see text_style for the bit-packing scheme.
struct color_type {
```

[↑ Back to docs](color_h_docs.md)

### `sea_green`

```
  dark_salmon = 0xE9967A,              // rgb(233,150,122)
  dark_sea_green = 0x8FBC8F,           // rgb(143,188,143)
  dark_slate_blue = 0x483D8B,   ...
```

[↑ Back to docs](color_h_docs.md)

### `sea_shell`

```
  sea_green = 0x2E8B57,                // rgb(46,139,87)
  sea_shell = 0xFFF5EE,                // rgb(255,245,238)
  sienna = 0xA0522D,              ...
```

[↑ Back to docs](color_h_docs.md)

### `seconds`

```
 *     fmt::print(fmt::emphasis::bold | fg(fmt::color::red),
 *                "Elapsed time: {0:.2f} seconds", 1.23);
 */
```

[↑ Back to docs](color_h_docs.md)

### `see`

```
// A bit-packed variant of an RGB color, a terminal color, or unset color.
// see text_style for the bit-packing scheme.
struct color_type {
```

[↑ Back to docs](color_h_docs.md)

### `sequence`

```
    // If we have a terminal color, we need to output another escape code
    // sequence.
    if (text_color.is_terminal_color()) {
```

[↑ Back to docs](color_h_docs.md)

### `sequences`

```
 * Formats a string and prints it to the specified file stream using ANSI
 * escape sequences to specify text formatting.
 *
```

[↑ Back to docs](color_h_docs.md)

### `set`

```

// A bit-packed variant of an RGB color, a terminal color, or unset color.
// see text_style for the bit-packing scheme.
```

[↑ Back to docs](color_h_docs.md)

### `show`

```
// rgb is a struct for red, green and blue colors.
// Using the name "rgb" makes some editors show the color in a tooltip.
struct rgb {
```

[↑ Back to docs](color_h_docs.md)

### `sienna`

```
  sea_shell = 0xFFF5EE,                // rgb(255,245,238)
  sienna = 0xA0522D,                   // rgb(160,82,45)
  silver = 0xC0C0C0,              ...
```

[↑ Back to docs](color_h_docs.md)

### `silver`

```
  sienna = 0xA0522D,                   // rgb(160,82,45)
  silver = 0xC0C0C0,                   // rgb(192,192,192)
  sky_blue = 0x87CEEB,            ...
```

[↑ Back to docs](color_h_docs.md)

### `simultaneously`

```
  //
  // This test can be applied to both colors simultaneously.

```

[↑ Back to docs](color_h_docs.md)

### `size`

```

      size_t index = 0;
      buffer[index++] = static_cast<Char>('\x1b');
```

[↑ Back to docs](color_h_docs.md)

### `size_t`

```

      size_t index = 0;
      buffer[index++] = static_cast<Char>('\x1b');
```

[↑ Back to docs](color_h_docs.md)

### `sky_blue`

```
  deep_pink = 0xFF1493,                // rgb(255,20,147)
  deep_sky_blue = 0x00BFFF,            // rgb(0,191,255)
  dim_gray = 0x696969,             ...
```

[↑ Back to docs](color_h_docs.md)

### `slate_blue`

```
  dark_sea_green = 0x8FBC8F,           // rgb(143,188,143)
  dark_slate_blue = 0x483D8B,          // rgb(72,61,139)
  dark_slate_gray = 0x2F4F4F,     ...
```

[↑ Back to docs](color_h_docs.md)

### `slate_gray`

```
  dark_slate_blue = 0x483D8B,          // rgb(72,61,139)
  dark_slate_gray = 0x2F4F4F,          // rgb(47,79,79)
  dark_turquoise = 0x00CED1,         ...
```

[↑ Back to docs](color_h_docs.md)

### `snow`

```
  slate_gray = 0x708090,               // rgb(112,128,144)
  snow = 0xFFFAFA,                     // rgb(255,250,250)
  spring_green = 0x00FF7F,      ...
```

[↑ Back to docs](color_h_docs.md)

### `some`

```
// rgb is a struct for red, green and blue colors.
// Using the name "rgb" makes some editors show the color in a tooltip.
struct rgb {
```

[↑ Back to docs](color_h_docs.md)

### `specified`

```
  FMT_CONSTEXPR auto get_foreground() const noexcept -> detail::color_type {
    FMT_ASSERT(has_foreground(), "no foreground specified for this style"...
```

[↑ Back to docs](color_h_docs.md)

### `specifies`

```
  // When ORing, we must throw if, for either the foreground or background,
  // one style specifies a terminal color and the other specifies any colo...
```

[↑ Back to docs](color_h_docs.md)

### `specify`

```
 * Formats a string and prints it to the specified file stream using ANSI
 * escape sequences to specify text formatting.
 *
```

[↑ Back to docs](color_h_docs.md)

### `spring_green`

```
  medium_slate_blue = 0x7B68EE,        // rgb(123,104,238)
  medium_spring_green = 0x00FA9A,      // rgb(0,250,154)
  medium_turquoise = 0x48D1CC,    ...
```

[↑ Back to docs](color_h_docs.md)

### `static`

```
  constexpr color_type(color rgb_color) noexcept
      : value_(static_cast<uint32_t>(rgb_color) | (1 << 24)) {}
  constexpr color_type(rgb rgb_color)...
```

[↑ Back to docs](color_h_docs.md)

### `static_cast`

```
  constexpr color_type(color rgb_color) noexcept
      : value_(static_cast<uint32_t>(rgb_color) | (1 << 24)) {}
  constexpr color_type(rgb rgb_color)...
```

[↑ Back to docs](color_h_docs.md)

### `std`

```
/**
 * Formats a string and prints it to stdout using ANSI escape sequences to
 * specify text formatting.
```

[↑ Back to docs](color_h_docs.md)

### `stdout`

```
/**
 * Formats a string and prints it to stdout using ANSI escape sequences to
 * specify text formatting.
```

[↑ Back to docs](color_h_docs.md)

### `steel_blue`

```
  light_slate_gray = 0x778899,         // rgb(119,136,153)
  light_steel_blue = 0xB0C4DE,         // rgb(176,196,222)
  light_yellow = 0xFFFFE0,      ...
```

[↑ Back to docs](color_h_docs.md)

### `str`

```
  conceal = 1 << 6,
  strikethrough = 1 << 7,
};
```

[↑ Back to docs](color_h_docs.md)

### `stream`

```
/**
 * Formats a string and prints it to the specified file stream using ANSI
 * escape sequences to specify text formatting.
```

[↑ Back to docs](color_h_docs.md)

### `strikethrough`

```
  conceal = 1 << 6,
  strikethrough = 1 << 7,
};
```

[↑ Back to docs](color_h_docs.md)

### `string`

```
    if (text_color.is_terminal_color()) {
      bool is_background = esc == string_view("\x1b[48;2;");
      uint32_t value = text_color.value();
```

[↑ Back to docs](color_h_docs.md)

### `string_view`

```
    if (text_color.is_terminal_color()) {
      bool is_background = esc == string_view("\x1b[48;2;");
      uint32_t value = text_color.value();
```

[↑ Back to docs](color_h_docs.md)

### `struct`

```

// rgb is a struct for red, green and blue colors.
// Using the name "rgb" makes some editors show the color in a tooltip.
```

[↑ Back to docs](color_h_docs.md)

### `style`

```
// A bit-packed variant of an RGB color, a terminal color, or unset color.
// see text_style for the bit-packing scheme.
struct color_type {
```

[↑ Back to docs](color_h_docs.md)

### `style_`

```
  FMT_CONSTEXPR text_style(emphasis em = emphasis()) noexcept
      : style_(static_cast<uint64_t>(em) << 54) {}

```

[↑ Back to docs](color_h_docs.md)

### `styled`

```

template <typename T> struct styled_arg : view {
  const T& value;
```

[↑ Back to docs](color_h_docs.md)

### `styled_arg`

```

template <typename T> struct styled_arg : view {
  const T& value;
```

[↑ Back to docs](color_h_docs.md)

### `styles`

```
  //
  // We do that check by adding the styles. Consider what adding does to each
  // possible pair of discriminators:
```

[↑ Back to docs](color_h_docs.md)

### `support`

```
// Formatting library for C++ - color support
//
```

[↑ Back to docs](color_h_docs.md)


## T

### `T`

```

#ifndef FMT_COLOR_H_
#define FMT_COLOR_H_
```

[↑ Back to docs](color_h_docs.md)

### `The`

```
class text_style {
  // The information is packed as follows:
  // ┌──┐
```

[↑ Back to docs](color_h_docs.md)

### `This`

```
  //
  // This test can be applied to both colors simultaneously.

```

[↑ Back to docs](color_h_docs.md)

### `take`

```
  //
  // We must take into account the possible carry bit from the bits
  // before the discriminator. The only potentially problematic case is
```

[↑ Back to docs](color_h_docs.md)

### `tan`

```
  steel_blue = 0x4682B4,               // rgb(70,130,180)
  tan = 0xD2B48C,                      // rgb(210,180,140)
  teal = 0x008080,               ...
```

[↑ Back to docs](color_h_docs.md)

### `teal`

```
  tan = 0xD2B48C,                      // rgb(210,180,140)
  teal = 0x008080,                     // rgb(0,128,128)
  thistle = 0xD8BFD8,             ...
```

[↑ Back to docs](color_h_docs.md)

### `template`

```

template <typename Char> struct ansi_color_escape {
  FMT_CONSTEXPR ansi_color_escape(color_type text_color,
```

[↑ Back to docs](color_h_docs.md)

### `term_color`

```
            (static_cast<uint32_t>(rgb_color.g) << 8) | rgb_color.b)) {}
  constexpr color_type(terminal_color term_color) noexcept
      : value_(sta...
```

[↑ Back to docs](color_h_docs.md)

### `terminal`

```

enum class terminal_color : uint8_t {
  black = 30,
```

[↑ Back to docs](color_h_docs.md)

### `terminal_color`

```

enum class terminal_color : uint8_t {
  black = 30,
```

[↑ Back to docs](color_h_docs.md)

### `test`

```
  //
  // This test can be applied to both colors simultaneously.

```

[↑ Back to docs](color_h_docs.md)

### `text`

```
// A bit-packed variant of an RGB color, a terminal color, or unset color.
// see text_style for the bit-packing scheme.
struct color_type {
```

[↑ Back to docs](color_h_docs.md)

### `text_color`

```
template <typename Char> struct ansi_color_escape {
  FMT_CONSTEXPR ansi_color_escape(color_type text_color,
                                  const c...
```

[↑ Back to docs](color_h_docs.md)

### `text_style`

```
// A bit-packed variant of an RGB color, a terminal color, or unset color.
// see text_style for the bit-packing scheme.
struct color_type {
```

[↑ Back to docs](color_h_docs.md)

### `that`

```
  //
  // We do that check by adding the styles. Consider what adding does to each
  // possible pair of discriminators:
```

[↑ Back to docs](color_h_docs.md)

### `the`

```
//
// For the license information refer to format.h.

```

[↑ Back to docs](color_h_docs.md)

### `there`

```
  // └──┘
  // The overflow bits are there to make operator|= efficient.
  // When ORing, we must throw if, for either the foreground or background,
```

[↑ Back to docs](color_h_docs.md)

### `third`

```
  //    11 + 11 = 110 (!!)
  // In the last two cases, the ones we want to catch, the third bit——the
  // overflow bit——is set. Bingo.
```

[↑ Back to docs](color_h_docs.md)

### `this`

```
  teal = 0x008080,                     // rgb(0,128,128)
  thistle = 0xD8BFD8,                  // rgb(216,191,216)
  tomato = 0xFF6347,              ...
```

[↑ Back to docs](color_h_docs.md)

### `thistle`

```
  teal = 0x008080,                     // rgb(0,128,128)
  thistle = 0xD8BFD8,                  // rgb(216,191,216)
  tomato = 0xFF6347,              ...
```

[↑ Back to docs](color_h_docs.md)

### `throw`

```
  // The overflow bits are there to make operator|= efficient.
  // When ORing, we must throw if, for either the foreground or background,
  // one st...
```

[↑ Back to docs](color_h_docs.md)

### `time`

```
 *     fmt::print(fmt::emphasis::bold | fg(fmt::color::red),
 *                "Elapsed time: {0:.2f} seconds", 1.23);
 */
```

[↑ Back to docs](color_h_docs.md)

### `to_esc`

```
    rgb color(text_color.value());
    to_esc(color.r, buffer + 7, ';');
    to_esc(color.g, buffer + 11, ';');
```

[↑ Back to docs](color_h_docs.md)

### `to_string`

```
  detail::vformat_to(buf, ts, fmt, args);
  return fmt::to_string(buf);
}
```

[↑ Back to docs](color_h_docs.md)

### `tomato`

```
  thistle = 0xD8BFD8,                  // rgb(216,191,216)
  tomato = 0xFF6347,                   // rgb(255,99,71)
  turquoise = 0x40E0D0,           ...
```

[↑ Back to docs](color_h_docs.md)

### `tooltip`

```
// rgb is a struct for red, green and blue colors.
// Using the name "rgb" makes some editors show the color in a tooltip.
struct rgb {
```

[↑ Back to docs](color_h_docs.md)

### `true`

```
    if (ts.has_emphasis()) {
      has_style = true;
      auto emphasis = detail::make_emphasis<Char>(ts.get_emphasis());
```

[↑ Back to docs](color_h_docs.md)

### `turquoise`

```
  dark_slate_gray = 0x2F4F4F,          // rgb(47,79,79)
  dark_turquoise = 0x00CED1,           // rgb(0,206,209)
  dark_violet = 0x9400D3,            ...
```

[↑ Back to docs](color_h_docs.md)

### `two`

```
  //    11 + 11 = 110 (!!)
  // In the last two cases, the ones we want to catch, the third bit——the
  // overflow bit——is set. Bingo.
```

[↑ Back to docs](color_h_docs.md)

### `typename`

```

template <typename Char> struct ansi_color_escape {
  FMT_CONSTEXPR ansi_color_escape(color_type text_color,
```

[↑ Back to docs](color_h_docs.md)


## U

### `Using`

```
// rgb is a struct for red, green and blue colors.
// Using the name "rgb" makes some editors show the color in a tooltip.
struct rgb {
```

[↑ Back to docs](color_h_docs.md)

### `uint32_t`

```

enum class color : uint32_t {
  alice_blue = 0xF0F8FF,               // rgb(240,248,255)
```

[↑ Back to docs](color_h_docs.md)

### `uint64_t`

```
  FMT_CONSTEXPR text_style(emphasis em = emphasis()) noexcept
      : style_(static_cast<uint64_t>(em) << 54) {}

```

[↑ Back to docs](color_h_docs.md)

### `uint8_t`

```

enum class terminal_color : uint8_t {
  black = 30,
```

[↑ Back to docs](color_h_docs.md)

### `underline`

```
  italic = 1 << 2,
  underline = 1 << 3,
  blink = 1 << 4,
```

[↑ Back to docs](color_h_docs.md)

### `unset`

```

// A bit-packed variant of an RGB color, a terminal color, or unset color.
// see text_style for the bit-packing scheme.
```

[↑ Back to docs](color_h_docs.md)

### `unused`

```
  // │24│─┬── discriminator for the above value. 00 if unset, 01 if it's
  // │25│─┘   an RGB color, or 11 if it's a terminal color (10 is unused)
  /...
```

[↑ Back to docs](color_h_docs.md)

### `used`

```
  // │24│─┬── discriminator for the above value. 00 if unset, 01 if it's
  // │25│─┘   an RGB color, or 11 if it's a terminal color (10 is unused)
  /...
```

[↑ Back to docs](color_h_docs.md)

### `using`

```
/**
 * Formats a string and prints it to the specified file stream using ANSI
 * escape sequences to specify text formatting.
```

[↑ Back to docs](color_h_docs.md)


## V

### `Victor`

```
//
// Copyright (c) 2018 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](color_h_docs.md)

### `value`

```
  constexpr color_type(color rgb_color) noexcept
      : value_(static_cast<uint32_t>(rgb_color) | (1 << 24)) {}
  constexpr color_type(rgb rgb_color)...
```

[↑ Back to docs](color_h_docs.md)

### `value_`

```
  constexpr color_type(color rgb_color) noexcept
      : value_(static_cast<uint32_t>(rgb_color) | (1 << 24)) {}
  constexpr color_type(rgb rgb_color)...
```

[↑ Back to docs](color_h_docs.md)

### `vargs`

```
void print(FILE* f, text_style ts, format_string<T...> fmt, T&&... args) {
  vprint(f, ts, fmt.str, vargs<T...>{{args...}});
}
```

[↑ Back to docs](color_h_docs.md)

### `variant`

```

// A bit-packed variant of an RGB color, a terminal color, or unset color.
// see text_style for the bit-packing scheme.
```

[↑ Back to docs](color_h_docs.md)

### `vector`

```
 *
 *     std::vector<char> out;
 *     fmt::format_to(std::back_inserter(out),
```

[↑ Back to docs](color_h_docs.md)

### `vformat`

```
template <typename Char>
void vformat_to(buffer<Char>& buf, text_style ts, basic_string_view<Char> fmt,
                basic_format_args<buffered_con...
```

[↑ Back to docs](color_h_docs.md)

### `vformat_to`

```
template <typename Char>
void vformat_to(buffer<Char>& buf, text_style ts, basic_string_view<Char> fmt,
                basic_format_args<buffered_con...
```

[↑ Back to docs](color_h_docs.md)

### `view`

```
    if (text_color.is_terminal_color()) {
      bool is_background = esc == string_view("\x1b[48;2;");
      uint32_t value = text_color.value();
```

[↑ Back to docs](color_h_docs.md)

### `violet`

```
  blue = 0x0000FF,                     // rgb(0,0,255)
  blue_violet = 0x8A2BE2,              // rgb(138,43,226)
  brown = 0xA52A2A,                  ...
```

[↑ Back to docs](color_h_docs.md)

### `void`

```

  static FMT_CONSTEXPR void to_esc(uint8_t c, Char* out,
                                   char delimiter) noexcept {
```

[↑ Back to docs](color_h_docs.md)

### `vprint`

```

inline void vprint(FILE* f, text_style ts, string_view fmt, format_args args) {
  auto buf = memory_buffer();
```

[↑ Back to docs](color_h_docs.md)


## W

### `When`

```
  // The overflow bits are there to make operator|= efficient.
  // When ORing, we must throw if, for either the foreground or background,
  // one st...
```

[↑ Back to docs](color_h_docs.md)

### `want`

```
  //    11 + 11 = 110 (!!)
  // In the last two cases, the ones we want to catch, the third bit——the
  // overflow bit——is set. Bingo.
```

[↑ Back to docs](color_h_docs.md)

### `what`

```
  //
  // We do that check by adding the styles. Consider what adding does to each
  // possible pair of discriminators:
```

[↑ Back to docs](color_h_docs.md)

### `wheat`

```
  violet = 0xEE82EE,                   // rgb(238,130,238)
  wheat = 0xF5DEB3,                    // rgb(245,222,179)
  white = 0xFFFFFF,             ...
```

[↑ Back to docs](color_h_docs.md)

### `white`

```
  alice_blue = 0xF0F8FF,               // rgb(240,248,255)
  antique_white = 0xFAEBD7,            // rgb(250,235,215)
  aqua = 0x00FFFF,              ...
```

[↑ Back to docs](color_h_docs.md)

### `white_smoke`

```
  white = 0xFFFFFF,                    // rgb(255,255,255)
  white_smoke = 0xF5F5F5,              // rgb(245,245,245)
  yellow = 0xFFFF00,            ...
```

[↑ Back to docs](color_h_docs.md)

### `will`

```
/**
 * Returns an argument that will be formatted using ANSI escape sequences,
 * to be used in a formatting function.
```

[↑ Back to docs](color_h_docs.md)

### `with`

```
      uint32_t value = text_color.value();
      // Background ASCII codes are the same as the foreground ones but with
      // 10 more.
```

[↑ Back to docs](color_h_docs.md)

### `words`

```
  // one style specifies a terminal color and the other specifies any color
  // (terminal or RGB); in other words, if one discriminator is 11 and the...
```

[↑ Back to docs](color_h_docs.md)

### `would`

```
  // before the discriminator. The only potentially problematic case is
  // 11 + 00 = 011 (a carry bit would make it 100, not good!), but a carry
  /...
```

[↑ Back to docs](color_h_docs.md)

### `writes`

```

/// Formats a string with the given text_style and writes the output to `out`.
template <typename OutputIt,
```

[↑ Back to docs](color_h_docs.md)


## X

### `x1b`

```
    if (text_color.is_terminal_color()) {
      bool is_background = esc == string_view("\x1b[48;2;");
      uint32_t value = text_color.value();
```

[↑ Back to docs](color_h_docs.md)


## Y

### `yellow`

```
  green = 0x008000,                    // rgb(0,128,0)
  green_yellow = 0xADFF2F,             // rgb(173,255,47)
  honey_dew = 0xF0FFF0,              ...
```

[↑ Back to docs](color_h_docs.md)

### `yellow_green`

```
  yellow = 0xFFFF00,                   // rgb(255,255,0)
  yellow_green = 0x9ACD32              // rgb(154,205,50)
};                                 ...
```

[↑ Back to docs](color_h_docs.md)


## Z

### `Zverovich`

```
//
// Copyright (c) 2018 - present, Victor Zverovich and fmt contributors
// All rights reserved.
```

[↑ Back to docs](color_h_docs.md)

### `zero`

```
  // ├──┤
  // │26│──── overflow bit, always zero (see below)
  // ├──┤
```

[↑ Back to docs](color_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
