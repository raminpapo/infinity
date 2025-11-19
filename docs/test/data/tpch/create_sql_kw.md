# Keywords Index: create.sql

**Source:** `test/data/tpch/create.sql`
**Total Keywords:** 80

---


## B

### `BIGINT`

```

CREATE TABLE ORDERS  ( O_ORDERKEY       BIGINT NOT NULL,
                       O_CUSTKEY        INTEGER NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)


## C

### `CREATE`

```
CREATE TABLE NATION  ( N_NATIONKEY  INTEGER NOT NULL,
                       N_NAME       VARCHAR(25) NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `CUSTOMER`

```

CREATE TABLE CUSTOMER ( C_CUSTKEY     INTEGER NOT NULL,
                        C_NAME        VARCHAR(25) NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `C_ACCTBAL`

```
                        C_PHONE       VARCHAR(15) NOT NULL,
                        C_ACCTBAL     DOUBLE   NOT NULL,
                        C_MKTSEGM...
```

[↑ Back to docs](create_sql_docs.md)

### `C_ADDRESS`

```
                        C_NAME        VARCHAR(25) NOT NULL,
                        C_ADDRESS     VARCHAR(40) NOT NULL,
                        C_NATI...
```

[↑ Back to docs](create_sql_docs.md)

### `C_COMMENT`

```
                        C_MKTSEGMENT  VARCHAR(10) NOT NULL,
                        C_COMMENT     VARCHAR(117) NOT NULL,
                        PRIMA...
```

[↑ Back to docs](create_sql_docs.md)

### `C_CUSTKEY`

```

CREATE TABLE CUSTOMER ( C_CUSTKEY     INTEGER NOT NULL,
                        C_NAME        VARCHAR(25) NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `C_MKTSEGMENT`

```
                        C_ACCTBAL     DOUBLE   NOT NULL,
                        C_MKTSEGMENT  VARCHAR(10) NOT NULL,
                        C_COMMENT...
```

[↑ Back to docs](create_sql_docs.md)

### `C_NAME`

```
CREATE TABLE CUSTOMER ( C_CUSTKEY     INTEGER NOT NULL,
                        C_NAME        VARCHAR(25) NOT NULL,
                        C_ADDRESS ...
```

[↑ Back to docs](create_sql_docs.md)

### `C_NATIONKEY`

```
                        C_ADDRESS     VARCHAR(40) NOT NULL,
                        C_NATIONKEY   INTEGER NOT NULL,
                        C_PHONE   ...
```

[↑ Back to docs](create_sql_docs.md)

### `C_PHONE`

```
                        C_NATIONKEY   INTEGER NOT NULL,
                        C_PHONE       VARCHAR(15) NOT NULL,
                        C_ACCTBAL ...
```

[↑ Back to docs](create_sql_docs.md)


## D

### `DATE`

```
                       O_TOTALPRICE     DOUBLE NOT NULL,
                       O_ORDERDATE      DATE NOT NULL,
                       O_ORDERPRIORITY...
```

[↑ Back to docs](create_sql_docs.md)

### `DOUBLE`

```
                     P_CONTAINER   VARCHAR(10) NOT NULL,
                     P_RETAILPRICE DOUBLE NOT NULL,
                     P_COMMENT     VARCHA...
```

[↑ Back to docs](create_sql_docs.md)


## I

### `INTEGER`

```
CREATE TABLE NATION  ( N_NATIONKEY  INTEGER NOT NULL,
                       N_NAME       VARCHAR(25) NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)


## K

### `KEY`

```
CREATE TABLE NATION  ( N_NATIONKEY  INTEGER NOT NULL,
                       N_NAME       VARCHAR(25) NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)


## L

### `LINEITEM`

```

CREATE TABLE LINEITEM ( L_ORDERKEY    BIGINT NOT NULL,
                        L_PARTKEY     INTEGER NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `L_COMMENT`

```
                        L_SHIPMODE     VARCHAR(10) NOT NULL,
                        L_COMMENT      VARCHAR(44) NOT NULL,
                        PRIM...
```

[↑ Back to docs](create_sql_docs.md)

### `L_COMMITDATE`

```
                        L_SHIPDATE    DATE NOT NULL,
                        L_COMMITDATE  DATE NOT NULL,
                        L_RECEIPTDATE DATE N...
```

[↑ Back to docs](create_sql_docs.md)

### `L_DISCOUNT`

```
                        L_EXTENDEDPRICE  DOUBLE NOT NULL,
                        L_DISCOUNT    DOUBLE NOT NULL,
                        L_TAX        ...
```

[↑ Back to docs](create_sql_docs.md)

### `L_EXTENDEDPRICE`

```
                        L_QUANTITY    INTEGER NOT NULL,
                        L_EXTENDEDPRICE  DOUBLE NOT NULL,
                        L_DISCOUNT  ...
```

[↑ Back to docs](create_sql_docs.md)

### `L_LINENUMBER`

```
                        L_SUPPKEY     INTEGER NOT NULL,
                        L_LINENUMBER  INTEGER NOT NULL,
                        L_QUANTITY    ...
```

[↑ Back to docs](create_sql_docs.md)

### `L_LINESTATUS`

```
                        L_RETURNFLAG  VARCHAR(1) NOT NULL,
                        L_LINESTATUS  VARCHAR(1) NOT NULL,
                        L_SHIPDA...
```

[↑ Back to docs](create_sql_docs.md)

### `L_ORDERKEY`

```

CREATE TABLE LINEITEM ( L_ORDERKEY    BIGINT NOT NULL,
                        L_PARTKEY     INTEGER NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `L_PARTKEY`

```
CREATE TABLE LINEITEM ( L_ORDERKEY    BIGINT NOT NULL,
                        L_PARTKEY     INTEGER NOT NULL,
                        L_SUPPKEY     I...
```

[↑ Back to docs](create_sql_docs.md)

### `L_QUANTITY`

```
                        L_LINENUMBER  INTEGER NOT NULL,
                        L_QUANTITY    INTEGER NOT NULL,
                        L_EXTENDEDPRIC...
```

[↑ Back to docs](create_sql_docs.md)

### `L_RECEIPTDATE`

```
                        L_COMMITDATE  DATE NOT NULL,
                        L_RECEIPTDATE DATE NOT NULL,
                        L_SHIPINSTRUCT VARCH...
```

[↑ Back to docs](create_sql_docs.md)

### `L_RETURNFLAG`

```
                        L_TAX         DOUBLE NOT NULL,
                        L_RETURNFLAG  VARCHAR(1) NOT NULL,
                        L_LINESTATUS...
```

[↑ Back to docs](create_sql_docs.md)

### `L_SHIPDATE`

```
                        L_LINESTATUS  VARCHAR(1) NOT NULL,
                        L_SHIPDATE    DATE NOT NULL,
                        L_COMMITDATE  ...
```

[↑ Back to docs](create_sql_docs.md)

### `L_SHIPINSTRUCT`

```
                        L_RECEIPTDATE DATE NOT NULL,
                        L_SHIPINSTRUCT VARCHAR(25) NOT NULL,
                        L_SHIPMODE  ...
```

[↑ Back to docs](create_sql_docs.md)

### `L_SHIPMODE`

```
                        L_SHIPINSTRUCT VARCHAR(25) NOT NULL,
                        L_SHIPMODE     VARCHAR(10) NOT NULL,
                        L_CO...
```

[↑ Back to docs](create_sql_docs.md)

### `L_SUPPKEY`

```
                        L_PARTKEY     INTEGER NOT NULL,
                        L_SUPPKEY     INTEGER NOT NULL,
                        L_LINENUMBER  ...
```

[↑ Back to docs](create_sql_docs.md)

### `L_TAX`

```
                        L_DISCOUNT    DOUBLE NOT NULL,
                        L_TAX         DOUBLE NOT NULL,
                        L_RETURNFLAG  VA...
```

[↑ Back to docs](create_sql_docs.md)


## N

### `NATION`

```
CREATE TABLE NATION  ( N_NATIONKEY  INTEGER NOT NULL,
                       N_NAME       VARCHAR(25) NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `NOT`

```
CREATE TABLE NATION  ( N_NATIONKEY  INTEGER NOT NULL,
                       N_NAME       VARCHAR(25) NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `NULL`

```
CREATE TABLE NATION  ( N_NATIONKEY  INTEGER NOT NULL,
                       N_NAME       VARCHAR(25) NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `N_COMMENT`

```
                       N_REGIONKEY  INTEGER NOT NULL,
                       N_COMMENT    VARCHAR(152),
                       PRIMARY KEY (N_NATIONKE...
```

[↑ Back to docs](create_sql_docs.md)

### `N_NAME`

```
CREATE TABLE NATION  ( N_NATIONKEY  INTEGER NOT NULL,
                       N_NAME       VARCHAR(25) NOT NULL,
                       N_REGIONKEY  IN...
```

[↑ Back to docs](create_sql_docs.md)

### `N_NATIONKEY`

```
CREATE TABLE NATION  ( N_NATIONKEY  INTEGER NOT NULL,
                       N_NAME       VARCHAR(25) NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `N_REGIONKEY`

```
                       N_NAME       VARCHAR(25) NOT NULL,
                       N_REGIONKEY  INTEGER NOT NULL,
                       N_COMMENT    VA...
```

[↑ Back to docs](create_sql_docs.md)


## O

### `ORDERS`

```

CREATE TABLE ORDERS  ( O_ORDERKEY       BIGINT NOT NULL,
                       O_CUSTKEY        INTEGER NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `O_CLERK`

```
                       O_ORDERPRIORITY  VARCHAR(15) NOT NULL,
                       O_CLERK          VARCHAR(15) NOT NULL,
                       O_S...
```

[↑ Back to docs](create_sql_docs.md)

### `O_COMMENT`

```
                       O_SHIPPRIORITY   INTEGER NOT NULL,
                       O_COMMENT        VARCHAR(79) NOT NULL,
                       PRIMARY...
```

[↑ Back to docs](create_sql_docs.md)

### `O_CUSTKEY`

```
CREATE TABLE ORDERS  ( O_ORDERKEY       BIGINT NOT NULL,
                       O_CUSTKEY        INTEGER NOT NULL,
                       O_ORDERSTATU...
```

[↑ Back to docs](create_sql_docs.md)

### `O_ORDERDATE`

```
                       O_TOTALPRICE     DOUBLE NOT NULL,
                       O_ORDERDATE      DATE NOT NULL,
                       O_ORDERPRIORITY...
```

[↑ Back to docs](create_sql_docs.md)

### `O_ORDERKEY`

```

CREATE TABLE ORDERS  ( O_ORDERKEY       BIGINT NOT NULL,
                       O_CUSTKEY        INTEGER NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `O_ORDERPRIORITY`

```
                       O_ORDERDATE      DATE NOT NULL,
                       O_ORDERPRIORITY  VARCHAR(15) NOT NULL,
                       O_CLERK   ...
```

[↑ Back to docs](create_sql_docs.md)

### `O_ORDERSTATUS`

```
                       O_CUSTKEY        INTEGER NOT NULL,
                       O_ORDERSTATUS    VARCHAR(1) NOT NULL,
                       O_TOTALP...
```

[↑ Back to docs](create_sql_docs.md)

### `O_SHIPPRIORITY`

```
                       O_CLERK          VARCHAR(15) NOT NULL,
                       O_SHIPPRIORITY   INTEGER NOT NULL,
                       O_COMME...
```

[↑ Back to docs](create_sql_docs.md)

### `O_TOTALPRICE`

```
                       O_ORDERSTATUS    VARCHAR(1) NOT NULL,
                       O_TOTALPRICE     DOUBLE NOT NULL,
                       O_ORDERDA...
```

[↑ Back to docs](create_sql_docs.md)


## P

### `PART`

```

CREATE TABLE PART  ( P_PARTKEY     INTEGER NOT NULL,
                     P_NAME        VARCHAR(55) NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `PARTSUPP`

```

CREATE TABLE PARTSUPP ( PS_PARTKEY     INTEGER NOT NULL,
                        PS_SUPPKEY     INTEGER NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `PRIMARY`

```
                       N_COMMENT    VARCHAR(152),
                       PRIMARY KEY (N_NATIONKEY)
);
```

[↑ Back to docs](create_sql_docs.md)

### `PS_AVAILQTY`

```
                        PS_SUPPKEY     INTEGER NOT NULL,
                        PS_AVAILQTY    INTEGER NOT NULL,
                        PS_SUPPLYCOS...
```

[↑ Back to docs](create_sql_docs.md)

### `PS_COMMENT`

```
                        PS_SUPPLYCOST  DOUBLE  NOT NULL,
                        PS_COMMENT     VARCHAR(199) NOT NULL,
                        PRIMARY...
```

[↑ Back to docs](create_sql_docs.md)

### `PS_PARTKEY`

```

CREATE TABLE PARTSUPP ( PS_PARTKEY     INTEGER NOT NULL,
                        PS_SUPPKEY     INTEGER NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `PS_SUPPKEY`

```
CREATE TABLE PARTSUPP ( PS_PARTKEY     INTEGER NOT NULL,
                        PS_SUPPKEY     INTEGER NOT NULL,
                        PS_AVAILQTY ...
```

[↑ Back to docs](create_sql_docs.md)

### `PS_SUPPLYCOST`

```
                        PS_AVAILQTY    INTEGER NOT NULL,
                        PS_SUPPLYCOST  DOUBLE  NOT NULL,
                        PS_COMMENT  ...
```

[↑ Back to docs](create_sql_docs.md)

### `P_BRAND`

```
                     P_MFGR        VARCHAR(25) NOT NULL,
                     P_BRAND       VARCHAR(10) NOT NULL,
                     P_TYPE        V...
```

[↑ Back to docs](create_sql_docs.md)

### `P_COMMENT`

```
                     P_RETAILPRICE DOUBLE NOT NULL,
                     P_COMMENT     VARCHAR(23) NOT NULL,
                     PRIMARY KEY (P_PARTK...
```

[↑ Back to docs](create_sql_docs.md)

### `P_CONTAINER`

```
                     P_SIZE        INTEGER NOT NULL,
                     P_CONTAINER   VARCHAR(10) NOT NULL,
                     P_RETAILPRICE DOUBL...
```

[↑ Back to docs](create_sql_docs.md)

### `P_MFGR`

```
                     P_NAME        VARCHAR(55) NOT NULL,
                     P_MFGR        VARCHAR(25) NOT NULL,
                     P_BRAND       V...
```

[↑ Back to docs](create_sql_docs.md)

### `P_NAME`

```
CREATE TABLE PART  ( P_PARTKEY     INTEGER NOT NULL,
                     P_NAME        VARCHAR(55) NOT NULL,
                     P_MFGR        VARCH...
```

[↑ Back to docs](create_sql_docs.md)

### `P_PARTKEY`

```

CREATE TABLE PART  ( P_PARTKEY     INTEGER NOT NULL,
                     P_NAME        VARCHAR(55) NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `P_RETAILPRICE`

```
                     P_CONTAINER   VARCHAR(10) NOT NULL,
                     P_RETAILPRICE DOUBLE NOT NULL,
                     P_COMMENT     VARCHA...
```

[↑ Back to docs](create_sql_docs.md)

### `P_SIZE`

```
                     P_TYPE        VARCHAR(25) NOT NULL,
                     P_SIZE        INTEGER NOT NULL,
                     P_CONTAINER   VARCH...
```

[↑ Back to docs](create_sql_docs.md)

### `P_TYPE`

```
                     P_BRAND       VARCHAR(10) NOT NULL,
                     P_TYPE        VARCHAR(25) NOT NULL,
                     P_SIZE        I...
```

[↑ Back to docs](create_sql_docs.md)


## R

### `REGION`

```
                       N_NAME       VARCHAR(25) NOT NULL,
                       N_REGIONKEY  INTEGER NOT NULL,
                       N_COMMENT    VA...
```

[↑ Back to docs](create_sql_docs.md)

### `R_COMMENT`

```
                       R_NAME       VARCHAR(25) NOT NULL,
                       R_COMMENT    VARCHAR(152),
                       PRIMARY KEY (R_REGI...
```

[↑ Back to docs](create_sql_docs.md)

### `R_NAME`

```
CREATE TABLE REGION  ( R_REGIONKEY  INTEGER NOT NULL,
                       R_NAME       VARCHAR(25) NOT NULL,
                       R_COMMENT    VA...
```

[↑ Back to docs](create_sql_docs.md)

### `R_REGIONKEY`

```

CREATE TABLE REGION  ( R_REGIONKEY  INTEGER NOT NULL,
                       R_NAME       VARCHAR(25) NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)


## S

### `SUPPLIER`

```

CREATE TABLE SUPPLIER ( S_SUPPKEY     INTEGER NOT NULL,
                        S_NAME        VARCHAR(25) NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)

### `S_ACCTBAL`

```
                        S_PHONE       VARCHAR(15) NOT NULL,
                        S_ACCTBAL     DOUBLE NOT NULL,
                        S_COMMENT  ...
```

[↑ Back to docs](create_sql_docs.md)

### `S_ADDRESS`

```
                        S_NAME        VARCHAR(25) NOT NULL,
                        S_ADDRESS     VARCHAR(40) NOT NULL,
                        S_NATI...
```

[↑ Back to docs](create_sql_docs.md)

### `S_COMMENT`

```
                        S_ACCTBAL     DOUBLE NOT NULL,
                        S_COMMENT     VARCHAR(101) NOT NULL,
                        PRIMARY KE...
```

[↑ Back to docs](create_sql_docs.md)

### `S_NAME`

```
CREATE TABLE SUPPLIER ( S_SUPPKEY     INTEGER NOT NULL,
                        S_NAME        VARCHAR(25) NOT NULL,
                        S_ADDRESS ...
```

[↑ Back to docs](create_sql_docs.md)

### `S_NATIONKEY`

```
                        S_ADDRESS     VARCHAR(40) NOT NULL,
                        S_NATIONKEY   INTEGER NOT NULL,
                        S_PHONE   ...
```

[↑ Back to docs](create_sql_docs.md)

### `S_PHONE`

```
                        S_NATIONKEY   INTEGER NOT NULL,
                        S_PHONE       VARCHAR(15) NOT NULL,
                        S_ACCTBAL ...
```

[↑ Back to docs](create_sql_docs.md)

### `S_SUPPKEY`

```

CREATE TABLE SUPPLIER ( S_SUPPKEY     INTEGER NOT NULL,
                        S_NAME        VARCHAR(25) NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)


## T

### `TABLE`

```
CREATE TABLE NATION  ( N_NATIONKEY  INTEGER NOT NULL,
                       N_NAME       VARCHAR(25) NOT NULL,
```

[↑ Back to docs](create_sql_docs.md)


## V

### `VARCHAR`

```
CREATE TABLE NATION  ( N_NATIONKEY  INTEGER NOT NULL,
                       N_NAME       VARCHAR(25) NOT NULL,
                       N_REGIONKEY  IN...
```

[↑ Back to docs](create_sql_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
