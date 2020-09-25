# IQsiVariableAccessExpressionNode Interface

변수에 접근하는 표현식을 나타내는 노드입니다.

## Namespace
Qsi.Tree

## Inheritance

[IQsiMemberAccessExpressionNode](./expression_member_access_expression)

## Members

### `Identifier`: QsiQualifiedIdentifier (FROM [IQsiMemberAccessExpressionNode](./expression_member_access_expression))

접근할 변수의 식별자를 나타냅니다.

``` sql
SELECT @a
```

다음과 같은 쿼리문에서 `@a`가 변수가 되며 그 자체로 식별자가 됩니다.