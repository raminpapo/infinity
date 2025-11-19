# Keywords Index: sdsl.hpp

**Source:** `third_party/pgm/include/pgm/sdsl.hpp`
**Total Keywords:** 500

---


## A

### `ACM`

```
 *  - P. Elias: ,,Efficient storage and retrieval by content and address of static files'',
 *              Journal of the ACM, 1974
 *  - R. Fano: ,,...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `ADVISED`

```
// (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
// SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
//
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `AERT`

```
           "\n"
           "// http://www.w3.org/WAI/ER/WD-AERT/#color-contrast\n"
           "function brightness(rgb) {\n"
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `ALENEX`

```
 *  - D. Okanohara, K. Sadakane: ,,Practical Entropy-Compressed Rank/Select Dictionary'',
 *             Proceedings of ALENEX 2007.
 *
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `ALIGN`

```

#define ALIGNMENT             sizeof(uint64_t)
#define ALIGNSPLIT(size)      (((size)) & ~0x7)
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `ALIGNMENT`

```

#define ALIGNMENT             sizeof(uint64_t)
#define ALIGNSPLIT(size)      (((size)) & ~0x7)
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `ALIGNSPLIT`

```
#define ALIGNMENT             sizeof(uint64_t)
#define ALIGNSPLIT(size)      (((size)) & ~0x7)
#define ALIGN(size)           (((size) + (ALIGNMENT-1))...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `ALLOC`

```
        //print_heap();
        //std::cout << "REALLOC(" << ptr << "," << size << ")" << std::endl;
        /* handle special cases first */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `AND`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `ANY`

```
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `ARE`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `ARISING`

```
// ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
// (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `ATTENTION`

```
        }
        // ATTENTION: if m_ram_file->size() == 0, then data might be nullptr !!!
        return m_ram_file ? this : nullptr;
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `AUTHORS`

```
// Copyright (c) 2016, the SDSL Project Authors (https://github.com/xxsds/sdsl-lite).
// All rights reserved. Please see the AUTHORS below for details...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Abstract`

```
//! The base class of classes supporting select queries for a sdsl::bit_vector in constant time.
/*! Abstract base class for classes supporting select...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Accessing`

```

    //! Accessing the i-th element of the original bit_vector
    /*! \param i An index i with \f$ 0 \leq i < size()  \f$.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Adapted`

```
// implement method serialize
// Adapted solution from jrok's proposal:
// http://stackoverflow.com/questions/87372/check-if-a-class-has-a-member-func...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Add`

```

    //! Add assign from the proxy object
    int_vector_reference& operator+=(const value_type x) noexcept
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Aerix`

```
/*  static_assert(is_regular<YOUR_TYPE>::value);
 *  Code is from a talk of Aerix Consulting
 */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Alexander`

```
//
// Alexander Diehm
// Christian Ocker
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Alias`

```
    virtual size_type rank(size_type i) const = 0;
    //! Alias for rank(i)
    virtual size_type operator()(size_type idx) const = 0;
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `All`

```
// Copyright (c) 2016, the SDSL Project Authors (https://github.com/xxsds/sdsl-lite).
// All rights reserved. Please see the AUTHORS below for details...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Allocated`

```

    //! Clearing the int_vector. Allocated memory will not be released.
    /*! \sa resize
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Although`

```
		// we can close the file handle before we unmap the view: (see UnmapViewOfFile Doc)
		// Although an application may close the file handle used to c...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Anderson`

```
	"The Art of Computer Programming", Volume 4A, Chapter 7.1.3 and
	the informative website of Sean E. Anderson about the topic:
	http://www-graphics.st...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Answers`

```

    //! Answers rank queries for the supported bit_vector.
    /*!	\param i Argument for the length of the prefix v[0..i-1].
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Appends`

```

    //! Appends the given element value to the end of the int_vector_buffer
    void push_back(const uint64_t value) { write(m_size, value); }
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Args`

```

    //! Insert an element constructed with std::forward<Args>(args) before the element that the iterator is pointing to.
    /*! \param it   Iterator...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Argument`

```
      	\param x 64bit integer.
    	\param i Argument i must be in the range \f$[1..cnt(x)]\f$.
    	\pre Argument i must be in the range \f$[1..cnt(x...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Arnold`

```
// Shanika Kuruppu
// Stefan Arnold
// Timo Beller
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Array`

```

    //! Array containing Fibonacci numbers less than \f$2^64\f$.
    constexpr static uint64_t lt_fib[92] = {1,
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Art`

```
	techniques. For the basic tricks and techiques we refer to Donald E. Knuth's
	"The Art of Computer Programming", Volume 4A, Chapter 7.1.3 and
	the in...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Assign`

```

    //! Assign. Resize int_vector to `size` and fill elements with `default_value`.
    /*! \param size Number of elements.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Assignment`

```

    //! Assignment operator.
    /*! \param v The vector v which should be assigned
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Authors`

```
// Copyright (c) 2016, the SDSL Project Authors (https://github.com/xxsds/sdsl-lite).
// All rights reserved. Please see the AUTHORS below for details...
```

[↑ Back to docs](sdsl_hpp_docs.md)


## B

### `BSD`

```
// Please see the AUTHORS file for details.  Use of this source code is governed
// by a BSD license that can be found in the LICENSE file.
/*! \file ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `BUSINESS`

```
// (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
// LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CA...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `BUT`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `BWT`

```

constexpr char KEY_BWT[]		 = "bwt";
constexpr char KEY_BWT_INT[]	 = "bwt_int";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Bader`

```
// Francisco Montoto
// Johannes Bader
// Jouni Siren
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Baier`

```
// Timo Beller
// Uwe Baier

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Basename`

```
/*! \param file  Path to a file.
 *  \returns     Basename of the specified file.
 */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Beller`

```
// Stefan Arnold
// Timo Beller
// Uwe Baier
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `BinaryData`

```
template <typename t>
struct BinaryData {};

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Bit`

```

//! Bit compress the int_vector
/*! Determine the biggest value X and then set the
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Brenner`

```
// Maike Zwerger
// Markus Brenner
// Shanika Kuruppu
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Broadword`

```
 *    Sebastiano Vigna:
 *    Broadword Implementation of Rank/Select Queries.
 *    WEA 2008: 154-168
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Bruijn`

```

    //! This constant represents a de Bruijn sequence B(k,n) for k=2 and n=6.
    /*! Details for de Bruijn sequences see
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Buffersize`

```
         *                    std::ios::out creates a new file (that may exist already).
         *  \param buffersize Buffersize in bytes. This has t...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Building`

```
//! Class for in-place construction of sd_vector from a strictly increasing sequence
/*! \par Building an sd_vector will clear the builder.
 */
```

[↑ Back to docs](sdsl_hpp_docs.md)


## C

### `CAUSED`

```
// (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
// LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CA...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `CEREAL_LOAD_FUNCTION_NAME`

```
    #define CEREAL_SERIALIZE_FUNCTION_NAME serialize
    #define CEREAL_LOAD_FUNCTION_NAME load
    #define CEREAL_SAVE_FUNCTION_NAME save
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `CEREAL_LOAD_MINIMAL_FUNCTION_NAME`

```
    #define CEREAL_SAVE_FUNCTION_NAME save
    #define CEREAL_LOAD_MINIMAL_FUNCTION_NAME load_minimal
    #define CEREAL_SAVE_MINIMAL_FUNCTION_NAME sa...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `CEREAL_NVP`

```

    #define CEREAL_NVP(X) X

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `CEREAL_SAVE_FUNCTION_NAME`

```
    #define CEREAL_LOAD_FUNCTION_NAME load
    #define CEREAL_SAVE_FUNCTION_NAME save
    #define CEREAL_LOAD_MINIMAL_FUNCTION_NAME load_minimal
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `CEREAL_SAVE_MINIMAL_FUNCTION_NAME`

```
    #define CEREAL_LOAD_MINIMAL_FUNCTION_NAME load_minimal
    #define CEREAL_SAVE_MINIMAL_FUNCTION_NAME save_minimal

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `CEREAL_SERIALIZE_FUNCTION_NAME`

```

    #define CEREAL_SERIALIZE_FUNCTION_NAME serialize
    #define CEREAL_LOAD_FUNCTION_NAME load
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `COMPILER_CLANG`

```
#if defined(__clang__)
#define COMPILER_CLANG
#endif
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `COMPILER_GCC`

```
#if defined(__GNUC__) && !defined(COMPILER_CLANG)
#define COMPILER_GCC
#endif
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `CONSEQUENTIAL`

```
// DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
// DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
//...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `CONTRACT`

```
// LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
// ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, O...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `CONTRIBUTORS`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `COPYRIGHT`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `CSA`

