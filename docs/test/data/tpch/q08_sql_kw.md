# Keywords Index: q08.sql

**Source:** `test/data/tpch/q08.sql`
**Total Keywords:** 51

---


## A

### `AMERICA`

```
            and n1.n_regionkey = r_regionkey
            and r_name = 'AMERICA'
            and s_nationkey = n2.n_nationkey
```

[↑ Back to docs](q08_sql_docs.md)

### `ARGENTINA`

```
    (sum(case
             when nation = 'ARGENTINA' then volume
             else 0
```

[↑ Back to docs](q08_sql_docs.md)

### `all_nations`

```
            and p_type = 'ECONOMY BURNISHED TIN'
    ) as all_nations
group by
```

[↑ Back to docs](q08_sql_docs.md)

### `and`

```
            p_partkey = l_partkey
            and s_suppkey = l_suppkey
            and l_orderkey = o_orderkey
```

[↑ Back to docs](q08_sql_docs.md)


## B

### `BURNISHED`

```
            and o_orderdate between date '1995-01-01' and date '1996-12-31'
            and p_type = 'ECONOMY BURNISHED TIN'
    ) as all_nations
```

[↑ Back to docs](q08_sql_docs.md)

### `between`

```
            and s_nationkey = n2.n_nationkey
            and o_orderdate between date '1995-01-01' and date '1996-12-31'
            and p_type = 'ECO...
```

[↑ Back to docs](q08_sql_docs.md)


## C

### `c_custkey`

```
            and l_orderkey = o_orderkey
            and o_custkey = c_custkey
            and c_nationkey = n1.n_nationkey
```

[↑ Back to docs](q08_sql_docs.md)

### `c_nationkey`

```
            and o_custkey = c_custkey
            and c_nationkey = n1.n_nationkey
            and n1.n_regionkey = r_regionkey
```

[↑ Back to docs](q08_sql_docs.md)

### `case`

```
    o_year,
    (sum(case
             when nation = 'ARGENTINA' then volume
```

[↑ Back to docs](q08_sql_docs.md)

### `customer`

```
            orders,
            customer,
            nation n1,
```

[↑ Back to docs](q08_sql_docs.md)


## D

### `date`

```
        select
            extract('year' from o_orderdate) as o_year,
            l_extendedprice * (1 - l_discount) as volume,
```

[↑ Back to docs](q08_sql_docs.md)


## E

### `ECONOMY`

```
            and o_orderdate between date '1995-01-01' and date '1996-12-31'
            and p_type = 'ECONOMY BURNISHED TIN'
    ) as all_nations
```

[↑ Back to docs](q08_sql_docs.md)

### `else`

```
             when nation = 'ARGENTINA' then volume
             else 0
        end) / sum(volume)) as mkt_share
```

[↑ Back to docs](q08_sql_docs.md)

### `end`

```
             else 0
        end) / sum(volume)) as mkt_share
from
```

[↑ Back to docs](q08_sql_docs.md)

### `extract`

```
        select
            extract('year' from o_orderdate) as o_year,
            l_extendedprice * (1 - l_discount) as volume,
```

[↑ Back to docs](q08_sql_docs.md)


## F

### `from`

```
        end) / sum(volume)) as mkt_share
from
    (
```

[↑ Back to docs](q08_sql_docs.md)


## G

### `group`

```
    ) as all_nations
group by
    o_year
```

[↑ Back to docs](q08_sql_docs.md)


## L

### `l_discount`

```
            extract('year' from o_orderdate) as o_year,
            l_extendedprice * (1 - l_discount) as volume,
            n2.n_name as nation
```

[↑ Back to docs](q08_sql_docs.md)

### `l_extendedprice`

```
            extract('year' from o_orderdate) as o_year,
            l_extendedprice * (1 - l_discount) as volume,
            n2.n_name as nation
```

[↑ Back to docs](q08_sql_docs.md)

### `l_orderkey`

```
            and s_suppkey = l_suppkey
            and l_orderkey = o_orderkey
            and o_custkey = c_custkey
```

[↑ Back to docs](q08_sql_docs.md)

### `l_partkey`

```
        where
            p_partkey = l_partkey
            and s_suppkey = l_suppkey
```

[↑ Back to docs](q08_sql_docs.md)

### `l_suppkey`

```
            p_partkey = l_partkey
            and s_suppkey = l_suppkey
            and l_orderkey = o_orderkey
```

[↑ Back to docs](q08_sql_docs.md)

### `lineitem`

```
            supplier,
            lineitem,
            orders,
```

[↑ Back to docs](q08_sql_docs.md)


## M

### `mkt_share`

```
             else 0
        end) / sum(volume)) as mkt_share
from
```

