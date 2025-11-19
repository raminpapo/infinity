# Keywords Index: mecab.h

**Source:** `third_party/ijma/include/mecab.h`
**Total Keywords:** 196

---


## A

### `Analyzer`

```
/*
  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer

```

[↑ Back to docs](mecab_h_docs.md)

### `Another`

```
/*
  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer

```

[↑ Back to docs](mecab_h_docs.md)

### `after`

```
  /**
   * Invoke after invoking nextNode() or next()
   */
```

[↑ Back to docs](mecab_h_docs.md)

### `all_morphs`

```
  MECAB_DLL_EXTERN void          mecab_set_lattice_level(mecab_t *mecab, int level);
  MECAB_DLL_EXTERN int           mecab_get_all_morphs(mecab_t *me...
```

[↑ Back to docs](mecab_h_docs.md)

### `almost`

```

/* almost the same as mecab_node_t.
   used only for cost estimation */
```

[↑ Back to docs](mecab_h_docs.md)

### `alpha`

```
  unsigned int          sentence_length; /* it is avaialbe only when BOS node */
  float                 alpha;
  float                 beta;
```

[↑ Back to docs](mecab_h_docs.md)

### `and`

```
/*
  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer

```

[↑ Back to docs](mecab_h_docs.md)

### `anext`

```
  struct mecab_learner_path_t *lpath;
  struct mecab_learner_node_t *anext;
  const char                  *surface;
```

[↑ Back to docs](mecab_h_docs.md)

### `arg`

```
  /* C interface */
  MECAB_DLL_EXTERN int           mecab_do (int argc, char **argv);

```

[↑ Back to docs](mecab_h_docs.md)

### `argc`

```
  /* C interface */
  MECAB_DLL_EXTERN int           mecab_do (int argc, char **argv);

```

[↑ Back to docs](mecab_h_docs.md)

### `argv`

```
  /* C interface */
  MECAB_DLL_EXTERN int           mecab_do (int argc, char **argv);

```

[↑ Back to docs](mecab_h_docs.md)

### `avaialbe`

```
  unsigned char         isbest;
  unsigned int          sentence_length; /* it is avaialbe only when BOS node */
  float                 alpha;
```

[↑ Back to docs](mecab_h_docs.md)


## B

### `BOS`

```
  unsigned char         isbest;
  unsigned int          sentence_length; /* it is avaialbe only when BOS node */
  float                 alpha;
```

[↑ Back to docs](mecab_h_docs.md)

### `before`

```
  unsigned short        length; /* length of morph */
  unsigned short        rlength; /* real length of morph(include white space before the morph) *...
```

[↑ Back to docs](mecab_h_docs.md)

### `begin_node_list`

```
  struct mecab_path_t  *lpath;
  struct mecab_node_t **begin_node_list;
  struct mecab_node_t **end_node_list;
```

[↑ Back to docs](mecab_h_docs.md)

### `beta`

```
  float                 alpha;
  float                 beta;
  float                 prob;
```

[↑ Back to docs](mecab_h_docs.md)

### `bnext`

```
  struct mecab_node_t  *enext;
  struct mecab_node_t  *bnext;
  struct mecab_path_t  *rpath;
```

[↑ Back to docs](mecab_h_docs.md)

### `bool`

```
  virtual const char* parseNBest(size_t N, const char *str, size_t len)           = 0;
  virtual bool  parseNBestInit(const char *str, size_t len)    ...
```

[↑ Back to docs](mecab_h_docs.md)


## C

### `Copyright`

```

  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mecab_h_docs.md)

### `Corporation`

```
  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
*/
```

[↑ Back to docs](mecab_h_docs.md)

### `char`

```
struct mecab_dictionary_info_t {
  const char                     *filename;
  const char                     *charset;
```

[↑ Back to docs](mecab_h_docs.md)

### `char_type`

```
  unsigned short        posid;
  unsigned char         char_type;
  unsigned char         stat;
```

[↑ Back to docs](mecab_h_docs.md)

### `charset`

```
  const char                     *filename;
  const char                     *charset;
  unsigned int                    size;
```

[↑ Back to docs](mecab_h_docs.md)

### `chasen`

```

  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mecab_h_docs.md)

### `class`

```

class Tagger {
 public:
```

[↑ Back to docs](mecab_h_docs.md)

### `common`

```

/* C/C++ common data structures  */
struct mecab_dictionary_info_t {
```

[↑ Back to docs](mecab_h_docs.md)

### `compound`

```
  unsigned int   feature;
  unsigned int   compound;  /* reserved for noun compound */
};
```

