# IQsiDerivedTableNode Interface

파생된 테이블을 나타내는 노드입니다.

## Namespace
Qsi.Tree

## Inheritance

[IQsiTableNode](./table_table)

## Members

### `Directives`: [IQsiTableDirectivesNode](./interface_table_directives)

현재 테이블에서 참조할 수 있는 common table들을 나타냅니다.

```sql
WITH cte AS (SELECT * FROM sample_table)
SELECT * FROM cte
```

다음과 같은 쿼리문에서
`SELECT * FROM cte`는 QsiDerivedTableNode가 되며

Directives는 `cte`의 Alias를 가진 `SELECT * FROM sample_table`가 됩니다.

따라서 `SELECT * FROM cte`에서는 `cte` 이름을 기반으로 `actor` 테이블을 추적할 수 있게 됩니다.

### `Columns`: [IQsiColumnsDeclarationNode](./interface_columns_declaration)

파생된 테이블의 컬럼 목록을 나타냅니다.

``` sql
SELECT * FROM sample_table
```

다음과 같은 쿼리문 처럼 특정 컬럼을 지정하지 않고 * 을 통해서 컬럼을 지정했을 경우 [IQsiAllColumnNode](./column_all_column)를 통해서 전체 컬럼이 선택됩니다.

### `Source`: [IQsiTableNode](./table_table)

파생된 테이블이 가리키는 원본 테이블을 나타냅니다.

``` sql
SELECT * FROM sample_table
```

다음과 같은 쿼리문에서는 `actor`가 Source가 됩니다.

### `Alias`: [IQsiAliasNode](./interface_alias)

현재의 테이블의 별칭을 지정합니다.

``` sql
SELECT * FROM sample_table a
SELECT * FROM sample_table AS a
```

다음과 같은 쿼리문에서는 두 쿼리문 모두다 Alias를 `a`로 가지게 됩니다.
