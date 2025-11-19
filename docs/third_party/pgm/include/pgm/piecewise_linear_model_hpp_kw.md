# Keywords Index: piecewise_linear_model.hpp

**Source:** `third_party/pgm/include/pgm/piecewise_linear_model.hpp`
**Total Keywords:** 240

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `above`

```
            // to x=in(i) such that x+1!=in(i+1), we map the values x+1,...,in(i+1)-1 to their correct rank i.
            // For floating-point keys,...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `add_point`

```

    bool add_point(const X &x, const Y &y) {
        if (points_in_hull > 0 && x <= last_x)
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `adjustment`

```
        if (in(i) == in(i - 1)) {
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `algorithm`

```

#include <algorithm>
#include <cmath>
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `auto`

```

    auto cross(const Point &O, const Point &A, const Point &B) const {
        auto OA = A - O;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `bool`

```

        bool operator<(const Slope &p) const { return dy * p.dx < dx * p.dy; }
        bool operator>(const Slope &p) const { return dy * p.dx > dx *...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `break`

```
                if (val > min)
                    break;
                min = val;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `CanonicalSegment`

```

    class CanonicalSegment;

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `Compilation`

```
#else
#pragma message ("Compilation with -fopenmp is optional but recommended")
#define omp_get_num_procs() 1
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `Copyright`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
//
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `cannot`

```
        if (epsilon < 0)
            throw std::invalid_argument("epsilon cannot be negative");

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `canonical_segment`

```
    using K = typename std::invoke_result_t<Fin, size_t>;
    using canonical_segment = typename OptimalPiecewiseLinearModel<K, size_t>::CanonicalSegm...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `chunk_size`

```
    auto parallelism = std::min(std::min(omp_get_num_procs(), omp_get_max_threads()), 20);
    auto chunk_size = n / parallelism;
    auto c = 0ull;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `class`

```
template<typename X, typename Y>
class OptimalPiecewiseLinearModel {
private:
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `clear`

```
            rectangle[1] = p2;
            upper.clear();
            lower.clear();
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `cmath`

```
#include <algorithm>
#include <cmath>
#include <cstddef>
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `com`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `conditional_t`

```
template<typename T>
using LargeSigned = typename std::conditional_t<std::is_floating_point_v<T>,
                                                long...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `const`

```

        bool operator<(const Slope &p) const { return dy * p.dx < dx * p.dy; }
        bool operator>(const Slope &p) const { return dy * p.dx > dx *...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `constexpr`

```

        if constexpr (std::is_integral_v<X> && std::is_integral_v<Y>) {
            auto slope = rectangle[3] - rectangle[1];
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `continue`

```
            for (; end >= upper_start + 2 && cross(upper[end - 2], upper[end - 1], p1) <= 0; --end)
                continue;
            upper.resize...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `correct`

```
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equal
            // to x=in(i) such ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `cross`

```

    auto cross(const Point &O, const Point &A, const Point &B) const {
        auto OA = A - O;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `cstddef`

```
#include <cmath>
#include <cstddef>
#include <cstdint>
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `cstdint`

```
#include <cstddef>
#include <cstdint>
#include <iterator>
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## D

### `default`

```

    CanonicalSegment() = default;

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `define`

```
#pragma message ("Compilation with -fopenmp is optional but recommended")
#define omp_get_num_procs() 1
#define omp_get_max_threads() 1
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `double`

```
using LargeSigned = typename std::conditional_t<std::is_floating_point_v<T>,
                                                long double,
            ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `duplicate`

```
        if (in(i) == in(i - 1)) {
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## E

### `Ensure`

```
    if (end == n) {
        // Ensure values greater than the last one are mapped to n
        if constexpr (std::is_floating_point_v<K>) {
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `else`

```
#include <omp.h>
#else
#pragma message ("Compilation with -fopenmp is optional but recommended")
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `emplace_back`

```
        auto in_fun = [in](auto j) { return in(j); };
        auto out_fun = [&results, i](const auto &cs) { results[i].emplace_back(cs); };
        r...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `end`

```
#else
#pragma message ("Compilation with -fopenmp is optional but recommended")
#define omp_get_num_procs() 1
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `endif`

```
#define omp_get_max_threads() 1
#endif

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `epsilon`

```

    const Y epsilon;
    std::vector<Point> lower;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `equal`

```
        if (in(i) == in(i - 1)) {
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `explicit`

```
        bool operator!=(const Slope &p) const { return dy * p.dx != dx * p.dy; }
        explicit operator long double() const { return dy / (long dou...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `extreme`

```
        if (p1 - rectangle[1] < slope2) {
            // Find extreme slope
            auto min = lower[lower_start] - p1;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## F

### `Fin`

```
        if (p1 - rectangle[1] < slope2) {
            // Find extreme slope
            auto min = lower[lower_start] - p1;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `Find`

```
        if (p1 - rectangle[1] < slope2) {
            // Find extreme slope
            auto min = lower[lower_start] - p1;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `For`

```
            // to x=in(i) such that x+1!=in(i+1), we map the values x+1,...,in(i+1)-1 to their correct rank i.
            // For floating-point keys,...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `Fout`

```

template<typename Fin, typename Fout>
size_t make_segmentation(size_t n, size_t start, size_t end, size_t epsilon, Fin in, Fout out) {
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `false`

```
            points_in_hull = 0;
            return false;
        }
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `file`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `first`

```
    std::vector<Point> upper;
    X first_x = 0;
    X last_x = 0;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `first_x`

```
    std::vector<Point> upper;
    X first_x = 0;
    X last_x = 0;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `floating`

```
template<typename T>
using LargeSigned = typename std::conditional_t<std::is_floating_point_v<T>,
                                                long...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `following`

```
            // to x=in(i) such that x+1!=in(i+1), we map the values x+1,...,in(i+1)-1 to their correct rank i.
            // For floating-point keys,...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `fopenmp`

```
#else
#pragma message ("Compilation with -fopenmp is optional but recommended")
#define omp_get_num_procs() 1
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `friend`

```
class OptimalPiecewiseLinearModel<X, Y>::CanonicalSegment {
    friend class OptimalPiecewiseLinearModel;

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## G

### `Giorgio`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
//
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `get_first_x`

```

    X get_first_x() const { return first; }

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `get_floating_point_segment`

```

    std::pair<long double, SY> get_floating_point_segment(const X &origin) const {
        if (one_point())
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `get_intersection`

```

    std::pair<long double, long double> get_intersection() const {
        auto &p0 = rectangle[0];
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `get_segment`

```

    CanonicalSegment get_segment() {
        if (points_in_hull == 1)
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `get_slope_range`

```
        auto[i_x, i_y] = get_intersection();
        auto[min_slope, max_slope] = get_slope_range();
        auto slope = (min_slope + max_slope) / 2....
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `github`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `greater`

```
    if (end == n) {
        // Ensure values greater than the last one are mapped to n
        if constexpr (std::is_floating_point_v<K>) {
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `gvinciguerra`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## H

### `Here`

```
        if (in(i) == in(i - 1)) {
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `Hull`

```

            // Hull update
            auto end = upper.size();
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `http`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `https`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## I

### `i_x`

```
        auto b = (p0p1.dx * slope2.dy - p0p1.dy * slope2.dx) / static_cast<long double>(a);
        auto i_x = p0.x + b * slope1.dx;
        auto i_y ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `i_y`

```
        auto i_x = p0.x + b * slope1.dx;
        auto i_y = p0.y + b * slope1.dy;
        return {i_x, i_y};
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `ifdef`

```

#ifdef _OPENMP
#include <omp.h>
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `in_fun`

```

        auto in_fun = [in](auto j) { return in(j); };
        auto out_fun = [&results, i](const auto &cs) { results[i].emplace_back(cs); };
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `include`

```

#include <algorithm>
#include <cmath>
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `increasing`

```
        if (points_in_hull > 0 && x <= last_x)
            throw std::logic_error("Points must be increasing by x.");

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `index`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `infinity`

```
                K next;
                if ((next = std::nextafter(in(i), std::numeric_limits<K>::infinity())) < in(i + 1))
                    add_po...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `inputs`

```
        if (in(i) == in(i - 1)) {
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `int64_t`

```
                                                long double,
                                                std::conditional_t<(sizeof(T) < 8), int64...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `intercept`

```
            auto slope = rectangle[3] - rectangle[1];
            auto intercept_n = slope.dy * (SX(origin) - rectangle[1].x);
            auto interc...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `intercept_d`

```
            auto intercept_n = slope.dy * (SX(origin) - rectangle[1].x);
            auto intercept_d = slope.dx;
            auto rounding_term = ((i...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `intercept_n`

```
            auto slope = rectangle[3] - rectangle[1];
            auto intercept_n = slope.dy * (SX(origin) - rectangle[1].x);
            auto interc...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `internal`

```

namespace pgm::internal {

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `invalid_argument`

```
        if (epsilon < 0)
            throw std::invalid_argument("epsilon cannot be negative");

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `invoke_result_t`

```
size_t make_segmentation(size_t n, size_t start, size_t end, size_t epsilon, Fin in, Fout out) {
    using K = typename std::invoke_result_t<Fin, size...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `is_floating_point_v`

```
template<typename T>
using LargeSigned = typename std::conditional_t<std::is_floating_point_v<T>,
                                                long...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `is_integral_v`

```

        if constexpr (std::is_integral_v<X> && std::is_integral_v<Y>) {
            auto slope = rectangle[3] - rectangle[1];
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `iterator`

```
#include <cstdint>
#include <iterator>
#include <limits>
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `keys`

```
        if (in(i) == in(i - 1)) {
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `LargeSigned`

```
template<typename T>
using LargeSigned = typename std::conditional_t<std::is_floating_point_v<T>,
                                                long...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `last`

```
    X first_x = 0;
    X last_x = 0;
    size_t lower_start = 0;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `last_x`

```
    X first_x = 0;
    X last_x = 0;
    size_t lower_start = 0;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `limits`

```
#include <iterator>
#include <limits>
#include <stdexcept>
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `logic_error`

```
        if (points_in_hull > 0 && x <= last_x)
            throw std::logic_error("Points must be increasing by x.");

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `long`

```
using LargeSigned = typename std::conditional_t<std::is_floating_point_v<T>,
                                                long double,
            ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `lower`

```
    const Y epsilon;
    std::vector<Point> lower;
    std::vector<Point> upper;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `lower_start`

```
    X last_x = 0;
    size_t lower_start = 0;
    size_t upper_start = 0;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `lowest`

```
        auto max_y = std::numeric_limits<Y>::max();
        auto min_y = std::numeric_limits<Y>::lowest();
        Point p1{x, y >= max_y - epsilon ? ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## M

### `make_segmentation`

```
template<typename Fin, typename Fout>
size_t make_segmentation(size_t n, size_t start, size_t end, size_t epsilon, Fin in, Fout out) {
    using K = t...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `make_segmentation_par`

```
template<typename Fin, typename Fout>
size_t make_segmentation_par(size_t n, size_t epsilon, Fin in, Fout out) {
    auto parallelism = std::min(std::...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `map`

```
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equal
            // to x=in(i) such ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `mapped`

```
    if (end == n) {
        // Ensure values greater than the last one are mapped to n
        if constexpr (std::is_floating_point_v<K>) {
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `max`

```
#define omp_get_num_procs() 1
#define omp_get_max_threads() 1
#endif
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `max_i`

```
            auto max = upper[upper_start] - p2;
            auto max_i = upper_start;
            for (auto i = upper_start + 1; i < upper.size(); i++...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `max_slope`

```
        auto[i_x, i_y] = get_intersection();
        auto[min_slope, max_slope] = get_slope_range();
        auto slope = (min_slope + max_slope) / 2....
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `max_y`

```
        last_x = x;
        auto max_y = std::numeric_limits<Y>::max();
        auto min_y = std::numeric_limits<Y>::lowest();
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `message`

```
#else
#pragma message ("Compilation with -fopenmp is optional but recommended")
#define omp_get_num_procs() 1
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `min`

```
        auto max_y = std::numeric_limits<Y>::max();
        auto min_y = std::numeric_limits<Y>::lowest();
        Point p1{x, y >= max_y - epsilon ? ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `min_i`

```
            auto min = lower[lower_start] - p1;
            auto min_i = lower_start;
            for (auto i = lower_start + 1; i < lower.size(); i++...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `min_slope`

```
        auto[i_x, i_y] = get_intersection();
        auto[min_slope, max_slope] = get_slope_range();
        auto slope = (min_slope + max_slope) / 2....
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `min_y`

```
        auto max_y = std::numeric_limits<Y>::max();
        auto min_y = std::numeric_limits<Y>::lowest();
        Point p1{x, y >= max_y - epsilon ? ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `must`

```
        if (points_in_hull > 0 && x <= last_x)
            throw std::logic_error("Points must be increasing by x.");

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## N

### `namespace`

```

namespace pgm::internal {

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `negative`

```
        if (epsilon < 0)
            throw std::invalid_argument("epsilon cannot be negative");

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `next`

```
            // to x=in(i) such that x+1!=in(i+1), we map the values x+1,...,in(i+1)-1 to their correct rank i.
            // For floating-point keys,...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `nextafter`

```
                K next;
                if ((next = std::nextafter(in(i), std::numeric_limits<K>::infinity())) < in(i + 1))
                    add_po...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `num_threads`

```

    #pragma omp parallel for reduction(+:c) num_threads(parallelism)
    for (auto i = 0; i < parallelism; ++i) {
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `numeric_limits`

```
        last_x = x;
        auto max_y = std::numeric_limits<Y>::max();
        auto min_y = std::numeric_limits<Y>::lowest();
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## O

### `OptimalPiecewiseLinearModel`

```
template<typename X, typename Y>
class OptimalPiecewiseLinearModel {
private:
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `omp`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `omp_get_max_threads`

```
#define omp_get_num_procs() 1
#define omp_get_max_threads() 1
#endif
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `omp_get_num_procs`

```
#pragma message ("Compilation with -fopenmp is optional but recommended")
#define omp_get_num_procs() 1
#define omp_get_max_threads() 1
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `one`

```

    bool one_point() const {
        return rectangle[0].x == rectangle[2].x && rectangle[0].y == rectangle[2].y
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `one_point`

```

    bool one_point() const {
        return rectangle[0].x == rectangle[2].x && rectangle[0].y == rectangle[2].y
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `operator`

```

        bool operator<(const Slope &p) const { return dy * p.dx < dx * p.dy; }
        bool operator>(const Slope &p) const { return dy * p.dx > dx *...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `opt`

```
#else
#pragma message ("Compilation with -fopenmp is optional but recommended")
#define omp_get_num_procs() 1
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `optional`

```
#else
#pragma message ("Compilation with -fopenmp is optional but recommended")
#define omp_get_num_procs() 1
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `org`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
//
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `origin`

```

    std::pair<long double, SY> get_floating_point_segment(const X &origin) const {
        if (one_point())
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `out`

```
        auto slope2 = rectangle[3] - rectangle[1];
        bool outside_line1 = p1 - rectangle[2] < slope1;
        bool outside_line2 = p2 - rectangl...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `out_fun`

```
        auto in_fun = [in](auto j) { return in(j); };
        auto out_fun = [&results, i](const auto &cs) { results[i].emplace_back(cs); };
        r...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `outside_line1`

```
        auto slope2 = rectangle[3] - rectangle[1];
        bool outside_line1 = p1 - rectangle[2] < slope1;
        bool outside_line2 = p2 - rectangl...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `outside_line2`

```
        bool outside_line1 = p1 - rectangle[2] < slope1;
        bool outside_line2 = p2 - rectangle[3] > slope2;

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## P

### `PGM`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `Point`

```

    struct Point {
        X x{};
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `Points`

```
        if (points_in_hull > 0 && x <= last_x)
            throw std::logic_error("Points must be increasing by x.");

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `p0p1`

```

        auto p0p1 = p1 - p0;
        auto a = slope1.dx * slope2.dy - slope1.dy * slope2.dx;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `pair`

```

    std::pair<long double, long double> get_intersection() const {
        auto &p0 = rectangle[0];
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `parallel`

```
size_t make_segmentation_par(size_t n, size_t epsilon, Fin in, Fout out) {
    auto parallelism = std::min(std::min(omp_get_num_procs(), omp_get_max_t...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `parallelism`

```
size_t make_segmentation_par(size_t n, size_t epsilon, Fin in, Fout out) {
    auto parallelism = std::min(std::min(omp_get_num_procs(), omp_get_max_t...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `part`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `pgm`

```

namespace pgm::internal {

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `point`

```
template<typename T>
using LargeSigned = typename std::conditional_t<std::is_floating_point_v<T>,
                                                long...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `points_in_hull`

```
    size_t upper_start = 0;
    size_t points_in_hull = 0;
    Point rectangle[4];
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `private`

```
class OptimalPiecewiseLinearModel {
private:
    using SX = LargeSigned<X>;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `public`

```

public:

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `push_back`

```
            lower.clear();
            upper.push_back(p1);
            lower.push_back(p2);
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## R

### `rank`

```
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equal
            // to x=in(i) such ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `recommended`

```
#else
#pragma message ("Compilation with -fopenmp is optional but recommended")
#define omp_get_num_procs() 1
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `rectangle`

```
    size_t points_in_hull = 0;
    Point rectangle[4];

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `reduction`

```

    #pragma omp parallel for reduction(+:c) num_threads(parallelism)
    for (auto i = 0; i < parallelism; ++i) {
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `replaced`

```
            // to x=in(i) such that x+1!=in(i+1), we map the values x+1,...,in(i+1)-1 to their correct rank i.
            // For floating-point keys,...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `representable`

```
            // to x=in(i) such that x+1!=in(i+1), we map the values x+1,...,in(i+1)-1 to their correct rank i.
            // For floating-point keys,...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `reserve`

```

        upper.reserve(1u << 16);
        lower.reserve(1u << 16);
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `reset`

```

    void reset() {
        points_in_hull = 0;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `resize`

```
                continue;
            upper.resize(end);
            upper.push_back(p1);
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `results`

```
    using canonical_segment = typename OptimalPiecewiseLinearModel<K, size_t>::CanonicalSegment;
    std::vector<std::vector<canonical_segment>> resul...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `return`

```

        bool operator<(const Slope &p) const { return dy * p.dx < dx * p.dy; }
        bool operator>(const Slope &p) const { return dy * p.dx > dx *...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `rounding_term`

```
            auto intercept_d = slope.dx;
            auto rounding_term = ((intercept_n < 0) ^ (intercept_d < 0) ? -1 : +1) * intercept_d / 2;
       ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `run`

```
        if (in(i) == in(i - 1)) {
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `Slope`

```

    struct Slope {
        SX dx{};
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `size`

```
                                                long double,
                                                std::conditional_t<(sizeof(T) < 8), int64...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `size_t`

```
    X last_x = 0;
    size_t lower_start = 0;
    size_t upper_start = 0;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `sizeof`

```
                                                long double,
                                                std::conditional_t<(sizeof(T) < 8), int64...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `slope`

```

        auto slope1 = rectangle[2] - rectangle[0];
        auto slope2 = rectangle[3] - rectangle[1];
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `slope1`

```

        auto slope1 = rectangle[2] - rectangle[0];
        auto slope2 = rectangle[3] - rectangle[1];
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `slope2`

```
        auto slope1 = rectangle[2] - rectangle[0];
        auto slope2 = rectangle[3] - rectangle[1];
        bool outside_line1 = p1 - rectangle[2] <...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `start`

```
    X last_x = 0;
    size_t lower_start = 0;
    size_t upper_start = 0;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `static_cast`

```
        auto a = slope1.dx * slope2.dy - slope1.dy * slope2.dx;
        auto b = (p0p1.dx * slope2.dy - p0p1.dy * slope2.dx) / static_cast<long double...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `std`

```
#include <cmath>
#include <cstddef>
#include <cstdint>
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `stdexcept`

```
#include <limits>
#include <stdexcept>
#include <type_traits>
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `struct`

```

    struct Slope {
        SX dx{};
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `such`

```
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equal
            // to x=in(i) such ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## T

### `This`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `template`

```

template<typename T>
using LargeSigned = typename std::conditional_t<std::is_floating_point_v<T>,
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `than`

```
    if (end == n) {
        // Ensure values greater than the last one are mapped to n
        if constexpr (std::is_floating_point_v<K>) {
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `that`

```
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equal
            // to x=in(i) such ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `their`

```
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equal
            // to x=in(i) such ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `there`

```
        if (in(i) == in(i - 1)) {
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `throw`

```
        if (epsilon < 0)
            throw std::invalid_argument("epsilon cannot be negative");

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `true`

```
            ++points_in_hull;
            return true;
        }
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `type_traits`

```
#include <stdexcept>
#include <type_traits>
#include <utility>
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `typename`

```

template<typename T>
using LargeSigned = typename std::conditional_t<std::is_floating_point_v<T>,
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `update`

```

            // Hull update
            auto end = upper.size();
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `upper`

```
    std::vector<Point> lower;
    std::vector<Point> upper;
    X first_x = 0;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `upper_start`

```
    size_t lower_start = 0;
    size_t upper_start = 0;
    size_t points_in_hull = 0;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `using`

```
template<typename T>
using LargeSigned = typename std::conditional_t<std::is_floating_point_v<T>,
                                                long...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `utility`

```
#include <type_traits>
#include <utility>
#include <vector>
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `Vinciguerra`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
//
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `val`

```
        if (epsilon < 0)
            throw std::invalid_argument("epsilon cannot be negative");

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `value`

```
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equal
            // to x=in(i) such ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `values`

```
            // Here there is an adjustment for inputs with duplicate keys: at the end of a run of duplicate keys equal
            // to x=in(i) such ...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `vector`

```
#include <utility>
#include <vector>

```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `void`

```

    void reset() {
        points_in_hull = 0;
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## X

### `X`

```

template<typename X, typename Y>
class OptimalPiecewiseLinearModel {
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


## Y

### `Y`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](piecewise_linear_model_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
