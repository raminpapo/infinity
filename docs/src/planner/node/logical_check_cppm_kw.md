# Keywords Index: logical_check.cppm

**Source:** `src/planner/node/logical_check.cppm`
**Total Keywords:** 51

---


## C

### `CheckStmtType`

```

export std::string ToString(CheckStmtType type);

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `ColumnBinding`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `check_statement`

```
import internal_types;
import check_statement;

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `check_type`

```
                          std::optional<std::string> table_name = std::nullopt)
        : LogicalNode(node_id, LogicalNodeType::kCheck), check_type_(t...
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `check_type_`

```
                          std::optional<std::string> table_name = std::nullopt)
        : LogicalNode(node_id, LogicalNodeType::kCheck), check_type_(t...
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `class`

```

export class LogicalCheck : public LogicalNode {
public:
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `column_binding`

```
import :logical_node_type;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `const`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_check_cppm_docs.md)


## D

### `DataType`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `data_type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](logical_check_cppm_docs.md)


## E

### `explicit`

```
public:
    explicit LogicalCheck(u64 node_id,
                          CheckStmtType type,
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `export`

```
export module infinity_core:logical_check;

```

[↑ Back to docs](logical_check_cppm_docs.md)


## F

### `final`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_check_cppm_docs.md)


## G

### `GetColumnBindings`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `GetOutputNames`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `GetOutputTypes`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_check_cppm_docs.md)


## I

### `i64`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `import`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `infinity`

```
export module infinity_core:logical_check;

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:logical_check;

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `inline`

```

    inline std::string name() final { return "LogicalCheck"; }

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `internal_types`

```
import data_type;
import internal_types;
import check_statement;
```

[↑ Back to docs](logical_check_cppm_docs.md)


## L

### `LogicalCheck`

```

export class LogicalCheck : public LogicalNode {
public:
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `LogicalNode`

```

export class LogicalCheck : public LogicalNode {
public:
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `LogicalNodeType`

```
                          std::optional<std::string> table_name = std::nullopt)
        : LogicalNode(node_id, LogicalNodeType::kCheck), check_type_(t...
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `logical_check`

```
export module infinity_core:logical_check;

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `logical_node`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `logical_node_type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_check_cppm_docs.md)


## M

### `module`

```
export module infinity_core:logical_check;

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `move`

```
                          std::optional<std::string> table_name = std::nullopt)
        : LogicalNode(node_id, LogicalNodeType::kCheck), check_type_(t...
```

[↑ Back to docs](logical_check_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `node_id`

```
public:
    explicit LogicalCheck(u64 node_id,
                          CheckStmtType type,
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `nullopt`

```
                          CheckStmtType type,
                          std::optional<std::string> schema_name = std::nullopt,
                       ...
```

[↑ Back to docs](logical_check_cppm_docs.md)


## O

### `optional`

```
                          CheckStmtType type,
                          std::optional<std::string> schema_name = std::nullopt,
                       ...
```

[↑ Back to docs](logical_check_cppm_docs.md)


## P

### `private`

```

private:
    CheckStmtType check_type_{CheckStmtType::kInvalid};
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `public`

```

export class LogicalCheck : public LogicalNode {
public:
```

[↑ Back to docs](logical_check_cppm_docs.md)


## R

### `return`

```

    inline std::string name() final { return "LogicalCheck"; }

```

[↑ Back to docs](logical_check_cppm_docs.md)


## S

### `schema_name`

```
                          CheckStmtType type,
                          std::optional<std::string> schema_name = std::nullopt,
                       ...
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `schema_name_`

```
                          std::optional<std::string> table_name = std::nullopt)
        : LogicalNode(node_id, LogicalNodeType::kCheck), check_type_(t...
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `shared_ptr`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `std`

```

export std::string ToString(CheckStmtType type);

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `string`

```

export std::string ToString(CheckStmtType type);

```

[↑ Back to docs](logical_check_cppm_docs.md)


## T

### `ToString`

```

export std::string ToString(CheckStmtType type);

```

[↑ Back to docs](logical_check_cppm_docs.md)

### `table_name`

```
                          std::optional<std::string> schema_name = std::nullopt,
                          std::optional<std::string> table_name = std...
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `table_name_`

```
                          std::optional<std::string> table_name = std::nullopt)
        : LogicalNode(node_id, LogicalNodeType::kCheck), check_type_(t...
```

[↑ Back to docs](logical_check_cppm_docs.md)

### `type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_check_cppm_docs.md)


## U

### `u64`

```
public:
    explicit LogicalCheck(u64 node_id,
                          CheckStmtType type,
```

[↑ Back to docs](logical_check_cppm_docs.md)


## V

### `vector`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_check_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
