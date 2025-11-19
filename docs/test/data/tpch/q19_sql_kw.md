# Keywords Index: q19.sql

**Source:** `test/data/tpch/q19.sql`
**Total Keywords:** 30

---


## A

### `AIR`

```
        and p_size between 1 and 5
        and l_shipmode in ('AIR', 'AIR REG')
        and l_shipinstruct = 'DELIVER IN PERSON'
```

[↑ Back to docs](q19_sql_docs.md)

### `and`

```
        p_partkey = l_partkey
        and p_brand = 'Brand#23'
        and p_container in ('SM CASE', 'SM BOX', 'SM PACK', 'SM PKG')
```

[↑ Back to docs](q19_sql_docs.md)


## B

### `BAG`

```
        and p_brand = 'Brand#15'
        and p_container in ('MED BAG', 'MED BOX', 'MED PKG', 'MED PACK')
        and l_quantity >= 14 and l_quantity ...
```

[↑ Back to docs](q19_sql_docs.md)

### `BOX`

```
        and p_brand = 'Brand#23'
        and p_container in ('SM CASE', 'SM BOX', 'SM PACK', 'SM PKG')
        and l_quantity >= 5 and l_quantity <= 5...
```

[↑ Back to docs](q19_sql_docs.md)

### `Brand`

```
        p_partkey = l_partkey
        and p_brand = 'Brand#23'
        and p_container in ('SM CASE', 'SM BOX', 'SM PACK', 'SM PKG')
```

[↑ Back to docs](q19_sql_docs.md)

### `between`

```
        and l_quantity >= 5 and l_quantity <= 5 + 10
        and p_size between 1 and 5
        and l_shipmode in ('AIR', 'AIR REG')
```

[↑ Back to docs](q19_sql_docs.md)


## C

### `CASE`

```
        and p_brand = 'Brand#23'
        and p_container in ('SM CASE', 'SM BOX', 'SM PACK', 'SM PKG')
        and l_quantity >= 5 and l_quantity <= 5...
```

[↑ Back to docs](q19_sql_docs.md)


## D

### `DELIVER`

```
        and l_shipmode in ('AIR', 'AIR REG')
        and l_shipinstruct = 'DELIVER IN PERSON'
    )
```

[↑ Back to docs](q19_sql_docs.md)


## F

### `from`

```
    sum(l_extendedprice* (1 - l_discount)) as revenue
from
    lineitem,
```

[↑ Back to docs](q19_sql_docs.md)


## L

### `l_discount`

```
select
    sum(l_extendedprice* (1 - l_discount)) as revenue
from
```

[↑ Back to docs](q19_sql_docs.md)

### `l_extendedprice`

```
select
    sum(l_extendedprice* (1 - l_discount)) as revenue
from
```

[↑ Back to docs](q19_sql_docs.md)

### `l_partkey`

```
    (
        p_partkey = l_partkey
        and p_brand = 'Brand#23'
```

[↑ Back to docs](q19_sql_docs.md)

### `l_quantity`

```
        and p_container in ('SM CASE', 'SM BOX', 'SM PACK', 'SM PKG')
        and l_quantity >= 5 and l_quantity <= 5 + 10
        and p_size between ...
```

[↑ Back to docs](q19_sql_docs.md)

### `l_shipinstruct`

```
        and l_shipmode in ('AIR', 'AIR REG')
        and l_shipinstruct = 'DELIVER IN PERSON'
    )
```

[↑ Back to docs](q19_sql_docs.md)

### `l_shipmode`

```
        and p_size between 1 and 5
        and l_shipmode in ('AIR', 'AIR REG')
        and l_shipinstruct = 'DELIVER IN PERSON'
```

[↑ Back to docs](q19_sql_docs.md)

### `lineitem`

```
from
    lineitem,
    part
```

[↑ Back to docs](q19_sql_docs.md)


## M

### `MED`

```
        and p_brand = 'Brand#15'
        and p_container in ('MED BAG', 'MED BOX', 'MED PKG', 'MED PACK')
        and l_quantity >= 14 and l_quantity ...
```

[↑ Back to docs](q19_sql_docs.md)


## P

### `PACK`

```
        and p_brand = 'Brand#23'
        and p_container in ('SM CASE', 'SM BOX', 'SM PACK', 'SM PKG')
        and l_quantity >= 5 and l_quantity <= 5...
```

[↑ Back to docs](q19_sql_docs.md)

### `PERSON`

```
        and l_shipmode in ('AIR', 'AIR REG')
        and l_shipinstruct = 'DELIVER IN PERSON'
    )
```

[↑ Back to docs](q19_sql_docs.md)

### `PKG`

```
        and p_brand = 'Brand#23'
        and p_container in ('SM CASE', 'SM BOX', 'SM PACK', 'SM PKG')
        and l_quantity >= 5 and l_quantity <= 5...
```

[↑ Back to docs](q19_sql_docs.md)

### `p_brand`

```
        p_partkey = l_partkey
        and p_brand = 'Brand#23'
        and p_container in ('SM CASE', 'SM BOX', 'SM PACK', 'SM PKG')
```

[↑ Back to docs](q19_sql_docs.md)

### `p_container`

```
        and p_brand = 'Brand#23'
        and p_container in ('SM CASE', 'SM BOX', 'SM PACK', 'SM PKG')
        and l_quantity >= 5 and l_quantity <= 5...
```

[↑ Back to docs](q19_sql_docs.md)

### `p_partkey`

```
    (
        p_partkey = l_partkey
        and p_brand = 'Brand#23'
```

[↑ Back to docs](q19_sql_docs.md)

### `p_size`

```
        and l_quantity >= 5 and l_quantity <= 5 + 10
        and p_size between 1 and 5
        and l_shipmode in ('AIR', 'AIR REG')
```

[↑ Back to docs](q19_sql_docs.md)

### `part`

```
    lineitem,
    part
where
```

[↑ Back to docs](q19_sql_docs.md)


## R

### `REG`

```
        and p_size between 1 and 5
        and l_shipmode in ('AIR', 'AIR REG')
        and l_shipinstruct = 'DELIVER IN PERSON'
```

[↑ Back to docs](q19_sql_docs.md)

### `revenue`

```
select
    sum(l_extendedprice* (1 - l_discount)) as revenue
from
```

[↑ Back to docs](q19_sql_docs.md)


## S

### `select`

```
select
    sum(l_extendedprice* (1 - l_discount)) as revenue
```

[↑ Back to docs](q19_sql_docs.md)

### `sum`

```
select
    sum(l_extendedprice* (1 - l_discount)) as revenue
from
```

[↑ Back to docs](q19_sql_docs.md)


## W

### `where`

```
    part
where
    (
```

[↑ Back to docs](q19_sql_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
