# IQsiSequentialColumnNode Interface

대상 테이블의 컬럼을 순차적으로 접근하는 컬럼 노드입니다.

## Namespace
Qsi.Tree

## Inheritance

[IQsiColumnNode](./column_column)

## Members

### `Ordinal`: int

테이블의 컬럼에 접근하는 순서를 나타냅니다.

``` sql
WITH cte(a, b, c) AS (SELECT * FROM sample_table)
SELECT * FROM cte;
```
다음과 같은 쿼리문에서 `SELECT * FROM sample_table` 쿼리의 결과가 cte라는 이름을 가진 임시 테이블로 나오게 됩니다.

이때 cte 테이블의 컬럼을 접근하기 위해서 `cte(a, b, c)`로 접근하게 되면

actor라는 테이블이 `first_name`, `last_name`, `last_update` 컬럼이 있다고 가정할때,

cte라는 테이블의 컬럼은 다음과 같습니다.

| Alias | Ordinal | Original    |
|-------|---------|-------------|
| b     | 0       | first_name  |
| c     | 1       | last_name   |
| d     | 2       | last_update |

### `Alias`: [IQsiAliasNode](./interface_alias)

현재 컬럼 노드의 별칭을 나타냅니다.

``` sql
WITH cte(a, b, c) AS (SELECT * FROM sample_table)
SELECT * FROM cte;
```
다음과 같은 쿼리문에서 각각 `a`, `b`, `c`는 SequentialColumn이며 정의되어 있는 이름 자체가 노드의 별칭이 됩니다.