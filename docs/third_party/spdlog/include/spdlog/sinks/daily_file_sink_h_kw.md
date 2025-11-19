# Keywords Index: daily_file_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/daily_file_sink.h`
**Total Keywords:** 234

---


## A

### `ago`

```

    // Delete the file N rotations ago.
    // Throw spdlog_ex on failure to delete the old file.
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `and`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `applied`

```
 * Note that old log files from previous executions will not be deleted by this class,
 * rotation and deletion is only applied while the program is r...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `auto`

```
 * Usages:
 *    auto sink =
 * std::make_shared<spdlog::sinks::daily_file_format_sink_mt>("myapp-%Y-%m-%d:%H:%M:%S.log", hour,
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## B

### `base_filename`

```
    // create daily file sink which rotates on given time
    daily_file_sink(filename_t base_filename,
                    int rotation_hour,
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `base_filename_`

```
                    const file_event_handlers &event_handlers = {})
        : base_filename_(std::move(base_filename)),
          rotation_h_(rotation...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `base_sink`

```
#include <spdlog/fmt/fmt.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `based`

```
/*
 * Rotating file sink based on date.
 * If truncate != false , the created file will be truncated.
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `basename`

```
/*
 * Generator of daily log file names in format basename.YYYY-MM-DD.ext
 */
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `because`

```

        // Do the cleaning only at the end because it might throw on failure.
        if (should_rotate && max_files_ > 0) {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `bool`

```
                    int rotation_minute,
                    bool truncate = false,
                    uint16_t max_files = 0,
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `break`

```
            if (!path_exists(filename)) {
                break;
            }
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `Create`

```
struct daily_filename_calculator {
    // Create filename for the form basename.YYYY-MM-DD
    static filename_t calc_filename(const filename_t &filen...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `c_str`

```
#endif
        stream << std::put_time(&now_tm, file_path.c_str());
        return stream.str();
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `calc_filename`

```
    // Create filename for the form basename.YYYY-MM-DD
    static filename_t calc_filename(const filename_t &filename, const tm &now_tm) {
        fi...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `chrono`

```
#include <spdlog/details/os.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/fmt/chrono.h>
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `circular_q`

```
#include <spdlog/common.h>
#include <spdlog/details/circular_q.h>
#include <spdlog/details/file_helper.h>
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `class`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `cleaning`

```

        // Do the cleaning only at the end because it might throw on failure.
        if (should_rotate && max_files_ > 0) {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/details/circular_q.h>
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `const`

```
    // Create filename for the form basename.YYYY-MM-DD
    static filename_t calc_filename(const filename_t &filename, const tm &now_tm) {
        fi...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `create`

```
 * Rotating file sink based on date.
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `created`

```
 * Rotating file sink based on date.
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `cstdio`

```
#include <chrono>
#include <cstdio>
#include <iomanip>
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `ctor`

```
#include <spdlog/details/os.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/fmt/chrono.h>
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `current_file`

```

        filename_t current_file = file_helper_.filename();
        if (filenames_q_.full()) {
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## D

### `Delete`

```

    // Delete the file N rotations ago.
    // Throw spdlog_ex on failure to delete the old file.
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `daily`

```
/*
 * Generator of daily log file names in format basename.YYYY-MM-DD.ext
 */
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `daily_file_format_sink_mt`

```
 *    auto sink =
 * std::make_shared<spdlog::sinks::daily_file_format_sink_mt>("myapp-%Y-%m-%d:%H:%M:%S.log", hour,
 * minute);" auto logger = spdlog...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `daily_file_format_sink_st`

```
using daily_file_format_sink_mt = daily_file_sink<std::mutex, daily_filename_format_calculator>;
using daily_file_format_sink_st =
    daily_file_sink...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `daily_file_sink`

```
template <typename Mutex, typename FileNameCalc = daily_filename_calculator>
class daily_file_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `daily_file_sink_mt`

```

using daily_file_sink_mt = daily_file_sink<std::mutex>;
using daily_file_sink_st = daily_file_sink<details::null_mutex>;
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `daily_file_sink_st`

```
using daily_file_sink_mt = daily_file_sink<std::mutex>;
using daily_file_sink_st = daily_file_sink<details::null_mutex>;
using daily_file_format_sink_...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `daily_filename_calculator`

```
 */
struct daily_filename_calculator {
    // Create filename for the form basename.YYYY-MM-DD
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `daily_filename_format_calculator`

```
 */
struct daily_filename_format_calculator {
    static filename_t calc_filename(const filename_t &file_path, const tm &now_tm) {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `daily_logger_format_mt`

```
 * std::make_shared<spdlog::sinks::daily_file_format_sink_mt>("myapp-%Y-%m-%d:%H:%M:%S.log", hour,
 * minute);" auto logger = spdlog::daily_logger_for...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `daily_logger_format_st`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> daily_logger_format_st(
    const std::string &logger_name,
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `daily_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> daily_logger_mt(const std::string &logger_name,
             ...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `daily_logger_st`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> daily_logger_st(const std::string &logger_name,
             ...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `date`

```
/*
 * Rotating file sink based on date.
 * If truncate != false , the created file will be truncated.
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `defined`

```
    static filename_t calc_filename(const filename_t &file_path, const tm &now_tm) {
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILENAMES)
        st...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `delete`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `delete_old_`

```
        if (should_rotate && max_files_ > 0) {
            delete_old_();
        }
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `deleted`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `deletion`

```
 * Note that old log files from previous executions will not be deleted by this class,
 * rotation and deletion is only applied while the program is r...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `details`

```
#include <spdlog/common.h>
#include <spdlog/details/circular_q.h>
#include <spdlog/details/file_helper.h>
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## E

### `else`

```
        std::wstringstream stream;
#else
        std::stringstream stream;
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `emplace_back`

```
            }
            filenames.emplace_back(filename);
            now -= std::chrono::hours(24);
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `end`

```
        std::stringstream stream;
#endif
        stream << std::put_time(&now_tm, file_path.c_str());
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `endif`

```
        std::stringstream stream;
#endif
        stream << std::put_time(&now_tm, file_path.c_str());
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `errno`

```
                throw_spdlog_ex("Failed removing daily file " + filename_to_str(old_filename),
                                errno);
            }
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `event_handlers`

```
                    uint16_t max_files = 0,
                    const file_event_handlers &event_handlers = {})
        : base_filename_(std::move(bas...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `executions`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `ext`

```
/*
 * Generator of daily log file names in format basename.YYYY-MM-DD.ext
 */
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## F

### `Factory`

```
//
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> daily_logger_mt(const std::string &logger_name,
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `Failed`

```
                filenames_q_.push_back(std::move(current_file));
                throw_spdlog_ex("Failed removing daily file " + filename_to_str(old_f...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `FileNameCalc`

```
 */
template <typename Mutex, typename FileNameCalc = daily_filename_calculator>
class daily_file_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `factory`

```
#include <spdlog/details/os.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/fmt/chrono.h>
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `failure`

```

        // Do the cleaning only at the end because it might throw on failure.
        if (should_rotate && max_files_ > 0) {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `false`

```
 * Rotating file sink based on date.
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `file`

```
#include <spdlog/details/circular_q.h>
#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `file_event_handlers`

```
                    uint16_t max_files = 0,
                    const file_event_handlers &event_handlers = {})
        : base_filename_(std::move(bas...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `file_helper`

```
#include <spdlog/details/circular_q.h>
#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `file_helper_`

```
          rotation_m_(rotation_minute),
          file_helper_{event_handlers},
          truncate_(truncate),
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `file_path`

```
struct daily_filename_format_calculator {
    static filename_t calc_filename(const filename_t &file_path, const tm &now_tm) {
#if defined(_WIN32) && ...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `filename`

```
 */
struct daily_filename_calculator {
    // Create filename for the form basename.YYYY-MM-DD
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `filename_t`

```
    // Create filename for the form basename.YYYY-MM-DD
    static filename_t calc_filename(const filename_t &filename, const tm &now_tm) {
        fi...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `filename_to_str`

```
    void delete_old_() {
        using details::os::filename_to_str;
        using details::os::remove_if_exists;
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `filenames`

```
          max_files_(max_files),
          filenames_q_() {
        if (rotation_hour < 0 || rotation_hour > 23 || rotation_minute < 0 ||
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `filenames_q_`

```
          max_files_(max_files),
          filenames_q_() {
        if (rotation_hour < 0 || rotation_hour > 23 || rotation_minute < 0 ||
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `files`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `final`

```
template <typename Mutex, typename FileNameCalc = daily_filename_calculator>
class daily_file_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `flush`

```

    void flush_() override { file_helper_.flush(); }

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `flush_`

```

    void flush_() override { file_helper_.flush(); }

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `fmt`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/fmt/chrono.h>
#include <spdlog/fmt/fmt.h>
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `fmt_lib`

```
        std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
        return fmt_lib::format(SPDLOG_FMT_STRING(SPDLOG_FILENAME...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `for`

```
/*
 * Generator of daily log file names in format basename.YYYY-MM-DD.ext
 */
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `form`

```
/*
 * Generator of daily log file names in format basename.YYYY-MM-DD.ext
 */
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `format`

```
/*
 * Generator of daily log file names in format basename.YYYY-MM-DD.ext
 */
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `formatted`

```
        }
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `formatter_`

```
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
        file_helper_.write(formatted);
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `from`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `from_time_t`

```
        date.tm_sec = 0;
        auto rotation_time = log_clock::from_time_t(std::mktime(&date));
        if (rotation_time > now) {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `front`

```
        if (filenames_q_.full()) {
            auto old_filename = std::move(filenames_q_.front());
            filenames_q_.pop_front();
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `full`

```
        filename_t current_file = file_helper_.filename();
        if (filenames_q_.full()) {
            auto old_filename = std::move(filenames_q_.f...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `functions`

```
//
// factory functions
//
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `Generator`

```
/*
 * Generator of daily log file names in format basename.YYYY-MM-DD.ext
 */
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `given`

```
public:
    // create daily file sink which rotates on given time
    daily_file_sink(filename_t base_filename,
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## H

### `hour`

```
 *    auto sink =
 * std::make_shared<spdlog::sinks::daily_file_format_sink_mt>("myapp-%Y-%m-%d:%H:%M:%S.log", hour,
 * minute);" auto logger = spdlog...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `hours`

```
            filenames.emplace_back(filename);
            now -= std::chrono::hours(24);
        }
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](daily_file_sink_h_docs.md)


## I

### `Invalid`

```
            rotation_minute > 59) {
            throw_spdlog_ex("daily_file_sink: Invalid rotation time in ctor");
        }
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `include`

```

#include <spdlog/common.h>
#include <spdlog/details/circular_q.h>
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `init_filenames_q_`

```
        if (max_files_ > 0) {
            init_filenames_q_();
        }
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `inline`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> daily_logger_mt(const std::string &logger_name,
             ...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `int`

```
    daily_file_sink(filename_t base_filename,
                    int rotation_hour,
                    int rotation_minute,
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `iomanip`

```
#include <cstdio>
#include <iomanip>
#include <mutex>
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `iter`

```
        }
        for (auto iter = filenames.rbegin(); iter != filenames.rend(); ++iter) {
            filenames_q_.push_back(std::move(*iter));
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `last`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `localtime`

```
        time_t tnow = log_clock::to_time_t(tp);
        return spdlog::details::os::localtime(tnow);
    }
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `lock`

```

        auto now = log_clock::now();
        auto filename = FileNameCalc::calc_filename(base_filename_, now_tm(now));
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `lock_guard`

```
    filename_t filename() {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        return file_helper_.filename();
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `log_clock`

```

        auto now = log_clock::now();
        auto filename = FileNameCalc::calc_filename(base_filename_, now_tm(now));
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `log_msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        auto time = msg.time;
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `logger`

```
 * std::make_shared<spdlog::sinks::daily_file_format_sink_mt>("myapp-%Y-%m-%d:%H:%M:%S.log", hour,
 * minute);" auto logger = spdlog::daily_logger_for...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `logger_name`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> daily_logger_mt(const std::string &logger_name,
             ...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `loggername`

```
 * std::make_shared<spdlog::sinks::daily_file_format_sink_mt>("myapp-%Y-%m-%d:%H:%M:%S.log", hour,
 * minute);" auto logger = spdlog::daily_logger_for...
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `Mutex`

```
 */
template <typename Mutex, typename FileNameCalc = daily_filename_calculator>
class daily_file_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `make_shared`

```
 *    auto sink =
 * std::make_shared<spdlog::sinks::daily_file_format_sink_mt>("myapp-%Y-%m-%d:%H:%M:%S.log", hour,
 * minute);" auto logger = spdlog...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `max_files`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `max_files_`

```
          truncate_(truncate),
          max_files_(max_files),
          filenames_q_() {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `memory_buf_t`

```
        }
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `might`

```

        // Do the cleaning only at the end because it might throw on failure.
        if (should_rotate && max_files_ > 0) {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `minute`

```
 * std::make_shared<spdlog::sinks::daily_file_format_sink_mt>("myapp-%Y-%m-%d:%H:%M:%S.log", hour,
 * minute);" auto logger = spdlog::daily_logger_for...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `mktime`

```
        date.tm_sec = 0;
        auto rotation_time = log_clock::from_time_t(std::mktime(&date));
        if (rotation_time > now) {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `move`

```
                    const file_event_handlers &event_handlers = {})
        : base_filename_(std::move(base_filename)),
          rotation_h_(rotation...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        auto time = msg.time;
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `mutex`

```
#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `mutex_`

```
    filename_t filename() {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        return file_helper_.filename();
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `myapp`

```
 *    auto sink =
 * std::make_shared<spdlog::sinks::daily_file_format_sink_mt>("myapp-%Y-%m-%d:%H:%M:%S.log", hour,
 * minute);" auto logger = spdlog...
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## N

### `Note`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `names`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `next_rotation_tp_`

```
        file_helper_.open(filename, truncate_);
        rotation_tp_ = next_rotation_tp_();

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `not`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `now`

```
    // Create filename for the form basename.YYYY-MM-DD
    static filename_t calc_filename(const filename_t &filename, const tm &now_tm) {
        fi...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `now_tm`

```
    // Create filename for the form basename.YYYY-MM-DD
    static filename_t calc_filename(const filename_t &filename, const tm &now_tm) {
        fi...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `null_mutex`

```
#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## O

### `old`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `old_filename`

```
        if (filenames_q_.full()) {
            auto old_filename = std::move(filenames_q_.front());
            filenames_q_.pop_front();
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `only`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `open`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `override`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        auto time = msg.time;
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## P

### `path_exists`

```
    void init_filenames_q_() {
        using details::os::path_exists;

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `pop_front`

```
            auto old_filename = std::move(filenames_q_.front());
            filenames_q_.pop_front();
            bool ok = remove_if_exists(old_file...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `previous`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `private`

```

private:
    void init_filenames_q_() {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `program`

```
 * Note that old log files from previous executions will not be deleted by this class,
 * rotation and deletion is only applied while the program is r...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `public`

```
template <typename Mutex, typename FileNameCalc = daily_filename_calculator>
class daily_file_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `push_back`

```
        for (auto iter = filenames.rbegin(); iter != filenames.rend(); ++iter) {
            filenames_q_.push_back(std::move(*iter));
        }
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `put_time`

```
#endif
        stream << std::put_time(&now_tm, file_path.c_str());
        return stream.str();
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## R

### `Rotating`

```
/*
 * Rotating file sink based on date.
 * If truncate != false , the created file will be truncated.
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `rbegin`

```
        }
        for (auto iter = filenames.rbegin(); iter != filenames.rend(); ++iter) {
            filenames_q_.push_back(std::move(*iter));
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `remove_if_exists`

```
        using details::os::filename_to_str;
        using details::os::remove_if_exists;

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `removing`

```
                filenames_q_.push_back(std::move(current_file));
                throw_spdlog_ex("Failed removing daily file " + filename_to_str(old_f...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `rend`

```
        }
        for (auto iter = filenames.rbegin(); iter != filenames.rend(); ++iter) {
            filenames_q_.push_back(std::move(*iter));
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `retain`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `return`

```
        std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
        return fmt_lib::format(SPDLOG_FMT_STRING(SPDLOG_FILENAME...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `rotates`

```
public:
    // create daily file sink which rotates on given time
    daily_file_sink(filename_t base_filename,
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `rotation`

```
 * Note that old log files from previous executions will not be deleted by this class,
 * rotation and deletion is only applied while the program is r...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `rotation_h_`

```
        : base_filename_(std::move(base_filename)),
          rotation_h_(rotation_hour),
          rotation_m_(rotation_minute),
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `rotation_hour`

```
    daily_file_sink(filename_t base_filename,
                    int rotation_hour,
                    int rotation_minute,
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `rotation_m_`

```
          rotation_h_(rotation_hour),
          rotation_m_(rotation_minute),
          file_helper_{event_handlers},
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `rotation_minute`

```
                    int rotation_hour,
                    int rotation_minute,
                    bool truncate = false,
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `rotation_time`

```
        date.tm_sec = 0;
        auto rotation_time = log_clock::from_time_t(std::mktime(&date));
        if (rotation_time > now) {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `rotation_tp_`

```
        file_helper_.open(filename, truncate_);
        rotation_tp_ = next_rotation_tp_();

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `rotations`

```

    // Delete the file N rotations ago.
    // Throw spdlog_ex on failure to delete the old file.
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `running`

```
 * Note that old log files from previous executions will not be deleted by this class,
 * rotation and deletion is only applied while the program is r...
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## S

### `SPDLOG_FILENAME_T`

```
        std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
        return fmt_lib::format(SPDLOG_FMT_STRING(SPDLOG_FILENAME...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `SPDLOG_FMT_STRING`

```
        std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
        return fmt_lib::format(SPDLOG_FMT_STRING(SPDLOG_FILENAME...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `SPDLOG_WCHAR_FILENAMES`

```
    static filename_t calc_filename(const filename_t &file_path, const tm &now_tm) {
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILENAMES)
        st...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `shared_ptr`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> daily_logger_mt(const std::string &logger_name,
             ...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `should_rotate`

```
        auto time = msg.time;
        bool should_rotate = time >= rotation_tp_;
        if (should_rotate) {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `sink`

```
#include <spdlog/fmt/fmt.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        auto time = msg.time;
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `sinks`

```
#include <spdlog/fmt/fmt.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `size`

```

        filenames_q_ = details::circular_q<filename_t>(static_cast<size_t>(max_files_));
        std::vector<filename_t> filenames;
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `size_t`

```

        filenames_q_ = details::circular_q<filename_t>(static_cast<size_t>(max_files_));
        std::vector<filename_t> filenames;
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `spdlog_ex`

```
            rotation_minute > 59) {
            throw_spdlog_ex("daily_file_sink: Invalid rotation time in ctor");
        }
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `split_by_extension`

```
        filename_t basename, ext;
        std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
        return fmt_lib::format...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `sstream`

```
#include <mutex>
#include <sstream>
#include <string>
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `static`

```
    // Create filename for the form basename.YYYY-MM-DD
    static filename_t calc_filename(const filename_t &filename, const tm &now_tm) {
        fi...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `static_cast`

```

        filenames_q_ = details::circular_q<filename_t>(static_cast<size_t>(max_files_));
        std::vector<filename_t> filenames;
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `std`

```
#include <chrono>
#include <cstdio>
#include <iomanip>
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `str`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `stream`

```
#include <mutex>
#include <sstream>
#include <string>
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `strftime`

```
/*
 * Generator of daily log file names with strftime format.
 * Usages:
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `string`

```
#include <sstream>
#include <string>

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `stringstream`

```
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILENAMES)
        std::wstringstream stream;
#else
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `struct`

```
 */
struct daily_filename_calculator {
    // Create filename for the form basename.YYYY-MM-DD
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `synchronous_factory`

```
#include <spdlog/details/os.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/fmt/chrono.h>
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## T

### `Throw`

```
    // Delete the file N rotations ago.
    // Throw spdlog_ex on failure to delete the old file.
    void delete_old_() {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `template`

```
 */
template <typename Mutex, typename FileNameCalc = daily_filename_calculator>
class daily_file_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `that`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `this`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `throw`

```
            rotation_minute > 59) {
            throw_spdlog_ex("daily_file_sink: Invalid rotation time in ctor");
        }
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `throw_spdlog_ex`

```
            rotation_minute > 59) {
            throw_spdlog_ex("daily_file_sink: Invalid rotation time in ctor");
        }
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `tie`

```
        filename_t basename, ext;
        std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
        return fmt_lib::format...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `time`

```
/*
 * Generator of daily log file names with strftime format.
 * Usages:
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `time_point`

```

    tm now_tm(log_clock::time_point tp) {
        time_t tnow = log_clock::to_time_t(tp);
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `time_t`

```
    tm now_tm(log_clock::time_point tp) {
        time_t tnow = log_clock::to_time_t(tp);
        return spdlog::details::os::localtime(tnow);
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `tm`

```
    // Create filename for the form basename.YYYY-MM-DD
    static filename_t calc_filename(const filename_t &filename, const tm &now_tm) {
        fi...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `tm_hour`

```
        tm date = now_tm(now);
        date.tm_hour = rotation_h_;
        date.tm_min = rotation_m_;
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `tm_mday`

```
        return fmt_lib::format(SPDLOG_FMT_STRING(SPDLOG_FILENAME_T("{}_{:04d}-{:02d}-{:02d}{}")),
                               basename, now_tm.tm_y...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `tm_min`

```
        date.tm_hour = rotation_h_;
        date.tm_min = rotation_m_;
        date.tm_sec = 0;
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `tm_mon`

```
        return fmt_lib::format(SPDLOG_FMT_STRING(SPDLOG_FILENAME_T("{}_{:04d}-{:02d}-{:02d}{}")),
                               basename, now_tm.tm_y...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `tm_sec`

```
        date.tm_min = rotation_m_;
        date.tm_sec = 0;
        auto rotation_time = log_clock::from_time_t(std::mktime(&date));
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `tm_year`

```
        return fmt_lib::format(SPDLOG_FMT_STRING(SPDLOG_FILENAME_T("{}_{:04d}-{:02d}-{:02d}{}")),
                               basename, now_tm.tm_y...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `tnow`

```
    tm now_tm(log_clock::time_point tp) {
        time_t tnow = log_clock::to_time_t(tp);
        return spdlog::details::os::localtime(tnow);
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `to_time_t`

```
    tm now_tm(log_clock::time_point tp) {
        time_t tnow = log_clock::to_time_t(tp);
        return spdlog::details::os::localtime(tnow);
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `truncate`

```
 * Rotating file sink based on date.
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `truncate_`

```
          file_helper_{event_handlers},
          truncate_(truncate),
          max_files_(max_files),
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `truncated`

```
 * Rotating file sink based on date.
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `typename`

```
 */
template <typename Mutex, typename FileNameCalc = daily_filename_calculator>
class daily_file_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## U

### `Usages`

```
 * Generator of daily log file names with strftime format.
 * Usages:
 *    auto sink =
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `uint16_t`

```
                    bool truncate = false,
                    uint16_t max_files = 0,
                    const file_event_handlers &event_handlers =...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `using`

```
    void init_filenames_q_() {
        using details::os::path_exists;

```

[↑ Back to docs](daily_file_sink_h_docs.md)


## V

### `vector`

```
        filenames_q_ = details::circular_q<filename_t>(static_cast<size_t>(max_files_));
        std::vector<filename_t> filenames;
        auto now =...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `void`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        auto time = msg.time;
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## W

### `which`

```
public:
    // create daily file sink which rotates on given time
    daily_file_sink(filename_t base_filename,
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `while`

```
 * Note that old log files from previous executions will not be deleted by this class,
 * rotation and deletion is only applied while the program is r...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `will`

```
 * Rotating file sink based on date.
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files...
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `with`

```
/*
 * Generator of daily log file names with strftime format.
 * Usages:
```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `write`

```
        base_sink<Mutex>::formatter_->format(msg, formatted);
        file_helper_.write(formatted);

```

[↑ Back to docs](daily_file_sink_h_docs.md)

### `wstringstream`

```
#if defined(_WIN32) && defined(SPDLOG_WCHAR_FILENAMES)
        std::wstringstream stream;
#else
```

[↑ Back to docs](daily_file_sink_h_docs.md)


## Y

### `YYYY`

```
/*
 * Generator of daily log file names in format basename.YYYY-MM-DD.ext
 */
```

[↑ Back to docs](daily_file_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
