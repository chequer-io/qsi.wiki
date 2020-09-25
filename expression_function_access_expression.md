# IQsiFunctionAccessExpressionNode Interface

함수의 식별자를 나타내는 노드입니다.

## Namespace
Qsi.Tree

## Inheritance
[IQsiMemberAccessExpressionNode](./expression_member_access_expression)
## Members

### `Identifier`: QsiQualifiedIdentifier (FROM [IQsiMemberAccessExpressionNode](./expression_member_access_expression))

접근할 함수의 식별자입니다.

``` sql
SELECT COUNT(*) FROM sample_table
```

다음과 같은 쿼리문에서는 `count(*)`가 함수가 되며 `count`가 접근할 함수의 식별자가 됩니다.