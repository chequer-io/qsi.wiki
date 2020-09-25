# IQsiTableAccessNode Interface

테이블에 직접 접근하는 노드를 나타냅니다.

## Namespace
Qsi.Tree

## Inheritance

[IQsiTableNode](./table_table)

## Members

### `Identifier`: QsiQualifiedIdentifier

테이블의 식별자를 나타냅니다.

``` sql
SELECT * FROM sample_table
SELECT * FROM sakila.actor
```

다음 쿼리문에서 `actor` 부분과 `sakila.actor` 부분은 실제로 테이블에 접근하는 부분이며 Identifier는 각각 `actor`와 `sakila.actor` 입니다.

`actor`의 경우 전체 경로가 아니기 때문에 실제 전체 경로를 알아내기 위해서 컴파일 과정에서 경로를 탐색하는데 자세한 내용은 [해당 문서](./feature_11_resolve_path)를 참조하세요.