[↑ Back to docs](q08_sql_docs.md)


## N

### `n_name`

```
            l_extendedprice * (1 - l_discount) as volume,
            n2.n_name as nation
        from
```

[↑ Back to docs](q08_sql_docs.md)

### `n_nationkey`

```
            and o_custkey = c_custkey
            and c_nationkey = n1.n_nationkey
            and n1.n_regionkey = r_regionkey
```

[↑ Back to docs](q08_sql_docs.md)

### `n_regionkey`

```
            and c_nationkey = n1.n_nationkey
            and n1.n_regionkey = r_regionkey
            and r_name = 'AMERICA'
```

[↑ Back to docs](q08_sql_docs.md)

### `nation`

```
    (sum(case
             when nation = 'ARGENTINA' then volume
             else 0
```

[↑ Back to docs](q08_sql_docs.md)


## O

### `o_custkey`

```
            and l_orderkey = o_orderkey
            and o_custkey = c_custkey
            and c_nationkey = n1.n_nationkey
```

[↑ Back to docs](q08_sql_docs.md)

### `o_orderdate`

```
        select
            extract('year' from o_orderdate) as o_year,
            l_extendedprice * (1 - l_discount) as volume,
```

[↑ Back to docs](q08_sql_docs.md)

### `o_orderkey`

```
            and s_suppkey = l_suppkey
            and l_orderkey = o_orderkey
            and o_custkey = c_custkey
```

[↑ Back to docs](q08_sql_docs.md)

### `o_year`

```
select
    o_year,
    (sum(case
```

[↑ Back to docs](q08_sql_docs.md)

### `order`

```
        select
            extract('year' from o_orderdate) as o_year,
            l_extendedprice * (1 - l_discount) as volume,
```

[↑ Back to docs](q08_sql_docs.md)

### `orders`

```
            lineitem,
            orders,
            customer,
```

[↑ Back to docs](q08_sql_docs.md)


## P

### `p_partkey`

```
        where
            p_partkey = l_partkey
            and s_suppkey = l_suppkey
```

[↑ Back to docs](q08_sql_docs.md)

### `p_type`

```
            and o_orderdate between date '1995-01-01' and date '1996-12-31'
            and p_type = 'ECONOMY BURNISHED TIN'
    ) as all_nations
```

[↑ Back to docs](q08_sql_docs.md)

### `part`

```
        from
            part,
            supplier,
```

[↑ Back to docs](q08_sql_docs.md)


## R

### `r_name`

```
            and n1.n_regionkey = r_regionkey
            and r_name = 'AMERICA'
            and s_nationkey = n2.n_nationkey
```

[↑ Back to docs](q08_sql_docs.md)

### `r_regionkey`

```
            and c_nationkey = n1.n_nationkey
            and n1.n_regionkey = r_regionkey
            and r_name = 'AMERICA'
```

[↑ Back to docs](q08_sql_docs.md)

### `region`

```
            nation n2,
            region
        where
```

[↑ Back to docs](q08_sql_docs.md)


## S

### `s_nationkey`

```
            and r_name = 'AMERICA'
            and s_nationkey = n2.n_nationkey
            and o_orderdate between date '1995-01-01' and date '1996-1...
```

[↑ Back to docs](q08_sql_docs.md)

### `s_suppkey`

```
            p_partkey = l_partkey
            and s_suppkey = l_suppkey
            and l_orderkey = o_orderkey
```

[↑ Back to docs](q08_sql_docs.md)

### `select`

```
select
    o_year,
```

[↑ Back to docs](q08_sql_docs.md)

### `sum`

```
    o_year,
    (sum(case
             when nation = 'ARGENTINA' then volume
```

[↑ Back to docs](q08_sql_docs.md)

### `supplier`

```
            part,
            supplier,
            lineitem,
```

[↑ Back to docs](q08_sql_docs.md)


## T

### `TIN`

```
    (sum(case
             when nation = 'ARGENTINA' then volume
             else 0
```

[↑ Back to docs](q08_sql_docs.md)

### `then`

```
    (sum(case
             when nation = 'ARGENTINA' then volume
             else 0
```

[↑ Back to docs](q08_sql_docs.md)


## V

### `volume`

```
    (sum(case
             when nation = 'ARGENTINA' then volume
             else 0
```

[↑ Back to docs](q08_sql_docs.md)


## W

### `when`

```
    (sum(case
             when nation = 'ARGENTINA' then volume
             else 0
```

[↑ Back to docs](q08_sql_docs.md)

### `where`

```
            region
        where
            p_partkey = l_partkey
```

[↑ Back to docs](q08_sql_docs.md)


## Y

### `year`

```
select
    o_year,
    (sum(case
```

[↑ Back to docs](q08_sql_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
