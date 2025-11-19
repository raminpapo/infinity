# Keywords Index: q09.sql

**Source:** `test/data/tpch/q09.sql`
**Total Keywords:** 39

---


## A

### `amount`

```
    o_year,
    sum(amount) as sum_profit
from
```

[↑ Back to docs](q09_sql_docs.md)

### `and`

```
            s_suppkey = l_suppkey
            and ps_suppkey = l_suppkey
            and ps_partkey = l_partkey
```

[↑ Back to docs](q09_sql_docs.md)


## D

### `desc`

```
    nation,
    o_year desc
;
```

[↑ Back to docs](q09_sql_docs.md)


## E

### `extract`

```
            n_name as nation,
            extract('year' from o_orderdate) as o_year,
            l_extendedprice * (1 - l_discount) - ps_supplycost *...
```

[↑ Back to docs](q09_sql_docs.md)


## F

### `from`

```
    sum(amount) as sum_profit
from
    (
```

[↑ Back to docs](q09_sql_docs.md)


## G

### `group`

```
    ) as profit
group by
    nation,
```

[↑ Back to docs](q09_sql_docs.md)


## L

### `l_discount`

```
            extract('year' from o_orderdate) as o_year,
            l_extendedprice * (1 - l_discount) - ps_supplycost * l_quantity as amount
        ...
```

[↑ Back to docs](q09_sql_docs.md)

### `l_extendedprice`

```
            extract('year' from o_orderdate) as o_year,
            l_extendedprice * (1 - l_discount) - ps_supplycost * l_quantity as amount
        ...
```

[↑ Back to docs](q09_sql_docs.md)

### `l_orderkey`

```
            and p_partkey = l_partkey
            and o_orderkey = l_orderkey
            and s_nationkey = n_nationkey
```

[↑ Back to docs](q09_sql_docs.md)

### `l_partkey`

```
            and ps_suppkey = l_suppkey
            and ps_partkey = l_partkey
            and p_partkey = l_partkey
```

[↑ Back to docs](q09_sql_docs.md)

### `l_quantity`

```
            extract('year' from o_orderdate) as o_year,
            l_extendedprice * (1 - l_discount) - ps_supplycost * l_quantity as amount
        ...
```

[↑ Back to docs](q09_sql_docs.md)

### `l_suppkey`

```
        where
            s_suppkey = l_suppkey
            and ps_suppkey = l_suppkey
```

[↑ Back to docs](q09_sql_docs.md)

### `like`

```
            and s_nationkey = n_nationkey
            and p_name like '%pink%'
    ) as profit
```

[↑ Back to docs](q09_sql_docs.md)

### `lineitem`

```
            supplier,
            lineitem,
            partsupp,
```

[↑ Back to docs](q09_sql_docs.md)


## N

### `n_name`

```
        select
            n_name as nation,
            extract('year' from o_orderdate) as o_year,
```

[↑ Back to docs](q09_sql_docs.md)

### `n_nationkey`

```
            and o_orderkey = l_orderkey
            and s_nationkey = n_nationkey
            and p_name like '%pink%'
```

[↑ Back to docs](q09_sql_docs.md)

### `nation`

```
select
    nation,
    o_year,
```

[↑ Back to docs](q09_sql_docs.md)


## O

### `o_orderdate`

```
            n_name as nation,
            extract('year' from o_orderdate) as o_year,
            l_extendedprice * (1 - l_discount) - ps_supplycost *...
```

[↑ Back to docs](q09_sql_docs.md)

### `o_orderkey`

```
            and p_partkey = l_partkey
            and o_orderkey = l_orderkey
            and s_nationkey = n_nationkey
```

[↑ Back to docs](q09_sql_docs.md)

### `o_year`

```
    nation,
    o_year,
    sum(amount) as sum_profit
```

[↑ Back to docs](q09_sql_docs.md)

### `order`

```
            n_name as nation,
            extract('year' from o_orderdate) as o_year,
            l_extendedprice * (1 - l_discount) - ps_supplycost *...
```

[↑ Back to docs](q09_sql_docs.md)

### `orders`

```
            partsupp,
            orders,
            nation
```

[↑ Back to docs](q09_sql_docs.md)


## P

### `p_name`

```
            and s_nationkey = n_nationkey
            and p_name like '%pink%'
    ) as profit
```

[↑ Back to docs](q09_sql_docs.md)

### `p_partkey`

```
            and ps_partkey = l_partkey
            and p_partkey = l_partkey
            and o_orderkey = l_orderkey
```

[↑ Back to docs](q09_sql_docs.md)

### `part`

```
        from
            part,
            supplier,
```

[↑ Back to docs](q09_sql_docs.md)

### `partsupp`

```
            lineitem,
            partsupp,
            orders,
```

[↑ Back to docs](q09_sql_docs.md)

### `pink`

```
            and s_nationkey = n_nationkey
            and p_name like '%pink%'
    ) as profit
```

[↑ Back to docs](q09_sql_docs.md)

### `profit`

```
    o_year,
    sum(amount) as sum_profit
from
```

[↑ Back to docs](q09_sql_docs.md)

### `ps_partkey`

```
            and ps_suppkey = l_suppkey
            and ps_partkey = l_partkey
            and p_partkey = l_partkey
```

[↑ Back to docs](q09_sql_docs.md)

### `ps_suppkey`

```
            s_suppkey = l_suppkey
            and ps_suppkey = l_suppkey
            and ps_partkey = l_partkey
```

[↑ Back to docs](q09_sql_docs.md)

### `ps_supplycost`

```
            extract('year' from o_orderdate) as o_year,
            l_extendedprice * (1 - l_discount) - ps_supplycost * l_quantity as amount
        ...
```

[↑ Back to docs](q09_sql_docs.md)


## S

### `s_nationkey`

```
            and o_orderkey = l_orderkey
            and s_nationkey = n_nationkey
            and p_name like '%pink%'
```

[↑ Back to docs](q09_sql_docs.md)

### `s_suppkey`

```
        where
            s_suppkey = l_suppkey
            and ps_suppkey = l_suppkey
```

[↑ Back to docs](q09_sql_docs.md)

### `select`

```
select
    nation,
```

[↑ Back to docs](q09_sql_docs.md)

### `sum`

```
    o_year,
    sum(amount) as sum_profit
from
```

[↑ Back to docs](q09_sql_docs.md)

### `sum_profit`

```
    o_year,
    sum(amount) as sum_profit
from
```

[↑ Back to docs](q09_sql_docs.md)

### `supplier`

```
            part,
            supplier,
            lineitem,
```

[↑ Back to docs](q09_sql_docs.md)


## W

### `where`

```
            nation
        where
            s_suppkey = l_suppkey
```

[↑ Back to docs](q09_sql_docs.md)


## Y

### `year`

```
    nation,
    o_year,
    sum(amount) as sum_profit
```

[↑ Back to docs](q09_sql_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
