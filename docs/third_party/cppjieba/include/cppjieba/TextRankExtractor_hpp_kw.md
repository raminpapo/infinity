# Keywords Index: TextRankExtractor.hpp

**Source:** `third_party/cppjieba/include/cppjieba/TextRankExtractor.hpp`
**Total Keywords:** 111

---


## A

### `assert`

```
      }
      assert(stopWords_.size());
    }
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## B

### `begin`

```

        for(Graph::iterator edges=graph.begin();edges!=graph.end();++edges){
          // edges->first start节点；edge->first end节点；edge->second 权重
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `bool`

```

    static bool Compare(const Word &x,const Word &y){
      return x.weight > y.weight;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## C

### `CPPJIEBA_TEXTRANK_EXTRACTOR_H`

```
#ifndef CPPJIEBA_TEXTRANK_EXTRACTOR_H
#define CPPJIEBA_TEXTRANK_EXTRACTOR_H
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `Compare`

```
      topN = min(topN, keywords.size());
      partial_sort(keywords.begin(), keywords.begin() + topN, keywords.end(), Compare);
      keywords.resize...
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `Cut`

```
      vector<string> words;
      segment_.Cut(sentence, words);

```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `c_str`

```
    void LoadStopWordDict(const string& filePath) {
      ifstream ifs(filePath.c_str());
      XCHECK(ifs.is_open()) << "open " << filePath << " fail...
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `class`

```

  class TextRankExtractor {
  public:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `clear`

```
      
      keywords.clear();
      keywords.reserve(wordmap.size());
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `cmath`

```

#include <cmath>
#include "Jieba.hpp"
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `const`

```
  public: 
  TextRankExtractor(const string& dictPath, 
        const string& hmmFilePath, 
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `continue`

```
        if (IsSingleWord(words[i]) || stopWords_.find(words[i]) != stopWords_.end()) {
          continue;
        }
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `cppjieba`

```

namespace cppjieba {
  using namespace limonp;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## D

### `DictTrie`

```
  }
  TextRankExtractor(const DictTrie* dictTrie, 
        const HMMModel* model,
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `define`

```
#ifndef CPPJIEBA_TEXTRANK_EXTRACTOR_H
#define CPPJIEBA_TEXTRANK_EXTRACTOR_H

```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `double`

```
  public:
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
  private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## E

### `ERROR`

```
      if (offset != sentence.size()) {
        XLOG(ERROR) << "words illegal";
        return;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `Edges`

```

      typedef std::map<Node,double> Edges;
      typedef std::map<Node,Edges> Graph;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `Extract`

```

  class TextRankExtractor {
  public:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `edge`

```

        for(Graph::iterator edges=graph.begin();edges!=graph.end();++edges){
          // edges->first start节点；edge->first end节点；edge->second 权重
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `edges`

```

        for(Graph::iterator edges=graph.begin();edges!=graph.end();++edges){
          // edges->first start节点；edge->first end节点；edge->second 权重
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `end`

```

      void addEdge(Node start,Node end,double weight){
        Edges temp;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## F

### `failed`

```
      ifstream ifs(filePath.c_str());
      XCHECK(ifs.is_open()) << "open " << filePath << " failed";
      string line ;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `find`

```
        offset += words[i].size();
        if (IsSingleWord(words[i]) || stopWords_.find(words[i]) != stopWords_.end()) {
          continue;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `first`

```
        for(Graph::iterator edges=graph.begin();edges!=graph.end();++edges){
          // edges->first start节点；edge->first end节点；edge->second 权重
     ...
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `for`

```

        for(Graph::iterator edges=graph.begin();edges!=graph.end();++edges){
          // edges->first start节点；edge->first end节点；edge->second 权重
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## G

### `GetDictTrie`

```
  }
    TextRankExtractor(const Jieba& jieba, const string& stopWordPath) : segment_(jieba.GetDictTrie(), jieba.GetHMMModel()) {
        LoadStopWordD...
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `GetHMMModel`

```
  }
    TextRankExtractor(const Jieba& jieba, const string& stopWordPath) : segment_(jieba.GetDictTrie(), jieba.GetHMMModel()) {
        LoadStopWordD...
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `Graph`

```
  
    class WordGraph{
    private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `getline`

```
      string line ;
      while (getline(ifs, line)) {
        stopWords_.insert(line);
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `graph`

```
      double d;
      Graph graph;
      NodeSet nodeSet;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## H

### `HMMModel`

```
  TextRankExtractor(const DictTrie* dictTrie, 
        const HMMModel* model,
        const string& stopWordPath) 
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `hpp`

```
#include <cmath>
#include "Jieba.hpp"

```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## I

### `IsSingleWord`

```
        offset += words[i].size();
        if (IsSingleWord(words[i]) || stopWords_.find(words[i]) != stopWords_.end()) {
          continue;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `ifndef`

```
#ifndef CPPJIEBA_TEXTRANK_EXTRACTOR_H
#define CPPJIEBA_TEXTRANK_EXTRACTOR_H
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `ifs`

```
    void LoadStopWordDict(const string& filePath) {
      ifstream ifs(filePath.c_str());
      XCHECK(ifs.is_open()) << "open " << filePath << " fail...
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `ifstream`

```
    void LoadStopWordDict(const string& filePath) {
      ifstream ifs(filePath.c_str());
      XCHECK(ifs.is_open()) << "open " << filePath << " fail...
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `illegal`

```
      if (offset != sentence.size()) {
        XLOG(ERROR) << "words illegal";
        return;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `in_d`

```
      WordGraph(): d(0.85) {};
      WordGraph(double in_d): d(in_d) {};

```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `include`

```

#include <cmath>
#include "Jieba.hpp"
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `inline`

```
  
  inline ostream& operator << (ostream& os, const TextRankExtractor::Word& word) {
    return os << "{\"word\": \"" << word.word << "\", \"offset\"...
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `insert`

```
        Edges::iterator gotEdges;
        nodeSet.insert(start);
        nodeSet.insert(end);
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `is_open`

```
      ifstream ifs(filePath.c_str());
      XCHECK(ifs.is_open()) << "open " << filePath << " failed";
      string line ;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `iterator`

```
        Edges temp;
        Edges::iterator gotEdges;
        nodeSet.insert(start);
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `itr`

```
      keywords.reserve(wordmap.size());
      for (WordMap::iterator itr = wordmap.begin(); itr != wordmap.end(); ++itr) {
        keywords.push_back(...
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## J

### `Jieba`

```
#include <cmath>
#include "Jieba.hpp"

```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `jieba`

```

namespace cppjieba {
  using namespace limonp;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## K

### `keywords`

```

    void Extract(const string& sentence, vector<string>& keywords, size_t topN) const {
      vector<Word> topWords;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## L

### `LoadStopWordDict`

```
    : segment_(dictPath, hmmFilePath, userDict) {
    LoadStopWordDict(stopWordPath);
  }
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `limonp`

```
namespace cppjieba {
  using namespace limonp;
  using namespace std;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `line`

```
      XCHECK(ifs.is_open()) << "open " << filePath << " failed";
      string line ;
      while (getline(ifs, line)) {
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## M

### `MixSegment`

```

    MixSegment segment_;
    unordered_set<string> stopWords_;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `map`

```
  private:
    typedef std::map<string,Word> WordMap;
  
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `max_rank`

```
        WordMap outSum;
        Score wsdef, min_rank, max_rank;

```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `min`

```
        WordMap outSum;
        Score wsdef, min_rank, max_rank;

```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `min_rank`

```
        WordMap outSum;
        Score wsdef, min_rank, max_rank;

```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `model`

```
  TextRankExtractor(const DictTrie* dictTrie, 
        const HMMModel* model,
        const string& stopWordPath) 
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## N

### `Node`

```
      typedef double Score;
      typedef string Node;
      typedef std::set<Node> NodeSet;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `NodeSet`

```
      typedef string Node;
      typedef std::set<Node> NodeSet;

```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `namespace`

```

namespace cppjieba {
  using namespace limonp;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `node`

```
      Graph graph;
      NodeSet nodeSet;
    public:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## O

### `offset`

```
  public:
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
  private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `offsets`

```
  public:
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
  private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `open`

```
      ifstream ifs(filePath.c_str());
      XCHECK(ifs.is_open()) << "open " << filePath << " failed";
      string line ;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `operator`

```
  
  inline ostream& operator << (ostream& os, const TextRankExtractor::Word& word) {
    return os << "{\"word\": \"" << word.word << "\", \"offset\"...
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `ostream`

```
  
  inline ostream& operator << (ostream& os, const TextRankExtractor::Word& word) {
    return os << "{\"word\": \"" << word.word << "\", \"offset\"...
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## P

### `pair`

```

    void Extract(const string& sentence, vector<pair<string, double> >& keywords, size_t topN) const {
      vector<Word> topWords;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `partial_sort`

```
      topN = min(topN, keywords.size());
      partial_sort(keywords.begin(), keywords.begin() + topN, keywords.end(), Compare);
      keywords.resize...
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `private`

```
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
  private:
    typedef std::map<string,Word> Word...
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `public`

```
  class TextRankExtractor {
  public:
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `push_back`

```
      for (size_t i = 0; i < topWords.size(); i++) {
        keywords.push_back(topWords[i].word);
      }
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## R

### `rank`

```

      void rank(WordMap &ws,size_t rankTime=10){
        WordMap outSum;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `reserve`

```
      keywords.clear();
      keywords.reserve(wordmap.size());
      for (WordMap::iterator itr = wordmap.begin(); itr != wordmap.end(); ++itr) {
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `resize`

```
      partial_sort(keywords.begin(), keywords.begin() + topN, keywords.end(), Compare);
      keywords.resize(topN);
    }
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `return`

```
        if( graph.size() == 0)
          return;

```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## S

### `Score`

```
    private:
      typedef double Score;
      typedef string Node;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `second`

```
        for(Graph::iterator edges=graph.begin();edges!=graph.end();++edges){
          // edges->first start节点；edge->first end节点；edge->second 权重
     ...
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `segment_`

```
        const string& userDict = "") 
    : segment_(dictPath, hmmFilePath, userDict) {
    LoadStopWordDict(stopWordPath);
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `sentence`

```

    void Extract(const string& sentence, vector<string>& keywords, size_t topN) const {
      vector<Word> topWords;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `set`

```
  public:
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
  private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `size`

```
  public:
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
  private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `size_t`

```
  public:
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
  private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `skip`

```
        }
        for(size_t j=i+1,skip=0;j<i+span+skip && j<words.size();j++){
          if (IsSingleWord(words[j]) || stopWords_.find(words[j]) != s...
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `sort`

```
        }
        //sort(nodeSet.begin(),nodeSet.end()); 是否需要排序?
        for( size_t i=0; i<rankTime; i++ ){
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `span`

```

    void Extract(const string& sentence, vector<Word>& keywords, size_t topN, size_t span=5,size_t rankTime=10) const {
      vector<string> words;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `start`

```

      void addEdge(Node start,Node end,double weight){
        Edges temp;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `static`

```

    static bool Compare(const Word &x,const Word &y){
      return x.weight > y.weight;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `std`

```
  using namespace limonp;
  using namespace std;

```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `string`

```
  public:
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
  private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `struct`

```
  public:
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
  private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## T

### `TextRankExtractor`

```

  class TextRankExtractor {
  public:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `temp`

```
      void addEdge(Node start,Node end,double weight){
        Edges temp;
        Edges::iterator gotEdges;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `typedef`

```
  public:
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
  private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## U

### `unordered_map`

```
      typedef std::map<Node,Edges> Graph;
      //typedef std::unordered_map<Node,double> Edges;
      //typedef std::unordered_map<Node,Edges> Graph;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `unordered_set`

```
    MixSegment segment_;
    unordered_set<string> stopWords_;
  }; // class TextRankExtractor
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `using`

```
namespace cppjieba {
  using namespace limonp;
  using namespace std;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## V

### `vector`

```
  public:
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
  private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `void`

```

      void addEdge(Node start,Node end,double weight){
        Edges temp;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## W

### `Word`

```
  public:
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
  private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `WordGraph`

```
  
    class WordGraph{
    private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `WordMap`

```
  private:
    typedef std::map<string,Word> WordMap;
  
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `weight`

```
  public:
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
  private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `while`

```
      string line ;
      while (getline(ifs, line)) {
        stopWords_.insert(line);
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `word`

```
  public:
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
  private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `wordmap`

```
      TextRankExtractor::WordGraph graph;
      WordMap wordmap;
      size_t offset = 0;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `words`

```

    void Extract(const string& sentence, vector<string>& keywords, size_t topN) const {
      vector<Word> topWords;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `wsdef`

```
        WordMap outSum;
        Score wsdef, min_rank, max_rank;

```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## X

### `XCHECK`

```
      ifstream ifs(filePath.c_str());
      XCHECK(ifs.is_open()) << "open " << filePath << " failed";
      string line ;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)

### `XLOG`

```
      if (offset != sentence.size()) {
        XLOG(ERROR) << "words illegal";
        return;
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


## _

### `_Word`

```
  public:
    typedef struct _Word {string word;vector<size_t> offsets;double weight;}    Word; // struct Word
  private:
```

[↑ Back to docs](TextRankExtractor_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
