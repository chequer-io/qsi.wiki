# IQsiAssignExpressionNode Interface

변수에 할당하는 작업을 나타내는 표현식 노드입니다.

## Namespace
Qsi.Tree

## Inheritance
[IQsiExpressionNode](./expression_expression)
## Members

### `Variable`: [IQsiVariableAccessExpressionNode](./expression_variable_access_expression)

할당할 대상이 될 변수입니다.

``` sql
@a = 123;
```

해당 쿼리문에서는 `@a`가 할당할 대상이 될 변수가 됩니다.

### `Operator`: string

연산자를 나타냅니다.

``` sql
@a = 123;
```

해당 쿼리문에서는 `=`가 연산자가 됩니다.

### `Value`: [IQsiExpressionNode](./expression_expression)

할당할 값을 나타냅니다.

``` sql
@a = 123;
```

해당 쿼리문에서는 `123`이 할당할 값이 됩니다.
