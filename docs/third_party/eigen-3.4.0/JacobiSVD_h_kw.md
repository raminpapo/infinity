# Keywords Index: JacobiSVD.h

**Source:** `third_party/eigen-3.4.0/JacobiSVD.h`
**Total Keywords:** 448

---


## A

### `Applies`

```
/** \jacobi_module
 * Applies the clock wise 2D rotation \a j to the set of 2D vectors of coordinates \a x and \a y:
 * \f$ \left ( \begin{array}{cc} ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Asking`

```
 * smaller value among \a n and \a p, there are only \a m singular vectors; the remaining columns of \a U and \a V do not correspond to actual
 * sing...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `abs`

```
    bool makeJacobi(const float x, const float y, const float z) {
        if (const float deno = 2.0f * std::abs(y); deno < std::numeric_limits<float...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `acc`

```
 *
 * This JacobiSVD class is a two-sided Jacobi R-SVD decomposition, ensuring optimal reliability and accuracy. The downside is that it's slower than...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `accumulate`

```
    // currently we stop when we reach precision 2*epsilon as the last bit of precision can require an unreasonable number of iterations,
    // only ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `accuracy`

```
 *
 * This JacobiSVD class is a two-sided Jacobi R-SVD decomposition, ensuring optimal reliability and accuracy. The downside is that it's slower than...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `accurate`

```
 *     Contrary to other QRs, it doesn't allow computing thin unitaries.
 * \li HouseholderQRPreconditioner is the fastest, and less safe and accurate...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `actual`

```
 * You can ask for only \em thin \a U or \a V to be computed, meaning the following. In case of a rectangular n-by-p matrix, letting \a m be the
 * sm...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `adjoint`

```

    /** Returns the adjoint transformation */
    JacobiRotation adjoint() const { return JacobiRotation(m_c, -m_s); }
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `advantage`

```
 * \a p is the greater dimension, meaning that it is still of the same order of complexity as the faster bidiagonalizing R-SVD algorithms.
 * In parti...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `algebra`

```
// This file is part of Eigen, a lightweight C++ template library
// for linear algebra.
//
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `algorithm`

```

#include <algorithm>
#include <cmath>
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `algorithms`

```
 * This JacobiSVD class is a two-sided Jacobi R-SVD decomposition, ensuring optimal reliability and accuracy. The downside is that it's slower than
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `all`

```
        // If d!=0, then t/d cannot overflow because the magnitude of the
        // entries forming d are not too small compared to the ones forming ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `allow`

```
 * \tparam _MatrixType the type of the matrix of which we are computing the SVD decomposition
 * \tparam QRPreconditioner this optional parameter allo...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `allows`

```
 * \tparam _MatrixType the type of the matrix of which we are computing the SVD decomposition
 * \tparam QRPreconditioner this optional parameter allo...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `already`

```
            for (int q = 0; q < p; ++q) {
                // if this 2x2 sub-matrix is not diagonal already...
                // notice that this com...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `always`

```
 *
 * Singular values are always sorted in decreasing order.
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `among`

```
 * You can ask for only \em thin \a U or \a V to be computed, meaning the following. In case of a rectangular n-by-p matrix, letting \a m be the
 * sm...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `and`

```
/** \jacobi_module
 * Applies the clock wise 2D rotation \a j to the set of 2D vectors of coordinates \a x and \a y:
 * \f$ \left ( \begin{array}{cc} ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `any`

```
public:
    /** Default constructor without any initialization. */
    JacobiRotation() = default;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `anyway`

```
 *     faster compilation and smaller executable code. It won't significantly speed up computation, since JacobiSVD is always checking
 *     if QR pr...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `apply_rotation_in_the_plane`

```
 */
inline void apply_rotation_in_the_plane(float *x, const int incrx, float *y, const int incry, const int size, const JacobiRotation &j) {
    const...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `applying`

```
 *     faster compilation and smaller executable code. It won't significantly speed up computation, since JacobiSVD is always checking
 *     if QR pr...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `are`

```
        // If d!=0, then t/d cannot overflow because the magnitude of the
        // entries forming d are not too small compared to the ones forming ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `array`

```
 * Applies the clock wise 2D rotation \a j to the set of 2D vectors of coordinates \a x and \a y:
 * \f$ \left ( \begin{array}{cc} x \\ y \end{array} ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `ask`

```
 *
 * This JacobiSVD decomposition computes only the singular values by default. If you want \a U or \a V, you need to ask for them explicitly.
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `asking`

```
 * smaller value among \a n and \a p, there are only \a m singular vectors; the remaining columns of \a U and \a V do not correspond to actual
 * sing...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `auto`

```
    JacobiRotation rot1;
    const auto t = m.coeff(0, 0) + m.coeff(1, 1);
    const auto d = m.coeff(1, 0) - m.coeff(0, 1);
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `avoid`

```

    // limit for denormal numbers to be considered zero in order to avoid infinite loops (see bug 286)
    constexpr auto considerAsZero = std::numer...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## B

### `Benoit`

```
//
// Copyright (C) 2009-2010 Benoit Jacob <jacob.benoit.1@gmail.com>
// Copyright (C) 2013-2014 Gael Guennebaud <gael.guennebaud@inria.fr>
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `based`

```
 *     This is very similar in safety and accuracy to the bidiagonalization process used by bidiagonalizing SVD algorithms (since bidiagonalization
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `basic`

```
 *
 * Here's an example demonstrating basic usage:
 * \include JacobiSVD_basic.cpp
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `because`

```
    } else {
        // If d!=0, then t/d cannot overflow because the magnitude of the
        // entries forming d are not too small compared to the ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `before`

```
 *     faster compilation and smaller executable code. It won't significantly speed up computation, since JacobiSVD is always checking
 *     if QR pr...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `begin`

```
 * Applies the clock wise 2D rotation \a j to the set of 2D vectors of coordinates \a x and \a y:
 * \f$ \left ( \begin{array}{cc} x \\ y \end{array} ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `below`

```
 * \tparam QRPreconditioner this optional parameter allows to specify the type of QR decomposition that will be used internally
 *                    ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `benoit`

```
//
// Copyright (C) 2009-2010 Benoit Jacob <jacob.benoit.1@gmail.com>
// Copyright (C) 2013-2014 Gael Guennebaud <gael.guennebaud@inria.fr>
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `bidiagonal`

```
 * This JacobiSVD class is a two-sided Jacobi R-SVD decomposition, ensuring optimal reliability and accuracy. The downside is that it's slower than
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `bidiagonalization`

```
 * \li HouseholderQRPreconditioner is the fastest, and less safe and accurate than the pivoting variants. It uses non-pivoting QR.
 *     This is very...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `bidiagonalizing`

```
 * This JacobiSVD class is a two-sided Jacobi R-SVD decomposition, ensuring optimal reliability and accuracy. The downside is that it's slower than
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `bit`

```
            const float n = 1.0f / std::sqrt(1.0f + t * t);
            m_s = std::signbit(y) ? (t * n) : (-t * n);
            m_c = n;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `bool`

```

    bool makeJacobi(const float x, const float y, const float z) {
        if (const float deno = 2.0f * std::abs(y); deno < std::numeric_limits<floa...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `break`

```
            // nonzeroSingularValues = i;
            break;
        }
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `brief`

```
 *
 * \brief Two-sided Jacobi SVD decomposition of a rectangular matrix
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `bug`

```

    // limit for denormal numbers to be considered zero in order to avoid infinite loops (see bug 286)
    constexpr auto considerAsZero = std::numer...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `but`

```
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## C

### `Code`

```
//
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `ColPivHouseholderQRPreconditioner`

```
 * The possible values for QRPreconditioner are:
 * \li ColPivHouseholderQRPreconditioner is the default. In practice it's very safe. It uses column-p...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Concatenates`

```

    /** Concatenates two planar rotation */
    JacobiRotation operator*(const JacobiRotation &other) const {
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Construct`

```

    /** Construct a planar rotation from a cosine-sine pair (\a c, \c s). */
    JacobiRotation(const float c, const float s) : m_c(c), m_s(s) {}
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Contrary`

```
 * \li FullPivHouseholderQRPreconditioner, is the safest and slowest. It uses full-pivoting QR.
 *     Contrary to other QRs, it doesn't allow computi...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Copyright`

```
//
// Copyright (C) 2009-2010 Benoit Jacob <jacob.benoit.1@gmail.com>
// Copyright (C) 2013-2014 Gael Guennebaud <gael.guennebaud@inria.fr>
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `can`

```
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, You can obtain one at http://mozilla.org/MPL/2.0/.

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `cannot`

```
    } else {
        // If d!=0, then t/d cannot overflow because the magnitude of the
        // entries forming d are not too small compared to the ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `case`

```
 *
 * You can ask for only \em thin \a U or \a V to be computed, meaning the following. In case of a rectangular n-by-p matrix, letting \a m be the
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `char`

```

    std::vector<char> column_negative_U(dimension);
    std::vector<int> column_real_idx_U(dimension);
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `checking`

```
 *     JacobiSVD decompositions of square matrices. Non-square matrices require a QR preconditioner. Using this option will result in
 *     faster co...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `class`

```

class JacobiRotation;

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `clock`

```
/** \jacobi_module
 * Applies the clock wise 2D rotation \a j to the set of 2D vectors of coordinates \a x and \a y:
 * \f$ \left ( \begin{array}{cc} ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `cmath`

```
#include <algorithm>
#include <cmath>
#include <limits>
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `code`

```
 *     JacobiSVD decompositions of square matrices. Non-square matrices require a QR preconditioner. Using this option will result in
 *     faster co...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `coeff`

```
    Matrix(float *data, const int dimension) : data_(data), dimension_(dimension) {}
    [[nodiscard]] float coeff(const int i, const int j) const { r...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `coefficient`

```
 *
 * If the input matrix has inf or nan coefficients, the result of the computation is undefined, but the computation is guaranteed to
 * terminate i...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `coefficients`

```
 *
 * If the input matrix has inf or nan coefficients, the result of the computation is undefined, but the computation is guaranteed to
 * terminate i...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `col`

```
/** \ingroup Jacobi_Module
 * Applies the rotation in the plane \a j to the columns \a p and \a q of \c *this, i.e., it computes B = B * J
 * with \f$...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `column`

```
/** \ingroup Jacobi_Module
 * Applies the rotation in the plane \a j to the columns \a p and \a q of \c *this, i.e., it computes B = B * J
 * with \f$...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `columns`

```
/** \ingroup Jacobi_Module
 * Applies the rotation in the plane \a j to the columns \a p and \a q of \c *this, i.e., it computes B = B * J
 * with \f$...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `com`

```
//
// Copyright (C) 2009-2010 Benoit Jacob <jacob.benoit.1@gmail.com>
// Copyright (C) 2013-2014 Gael Guennebaud <gael.guennebaud@inria.fr>
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `compared`

```
        // If d!=0, then t/d cannot overflow because the magnitude of the
        // entries forming d are not too small compared to the ones forming ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `comparison`

```
                // if this 2x2 sub-matrix is not diagonal already...
                // notice that this comparison will evaluate to false if any NaN ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `compilation`

```
 *     JacobiSVD decompositions of square matrices. Non-square matrices require a QR preconditioner. Using this option will result in
 *     faster co...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `complexity`

```
 * This JacobiSVD class is a two-sided Jacobi R-SVD decomposition, ensuring optimal reliability and accuracy. The downside is that it's slower than
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `computation`

```
 *
 * If the input matrix has inf or nan coefficients, the result of the computation is undefined, but the computation is guaranteed to
 * terminate i...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `compute`

```
/** \jacobi_module
 * Applies the rotation in the plane \a j to the rows \a p and \a q of \c *this, i.e., it computes B = J * B,
 * with \f$ B = \left...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `computed`

```
 *
 * You can ask for only \em thin \a U or \a V to be computed, meaning the following. In case of a rectangular n-by-p matrix, letting \a m be the
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `computes`

```
/** \jacobi_module
 * Applies the rotation in the plane \a j to the rows \a p and \a q of \c *this, i.e., it computes B = J * B,
 * with \f$ B = \left...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `computing`

```
 *
 * \tparam _MatrixType the type of the matrix of which we are computing the SVD decomposition
 * \tparam QRPreconditioner this optional parameter a...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `consider`

```

    // limit for denormal numbers to be considered zero in order to avoid infinite loops (see bug 286)
    constexpr auto considerAsZero = std::numer...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `considered`

```

    // limit for denormal numbers to be considered zero in order to avoid infinite loops (see bug 286)
    constexpr auto considerAsZero = std::numer...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `consists`

```
 *
 * SVD decomposition consists in decomposing any n-by-p matrix \a A as a product
 *   \f[ A = U S V^* \f]
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `const`

```
    int dimension_ = 0;
    Matrix(float *data, const int dimension) : data_(data), dimension_(dimension) {}
    [[nodiscard]] float coeff(const int i...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `constexpr`

```
    // only worsening the precision of U and V as we accumulate more rotations
    constexpr auto precision = 2 * std::numeric_limits<float>::epsilon(...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `constructor`

```
public:
    /** Default constructor without any initialization. */
    JacobiRotation() = default;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `coordinates`

```
/** \jacobi_module
 * Applies the clock wise 2D rotation \a j to the set of 2D vectors of coordinates \a x and \a y:
 * \f$ \left ( \begin{array}{cc} ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `copied`

```

// NOTICE: this class is copied from Eigen/src/Jacobi/Jacobi.h
class JacobiRotation {
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `copy`

```
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `correspond`

```
 * You can ask for only \em thin \a U or \a V to be computed, meaning the following. In case of a rectangular n-by-p matrix, letting \a m be the
 * sm...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `corresponding`

```

        // do a sweep: for all index pairs (p,q), perform SVD of the corresponding 2x2 sub-matrix

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `cosine`

```

    /** Construct a planar rotation from a cosine-sine pair (\a c, \c s). */
    JacobiRotation(const float c, const float s) : m_c(c), m_s(s) {}
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `cpp`

```
 * Here's an example demonstrating basic usage:
 * \include JacobiSVD_basic.cpp
 * Output: \verbinclude JacobiSVD_basic.out
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `currently`

```

    // currently we stop when we reach precision 2*epsilon as the last bit of precision can require an unreasonable number of iterations,
    // only...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## D

### `Default`

```
public:
    /** Default constructor without any initialization. */
    JacobiRotation() = default;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `data`

```
struct Matrix {
    float *data_ = nullptr;
    int dimension_ = 0;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `data_`

```
struct Matrix {
    float *data_ = nullptr;
    int dimension_ = 0;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `decomposing`

```
 *
 * SVD decomposition consists in decomposing any n-by-p matrix \a A as a product
 *   \f[ A = U S V^* \f]
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `decomposition`

```
 *
 * \brief Two-sided Jacobi SVD decomposition of a rectangular matrix
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `decompositions`

```
 * \li NoQRPreconditioner allows not to use a QR preconditioner at all. This is useful if you know that you will only be computing
 *     JacobiSVD de...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `decreasing`

```
 *
 * Singular values are always sorted in decreasing order.
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `default`

```
    /** Default constructor without any initialization. */
    JacobiRotation() = default;

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `define`

```
#ifndef EIGEN_JACOBISVD_H
#define EIGEN_JACOBISVD_H

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `demonstrating`

```
 *
 * Here's an example demonstrating basic usage:
 * \include JacobiSVD_basic.cpp
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `deno`

```
    bool makeJacobi(const float x, const float y, const float z) {
        if (const float deno = 2.0f * std::abs(y); deno < std::numeric_limits<float...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `denormal`

```

    // limit for denormal numbers to be considered zero in order to avoid infinite loops (see bug 286)
    constexpr auto considerAsZero = std::numer...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `descending`

```

    /*** step 4. Sort singular values in descending order and compute the number of nonzero singular values ***/

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `diagonal`

```
 *   \f[ A = U S V^* \f]
 * where \a U is a n-by-n unitary, \a V is a p-by-p unitary, and \a S is a n-by-p real positive matrix which is zero outside ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `difficulty`

```
    for (int i = 0; i < dimension; ++i) {
        // m_workMatrix.coeff(i,i) is already real, no difficulty:
        const float a = matrix_A.coeff(i,...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `dimension`

```
    float *data_ = nullptr;
    int dimension_ = 0;
    Matrix(float *data, const int dimension) : data_(data), dimension_(dimension) {}
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `dimension_`

```
    float *data_ = nullptr;
    int dimension_ = 0;
    Matrix(float *data, const int dimension) : data_(data), dimension_(dimension) {}
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `discussion`

```
 * \tparam QRPreconditioner this optional parameter allows to specify the type of QR decomposition that will be used internally
 *                    ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `distributed`

```
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `doesn`

```
 * \li FullPivHouseholderQRPreconditioner, is the safest and slowest. It uses full-pivoting QR.
 *     Contrary to other QRs, it doesn't allow computi...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `don`

```
                // if this 2x2 sub-matrix is not diagonal already...
                // notice that this comparison will evaluate to false if any NaN ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `downside`

```
 *
 * This JacobiSVD class is a two-sided Jacobi R-SVD decomposition, ensuring optimal reliability and accuracy. The downside is that it's slower than...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## E

### `EIGEN_JACOBISVD_H`

```

#ifndef EIGEN_JACOBISVD_H
#define EIGEN_JACOBISVD_H
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Eigen`

```
// This file is part of Eigen, a lightweight C++ template library
// for linear algebra.
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `else`

```
            return false;
        } else {
            const float tau = (x - z) / deno;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `empty`

```
    // output
    if (!U_negative_column.empty()) {
        for (int i = 0; i < dimension; ++i) {
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `end`

```
 * Applies the clock wise 2D rotation \a j to the set of 2D vectors of coordinates \a x and \a y:
 * \f$ \left ( \begin{array}{cc} x \\ y \end{array} ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `ensure`

```

    /*** step 3. The work matrix is now diagonal, so ensure it's positive so its diagonal entries are the singular values ***/

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `ensuring`

```
 *
 * This JacobiSVD class is a two-sided Jacobi R-SVD decomposition, ensuring optimal reliability and accuracy. The downside is that it's slower than...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `entries`

```
        // If d!=0, then t/d cannot overflow because the magnitude of the
        // entries forming d are not too small compared to the ones forming ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `epsilon`

```

    // currently we stop when we reach precision 2*epsilon as the last bit of precision can require an unreasonable number of iterations,
    // only...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `evaluate`

```
                // if this 2x2 sub-matrix is not diagonal already...
                // notice that this comparison will evaluate to false if any NaN ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `example`

```
 *
 * Here's an example demonstrating basic usage:
 * \include JacobiSVD_basic.cpp
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `executable`

```
 *     JacobiSVD decompositions of square matrices. Non-square matrices require a QR preconditioner. Using this option will result in
 *     faster co...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `explicitly`

```
 *
 * This JacobiSVD decomposition computes only the singular values by default. If you want \a U or \a V, you need to ask for them explicitly.
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `extra_buffer`

```
// NOTICE: this function is modified from Eigen/src/SVD/JacobiSVD.h
// extra_buffer size:
// if NEED_SORT_SINGULAR, need dimension * (2 * dimension + ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## F

### `Form`

```
//
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `FullPivHouseholderQRPreconditioner`

```
 * \li ColPivHouseholderQRPreconditioner is the default. In practice it's very safe. It uses column-pivoting QR.
 * \li FullPivHouseholderQRPreconditi...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `factor`

```

    // Scaling factor to reduce over/under-flows
    float scale = std::accumulate(A, A + dimension * dimension, 0.0f, [](float acc, float val) -> fl...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `false`

```
            m_s = 0.0f;
            return false;
        } else {
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `faster`

```
 * bidiagonalizing SVD algorithms for large square matrices; however its complexity is still \f$ O(n^2p) \f$ where \a n is the smaller dimension and
 ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `fastest`

```
 *     Contrary to other QRs, it doesn't allow computing thin unitaries.
 * \li HouseholderQRPreconditioner is the fastest, and less safe and accurate...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `file`

```
// This file is part of Eigen, a lightweight C++ template library
// for linear algebra.
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `fill_n`

```
        }
        std::fill_n(U, dimension * dimension, 0.0f);
        for (int i = 0; i < dimension; i++) {
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `finished`

```

    bool finished = false;
    while (!finished) {
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `finite`

```
 * If the input matrix has inf or nan coefficients, the result of the computation is undefined, but the computation is guaranteed to
 * terminate in f...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `first`

```
 * smaller value among \a n and \a p, there are only \a m singular vectors; the remaining columns of \a U and \a V do not correspond to actual
 * sing...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `float`

```
struct Matrix {
    float *data_ = nullptr;
    int dimension_ = 0;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `flows`

```

    // Scaling factor to reduce over/under-flows
    float scale = std::accumulate(A, A + dimension * dimension, 0.0f, [](float acc, float val) -> fl...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `following`

```
 *
 * You can ask for only \em thin \a U or \a V to be computed, meaning the following. In case of a rectangular n-by-p matrix, letting \a m be the
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `for`

```
// This file is part of Eigen, a lightweight C++ template library
// for linear algebra.
//
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `forever`

```
                // notice that this comparison will evaluate to false if any NaN is involved, ensuring that NaN's don't
                // keep us ite...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `formed`

```
 * smaller value among \a n and \a p, there are only \a m singular vectors; the remaining columns of \a U and \a V do not correspond to actual
 * sing...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `forming`

```
        // If d!=0, then t/d cannot overflow because the magnitude of the
        // entries forming d are not too small compared to the ones forming ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `from`

```

// NOTICE: this class is copied from Eigen/src/Jacobi/Jacobi.h
class JacobiRotation {
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `full`

```
 * \li ColPivHouseholderQRPreconditioner is the default. In practice it's very safe. It uses column-pivoting QR.
 * \li FullPivHouseholderQRPreconditi...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `function`

```

// NOTICE: this function is copied from Eigen/src/Jacobi/Jacobi.h
/** \jacobi_module
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## G

### `Gael`

```
// Copyright (C) 2009-2010 Benoit Jacob <jacob.benoit.1@gmail.com>
// Copyright (C) 2013-2014 Gael Guennebaud <gael.guennebaud@inria.fr>
//
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Guennebaud`

```
// Copyright (C) 2009-2010 Benoit Jacob <jacob.benoit.1@gmail.com>
// Copyright (C) 2013-2014 Gael Guennebaud <gael.guennebaud@inria.fr>
//
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `gael`

```
// Copyright (C) 2009-2010 Benoit Jacob <jacob.benoit.1@gmail.com>
// Copyright (C) 2013-2014 Gael Guennebaud <gael.guennebaud@inria.fr>
//
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `gmail`

```
//
// Copyright (C) 2009-2010 Benoit Jacob <jacob.benoit.1@gmail.com>
// Copyright (C) 2013-2014 Gael Guennebaud <gael.guennebaud@inria.fr>
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `greater`

```
 * bidiagonalizing SVD algorithms for large square matrices; however its complexity is still \f$ O(n^2p) \f$ where \a n is the smaller dimension and
 ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `guaranteed`

```
 *
 * If the input matrix has inf or nan coefficients, the result of the computation is undefined, but the computation is guaranteed to
 * terminate i...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `guennebaud`

```
// Copyright (C) 2009-2010 Benoit Jacob <jacob.benoit.1@gmail.com>
// Copyright (C) 2013-2014 Gael Guennebaud <gael.guennebaud@inria.fr>
//
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## H

### `Here`

```
 *
 * Here's an example demonstrating basic usage:
 * \include JacobiSVD_basic.cpp
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `HouseholderQRPreconditioner`

```
 * The possible values for QRPreconditioner are:
 * \li ColPivHouseholderQRPreconditioner is the default. In practice it's very safe. It uses column-p...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `However`

```
 *     This is very similar in safety and accuracy to the bidiagonalization process used by bidiagonalizing SVD algorithms (since bidiagonalization
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `has`

```
 *
 * If the input matrix has inf or nan coefficients, the result of the computation is undefined, but the computation is guaranteed to
 * terminate i...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `however`

```
 * This JacobiSVD class is a two-sided Jacobi R-SVD decomposition, ensuring optimal reliability and accuracy. The downside is that it's slower than
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `http`

```
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, You can obtain one at http://mozilla.org/MPL/2.0/.

```

[↑ Back to docs](JacobiSVD_h_docs.md)


## I

### `ifdef`

```

#ifdef NEED_SORT_SINGULAR
inline void JacobiSVDSolve(const int dimension, float *A, float *output_U, float *output_V, float *extra_buffer) {
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `ifndef`

```

#ifndef EIGEN_JACOBISVD_H
#define EIGEN_JACOBISVD_H
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `include`

```

#include <algorithm>
#include <cmath>
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `incrx`

```
 */
inline void apply_rotation_in_the_plane(float *x, const int incrx, float *y, const int incry, const int size, const JacobiRotation &j) {
    const...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `incry`

```
 */
inline void apply_rotation_in_the_plane(float *x, const int incrx, float *y, const int incry, const int size, const JacobiRotation &j) {
    const...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `index`

```

        // do a sweep: for all index pairs (p,q), perform SVD of the corresponding 2x2 sub-matrix

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `indices`

```
                    finished = false;
                    // perform SVD decomposition of 2x2 sub-matrix corresponding to indices p,q to make it diago...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `inf`

```
 *
 * If the input matrix has inf or nan coefficients, the result of the computation is undefined, but the computation is guaranteed to
 * terminate i...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `infinite`

```

    // limit for denormal numbers to be considered zero in order to avoid infinite loops (see bug 286)
    constexpr auto considerAsZero = std::numer...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `ingroup`

```
// NOTICE: this function is copied from Eigen/src/Jacobi/Jacobi.h
/** \ingroup Jacobi_Module
 * Applies the rotation in the plane \a j to the columns ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `inherently`

```
 *     This is very similar in safety and accuracy to the bidiagonalization process used by bidiagonalizing SVD algorithms (since bidiagonalization
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `initialization`

```
public:
    /** Default constructor without any initialization. */
    JacobiRotation() = default;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `inline`

```
    [[nodiscard]] float coeff(const int i, const int j) const { return data_[i * dimension_ + j]; }
    inline void applyOnTheLeft(int p, int q, const...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `inner_matrix`

```
inline void real_2x2_jacobi_svd(const Matrix &matrix, const int p, const int q, JacobiRotation &j_left, JacobiRotation &j_right) {
    float inner_mat...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `input`

```
 *
 * If the input matrix has inf or nan coefficients, the result of the computation is undefined, but the computation is guaranteed to
 * terminate i...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `inria`

```
// Copyright (C) 2009-2010 Benoit Jacob <jacob.benoit.1@gmail.com>
// Copyright (C) 2013-2014 Gael Guennebaud <gael.guennebaud@inria.fr>
//
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `int`

```
    float *data_ = nullptr;
    int dimension_ = 0;
    Matrix(float *data, const int dimension) : data_(data), dimension_(dimension) {}
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `internal`

```

namespace internal {

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `internally`

```
 * \tparam _MatrixType the type of the matrix of which we are computing the SVD decomposition
 * \tparam QRPreconditioner this optional parameter allo...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `involved`

```
                // if this 2x2 sub-matrix is not diagonal already...
                // notice that this comparison will evaluate to false if any NaN ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `iota`

```
    std::vector<int> column_real_idx_U(dimension);
    std::iota(column_real_idx_U.begin(), column_real_idx_U.end(), 0);
    std::vector column_real_i...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `is`

```
// This file is part of Eigen, a lightweight C++ template library
// for linear algebra.
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `iterarive`

```
 *     This is very similar in safety and accuracy to the bidiagonalization process used by bidiagonalizing SVD algorithms (since bidiagonalization
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `iterating`

```
                // notice that this comparison will evaluate to false if any NaN is involved, ensuring that NaN's don't
                // keep us ite...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `iteration`

```
 *     is inherently non-pivoting). However the resulting SVD is still more reliable than bidiagonalizing SVDs because the Jacobi-based iterarive
 *  ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `iterations`

```
 *     is inherently non-pivoting). However the resulting SVD is still more reliable than bidiagonalizing SVDs because the Jacobi-based iterarive
 *  ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `its`

```
#include <cmath>
#include <limits>
#include <numeric>
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## J

### `Jacob`

```
//
// Copyright (C) 2009-2010 Benoit Jacob <jacob.benoit.1@gmail.com>
// Copyright (C) 2013-2014 Gael Guennebaud <gael.guennebaud@inria.fr>
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Jacobi`

```

class JacobiRotation;

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `JacobiRotation`

```

class JacobiRotation;

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `JacobiSVD`

```
 *
 * \class JacobiSVD
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `JacobiSVDSolve`

```
#ifdef NEED_SORT_SINGULAR
inline void JacobiSVDSolve(const int dimension, float *A, float *output_U, float *output_V, float *extra_buffer) {
    float...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `JacobiSVD_basic`

```
 * Here's an example demonstrating basic usage:
 * \include JacobiSVD_basic.cpp
 * Output: \verbinclude JacobiSVD_basic.out
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Jacobi_Module`

```
// NOTICE: this function is copied from Eigen/src/Jacobi/Jacobi.h
/** \ingroup Jacobi_Module
 * Applies the rotation in the plane \a j to the columns ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `j_left`

```
// NOTICE: this function is copied from Eigen/src/misc/RealSvd2x2.h
inline void real_2x2_jacobi_svd(const Matrix &matrix, const int p, const int q, Ja...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `j_right`

```
// NOTICE: this function is copied from Eigen/src/misc/RealSvd2x2.h
inline void real_2x2_jacobi_svd(const Matrix &matrix, const int p, const int q, Ja...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `jacob`

```
//
// Copyright (C) 2009-2010 Benoit Jacob <jacob.benoit.1@gmail.com>
// Copyright (C) 2013-2014 Gael Guennebaud <gael.guennebaud@inria.fr>
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `jacobi_module`

```
// NOTICE: this function is copied from Eigen/src/Jacobi/Jacobi.h
/** \jacobi_module
 * Applies the clock wise 2D rotation \a j to the set of 2D vecto...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## K

### `keep`

```
                // notice that this comparison will evaluate to false if any NaN is involved, ensuring that NaN's don't
                // keep us ite...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `know`

```
 * where \a U is a n-by-n unitary, \a V is a p-by-p unitary, and \a S is a n-by-p real positive matrix which is zero outside of its main diagonal;
 * ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `known`

```
 * where \a U is a n-by-n unitary, \a V is a p-by-p unitary, and \a S is a n-by-p real positive matrix which is zero outside of its main diagonal;
 * ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## L

### `License`

```
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `large`

```
 * This JacobiSVD class is a two-sided Jacobi R-SVD decomposition, ensuring optimal reliability and accuracy. The downside is that it's slower than
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `largest`

```

                        // keep track of the largest diagonal coefficient
                        maxDiagEntry = std::max(maxDiagEntry, std::max(std:...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `last`

```

    // currently we stop when we reach precision 2*epsilon as the last bit of precision can require an unreasonable number of iterations,
    // only...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `least`

```
 * singular vectors. Asking for \em thin \a U or \a V means asking for only their \a m first columns to be formed. So \a U is then a n-by-m matrix,
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `left`

```
 * Applies the clock wise 2D rotation \a j to the set of 2D vectors of coordinates \a x and \a y:
 * \f$ \left ( \begin{array}{cc} x \\ y \end{array} ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `less`

```
 *     Contrary to other QRs, it doesn't allow computing thin unitaries.
 * \li HouseholderQRPreconditioner is the fastest, and less safe and accurate...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `letting`

```
 *
 * You can ask for only \em thin \a U or \a V to be computed, meaning the following. In case of a rectangular n-by-p matrix, letting \a m be the
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `library`

```
// This file is part of Eigen, a lightweight C++ template library
// for linear algebra.
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `lightweight`

```
// This file is part of Eigen, a lightweight C++ template library
// for linear algebra.
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `like`

```
 * \a p is the greater dimension, meaning that it is still of the same order of complexity as the faster bidiagonalizing R-SVD algorithms.
 * In parti...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `likely`

```
    float scale = std::accumulate(A, A + dimension * dimension, 0.0f, [](float acc, float val) -> float { return std::max(acc, std::abs(val)); });
   ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `limit`

```
#include <cmath>
#include <limits>
#include <numeric>
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `limits`

```
#include <cmath>
#include <limits>
#include <numeric>
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `linear`

```
// This file is part of Eigen, a lightweight C++ template library
// for linear algebra.
//
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `loops`

```

    // limit for denormal numbers to be considered zero in order to avoid infinite loops (see bug 286)
    constexpr auto considerAsZero = std::numer...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## M

### `MPL`

```
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Matrix`

```

struct Matrix {
    float *data_ = nullptr;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `MatrixBase`

```
 *
 * \sa MatrixBase::applyOnTheLeft(), MatrixBase::applyOnTheRight()
 */
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Mozilla`

```
//
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `m_c`

```
    /** Construct a planar rotation from a cosine-sine pair (\a c, \c s). */
    JacobiRotation(const float c, const float s) : m_c(c), m_s(s) {}

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `m_s`

```
    /** Construct a planar rotation from a cosine-sine pair (\a c, \c s). */
    JacobiRotation(const float c, const float s) : m_c(c), m_s(s) {}

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `magnitude`

```
    } else {
        // If d!=0, then t/d cannot overflow because the magnitude of the
        // entries forming d are not too small compared to the ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `main`

```
 *   \f[ A = U S V^* \f]
 * where \a U is a n-by-n unitary, \a V is a p-by-p unitary, and \a S is a n-by-p real positive matrix which is zero outside ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `make`

```

    bool makeJacobi(const float x, const float y, const float z) {
        if (const float deno = 2.0f * std::abs(y); deno < std::numeric_limits<floa...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `matrices`

```
 * \tparam QRPreconditioner this optional parameter allows to specify the type of QR decomposition that will be used internally
 *                    ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `matrix`

```
// NOTICE: this function is copied from Eigen/src/misc/RealSvd2x2.h
inline void real_2x2_jacobi_svd(const Matrix &matrix, const int p, const int q, Ja...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `max`

```
    // Scaling factor to reduce over/under-flows
    float scale = std::accumulate(A, A + dimension * dimension, 0.0f, [](float acc, float val) -> flo...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `max_element`

```
    for (int i = 0; i < dimension; ++i) {
        const auto max_tail_ptr = std::max_element(S + i, S + dimension);
        if (*max_tail_ptr == 0.0f)...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `max_tail_ptr`

```
    for (int i = 0; i < dimension; ++i) {
        const auto max_tail_ptr = std::max_element(S + i, S + dimension);
        if (*max_tail_ptr == 0.0f)...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `meaning`

```
 *
 * You can ask for only \em thin \a U or \a V to be computed, meaning the following. In case of a rectangular n-by-p matrix, letting \a m be the
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `means`

```
 * smaller value among \a n and \a p, there are only \a m singular vectors; the remaining columns of \a U and \a V do not correspond to actual
 * sing...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `min`

```
    bool makeJacobi(const float x, const float y, const float z) {
        if (const float deno = 2.0f * std::abs(y); deno < std::numeric_limits<float...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `misc`

```

// NOTICE: this function is copied from Eigen/src/misc/RealSvd2x2.h
inline void real_2x2_jacobi_svd(const Matrix &matrix, const int p, const int q, J...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `modified`

```

// NOTICE: this function is modified from Eigen/src/SVD/JacobiSVD.h
// extra_buffer size:
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `more`

```
 *     This is very similar in safety and accuracy to the bidiagonalization process used by bidiagonalizing SVD algorithms (since bidiagonalization
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `mozilla`

```
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, You can obtain one at http://mozilla.org/MPL/2.0/.

```

[↑ Back to docs](JacobiSVD_h_docs.md)


## N

### `NEED_SORT_SINGULAR`

```
// extra_buffer size:
// if NEED_SORT_SINGULAR, need dimension * (2 * dimension + 1)

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `NOTICE`

```

// NOTICE: this class is copied from Eigen/src/Jacobi/Jacobi.h
class JacobiRotation {
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `NaN`

```
                // if this 2x2 sub-matrix is not diagonal already...
                // notice that this comparison will evaluate to false if any NaN ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `NoQRPreconditioner`

```
 *     process is more reliable than the optimized bidiagonal SVD iterations.
 * \li NoQRPreconditioner allows not to use a QR preconditioner at all. ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Non`

```
 * \li NoQRPreconditioner allows not to use a QR preconditioner at all. This is useful if you know that you will only be computing
 *     JacobiSVD de...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Notice`

```
 * singular vectors. Asking for \em thin \a U or \a V means asking for only their \a m first columns to be formed. So \a U is then a n-by-m matrix,
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `namespace`

```

namespace Eigen {

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `nan`

```
 *
 * If the input matrix has inf or nan coefficients, the result of the computation is undefined, but the computation is guaranteed to
 * terminate i...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `need`

```
 *
 * This JacobiSVD decomposition computes only the singular values by default. If you want \a U or \a V, you need to ask for them explicitly.
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `needed`

```
 *     faster compilation and smaller executable code. It won't significantly speed up computation, since JacobiSVD is always checking
 *     if QR pr...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `nodiscard`

```
    Matrix(float *data, const int dimension) : data_(data), dimension_(dimension) {}
    [[nodiscard]] float coeff(const int i, const int j) const { r...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `non`

```
 * \tparam QRPreconditioner this optional parameter allows to specify the type of QR decomposition that will be used internally
 *                    ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `nonzero`

```

    /*** step 4. Sort singular values in descending order and compute the number of nonzero singular values ***/

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `not`

```
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `notice`

```
                // if this 2x2 sub-matrix is not diagonal already...
                // notice that this comparison will evaluate to false if any NaN ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `now`

```
 * where \a U is a n-by-n unitary, \a V is a p-by-p unitary, and \a S is a n-by-p real positive matrix which is zero outside of its main diagonal;
 * ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `nullptr`

```
struct Matrix {
    float *data_ = nullptr;
    int dimension_ = 0;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `number`

```

    // currently we stop when we reach precision 2*epsilon as the last bit of precision can require an unreasonable number of iterations,
    // only...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `numbers`

```

    // limit for denormal numbers to be considered zero in order to avoid infinite loops (see bug 286)
    constexpr auto considerAsZero = std::numer...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `numeric`

```
#include <limits>
#include <numeric>
#include <vector>
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `numeric_limits`

```
    bool makeJacobi(const float x, const float y, const float z) {
        if (const float deno = 2.0f * std::abs(y); deno < std::numeric_limits<float...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## O

### `Output`

```
 * \include JacobiSVD_basic.cpp
 * Output: \verbinclude JacobiSVD_basic.out
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `obtain`

```
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, You can obtain one at http://mozilla.org/MPL/2.0/.

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `one`

```
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, You can obtain one at http://mozilla.org/MPL/2.0/.

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `ones`

```
        // If d!=0, then t/d cannot overflow because the magnitude of the
        // entries forming d are not too small compared to the ones forming ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `only`

```
 *
 * This JacobiSVD decomposition computes only the singular values by default. If you want \a U or \a V, you need to ask for them explicitly.
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `operator`

```
    /** Concatenates two planar rotation */
    JacobiRotation operator*(const JacobiRotation &other) const {
        return JacobiRotation(m_c * othe...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `optimal`

```
 *
 * This JacobiSVD class is a two-sided Jacobi R-SVD decomposition, ensuring optimal reliability and accuracy. The downside is that it's slower than...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `optimized`

```
 *     is inherently non-pivoting). However the resulting SVD is still more reliable than bidiagonalizing SVDs because the Jacobi-based iterarive
 *  ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `option`

```
 * \tparam _MatrixType the type of the matrix of which we are computing the SVD decomposition
 * \tparam QRPreconditioner this optional parameter allo...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `optional`

```
 * \tparam _MatrixType the type of the matrix of which we are computing the SVD decomposition
 * \tparam QRPreconditioner this optional parameter allo...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `order`

```
 *
 * Singular values are always sorted in decreasing order.
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `org`

```
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, You can obtain one at http://mozilla.org/MPL/2.0/.

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `other`

```
    /** Concatenates two planar rotation */
    JacobiRotation operator*(const JacobiRotation &other) const {
        return JacobiRotation(m_c * othe...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `out`

```
public:
    /** Default constructor without any initialization. */
    JacobiRotation() = default;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `output`

```
#ifdef NEED_SORT_SINGULAR
inline void JacobiSVDSolve(const int dimension, float *A, float *output_U, float *output_V, float *extra_buffer) {
    float...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `outside`

```
 *   \f[ A = U S V^* \f]
 * where \a U is a n-by-n unitary, \a V is a p-by-p unitary, and \a S is a n-by-p real positive matrix which is zero outside ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `over`

```
    } else {
        // If d!=0, then t/d cannot overflow because the magnitude of the
        // entries forming d are not too small compared to the ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `overflow`

```
    } else {
        // If d!=0, then t/d cannot overflow because the magnitude of the
        // entries forming d are not too small compared to the ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## P

### `Public`

```
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `pair`

```

    /** Construct a planar rotation from a cosine-sine pair (\a c, \c s). */
    JacobiRotation(const float c, const float s) : m_c(c), m_s(s) {}
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `pairs`

```

        // do a sweep: for all index pairs (p,q), perform SVD of the corresponding 2x2 sub-matrix

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `parameter`

```
 * \tparam _MatrixType the type of the matrix of which we are computing the SVD decomposition
 * \tparam QRPreconditioner this optional parameter allo...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `part`

```
// This file is part of Eigen, a lightweight C++ template library
// for linear algebra.
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `particular`

```
 * \a p is the greater dimension, meaning that it is still of the same order of complexity as the faster bidiagonalizing R-SVD algorithms.
 * In parti...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `perform`

```

        // do a sweep: for all index pairs (p,q), perform SVD of the corresponding 2x2 sub-matrix

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `pivoting`

```
 * The possible values for QRPreconditioner are:
 * \li ColPivHouseholderQRPreconditioner is the default. In practice it's very safe. It uses column-p...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `planar`

```

    /** Construct a planar rotation from a cosine-sine pair (\a c, \c s). */
    JacobiRotation(const float c, const float s) : m_c(c), m_s(s) {}
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `plane`

```
 */
inline void apply_rotation_in_the_plane(float *x, const int incrx, float *y, const int incry, const int size, const JacobiRotation &j) {
    const...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `pos`

```

    /** Returns the transposed transformation */
    JacobiRotation transpose() const { return JacobiRotation(m_c, -m_s); }
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `positive`

```
 *   \f[ A = U S V^* \f]
 * where \a U is a n-by-n unitary, \a V is a p-by-p unitary, and \a S is a n-by-p real positive matrix which is zero outside ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `possible`

```
 * \tparam QRPreconditioner this optional parameter allows to specify the type of QR decomposition that will be used internally
 *                    ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `practice`

```
 * The possible values for QRPreconditioner are:
 * \li ColPivHouseholderQRPreconditioner is the default. In practice it's very safe. It uses column-p...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `precision`

```

    // currently we stop when we reach precision 2*epsilon as the last bit of precision can require an unreasonable number of iterations,
    // only...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `preconditioner`

```
 *     process is more reliable than the optimized bidiagonal SVD iterations.
 * \li NoQRPreconditioner allows not to use a QR preconditioner at all. ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `preconditioning`

```
 *     faster compilation and smaller executable code. It won't significantly speed up computation, since JacobiSVD is always checking
 *     if QR pr...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `process`

```
 * \li HouseholderQRPreconditioner is the fastest, and less safe and accurate than the pivoting variants. It uses non-pivoting QR.
 *     This is very...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `product`

```
 *
 * SVD decomposition consists in decomposing any n-by-p matrix \a A as a product
 *   \f[ A = U S V^* \f]
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `public`

```
class JacobiRotation {
public:
    /** Default constructor without any initialization. */
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `push_back`

```
        if (matrix_A.coeff(i, i) < 0.0f) {
            U_negative_column.push_back(i);
        }
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## Q

### `QRPreconditioner`

```
 * \tparam _MatrixType the type of the matrix of which we are computing the SVD decomposition
 * \tparam QRPreconditioner this optional parameter allo...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `QRs`

```
 * \li FullPivHouseholderQRPreconditioner, is the safest and slowest. It uses full-pivoting QR.
 *     Contrary to other QRs, it doesn't allow computi...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## R

### `RealSvd2x2`

```

// NOTICE: this function is copied from Eigen/src/misc/RealSvd2x2.h
inline void real_2x2_jacobi_svd(const Matrix &matrix, const int p, const int q, J...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Removed`

```
    /*** step 1. The R-SVD step: we use a QR decomposition to reduce to the case of a square matrix */
    // Removed because we only consider square ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Returns`

```

    /** Returns the transposed transformation */
    JacobiRotation transpose() const { return JacobiRotation(m_c, -m_s); }
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `reach`

```

    // currently we stop when we reach precision 2*epsilon as the last bit of precision can require an unreasonable number of iterations,
    // only...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `real`

```
// NOTICE: this function is copied from Eigen/src/misc/RealSvd2x2.h
inline void real_2x2_jacobi_svd(const Matrix &matrix, const int p, const int q, Ja...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `real_2x2_jacobi_svd`

```
// NOTICE: this function is copied from Eigen/src/misc/RealSvd2x2.h
inline void real_2x2_jacobi_svd(const Matrix &matrix, const int p, const int q, Ja...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `reasonable`

```
 * If the input matrix has inf or nan coefficients, the result of the computation is undefined, but the computation is guaranteed to
 * terminate in f...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `rectangular`

```
 *
 * \brief Two-sided Jacobi SVD decomposition of a rectangular matrix
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `reduce`

```

    // Scaling factor to reduce over/under-flows
    float scale = std::accumulate(A, A + dimension * dimension, 0.0f, [](float acc, float val) -> fl...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `reliability`

```
 *
 * This JacobiSVD class is a two-sided Jacobi R-SVD decomposition, ensuring optimal reliability and accuracy. The downside is that it's slower than...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `reliable`

```
 *     This is very similar in safety and accuracy to the bidiagonalization process used by bidiagonalizing SVD algorithms (since bidiagonalization
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `remaining`

```
 * You can ask for only \em thin \a U or \a V to be computed, meaning the following. In case of a rectangular n-by-p matrix, letting \a m be the
 * sm...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `require`

```
 * \li NoQRPreconditioner allows not to use a QR preconditioner at all. This is useful if you know that you will only be computing
 *     JacobiSVD de...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `respectively`

```
 * the diagonal entries of S are known as the \em singular \em values of \a A and the columns of \a U and \a V are known as the left
 * and right \em ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `result`

```
 *
 * If the input matrix has inf or nan coefficients, the result of the computation is undefined, but the computation is guaranteed to
 * terminate i...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `resulting`

```
 *     This is very similar in safety and accuracy to the bidiagonalization process used by bidiagonalizing SVD algorithms (since bidiagonalization
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `return`

```
    Matrix(float *data, const int dimension) : data_(data), dimension_(dimension) {}
    [[nodiscard]] float coeff(const int i, const int j) const { r...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `right`

```
//
// Copyright (C) 2009-2010 Benoit Jacob <jacob.benoit.1@gmail.com>
// Copyright (C) 2013-2014 Gael Guennebaud <gael.guennebaud@inria.fr>
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `rot1`

```
    Matrix m(inner_matrix, 2);
    JacobiRotation rot1;
    const auto t = m.coeff(0, 0) + m.coeff(1, 1);
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `rotation`

```

    /** Construct a planar rotation from a cosine-sine pair (\a c, \c s). */
    JacobiRotation(const float c, const float s) : m_c(c), m_s(s) {}
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `rotations`

```
    // currently we stop when we reach precision 2*epsilon as the last bit of precision can require an unreasonable number of iterations,
    // only ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `row`

```
/** \jacobi_module
 * Applies the rotation in the plane \a j to the rows \a p and \a q of \c *this, i.e., it computes B = J * B,
 * with \f$ B = \left...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `rows`

```
/** \jacobi_module
 * Applies the rotation in the plane \a j to the rows \a p and \a q of \c *this, i.e., it computes B = J * B,
 * with \f$ B = \left...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## S

### `S`

```
//
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `SVD`

```

#ifndef EIGEN_JACOBISVD_H
#define EIGEN_JACOBISVD_H
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `SVD_Module`

```

/** \ingroup SVD_Module
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `SVDs`

```
 *     This is very similar in safety and accuracy to the bidiagonalization process used by bidiagonalizing SVD algorithms (since bidiagonalization
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Scaling`

```

    // Scaling factor to reduce over/under-flows
    float scale = std::accumulate(A, A + dimension * dimension, 0.0f, [](float acc, float val) -> fl...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `See`

```
 * \tparam QRPreconditioner this optional parameter allows to specify the type of QR decomposition that will be used internally
 *                    ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Similarly`

```
                // notice that this comparison will evaluate to false if any NaN is involved, ensuring that NaN's don't
                // keep us ite...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Singular`

```
 *
 * Singular values are always sorted in decreasing order.
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Sort`

```

    /*** step 4. Sort singular values in descending order and compute the number of nonzero singular values ***/

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Source`

```
//
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `safe`

```
 * The possible values for QRPreconditioner are:
 * \li ColPivHouseholderQRPreconditioner is the default. In practice it's very safe. It uses column-p...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `safest`

```
 * \li ColPivHouseholderQRPreconditioner is the default. In practice it's very safe. It uses column-pivoting QR.
 * \li FullPivHouseholderQRPreconditi...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `safety`

```
 * \li HouseholderQRPreconditioner is the fastest, and less safe and accurate than the pivoting variants. It uses non-pivoting QR.
 *     This is very...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `same`

```
 * bidiagonalizing SVD algorithms for large square matrices; however its complexity is still \f$ O(n^2p) \f$ where \a n is the smaller dimension and
 ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `scale`

```
    // Scaling factor to reduce over/under-flows
    float scale = std::accumulate(A, A + dimension * dimension, 0.0f, [](float acc, float val) -> flo...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `see`

```

    // limit for denormal numbers to be considered zero in order to avoid infinite loops (see bug 286)
    constexpr auto considerAsZero = std::numer...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `set`

```
/** \jacobi_module
 * Applies the clock wise 2D rotation \a j to the set of 2D vectors of coordinates \a x and \a y:
 * \f$ \left ( \begin{array}{cc} ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `sided`

```
 *
 * \brief Two-sided Jacobi SVD decomposition of a rectangular matrix
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `signbit`

```
            const float n = 1.0f / std::sqrt(1.0f + t * t);
            m_s = std::signbit(y) ? (t * n) : (-t * n);
            m_c = n;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `significantly`

```
 *     JacobiSVD decompositions of square matrices. Non-square matrices require a QR preconditioner. Using this option will result in
 *     faster co...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `similar`

```
 * \li HouseholderQRPreconditioner is the fastest, and less safe and accurate than the pivoting variants. It uses non-pivoting QR.
 *     This is very...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `since`

```
 * \li HouseholderQRPreconditioner is the fastest, and less safe and accurate than the pivoting variants. It uses non-pivoting QR.
 *     This is very...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `sine`

```

    /** Construct a planar rotation from a cosine-sine pair (\a c, \c s). */
    JacobiRotation(const float c, const float s) : m_c(c), m_s(s) {}
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `singular`

```
 * where \a U is a n-by-n unitary, \a V is a p-by-p unitary, and \a S is a n-by-p real positive matrix which is zero outside of its main diagonal;
 * ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `size`

```
 */
inline void apply_rotation_in_the_plane(float *x, const int incrx, float *y, const int incry, const int size, const JacobiRotation &j) {
    const...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `slower`

```
 *
 * This JacobiSVD class is a two-sided Jacobi R-SVD decomposition, ensuring optimal reliability and accuracy. The downside is that it's slower than...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `slowest`

```
 * \li ColPivHouseholderQRPreconditioner is the default. In practice it's very safe. It uses column-pivoting QR.
 * \li FullPivHouseholderQRPreconditi...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `small`

```
        // If d!=0, then t/d cannot overflow because the magnitude of the
        // entries forming d are not too small compared to the ones forming ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `smaller`

```
 * You can ask for only \em thin \a U or \a V to be computed, meaning the following. In case of a rectangular n-by-p matrix, letting \a m be the
 * sm...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `solving`

```
 * singular vectors. Asking for \em thin \a U or \a V means asking for only their \a m first columns to be formed. So \a U is then a n-by-m matrix,
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `sort`

```
 *
 * Singular values are always sorted in decreasing order.
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `sorted`

```
 *
 * Singular values are always sorted in decreasing order.
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `specify`

```
 * \tparam _MatrixType the type of the matrix of which we are computing the SVD decomposition
 * \tparam QRPreconditioner this optional parameter allo...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `speed`

```
 *     JacobiSVD decompositions of square matrices. Non-square matrices require a QR preconditioner. Using this option will result in
 *     faster co...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `sqrt`

```
            const float tau = (x - z) / deno;
            const float w = std::sqrt(1.0f + tau * tau);
            const float t = 1.0f / ((tau > 0.0f...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `square`

```
 * \tparam QRPreconditioner this optional parameter allows to specify the type of QR decomposition that will be used internally
 *                    ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `squareness`

```
 * \a p is the greater dimension, meaning that it is still of the same order of complexity as the faster bidiagonalizing R-SVD algorithms.
 * In parti...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `squares`

```
 * singular vectors. Asking for \em thin \a U or \a V means asking for only their \a m first columns to be formed. So \a U is then a n-by-m matrix,
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `src`

```

// NOTICE: this class is copied from Eigen/src/Jacobi/Jacobi.h
class JacobiRotation {
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `static_cast`

```
        }
        if (const int pos = static_cast<int>(max_tail_ptr - S); pos != i) {
            std::swap(S[i], S[pos]);
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `std`

```
    bool makeJacobi(const float x, const float y, const float z) {
        if (const float deno = 2.0f * std::abs(y); deno < std::numeric_limits<float...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `step`

```
 * \tparam QRPreconditioner this optional parameter allows to specify the type of QR decomposition that will be used internally
 *                    ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `still`

```
 * This JacobiSVD class is a two-sided Jacobi R-SVD decomposition, ensuring optimal reliability and accuracy. The downside is that it's slower than
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `stop`

```

    // currently we stop when we reach precision 2*epsilon as the last bit of precision can require an unreasonable number of iterations,
    // only...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `struct`

```

struct Matrix {
    float *data_ = nullptr;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `sub`

```
//
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `subject`

```
//
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `swap`

```
        if (const int pos = static_cast<int>(max_tail_ptr - S); pos != i) {
            std::swap(S[i], S[pos]);
            std::swap(column_real_idx...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `sweep`

```

        // do a sweep: for all index pairs (p,q), perform SVD of the corresponding 2x2 sub-matrix

```

[↑ Back to docs](JacobiSVD_h_docs.md)


## T

### `The`

```
    [[nodiscard]] float coeff(const int i, const int j) const { return data_[i * dimension_ + j]; }
    inline void applyOnTheLeft(int p, int q, const...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `This`

```
// This file is part of Eigen, a lightweight C++ template library
// for linear algebra.
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Two`

```
 *
 * \brief Two-sided Jacobi SVD decomposition of a rectangular matrix
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `takes`

```
 * \a p is the greater dimension, meaning that it is still of the same order of complexity as the faster bidiagonalizing R-SVD algorithms.
 * In parti...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `tau`

```
        } else {
            const float tau = (x - z) / deno;
            const float w = std::sqrt(1.0f + tau * tau);
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `template`

```
// This file is part of Eigen, a lightweight C++ template library
// for linear algebra.
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `terminate`

```
 * If the input matrix has inf or nan coefficients, the result of the computation is undefined, but the computation is guaranteed to
 * terminate in f...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `terms`

```
//
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `text`

```
 * Applies the rotation in the plane \a j to the rows \a p and \a q of \c *this, i.e., it computes B = J * B,
 * with \f$ B = \left ( \begin{array}{cc...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `than`

```
 *
 * This JacobiSVD class is a two-sided Jacobi R-SVD decomposition, ensuring optimal reliability and accuracy. The downside is that it's slower than...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `that`

```
 * \tparam _MatrixType the type of the matrix of which we are computing the SVD decomposition
 * \tparam QRPreconditioner this optional parameter allo...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `the`

```
//
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `their`

```
 * smaller value among \a n and \a p, there are only \a m singular vectors; the remaining columns of \a U and \a V do not correspond to actual
 * sing...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `them`

```
 *
 * This JacobiSVD decomposition computes only the singular values by default. If you want \a U or \a V, you need to ask for them explicitly.
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `then`

```
    } else {
        // If d!=0, then t/d cannot overflow because the magnitude of the
        // entries forming d are not too small compared to the ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `there`

```
 * You can ask for only \em thin \a U or \a V to be computed, meaning the following. In case of a rectangular n-by-p matrix, letting \a m be the
 * sm...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `thin`

```
 *
 * You can ask for only \em thin \a U or \a V to be computed, meaning the following. In case of a rectangular n-by-p matrix, letting \a m be the
 *...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `this`

```
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, You can obtain one at http://mozilla.org/MPL/2.0/.

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `threshold`

```
                // keep us iterating forever. Similarly, small denormal numbers are considered zero.
                if (const float threshold = std::...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `time`

```
 * If the input matrix has inf or nan coefficients, the result of the computation is undefined, but the computation is guaranteed to
 * terminate in f...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `tmp`

```
        const float u = t / d;
        const float tmp = std::sqrt(1.0f + u * u);
        rot1.s() = 1.0f / tmp;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `too`

```
        // If d!=0, then t/d cannot overflow because the magnitude of the
        // entries forming d are not too small compared to the ones forming ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `tparam`

```
 *
 * \tparam _MatrixType the type of the matrix of which we are computing the SVD decomposition
 * \tparam QRPreconditioner this optional parameter a...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `track`

```

                        // keep track of the largest diagonal coefficient
                        maxDiagEntry = std::max(maxDiagEntry, std::max(std:...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `transformation`

```

    /** Returns the transposed transformation */
    JacobiRotation transpose() const { return JacobiRotation(m_c, -m_s); }
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `transpose`

```

    /** Returns the transposed transformation */
    JacobiRotation transpose() const { return JacobiRotation(m_c, -m_s); }
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `transposed`

```

    /** Returns the transposed transformation */
    JacobiRotation transpose() const { return JacobiRotation(m_c, -m_s); }
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `true`

```
            m_c = n;
            return true;
        }
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `two`

```

    /** Concatenates two planar rotation */
    JacobiRotation operator*(const JacobiRotation &other) const {
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `type`

```
 *
 * \tparam _MatrixType the type of the matrix of which we are computing the SVD decomposition
 * \tparam QRPreconditioner this optional parameter a...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## U

### `U`

```
 * SVD decomposition consists in decomposing any n-by-p matrix \a A as a product
 *   \f[ A = U S V^* \f]
 * where \a U is a n-by-n unitary, \a V is a...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `U_negative_column`

```

    std::vector<int> U_negative_column;

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `Using`

```
 * \li NoQRPreconditioner allows not to use a QR preconditioner at all. This is useful if you know that you will only be computing
 *     JacobiSVD de...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `u_idx`

```
        for (int j = 0; j < dimension; ++j) {
            const auto u_idx = column_real_idx_U[j];
            output_U[j] = column_negative_U[u_idx] ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `undefined`

```
 *
 * If the input matrix has inf or nan coefficients, the result of the computation is undefined, but the computation is guaranteed to
 * terminate i...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `under`

```

    // Scaling factor to reduce over/under-flows
    float scale = std::accumulate(A, A + dimension * dimension, 0.0f, [](float acc, float val) -> fl...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `unitaries`

```
 * \li FullPivHouseholderQRPreconditioner, is the safest and slowest. It uses full-pivoting QR.
 *     Contrary to other QRs, it doesn't allow computi...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `unitary`

```
 *   \f[ A = U S V^* \f]
 * where \a U is a n-by-n unitary, \a V is a p-by-p unitary, and \a S is a n-by-p real positive matrix which is zero outside ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `unlikely`

```
    float scale = std::accumulate(A, A + dimension * dimension, 0.0f, [](float acc, float val) -> float { return std::max(acc, std::abs(val)); });
   ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `unreasonable`

```

    // currently we stop when we reach precision 2*epsilon as the last bit of precision can require an unreasonable number of iterations,
    // only...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `usage`

```
 *
 * Here's an example demonstrating basic usage:
 * \include JacobiSVD_basic.cpp
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `use`

```
    } else {
        // If d!=0, then t/d cannot overflow because the magnitude of the
        // entries forming d are not too small compared to the ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `used`

```
 * \tparam _MatrixType the type of the matrix of which we are computing the SVD decomposition
 * \tparam QRPreconditioner this optional parameter allo...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `useful`

```
 *     process is more reliable than the optimized bidiagonal SVD iterations.
 * \li NoQRPreconditioner allows not to use a QR preconditioner at all. ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `uses`

```
 * The possible values for QRPreconditioner are:
 * \li ColPivHouseholderQRPreconditioner is the default. In practice it's very safe. It uses column-p...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## V

### `V`

```

#ifndef EIGEN_JACOBISVD_H
#define EIGEN_JACOBISVD_H
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `val`

```
 * \tparam QRPreconditioner this optional parameter allows to specify the type of QR decomposition that will be used internally
 *                    ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `value`

```
 * \tparam QRPreconditioner this optional parameter allows to specify the type of QR decomposition that will be used internally
 *                    ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `values`

```
 * \tparam QRPreconditioner this optional parameter allows to specify the type of QR decomposition that will be used internally
 *                    ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `variants`

```
 *     Contrary to other QRs, it doesn't allow computing thin unitaries.
 * \li HouseholderQRPreconditioner is the fastest, and less safe and accurate...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `vector`

```
#include <numeric>
#include <vector>

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `vectors`

```
/** \jacobi_module
 * Applies the clock wise 2D rotation \a j to the set of 2D vectors of coordinates \a x and \a y:
 * \f$ \left ( \begin{array}{cc} ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `verbinclude`

```
 * \include JacobiSVD_basic.cpp
 * Output: \verbinclude JacobiSVD_basic.out
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `very`

```
 * The possible values for QRPreconditioner are:
 * \li ColPivHouseholderQRPreconditioner is the default. In practice it's very safe. It uses column-p...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `void`

```
    [[nodiscard]] float coeff(const int i, const int j) const { return data_[i * dimension_ + j]; }
    inline void applyOnTheLeft(int p, int q, const...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## W

### `want`

```
 *
 * This JacobiSVD decomposition computes only the singular values by default. If you want \a U or \a V, you need to ask for them explicitly.
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `was`

```
// This Source Code Form is subject to the terms of the Mozilla
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `when`

```

    // currently we stop when we reach precision 2*epsilon as the last bit of precision can require an unreasonable number of iterations,
    // only...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `where`

```
 *   \f[ A = U S V^* \f]
 * where \a U is a n-by-n unitary, \a V is a p-by-p unitary, and \a S is a n-by-p real positive matrix which is zero outside ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `which`

```
 *
 * \tparam _MatrixType the type of the matrix of which we are computing the SVD decomposition
 * \tparam QRPreconditioner this optional parameter a...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `while`

```
    bool finished = false;
    while (!finished) {
        finished = true;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `will`

```
 * \tparam _MatrixType the type of the matrix of which we are computing the SVD decomposition
 * \tparam QRPreconditioner this optional parameter allo...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `wise`

```
/** \jacobi_module
 * Applies the clock wise 2D rotation \a j to the set of 2D vectors of coordinates \a x and \a y:
 * \f$ \left ( \begin{array}{cc} ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `with`

```
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, You can obtain one at http://mozilla.org/MPL/2.0/.

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `without`

```
public:
    /** Default constructor without any initialization. */
    JacobiRotation() = default;
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `won`

```
 *     JacobiSVD decompositions of square matrices. Non-square matrices require a QR preconditioner. Using this option will result in
 *     faster co...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `work`

```

    /*** step 3. The work matrix is now diagonal, so ensure it's positive so its diagonal entries are the singular values ***/

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `worsening`

```
    // currently we stop when we reach precision 2*epsilon as the last bit of precision can require an unreasonable number of iterations,
    // only ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## X

### `x_ptr`

```
inline void Matrix::applyOnTheLeft(const int p, const int q, const JacobiRotation &j) {
    float *x_ptr = data_ + p * dimension_;
    float *y_ptr = ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## Y

### `You`

```
// Public License v. 2.0. If a copy of the MPL was not distributed
// with this file, You can obtain one at http://mozilla.org/MPL/2.0/.

```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `y_ptr`

```
    float *x_ptr = data_ + p * dimension_;
    float *y_ptr = data_ + q * dimension_;
    internal::apply_rotation_in_the_plane(x_ptr, 1, y_ptr, 1, di...
```

[↑ Back to docs](JacobiSVD_h_docs.md)

### `you`

```
 *
 * This JacobiSVD decomposition computes only the singular values by default. If you want \a U or \a V, you need to ask for them explicitly.
 *
```

[↑ Back to docs](JacobiSVD_h_docs.md)


## Z

### `zero`

```
 *   \f[ A = U S V^* \f]
 * where \a U is a n-by-n unitary, \a V is a p-by-p unitary, and \a S is a n-by-p real positive matrix which is zero outside ...
```

[↑ Back to docs](JacobiSVD_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