```
constexpr char KEY_SA[]			 = "sa";
constexpr char KEY_CSA[]		 = "csa";
constexpr char KEY_CST[]		 = "cst";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `CSAs`

```
struct csa_tag {
}; // compressed suffix array (CSAs) tag
struct cst_tag {
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `CST`

```
constexpr char KEY_CSA[]		 = "csa";
constexpr char KEY_CST[]		 = "cst";
constexpr char KEY_ISA[]		 = "isa";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `CSTs`

```

//! Prints members of CSAs and CSTs
/*! This is a printf like method to write members of CSAs and CSTs into an outstream.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Cache`

```
 * \param  key        Resource key.
 * \param  config    Cache configuration.
 * \return The file name of the resource.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Calculate`

```

    //! Calculates the position of the rightmost 1-bit in the 64bit integer x if it exists
    /*! \param x 64 bit integer.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Calculates`

```

    //! Calculates the position of the rightmost 1-bit in the 64bit integer x if it exists
    /*! \param x 64 bit integer.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Call`

```
        	\return The index \f$\in [0..v.size()-1]\f$ of the i-th 1-bit in the supported bit_vector.
        	Call init or load to initialize the data ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Carry`

```
      	\param x 64bit integer to count the terminating sequence 11 of a Fibonacci code.
    	\param c Carry equals msb of the previous 64bit integer.
...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Cast`

```

    //! Cast to void*
    operator voidptr() const { return m_streambuf; }
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Change`

```

//! Rename the file. Change key `old_filename` into `new_filename`.
inline int rename(const std::string old_filename, const std::string new_filename)...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Chapter`

```
	techniques. For the basic tricks and techiques we refer to Donald E. Knuth's
	"The Art of Computer Programming", Volume 4A, Chapter 7.1.3 and
	the in...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Character`

```
 * \param idx      CSA or CST object.
 * \param sentinel Character which should replace the 0-symbol in BWT/ TEXT.
 *
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Check`

```

//! Check if the file exists
inline bool exists(const std::string& name){
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Checks`

```

//! Checks at compile time whether type is regular or not
/*  static_assert(is_regular<YOUR_TYPE>::value);
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Christian`

```
// Alexander Diehm
// Christian Ocker
// Francisco Montoto
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Christopher`

```
    \brief util.hpp contains platform dependend macros.
    \author Christopher Pockrandt
*/
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Clark`

```
 * \par Reference
 *      David Clark:
 *      PhD Thesis: Compact Pat Trees
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Class`

```
/*! This is a printf like method to write members of CSAs and CSTs into an outstream.
 * \tparam t_idx   Type of the index. Class should be of concept...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Clearing`

```

    //! Clearing the int_vector. Allocated memory will not be released.
    /*! \sa resize
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Click`

```
           "  .attr(\"id\", \"intro\")\n"
           "  .text(\"Click to zoom!\");\n"
           "\n"
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Close`

```

    //! Close the stream.
    void close()
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `CloseHandle`

```
		// Files for which the last view has not yet been unmapped are held open with no sharing restrictions.
		CloseHandle(fm);
		return map;
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Code`

```
/*  static_assert(is_regular<YOUR_TYPE>::value);
 *  Code is from a talk of Aerix Consulting
 */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Comment`

```
 *
 *      Token      |  Replacement | Comment
 *      -----------------------------------------------------------------------
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Compact`

```
 *      David Clark:
 *      PhD Thesis: Compact Pat Trees
 *      University of Waterloo, 1996 (Section 2.2.2).
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Compressed`

```
 *             Memorandum 61. Computer Structures Group, Project MAC, MIT, 1971
 *  - D. Okanohara, K. Sadakane: ,,Practical Entropy-Compressed Rank/S...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Computer`

```
	techniques. For the basic tricks and techiques we refer to Donald E. Knuth's
	"The Art of Computer Programming", Volume 4A, Chapter 7.1.3 and
	the in...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Const`

```

