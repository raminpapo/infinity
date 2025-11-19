# Keywords Index: parse_compact_log.py

**Source:** `tools/parse_compact_log.py`
**Total Keywords:** 93

---


## A

### `AddSegmentEntryOp`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `actual_row_count`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `add`

```
    remove_segs = set()
    add_segs = set()
    re_pattern = re.compile(
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `add_segs`

```
    remove_segs = set()
    add_segs = set()
    re_pattern = re.compile(
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `add_segs2`

```
    remove_segs2 = set()
    add_segs2 = set()
    re_pattern = re.compile(r".*AddSegmentEntryOp.*merge_flag: (\d+), encode: (\S+)")
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `already`

```
                raise ValueError(
                    f"Old segment {old_segment} has already been compacted"
                )
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `append`

```
            if "Compact commit: " in line:
                lines.append(line)
    remove_segs = set()
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## B

### `been`

```
                raise ValueError(
                    f"Old segment {old_segment} has already been compacted"
                )
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `begin_ts`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `block_info`

```
    # deprecated segment: 49328 | 49329 | 49330 | 49331 |
    # new segment: segment_id: 49333, column_count: 2, row_count: 12, actual_row_count: 12, ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `break`

```
                    except StopIteration:
                        break
                concat_line = concat_line.replace("\n", " ")
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## C

### `COMPACT`

```
    # line2 example:
    #     [COMPACT]
    # Compact:
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `Compact`

```
def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new se...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `column_count`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `commit`

```
def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new se...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `commit_ts`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `compacted`

```
                raise ValueError(
                    f"Old segment {old_segment} has already been compacted"
                )
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `compile`

```
    add_segs = set()
    re_pattern = re.compile(
        r".*Compact commit: (\w+), new segment: (\d+), old segment: (.*)"
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `concat_line`

```
            elif "[COMPACT]" in line:
                concat_line = line
                for i in range(5):
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `continue`

```
            print("No match")
            continue

```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `count`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## D

### `def`

```

def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new s...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `default_db`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `delta`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `deprecated`

```
    # table name: test_compact2
    # deprecated segment: 49328 | 49329 | 49330 | 49331 |
    # new segment: segment_id: 49333, column_count: 2, row_c...
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## E

### `elif`

```
                lines.append(line)
            elif "[COMPACT]" in line:
                concat_line = line
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `else`

```
                )
            else:
                if old_segment in add_segs2:
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `encode`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `example`

```
def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new se...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `except`

```
                        concat_line += next(f)
                    except StopIteration:
                        break
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## F

### `first_delete_ts`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `for`

```
    with open(log_file, "r") as f:
        for line in f:
            if "Compact commit: " in line:
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## G

### `groups`

```

        grp = m.groups()
        table_name = grp[0]
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `grp`

```

        grp = m.groups()
        table_name = grp[0]
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## H

### `has`

```
                raise ValueError(
                    f"Old segment {old_segment} has already been compacted"
                )
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## I

### `import`

```
import re

```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `info`

```
def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new se...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `int`

```

def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new s...
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## L

### `line`

```
def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new se...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `line2`

```
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: 8142, txn_id: 4281, commit_ts: 8143, merge_flag: 2, encod...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `lines`

```
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new segment: 1492, old segment: 1473 1474 1475 1476
    lines = []
 ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `lines2`

```
    lines = []
    lines2 = []
    with open(log_file, "r") as f:
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `list`

```

def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new s...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `log`

```

def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new s...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `log_file`

```

def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new s...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `log_file1`

```
if __name__ == "__main__":
    log_file1 = "restart_test.log.37"
    remove_segs, add_segs = parse_log1(log_file1)
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `log_file2`

```

    log_file2 = "restart_test.log.38"
    remove_segs2, add_segs2 = parse_log2(log_file2)
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## M

### `map`

```
        new_segment = int(grp[1])
        old_segments = list(map(int, grp[2].split(" ")[:-1]))
        # print(f"Compact {old_segments} -> {new_segme...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `match`

```
    for line in lines:
        m = re_pattern.match(line)
        if not m:
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `max_row_ts`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `merge_flag`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `min_row_ts`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## N

### `name`

```
        grp = m.groups()
        table_name = grp[0]
        new_segment = int(grp[1])
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `new`

