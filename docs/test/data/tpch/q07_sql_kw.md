# Keywords Index: q07.sql

**Source:** `test/data/tpch/q07.sql`
**Total Keywords:** 37

---


## A

### `ARGENTINA`

```
            and (
                (n1.n_name = 'FRANCE' and n2.n_name = 'ARGENTINA')
                or (n1.n_name = 'ARGENTINA' and n2.n_name = 'FRAN...
```

[↑ Back to docs](q07_sql_docs.md)

### `and`

```
            s_suppkey = l_suppkey
            and o_orderkey = l_orderkey
            and c_custkey = o_custkey
```

[↑ Back to docs](q07_sql_docs.md)


## B

### `between`

```
            )
          and l_shipdate between date '1995-01-01' and date '1996-12-31'
    ) as shipping
```

[↑ Back to docs](q07_sql_docs.md)


## C

### `c_custkey`

```
            and o_orderkey = l_orderkey
            and c_custkey = o_custkey
            and s_nationkey = n1.n_nationkey
```

[↑ Back to docs](q07_sql_docs.md)

### `c_nationkey`

```
            and s_nationkey = n1.n_nationkey
            and c_nationkey = n2.n_nationkey
            and (
```

[↑ Back to docs](q07_sql_docs.md)

### `cust_nation`

```
    supp_nation,
    cust_nation,
    l_year,
```

[↑ Back to docs](q07_sql_docs.md)

### `customer`

```
            orders,
            customer,
            nation n1,
```

[↑ Back to docs](q07_sql_docs.md)


## D

### `date`

```
            n2.n_name as cust_nation,
            extract('year' from l_shipdate) as l_year,
            l_extendedprice * (1 - l_discount) as volume
```

[↑ Back to docs](q07_sql_docs.md)


## E

### `extract`

```
            n2.n_name as cust_nation,
            extract('year' from l_shipdate) as l_year,
            l_extendedprice * (1 - l_discount) as volume
```

[↑ Back to docs](q07_sql_docs.md)


## F

### `FRANCE`

```
            and (
                (n1.n_name = 'FRANCE' and n2.n_name = 'ARGENTINA')
                or (n1.n_name = 'ARGENTINA' and n2.n_name = 'FRAN...
```

[↑ Back to docs](q07_sql_docs.md)

### `from`

```
    sum(volume) as revenue
from
    (
```

[↑ Back to docs](q07_sql_docs.md)


## G

### `group`

```
    ) as shipping
group by
    supp_nation,
```

[↑ Back to docs](q07_sql_docs.md)


## L

### `l_discount`

```
            extract('year' from l_shipdate) as l_year,
            l_extendedprice * (1 - l_discount) as volume
        from
```

[↑ Back to docs](q07_sql_docs.md)

### `l_extendedprice`

```
            extract('year' from l_shipdate) as l_year,
            l_extendedprice * (1 - l_discount) as volume
        from
```

[↑ Back to docs](q07_sql_docs.md)

### `l_orderkey`

```
            s_suppkey = l_suppkey
            and o_orderkey = l_orderkey
            and c_custkey = o_custkey
```

[↑ Back to docs](q07_sql_docs.md)

### `l_shipdate`

```
            n2.n_name as cust_nation,
            extract('year' from l_shipdate) as l_year,
            l_extendedprice * (1 - l_discount) as volume
```

[↑ Back to docs](q07_sql_docs.md)

### `l_suppkey`

```
        where
            s_suppkey = l_suppkey
            and o_orderkey = l_orderkey
```

[↑ Back to docs](q07_sql_docs.md)

### `l_year`

```
    cust_nation,
    l_year,
    sum(volume) as revenue
```

[↑ Back to docs](q07_sql_docs.md)

### `lineitem`

```
            supplier,
            lineitem,
            orders,
```

[↑ Back to docs](q07_sql_docs.md)


## N

### `n_name`

```
        select
            n1.n_name as supp_nation,
            n2.n_name as cust_nation,
```

[↑ Back to docs](q07_sql_docs.md)

### `n_nationkey`

```
            and c_custkey = o_custkey
            and s_nationkey = n1.n_nationkey
            and c_nationkey = n2.n_nationkey
```

[↑ Back to docs](q07_sql_docs.md)

### `nation`

```
select
    supp_nation,
    cust_nation,
```

[↑ Back to docs](q07_sql_docs.md)


## O

### `o_custkey`

```
            and o_orderkey = l_orderkey
            and c_custkey = o_custkey
            and s_nationkey = n1.n_nationkey
```

[↑ Back to docs](q07_sql_docs.md)

### `o_orderkey`

```
            s_suppkey = l_suppkey
            and o_orderkey = l_orderkey
            and c_custkey = o_custkey
```

[↑ Back to docs](q07_sql_docs.md)

### `order`

```
            lineitem,
            orders,
            customer,
```

[↑ Back to docs](q07_sql_docs.md)

### `orders`

```
            lineitem,
            orders,
            customer,
```

[↑ Back to docs](q07_sql_docs.md)


## R

### `revenue`

```
    l_year,
    sum(volume) as revenue
from
```

[↑ Back to docs](q07_sql_docs.md)


## S

### `s_nationkey`

```
            and c_custkey = o_custkey
            and s_nationkey = n1.n_nationkey
            and c_nationkey = n2.n_nationkey
```

[↑ Back to docs](q07_sql_docs.md)

### `s_suppkey`

```
        where
            s_suppkey = l_suppkey
            and o_orderkey = l_orderkey
```

[↑ Back to docs](q07_sql_docs.md)

### `select`

```
select
    supp_nation,
```

[↑ Back to docs](q07_sql_docs.md)

### `shipping`

```
          and l_shipdate between date '1995-01-01' and date '1996-12-31'
    ) as shipping
group by
```

[↑ Back to docs](q07_sql_docs.md)

### `sum`

```
    l_year,
    sum(volume) as revenue
from
```

[↑ Back to docs](q07_sql_docs.md)

### `supp_nation`

```
select
    supp_nation,
    cust_nation,
```

[↑ Back to docs](q07_sql_docs.md)

### `supplier`

```
        from
            supplier,
            lineitem,
```

[↑ Back to docs](q07_sql_docs.md)


## V

### `volume`

```
    l_year,
    sum(volume) as revenue
from
```

[↑ Back to docs](q07_sql_docs.md)


## W

### `where`

```
            nation n2
        where
            s_suppkey = l_suppkey
```

[↑ Back to docs](q07_sql_docs.md)


## Y

### `year`

```
    cust_nation,
    l_year,
    sum(volume) as revenue
```

[↑ Back to docs](q07_sql_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
