# Keywords Index: hourly_file_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/hourly_file_sink.h`
**Total Keywords:** 205

---


## A

### `ago`

```

    // Delete the file N rotations ago.
    // Throw spdlog_ex on failure to delete the old file.
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `and`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `applied`

```
 * Note that old log files from previous executions will not be deleted by this class,
 * rotation and deletion is only applied while the program is r...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `auto`

```
          filenames_q_() {
        auto now = log_clock::now();
        auto filename = FileNameCalc::calc_filename(base_filename_, now_tm(now));
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## B

### `base_filename`

```
    // create hourly file sink which rotates on given time
    hourly_file_sink(filename_t base_filename,
                     bool truncate = false,
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `base_filename_`

```
                     const file_event_handlers &event_handlers = {})
        : base_filename_(std::move(base_filename)),
          file_helper_{event_...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `base_sink`

```
#include <spdlog/fmt/fmt.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `based`

```
/*
 * Rotating file sink based on time.
 * If truncate != false , the created file will be truncated.
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `basename`

```
/*
 * Generator of Hourly log file names in format basename.YYYY-MM-DD-HH.ext
 */
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `because`

```

        // Do the cleaning only at the end because it might throw on failure.
        if (should_rotate && max_files_ > 0) {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `bool`

```
    hourly_file_sink(filename_t base_filename,
                     bool truncate = false,
                     uint16_t max_files = 0,
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `break`

```
            if (!path_exists(filename)) {
                break;
            }
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `Create`

```
struct hourly_filename_calculator {
    // Create filename for the form basename.YYYY-MM-DD-H
    static filename_t calc_filename(const filename_t &fi...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `calc_filename`

```
    // Create filename for the form basename.YYYY-MM-DD-H
    static filename_t calc_filename(const filename_t &filename, const tm &now_tm) {
        ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `chrono`

```
#include <spdlog/details/os.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/fmt/fmt.h>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `circular_q`

```
#include <spdlog/common.h>
#include <spdlog/details/circular_q.h>
#include <spdlog/details/file_helper.h>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `class`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `cleaning`

```

        // Do the cleaning only at the end because it might throw on failure.
        if (should_rotate && max_files_ > 0) {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `close`

```
            if (remove_init_file_) {
                file_helper_.close();
                details::os::remove(file_helper_.filename());
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/details/circular_q.h>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `const`

```
    // Create filename for the form basename.YYYY-MM-DD-H
    static filename_t calc_filename(const filename_t &filename, const tm &now_tm) {
        ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `create`

```
 * Rotating file sink based on time.
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `created`

```
 * Rotating file sink based on time.
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `cstdio`

```
#include <chrono>
#include <cstdio>
#include <ctime>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `ctime`

```
#include <cstdio>
#include <ctime>
#include <mutex>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `current_file`

```

        filename_t current_file = file_helper_.filename();
        if (filenames_q_.full()) {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## D

### `Delete`

```

    // Delete the file N rotations ago.
    // Throw spdlog_ex on failure to delete the old file.
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `date`

```
        auto now = log_clock::now();
        tm date = now_tm(now);
        date.tm_min = 0;
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `delete`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `delete_old_`

```
        if (should_rotate && max_files_ > 0) {
            delete_old_();
        }
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `deleted`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `deletion`

```
 * Note that old log files from previous executions will not be deleted by this class,
 * rotation and deletion is only applied while the program is r...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `details`

```
#include <spdlog/common.h>
#include <spdlog/details/circular_q.h>
#include <spdlog/details/file_helper.h>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## E

### `emplace_back`

```
            }
            filenames.emplace_back(filename);
            now -= std::chrono::hours(1);
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `end`

```

        // Do the cleaning only at the end because it might throw on failure.
        if (should_rotate && max_files_ > 0) {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `errno`

```
                SPDLOG_THROW(spdlog_ex(
                    "Failed removing hourly file " + filename_to_str(old_filename), errno));
            }
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `event_handlers`

```
                     uint16_t max_files = 0,
                     const file_event_handlers &event_handlers = {})
        : base_filename_(std::move(b...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `executions`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `ext`

```
/*
 * Generator of Hourly log file names in format basename.YYYY-MM-DD-HH.ext
 */
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## F

### `Factory`

```
//
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> hourly_logger_mt(const std::string &logger_name,
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `Failed`

```
                SPDLOG_THROW(spdlog_ex(
                    "Failed removing hourly file " + filename_to_str(old_filename), errno));
            }
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `FileNameCalc`

```
 */
template <typename Mutex, typename FileNameCalc = hourly_filename_calculator>
class hourly_file_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `factory`

```
#include <spdlog/details/os.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/fmt/fmt.h>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `failure`

```

        // Do the cleaning only at the end because it might throw on failure.
        if (should_rotate && max_files_ > 0) {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `false`

```
 * Rotating file sink based on time.
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `file`

```
#include <spdlog/details/circular_q.h>
#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `file_event_handlers`

```
                     uint16_t max_files = 0,
                     const file_event_handlers &event_handlers = {})
        : base_filename_(std::move(b...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `file_helper`

```
#include <spdlog/details/circular_q.h>
#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `file_helper_`

```
        : base_filename_(std::move(base_filename)),
          file_helper_{event_handlers},
          truncate_(truncate),
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `filename`

```
 */
struct hourly_filename_calculator {
    // Create filename for the form basename.YYYY-MM-DD-H
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `filename_t`

```
    // Create filename for the form basename.YYYY-MM-DD-H
    static filename_t calc_filename(const filename_t &filename, const tm &now_tm) {
        ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `filename_to_str`

```
    void delete_old_() {
        using details::os::filename_to_str;
        using details::os::remove_if_exists;
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `filenames`

```
          max_files_(max_files),
          filenames_q_() {
        auto now = log_clock::now();
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `filenames_q_`

```
          max_files_(max_files),
          filenames_q_() {
        auto now = log_clock::now();
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `files`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `final`

```
template <typename Mutex, typename FileNameCalc = hourly_filename_calculator>
class hourly_file_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `flush`

```

    void flush_() override { file_helper_.flush(); }

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `flush_`

```

    void flush_() override { file_helper_.flush(); }

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `fmt`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/fmt/fmt.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `fmt_lib`

```
        std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
        return fmt_lib::format(SPDLOG_FILENAME_T("{}_{:04d}-{:02...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `for`

```
/*
 * Generator of Hourly log file names in format basename.YYYY-MM-DD-HH.ext
 */
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `form`

```
/*
 * Generator of Hourly log file names in format basename.YYYY-MM-DD-HH.ext
 */
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `format`

```
/*
 * Generator of Hourly log file names in format basename.YYYY-MM-DD-HH.ext
 */
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `formatted`

```
        remove_init_file_ = false;
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `formatter_`

```
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
        file_helper_.write(formatted);
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `from`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `from_time_t`

```
        date.tm_sec = 0;
        auto rotation_time = log_clock::from_time_t(std::mktime(&date));
        if (rotation_time > now) {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `front`

```
        if (filenames_q_.full()) {
            auto old_filename = std::move(filenames_q_.front());
            filenames_q_.pop_front();
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `full`

```
        filename_t current_file = file_helper_.filename();
        if (filenames_q_.full()) {
            auto old_filename = std::move(filenames_q_.f...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `functions`

```
//
// factory functions
//
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `Generator`

```
/*
 * Generator of Hourly log file names in format basename.YYYY-MM-DD-HH.ext
 */
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `given`

```
public:
    // create hourly file sink which rotates on given time
    hourly_file_sink(filename_t base_filename,
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## H

### `Hourly`

```
/*
 * Generator of Hourly log file names in format basename.YYYY-MM-DD-HH.ext
 */
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `hourly`

```
 */
struct hourly_filename_calculator {
    // Create filename for the form basename.YYYY-MM-DD-H
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `hourly_file_sink`

```
template <typename Mutex, typename FileNameCalc = hourly_filename_calculator>
class hourly_file_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `hourly_file_sink_mt`

```

using hourly_file_sink_mt = hourly_file_sink<std::mutex>;
using hourly_file_sink_st = hourly_file_sink<details::null_mutex>;
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `hourly_file_sink_st`

```
using hourly_file_sink_mt = hourly_file_sink<std::mutex>;
using hourly_file_sink_st = hourly_file_sink<details::null_mutex>;

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `hourly_filename_calculator`

```
 */
struct hourly_filename_calculator {
    // Create filename for the form basename.YYYY-MM-DD-H
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `hourly_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> hourly_logger_mt(const std::string &logger_name,
            ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `hourly_logger_st`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> hourly_logger_st(const std::string &logger_name,
            ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `hours`

```
            filenames.emplace_back(filename);
            now -= std::chrono::hours(1);
        }
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## I

### `include`

```

#include <spdlog/common.h>
#include <spdlog/details/circular_q.h>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `init_filenames_q_`

```
        if (max_files_ > 0) {
            init_filenames_q_();
        }
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `inline`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> hourly_logger_mt(const std::string &logger_name,
            ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `iter`

```
        }
        for (auto iter = filenames.rbegin(); iter != filenames.rend(); ++iter) {
            filenames_q_.push_back(std::move(*iter));
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `last`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `localtime`

```
        time_t tnow = log_clock::to_time_t(tp);
        return spdlog::details::os::localtime(tnow);
    }
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `lock`

```
          filenames_q_() {
        auto now = log_clock::now();
        auto filename = FileNameCalc::calc_filename(base_filename_, now_tm(now));
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `lock_guard`

```
    filename_t filename() {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        return file_helper_.filename();
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `log_clock`

```
          filenames_q_() {
        auto now = log_clock::now();
        auto filename = FileNameCalc::calc_filename(base_filename_, now_tm(now));
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `log_msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        auto time = msg.time;
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `logger`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> hourly_logger_mt(const std::string &logger_name,
            ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `logger_name`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> hourly_logger_mt(const std::string &logger_name,
            ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `Mutex`

```
 */
template <typename Mutex, typename FileNameCalc = hourly_filename_calculator>
class hourly_file_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `max_files`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `max_files_`

```
          truncate_(truncate),
          max_files_(max_files),
          filenames_q_() {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `memory_buf_t`

```
        remove_init_file_ = false;
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `might`

```

        // Do the cleaning only at the end because it might throw on failure.
        if (should_rotate && max_files_ > 0) {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `mktime`

```
        date.tm_sec = 0;
        auto rotation_time = log_clock::from_time_t(std::mktime(&date));
        if (rotation_time > now) {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `move`

```
                     const file_event_handlers &event_handlers = {})
        : base_filename_(std::move(base_filename)),
          file_helper_{event_...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        auto time = msg.time;
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `mutex`

```
#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `mutex_`

```
    filename_t filename() {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        return file_helper_.filename();
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## N

### `Note`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `names`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `next_rotation_tp_`

```
        remove_init_file_ = file_helper_.size() == 0;
        rotation_tp_ = next_rotation_tp_();

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `not`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `now`

```
    // Create filename for the form basename.YYYY-MM-DD-H
    static filename_t calc_filename(const filename_t &filename, const tm &now_tm) {
        ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `now_tm`

```
    // Create filename for the form basename.YYYY-MM-DD-H
    static filename_t calc_filename(const filename_t &filename, const tm &now_tm) {
        ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `null_mutex`

```
#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## O

### `old`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `old_filename`

```
        if (filenames_q_.full()) {
            auto old_filename = std::move(filenames_q_.front());
            filenames_q_.pop_front();
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `only`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `open`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `override`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        auto time = msg.time;
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## P

### `path_exists`

```
    void init_filenames_q_() {
        using details::os::path_exists;

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `pop_front`

```
            auto old_filename = std::move(filenames_q_.front());
            filenames_q_.pop_front();
            bool ok = remove_if_exists(old_file...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `previous`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `private`

```

private:
    void init_filenames_q_() {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `program`

```
 * Note that old log files from previous executions will not be deleted by this class,
 * rotation and deletion is only applied while the program is r...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `public`

```
template <typename Mutex, typename FileNameCalc = hourly_filename_calculator>
class hourly_file_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `push_back`

```
        for (auto iter = filenames.rbegin(); iter != filenames.rend(); ++iter) {
            filenames_q_.push_back(std::move(*iter));
        }
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## R

### `Rotating`

```
/*
 * Rotating file sink based on time.
 * If truncate != false , the created file will be truncated.
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `rbegin`

```
        }
        for (auto iter = filenames.rbegin(); iter != filenames.rend(); ++iter) {
            filenames_q_.push_back(std::move(*iter));
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `remove`

```
        file_helper_.open(filename, truncate_);
        remove_init_file_ = file_helper_.size() == 0;
        rotation_tp_ = next_rotation_tp_();
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `remove_if_exists`

```
        using details::os::filename_to_str;
        using details::os::remove_if_exists;

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `remove_init_file_`

```
        file_helper_.open(filename, truncate_);
        remove_init_file_ = file_helper_.size() == 0;
        rotation_tp_ = next_rotation_tp_();
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `removing`

```
                SPDLOG_THROW(spdlog_ex(
                    "Failed removing hourly file " + filename_to_str(old_filename), errno));
            }
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `rend`

```
        }
        for (auto iter = filenames.rbegin(); iter != filenames.rend(); ++iter) {
            filenames_q_.push_back(std::move(*iter));
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `retain`

```
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that ol...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `return`

```
        std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
        return fmt_lib::format(SPDLOG_FILENAME_T("{}_{:04d}-{:02...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `rotates`

```
public:
    // create hourly file sink which rotates on given time
    hourly_file_sink(filename_t base_filename,
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `rotation`

```
 * Note that old log files from previous executions will not be deleted by this class,
 * rotation and deletion is only applied while the program is r...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `rotation_time`

```
        date.tm_sec = 0;
        auto rotation_time = log_clock::from_time_t(std::mktime(&date));
        if (rotation_time > now) {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `rotation_tp_`

```
        remove_init_file_ = file_helper_.size() == 0;
        rotation_tp_ = next_rotation_tp_();

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `rotations`

```

    // Delete the file N rotations ago.
    // Throw spdlog_ex on failure to delete the old file.
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `running`

```
 * Note that old log files from previous executions will not be deleted by this class,
 * rotation and deletion is only applied while the program is r...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## S

### `SPDLOG_FILENAME_T`

```
        std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
        return fmt_lib::format(SPDLOG_FILENAME_T("{}_{:04d}-{:02...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `SPDLOG_THROW`

```
                filenames_q_.push_back(std::move(current_file));
                SPDLOG_THROW(spdlog_ex(
                    "Failed removing hourly f...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `shared_ptr`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> hourly_logger_mt(const std::string &logger_name,
            ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `should_rotate`

```
        auto time = msg.time;
        bool should_rotate = time >= rotation_tp_;
        if (should_rotate) {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `sink`

```
#include <spdlog/fmt/fmt.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        auto time = msg.time;
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `sinks`

```
#include <spdlog/fmt/fmt.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `size`

```
        file_helper_.open(filename, truncate_);
        remove_init_file_ = file_helper_.size() == 0;
        rotation_tp_ = next_rotation_tp_();
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `size_t`

```

        filenames_q_ = details::circular_q<filename_t>(static_cast<size_t>(max_files_));
        std::vector<filename_t> filenames;
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `spdlog_ex`

```
    // Delete the file N rotations ago.
    // Throw spdlog_ex on failure to delete the old file.
    void delete_old_() {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `split_by_extension`

```
        filename_t basename, ext;
        std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
        return fmt_lib::format...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `static`

```
    // Create filename for the form basename.YYYY-MM-DD-H
    static filename_t calc_filename(const filename_t &filename, const tm &now_tm) {
        ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `static_cast`

```

        filenames_q_ = details::circular_q<filename_t>(static_cast<size_t>(max_files_));
        std::vector<filename_t> filenames;
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `std`

```
#include <chrono>
#include <cstdio>
#include <ctime>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `string`

```
#include <mutex>
#include <string>

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `struct`

```
 */
struct hourly_filename_calculator {
    // Create filename for the form basename.YYYY-MM-DD-H
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `synchronous_factory`

```
#include <spdlog/details/os.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/fmt/fmt.h>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## T

### `Throw`

```
    // Delete the file N rotations ago.
    // Throw spdlog_ex on failure to delete the old file.
    void delete_old_() {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `template`

```
 */
template <typename Mutex, typename FileNameCalc = hourly_filename_calculator>
class hourly_file_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `that`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `this`

```
 * If max_files > 0, retain only the last max_files and delete previous.
 * Note that old log files from previous executions will not be deleted by th...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `throw`

```

        // Do the cleaning only at the end because it might throw on failure.
        if (should_rotate && max_files_ > 0) {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `tie`

```
        filename_t basename, ext;
        std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
        return fmt_lib::format...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `time`

```
#include <cstdio>
#include <ctime>
#include <mutex>
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `time_point`

```

    tm now_tm(log_clock::time_point tp) {
        time_t tnow = log_clock::to_time_t(tp);
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `time_t`

```
    tm now_tm(log_clock::time_point tp) {
        time_t tnow = log_clock::to_time_t(tp);
        return spdlog::details::os::localtime(tnow);
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `tm`

```
    // Create filename for the form basename.YYYY-MM-DD-H
    static filename_t calc_filename(const filename_t &filename, const tm &now_tm) {
        ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `tm_hour`

```
                               now_tm.tm_year + 1900, now_tm.tm_mon + 1, now_tm.tm_mday,
                               now_tm.tm_hour, ext);
    }
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `tm_mday`

```
        return fmt_lib::format(SPDLOG_FILENAME_T("{}_{:04d}-{:02d}-{:02d}_{:02d}{}"), basename,
                               now_tm.tm_year + 1900, ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `tm_min`

```
        tm date = now_tm(now);
        date.tm_min = 0;
        date.tm_sec = 0;
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `tm_mon`

```
        return fmt_lib::format(SPDLOG_FILENAME_T("{}_{:04d}-{:02d}-{:02d}_{:02d}{}"), basename,
                               now_tm.tm_year + 1900, ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `tm_sec`

```
        date.tm_min = 0;
        date.tm_sec = 0;
        auto rotation_time = log_clock::from_time_t(std::mktime(&date));
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `tm_year`

```
        return fmt_lib::format(SPDLOG_FILENAME_T("{}_{:04d}-{:02d}-{:02d}_{:02d}{}"), basename,
                               now_tm.tm_year + 1900, ...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `tnow`

```
    tm now_tm(log_clock::time_point tp) {
        time_t tnow = log_clock::to_time_t(tp);
        return spdlog::details::os::localtime(tnow);
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `to_time_t`

```
    tm now_tm(log_clock::time_point tp) {
        time_t tnow = log_clock::to_time_t(tp);
        return spdlog::details::os::localtime(tnow);
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `truncate`

```
 * Rotating file sink based on time.
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `truncate_`

```
          file_helper_{event_handlers},
          truncate_(truncate),
          max_files_(max_files),
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `truncated`

```
 * Rotating file sink based on time.
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `typename`

```
 */
template <typename Mutex, typename FileNameCalc = hourly_filename_calculator>
class hourly_file_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## U

### `uint16_t`

```
                     bool truncate = false,
                     uint16_t max_files = 0,
                     const file_event_handlers &event_handler...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `using`

```
    void init_filenames_q_() {
        using details::os::path_exists;

```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## V

### `vector`

```
        filenames_q_ = details::circular_q<filename_t>(static_cast<size_t>(max_files_));
        std::vector<filename_t> filenames;
        auto now =...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `void`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        auto time = msg.time;
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## W

### `which`

```
public:
    // create hourly file sink which rotates on given time
    hourly_file_sink(filename_t base_filename,
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `while`

```
 * Note that old log files from previous executions will not be deleted by this class,
 * rotation and deletion is only applied while the program is r...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `will`

```
 * Rotating file sink based on time.
 * If truncate != false , the created file will be truncated.
 * If max_files > 0, retain only the last max_files...
```

[↑ Back to docs](hourly_file_sink_h_docs.md)

### `write`

```
        base_sink<Mutex>::formatter_->format(msg, formatted);
        file_helper_.write(formatted);

```

[↑ Back to docs](hourly_file_sink_h_docs.md)


## Y

### `YYYY`

```
/*
 * Generator of Hourly log file names in format basename.YYYY-MM-DD-HH.ext
 */
```

[↑ Back to docs](hourly_file_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