[↑ Back to docs](mecab_h_docs.md)

### `configuration`

```

  // configuration
  virtual bool  partial() const                             = 0;
```

[↑ Back to docs](mecab_h_docs.md)

### `const`

```
struct mecab_dictionary_info_t {
  const char                     *filename;
  const char                     *charset;
```

[↑ Back to docs](mecab_h_docs.md)

### `cost`

```
  struct mecab_path_t* lnext;
  int                  cost;
  float                prob;
```

[↑ Back to docs](mecab_h_docs.md)

### `create`

```
#ifndef SIWG
  static Tagger* create(int argc, char **argv);
  static Tagger* create(const char *arg);
```

[↑ Back to docs](mecab_h_docs.md)

### `cstdio`

```
#ifdef __cplusplus
#include <cstdio>
#else
```

[↑ Back to docs](mecab_h_docs.md)


## D

### `DLL_EXPORT`

```
#include <windows.h>
#  ifdef DLL_EXPORT
#    define MECAB_DLL_EXTERN  __declspec(dllexport)
```

[↑ Back to docs](mecab_h_docs.md)

### `DictionaryInfo`

```
namespace MeCab {
typedef struct mecab_dictionary_info_t DictionaryInfo;
typedef struct mecab_path_t            Path;
```

[↑ Back to docs](mecab_h_docs.md)

### `data`

```

/* C/C++ common data structures  */
struct mecab_dictionary_info_t {
```

[↑ Back to docs](mecab_h_docs.md)

### `define`

```
#ifndef MECAB_MECAB_H
#define MECAB_MECAB_H

```

[↑ Back to docs](mecab_h_docs.md)

### `dictionary_info`

```
/* C/C++ common data structures  */
struct mecab_dictionary_info_t {
  const char                     *filename;
```

[↑ Back to docs](mecab_h_docs.md)

### `dllexport`

```
#  ifdef DLL_EXPORT
#    define MECAB_DLL_EXTERN  __declspec(dllexport)
#  else
```

[↑ Back to docs](mecab_h_docs.md)

### `dllimport`

```
#  else
#    define MECAB_DLL_EXTERN  __declspec(dllimport)
#  endif
```

[↑ Back to docs](mecab_h_docs.md)

### `double`

```
  struct mecab_learner_path_t*  lnext;
  double                        cost;
  const int                     *fvector;
```

[↑ Back to docs](mecab_h_docs.md)


## E

### `else`

```
#include <cstdio>
#else
#include <stdio.h>
```

[↑ Back to docs](mecab_h_docs.md)

### `end_node_list`

```
  struct mecab_node_t **begin_node_list;
  struct mecab_node_t **end_node_list;
  const char           *surface;
```

[↑ Back to docs](mecab_h_docs.md)

### `endif`

```
#include <stdio.h>
#endif

```

[↑ Back to docs](mecab_h_docs.md)

### `enext`

```
  struct mecab_node_t  *next;
  struct mecab_node_t  *enext;
  struct mecab_node_t  *bnext;
```

[↑ Back to docs](mecab_h_docs.md)

### `estimation`

```
/* almost the same as mecab_node_t.
   used only for cost estimation */
struct mecab_learner_node_t {
```

[↑ Back to docs](mecab_h_docs.md)

### `extern`

```
#ifdef __cplusplus
extern "C" {
#endif
```

[↑ Back to docs](mecab_h_docs.md)


## F

### `factory`

```

/* factory method */
MECAB_DLL_EXTERN Tagger *createTagger(int argc, char **argv);
```

[↑ Back to docs](mecab_h_docs.md)

### `feature`

```
  short wcost;
  unsigned int   feature;
  unsigned int   compound;  /* reserved for noun compound */
```

[↑ Back to docs](mecab_h_docs.md)

### `filename`

```
struct mecab_dictionary_info_t {
  const char                     *filename;
  const char                     *charset;
```

[↑ Back to docs](mecab_h_docs.md)

### `float`

```
  int                  cost;
  float                prob;
};
```

[↑ Back to docs](mecab_h_docs.md)

### `for`

```
  unsigned int   feature;
  unsigned int   compound;  /* reserved for noun compound */
};
```

[↑ Back to docs](mecab_h_docs.md)

### `fvector`

```
  double                        cost;
  const int                     *fvector;
};
```

[↑ Back to docs](mecab_h_docs.md)


## I

### `Invoke`

```
  /**
   * Invoke after invoking nextNode() or next()
   */
```

[↑ Back to docs](mecab_h_docs.md)

### `ifdef`

```
/* C interface  */
#ifdef __cplusplus
#include <cstdio>
```

