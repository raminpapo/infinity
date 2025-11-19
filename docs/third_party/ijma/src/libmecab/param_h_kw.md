# Keywords Index: param.h

**Source:** `third_party/ijma/src/libmecab/param.h`
**Total Keywords:** 98

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_h_docs.md)

### `arg`

```
namespace {
template <class Target, class Source>
Target lexical_cast(Source arg) {
```

[↑ Back to docs](param_h_docs.md)

### `arg_description`

```
  const char *default_value;
  const char *arg_description;
  const char *description;
```

[↑ Back to docs](param_h_docs.md)

### `argc`

```
 public:
  bool open(int argc,  char **argv, const Option *opt);
  bool open(const char *arg,  const Option *opt);
```

[↑ Back to docs](param_h_docs.md)

### `argv`

```
 public:
  bool open(int argc,  char **argv, const Option *opt);
  bool open(const char *arg,  const Option *opt);
```

[↑ Back to docs](param_h_docs.md)


## B

### `bool`

```
 public:
  bool open(int argc,  char **argv, const Option *opt);
  bool open(const char *arg,  const Option *opt);
```

[↑ Back to docs](param_h_docs.md)


## C

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](param_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_PARAM_H
```

[↑ Back to docs](param_h_docs.md)

### `c_str`

```

  const char* program_name() const { return system_name_.c_str(); }
  const char *what() { return what_.str(); }
```

[↑ Back to docs](param_h_docs.md)

### `char`

```
struct Option {
  const char *name;
  char        short_name;
```

[↑ Back to docs](param_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](param_h_docs.md)

### `class`

```
namespace {
template <class Target, class Source>
Target lexical_cast(Source arg) {
```

[↑ Back to docs](param_h_docs.md)

### `clear`

```
  bool load(const char *filename);
  void clear();
  const std::vector<std::string>& rest_args() const { return rest_; }
```

[↑ Back to docs](param_h_docs.md)

### `common`

```
#include "scoped_ptr.h"
#include "common.h"

```

[↑ Back to docs](param_h_docs.md)

### `conf_`

```
 private:
  std::map<std::string, std::string> conf_;
  std::vector<std::string>           rest_;
```

[↑ Back to docs](param_h_docs.md)

### `const`

```
struct Option {
  const char *name;
  char        short_name;
```

[↑ Back to docs](param_h_docs.md)

### `const_iterator`

```
  T get(const char *key) const {
    std::map<std::string, std::string>::const_iterator it = conf_.find(key);
    if (it == conf_.end()) {
```

[↑ Back to docs](param_h_docs.md)


## D

### `default`

```
      !(interpreter >> std::ws).eof()) {
    MeCab::scoped_ptr<Target> r(new Target());  // return default value
    return *r;
```

[↑ Back to docs](param_h_docs.md)

### `default_value`

```
  char        short_name;
  const char *default_value;
  const char *arg_description;
```

[↑ Back to docs](param_h_docs.md)

### `define`

```
#ifndef MECAB_PARAM_H
#define MECAB_PARAM_H

```

[↑ Back to docs](param_h_docs.md)

### `description`

```
  const char *default_value;
  const char *arg_description;
  const char *description;
```

[↑ Back to docs](param_h_docs.md)

### `dump_config`

```

  void dump_config(std::ostream *os) const;

```

[↑ Back to docs](param_h_docs.md)


## E

### `end`

```
    std::map<std::string, std::string>::const_iterator it = conf_.find(key);
    if (it == conf_.end()) {
      scoped_ptr<T> r(new T());
```

[↑ Back to docs](param_h_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](param_h_docs.md)

### `eof`

```
  if (!(interpreter << arg) || !(interpreter >> result) ||
      !(interpreter >> std::ws).eof()) {
    MeCab::scoped_ptr<Target> r(new Target());  //...
```

[↑ Back to docs](param_h_docs.md)

### `explicit`

```

  explicit Param() {}
  virtual ~Param() {}
```

[↑ Back to docs](param_h_docs.md)


## F

### `filename`

```
  bool open(const char *arg,  const Option *opt);
  bool load(const char *filename);
  void clear();
```

[↑ Back to docs](param_h_docs.md)

### `find`

```
  T get(const char *key) const {
    std::map<std::string, std::string>::const_iterator it = conf_.find(key);
    if (it == conf_.end()) {
```

[↑ Back to docs](param_h_docs.md)


## G

### `get`

```
namespace {
template <class Target, class Source>
Target lexical_cast(Source arg) {
```

[↑ Back to docs](param_h_docs.md)


## H

### `help`

```
  std::string                        system_name_;
  std::string                        help_;
  std::string                        version_;
```

[↑ Back to docs](param_h_docs.md)

### `help_`

```
  std::string                        system_name_;
  std::string                        help_;
  std::string                        version_;
```

[↑ Back to docs](param_h_docs.md)

### `help_version`

```
  const char* version() const { return version_.c_str(); }
  int help_version() const;

```

[↑ Back to docs](param_h_docs.md)


## I

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_PARAM_H
#define MECAB_PARAM_H
```

[↑ Back to docs](param_h_docs.md)

### `include`

```

#include <map>
#include <string>
```

[↑ Back to docs](param_h_docs.md)

### `int`

```
Target lexical_cast(Source arg) {
  std::stringstream interpreter;
  Target result;
```

[↑ Back to docs](param_h_docs.md)

### `interpreter`

```
Target lexical_cast(Source arg) {
  std::stringstream interpreter;
  Target result;
```

[↑ Back to docs](param_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](param_h_docs.md)

### `key`

```
  template <class T>
  T get(const char *key) const {
    std::map<std::string, std::string>::const_iterator it = conf_.find(key);
```

[↑ Back to docs](param_h_docs.md)

### `key2`

```
           bool rewrite = true) {
    std::string key2 = std::string(key);
    if (rewrite || (!rewrite && conf_.find(key2) == conf_.end()))
```

[↑ Back to docs](param_h_docs.md)


## L

### `lexical_cast`

```
template <class Target, class Source>
Target lexical_cast(Source arg) {
  std::stringstream interpreter;
```

[↑ Back to docs](param_h_docs.md)

### `load`

```
  bool open(const char *arg,  const Option *opt);
  bool load(const char *filename);
  void clear();
```

[↑ Back to docs](param_h_docs.md)


## M

### `MECAB_PARAM_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_PARAM_H
#define MECAB_PARAM_H
```

[↑ Back to docs](param_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_h_docs.md)

### `map`

```

#include <map>
#include <string>
```

[↑ Back to docs](param_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_PARAM_H
```

[↑ Back to docs](param_h_docs.md)

### `name`

```

namespace {
template <class Target, class Source>
```

[↑ Back to docs](param_h_docs.md)

### `namespace`

```

namespace {
template <class Target, class Source>
```

[↑ Back to docs](param_h_docs.md)

### `new`

```
      !(interpreter >> std::ws).eof()) {
    MeCab::scoped_ptr<Target> r(new Target());  // return default value
    return *r;
```

[↑ Back to docs](param_h_docs.md)


## O

### `Option`

```

struct Option {
  const char *name;
```

[↑ Back to docs](param_h_docs.md)

### `open`

```
 public:
  bool open(int argc,  char **argv, const Option *opt);
  bool open(const char *arg,  const Option *opt);
```

[↑ Back to docs](param_h_docs.md)

### `opt`

```
 public:
  bool open(int argc,  char **argv, const Option *opt);
  bool open(const char *arg,  const Option *opt);
```

[↑ Back to docs](param_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](param_h_docs.md)

### `ostream`

```

  void dump_config(std::ostream *os) const;

```

[↑ Back to docs](param_h_docs.md)


## P

### `Param`

```

class Param {
 private:
```

[↑ Back to docs](param_h_docs.md)

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_h_docs.md)

### `param`

```
//
//  $Id: param.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](param_h_docs.md)

### `private`

```
class Param {
 private:
  std::map<std::string, std::string> conf_;
```

[↑ Back to docs](param_h_docs.md)

### `program_name`

```

  const char* program_name() const { return system_name_.c_str(); }
  const char *what() { return what_.str(); }
```

[↑ Back to docs](param_h_docs.md)

### `public`

```

 public:
  bool open(int argc,  char **argv, const Option *opt);
```

[↑ Back to docs](param_h_docs.md)


## R

### `rest_`

```
  std::map<std::string, std::string> conf_;
  std::vector<std::string>           rest_;
  std::string                        system_name_;
```

[↑ Back to docs](param_h_docs.md)

### `rest_args`

```
  void clear();
  const std::vector<std::string>& rest_args() const { return rest_; }

```

[↑ Back to docs](param_h_docs.md)

### `result`

```
  std::stringstream interpreter;
  Target result;
  if (!(interpreter << arg) || !(interpreter >> result) ||
```

[↑ Back to docs](param_h_docs.md)

### `return`

```
      !(interpreter >> std::ws).eof()) {
    MeCab::scoped_ptr<Target> r(new Target());  // return default value
    return *r;
```

[↑ Back to docs](param_h_docs.md)

### `rewrite`

```
  void set(const char* key, const T &value,
           bool rewrite = true) {
    std::string key2 = std::string(key);
```

[↑ Back to docs](param_h_docs.md)


## S

### `Source`

```
namespace {
template <class Target, class Source>
Target lexical_cast(Source arg) {
```

[↑ Back to docs](param_h_docs.md)

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_h_docs.md)

### `scoped_ptr`

```
#include <sstream>
#include "scoped_ptr.h"
#include "common.h"
```

[↑ Back to docs](param_h_docs.md)

### `second`

```
    }
    return lexical_cast<T, std::string>(it->second);
  }
```

[↑ Back to docs](param_h_docs.md)

### `set`

```
  template <class T>
  void set(const char* key, const T &value,
           bool rewrite = true) {
```

[↑ Back to docs](param_h_docs.md)

### `short_name`

```
  const char *name;
  char        short_name;
  const char *default_value;
```

[↑ Back to docs](param_h_docs.md)

### `sstream`

```
#include <vector>
#include <sstream>
#include "scoped_ptr.h"
```

[↑ Back to docs](param_h_docs.md)

### `std`

```
Target lexical_cast(Source arg) {
  std::stringstream interpreter;
  Target result;
```

[↑ Back to docs](param_h_docs.md)

### `str`

```
#include <map>
#include <string>
#include <vector>
```

[↑ Back to docs](param_h_docs.md)

### `string`

```
#include <map>
#include <string>
#include <vector>
```

[↑ Back to docs](param_h_docs.md)

### `stringstream`

```
Target lexical_cast(Source arg) {
  std::stringstream interpreter;
  Target result;
```

[↑ Back to docs](param_h_docs.md)

### `struct`

```

struct Option {
  const char *name;
```

[↑ Back to docs](param_h_docs.md)

### `system_name_`

```
  std::vector<std::string>           rest_;
  std::string                        system_name_;
  std::string                        help_;
```

[↑ Back to docs](param_h_docs.md)


## T

### `T`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](param_h_docs.md)

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](param_h_docs.md)

### `Target`

```
namespace {
template <class Target, class Source>
Target lexical_cast(Source arg) {
```

[↑ Back to docs](param_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_PARAM_H
```

[↑ Back to docs](param_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_PARAM_H
```

[↑ Back to docs](param_h_docs.md)

### `taku`

```
//
//  $Id: param.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](param_h_docs.md)

### `template`

```
namespace {
template <class Target, class Source>
Target lexical_cast(Source arg) {
```

[↑ Back to docs](param_h_docs.md)

### `true`

```
  void set(const char* key, const T &value,
           bool rewrite = true) {
    std::string key2 = std::string(key);
```

[↑ Back to docs](param_h_docs.md)


## V

### `value`

```
      !(interpreter >> std::ws).eof()) {
    MeCab::scoped_ptr<Target> r(new Target());  // return default value
    return *r;
```

[↑ Back to docs](param_h_docs.md)

### `vector`

```
#include <string>
#include <vector>
#include <sstream>
```

[↑ Back to docs](param_h_docs.md)

### `version`

```
  std::string                        help_;
  std::string                        version_;
  whatlog                            what_;
```

[↑ Back to docs](param_h_docs.md)

### `version_`

```
  std::string                        help_;
  std::string                        version_;
  whatlog                            what_;
```

[↑ Back to docs](param_h_docs.md)

### `virtual`

```
  explicit Param() {}
  virtual ~Param() {}
};
```

[↑ Back to docs](param_h_docs.md)

### `void`

```
  bool load(const char *filename);
  void clear();
  const std::vector<std::string>& rest_args() const { return rest_; }
```

[↑ Back to docs](param_h_docs.md)


## W

### `what`

```
  std::string                        version_;
  whatlog                            what_;

```

[↑ Back to docs](param_h_docs.md)

### `what_`

```
  std::string                        version_;
  whatlog                            what_;

```

[↑ Back to docs](param_h_docs.md)

### `whatlog`

```
  std::string                        version_;
  whatlog                            what_;

```

[↑ Back to docs](param_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
