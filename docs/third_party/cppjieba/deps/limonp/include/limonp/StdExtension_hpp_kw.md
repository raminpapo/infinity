# Keywords Index: StdExtension.hpp

**Source:** `third_party/cppjieba/deps/limonp/include/limonp/StdExtension.hpp`
**Total Keywords:** 65

---


## A

### `assign`

```
basic_string<T> & operator << (basic_string<T> & s, ifstream & ifs) {
  return s.assign((istreambuf_iterator<T>(ifs)), istreambuf_iterator<T>());
}
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## B

### `basic_string`

```
template<class T>
basic_string<T> & operator << (basic_string<T> & s, ifstream & ifs) {
  return s.assign((istreambuf_iterator<T>(ifs)), istreambuf_it...
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `begin`

```
  os<<'{';
  typename map<T1, T2>::const_iterator it = mp.begin();
  os<<*it;
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `bool`

```
template<class KeyType, class ContainType>
bool IsIn(const ContainType& contain, const KeyType& key) {
  return contain.end() != contain.find(key);
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## C

### `ContainType`

```

template<class KeyType, class ContainType>
bool IsIn(const ContainType& contain, const KeyType& key) {
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `call`

```
  stringstream ss;
  ss << obj; // call ostream& operator << (ostream& os,
  return str = ss.str();
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `class`

```

template<class T1, class T2>
ostream& operator << (ostream& os, const pair<T1, T2>& pr) {
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `const`

```
template<typename T>
ostream& operator << (ostream& os, const vector<T>& v) {
  if(v.empty()) {
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `const_iterator`

```
  os<<'{';
  typename map<T1, T2>::const_iterator it = mp.begin();
  os<<*it;
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `contain`

```
template<class KeyType, class ContainType>
bool IsIn(const ContainType& contain, const KeyType& key) {
  return contain.end() != contain.find(key);
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `copy`

```
  ostreambuf_iterator<T> itr (ofs);
  copy(s.begin(), s.end(), itr);
  return ofs;
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## D

### `define`

```
#ifndef LIMONP_STD_EXTEMSION_HPP
#define LIMONP_STD_EXTEMSION_HPP

```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `defined`

```
#include <unordered_set>
#elif defined _MSC_VER
#include <unordered_map>
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `deque`

```
#include <vector>
#include <deque>
#include <fstream>
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## E

### `elif`

```
#include <unordered_set>
#elif(__cplusplus >= 201103L)
#include <unordered_map>
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `else`

```
#include <unordered_set>
#else
#include <tr1/unordered_map>
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `empty`

```
ostream& operator << (ostream& os, const vector<T>& v) {
  if(v.empty()) {
    return os << "[]";
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `end`

```

#endif

```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](StdExtension_hpp_docs.md)


## F

### `find`

```
bool IsIn(const ContainType& contain, const KeyType& key) {
  return contain.end() != contain.find(key);
}
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `first`

```
ostream& operator << (ostream& os, const pair<T1, T2>& pr) {
  os << pr.first << ":" << pr.second ;
  return os;
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `for`

```
  os<<"["<<v[0];
  for(size_t i = 1; i < v.size(); i++) {
    os<<", "<<v[i];
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `fstream`

```
#include <deque>
#include <fstream>
#include <sstream>
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## I

### `IsIn`

```
template<class KeyType, class ContainType>
bool IsIn(const ContainType& contain, const KeyType& key) {
  return contain.end() != contain.find(key);
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `ifdef`

```

#ifdef __APPLE__
#include <unordered_map>
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `ifndef`

```
#ifndef LIMONP_STD_EXTEMSION_HPP
#define LIMONP_STD_EXTEMSION_HPP
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `ifs`

```
template<class T>
basic_string<T> & operator << (basic_string<T> & s, ifstream & ifs) {
  return s.assign((istreambuf_iterator<T>(ifs)), istreambuf_it...
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `ifstream`

```
template<class T>
basic_string<T> & operator << (basic_string<T> & s, ifstream & ifs) {
  return s.assign((istreambuf_iterator<T>(ifs)), istreambuf_it...
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `include`

```

#include <map>

```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `inline`

```
template<>
inline ostream& operator << (ostream& os, const vector<string>& v) {
  if(v.empty()) {
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `istreambuf_iterator`

```
basic_string<T> & operator << (basic_string<T> & s, ifstream & ifs) {
  return s.assign((istreambuf_iterator<T>(ifs)), istreambuf_iterator<T>());
}
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `itr`

```
ofstream & operator << (ofstream & ofs, const basic_string<T>& s) {
  ostreambuf_iterator<T> itr (ofs);
  copy(s.begin(), s.end(), itr);
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## K

### `KeyType`

```

template<class KeyType, class ContainType>
bool IsIn(const ContainType& contain, const KeyType& key) {
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `key`

```
template<class KeyType, class ContainType>
bool IsIn(const ContainType& contain, const KeyType& key) {
  return contain.end() != contain.find(key);
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## L

### `LIMONP_STD_EXTEMSION_HPP`

```
#ifndef LIMONP_STD_EXTEMSION_HPP
#define LIMONP_STD_EXTEMSION_HPP
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## M

### `map`

```

#include <map>

```

[↑ Back to docs](StdExtension_hpp_docs.md)


## N

### `namespace`

```
#include <tr1/unordered_set>
namespace std {
using std::tr1::unordered_map;
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## O

### `obj`

```
template<class T>
string& operator << (string& str, const T& obj) {
  stringstream ss;
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `ofs`

```
template<class T>
ofstream & operator << (ofstream & ofs, const basic_string<T>& s) {
  ostreambuf_iterator<T> itr (ofs);
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `ofstream`

```
template<class T>
ofstream & operator << (ofstream & ofs, const basic_string<T>& s) {
  ostreambuf_iterator<T> itr (ofs);
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `operator`

```
template<typename T>
ostream& operator << (ostream& os, const vector<T>& v) {
  if(v.empty()) {
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `ostream`

```
template<typename T>
ostream& operator << (ostream& os, const vector<T>& v) {
  if(v.empty()) {
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `ostreambuf_iterator`

```
ofstream & operator << (ofstream & ofs, const basic_string<T>& s) {
  ostreambuf_iterator<T> itr (ofs);
  copy(s.begin(), s.end(), itr);
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## P

### `pair`

```
template<class T1, class T2>
ostream& operator << (ostream& os, const pair<T1, T2>& pr) {
  os << pr.first << ":" << pr.second ;
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## R

### `return`

```
  if(v.empty()) {
    return os << "[]";
  }
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## S

### `second`

```
ostream& operator << (ostream& os, const pair<T1, T2>& pr) {
  os << pr.first << ":" << pr.second ;
  return os;
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `set`

```
#include <unordered_map>
#include <unordered_set>
#elif(__cplusplus >= 201103L)
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `size`

```
  os<<"["<<v[0];
  for(size_t i = 1; i < v.size(); i++) {
    os<<", "<<v[i];
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `size_t`

```
  os<<"["<<v[0];
  for(size_t i = 1; i < v.size(); i++) {
    os<<", "<<v[i];
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `sstream`

```
#include <fstream>
#include <sstream>

```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `std`

```
#include <tr1/unordered_set>
namespace std {
using std::tr1::unordered_map;
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `str`

```
#include <set>
#include <string>
#include <vector>
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `string`

```
#include <set>
#include <string>
#include <vector>
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `stringstream`

```
string& operator << (string& str, const T& obj) {
  stringstream ss;
  ss << obj; // call ostream& operator << (ostream& os,
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## T

### `T`

```
#ifndef LIMONP_STD_EXTEMSION_HPP
#define LIMONP_STD_EXTEMSION_HPP
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `T1`

```

template<class T1, class T2>
ostream& operator << (ostream& os, const pair<T1, T2>& pr) {
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `T2`

```

template<class T1, class T2>
ostream& operator << (ostream& os, const pair<T1, T2>& pr) {
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `template`

```

template<typename T>
ostream& operator << (ostream& os, const vector<T>& v) {
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `tr1`

```
#else
#include <tr1/unordered_map>
#include <tr1/unordered_set>
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `typename`

```

template<typename T>
ostream& operator << (ostream& os, const vector<T>& v) {
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## U

### `unordered_map`

```
#ifdef __APPLE__
#include <unordered_map>
#include <unordered_set>
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `unordered_set`

```
#include <unordered_map>
#include <unordered_set>
#elif(__cplusplus >= 201103L)
```

[↑ Back to docs](StdExtension_hpp_docs.md)

### `using`

```
namespace std {
using std::tr1::unordered_map;
using std::tr1::unordered_set;
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## V

### `vector`

```
#include <string>
#include <vector>
#include <deque>
```

[↑ Back to docs](StdExtension_hpp_docs.md)


## W

### `while`

```
  it++;
  while(it != mp.end()) {
    os<<", "<<*it;
```

[↑ Back to docs](StdExtension_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
