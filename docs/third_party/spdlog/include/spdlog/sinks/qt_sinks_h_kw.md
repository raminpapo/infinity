# Keywords Index: qt_sinks.h

**Source:** `third_party/spdlog/include/spdlog/sinks/qt_sinks.h`
**Total Keywords:** 258

---


## A

### `Add`

```

    // Add colored text to the text edit widget. This method is invoked in the GUI thread.
    // It is a static method to ensure that it is handled ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `AutoConnection`

```
        QMetaObject::invokeMethod(
            qt_object_, meta_method_.c_str(), Qt::AutoConnection,
            Q_ARG(QString, QString::fromUtf8(str....
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `after`

```
            cursor.removeSelectedText();
            cursor.deleteChar();  // delete the newline after the block
        }
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `and`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `append`

```
        invoke_params params{max_lines_,             // max lines
                             qt_text_edit_,          // text edit to append to
     ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `apply`

```
        const string_view_t str = string_view_t(formatted.data(), formatted.size());
        // apply the color to the color range in the formatted me...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `array`

```
#include "spdlog/sinks/base_sink.h"
#include <array>

```

[↑ Back to docs](qt_sinks_h_docs.md)

### `ascii`

```
// max_lines is the maximum number of lines that the sink will hold before removing the oldest
// lines. By default, only ascii (latin1) is supported ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `auto`

```
    static void invoke_method_(invoke_params params) {
        auto *document = params.q_text_edit->document();
        QTextCursor cursor(document);
```

[↑ Back to docs](qt_sinks_h_docs.md)


## B

### `BlockUnderCursor`

```
        while (document->blockCount() > params.max_lines) {
            cursor.select(QTextCursor::BlockUnderCursor);
            cursor.removeSelecte...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `Building`

```
// Custom sink for QPlainTextEdit or QTextEdit and its children (QTextBrowser...
// etc) Building and using requires Qt library.
//
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `base_sink`

```
#include "spdlog/details/synchronous_factory.h"
#include "spdlog/sinks/base_sink.h"
#include <array>
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `before`

```
// Colors can be modified if needed using sink->set_color(level, qtTextCharFormat).
// max_lines is the maximum number of lines that the sink will hol...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `block`

```

        // remove first blocks if number of blocks exceeds max_lines
        while (document->blockCount() > params.max_lines) {
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `blocks`

```

        // remove first blocks if number of blocks exceeds max_lines
        while (document->blockCount() > params.max_lines) {
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `bool`

```
                  int max_lines,
                  bool dark_colors = false,
                  bool is_utf8 = false)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `byte`

```
            payload = QString::fromUtf8(str.data(), static_cast<int>(str.size()));
            // convert color ranges from byte index to character in...
```

[↑ Back to docs](qt_sinks_h_docs.md)


## C

### `Color`

```
// Qt color sink to QTextEdit.
// Color location is determined by the sink log pattern like in the rest of spdlog sinks.
// Colors can be modified if ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `Colors`

```
// Color location is determined by the sink log pattern like in the rest of spdlog sinks.
// Colors can be modified if needed using sink->set_color(le...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `Custom`

```
//
// Custom sink for QPlainTextEdit or QTextEdit and its children (QTextBrowser...
// etc) Building and using requires Qt library.
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `c_str`

```
        QMetaObject::invokeMethod(
            qt_object_, meta_method_.c_str(), Qt::AutoConnection,
            Q_ARG(QString, QString::fromUtf8(str....
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `can`

```
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you sho...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `character`

```
            payload = QString::fromUtf8(str.data(), static_cast<int>(str.size()));
            // convert color ranges from byte index to character in...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `children`

```
//
// Custom sink for QPlainTextEdit or QTextEdit and its children (QTextBrowser...
// etc) Building and using requires Qt library.
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `class`

```
//
// qt_sink class
//
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `color`

```

// Qt color sink to QTextEdit.
// Color location is determined by the sink log pattern like in the rest of spdlog sinks.
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `color_level`

```

    void set_level_color(level::level_enum color_level, QTextCharFormat format) {
        // std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `color_range_end`

```
                      int color_range_start,
                      int color_range_end)
            : max_lines(max_lines),
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `color_range_start`

```
                      QTextCharFormat level_color,
                      int color_range_start,
                      int color_range_end)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `colored`

```

    // Add colored text to the text edit widget. This method is invoked in the GUI thread.
    // It is a static method to ensure that it is handled ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `colorized`

```

        // insert the colorized text
        cursor.setCharFormat(params.level_color);
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `colors`

```
                  int max_lines,
                  bool dark_colors = false,
                  bool is_utf8 = false)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `colors_`

```
        format.setForeground(dark_colors ? Qt::darkGray : Qt::gray);
        colors_.at(level::trace) = format;
        // debug
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `common`

```

#include "spdlog/common.h"
#include "spdlog/details/log_msg.h"
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `const`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `convert`

```
            payload = QString::fromUtf8(str.data(), static_cast<int>(str.size()));
            // convert color ranges from byte index to character in...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `correctly`

```
    // Add colored text to the text edit widget. This method is invoked in the GUI thread.
    // It is a static method to ensure that it is handled c...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `create`

```
                                            const std::string &meta_method = "append") {
    return Factory::template create<sinks::qt_sink_mt>(logger...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `critical`

```
        colors_.at(level::err) = format;
        // critical
        format.setForeground(Qt::white);
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `cursor`

```
        auto *document = params.q_text_edit->document();
        QTextCursor cursor(document);

```

[↑ Back to docs](qt_sinks_h_docs.md)

### `cyan`

```
        // debug
        format.setForeground(dark_colors ? Qt::darkCyan : Qt::cyan);
        colors_.at(level::debug) = format;
```

[↑ Back to docs](qt_sinks_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `dark_colors`

```
                  int max_lines,
                  bool dark_colors = false,
                  bool is_utf8 = false)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `data`

```
        base_sink<Mutex>::formatter_->format(msg, formatted);
        const string_view_t str = string_view_t(formatted.data(), formatted.size());
   ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `debug`

```
        colors_.at(level::trace) = format;
        // debug
        format.setForeground(dark_colors ? Qt::darkCyan : Qt::cyan);
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `default`

```
// max_lines is the maximum number of lines that the sink will hold before removing the oldest
// lines. By default, only ascii (latin1) is supported ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `default_color`

```

        default_color_ = qt_text_edit_->currentCharFormat();
        // set colors
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `default_color_`

```

        default_color_ = qt_text_edit_->currentCharFormat();
        // set colors
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `delete`

```
            cursor.removeSelectedText();
            cursor.deleteChar();  // delete the newline after the block
        }
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `destroyed`

```
//
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `details`

```
#include "spdlog/common.h"
#include "spdlog/details/log_msg.h"
#include "spdlog/details/synchronous_factory.h"
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `determined`

```
// Qt color sink to QTextEdit.
// Color location is determined by the sink log pattern like in the rest of spdlog sinks.
// Colors can be modified if ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `document`

```
    static void invoke_method_(invoke_params params) {
        auto *document = params.q_text_edit->document();
        QTextCursor cursor(document);
```

[↑ Back to docs](qt_sinks_h_docs.md)


## E

### `End`

```

        cursor.movePosition(QTextCursor::End);
        cursor.setCharFormat(params.default_color);
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `edit`

```
public:
    qt_color_sink(QTextEdit *qt_text_edit,
                  int max_lines,
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `else`

```
            }
        } else {
            payload = QString::fromLatin1(str.data(), static_cast<int>(str.size()));
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `end`

```
                      int color_range_start,
                      int color_range_end)
            : max_lines(max_lines),
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `ensure`

```
    // Add colored text to the text edit widget. This method is invoked in the GUI thread.
    // It is a static method to ensure that it is handled c...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `err`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `etc`

```
// Custom sink for QPlainTextEdit or QTextEdit and its children (QTextBrowser...
// etc) Building and using requires Qt library.
//
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `even`

```
    // Add colored text to the text edit widget. This method is invoked in the GUI thread.
    // It is a static method to ensure that it is handled c...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `exceeds`

```

        // remove first blocks if number of blocks exceeds max_lines
        while (document->blockCount() > params.max_lines) {
```

[↑ Back to docs](qt_sinks_h_docs.md)


## F

### `Factory`

```
//
// Factory functions
//
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `false`

```
                  int max_lines,
                  bool dark_colors = false,
                  bool is_utf8 = false)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `first`

```

        // remove first blocks if number of blocks exceeds max_lines
        while (document->blockCount() > params.max_lines) {
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `flush_`

```

    ~qt_sink() { flush_(); }

```

[↑ Back to docs](qt_sinks_h_docs.md)

### `for`

```
//
// Custom sink for QPlainTextEdit or QTextEdit and its children (QTextBrowser...
// etc) Building and using requires Qt library.
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `format`

```
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted)...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `formatted`

```
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted)...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `formatter_`

```
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
        const string_view_t str = string_view_t(formatte...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `from`

```
            qt_object_, meta_method_.c_str(), Qt::AutoConnection,
            Q_ARG(QString, QString::fromUtf8(str.data(), static_cast<int>(str.size()...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `functions`

```
//
// Factory functions
//
```

[↑ Back to docs](qt_sinks_h_docs.md)


## G

### `GUI`

```

    // Add colored text to the text edit widget. This method is invoked in the GUI thread.
    // It is a static method to ensure that it is handled ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `get_default_color`

```

    QTextCharFormat &get_default_color() {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `get_level_color`

```

    QTextCharFormat &get_level_color(level::level_enum color_level) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `gray`

```
        // trace
        format.setForeground(dark_colors ? Qt::darkGray : Qt::gray);
        colors_.at(level::trace) = format;
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `green`

```
        // info
        format.setForeground(dark_colors ? Qt::darkGreen : Qt::green);
        colors_.at(level::info) = format;
```

[↑ Back to docs](qt_sinks_h_docs.md)


## H

### `handled`

```
    // Add colored text to the text edit widget. This method is invoked in the GUI thread.
    // It is a static method to ensure that it is handled c...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `hold`

```
// Colors can be modified if needed using sink->set_color(level, qtTextCharFormat).
// max_lines is the maximum number of lines that the sink will hol...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)...
```

[↑ Back to docs](qt_sinks_h_docs.md)


## I

### `include`

```

#include "spdlog/common.h"
#include "spdlog/details/log_msg.h"
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `index`

```
            payload = QString::fromUtf8(str.data(), static_cast<int>(str.size()));
            // convert color ranges from byte index to character in...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `info`

```
        colors_.at(level::debug) = format;
        // info
        format.setForeground(dark_colors ? Qt::darkGreen : Qt::green);
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `inline`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> qt_logger_mt(const std::string &logger_name,
                ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `insert`

```
        if (params.color_range_end <= params.color_range_start) {
            cursor.insertText(params.payload);
            return;
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `int`

```
            qt_object_, meta_method_.c_str(), Qt::AutoConnection,
            Q_ARG(QString, QString::fromUtf8(str.data(), static_cast<int>(str.size()...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `invoke_method_`

```
        QMetaObject::invokeMethod(
            qt_text_edit_, [params]() { invoke_method_(params); }, Qt::AutoConnection);
    }
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `invoke_params`

```
protected:
    struct invoke_params {
        invoke_params(int max_lines,
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `invoked`

```

    // Add colored text to the text edit widget. This method is invoked in the GUI thread.
    // It is a static method to ensure that it is handled ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `is_utf8`

```
// max_lines is the maximum number of lines that the sink will hold before removing the oldest
// lines. By default, only ascii (latin1) is supported ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `is_utf8_`

```
          max_lines_(max_lines),
          is_utf8_(is_utf8) {
        if (!qt_text_edit_) {
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `its`

```
//
// Custom sink for QPlainTextEdit or QTextEdit and its children (QTextBrowser...
// etc) Building and using requires Qt library.
```

[↑ Back to docs](qt_sinks_h_docs.md)


## J

### `just`

```

        // if color range not specified or not not valid, just append the text with default color
        if (params.color_range_end <= params.color_...
```

[↑ Back to docs](qt_sinks_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `latin1`

```
// max_lines is the maximum number of lines that the sink will hold before removing the oldest
// lines. By default, only ascii (latin1) is supported ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `left`

```
        // insert the text before the color range
        cursor.insertText(params.payload.left(params.color_range_start));

```

[↑ Back to docs](qt_sinks_h_docs.md)

### `level`

```
// Color location is determined by the sink log pattern like in the rest of spdlog sinks.
// Colors can be modified if needed using sink->set_color(le...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `level_color`

```

    void set_level_color(level::level_enum color_level, QTextCharFormat format) {
        // std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `level_enum`

```

    void set_level_color(level::level_enum color_level, QTextCharFormat format) {
        // std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `library`

```
// Custom sink for QPlainTextEdit or QTextEdit and its children (QTextBrowser...
// etc) Building and using requires Qt library.
//
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `lifetime`

```
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you sho...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `like`

```
// Qt color sink to QTextEdit.
// Color location is determined by the sink log pattern like in the rest of spdlog sinks.
// Colors can be modified if ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `lines`

```
// Colors can be modified if needed using sink->set_color(level, qtTextCharFormat).
// max_lines is the maximum number of lines that the sink will hol...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `location`

```
// Qt color sink to QTextEdit.
// Color location is determined by the sink log pattern like in the rest of spdlog sinks.
// Colors can be modified if ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `lock`

```
    void set_default_color(QTextCharFormat format) {
        // std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        default_color_ = format...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `lock_guard`

```
    void set_default_color(QTextCharFormat format) {
        // std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        default_color_ = format...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `log_msg`

```
#include "spdlog/common.h"
#include "spdlog/details/log_msg.h"
#include "spdlog/details/synchronous_factory.h"
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `logger`

```
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you sho...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `logger_name`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> qt_logger_mt(const std::string &logger_name,
                ...
```

[↑ Back to docs](qt_sinks_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `Mutex`

```
namespace sinks {
template <typename Mutex>
class qt_sink : public base_sink<Mutex> {
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `max`

```
// Colors can be modified if needed using sink->set_color(level, qtTextCharFormat).
// max_lines is the maximum number of lines that the sink will hol...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `max_lines`

```
// Colors can be modified if needed using sink->set_color(level, qtTextCharFormat).
// max_lines is the maximum number of lines that the sink will hol...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `max_lines_`

```
        : qt_text_edit_(qt_text_edit),
          max_lines_(max_lines),
          is_utf8_(is_utf8) {
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `maximum`

```
// Colors can be modified if needed using sink->set_color(level, qtTextCharFormat).
// max_lines is the maximum number of lines that the sink will hol...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `memory_buf_t`

```
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted)...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `message`

```
        const string_view_t str = string_view_t(formatted.data(), formatted.size());
        // apply the color to the color range in the formatted me...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `meta_method`

```
public:
    qt_sink(QObject *qt_object, std::string meta_method)
        : qt_object_(qt_object),
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `meta_method_`

```
        : qt_object_(qt_object),
          meta_method_(std::move(meta_method)) {
        if (!qt_object_) {
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `method`

```
public:
    qt_sink(QObject *qt_object, std::string meta_method)
        : qt_object_(qt_object),
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `mguludag`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `mid`

```
        cursor.setCharFormat(params.level_color);
        cursor.insertText(params.payload.mid(params.color_range_start,
                             ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `modified`

```
// Color location is determined by the sink log pattern like in the rest of spdlog sinks.
// Colors can be modified if needed using sink->set_color(le...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `move`

```
        : qt_object_(qt_object),
          meta_method_(std::move(meta_method)) {
        if (!qt_object_) {
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `msg`

```
#include "spdlog/common.h"
#include "spdlog/details/log_msg.h"
#include "spdlog/details/synchronous_factory.h"
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `mutex`

```
    void set_default_color(QTextCharFormat format) {
        // std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        default_color_ = format...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `mutex_`

```
    void set_default_color(QTextCharFormat format) {
        // std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        default_color_ = format...
```

[↑ Back to docs](qt_sinks_h_docs.md)


## N

### `n_levels`

```
    QTextCharFormat default_color_;
    std::array<QTextCharFormat, level::n_levels> colors_;
};
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `namespace`

```
//
namespace spdlog {
namespace sinks {
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `needed`

```
// Color location is determined by the sink log pattern like in the rest of spdlog sinks.
// Colors can be modified if needed using sink->set_color(le...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `newline`

```
            cursor.removeSelectedText();
            cursor.deleteChar();  // delete the newline after the block
        }
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `not`

```
//
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `notified`

```
//
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `null`

```
        if (!qt_object_) {
            throw_spdlog_ex("qt_sink: qt_object is null");
        }
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `null_mutex`

```

#include "spdlog/details/null_mutex.h"
#include <mutex>
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `nullptr`

```
private:
    QObject *qt_object_ = nullptr;
    std::string meta_method_;
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `number`

```
// Colors can be modified if needed using sink->set_color(level, qtTextCharFormat).
// max_lines is the maximum number of lines that the sink will hol...
```

[↑ Back to docs](qt_sinks_h_docs.md)


## O

### `oldest`

```
// Colors can be modified if needed using sink->set_color(level, qtTextCharFormat).
// max_lines is the maximum number of lines that the sink will hol...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](qt_sinks_h_docs.md)

### `one`

```
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you sho...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `only`

```
// max_lines is the maximum number of lines that the sink will hold before removing the oldest
// lines. By default, only ascii (latin1) is supported ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `output`

```

// log to QTextEdit with colorized output
template <typename Factory = spdlog::synchronous_factory>
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `override`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
```

[↑ Back to docs](qt_sinks_h_docs.md)


## P

### `params`

```
protected:
    struct invoke_params {
        invoke_params(int max_lines,
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `pattern`

```
// Qt color sink to QTextEdit.
// Color location is determined by the sink log pattern like in the rest of spdlog sinks.
// Colors can be modified if ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `payload`

```
                      QTextEdit *q_text_edit,
                      QString payload,
                      QTextCharFormat default_color,
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `permanent`

```
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you sho...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](qt_sinks_h_docs.md)

### `prematurely`

```
    // It is a static method to ensure that it is handled correctly even if the sink is destroyed
    // prematurely before it is invoked.

```

[↑ Back to docs](qt_sinks_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `private`

```

private:
    QObject *qt_object_ = nullptr;
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override {
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `provide`

```
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you sho...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `public`

```
template <typename Mutex>
class qt_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](qt_sinks_h_docs.md)


## Q

### `QMetaObject`

```
        const string_view_t str = string_view_t(formatted.data(), formatted.size());
        QMetaObject::invokeMethod(
            qt_object_, meta_m...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `QObject`

```
// If the widget's lifetime can be shorter than the logger's one, you should provide some permanent
// QObject, and then use a standard signal/slot.
/...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `QPlainTextEdit`

```
//
// Custom sink for QPlainTextEdit or QTextEdit and its children (QTextBrowser...
// etc) Building and using requires Qt library.
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `QString`

```
            qt_object_, meta_method_.c_str(), Qt::AutoConnection,
            Q_ARG(QString, QString::fromUtf8(str.data(), static_cast<int>(str.size()...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `QTextBrowser`

```
//
// Custom sink for QPlainTextEdit or QTextEdit and its children (QTextBrowser...
// etc) Building and using requires Qt library.
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `QTextCharFormat`

```
        // set colors
        QTextCharFormat format;
        // trace
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `QTextCursor`

```
        auto *document = params.q_text_edit->document();
        QTextCursor cursor(document);

```

[↑ Back to docs](qt_sinks_h_docs.md)

### `QTextEdit`

```
//
// Custom sink for QPlainTextEdit or QTextEdit and its children (QTextBrowser...
// etc) Building and using requires Qt library.
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `Q_ARG`

```
            qt_object_, meta_method_.c_str(), Qt::AutoConnection,
            Q_ARG(QString, QString::fromUtf8(str.data(), static_cast<int>(str.size()...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `q_text_edit`

```
        invoke_params(int max_lines,
                      QTextEdit *q_text_edit,
                      QString payload,
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `qt_color_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> qt_color_logger_mt(const std::string &logger_name,
          ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `qt_color_logger_st`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> qt_color_logger_st(const std::string &logger_name,
          ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `qt_color_sink`

```
template <typename Mutex>
class qt_color_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `qt_color_sink_mt`

```
using qt_sink_st = qt_sink<details::null_mutex>;
using qt_color_sink_mt = qt_color_sink<std::mutex>;
using qt_color_sink_st = qt_color_sink<details::n...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `qt_color_sink_st`

```
using qt_color_sink_mt = qt_color_sink<std::mutex>;
using qt_color_sink_st = qt_color_sink<details::null_mutex>;
}  // namespace sinks
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `qt_color_text_sink`

```
        if (!qt_text_edit_) {
            throw_spdlog_ex("qt_color_text_sink: text_edit is null");
        }
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `qt_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> qt_logger_mt(const std::string &logger_name,
                ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `qt_logger_st`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> qt_logger_st(const std::string &logger_name,
                ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `qt_object`

```
public:
    qt_sink(QObject *qt_object, std::string meta_method)
        : qt_object_(qt_object),
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `qt_object_`

```
    qt_sink(QObject *qt_object, std::string meta_method)
        : qt_object_(qt_object),
          meta_method_(std::move(meta_method)) {
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `qt_sink`

```
//
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `qt_sink_mt`

```

using qt_sink_mt = qt_sink<std::mutex>;
using qt_sink_st = qt_sink<details::null_mutex>;
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `qt_sink_st`

```
using qt_sink_mt = qt_sink<std::mutex>;
using qt_sink_st = qt_sink<details::null_mutex>;
using qt_color_sink_mt = qt_color_sink<std::mutex>;
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `qt_text_edit`

```
public:
    qt_color_sink(QTextEdit *qt_text_edit,
                  int max_lines,
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `qt_text_edit_`

```
                  bool is_utf8 = false)
        : qt_text_edit_(qt_text_edit),
          max_lines_(max_lines),
```

[↑ Back to docs](qt_sinks_h_docs.md)


## R

### `range`

```
                      QTextCharFormat level_color,
                      int color_range_start,
                      int color_range_end)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `ranges`

```
            payload = QString::fromUtf8(str.data(), static_cast<int>(str.size()));
            // convert color ranges from byte index to character in...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `red`

```
        // err
        format.setForeground(Qt::red);
        colors_.at(level::err) = format;
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `remove`

```

        // remove first blocks if number of blocks exceeds max_lines
        while (document->blockCount() > params.max_lines) {
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `removing`

```
// Colors can be modified if needed using sink->set_color(level, qtTextCharFormat).
// max_lines is the maximum number of lines that the sink will hol...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `requires`

```
// Custom sink for QPlainTextEdit or QTextEdit and its children (QTextBrowser...
// etc) Building and using requires Qt library.
//
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `rest`

```
// Qt color sink to QTextEdit.
// Color location is determined by the sink log pattern like in the rest of spdlog sinks.
// Colors can be modified if ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `return`

```
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        return colors_.at(static_cast<size_t>(color_level));
    }
```

[↑ Back to docs](qt_sinks_h_docs.md)


## S

### `Set`

```
// max_lines is the maximum number of lines that the sink will hold before removing the oldest
// lines. By default, only ascii (latin1) is supported ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `select`

```
        while (document->blockCount() > params.max_lines) {
            cursor.select(QTextCursor::BlockUnderCursor);
            cursor.removeSelecte...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `set`

```
// Color location is determined by the sink log pattern like in the rest of spdlog sinks.
// Colors can be modified if needed using sink->set_color(le...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `set_color`

```
// Color location is determined by the sink log pattern like in the rest of spdlog sinks.
// Colors can be modified if needed using sink->set_color(le...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `set_default_color`

```

    void set_default_color(QTextCharFormat format) {
        // std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `set_level_color`

```

    void set_level_color(level::level_enum color_level, QTextCharFormat format) {
        // std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `shared_ptr`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> qt_logger_mt(const std::string &logger_name,
                ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `shorter`

```
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you sho...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `should`

```
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you sho...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `signal`

```
// If the widget's lifetime can be shorter than the logger's one, you should provide some permanent
// QObject, and then use a standard signal/slot.
/...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `sink`

```
//
// Custom sink for QPlainTextEdit or QTextEdit and its children (QTextBrowser...
// etc) Building and using requires Qt library.
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `sinks`

```
#include "spdlog/details/synchronous_factory.h"
#include "spdlog/sinks/base_sink.h"
#include <array>
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `size`

```
        base_sink<Mutex>::formatter_->format(msg, formatted);
        const string_view_t str = string_view_t(formatted.data(), formatted.size());
   ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `size_t`

```
        // std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        colors_.at(static_cast<size_t>(color_level)) = format;
    }
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `slot`

```
// If the widget's lifetime can be shorter than the logger's one, you should provide some permanent
// QObject, and then use a standard signal/slot.
/...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `some`

```
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you sho...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `specified`

```

        // if color range not specified or not not valid, just append the text with default color
        if (params.color_range_end <= params.color_...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `standard`

```
// If the widget's lifetime can be shorter than the logger's one, you should provide some permanent
// QObject, and then use a standard signal/slot.
/...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `start`

```
                      QTextCharFormat level_color,
                      int color_range_start,
                      int color_range_end)
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `static`

```
            qt_object_, meta_method_.c_str(), Qt::AutoConnection,
            Q_ARG(QString, QString::fromUtf8(str.data(), static_cast<int>(str.size()...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `static_cast`

```
            qt_object_, meta_method_.c_str(), Qt::AutoConnection,
            Q_ARG(QString, QString::fromUtf8(str.data(), static_cast<int>(str.size()...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `std`

```
public:
    qt_sink(QObject *qt_object, std::string meta_method)
        : qt_object_(qt_object),
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `str`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `string`

```
public:
    qt_sink(QObject *qt_object, std::string meta_method)
        : qt_object_(qt_object),
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `string_view_t`

```
        base_sink<Mutex>::formatter_->format(msg, formatted);
        const string_view_t str = string_view_t(formatted.data(), formatted.size());
   ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `struct`

```
protected:
    struct invoke_params {
        invoke_params(int max_lines,
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `support`

```
// max_lines is the maximum number of lines that the sink will hold before removing the oldest
// lines. By default, only ascii (latin1) is supported ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `supported`

```
// max_lines is the maximum number of lines that the sink will hold before removing the oldest
// lines. By default, only ascii (latin1) is supported ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `synchronous_factory`

```
#include "spdlog/details/log_msg.h"
#include "spdlog/details/synchronous_factory.h"
#include "spdlog/sinks/base_sink.h"
```

[↑ Back to docs](qt_sinks_h_docs.md)


## T

### `This`

```

    // Add colored text to the text edit widget. This method is invoked in the GUI thread.
    // It is a static method to ensure that it is handled ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `target`

```
//
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `template`

```
namespace sinks {
template <typename Mutex>
class qt_sink : public base_sink<Mutex> {
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `text`

```
public:
    qt_color_sink(QTextEdit *qt_text_edit,
                  int max_lines,
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `text_edit`

```
public:
    qt_color_sink(QTextEdit *qt_text_edit,
                  int max_lines,
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `than`

```
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you sho...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `that`

```
// Colors can be modified if needed using sink->set_color(level, qtTextCharFormat).
// max_lines is the maximum number of lines that the sink will hol...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `then`

```
// If the widget's lifetime can be shorter than the logger's one, you should provide some permanent
// QObject, and then use a standard signal/slot.
/...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `this`

```
// max_lines is the maximum number of lines that the sink will hold before removing the oldest
// lines. By default, only ascii (latin1) is supported ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `thread`

```

    // Add colored text to the text edit widget. This method is invoked in the GUI thread.
    // It is a static method to ensure that it is handled ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `throw_spdlog_ex`

```
        if (!qt_object_) {
            throw_spdlog_ex("qt_sink: qt_object is null");
        }
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `trace`

```
        QTextCharFormat format;
        // trace
        format.setForeground(dark_colors ? Qt::darkGray : Qt::gray);
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `trimmed`

```
            qt_object_, meta_method_.c_str(), Qt::AutoConnection,
            Q_ARG(QString, QString::fromUtf8(str.data(), static_cast<int>(str.size()...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `true`

```
// max_lines is the maximum number of lines that the sink will hold before removing the oldest
// lines. By default, only ascii (latin1) is supported ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `typename`

```
namespace sinks {
template <typename Mutex>
class qt_sink : public base_sink<Mutex> {
```

[↑ Back to docs](qt_sinks_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman, mguludag and spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `use`

```
// If the widget's lifetime can be shorter than the logger's one, you should provide some permanent
// QObject, and then use a standard signal/slot.
/...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `using`

```
// Custom sink for QPlainTextEdit or QTextEdit and its children (QTextBrowser...
// etc) Building and using requires Qt library.
//
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `utf8`

```
// max_lines is the maximum number of lines that the sink will hold before removing the oldest
// lines. By default, only ascii (latin1) is supported ...
```

[↑ Back to docs](qt_sinks_h_docs.md)


## V

### `valid`

```

        // if color range not specified or not not valid, just append the text with default color
        if (params.color_range_end <= params.color_...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `void`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
```

[↑ Back to docs](qt_sinks_h_docs.md)


## W

### `Warning`

```
//
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `warn`

```
        colors_.at(level::info) = format;
        // warn
        format.setForeground(dark_colors ? Qt::darkYellow : Qt::yellow);
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `while`

```
        // remove first blocks if number of blocks exceeds max_lines
        while (document->blockCount() > params.max_lines) {
            cursor.se...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `white`

```
        // critical
        format.setForeground(Qt::white);
        format.setBackground(Qt::red);
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `widget`

```
//
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you ...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `will`

```
// Colors can be modified if needed using sink->set_color(level, qtTextCharFormat).
// max_lines is the maximum number of lines that the sink will hol...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `with`

```

        // if color range not specified or not not valid, just append the text with default color
        if (params.color_range_end <= params.color_...
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `won`

```
//
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you ...
```

[↑ Back to docs](qt_sinks_h_docs.md)


## Y

### `yellow`

```
        // warn
        format.setForeground(dark_colors ? Qt::darkYellow : Qt::yellow);
        colors_.at(level::warn) = format;
```

[↑ Back to docs](qt_sinks_h_docs.md)

### `you`

```
// Warning: the qt_sink won't be notified if the target widget is destroyed.
// If the widget's lifetime can be shorter than the logger's one, you sho...
```

[↑ Back to docs](qt_sinks_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