[↑ Back to docs](mecab_h_docs.md)

### `ifndef`

```
*/
#ifndef MECAB_MECAB_H
#define MECAB_MECAB_H
```

[↑ Back to docs](mecab_h_docs.md)

### `include`

```
  unsigned short        length; /* length of morph */
  unsigned short        rlength; /* real length of morph(include white space before the morph) *...
```

[↑ Back to docs](mecab_h_docs.md)

### `int`

```
  const char                     *charset;
  unsigned int                    size;
  int                             type;
```

[↑ Back to docs](mecab_h_docs.md)

### `interface`

```

/* C interface  */
#ifdef __cplusplus
```

[↑ Back to docs](mecab_h_docs.md)

### `invoking`

```
  /**
   * Invoke after invoking nextNode() or next()
   */
```

[↑ Back to docs](mecab_h_docs.md)

### `isbest`

```
  unsigned char         stat;
  unsigned char         isbest;
  unsigned int          sentence_length; /* it is avaialbe only when BOS node */
```

[↑ Back to docs](mecab_h_docs.md)


## K

### `Kudo`

```

  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mecab_h_docs.md)


## L

### `LearnerNode`

```
typedef struct mecab_learner_path_t    LearnerPath;
typedef struct mecab_learner_node_t    LearnerNode;
typedef struct mecab_token_t           Token;
```

[↑ Back to docs](mecab_h_docs.md)

### `LearnerPath`

```
typedef struct mecab_node_t            Node;
typedef struct mecab_learner_path_t    LearnerPath;
typedef struct mecab_learner_node_t    LearnerNode;
```

[↑ Back to docs](mecab_h_docs.md)

### `lattice_level`

```
  MECAB_DLL_EXTERN void          mecab_set_theta(mecab_t *mecab, float theta);
  MECAB_DLL_EXTERN int           mecab_get_lattice_level(mecab_t *mecab...
```

[↑ Back to docs](mecab_h_docs.md)

### `len`

```
struct mecab_dictionary_info_t {
  const char                     *filename;
  const char                     *charset;
```

[↑ Back to docs](mecab_h_docs.md)

### `length`

```
  unsigned int          id;
  unsigned short        length; /* length of morph */
  unsigned short        rlength; /* real length of morph(include whi...
```

[↑ Back to docs](mecab_h_docs.md)

### `level`

```
  MECAB_DLL_EXTERN void          mecab_set_theta(mecab_t *mecab, float theta);
  MECAB_DLL_EXTERN int           mecab_get_lattice_level(mecab_t *mecab...
```

[↑ Back to docs](mecab_h_docs.md)

### `lnext`

```
  struct mecab_node_t* lnode;
  struct mecab_path_t* lnext;
  int                  cost;
```

[↑ Back to docs](mecab_h_docs.md)

### `lnode`

```
  struct mecab_path_t* rnext;
  struct mecab_node_t* lnode;
  struct mecab_path_t* lnext;
```

[↑ Back to docs](mecab_h_docs.md)

### `long`

```
  short                 wcost;
  long                  cost;
  struct mecab_token_t  *token;
```

[↑ Back to docs](mecab_h_docs.md)

### `lpath`

```
  struct mecab_path_t  *rpath;
  struct mecab_path_t  *lpath;
  struct mecab_node_t **begin_node_list;
```

[↑ Back to docs](mecab_h_docs.md)

### `lsize`

```
  int                             type;
  unsigned int                    lsize;
  unsigned int                    rsize;
```

[↑ Back to docs](mecab_h_docs.md)


## M

### `MECAB_BOS_NODE`

```
#define MECAB_UNK_NODE  (1)
#define MECAB_BOS_NODE  (2)
#define MECAB_EOS_NODE  (3)
```

[↑ Back to docs](mecab_h_docs.md)

### `MECAB_DLL_EXTERN`

```
#  ifdef DLL_EXPORT
#    define MECAB_DLL_EXTERN  __declspec(dllexport)
#  else
```

[↑ Back to docs](mecab_h_docs.md)

### `MECAB_EON_NODE`

```
#define MECAB_EOS_NODE  (3)
#define MECAB_EON_NODE  (4)

```

[↑ Back to docs](mecab_h_docs.md)

### `MECAB_EOS_NODE`

```
#define MECAB_BOS_NODE  (2)
#define MECAB_EOS_NODE  (3)
#define MECAB_EON_NODE  (4)
```

[↑ Back to docs](mecab_h_docs.md)

### `MECAB_MECAB_H`

```
*/
#ifndef MECAB_MECAB_H
#define MECAB_MECAB_H
```

[↑ Back to docs](mecab_h_docs.md)

### `MECAB_NOR_NODE`

```

#define MECAB_NOR_NODE  (0)
#define MECAB_UNK_NODE  (1)
```

[↑ Back to docs](mecab_h_docs.md)

### `MECAB_SYS_DIC`

```
#define MECAB_USR_DIC   (1)
#define MECAB_SYS_DIC   (0)
#define MECAB_UNK_DIC   (2)
```

[↑ Back to docs](mecab_h_docs.md)

### `MECAB_UNK_DIC`

```
#define MECAB_SYS_DIC   (0)
#define MECAB_UNK_DIC   (2)

```

[↑ Back to docs](mecab_h_docs.md)

### `MECAB_UNK_NODE`

```
#define MECAB_NOR_NODE  (0)
#define MECAB_UNK_NODE  (1)
#define MECAB_BOS_NODE  (2)
```

[↑ Back to docs](mecab_h_docs.md)

### `MECAB_USR_DIC`

```

#define MECAB_USR_DIC   (1)
#define MECAB_SYS_DIC   (0)
```

[↑ Back to docs](mecab_h_docs.md)

### `MeCab`

```
/*
  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer

```

[↑ Back to docs](mecab_h_docs.md)

### `Morphological`

```
/*
  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer

```

[↑ Back to docs](mecab_h_docs.md)

### `mecab`

```

  $Id: mecab.h 173 2009-04-18 08:10:57Z taku-ku $;

```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_cost_train`

```
  MECAB_DLL_EXTERN int           mecab_dict_gen(int argc, char **argv);
  MECAB_DLL_EXTERN int           mecab_cost_train(int argc, char **argv);
  ME...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_destroy`

```
  MECAB_DLL_EXTERN const char*   mecab_strerror(mecab_t *mecab);
  MECAB_DLL_EXTERN void          mecab_destroy(mecab_t *mecab);

```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_dict_gen`

```
  MECAB_DLL_EXTERN int           mecab_dict_index(int argc, char **argv);
  MECAB_DLL_EXTERN int           mecab_dict_gen(int argc, char **argv);
  ME...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_dict_index`

```
  MECAB_DLL_EXTERN const mecab_dictionary_info_t* mecab_dictionary_info(mecab_t *mecab);
  MECAB_DLL_EXTERN int           mecab_dict_index(int argc, c...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_dictionary_info`

```
/* C/C++ common data structures  */
struct mecab_dictionary_info_t {
  const char                     *filename;
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_dictionary_info_t`

```
/* C/C++ common data structures  */
struct mecab_dictionary_info_t {
  const char                     *filename;
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_do`

```
  /* C interface */
  MECAB_DLL_EXTERN int           mecab_do (int argc, char **argv);

```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_format_node`

```
  MECAB_DLL_EXTERN const mecab_node_t* mecab_nbest_next_tonode(mecab_t *mecab);
  MECAB_DLL_EXTERN const char*   mecab_format_node(mecab_t *mecab, con...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_get_all_morphs`

```
  MECAB_DLL_EXTERN void          mecab_set_lattice_level(mecab_t *mecab, int level);
  MECAB_DLL_EXTERN int           mecab_get_all_morphs(mecab_t *me...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_get_lattice_level`

```
  MECAB_DLL_EXTERN void          mecab_set_theta(mecab_t *mecab, float theta);
  MECAB_DLL_EXTERN int           mecab_get_lattice_level(mecab_t *mecab...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_get_partial`

```

  MECAB_DLL_EXTERN int           mecab_get_partial(mecab_t *mecab);
  MECAB_DLL_EXTERN void          mecab_set_partial(mecab_t *mecab, int partial);
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_get_theta`

```
  MECAB_DLL_EXTERN void          mecab_set_partial(mecab_t *mecab, int partial);
  MECAB_DLL_EXTERN float         mecab_get_theta(mecab_t *mecab);
  M...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_learner_node_t`

```
struct mecab_learner_path_t {
  struct mecab_learner_node_t*  rnode;
  struct mecab_learner_path_t*  rnext;
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_learner_path_t`

```

struct mecab_learner_path_t {
  struct mecab_learner_node_t*  rnode;
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_nbest_init`

```
                                                           char *ostr, size_t olen);
  MECAB_DLL_EXTERN int           mecab_nbest_init(mecab_t *mecab,...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_nbest_init2`

```
  MECAB_DLL_EXTERN int           mecab_nbest_init(mecab_t *mecab, const char *str);
  MECAB_DLL_EXTERN int           mecab_nbest_init2(mecab_t *mecab,...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_nbest_next_tonode`

```
  MECAB_DLL_EXTERN char*         mecab_nbest_next_tostr2(mecab_t *mecab, char *ostr, size_t olen);
  MECAB_DLL_EXTERN const mecab_node_t* mecab_nbest_...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_nbest_next_tostr`

```
  MECAB_DLL_EXTERN int           mecab_nbest_init2(mecab_t *mecab, const char *str, size_t len);
  MECAB_DLL_EXTERN const char*   mecab_nbest_next_tos...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_nbest_next_tostr2`

```
  MECAB_DLL_EXTERN const char*   mecab_nbest_next_tostr(mecab_t *mecab);
  MECAB_DLL_EXTERN char*         mecab_nbest_next_tostr2(mecab_t *mecab, char...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_nbest_sparse_tostr`

```
  MECAB_DLL_EXTERN const mecab_node_t* mecab_sparse_tonode2(mecab_t *mecab, const char*, size_t);
  MECAB_DLL_EXTERN const char*   mecab_nbest_sparse_...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_nbest_sparse_tostr2`

```
  MECAB_DLL_EXTERN const char*   mecab_nbest_sparse_tostr(mecab_t *mecab, size_t N, const char *str);
  MECAB_DLL_EXTERN const char*   mecab_nbest_spa...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_nbest_sparse_tostr3`

```
                                                           const char *str, size_t len);
  MECAB_DLL_EXTERN char*         mecab_nbest_sparse_tostr3(me...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_new`

```

  MECAB_DLL_EXTERN mecab_t*      mecab_new(int argc, char **argv);
  MECAB_DLL_EXTERN mecab_t*      mecab_new2(const char *arg);
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_new2`

```
  MECAB_DLL_EXTERN mecab_t*      mecab_new(int argc, char **argv);
  MECAB_DLL_EXTERN mecab_t*      mecab_new2(const char *arg);
  MECAB_DLL_EXTERN co...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_node_t`

```
struct mecab_path_t {
  struct mecab_node_t* rnode;
  struct mecab_path_t* rnext;
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_path_t`

```

struct mecab_path_t {
  struct mecab_node_t* rnode;
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_set_all_morphs`

```
  MECAB_DLL_EXTERN int           mecab_get_all_morphs(mecab_t *mecab);
  MECAB_DLL_EXTERN void          mecab_set_all_morphs(mecab_t *mecab, int all_m...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_set_lattice_level`

```
  MECAB_DLL_EXTERN int           mecab_get_lattice_level(mecab_t *mecab);
  MECAB_DLL_EXTERN void          mecab_set_lattice_level(mecab_t *mecab, int...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_set_partial`

```
  MECAB_DLL_EXTERN int           mecab_get_partial(mecab_t *mecab);
  MECAB_DLL_EXTERN void          mecab_set_partial(mecab_t *mecab, int partial);
 ...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_set_theta`

```
  MECAB_DLL_EXTERN float         mecab_get_theta(mecab_t *mecab);
  MECAB_DLL_EXTERN void          mecab_set_theta(mecab_t *mecab, float theta);
  MEC...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_sparse_tonode`

```
                                                     char *ostr, size_t olen);
  MECAB_DLL_EXTERN const mecab_node_t* mecab_sparse_tonode(mecab_t *mec...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_sparse_tonode2`

```
  MECAB_DLL_EXTERN const mecab_node_t* mecab_sparse_tonode(mecab_t *mecab, const char*);
  MECAB_DLL_EXTERN const mecab_node_t* mecab_sparse_tonode2(m...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_sparse_tostr`

```

  MECAB_DLL_EXTERN const char*   mecab_sparse_tostr(mecab_t *mecab, const char *str);
  MECAB_DLL_EXTERN const char*   mecab_sparse_tostr2(mecab_t *m...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_sparse_tostr2`

```
  MECAB_DLL_EXTERN const char*   mecab_sparse_tostr(mecab_t *mecab, const char *str);
  MECAB_DLL_EXTERN const char*   mecab_sparse_tostr2(mecab_t *me...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_sparse_tostr3`

```
  MECAB_DLL_EXTERN const char*   mecab_sparse_tostr2(mecab_t *mecab, const char *str, size_t len);
  MECAB_DLL_EXTERN char*         mecab_sparse_tostr...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_strerror`

```
  MECAB_DLL_EXTERN const char*   mecab_version();
  MECAB_DLL_EXTERN const char*   mecab_strerror(mecab_t *mecab);
  MECAB_DLL_EXTERN void          me...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_system_eval`

```
  MECAB_DLL_EXTERN int           mecab_cost_train(int argc, char **argv);
  MECAB_DLL_EXTERN int           mecab_system_eval(int argc, char **argv);
 ...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_t`

```

struct mecab_token_t {
  unsigned short lcAttr;
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_test_gen`

```
  MECAB_DLL_EXTERN int           mecab_system_eval(int argc, char **argv);
  MECAB_DLL_EXTERN int           mecab_test_gen(int argc, char **argv);
#en...
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_token_t`

```

struct mecab_token_t {
  unsigned short lcAttr;
```

[↑ Back to docs](mecab_h_docs.md)

### `mecab_version`

```
  MECAB_DLL_EXTERN mecab_t*      mecab_new2(const char *arg);
  MECAB_DLL_EXTERN const char*   mecab_version();
  MECAB_DLL_EXTERN const char*   mecab...
```

[↑ Back to docs](mecab_h_docs.md)

### `method`

```

/* factory method */
MECAB_DLL_EXTERN Tagger *createTagger(int argc, char **argv);
```

[↑ Back to docs](mecab_h_docs.md)

### `morph`

```
  unsigned int          id;
  unsigned short        length; /* length of morph */
  unsigned short        rlength; /* real length of morph(include whi...
```

[↑ Back to docs](mecab_h_docs.md)


## N

### `Nippon`

```
  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
*/
```

[↑ Back to docs](mecab_h_docs.md)

### `Node`

```
typedef struct mecab_path_t            Path;
typedef struct mecab_node_t            Node;
typedef struct mecab_learner_path_t    LearnerPath;
```

[↑ Back to docs](mecab_h_docs.md)

### `namespace`

```

namespace MeCab {
typedef struct mecab_dictionary_info_t DictionaryInfo;
```

[↑ Back to docs](mecab_h_docs.md)

### `next`

```
  unsigned short                  version;
  struct mecab_dictionary_info_t *next;
};
```

[↑ Back to docs](mecab_h_docs.md)

### `node`

```
struct mecab_path_t {
  struct mecab_node_t* rnode;
  struct mecab_path_t* rnext;
```

[↑ Back to docs](mecab_h_docs.md)

### `noun`

```
  unsigned int   feature;
  unsigned int   compound;  /* reserved for noun compound */
};
```

[↑ Back to docs](mecab_h_docs.md)


## O

### `olen`

```
  MECAB_DLL_EXTERN char*         mecab_sparse_tostr3(mecab_t *mecab, const char *str, size_t len,
                                                    ...
```

[↑ Back to docs](mecab_h_docs.md)

### `only`

```
  unsigned char         isbest;
  unsigned int          sentence_length; /* it is avaialbe only when BOS node */
  float                 alpha;
```

[↑ Back to docs](mecab_h_docs.md)

### `org`

```

  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mecab_h_docs.md)

### `ostr`

```

  MECAB_DLL_EXTERN const char*   mecab_sparse_tostr(mecab_t *mecab, const char *str);
  MECAB_DLL_EXTERN const char*   mecab_sparse_tostr2(mecab_t *m...
```

[↑ Back to docs](mecab_h_docs.md)


## P

### `Part`

```
/*
  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer

```

[↑ Back to docs](mecab_h_docs.md)

### `Path`

```
typedef struct mecab_dictionary_info_t DictionaryInfo;
typedef struct mecab_path_t            Path;
typedef struct mecab_node_t            Node;
```

[↑ Back to docs](mecab_h_docs.md)

### `parse`

```

  MECAB_DLL_EXTERN const char*   mecab_sparse_tostr(mecab_t *mecab, const char *str);
  MECAB_DLL_EXTERN const char*   mecab_sparse_tostr2(mecab_t *m...
```

[↑ Back to docs](mecab_h_docs.md)

### `partial`

```

  MECAB_DLL_EXTERN int           mecab_get_partial(mecab_t *mecab);
  MECAB_DLL_EXTERN void          mecab_set_partial(mecab_t *mecab, int partial);
```

[↑ Back to docs](mecab_h_docs.md)

### `posid`

```
  unsigned short rcAttr;
  unsigned short posid;
  short wcost;
```

[↑ Back to docs](mecab_h_docs.md)

### `prev`

```
struct mecab_node_t {
  struct mecab_node_t  *prev;
  struct mecab_node_t  *next;
```

[↑ Back to docs](mecab_h_docs.md)

### `prob`

```
  int                  cost;
  float                prob;
};
```

[↑ Back to docs](mecab_h_docs.md)

### `public`

```
class Tagger {
 public:

```

[↑ Back to docs](mecab_h_docs.md)


## R

### `real`

```
  unsigned short        length; /* length of morph */
  unsigned short        rlength; /* real length of morph(include white space before the morph) *...
```

[↑ Back to docs](mecab_h_docs.md)

### `reserved`

```
  unsigned int   feature;
  unsigned int   compound;  /* reserved for noun compound */
};
```

[↑ Back to docs](mecab_h_docs.md)

### `rlength`

```
  unsigned short        length; /* length of morph */
  unsigned short        rlength; /* real length of morph(include white space before the morph) *...
```

[↑ Back to docs](mecab_h_docs.md)

### `rnext`

```
  struct mecab_node_t* rnode;
  struct mecab_path_t* rnext;
  struct mecab_node_t* lnode;
```

[↑ Back to docs](mecab_h_docs.md)

### `rnode`

```
struct mecab_path_t {
  struct mecab_node_t* rnode;
  struct mecab_path_t* rnext;
```

[↑ Back to docs](mecab_h_docs.md)

### `rpath`

```
  struct mecab_node_t  *bnext;
  struct mecab_path_t  *rpath;
  struct mecab_path_t  *lpath;
```

[↑ Back to docs](mecab_h_docs.md)

### `rsize`

```
  unsigned int                    lsize;
  unsigned int                    rsize;
  unsigned short                  version;
```

[↑ Back to docs](mecab_h_docs.md)


## S

### `SIWG`

```

#ifndef SIWG
  static Tagger* create(int argc, char **argv);
```

[↑ Back to docs](mecab_h_docs.md)

### `SWIG`

```

#ifndef SWIG
  /* C interface */
```

[↑ Back to docs](mecab_h_docs.md)

### `Speech`

```
/*
  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer

```

[↑ Back to docs](mecab_h_docs.md)

### `same`

```

/* almost the same as mecab_node_t.
   used only for cost estimation */
```

[↑ Back to docs](mecab_h_docs.md)

### `sentence_length`

```
  unsigned char         isbest;
  unsigned int          sentence_length; /* it is avaialbe only when BOS node */
  float                 alpha;
```

[↑ Back to docs](mecab_h_docs.md)

### `set_all_morphs`

```
  MECAB_DLL_EXTERN int           mecab_get_all_morphs(mecab_t *mecab);
  MECAB_DLL_EXTERN void          mecab_set_all_morphs(mecab_t *mecab, int all_m...
```

[↑ Back to docs](mecab_h_docs.md)

### `set_lattice_level`

```
  MECAB_DLL_EXTERN int           mecab_get_lattice_level(mecab_t *mecab);
  MECAB_DLL_EXTERN void          mecab_set_lattice_level(mecab_t *mecab, int...
```

[↑ Back to docs](mecab_h_docs.md)

### `set_partial`

```
  MECAB_DLL_EXTERN int           mecab_get_partial(mecab_t *mecab);
  MECAB_DLL_EXTERN void          mecab_set_partial(mecab_t *mecab, int partial);
 ...
```

[↑ Back to docs](mecab_h_docs.md)

### `set_theta`

```
  MECAB_DLL_EXTERN float         mecab_get_theta(mecab_t *mecab);
  MECAB_DLL_EXTERN void          mecab_set_theta(mecab_t *mecab, float theta);
  MEC...
```

[↑ Back to docs](mecab_h_docs.md)

### `short`

```
  unsigned int                    rsize;
  unsigned short                  version;
  struct mecab_dictionary_info_t *next;
```

[↑ Back to docs](mecab_h_docs.md)

### `size`

```
  const char                     *charset;
  unsigned int                    size;
  int                             type;
```

[↑ Back to docs](mecab_h_docs.md)

### `size_t`

```
  MECAB_DLL_EXTERN const char*   mecab_sparse_tostr(mecab_t *mecab, const char *str);
  MECAB_DLL_EXTERN const char*   mecab_sparse_tostr2(mecab_t *me...
```

[↑ Back to docs](mecab_h_docs.md)

### `space`

```
  unsigned short        length; /* length of morph */
  unsigned short        rlength; /* real length of morph(include white space before the morph) *...
```

[↑ Back to docs](mecab_h_docs.md)

### `stat`

```
  unsigned char         char_type;
  unsigned char         stat;
  unsigned char         isbest;
```

[↑ Back to docs](mecab_h_docs.md)

### `static`

```
#ifndef SIWG
  static Tagger* create(int argc, char **argv);
  static Tagger* create(const char *arg);
```

[↑ Back to docs](mecab_h_docs.md)

### `stdio`

```
#ifdef __cplusplus
#include <cstdio>
#else
```

[↑ Back to docs](mecab_h_docs.md)

### `str`

```

/* C/C++ common data structures  */
struct mecab_dictionary_info_t {
```

[↑ Back to docs](mecab_h_docs.md)

### `struct`

```

/* C/C++ common data structures  */
struct mecab_dictionary_info_t {
```

[↑ Back to docs](mecab_h_docs.md)

### `structures`

```

/* C/C++ common data structures  */
struct mecab_dictionary_info_t {
```

[↑ Back to docs](mecab_h_docs.md)

### `surface`

```
  struct mecab_node_t **end_node_list;
  const char           *surface;
  const char           *feature;
```

[↑ Back to docs](mecab_h_docs.md)


## T

### `Tagger`

```

class Tagger {
 public:
```

[↑ Back to docs](mecab_h_docs.md)

### `Taku`

```

  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mecab_h_docs.md)

### `Telegraph`

```
  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
*/
```

[↑ Back to docs](mecab_h_docs.md)

### `Telephone`

```
  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
*/
```

[↑ Back to docs](mecab_h_docs.md)

### `Token`

```
typedef struct mecab_learner_node_t    LearnerNode;
typedef struct mecab_token_t           Token;

```

[↑ Back to docs](mecab_h_docs.md)

### `taku`

```

  $Id: mecab.h 173 2009-04-18 08:10:57Z taku-ku $;

```

[↑ Back to docs](mecab_h_docs.md)

### `the`

```
/*
  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer

```

[↑ Back to docs](mecab_h_docs.md)

### `theta`

```
  MECAB_DLL_EXTERN void          mecab_set_partial(mecab_t *mecab, int partial);
  MECAB_DLL_EXTERN float         mecab_get_theta(mecab_t *mecab);
  M...
```

[↑ Back to docs](mecab_h_docs.md)

### `token`

```

struct mecab_token_t {
  unsigned short lcAttr;
```

[↑ Back to docs](mecab_h_docs.md)

### `type`

```
  unsigned int                    size;
  int                             type;
  unsigned int                    lsize;
```

[↑ Back to docs](mecab_h_docs.md)

### `typedef`

```

  typedef struct mecab_t                 mecab_t;
  typedef struct mecab_dictionary_info_t mecab_dictionary_info_t;
```

[↑ Back to docs](mecab_h_docs.md)


## U

### `unsigned`

```
  const char                     *charset;
  unsigned int                    size;
  int                             type;
```

[↑ Back to docs](mecab_h_docs.md)

### `used`

```
/* almost the same as mecab_node_t.
   used only for cost estimation */
struct mecab_learner_node_t {
```

[↑ Back to docs](mecab_h_docs.md)


## V

### `version`

```
  unsigned int                    rsize;
  unsigned short                  version;
  struct mecab_dictionary_info_t *next;
```

[↑ Back to docs](mecab_h_docs.md)

### `virtual`

```
#ifndef SWIG
  virtual const char* parse(const char *str, size_t len, char *ostr, size_t olen) = 0;
  virtual const char* parse(const char *str, size_...
```

[↑ Back to docs](mecab_h_docs.md)

### `void`

```
  MECAB_DLL_EXTERN const char*   mecab_strerror(mecab_t *mecab);
  MECAB_DLL_EXTERN void          mecab_destroy(mecab_t *mecab);

```

[↑ Back to docs](mecab_h_docs.md)


## W

### `wcost`

```
  unsigned short posid;
  short wcost;
  unsigned int   feature;
```

[↑ Back to docs](mecab_h_docs.md)

### `wcost2`

```
  double                       beta;
  short                        wcost2;
  double                       wcost;
```

[↑ Back to docs](mecab_h_docs.md)

### `what`

```

  virtual const char* what() = 0;

```

[↑ Back to docs](mecab_h_docs.md)

### `when`

```
  unsigned char         isbest;
  unsigned int          sentence_length; /* it is avaialbe only when BOS node */
  float                 alpha;
```

[↑ Back to docs](mecab_h_docs.md)

### `white`

```
  unsigned short        length; /* length of morph */
  unsigned short        rlength; /* real length of morph(include white space before the morph) *...
```

[↑ Back to docs](mecab_h_docs.md)

### `windows`

```
#ifdef _WIN32
#include <windows.h>
#  ifdef DLL_EXPORT
```

[↑ Back to docs](mecab_h_docs.md)


## Y

### `Yet`

```
/*
  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer

```

[↑ Back to docs](mecab_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
