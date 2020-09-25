# IQsiDerivedColumnNode Interface

파생된 테이블에 정의된 컬럼 노드입니다.

## Namespace
Qsi.Tree

## Inheritance

[IQsiColumnNode](./column_column)

## Members

### `Column`: [IQsiColumnNode](./column_column)

현재 컬럼 노드가 파생된 원본 노드를 나타냅니다.

``` sql
SELECT sample_column AS a FROM sample_table
```

다음과 같은 쿼리문에서 `a`는 `actor`의 `sample_column` 컬럼으로부터 파생된 컬럼 노드이므로 `a`는 `IQsiDerivedColumnNode`가 되며, `a`의 Column은 `sample_column`가 됩니다.

### `Expression`: [IQsiExpressionNode](./expression_expression)

현재 컬럼 노드가 파생된 원본 표현식을 나타냅니다.

``` sql
SELECT 1 + 2 AS a
```

다음과 같은 쿼리문에서 `a`는 `1 + 2`라는 표현식으로부터 파생된 컬럼 노드이므로 `a`는 `IQsiDerivedColumnNode`가 되며 `a`의 Expression은 `1 + 2`가 됩니다.

### `Alias`: [IQsiAliasNode](./interface_alias)

현재 컬럼 노드의 별칭을 나타냅니다.

``` sql
SELECT sample_column AS a FROM sample_table
```

다음과 같은 쿼리문에서 Alias는 `a` 입니다.

### `IsColumn`: bool

해당 노드가 Column을 파생하고 있으면 `true`, 아니면 `false`를 반환합니다.

한 파생된 노드에서는 Column과 Expression이 공존할 수 없습니다.

### `IsExpression`: bool

해당 노드가 Expression을 파생하고 있으면 `true`, 아니면 `false`를 반환합니다.

한 파생된 노드에서는 Column과 Expression이 공존할 수 없습니다.