    //! Constructor taking a file name and open mode.
    osfstream(const std::string& file, std::ios_base::openmode mode = std::ios_base::out) : std...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Constant`

```
/*! \par Space complexity
 *       Constant.
 *  \par Time complexity
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Constructor`

```

    //! Constructor taking a file name and open mode.
    osfstream(const std::string& file, std::ios_base::openmode mode = std::ios_base::out) : std...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Consulting`

```
/*  static_assert(is_regular<YOUR_TYPE>::value);
 *  Code is from a talk of Aerix Consulting
 */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Contains`

```
/*! \file sdsl_concepts.hpp
    \brief Contains declarations and definitions of data structure concepts.
	\author Simon Gog
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Content`

```
               << "   <head>\n"
               << "    <meta http-equiv=\"Content-Type\" content=\"text/html;charset=utf-8\">\n"
               << "  ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Contributors`

```
//
// Contributors:
//
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Conversion`

```
    public:
        //! Conversion to int for read operations
        operator uint64_t() const { return m_int_vector_buffer->read(m_idx); }
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Convert`

```

//! Convert type to string
template <typename T>
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Copy`

```
// Copyright (c) 2016, the SDSL Project Authors (https://github.com/xxsds/sdsl-lite).
// All rights reserved. Please see the AUTHORS below for details...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Copyright`

```
// Copyright (c) 2016, the SDSL Project Authors (https://github.com/xxsds/sdsl-lite).
// All rights reserved. Please see the AUTHORS below for details...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Could`

```
    } else {
        std::cerr << "WARNING: Could not load file '";
        std::cerr << file << "'" << std::endl;
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Count`

```

    //! Counts the number of set bits in x.
    /*! \param  x 64-bit word
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Counts`

```

    //! Counts the number of set bits in x.
    /*! \param  x 64-bit word
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Create`

```

//! Create 2^{log_s} random integers mod m with seed x
/*
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `CreateFileMapping`

```
		if (!(mode & std::ios_base::out)) { // read only?
			fm = CreateFileMapping(fh, NULL, PAGE_READONLY, 0, 0, NULL);
		} else
```

[↑ Back to docs](sdsl_hpp_docs.md)


## D

### `DAMAGE`

```
// DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
// DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
//...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `DAMAGES`

```
// DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
// DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
//...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `DATA`

```
// (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
// LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CA...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `DCC`

```
    //   On Elias-Fano for Rank Queries in FM-Indexes.
    //   DCC 2021.
    //
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `DIRECT`

```
// DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
// DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
//...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `DISCLAIMED`

```
// WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
// DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
// DIR...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Data`

```
template <typename t>
struct BinaryData {};

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `David`

```
 * \par Reference
 *      David Clark:
 *      PhD Thesis: Compact Pat Trees
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `De_bruijn_sequence`

```
    /*! Details for de Bruijn sequences see
       http://en.wikipedia.org/wiki/De_bruijn_sequence
       deBruijn64 is used in combination with the
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Debug`

```

//============= Debug information =========================

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Default`

```
    //! Constructor for int_vector.
    /*! \param size          Number of elements. Default value is 0.
            \param default_value Initialize a...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Delete`

```

//! Delete all files of the file_map.
inline void delete_all_files(tMSS& file_map)
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Demangle`

```

//! Demangle the class name of typeid(...).name()
/*!
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Dereference`

```

    //! Dereference operator for the Iterator.
    const_reference operator*() const { return (*m_rac)[m_idx]; }
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Destructor`

```

    //! Destructor.
    ~int_vector();
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Details`

```
    //! This constant represents a de Bruijn sequence B(k,n) for k=2 and n=6.
    /*! Details for de Bruijn sequences see
       http://en.wikipedia.o...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Determine`

```

//! Determines if the given file is a RAM-file.
inline bool is_ram_file(const std::string& file) {
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Determines`

```

//! Determines if the given file is a RAM-file.
inline bool is_ram_file(const std::string& file) {
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Dictionary`

```
 *             Memorandum 61. Computer Structures Group, Project MAC, MIT, 1971
 *  - D. Okanohara, K. Sadakane: ,,Practical Entropy-Compressed Rank/S...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Diehm`

```
//
// Alexander Diehm
// Christian Ocker
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Directory`

```
    // during construction should be deleted.
    std::string dir; // Directory for temporary files.
    std::string id;  // Identifier is part of tem...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Doc`

```
			map = MapViewOfFile(fm, FILE_MAP_WRITE | FILE_MAP_READ, 0, 0, file_size);
		// we can close the file handle before we unmap the view: (see UnmapVie...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Donald`

```
	bits is a helper class for bitwise tricks and
	techniques. For the basic tricks and techiques we refer to Donald E. Knuth's
	"The Art of Computer Pro...
```

[↑ Back to docs](sdsl_hpp_docs.md)


## E

### `ENDIAN`

```
//! Load an int_vector from a plain array of `num_bytes`-byte integers with X in \{0, 1,2,4,8\} from disk.
// TODO: Remove ENDIAN dependency.
template...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `ENOMEM`

```
            throw std::system_error(
                ENOMEM,
                std::system_category(),
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `ERROR`

```
        if (util::verbose) {
            std::cerr << "ERROR: store_to_file(const char *v, const std::string&)" << std::endl;
            return false...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `EVEN`

```
// WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
// DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
// DIR...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `EVENT`

```
// WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
// DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
// DIR...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `EXEMPLARY`

```
// DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
// DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
//...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `EXPRESS`

```
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Each`

```
           "  function recurse(d) {\n"
           "    if(d.children) d.children.forEach( function(child) { recurse(child); } );\n"
           "    el...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Efficient`

```
 * \par References
 *  - P. Elias: ,,Efficient storage and retrieval by content and address of static files'',
 *              Journal of the ACM, 197...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Either`

```
 *
 *  \tparam t_b       Bit pattern which should be supported. Either `0`,`1`,`10`,`01`.
 *  \tparam t_pat_len Length of the bit pattern.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Element`

```
        << "var events = " << jsonObject << ";\n"
        << "var w = window,d = document,e = d.documentElement,g = d.getElementsByTagName('body')[0],...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Elements`

```
        << "var events = " << jsonObject << ";\n"
        << "var w = window,d = document,e = d.documentElement,g = d.getElementsByTagName('body')[0],...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Elias`

```
//! A bit vector which compresses very sparse populated bit vectors by
// representing the positions of 1 by the Elias-Fano representation for non-dec...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Entropy`

```
 *             Memorandum 61. Computer Structures Group, Project MAC, MIT, 1971
 *  - D. Okanohara, K. Sadakane: ,,Practical Entropy-Compressed Rank/S...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Entry`

```
    //! Lookup table for select on bytes.
    /*! Entry at idx = 256*j + i equals the position of the
        (j+1)-th set bit in byte i. Positions li...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Equality`

```

    //! Equality operator for two int_vectors.
    /*! Two int_vectors are equal if
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Equivalent`

```

    //! Equivalent to size() == 0.
    bool empty() const noexcept { return 0 == m_size; }
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Expands`

```

//! Expands the integer width to new_width >= v.width()
template <class t_int_vec>
```

[↑ Back to docs](sdsl_hpp_docs.md)


## F

### `F1A`

```

// see page 11, Knuth TAOCP Vol 4 F1A
template <typename T>
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `FBVector`

```
    float growth_factor = 1.5; //!< Growth factor for amortized constant time operations
    // see the explanation in the documentation of FBVector o...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `FFFFFFFFFFFFFFFEULL`

```
    //! lo_unset[i] is a 64-bit word with the i least significant bits not set and the high bits set.
    /*! lo_unset[0] = FFFFFFFFFFFFFFFFULL, lo_un...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `FFFFFFFFFFFFFFFFULL`

```
        0x0FFFFFFFFFFFFFFFULL, 0x1FFFFFFFFFFFFFFFULL, 0x3FFFFFFFFFFFFFFFULL, 0x7FFFFFFFFFFFFFFFULL,
        0xFFFFFFFFFFFFFFFFULL};

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `FILE_MAP_READ`

```
		if (!(mode & std::ios_base::out)) { // read only?
			map = MapViewOfFile(fm, FILE_MAP_READ, 0, 0, file_size);
		} else
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `FILE_MAP_WRITE`

```
		} else
			map = MapViewOfFile(fm, FILE_MAP_WRITE | FILE_MAP_READ, 0, 0, file_size);
		// we can close the file handle before we unmap the view: (see...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `FITNESS`

```
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
// WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `FOR`

```
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
// WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `FREE`

```
#define UNMASK_SIZE(size)     ((size)&~1)
#define ISFREE(size)          ((size)&1)
#define SETFREE(size)         ((size)|1)
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Fano`

```
//! A bit vector which compresses very sparse populated bit vectors by
// representing the positions of 1 by the Elias-Fano representation for non-dec...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Fibonacci`

```

    //! Array containing Fibonacci numbers less than \f$2^64\f$.
    constexpr static uint64_t lt_fib[92] = {1,
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `File`

```
    // current process.
    tMSS file_map; // Files stored during the construction process.
    cache_config(bool		 f_delete_files = true,
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Files`

```
    // current process.
    tMSS file_map; // Files stored during the construction process.
    cache_config(bool		 f_delete_files = true,
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `First`

```
//! Swap support data structure and assign to new vector
/*! \param s1 First support structure.
 *  \param s2 Second support structure.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Flag`

```
struct cache_config {
    bool delete_files; // Flag which indicates if all files which were created
    bool delete_data;  // Flag which indicates if...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Flip`

```

    //! Flip all bits of bit_vector
    void flip()
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `For`

```
	bits is a helper class for bitwise tricks and
	techniques. For the basic tricks and techiques we refer to Donald E. Knuth's
	"The Art of Computer Pro...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Format`

```
 * \param out      Output stream.
 * \param format   Format string. See explanation below.
 * \param idx      CSA or CST object.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Forward`

```

    // Forward declaration
    class reference;
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Francisco`

```
// Christian Ocker
// Francisco Montoto
// Johannes Bader
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Free`

```
        const std::string ps_str			 = "Hugepagesize:";
        const std::string pf_str			 = "HugePages_Free:";
        std::ifstream	 mifs(meminfo_fi...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Function`

```
    /*! \param it   Iterator pointing to an element in int_vector.
           \param args Function parameter pack.
	 */
```

[↑ Back to docs](sdsl_hpp_docs.md)


## G

### `GEANDERT`

```
                        m_longsuperblock = new int_vector<0>[sb + 1]; // create longsuperblock
                    // GEANDERT am 2010-07-17 +1 nach p...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `GOODS`

```
// DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
// (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SE...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Generic`

```

//! Generic iterator for a random access container
/*! \tparam t_rac Type of random access container.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Get`

```

    //! Get the first one bit in the interval \f$[idx..\infty )\f$
    SDSL_CONSTEXPR static uint64_t next(const uint64_t* word, uint64_t idx);
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `GetTempFileName`

```
#ifdef _WIN32
        auto ret = GetTempFileName(dir.c_str(), "tmp_mapper_file_", 0, tmp_file_name);
		if (ret == 0) {
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `GetTempPath`

```
        char tmp_dir_name[1024] = {0};
		auto tmp_dir			= GetTempPath(1024, tmp_dir_name);
		auto file_name			= tmp_file(tmp_dir_name);
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Gog`

```
//
// Simon Gog <simon.gog@gmail.com>
// Matthias Petri <matthias.petri@gmail.com>
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Greater`

```

    //! Greater operator for two int_vectors
    /*! int_vector w is greater than v if
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Group`

```
 *  - R. Fano: ,,On the number of bits required to implement an associative memory''.
 *             Memorandum 61. Computer Structures Group, Project...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Growth`

```
    static constexpr uint8_t fixed_int_width = t_width;
    float growth_factor = 1.5; //!< Growth factor for amortized constant time operations
    /...
```

[↑ Back to docs](sdsl_hpp_docs.md)


## H

### `HANDLE`

```
#ifdef _WIN32
        HANDLE fh = (HANDLE)_get_osfhandle(fd);
		if (fh == INVALID_HANDLE_VALUE) {
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `HOLDER`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `HOLDERS`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `HOWEVER`

```
// (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
// LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CA...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `HTML_FORMAT`

```

enum format_type { JSON_FORMAT, R_FORMAT, HTML_FORMAT };

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Handling`

```

//============= Handling files =============================

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Helper`

```

//! Helper class for construction process
struct cache_config {
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Hidden`

```

    // Hidden, since number of bits (size) does not go well together with int value.
    void bit_resize(const size_type size, const value_type value...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `HugePages_Free`

```
        const std::string ps_str			 = "Hugepagesize:";
        const std::string pf_str			 = "HugePages_Free:";
        std::ifstream	 mifs(meminfo_fi...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Hugepagesize`

```
        const std::string meminfo_file		 = "/proc/meminfo";
        const std::string ps_str			 = "Hugepagesize:";
        const std::string pf_str			...
```

[↑ Back to docs](sdsl_hpp_docs.md)


## I

### `IMPLIED`

```
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCIDENTAL`

```
// DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
// DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
//...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_INT_VECTOR_BUFFER`

```
*/
#ifndef INCLUDED_INT_VECTOR_BUFFER
#define INCLUDED_INT_VECTOR_BUFFER
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_BITS`

```
*/
#ifndef INCLUDED_SDSL_BITS
#define INCLUDED_SDSL_BITS
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_CEREAL`

```

#ifndef INCLUDED_SDSL_CEREAL
#define INCLUDED_SDSL_CEREAL
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_CONCEPTS`

```
*/
#ifndef INCLUDED_SDSL_CONCEPTS
#define INCLUDED_SDSL_CONCEPTS
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_INT_VECTOR`

```
*/
#ifndef INCLUDED_SDSL_INT_VECTOR
#define INCLUDED_SDSL_INT_VECTOR
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_IO`

```
*/
#ifndef INCLUDED_SDSL_IO
#define INCLUDED_SDSL_IO
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_ITERATORS`

```
*/
#ifndef INCLUDED_SDSL_ITERATORS
#define INCLUDED_SDSL_ITERATORS
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_MEMORY_MANAGEMENT`

```
*/
#ifndef INCLUDED_SDSL_MEMORY_MANAGEMENT
#define INCLUDED_SDSL_MEMORY_MANAGEMENT
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_MEMORY_TRACKING`

```
*/
#ifndef INCLUDED_SDSL_MEMORY_TRACKING
#define INCLUDED_SDSL_MEMORY_TRACKING
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_PLATFORM`

```
*/
#ifndef INCLUDED_SDSL_PLATFORM
#define INCLUDED_SDSL_PLATFORM
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_RAM_FS`

```
 */
#ifndef INCLUDED_SDSL_RAM_FS
#define INCLUDED_SDSL_RAM_FS
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_RAM_FSTREAMBUF`

```
// by a BSD license that can be found in the LICENSE file.
#ifndef INCLUDED_SDSL_RAM_FSTREAMBUF
#define INCLUDED_SDSL_RAM_FSTREAMBUF
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_RANK_SUPPORT`

```
*/
#ifndef INCLUDED_SDSL_RANK_SUPPORT
#define INCLUDED_SDSL_RANK_SUPPORT
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_RANK_SUPPORT_SCAN`

```
*/
#ifndef INCLUDED_SDSL_RANK_SUPPORT_SCAN
#define INCLUDED_SDSL_RANK_SUPPORT_SCAN
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_RANK_SUPPORT_V`

```
*/
#ifndef INCLUDED_SDSL_RANK_SUPPORT_V
#define INCLUDED_SDSL_RANK_SUPPORT_V
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_RANK_SUPPORT_VFIVE`

```
*/
#ifndef INCLUDED_SDSL_RANK_SUPPORT_VFIVE
#define INCLUDED_SDSL_RANK_SUPPORT_VFIVE
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_SD_VECTOR`

```
*/
#ifndef INCLUDED_SDSL_SD_VECTOR
#define INCLUDED_SDSL_SD_VECTOR
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_SELECT_SUPPORT`

```
*/
#ifndef INCLUDED_SDSL_SELECT_SUPPORT_MCL
#define INCLUDED_SDSL_SELECT_SUPPORT_MCL
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_SELECT_SUPPORT_MCL`

```
*/
#ifndef INCLUDED_SDSL_SELECT_SUPPORT_MCL
#define INCLUDED_SDSL_SELECT_SUPPORT_MCL
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_SELECT_SUPPORT_SCAN`

```
*/
#ifndef INCLUDED_SDSL_SELECT_SUPPORT_SCAN
#define INCLUDED_SDSL_SELECT_SUPPORT_SCAN
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_SFSTREAM`

```
*/
#ifndef INCLUDED_SDSL_SFSTREAM
#define INCLUDED_SDSL_SFSTREAM
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_STRUCTURE_TREE`

```
*/
#ifndef INCLUDED_SDSL_STRUCTURE_TREE
#define INCLUDED_SDSL_STRUCTURE_TREE
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_UINTX_T`

```
// by a BSD license that can be found in the LICENSE file.
#ifndef INCLUDED_SDSL_UINTX_T
#define INCLUDED_SDSL_UINTX_T
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDED_SDSL_UTIL`

```
*/
#ifndef INCLUDED_SDSL_UTIL
#define INCLUDED_SDSL_UTIL
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INCLUDING`

```
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INDIRECT`

```
// DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
// DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
//...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INFO`

```
    if (util::verbose) {
        std::cerr << "INFO: store_to_file: `" << file << "`" << std::endl;
    }
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INTERRUPTION`

```
// (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
// LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CA...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `INVALID_HANDLE_VALUE`

```
        HANDLE fh = (HANDLE)_get_osfhandle(fd);
		if (fh == INVALID_HANDLE_VALUE) {
			return nullptr;
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `ISA`

```
constexpr char KEY_CST[]		 = "cst";
constexpr char KEY_ISA[]		 = "isa";
constexpr char KEY_TEXT[]		 = "text";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `ISFREE`

```
#define UNMASK_SIZE(size)     ((size)&~1)
#define ISFREE(size)          ((size)&1)
#define SETFREE(size)         ((size)|1)
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Identifier`

```
    std::string dir; // Directory for temporary files.
    std::string id;  // Identifier is part of temporary file names. If
    // id is the empty s...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Implementation`

```
 *    Sebastiano Vigna:
 *    Broadword Implementation of Rank/Select Queries.
 *    WEA 2008: 154-168
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Index`

```
    /*!	\param x 64 bit integer.
        \param i Index of 11-bit-pattern. \f$i \in [1..cnt11(x)]\f$
    	\param c Carry bit from word before
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Indexes`

```
    //   Ma, Puglisi, Raman, Zhukova:
    //   On Elias-Fano for Rank Queries in FM-Indexes.
    //   DCC 2021.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Inequality`

```

    //! Inequality operator for two int_vectors.
    /*! Two int_vectors are not equal if
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Initialise`

```

//! Initialise support data structure with
/*! \param s Support structure which should be initialized
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Initialize`

```
    /*! \param size          Number of elements. Default value is 0.
            \param default_value Initialize all value to `default value`.
       ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Initializer_list`

```
    //! Assign. Resize int_vector and initialize with initializer_list.
    /*! \param il Initializer_list.
	 */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Input`

```
/*! \param vec  Vector whose elements should be loaded.
 *  \param in   Input stream.
 *  \par Note
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Insert`

```

    //! Insert an element constructed with std::forward<Args>(args) before the element that the iterator is pointing to.
    /*! \param it   Iterator...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Internal`

```

//! Internal function used by csXprintf
inline uint64_t _parse_number(std::string::const_iterator& c, const std::string::const_iterator& end)
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Interpolate`

```
           "\n"
           "// Interpolate the scales!\n"
           "function arcTween(d) {\n"
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Iterator`

```
    //! Constructor for iterator range
    /*! \param first Iterator pointing to first element to be copied.
	    \param last  Iterator pointing to th...
```

[↑ Back to docs](sdsl_hpp_docs.md)


## J

### `JSON`

```

enum format_type { JSON_FORMAT, R_FORMAT, HTML_FORMAT };

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `JSON_FORMAT`

```

enum format_type { JSON_FORMAT, R_FORMAT, HTML_FORMAT };

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Johannes`

```
// Francisco Montoto
// Johannes Bader
// Jouni Siren
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Jouni`

```
// Johannes Bader
// Jouni Siren
// Maike Zwerger
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Journal`

```
 *  - P. Elias: ,,Efficient storage and retrieval by content and address of static files'',
 *              Journal of the ACM, 1974
 *  - R. Fano: ,,...
```

[↑ Back to docs](sdsl_hpp_docs.md)


## K

### `KEY_BWT`

```

constexpr char KEY_BWT[]		 = "bwt";
constexpr char KEY_BWT_INT[]	 = "bwt_int";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `KEY_BWT_INT`

```
constexpr char KEY_BWT[]		 = "bwt";
constexpr char KEY_BWT_INT[]	 = "bwt_int";
constexpr char KEY_SA[]			 = "sa";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `KEY_CSA`

```
constexpr char KEY_SA[]			 = "sa";
constexpr char KEY_CSA[]		 = "csa";
constexpr char KEY_CST[]		 = "cst";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `KEY_CST`

```
constexpr char KEY_CSA[]		 = "csa";
constexpr char KEY_CST[]		 = "cst";
constexpr char KEY_ISA[]		 = "isa";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `KEY_ISA`

```
constexpr char KEY_CST[]		 = "cst";
constexpr char KEY_ISA[]		 = "isa";
constexpr char KEY_TEXT[]		 = "text";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `KEY_LCP`

```
constexpr char KEY_PSI[]		 = "psi";
constexpr char KEY_LCP[]		 = "lcp";
constexpr char KEY_SAMPLE_CHAR[] = "sample_char";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `KEY_PSI`

```
constexpr char KEY_TEXT_INT[]	= "text_int";
constexpr char KEY_PSI[]		 = "psi";
constexpr char KEY_LCP[]		 = "lcp";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `KEY_SA`

```
constexpr char KEY_BWT_INT[]	 = "bwt_int";
constexpr char KEY_SA[]			 = "sa";
constexpr char KEY_CSA[]		 = "csa";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `KEY_SAMPLE_CHAR`

```
constexpr char KEY_LCP[]		 = "lcp";
constexpr char KEY_SAMPLE_CHAR[] = "sample_char";
}
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `KEY_TEXT`

```
constexpr char KEY_ISA[]		 = "isa";
constexpr char KEY_TEXT[]		 = "text";
constexpr char KEY_TEXT_INT[]	= "text_int";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `KEY_TEXT_INT`

```
constexpr char KEY_TEXT[]		 = "text";
constexpr char KEY_TEXT_INT[]	= "text_int";
constexpr char KEY_PSI[]		 = "psi";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Knuth`

```
	bits is a helper class for bitwise tricks and
	techniques. For the basic tricks and techiques we refer to Donald E. Knuth's
	"The Art of Computer Pro...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Kuruppu`

```
// Markus Brenner
// Shanika Kuruppu
// Stefan Arnold
```

[↑ Back to docs](sdsl_hpp_docs.md)


## L

### `LCOV_EXCL_LINE`

```
        if (memcpy(m_data, v.data(), bit_data_size() << 3) == nullptr) {
            throw std::bad_alloc(); // LCOV_EXCL_LINE
        }
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `LCP`

```
constexpr char KEY_PSI[]		 = "psi";
constexpr char KEY_LCP[]		 = "lcp";
constexpr char KEY_SAMPLE_CHAR[] = "sample_char";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `LIABILITY`

```
// LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
// ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, O...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `LIABLE`

```
// WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
// DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
// DIR...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `LIBDIVSUFSORT`

```

enum byte_sa_algo_type { LIBDIVSUFSORT, SE_SAIS };

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `LICENSE`

```
// Please see the AUTHORS file for details.  Use of this source code is governed
// by a BSD license that can be found in the LICENSE file.
/*! \file ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `LIMITED`

```
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `LOSS`

```
// (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
// LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CA...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Length`

```
        << "max_elem=d3.max(t,function(e){return e.mem});var n=t.filter(function(e){return e.mem==max_elem});return n[0]}"
        << "function findYV...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Less`

```

    //! Less operator for two int_vectors
    /*! int_vector w is less than v if
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Linear`

```
 *  \par Time complexity
 *       Linear in the size of the supported vector.
 *
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Load`

```

//! Load sdsl-object v from a file.
/*!
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Loads`

```
    serialize(std::ostream& out, structure_tree_node* v, std::string name) const = 0;
    //! Loads the rank_support.
    /*! \param in In-Stream to l...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Lookup`

```

    //! Lookup table for byte popcounts.
    constexpr static uint8_t lt_cnt[256] = {
```

[↑ Back to docs](sdsl_hpp_docs.md)


## M

### `MAC`

```
 *  - R. Fano: ,,On the number of bits required to implement an associative memory''.
 *             Memorandum 61. Computer Structures Group, Project...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `MAP_ANONYMOUS`

```
                                        (PROT_READ | PROT_WRITE),
                                        (MAP_HUGETLB | MAP_ANONYMOUS | MAP_PRIVATE),...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `MAP_FAILED`

```
                                        0);
        if (m_base == MAP_FAILED) {
            throw std::system_error(
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `MAP_HUGETLB`

```
    {
#ifdef MAP_HUGETLB
        if (size_in_bytes == 0) {
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `MAP_PRIVATE`

```
                                        (PROT_READ | PROT_WRITE),
                                        (MAP_HUGETLB | MAP_ANONYMOUS | MAP_PRIVATE),...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `MAP_SHARED`

```
        if (!(mode & std::ios_base::out))
            map = mmap(NULL, file_size, PROT_READ, MAP_SHARED, fd, 0);
        else
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `MERCHANTABILITY`

```
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
// WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `MIN_BLOCKSIZE`

```
#define MM_BLOCK_OVERHEAD     (sizeof(size_t)+sizeof(size_t))
#define MIN_BLOCKSIZE         (ALIGN(sizeof(mm_block_t)+sizeof(mm_block_foot_t)))
#defin...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `MIT`

```
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `MM_BLOCK_OVERHEAD`

```
#define ALIGN(size)           (((size) + (ALIGNMENT-1)) & ~0x7)
#define MM_BLOCK_OVERHEAD     (sizeof(size_t)+sizeof(size_t))
#define MIN_BLOCKSIZE   ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `MSVC_COMPILER`

```

#ifndef MSVC_COMPILER
#define SDSL_UNUSED __attribute__((unused))
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Maike`

```
// Jouni Siren
// Maike Zwerger
// Markus Brenner
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Manipulating`

```

//============ Manipulating int_vectors ===================

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Map`

```

    //! Map all 10 bit pairs to 01 or 1 if c=1 and the lsb=0. All other pairs are mapped to 00.
    SDSL_CONSTEXPR static uint64_t map10(uint64_t x, ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `MapViewOfFile`

```
		if (!(mode & std::ios_base::out)) { // read only?
			map = MapViewOfFile(fm, FILE_MAP_READ, 0, 0, file_size);
		} else
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Markus`

```
// Maike Zwerger
// Markus Brenner
// Shanika Kuruppu
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Math`

```
           "  r = w / 2,\n"
           "  x = d3.scale.linear().range([0, 2 * Math.PI]),\n"
           "  y = d3.scale.pow().exponent(1.3).domain([0, ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Matthias`

```
// Simon Gog <simon.gog@gmail.com>
// Matthias Petri <matthias.petri@gmail.com>
//
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Maximum`

```

    //! Maximum size of the int_vector.
    /*! \sa size, bit_size, capacity, bit_capacity
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Memorandum`

```
 *  - R. Fano: ,,On the number of bits required to implement an associative memory''.
 *             Memorandum 61. Computer Structures Group, Project...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Memory`

```
        << "  .attr(\"y\", -80).attr(\"shape-rendering\", \"crispEdges\").attr(\"font-family\", \"sans-serif\").attr(\"font-size\", \"20px\").style(\"...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Method`

```
        	\returns Number of 1-bits in the prefix [0..i-1] of the supported bit_vector.
        	\note Method init has to be called before the first ca...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `MiB`

```

//! Get the size of a data structure in mega bytes (MiB).
/*!
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Montoto`

```
// Christian Ocker
// Francisco Montoto
// Johannes Bader
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Move`

```

    //! Move the bit-pointer (=uint64_t word and offset) `len` to the right.
    /*!\param word   64-bit word part of the bit pointer
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Multisets`

```
        size_type low_width = 1;
        // Multisets with too many ones will have width 1.
        if (ones > 0 && ones <= universe) {
```

[↑ Back to docs](sdsl_hpp_docs.md)


## N

### `NEGLIGENCE`

```
// ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
// (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `NOMINMAX`

```
#ifdef _WIN32
#ifndef NOMINMAX
// windows.h has min/max macro which causes problems when using std::min/max
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `NOT`

```
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `NULL`

```
#ifdef MSVC_COMPILER
	::_splitpath_s(c, NULL, 0, NULL, NULL, file_name, _MAX_FNAME, NULL, 0);
#else
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Name`

```

//! Namespace for the succinct data structure library.
namespace sdsl {
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Namespace`

```

//! Namespace for the succinct data structure library.
namespace sdsl {
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Neither`

```
//      documentation and/or other materials provided with the distribution.
//    * Neither the name of the <organization> nor the
//      names of i...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `New`

```
    //! Reserve storage. If the new capacity is smaller than the current, this method does nothing.
    /*! \param capacity New capacity in bits
	 */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Next`

```
 *      This takes in the worst case \f$\frac{m}{4096} \log{n} \leq \frac{n}{64}\f$ bits.
 *      Next,
 *      (1) if the distance of two adjacent L1...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Note`

```
 * \param out Output stream to which should be written.
 * \param v   Structure tree node. Note: If all elements have the same
 *            structure...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Number`

```
    /*! \param  x 64-bit word
        \return Number of set bits.
     */
```

[↑ Back to docs](sdsl_hpp_docs.md)


## O

### `OTHERWISE`

```
// ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
// (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `OUT`

```
// ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
// (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `OUT_OF_RANGE_ERROR`

```
		throw std::out_of_range(
		"OUT_OF_RANGE_ERROR: int_vector::get_int(size_type, uint8_t); idx+len > size()!");
	}
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `O_RDONLY`

```
		if (!(mode & std::ios_base::out))
			_sopen_s(&fd, filename.c_str(), _O_BINARY | _O_RDONLY, _SH_DENYNO, _S_IREAD);
		else
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `O_RDWR`

```
		else
			_sopen_s(&fd, filename.c_str(), _O_BINARY | _O_RDWR, _SH_DENYNO, _S_IREAD | _S_IWRITE);
		return fd;
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Ocker`

```
// Alexander Diehm
// Christian Ocker
// Francisco Montoto
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Offset`

```
    /*!\param word   64-bit word part of the bit pointer
     * \param offset Offset part of the bit pointer
     * \param len    Move distance. \f$ l...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Okanohara`

```
 * \par Other implementations of this data structure:
 *  - the sdarray of Okanohara and Sadakane
 *  - Sebastiano Vigna implemented a elias_fano clas...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Only`

```
    //! Resize the int_vector in terms of elements. If the current size is smaller than `size`, the additional elements are initialized with 0.
    /*...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Open`

```

    //! Open the stream.
    buf_ptr_type open(const std::string& file, std::ios_base::openmode mode = std::ios_base::out)
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Openmode`

```
    /*! \param filename   File that contains the data read from / written to.
         *  \param mode       Openmode:
         *                    st...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Order`

```
 *  \par Time complexity
 *      \f$ \Order{n} \f$
 */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Other`

```
/*!
 * \par Other implementations of this data structure:
 *  - the sdarray of Okanohara and Sadakane
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Out`

```
 * \param vec The vector which should be serialized.
 * \param out Output stream to which should be written.
 * \param v   Structure tree node. Note: ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Output`

```
 * \param vec The vector which should be serialized.
 * \param out Output stream to which should be written.
 * \param v   Structure tree node. Note: ...
```

[↑ Back to docs](sdsl_hpp_docs.md)


## P

### `P`

```
// Copyright (c) 2016, the SDSL Project Authors (https://github.com/xxsds/sdsl-lite).
// All rights reserved. Please see the AUTHORS below for details...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `PAGE_READONLY`

```
		if (!(mode & std::ios_base::out)) { // read only?
			fm = CreateFileMapping(fh, NULL, PAGE_READONLY, 0, 0, NULL);
		} else
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `PAGE_READWRITE`

```
		} else
			fm = CreateFileMapping(fh, NULL, PAGE_READWRITE, 0, 0, NULL);
		if (fm == NULL) {
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `PARTICULAR`

```
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
// WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `PID`

```
    // id is the empty string, then it will be replace
    // a concatenation of PID and a unique ID inside the
    // current process.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `POPCOUNT_TL`

```
#else
    #ifdef POPCOUNT_TL
	return lt_cnt[x & 0xFFULL] + lt_cnt[(x >> 8) & 0xFFULL] + lt_cnt[(x >> 16) & 0xFFULL] +
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `POSSIBILITY`

```
// (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
// SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
//
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `PRIu64`

```
#else
        sprintf(tmp_file_name, "%s/tmp_mapper_file_%" PRIu64 "_XXXXXX.sdsl", dir.c_str(), util::pid());
        int fd = mkstemps(tmp_file_name,...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `PROCUREMENT`

```
// DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
// (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SE...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `PROFITS`

```
// (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
// LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CA...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `PROT_READ`

```
                                        m_total_size,
                                        (PROT_READ | PROT_WRITE),
                              ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `PROT_WRITE`

```
                                        m_total_size,
                                        (PROT_READ | PROT_WRITE),
                              ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `PROVIDED`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `PSI`

```
constexpr char KEY_TEXT_INT[]	= "text_int";
constexpr char KEY_PSI[]		 = "psi";
constexpr char KEY_LCP[]		 = "lcp";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `PURPOSE`

```
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
// WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Pat`

```
//! Get the size of a file in bytes
/*! \param file  Path to a file.
 *  \returns     Size of the specified file in bytes.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Path`

```
//! Get the size of a file in bytes
/*! \param file  Path to a file.
 *  \returns     Size of the specified file in bytes.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Peak`

```
        << "  .attr(\"x\", function (d) {return x(d[0] / 1000)}).attr(\"y\", function (d) {return y(d[1] / (1024 * 1024) * 1.025)})\n"
        << "  ....
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Petri`

```
// Simon Gog <simon.gog@gmail.com>
// Matthias Petri <matthias.petri@gmail.com>
//
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `PhD`

```
 *      David Clark:
 *      PhD Thesis: Compact Pat Trees
 *      University of Waterloo, 1996 (Section 2.2.2).
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Phase`

```
        << "    tooltip.html(\"<p>\" + xvalue.toFixed(2) + \" Seconds <br>\" + Math.round(pos.mem) + \" MiB <br> \" + pos.name + "
        << "  \"<br...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Please`

```
// Copyright (c) 2016, the SDSL Project Authors (https://github.com/xxsds/sdsl-lite).
// All rights reserved. Please see the AUTHORS below for details...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Pockrandt`

```
    \brief util.hpp contains platform dependend macros.
    \author Christopher Pockrandt
*/
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Pointer`

```
/*! \param s Support structure which should be initialized
 *  \param x Pointer to the data structure which should be supported.
 */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Position`

```
    /*! Entry at idx = 256*j + i equals the position of the
        (j+1)-th set bit in byte i. Positions lie in the range \f$[0..7]\f$.
     */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Positions`

```
    /*! Entry at idx = 256*j + i equals the position of the
        (j+1)-th set bit in byte i. Positions lie in the range \f$[0..7]\f$.
     */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Postfix`

```

    //! Postfix increment of the proxy object
    value_type operator++(int) noexcept
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Practical`

```
 *             Memorandum 61. Computer Structures Group, Project MAC, MIT, 1971
 *  - D. Okanohara, K. Sadakane: ,,Practical Entropy-Compressed Rank/S...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Prefix`

```

    //! Prefix increment of the proxy object
    int_vector_reference& operator++() noexcept
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Print`

```

//! Prints members of CSAs and CSTs
/*! This is a printf like method to write members of CSAs and CSTs into an outstream.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Prints`

```

//! Prints members of CSAs and CSTs
/*! This is a printf like method to write members of CSAs and CSTs into an outstream.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Proceedings`

```
 *  - D. Okanohara, K. Sadakane: ,,Practical Entropy-Compressed Rank/Select Dictionary'',
 *             Proceedings of ALENEX 2007.
 *
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Programming`

```
	techniques. For the basic tricks and techiques we refer to Donald E. Knuth's
	"The Art of Computer Programming", Volume 4A, Chapter 7.1.3 and
	the in...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Project`

```
// Copyright (c) 2016, the SDSL Project Authors (https://github.com/xxsds/sdsl-lite).
// All rights reserved. Please see the AUTHORS below for details...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Psi`

```
struct csa_member_tag {
}; // tag for text, bwt, LF, \Psi members of CSA

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Puglisi`

```
    //
    //   Ma, Puglisi, Raman, Zhukova:
    //   On Elias-Fano for Rank Queries in FM-Indexes.
```

[↑ Back to docs](sdsl_hpp_docs.md)


## Q

### `Queries`

```
 *    Sebastiano Vigna:
 *    Broadword Implementation of Rank/Select Queries.
 *    WEA 2008: 154-168
```

[↑ Back to docs](sdsl_hpp_docs.md)


## R

### `RAM`

```
 */
#ifndef INCLUDED_SDSL_RAM_FS
#define INCLUDED_SDSL_RAM_FS
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `REALLOC`

```
        //print_heap();
        //std::cout << "REALLOC(" << ptr << "," << size << ")" << std::endl;
        /* handle special cases first */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `R_FORMAT`

```

enum format_type { JSON_FORMAT, R_FORMAT, HTML_FORMAT };

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Raman`

```
    //
    //   Ma, Puglisi, Raman, Zhukova:
    //   On Elias-Fano for Rank Queries in FM-Indexes.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Rank`

```

/** \defgroup rank_support_group Rank Support (RS)
 * This group contains data structures which support an sdsl::bit_vector with the rank method.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Read`

```

    //! Reads a value from a bit position in an array.
    SDSL_CONSTEXPR static uint64_t read_int(const uint64_t* word, uint8_t offset = 0, const ui...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Reads`

```

    //! Reads a value from a bit position in an array.
    SDSL_CONSTEXPR static uint64_t read_int(const uint64_t* word, uint8_t offset = 0, const ui...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Redistribution`

```
//
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are met...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Redistributions`

```
// modification, are permitted provided that the following conditions are met:
//    * Redistributions of source code must retain the above copyright
...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Reference`

```
/*!
 * \param x Reference to the data structure.
 */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `References`

```
 *
 * \par References
 *  - P. Elias: ,,Efficient storage and retrieval by content and address of static files'',
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Register`

```

//! Register the existing resource specified by the key to the cache
/*!
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Remark`

```
        *           \f$ \Order{t_{select0} + n/m} \f$, where m equals the number of zeros
        *    \par Remark
         *         The time complex...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Remove`

```

//! Remove the file with key `name`
inline int remove(const std::string& name) {
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Rename`

```

//! Rename the file. Change key `old_filename` into `new_filename`.
inline int rename(const std::string old_filename, const std::string new_filename)...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Replacement`

```
 *
 *      Token      |  Replacement | Comment
 *      -----------------------------------------------------------------------
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Reserve`

```

    //! Reserve storage. If the new capacity is smaller than the current, this method does nothing.
    /*! \param capacity New capacity in bits
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Resize`

```

    //! Assign. Resize int_vector to `size` and fill elements with `default_value`.
    /*! \param size Number of elements.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Resource`

```
/*!
 * \param  key        Resource key.
 * \param  config    Cache configuration.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Return`

```

//! Returns the corresponding RAM-file name for file.
inline std::string ram_file_name(const std::string& file) {
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Returns`

```

//! Returns the corresponding RAM-file name for file.
inline std::string ram_file_name(const std::string& file) {
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Row`

```
 *      -----------------------------------------------------------------------
 *       %[w]I     | Row index i.                           |
 *      ...
```

[↑ Back to docs](sdsl_hpp_docs.md)


## S

### `S`

```
// Copyright (c) 2016, the SDSL Project Authors (https://github.com/xxsds/sdsl-lite).
// All rights reserved. Please see the AUTHORS below for details...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SCS`

```

/** \defgroup select_support_group Select Support (SCS)
 * This group contains data structures which support an sdsl::bit_vector with the select meth...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SDSL`

```
// Copyright (c) 2016, the SDSL Project Authors (https://github.com/xxsds/sdsl-lite).
// All rights reserved. Please see the AUTHORS below for details...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SDSL_BLOCK_SIZE`

```
// size of the buffer for reading and writing data in elements (not in bytes)
const uint64_t SDSL_BLOCK_SIZE = (uint64_t)1 << 22;

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SDSL_CONFIG`

```
// by a BSD license that can be found in the LICENSE file.
#ifndef SDSL_CONFIG
#define SDSL_CONFIG
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SDSL_CONSTEXPR`

```
#   if __cpp_constexpr >= 201304
#       define SDSL_CONSTEXPR constexpr
#   else
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SDSL_DEBUG`

```
{
#ifdef SDSL_DEBUG
    if (idx + len > m_size) {
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SDSL_FALLTHROUGH`

```
// eliminate fallthrough warnings
#define SDSL_FALLTHROUGH
#if defined(__has_cpp_attribute)
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SDSL_HAS_CEREAL`

```
    #if __has_include(<cereal/cereal.hpp>)
#define SDSL_HAS_CEREAL 1
		#include <cereal/cereal.hpp>
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SDSL_INT_VECTOR_MAPPER`

```
// by a BSD license that can be found in the LICENSE file.
#ifndef SDSL_INT_VECTOR_MAPPER
#define SDSL_INT_VECTOR_MAPPER
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SDSL_STR`

```
*/
#ifndef INCLUDED_SDSL_STRUCTURE_TREE
#define INCLUDED_SDSL_STRUCTURE_TREE
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SDSL_UNUSED`

```
#ifndef MSVC_COMPILER
#define SDSL_UNUSED __attribute__((unused))
#else
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SDSL_XSTR`

```
#define SDSL_STR(x) #x
#define SDSL_XSTR(s) SDSL_STR(s)

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SERVICES`

```
// DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
// (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SE...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SETFREE`

```
#define ISFREE(size)          ((size)&1)
#define SETFREE(size)         ((size)|1)
#define SPLIT_THRESHOLD       (MIN_BLOCKSIZE)
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SE_SAIS`

```

enum byte_sa_algo_type { LIBDIVSUFSORT, SE_SAIS };

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SHALL`

```
// WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
// DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
// DIR...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SOFTWARE`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SPECIAL`

```
// DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
// DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
//...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SPLIT_THRESHOLD`

```
#define SETFREE(size)         ((size)|1)
#define SPLIT_THRESHOLD       (MIN_BLOCKSIZE)

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `STRICT`

```
// LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
// ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, O...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SUBSTITUTE`

```
// DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
// (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SE...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SUCH`

```
// (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
// SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
//
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SUPER_BLOCK_SIZE`

```

    const size_type SUPER_BLOCK_SIZE = 4096;

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `SVG`

```
               << "<body marginwidth=\"0\" marginheight=\"0\">\n"
               << "<button><a id=\"download\">Save as SVG</a></button>\n"
          ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Sadakane`

```
 * \par Other implementations of this data structure:
 *  - the sdarray of Okanohara and Sadakane
 *  - Sebastiano Vigna implemented a elias_fano clas...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Same`

```
// special thanks to Timo Beller, who pointed out that the specialization is missing
// Same implementation as in stl_bvector.h.
template <>
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Save`

```
               << "<body marginwidth=\"0\" marginheight=\"0\">\n"
               << "<button><a id=\"download\">Save as SVG</a></button>\n"
          ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Sean`

```
	"The Art of Computer Programming", Volume 4A, Chapter 7.1.3 and
	the informative website of Sean E. Anderson about the topic:
	http://www-graphics.st...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Sebastiano`

```

//! A rank structure proposed by Sebastiano Vigna
/*! \par Space complexity
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Second`

```
/*! \param s1 First support structure.
 *  \param s2 Second support structure.
 *  \param p1 First supported structure.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Seconds`

```
        << "    circle.attr(\"cx\", pos.x).attr(\"cy\", pos.y); vertical.style(\"left\", mousex[0] + \"px\");tooltip.style(\"left\", mousex[0] + 15 + ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Section`

```
 *      PhD Thesis: Compact Pat Trees
 *      University of Waterloo, 1996 (Section 2.2.2).
 *      http://www.nlc-bnc.ca/obj/s4/f2/dsk3/ftp04/nq21335...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `See`

```
 * \param out      Output stream.
 * \param format   Format string. See explanation below.
 * \param idx      CSA or CST object.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Select`

```

/** \defgroup select_support_group Select Support (SCS)
 * This group contains data structures which support an sdsl::bit_vector with the select meth...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Select_0`

```

//! Select_0 data structure for sd_vector
/*! \tparam t_sd_vector sd_vector type
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Serialise`

```

    //!\brief Serialise (save) via cereal if archive is not binary
    template <typename archive_t> inline
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Serialize`

```

//! Serialize each element of an std::vector
/*!
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Serializes`

```

    //! Serializes the int_vector to a stream.
    /*! \return The number of bytes written to out.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Set`

```

//! Sets all bits of the int_vector to pseudo-random bits.
/*! \param v The int_vector whose bits should be set to random bits
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Sets`

```

//! Sets all bits of the int_vector to pseudo-random bits.
/*! \param v The int_vector whose bits should be set to random bits
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Shanika`

```
// Markus Brenner
// Shanika Kuruppu
// Stefan Arnold
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Simon`

```
//
// Simon Gog <simon.gog@gmail.com>
// Matthias Petri <matthias.petri@gmail.com>
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Since`

```
 * blocks. So absolute counts for the superblock add 64/512 bits on top of each
 * supported bit. Since the first of the 8 relative count values is 0,...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Siren`

```
// Johannes Bader
// Jouni Siren
// Maike Zwerger
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Size`

```
/*! \param file  Path to a file.
 *  \returns     Size of the specified file in bytes.
 */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Somewhat`

```
           "\n"
           "  // Somewhat of a hack as we rely on arcTween updating the scales.\n"
           "  text\n"
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Space`

```
//! A rank structure proposed by Sebastiano Vigna
/*! \par Space complexity
 *  \f$ 0.25n\f$ for a bit vector of length n bits.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Specialization`

```

// Specialization for std::string
template <>
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Specialized`

```

//! Specialized constructor that is a bit more space-efficient than the default.
template <>
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Standard`

```
    typedef void* voidptr;
    //! Standard constructor.
    osfstream() : std::ostream(nullptr) { this->init(m_streambuf); }
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Starting`

```
    //! Get the integer value of the binary string of length len starting at position idx in the int_vector.
    /*! \param idx Starting index of the ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Stefan`

```
// Shanika Kuruppu
// Stefan Arnold
// Timo Beller
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Store`

```

//! Store a data structure to a file.
/*! The data structure has to provide a serialize function.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Stores`

```

//! Stores the object v as a resource in the cache.
/*!
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Stream`

```
    //! Serializes rank_support.
    /*! \param out Out-Stream to serialize the data to.
        */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Structure`

```
 * \param out Output stream to which should be written.
 * \param v   Structure tree node. Note: If all elements have the same
 *            structure...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Structures`

```
 *  - R. Fano: ,,On the number of bits required to implement an associative memory''.
 *             Memorandum 61. Computer Structures Group, Project...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Subtract`

```

    //! Subtract assign from the proxy object
    int_vector_reference& operator-=(const value_type x) noexcept
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Support`

```
//! Initialise support data structure with
/*! \param s Support structure which should be initialized
 *  \param x Pointer to the data structure which...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Swap`

```

//! Swap support data structure and assign to new vector
/*! \param s1 First support structure.
```

[↑ Back to docs](sdsl_hpp_docs.md)


## T

### `T`

```
// Copyright (c) 2016, the SDSL Project Authors (https://github.com/xxsds/sdsl-lite).
// All rights reserved. Please see the AUTHORS below for details...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `TAOCP`

```

// see page 11, Knuth TAOCP Vol 4 F1A
template <typename T>
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `TEXT`

```
constexpr char KEY_ISA[]		 = "isa";
constexpr char KEY_TEXT[]		 = "text";
constexpr char KEY_TEXT_INT[]	= "text_int";
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `THE`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `THEORY`

```
// LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
// ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, O...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `THIS`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `TODO`

```
private:
    // TODO:  also store filename/descriptor to implement is_open ???
    ram_fs::content_type* m_ram_file = nullptr;  // file handle
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `TORT`

```
// LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
// ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, O...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Template`

```

//==================== Template functions ====================

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `The`

```
	techniques. For the basic tricks and techiques we refer to Donald E. Knuth's
	"The Art of Computer Programming", Volume 4A, Chapter 7.1.3 and
	the in...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Thesis`

```
 *      David Clark:
 *      PhD Thesis: Compact Pat Trees
 *      University of Waterloo, 1996 (Section 2.2.2).
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `This`

```
	All members of this class are static variables or methods.
	This class cannot be instantiated.

```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Time`

```
 *  \return The smallest position greater or equal to idx, where corresponding bit is 1 or v.bit_size() if no such position exists
 *  \par Time compl...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Timo`

```
// Stefan Arnold
// Timo Beller
// Uwe Baier
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Token`

```
 *   Each line of the output will be formatted according to the format string.
 *   All content, except tokens which start with `%` will be copied. To...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Tokens`

```
 *   Each line of the output will be formatted according to the format string.
 *   All content, except tokens which start with `%` will be copied. To...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Transforms`

```

//! Transforms the demangled class name of an object to a hash value.
template <class T>
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Trees`

```
 *      David Clark:
 *      PhD Thesis: Compact Pat Trees
 *      University of Waterloo, 1996 (Section 2.2.2).
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `True`

```
  \param config Cache configuration.
  \return True, if the file exists, false otherwise.
*/
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Two`

```
    //! Equality operator for two int_vectors.
    /*! Two int_vectors are equal if
         *    - sizes are equal and
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Type`

```
               << "   <head>\n"
               << "    <meta http-equiv=\"Content-Type\" content=\"text/html;charset=utf-8\">\n"
               << "  ...
```

[↑ Back to docs](sdsl_hpp_docs.md)


## U

### `U`

```
// Copyright (c) 2016, the SDSL Project Authors (https://github.com/xxsds/sdsl-lite).
// All rights reserved. Please see the AUTHORS below for details...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `UNMASK_SIZE`

```
#define MIN_BLOCKSIZE         (ALIGN(sizeof(mm_block_t)+sizeof(mm_block_foot_t)))
#define UNMASK_SIZE(size)     ((size)&~1)
#define ISFREE(size)      ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `USCiLab`

```
	 * binary data or text (XML/JSON) data.
	 * See https://github.com/USCiLab/cereal/blob/master/include/cereal/types/vector.hpp for an example.
	 */
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `USE`

```
// (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
// LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CA...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `University`

```
 *      PhD Thesis: Compact Pat Trees
 *      University of Waterloo, 1996 (Section 2.2.2).
 *      http://www.nlc-bnc.ca/obj/s4/f2/dsk3/ftp04/nq21335...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `UnmapViewOfFile`

```
			map = MapViewOfFile(fm, FILE_MAP_WRITE | FILE_MAP_READ, 0, 0, file_size);
		// we can close the file handle before we unmap the view: (see UnmapVie...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Usage`

```
        << "  .attr(\"y\", -80).attr(\"shape-rendering\", \"crispEdges\").attr(\"font-family\", \"sans-serif\").attr(\"font-size\", \"20px\").style(\"...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Use`

```
// Copyright (c) 2016, the SDSL Project Authors.  All rights reserved.
// Please see the AUTHORS file for details.  Use of this source code is governe...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Uwe`

```
// Timo Beller
// Uwe Baier

```

[↑ Back to docs](sdsl_hpp_docs.md)


## V

### `Vector`

```
//! Load all elements of a vector from a input stream
/*! \param vec  Vector whose elements should be loaded.
 *  \param in   Input stream.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Vigna`

```

//! A rank structure proposed by Sebastiano Vigna
/*! \par Space complexity
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Vol`

```
	techniques. For the basic tricks and techiques we refer to Donald E. Knuth's
	"The Art of Computer Programming", Volume 4A, Chapter 7.1.3 and
	the in...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Volume`

```
	techniques. For the basic tricks and techiques we refer to Donald E. Knuth's
	"The Art of Computer Programming", Volume 4A, Chapter 7.1.3 and
	the in...
```

[↑ Back to docs](sdsl_hpp_docs.md)


## W

### `WAI`

```
           "\n"
           "// http://www.w3.org/WAI/ER/WD-AERT/#color-contrast\n"
           "function brightness(rgb) {\n"
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `WARNING`

```
    } else {
        std::cerr << "WARNING: Could not load file '";
        std::cerr << file << "'" << std::endl;
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `WARRANTIES`

```
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `WAY`

```
// ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
// (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `WEA`

```
 *    Broadword Implementation of Rank/Select Queries.
 *    WEA 2008: 154-168
 *
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `WHETHER`

```
// LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
// ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, O...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `WIDTH`

```
struct byte_alphabet_tag {
    static const uint8_t WIDTH = 8;
};
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `WIN32`

```

#ifdef WIN32
#include <ciso646>
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Warning`

```
        if (t_width > 0 and t_width != read_int_width) {
            std::cerr << "Warning: Width of int_vector<" << (size_t)t_width << ">";
         ...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Waterloo`

```
 *      PhD Thesis: Compact Pat Trees
 *      University of Waterloo, 1996 (Section 2.2.2).
 *      http://www.nlc-bnc.ca/obj/s4/f2/dsk3/ftp04/nq21335...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Werror`

```
        throw std::runtime_error(std::string("hugepages not supported on Windows"));
        // avoid error: unused parameter 'bytes' [-Werror=unused-...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Width`

```
        << "var w = window,d = document,e = d.documentElement,g = d.getElementsByTagName('body')[0],\n"
        << "  xw = w.innerWidth || e.clientWid...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Windows`

```
#else
        throw std::runtime_error(std::string("hugepages not supported on Windows"));
        // avoid error: unused parameter 'bytes' [-Werror=u...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Write`

```

    //! Writes value x to an bit position in an array.
    SDSL_CONSTEXPR static void
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Writes`

```

    //! Writes value x to an bit position in an array.
    SDSL_CONSTEXPR static void
```

[↑ Back to docs](sdsl_hpp_docs.md)


## X

### `X`

```
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
// ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO...
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `XML`

```
    /* For cereal we need to define different versions of the load and save function depending on whether we want
	 * binary data or text (XML/JSON) d...
```

[↑ Back to docs](sdsl_hpp_docs.md)


## Y

### `YOUR_TYPE`

```
//! Checks at compile time whether type is regular or not
/*  static_assert(is_regular<YOUR_TYPE>::value);
 *  Code is from a talk of Aerix Consulting
```

[↑ Back to docs](sdsl_hpp_docs.md)


## Z

### `Zhukova`

```
    //
    //   Ma, Puglisi, Raman, Zhukova:
    //   On Elias-Fano for Rank Queries in FM-Indexes.
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `Zwerger`

```
// Jouni Siren
// Maike Zwerger
// Markus Brenner
```

[↑ Back to docs](sdsl_hpp_docs.md)


## _

### `_check`

```
template <typename T>
bool store_to_checked_file(const T& t, const std::string& file)
{
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `_chsize_s`

```
#ifdef _WIN32
        auto ret		  = _chsize_s(fd, new_size);
		if (ret != 0) ret = -1;
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `_close`

```
#ifdef MSVC_COMPILER
        return _close(fd);
#else
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `_get_osfhandle`

```
#ifdef _WIN32
        HANDLE fh = (HANDLE)_get_osfhandle(fd);
		if (fh == INVALID_HANDLE_VALUE) {
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `_getpid`

```
#ifdef MSVC_COMPILER
    return _getpid();
#else
```

[↑ Back to docs](sdsl_hpp_docs.md)

### `_id_helper`

```

struct _id_helper_struct {
    uint64_t id = 0;
```

[↑ Back to docs](sdsl_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
