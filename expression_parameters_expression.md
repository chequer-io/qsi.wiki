# IQsiParametersExpressionNode Interface

매개 변수들을 나타내는 표현식 노드입니다.

## Namespace
Qsi.Tree

## Inheritance

[IQsiExpressionNode](./expression_expression)

## Members

### `Expressions`: [IQsiExpressionNode](./expression_expression)[]

함수의 매개 변수들을 나타냅니다.

``` sql
SELECT func(@a, @b, @c) FROM sample_table
```

다음과 같은 쿼리문에서 `func(@a, @b, @c)`이 함수이며, 각각 `@a`, `@b`, `@c`가 함수의 매개변수들이 됩니다.