```
def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new se...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `new_segment`

```
        table_name = grp[0]
        new_segment = int(grp[1])
        old_segments = list(map(int, grp[2].split(" ")[:-1]))
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `next`

```
                    try:
                        concat_line += next(f)
                    except StopIteration:
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `not`

```
        m = re_pattern.match(line)
        if not m:
            print("No match")
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## O

### `Old`

```
                raise ValueError(
                    f"Old segment {old_segment} has already been compacted"
                )
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `old`

```
def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new se...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `old_segment`

```
        new_segment = int(grp[1])
        old_segments = list(map(int, grp[2].split(" ")[:-1]))
        # print(f"Compact {old_segments} -> {new_segme...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `old_segments`

```
        new_segment = int(grp[1])
        old_segments = list(map(int, grp[2].split(" ")[:-1]))
        # print(f"Compact {old_segments} -> {new_segme...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `open`

```
    lines = []
    with open(log_file, "r") as f:
        for line in f:
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## P

### `parse_log1`

```

def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new s...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `parse_log2`

```

def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts:...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `print`

```
        if not m:
            print("No match")

```

[↑ Back to docs](parse_compact_log_py_docs.md)


## R

### `Read`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `raise`

```
            if old_segment in remove_segs:
                raise ValueError(
                    f"Old segment {old_segment} has already been compacte...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `range`

```
                concat_line = line
                for i in range(5):
                    try:
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `re_pattern`

```
    add_segs = set()
    re_pattern = re.compile(
        r".*Compact commit: (\w+), new segment: (\d+), old segment: (.*)"
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `re_pattern2`

```

    re_pattern2 = re.compile(r".*deprecated segment: ([\d\| ]*).*segment_id: (\d+)")
    for line2 in lines2:
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `remove`

```
                lines.append(line)
    remove_segs = set()
    add_segs = set()
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `remove_segs`

```
                lines.append(line)
    remove_segs = set()
    add_segs = set()
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `remove_segs2`

```
                lines2.append(concat_line)
    remove_segs2 = set()
    add_segs2 = set()
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `replace`

```
                        break
                concat_line = concat_line.replace("\n", " ")
                lines2.append(concat_line)
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `restart_test`

```
if __name__ == "__main__":
    log_file1 = "restart_test.log.37"
    remove_segs, add_segs = parse_log1(log_file1)
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `return`

```
    add_segs.sort()
    return remove_segs, add_segs

```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `row_capacity`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `row_count`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## S

### `StopIteration`

```
                        concat_line += next(f)
                    except StopIteration:
                        break
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `segment`

```
def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new se...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `segment_id`

```
    # deprecated segment: 49328 | 49329 | 49330 | 49331 |
    # new segment: segment_id: 49333, column_count: 2, row_count: 12, actual_row_count: 12, ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `set`

```
                lines.append(line)
    remove_segs = set()
    add_segs = set()
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `sort`

```
    add_segs = list(add_segs)
    remove_segs.sort()
    add_segs.sort()
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `split`

```
        new_segment = int(grp[1])
        old_segments = list(map(int, grp[2].split(" ")[:-1]))
        # print(f"Compact {old_segments} -> {new_segme...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `str`

```

def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new s...
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## T

### `table`

```
        grp = m.groups()
        table_name = grp[0]
        new_segment = int(grp[1])
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `table_name`

```
        grp = m.groups()
        table_name = grp[0]
        new_segment = int(grp[1])
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `test_compact2`

```
def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new se...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `try`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `tuple`

```

def parse_log1(log_file: str) -> tuple[list[int], list[int]]:
    # line example: [12:56:58.986] [815716] [info] Compact commit: test_compact2, new s...
```

[↑ Back to docs](parse_compact_log_py_docs.md)

### `txn_id`

```
def parse_log2(log_file) -> tuple[list[int], list[int]]:
    # line example: [11:08:19.727] [55245] [info] Read delta op: AddSegmentEntryOp begin_ts: ...
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## V

### `ValueError`

```
            if old_segment in remove_segs:
                raise ValueError(
                    f"Old segment {old_segment} has already been compacte...
```

[↑ Back to docs](parse_compact_log_py_docs.md)


## W

### `with`

```
    lines = []
    with open(log_file, "r") as f:
        for line in f:
```

[↑ Back to docs](parse_compact_log_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
