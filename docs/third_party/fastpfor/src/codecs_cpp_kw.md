# Keywords Index: codecs.cpp

**Source:** `third_party/fastpfor/src/codecs.cpp`
**Total Keywords:** 207

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_cpp_docs.md)

### `actually`

```
    default:
      /* You won't actually get here. */
      break;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `added`

```
          }
          cout << "# added '" << myalgos.back().name() << "'" << endl;
        }
```

[↑ Back to docs](codecs_cpp_docs.md)

### `algostats`

```
      factory.allSchemes(); // the default
  vector<algostats> myalgos;
  for (auto &i : tmp) {
```

[↑ Back to docs](codecs_cpp_docs.md)

### `all`

```
    {"crazyclusterdynamic", no_argument, 0, 0},
    {"clusterdynamicsmall", no_argument, 0, 0},
    {"uniformdynamicsmall", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `among`

```
  cout << "the --codecs flag takes as an argument"
          " a comma-separated list of schemes chosen among those:"
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `and`

```
int main(int argc, char **argv) {
  srand(10); // time(NULL));
  bool fulldisplay = true;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_cpp_docs.md)

### `appear`

```
  cout << "(or give NONE instead of a list)" << endl;
  cout << "The --displayhistogram flag must appear before the other flags."
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `applied`

```
          cout << "# generated " << datas.size()
               << " arrays and applied delta coding" << endl;
          cout << "# their size is  " <...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `are`

```
  CODECFactory factory;
  vector<shared_ptr<IntegerCODEC>> tmp =
      factory.allSchemes(); // the default
```

[↑ Back to docs](codecs_cpp_docs.md)

### `argc`

```

int main(int argc, char **argv) {
  srand(10); // time(NULL));
```

[↑ Back to docs](codecs_cpp_docs.md)

### `argument`

```
static struct option long_options[] = {
    {"uniformsparseclassic", no_argument, 0, 0},
    {"displayhistogram", no_argument, 0, 'H'},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `argv`

```

int main(int argc, char **argv) {
  srand(10); // time(NULL));
```

[↑ Back to docs](codecs_cpp_docs.md)

### `arrays`

```
    {"codecs", required_argument, 0, 'c'},
    {"splitlongarrays", no_argument, 0, 'S'},
    {"short", no_argument, 0, 's'},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `auto`

```
  vector<string> all = factory.allNames();
  for (auto i = all.begin(); i != all.end(); ++i) {
    cout << *i;
```

[↑ Back to docs](codecs_cpp_docs.md)


## B

### `back`

```
  for (auto &i : tmp) {
    myalgos.push_back(algostats(i));
    myalgos.push_back(algostats(i, true)); // by default?
```

[↑ Back to docs](codecs_cpp_docs.md)

### `before`

```
  cout << "(or give NONE instead of a list)" << endl;
  cout << "The --displayhistogram flag must appear before the other flags."
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `begin`

```
  vector<string> all = factory.allNames();
  for (auto i = all.begin(); i != all.end(); ++i) {
    cout << *i;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `big`

```
    case 'S':
      cout << "#\n# disabling partition of big arrays. Performance may "
              "suffer.#\n"
```

[↑ Back to docs](codecs_cpp_docs.md)

### `bool`

```
  srand(10); // time(NULL));
  bool fulldisplay = true;
  bool displayhistogram = false;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `break`

```
    if (c == -1)
      break;
    switch (c) {
```

[↑ Back to docs](codecs_cpp_docs.md)


## C

### `CODECFactory`

```
       << endl;
  CODECFactory factory;
  vector<string> all = factory.allNames();
```

[↑ Back to docs](codecs_cpp_docs.md)

### `ClusteredDataGenerator`

```
        vector<vector<uint32_t, cacheallocator>> datas;
        ClusteredDataGenerator clu;
        for (uint32_t k = 0; k < (1U << 5);
```

[↑ Back to docs](codecs_cpp_docs.md)

### `cacheallocator`

```
        const uint32_t N = 4194304 * 16;
        vector<vector<uint32_t, cacheallocator>> datas;
        cout << "# zipfian 1 data generation..." << e...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `can`

```
       << endl;
  cout << "You can get a more concise output by using the --short flag."
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `case`

```
    switch (c) {
    case 'S':
      cout << "#\n# disabling partition of big arrays. Performance may "
```

[↑ Back to docs](codecs_cpp_docs.md)

### `cerr`

```
      } else {
        cerr << "Support for " << parameter << " was not found." << endl;
      }
```

[↑ Back to docs](codecs_cpp_docs.md)

### `char`

```

int main(int argc, char **argv) {
  srand(10); // time(NULL));
```

[↑ Back to docs](codecs_cpp_docs.md)

### `chosen`

```
  cout << "the --codecs flag takes as an argument"
          " a comma-separated list of schemes chosen among those:"
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `clear`

```
    case 'c': {
      myalgos.clear();
      string codecsstr(optarg);
```

[↑ Back to docs](codecs_cpp_docs.md)

### `clu`

```
#ifndef _MSC_VER
#include <getopt.h>
#else
```

[↑ Back to docs](codecs_cpp_docs.md)

### `cluster`

```
    {"uniformdenseclassic", no_argument, 0, 0},
    {"clustersparseclassic", no_argument, 0, 0},
    {"clusterdenseclassic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `clusterdense`

```
    {"clustersparseclassic", no_argument, 0, 0},
    {"clusterdenseclassic", no_argument, 0, 0},
    {"uniformsparse", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `clusterdenseclassic`

```
    {"clustersparseclassic", no_argument, 0, 0},
    {"clusterdenseclassic", no_argument, 0, 0},
    {"uniformsparse", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `clusterdynamic`

```
    {"zipfian2", no_argument, 0, 0},
    {"vclusterdynamic", no_argument, 0, 0},
    {"crazyclusterdynamic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `clusterdynamicpredelta`

```
    {"uniformdynamic", no_argument, 0, 0},
    {"clusterdynamicpredelta", no_argument, 0, 0},
    {"uniformdynamicpredelta", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `clusterdynamicsmall`

```
    {"crazyclusterdynamic", no_argument, 0, 0},
    {"clusterdynamicsmall", no_argument, 0, 0},
    {"uniformdynamicsmall", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `clustered`

```
      } else if (strcmp(parameter, "clusterdynamic") == 0) {
        cout << "# dynamic clustered data generation..." << endl;
        ClusteredDataGe...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `clustersparse`

```
    {"uniformdenseclassic", no_argument, 0, 0},
    {"clustersparseclassic", no_argument, 0, 0},
    {"clusterdenseclassic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `clustersparseclassic`

```
    {"uniformdenseclassic", no_argument, 0, 0},
    {"clustersparseclassic", no_argument, 0, 0},
    {"clusterdenseclassic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](codecs_cpp_docs.md)

### `codecfactory`

```
#include <iomanip>
#include "codecfactory.h"
#include "ztimer.h"
```

[↑ Back to docs](codecs_cpp_docs.md)

### `codecs`

```
    {"sillyuniformdynamic", no_argument, 0, 0},
    {"codecs", required_argument, 0, 'c'},
    {"splitlongarrays", no_argument, 0, 'S'},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `codecslst`

```
      if (codecsstr.compare("NONE") != 0) {
        vector<string> codecslst = split(codecsstr, ",:;");
        for (auto i = codecslst.begin(); i != ...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `codecsstr`

```
      myalgos.clear();
      string codecsstr(optarg);
      if (codecsstr.compare("NONE") != 0) {
```

[↑ Back to docs](codecs_cpp_docs.md)

### `coding`

```
          cout << "# generated " << datas.size()
               << " arrays and applied delta coding" << endl;
          cout << "# their size is  " <...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `comma`

```
  cout << "the --codecs flag takes as an argument"
          " a comma-separated list of schemes chosen among those:"
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `compare`

```
      string codecsstr(optarg);
      if (codecsstr.compare("NONE") != 0) {
        vector<string> codecslst = split(codecsstr, ",:;");
```

[↑ Back to docs](codecs_cpp_docs.md)

### `computeentropy`

```
  bool displayhistogram = false;
  bool computeentropy = false;

```

[↑ Back to docs](codecs_cpp_docs.md)

### `concise`

```
       << endl;
  cout << "You can get a more concise output by using the --short flag."
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `const`

```
      }
      const char *parameter = long_options[option_index].name;
      cout << "# found " << parameter << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `cout`

```
  int c = 0;
  cout << "You must select one of these options:" << endl;
  while (long_options[c].name != 0) {
```

[↑ Back to docs](codecs_cpp_docs.md)

### `cpubenchmark`

```
#include "synthetic.h"
#include "cpubenchmark.h"
#include "stringutil.h"
```

[↑ Back to docs](codecs_cpp_docs.md)

### `crazyclusterdynamic`

```
    {"vclusterdynamic", no_argument, 0, 0},
    {"crazyclusterdynamic", no_argument, 0, 0},
    {"clusterdynamicsmall", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `cstdlib`

```
#include <time.h>
#include <cstdlib>
#include <ctype.h>
```

[↑ Back to docs](codecs_cpp_docs.md)

### `ctype`

```
#include <cstdlib>
#include <ctype.h>
#include <memory>
```

[↑ Back to docs](codecs_cpp_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](codecs_cpp_docs.md)

### `Delta`

```
                             computeentropy, false);
        Delta::process(myalgos, datas, pp);
        summarize(myalgos, "#");
```

[↑ Back to docs](codecs_cpp_docs.md)

### `data`

```
        const uint32_t N = 4194304 * 16;
        vector<vector<uint32_t, cacheallocator>> datas;
        cout << "# zipfian 1 data generation..." << e...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `datas`

```
        const uint32_t N = 4194304 * 16;
        vector<vector<uint32_t, cacheallocator>> datas;
        cout << "# zipfian 1 data generation..." << e...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `default`

```
  vector<shared_ptr<IntegerCODEC>> tmp =
      factory.allSchemes(); // the default
  vector<algostats> myalgos;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `delta`

```
#include "memutil.h"
#include "deltautil.h"

```

[↑ Back to docs](codecs_cpp_docs.md)

### `deltautil`

```
#include "memutil.h"
#include "deltautil.h"

```

[↑ Back to docs](codecs_cpp_docs.md)

### `dense`

```
    {"displayhistogram", no_argument, 0, 'H'},
    {"uniformdenseclassic", no_argument, 0, 0},
    {"clustersparseclassic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `diffs`

```
            datas.push_back(
                diffs(clu.generateClustered((1U << K), 1U << 29), false));
          cout << "# generated " << datas.size...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `disabling`

```
    case 'S':
      cout << "#\n# disabling partition of big arrays. Performance may "
              "suffer.#\n"
```

[↑ Back to docs](codecs_cpp_docs.md)

### `displayhistogram`

```
    {"uniformsparseclassic", no_argument, 0, 0},
    {"displayhistogram", no_argument, 0, 'H'},
    {"uniformdenseclassic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `dynamic`

```
    {"zipfian2", no_argument, 0, 0},
    {"vclusterdynamic", no_argument, 0, 0},
    {"crazyclusterdynamic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)


## E

### `else`

```
#include <getopt.h>
#else
#include "../msvc/getopt.h"
```

[↑ Back to docs](codecs_cpp_docs.md)

### `end`

```
#include "../msvc/getopt.h"
#endif

```

[↑ Back to docs](codecs_cpp_docs.md)

### `endif`

```
#include "../msvc/getopt.h"
#endif

```

[↑ Back to docs](codecs_cpp_docs.md)

### `endl`

```
  int c = 0;
  cout << "You must select one of these options:" << endl;
  while (long_options[c].name != 0) {
```

[↑ Back to docs](codecs_cpp_docs.md)

### `entropy`

```
#include "stringutil.h"
#include "entropy.h"
#include "memutil.h"
```

[↑ Back to docs](codecs_cpp_docs.md)


## F

### `FastPForLib`

```
using namespace std;
using namespace FastPForLib;

```

[↑ Back to docs](codecs_cpp_docs.md)

### `factory`

```
#include <iomanip>
#include "codecfactory.h"
#include "ztimer.h"
```

[↑ Back to docs](codecs_cpp_docs.md)

### `false`

```
  bool fulldisplay = true;
  bool displayhistogram = false;
  bool computeentropy = false;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `flag`

```
  }
  cout << "the --codecs flag takes as an argument"
          " a comma-separated list of schemes chosen among those:"
```

[↑ Back to docs](codecs_cpp_docs.md)

### `flags`

```
  cout << "(or give NONE instead of a list)" << endl;
  cout << "The --displayhistogram flag must appear before the other flags."
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `for`

```
static struct option long_options[] = {
    {"uniformsparseclassic", no_argument, 0, 0},
    {"displayhistogram", no_argument, 0, 'H'},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `found`

```
      const char *parameter = long_options[option_index].name;
      cout << "# found " << parameter << endl;
      if (strcmp(parameter, "zipfian1") ...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `fulldisplay`

```
  srand(10); // time(NULL));
  bool fulldisplay = true;
  bool displayhistogram = false;
```

[↑ Back to docs](codecs_cpp_docs.md)


## G

### `generated`

```
          datas.push_back(clu.generateUniform((1U << 18), 1U << 27));
        cout << "# generated " << datas.size() << " arrays" << endl;
        if ...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `generation`

```
        vector<vector<uint32_t, cacheallocator>> datas;
        cout << "# zipfian 1 data generation..." << endl;
        for (uint32_t k = 0; k < (1U...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `get`

```
#ifndef _MSC_VER
#include <getopt.h>
#else
```

[↑ Back to docs](codecs_cpp_docs.md)

### `getopt`

```
#ifndef _MSC_VER
#include <getopt.h>
#else
```

[↑ Back to docs](codecs_cpp_docs.md)

### `getopt_long`

```
    int option_index = 0;
    c = getopt_long(argc, argv, "Sfec:", long_options, &option_index);
    if (c == -1)
```

[↑ Back to docs](codecs_cpp_docs.md)

### `give`

```
  }
  cout << "(or give NONE instead of a list)" << endl;
  cout << "The --displayhistogram flag must appear before the other flags."
```

[↑ Back to docs](codecs_cpp_docs.md)


## H

### `here`

```
      if (optind < argc) {
        cout << "There are some trailing flags...?" << endl;
        message();
```

[↑ Back to docs](codecs_cpp_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_cpp_docs.md)


## I

### `IntegerCODEC`

```
  CODECFactory factory;
  vector<shared_ptr<IntegerCODEC>> tmp =
      factory.allSchemes(); // the default
```

[↑ Back to docs](codecs_cpp_docs.md)

### `ifndef`

```
 */
#ifndef _MSC_VER
#include <getopt.h>
```

[↑ Back to docs](codecs_cpp_docs.md)

### `include`

```
#ifndef _MSC_VER
#include <getopt.h>
#else
```

[↑ Back to docs](codecs_cpp_docs.md)

### `instead`

```
  }
  cout << "(or give NONE instead of a list)" << endl;
  cout << "The --displayhistogram flag must appear before the other flags."
```

[↑ Back to docs](codecs_cpp_docs.md)

### `int`

```
void message() {
  int c = 0;
  cout << "You must select one of these options:" << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `iomanip`

```
#include <memory>
#include <iomanip>
#include "codecfactory.h"
```

[↑ Back to docs](codecs_cpp_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](codecs_cpp_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_cpp_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](codecs_cpp_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_cpp_docs.md)

### `list`

```
  cout << "the --codecs flag takes as an argument"
          " a comma-separated list of schemes chosen among those:"
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `long_options`

```

static struct option long_options[] = {
    {"uniformsparseclassic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)


## M

### `main`

```

int main(int argc, char **argv) {
  srand(10); // time(NULL));
```

[↑ Back to docs](codecs_cpp_docs.md)

### `may`

```
    case 'S':
      cout << "#\n# disabling partition of big arrays. Performance may "
              "suffer.#\n"
```

[↑ Back to docs](codecs_cpp_docs.md)

### `memory`

```
#include <ctype.h>
#include <memory>
#include <iomanip>
```

[↑ Back to docs](codecs_cpp_docs.md)

### `memutil`

```
#include "entropy.h"
#include "memutil.h"
#include "deltautil.h"
```

[↑ Back to docs](codecs_cpp_docs.md)

### `message`

```

void message() {
  int c = 0;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `more`

```
       << endl;
  cout << "You can get a more concise output by using the --short flag."
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `msvc`

```
#else
#include "../msvc/getopt.h"
#endif
```

[↑ Back to docs](codecs_cpp_docs.md)

### `must`

```
  int c = 0;
  cout << "You must select one of these options:" << endl;
  while (long_options[c].name != 0) {
```

[↑ Back to docs](codecs_cpp_docs.md)

### `myalgos`

```
      factory.allSchemes(); // the default
  vector<algostats> myalgos;
  for (auto &i : tmp) {
```

[↑ Back to docs](codecs_cpp_docs.md)


## N

### `NONE`

```
  }
  cout << "(or give NONE instead of a list)" << endl;
  cout << "The --displayhistogram flag must appear before the other flags."
```

[↑ Back to docs](codecs_cpp_docs.md)

### `NULL`

```
int main(int argc, char **argv) {
  srand(10); // time(NULL));
  bool fulldisplay = true;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `Note`

```
       << endl;
  cout << "Note that the --codecs flag must appear before the other flags."
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `name`

```

using namespace std;
using namespace FastPForLib;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `namespace`

```

using namespace std;
using namespace FastPForLib;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `no_argument`

```
static struct option long_options[] = {
    {"uniformsparseclassic", no_argument, 0, 0},
    {"displayhistogram", no_argument, 0, 'H'},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `not`

```
      } else {
        cerr << "Support for " << parameter << " was not found." << endl;
      }
```

[↑ Back to docs](codecs_cpp_docs.md)


## O

### `one`

```
  int c = 0;
  cout << "You must select one of these options:" << endl;
  while (long_options[c].name != 0) {
```

[↑ Back to docs](codecs_cpp_docs.md)

### `optarg`

```
      myalgos.clear();
      string codecsstr(optarg);
      if (codecsstr.compare("NONE") != 0) {
```

[↑ Back to docs](codecs_cpp_docs.md)

### `optind`

```
    case 0: {
      if (optind < argc) {
        cout << "There are some trailing flags...?" << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `option`

```

static struct option long_options[] = {
    {"uniformsparseclassic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `option_index`

```
  while (1) {
    int option_index = 0;
    c = getopt_long(argc, argv, "Sfec:", long_options, &option_index);
```

[↑ Back to docs](codecs_cpp_docs.md)

### `options`

```

static struct option long_options[] = {
    {"uniformsparseclassic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_cpp_docs.md)

### `original`

```
        for (uint32_t k = 0; k < (1U << 14);
             ++k) // by original paper should be 1U<<19
          datas.push_back(clu.generateUniform((1U...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `other`

```
  cout << "(or give NONE instead of a list)" << endl;
  cout << "The --displayhistogram flag must appear before the other flags."
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `output`

```
       << endl;
  cout << "You can get a more concise output by using the --short flag."
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)


## P

### `Performance`

```
    case 'S':
      cout << "#\n# disabling partition of big arrays. Performance may "
              "suffer.#\n"
```

[↑ Back to docs](codecs_cpp_docs.md)

### `paper`

```
        for (uint32_t k = 0; k < (1U << 14);
             ++k) // by original paper should be 1U<<19
          datas.push_back(clu.generateUniform((1U...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `parameter`

```
      }
      const char *parameter = long_options[option_index].name;
      cout << "# found " << parameter << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `partition`

```
    case 'S':
      cout << "#\n# disabling partition of big arrays. Performance may "
              "suffer.#\n"
```

[↑ Back to docs](codecs_cpp_docs.md)

### `pretty`

```
        for (auto i = codecslst.begin(); i != codecslst.end(); ++i) {
          cout << "# pretty name = " << *i << endl;
          if (i->at(0) == '@...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `process`

```
          splitLongArrays(datas);
        processparameters pp(false, fulldisplay, displayhistogram,
                             computeentropy, fals...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `processparameters`

```
          splitLongArrays(datas);
        processparameters pp(false, fulldisplay, displayhistogram,
                             computeentropy, fals...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `push_back`

```
  for (auto &i : tmp) {
    myalgos.push_back(algostats(i));
    myalgos.push_back(algostats(i, true)); // by default?
```

[↑ Back to docs](codecs_cpp_docs.md)


## R

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](codecs_cpp_docs.md)

### `required_argument`

```
    {"sillyuniformdynamic", no_argument, 0, 0},
    {"codecs", required_argument, 0, 'c'},
    {"splitlongarrays", no_argument, 0, 'S'},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `return`

```
        message();
        return 0;
      }
```

[↑ Back to docs](codecs_cpp_docs.md)


## S

### `SIMD`

```
          cout << "# pretty name = " << *i << endl;
          if (i->at(0) == '@') { // SIMD
            myalgos.push_back(algostats(
```

[↑ Back to docs](codecs_cpp_docs.md)

### `Sfec`

```
    int option_index = 0;
    c = getopt_long(argc, argv, "Sfec:", long_options, &option_index);
    if (c == -1)
```

[↑ Back to docs](codecs_cpp_docs.md)

### `Support`

```
      } else {
        cerr << "Support for " << parameter << " was not found." << endl;
      }
```

[↑ Back to docs](codecs_cpp_docs.md)

### `schemes`

```
  cout << "the --codecs flag takes as an argument"
          " a comma-separated list of schemes chosen among those:"
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `select`

```
  int c = 0;
  cout << "You must select one of these options:" << endl;
  while (long_options[c].name != 0) {
```

[↑ Back to docs](codecs_cpp_docs.md)

### `separated`

```
  cout << "the --codecs flag takes as an argument"
          " a comma-separated list of schemes chosen among those:"
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `shared_ptr`

```
  CODECFactory factory;
  vector<shared_ptr<IntegerCODEC>> tmp =
      factory.allSchemes(); // the default
```

[↑ Back to docs](codecs_cpp_docs.md)

### `short`

```
    {"splitlongarrays", no_argument, 0, 'S'},
    {"short", no_argument, 0, 's'},
    {0, 0, 0, 0}};
```

[↑ Back to docs](codecs_cpp_docs.md)

### `should`

```
        for (uint32_t k = 0; k < (1U << 14);
             ++k) // by original paper should be 1U<<19
          datas.push_back(clu.generateUniform((1U...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `sillyuniformdynamic`

```
    {"uniformdynamicpredelta", no_argument, 0, 0},
    {"sillyuniformdynamic", no_argument, 0, 0},
    {"codecs", required_argument, 0, 'c'},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `size`

```
            myalgos.push_back(algostats(
                factory.getFromName(i->substr(1, i->size() - 1)), true));
          } else {
```

[↑ Back to docs](codecs_cpp_docs.md)

### `size_t`

```
          vector<vector<uint32_t, cacheallocator>> datas;
          for (size_t k = 0; k < static_cast<size_t>(1U << (20 - K)); ++k)
            datas...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `some`

```
      if (optind < argc) {
        cout << "There are some trailing flags...?" << endl;
        message();
```

[↑ Back to docs](codecs_cpp_docs.md)

### `sparse`

```
static struct option long_options[] = {
    {"uniformsparseclassic", no_argument, 0, 0},
    {"displayhistogram", no_argument, 0, 'H'},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `split`

```
    {"codecs", required_argument, 0, 'c'},
    {"splitlongarrays", no_argument, 0, 'S'},
    {"short", no_argument, 0, 's'},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `splitlongarrays`

```
    {"codecs", required_argument, 0, 'c'},
    {"splitlongarrays", no_argument, 0, 'S'},
    {"short", no_argument, 0, 's'},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `srand`

```
int main(int argc, char **argv) {
  srand(10); // time(NULL));
  bool fulldisplay = true;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `static`

```

static struct option long_options[] = {
    {"uniformsparseclassic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `static_cast`

```
          vector<vector<uint32_t, cacheallocator>> datas;
          for (size_t k = 0; k < static_cast<size_t>(1U << (20 - K)); ++k)
            datas...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `std`

```
#include <time.h>
#include <cstdlib>
#include <ctype.h>
```

[↑ Back to docs](codecs_cpp_docs.md)

### `strcmp`

```
  while (long_options[c].name != 0) {
    if ((strcmp(long_options[c].name, "codecs") == 0) ||
        ((strcmp(long_options[c].name, "short") == 0)))
```

[↑ Back to docs](codecs_cpp_docs.md)

### `string`

```

#include <string.h>
#include <time.h>
```

[↑ Back to docs](codecs_cpp_docs.md)

### `stringutil`

```
#include "cpubenchmark.h"
#include "stringutil.h"
#include "entropy.h"
```

[↑ Back to docs](codecs_cpp_docs.md)

### `struct`

```

static struct option long_options[] = {
    {"uniformsparseclassic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `substr`

```
            myalgos.push_back(algostats(
                factory.getFromName(i->substr(1, i->size() - 1)), true));
          } else {
```

[↑ Back to docs](codecs_cpp_docs.md)

### `suffer`

```
      cout << "#\n# disabling partition of big arrays. Performance may "
              "suffer.#\n"
           << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `summarize`

```
        Delta::process(myalgos, datas, pp);
        summarize(myalgos, "#");
        return 0;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `switch`

```
      break;
    switch (c) {
    case 'S':
```

[↑ Back to docs](codecs_cpp_docs.md)

### `synthetic`

```
#include "ztimer.h"
#include "synthetic.h"
#include "cpubenchmark.h"
```

[↑ Back to docs](codecs_cpp_docs.md)


## T

### `The`

```
  cout << "(or give NONE instead of a list)" << endl;
  cout << "The --displayhistogram flag must appear before the other flags."
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `There`

```
      if (optind < argc) {
        cout << "There are some trailing flags...?" << endl;
        message();
```

[↑ Back to docs](codecs_cpp_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](codecs_cpp_docs.md)

### `takes`

```
  }
  cout << "the --codecs flag takes as an argument"
          " a comma-separated list of schemes chosen among those:"
```

[↑ Back to docs](codecs_cpp_docs.md)

### `that`

```
       << endl;
  cout << "Note that the --codecs flag must appear before the other flags."
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](codecs_cpp_docs.md)

### `their`

```
          cout << "# generated " << datas.size() << " arrays" << endl;
          cout << "# their size is  " << (1U << K) << endl;
          const uin...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `these`

```
  int c = 0;
  cout << "You must select one of these options:" << endl;
  while (long_options[c].name != 0) {
```

[↑ Back to docs](codecs_cpp_docs.md)

### `those`

```
  cout << "the --codecs flag takes as an argument"
          " a comma-separated list of schemes chosen among those:"
       << endl;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `time`

```
#include <string.h>
#include <time.h>
#include <cstdlib>
```

[↑ Back to docs](codecs_cpp_docs.md)

### `tmp`

```
  CODECFactory factory;
  vector<shared_ptr<IntegerCODEC>> tmp =
      factory.allSchemes(); // the default
```

[↑ Back to docs](codecs_cpp_docs.md)

### `to_string`

```
                               computeentropy, false);
          Delta::process(myalgos, datas, pp, std::to_string(p));
        }
```

[↑ Back to docs](codecs_cpp_docs.md)

### `trailing`

```
      if (optind < argc) {
        cout << "There are some trailing flags...?" << endl;
        message();
```

[↑ Back to docs](codecs_cpp_docs.md)

### `true`

```
  srand(10); // time(NULL));
  bool fulldisplay = true;
  bool displayhistogram = false;
```

[↑ Back to docs](codecs_cpp_docs.md)


## U

### `UniformDataGenerator`

```
        vector<vector<uint32_t, cacheallocator>> datas;
        UniformDataGenerator clu;
        for (uint32_t k = 0; k < (1U << 5); ++k)
```

[↑ Back to docs](codecs_cpp_docs.md)

### `uint32_t`

```
      if (strcmp(parameter, "zipfian1") == 0) {
        const uint32_t N = 4194304 * 16;
        vector<vector<uint32_t, cacheallocator>> datas;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](codecs_cpp_docs.md)

### `uniform`

```
static struct option long_options[] = {
    {"uniformsparseclassic", no_argument, 0, 0},
    {"displayhistogram", no_argument, 0, 'H'},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `uniformdense`

```
    {"displayhistogram", no_argument, 0, 'H'},
    {"uniformdenseclassic", no_argument, 0, 0},
    {"clustersparseclassic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `uniformdenseclassic`

```
    {"displayhistogram", no_argument, 0, 'H'},
    {"uniformdenseclassic", no_argument, 0, 0},
    {"clustersparseclassic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `uniformdynamic`

```
    {"clusterdynamicsmall", no_argument, 0, 0},
    {"uniformdynamicsmall", no_argument, 0, 0},
    {"clusterdynamic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `uniformdynamicpredelta`

```
    {"clusterdynamicpredelta", no_argument, 0, 0},
    {"uniformdynamicpredelta", no_argument, 0, 0},
    {"sillyuniformdynamic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `uniformdynamicsmall`

```
    {"clusterdynamicsmall", no_argument, 0, 0},
    {"uniformdynamicsmall", no_argument, 0, 0},
    {"clusterdynamic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `uniformsparse`

```
static struct option long_options[] = {
    {"uniformsparseclassic", no_argument, 0, 0},
    {"displayhistogram", no_argument, 0, 'H'},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `uniformsparseclassic`

```
static struct option long_options[] = {
    {"uniformsparseclassic", no_argument, 0, 0},
    {"displayhistogram", no_argument, 0, 'H'},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `using`

```

using namespace std;
using namespace FastPForLib;
```

[↑ Back to docs](codecs_cpp_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_cpp_docs.md)

### `vclusterdynamic`

```
    {"zipfian2", no_argument, 0, 0},
    {"vclusterdynamic", no_argument, 0, 0},
    {"crazyclusterdynamic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `vector`

```
  CODECFactory factory;
  vector<string> all = factory.allNames();
  for (auto i = all.begin(); i != all.end(); ++i) {
```

[↑ Back to docs](codecs_cpp_docs.md)

### `void`

```

void message() {
  int c = 0;
```

[↑ Back to docs](codecs_cpp_docs.md)


## W

### `was`

```
      } else {
        cerr << "Support for " << parameter << " was not found." << endl;
      }
```

[↑ Back to docs](codecs_cpp_docs.md)

### `while`

```
  cout << "You must select one of these options:" << endl;
  while (long_options[c].name != 0) {
    if ((strcmp(long_options[c].name, "codecs") == 0)...
```

[↑ Back to docs](codecs_cpp_docs.md)

### `won`

```
    default:
      /* You won't actually get here. */
      break;
```

[↑ Back to docs](codecs_cpp_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_cpp_docs.md)


## Y

### `You`

```
  int c = 0;
  cout << "You must select one of these options:" << endl;
  while (long_options[c].name != 0) {
```

[↑ Back to docs](codecs_cpp_docs.md)


## Z

### `zipfian`

```
    {"clusterdense", no_argument, 0, 0},
    {"zipfian1", no_argument, 0, 0},
    {"zipfian2", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `zipfian1`

```
    {"clusterdense", no_argument, 0, 0},
    {"zipfian1", no_argument, 0, 0},
    {"zipfian2", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `zipfian2`

```
    {"zipfian1", no_argument, 0, 0},
    {"zipfian2", no_argument, 0, 0},
    {"vclusterdynamic", no_argument, 0, 0},
```

[↑ Back to docs](codecs_cpp_docs.md)

### `ztimer`

```
#include "codecfactory.h"
#include "ztimer.h"
#include "synthetic.h"
```

[↑ Back to docs](codecs_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
