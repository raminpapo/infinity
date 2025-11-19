# Keywords Index: pre-commit

**Source:** `.hooks/pre-commit`
**Total Keywords:** 38

---


## A

### `Apply`

```
    for f in files:
        print("Apply code style to: " + str(f))
        subprocess.check_output(['clang-format-20', '-i', f])
```

[↑ Back to docs](pre-commit_docs.md)

### `add`

```
        subprocess.check_output(['clang-format-20', '-i', f])
        subprocess.check_output(['git', 'add', f])

```

[↑ Back to docs](pre-commit_docs.md)

### `apply_code_style`

```
                                    '--name-only', 'HEAD']).split()
def apply_code_style():
    files = filter(lambda x: x.find(b'third_party') == -1,...
```

[↑ Back to docs](pre-commit_docs.md)


## B

### `bin`

```
#!/usr/bin/env python3

```

[↑ Back to docs](pre-commit_docs.md)


## C

### `cached`

```
def get_files():
    return subprocess.check_output(['git', 'diff-index', '--cached',
                                    '--name-only', 'HEAD']).spli...
```

[↑ Back to docs](pre-commit_docs.md)

### `check_output`

```
def get_files():
    return subprocess.check_output(['git', 'diff-index', '--cached',
                                    '--name-only', 'HEAD']).spli...
```

[↑ Back to docs](pre-commit_docs.md)

### `clang`

```
        print("Apply code style to: " + str(f))
        subprocess.check_output(['clang-format-20', '-i', f])
        subprocess.check_output(['git', ...
```

[↑ Back to docs](pre-commit_docs.md)

### `code`

```
                                    '--name-only', 'HEAD']).split()
def apply_code_style():
    files = filter(lambda x: x.find(b'third_party') == -1,...
```

[↑ Back to docs](pre-commit_docs.md)

### `cpp`

```
                             x.endswith(b'.hpp') or
                             x.endswith(b'.cpp') or
                             x.endswith(b'.cpp...
```

[↑ Back to docs](pre-commit_docs.md)

### `cppm`

```
                             x.endswith(b'.cpp') or
                             x.endswith(b'.cppm'),files)
    for f in files:
```

[↑ Back to docs](pre-commit_docs.md)


## D

### `def`

```

def get_files():
    return subprocess.check_output(['git', 'diff-index', '--cached',
```

[↑ Back to docs](pre-commit_docs.md)

### `diff`

```
def get_files():
    return subprocess.check_output(['git', 'diff-index', '--cached',
                                    '--name-only', 'HEAD']).spli...
```

[↑ Back to docs](pre-commit_docs.md)


## E

### `endswith`

```

    files = filter(lambda x: x.endswith(b'.c') or
                             x.endswith(b'.h') or
```

[↑ Back to docs](pre-commit_docs.md)

### `env`

```
#!/usr/bin/env python3

```

[↑ Back to docs](pre-commit_docs.md)


## F

### `files`

```

def get_files():
    return subprocess.check_output(['git', 'diff-index', '--cached',
```

[↑ Back to docs](pre-commit_docs.md)

### `filter`

```
def apply_code_style():
    files = filter(lambda x: x.find(b'third_party') == -1, get_files())

```

[↑ Back to docs](pre-commit_docs.md)

### `find`

```
def apply_code_style():
    files = filter(lambda x: x.find(b'third_party') == -1, get_files())

```

[↑ Back to docs](pre-commit_docs.md)

### `for`

```
                             x.endswith(b'.cppm'),files)
    for f in files:
        print("Apply code style to: " + str(f))
```

[↑ Back to docs](pre-commit_docs.md)

### `format`

```
        print("Apply code style to: " + str(f))
        subprocess.check_output(['clang-format-20', '-i', f])
        subprocess.check_output(['git', ...
```

[↑ Back to docs](pre-commit_docs.md)


## G

### `get_files`

```

def get_files():
    return subprocess.check_output(['git', 'diff-index', '--cached',
```

[↑ Back to docs](pre-commit_docs.md)

### `git`

```
def get_files():
    return subprocess.check_output(['git', 'diff-index', '--cached',
                                    '--name-only', 'HEAD']).spli...
```

[↑ Back to docs](pre-commit_docs.md)


## H

### `HEAD`

```
    return subprocess.check_output(['git', 'diff-index', '--cached',
                                    '--name-only', 'HEAD']).split()
def apply_cod...
```

[↑ Back to docs](pre-commit_docs.md)

### `hpp`

```
                             x.endswith(b'.h') or
                             x.endswith(b'.hpp') or
                             x.endswith(b'.cpp')...
```

[↑ Back to docs](pre-commit_docs.md)


## I

### `import`

```

import subprocess

```

[↑ Back to docs](pre-commit_docs.md)

### `index`

```
def get_files():
    return subprocess.check_output(['git', 'diff-index', '--cached',
                                    '--name-only', 'HEAD']).spli...
```

[↑ Back to docs](pre-commit_docs.md)


## L

### `lambda`

```
def apply_code_style():
    files = filter(lambda x: x.find(b'third_party') == -1, get_files())

```

[↑ Back to docs](pre-commit_docs.md)


## M

### `main`

```

def main():
    apply_code_style()
```

[↑ Back to docs](pre-commit_docs.md)


## N

### `name`

```
    return subprocess.check_output(['git', 'diff-index', '--cached',
                                    '--name-only', 'HEAD']).split()
def apply_cod...
```

[↑ Back to docs](pre-commit_docs.md)


## O

### `only`

```
    return subprocess.check_output(['git', 'diff-index', '--cached',
                                    '--name-only', 'HEAD']).split()
def apply_cod...
```

[↑ Back to docs](pre-commit_docs.md)


## P

### `print`

```
    for f in files:
        print("Apply code style to: " + str(f))
        subprocess.check_output(['clang-format-20', '-i', f])
```

[↑ Back to docs](pre-commit_docs.md)

### `python3`

```
#!/usr/bin/env python3

```

[↑ Back to docs](pre-commit_docs.md)


## R

### `return`

```
def get_files():
    return subprocess.check_output(['git', 'diff-index', '--cached',
                                    '--name-only', 'HEAD']).spli...
```

[↑ Back to docs](pre-commit_docs.md)


## S

### `split`

```
    return subprocess.check_output(['git', 'diff-index', '--cached',
                                    '--name-only', 'HEAD']).split()
def apply_cod...
```

[↑ Back to docs](pre-commit_docs.md)

### `str`

```
    for f in files:
        print("Apply code style to: " + str(f))
        subprocess.check_output(['clang-format-20', '-i', f])
```

[↑ Back to docs](pre-commit_docs.md)

### `style`

```
                                    '--name-only', 'HEAD']).split()
def apply_code_style():
    files = filter(lambda x: x.find(b'third_party') == -1,...
```

[↑ Back to docs](pre-commit_docs.md)

### `subprocess`

```

import subprocess

```

[↑ Back to docs](pre-commit_docs.md)


## T

### `third_party`

```
def apply_code_style():
    files = filter(lambda x: x.find(b'third_party') == -1, get_files())

```

[↑ Back to docs](pre-commit_docs.md)


## U

### `usr`

```
#!/usr/bin/env python3

```

[↑ Back to docs](pre-commit_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
