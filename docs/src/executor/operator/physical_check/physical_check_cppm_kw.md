# Keywords Index: physical_check.cppm

**Source:** `src/executor/operator/physical_check/physical_check.cppm`
**Total Keywords:** 68

---


## B

### `base_expression`

```
import :physical_operator_type;
import :base_expression;
import :logical_show;
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `bool`

```

    bool Execute(QueryContext *query_context, OperatorState *output_state) final;

```

[↑ Back to docs](physical_check_cppm_docs.md)


## C

### `CheckOperatorState`

```
private:
    void ExecuteCheckSystem(QueryContext *query_context, CheckOperatorState *operator_state);

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `CheckStmtType`

```
    explicit PhysicalCheck(u64 id,
                           CheckStmtType type,
                           std::optional<std::string> schema_name,
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `check_statement`

```
import data_type;
import check_statement;

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `check_type`

```
                           std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kCheck, nullptr, nullpt...
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `check_type_`

```
                           std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kCheck, nullptr, nullpt...
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `class`

```

export class PhysicalCheck : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `column_def`

```
import internal_types;
import column_def;
import data_type;
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `const`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_check_cppm_docs.md)


## D

### `DataType`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `data_block`

```
import :variables;
import :data_block;
import :logger;
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `data_type`

```
import column_def;
import data_type;
import check_statement;
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `default`

```

    ~PhysicalCheck() override = default;

```

[↑ Back to docs](physical_check_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *output_state) final;

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `ExecuteCheckSystem`

```
private:
    void ExecuteCheckSystem(QueryContext *query_context, CheckOperatorState *operator_state);

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `ExecuteCheckTable`

```

    void ExecuteCheckTable(QueryContext *query_context, CheckOperatorState *operator_state);

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalCheck(u64 id,
                           CheckStmtType type,
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `export`

```
export module infinity_core:physical_check;

```

[↑ Back to docs](physical_check_cppm_docs.md)


## F

### `final`

```

    bool Execute(QueryContext *query_context, OperatorState *output_state) final;

```

[↑ Back to docs](physical_check_cppm_docs.md)


## G

### `GetOutputNames`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `GetOutputTypes`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_check_cppm_docs.md)


## I

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `infinity`

```
export module infinity_core:physical_check;

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:physical_check;

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `infinity_exception`

```
import :load_meta;
import :infinity_exception;
import :variables;
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `internal_types`

```

import internal_types;
import column_def;
```

[↑ Back to docs](physical_check_cppm_docs.md)


## L

### `LoadMeta`

```
                           std::optional<std::string> table_name,
                           std::shared_ptr<std::vector<LoadMeta>> load_metas)
      ...
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `load_meta`

```
import :logical_show;
import :load_meta;
import :infinity_exception;
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `load_metas`

```
                           std::optional<std::string> table_name,
                           std::shared_ptr<std::vector<LoadMeta>> load_metas)
      ...
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `logger`

```
import :data_block;
import :logger;

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `logical_show`

```
import :base_expression;
import :logical_show;
import :load_meta;
```

[↑ Back to docs](physical_check_cppm_docs.md)


## M

### `module`

```
export module infinity_core:physical_check;

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `move`

```
                           std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kCheck, nullptr, nullpt...
```

[↑ Back to docs](physical_check_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `nullptr`

```
                           std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kCheck, nullptr, nullpt...
```

[↑ Back to docs](physical_check_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *output_state) final;

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `optional`

```
                           CheckStmtType type,
                           std::optional<std::string> schema_name,
                           std::opti...
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `output_names_`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `output_state`

```

    bool Execute(QueryContext *query_context, OperatorState *output_state) final;

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `output_types_`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `override`

```

    ~PhysicalCheck() override = default;

```

[↑ Back to docs](physical_check_cppm_docs.md)


## P

### `PhysicalCheck`

```

export class PhysicalCheck : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalCheck : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `PhysicalOperatorType`

```
                           std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kCheck, nullptr, nullpt...
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `physical_check`

```
export module infinity_core:physical_check;

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :base_expression;
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `private`

```

private:
    void ExecuteCheckSystem(QueryContext *query_context, CheckOperatorState *operator_state);
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `public`

```

export class PhysicalCheck : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_check_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_check_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_check_cppm_docs.md)


## R

### `return`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_check_cppm_docs.md)


## S

### `schema_name`

```
                           CheckStmtType type,
                           std::optional<std::string> schema_name,
                           std::opti...
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `schema_name_`

```
                           std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kCheck, nullptr, nullpt...
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `shared_ptr`

```
                           std::optional<std::string> table_name,
                           std::shared_ptr<std::vector<LoadMeta>> load_metas)
      ...
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `std`

```
                           CheckStmtType type,
                           std::optional<std::string> schema_name,
                           std::opti...
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `string`

```
                           CheckStmtType type,
                           std::optional<std::string> schema_name,
                           std::opti...
```

[↑ Back to docs](physical_check_cppm_docs.md)


## T

### `table_name`

```
                           std::optional<std::string> schema_name,
                           std::optional<std::string> table_name,
                 ...
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `table_name_`

```
        : PhysicalOperator(PhysicalOperatorType::kCheck, nullptr, nullptr, id, load_metas), check_type_(type), schema_name_(std::move(schema_name)),
 ...
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;
import :base_expression;
```

[↑ Back to docs](physical_check_cppm_docs.md)


## U

### `u64`

```
public:
    explicit PhysicalCheck(u64 id,
                           CheckStmtType type,
```

[↑ Back to docs](physical_check_cppm_docs.md)


## V

### `variables`

```
import :infinity_exception;
import :variables;
import :data_block;
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `vector`

```
                           std::optional<std::string> table_name,
                           std::shared_ptr<std::vector<LoadMeta>> load_metas)
      ...
```

[↑ Back to docs](physical_check_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_check_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
