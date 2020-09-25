# IQsiInlineDerivedTableNode Interface

인라인 테이블 노드입니다.

인라인 테이블에 대한 자세한 정보는 [해당 문서](feature_05_inline_derived_table)를 참조하세요.

## Namespace
Qsi.Tree

## Inheritance
[IQsiTableNode](./table_table)
## Members

### `Alias`: [IQsiAliasNode](./interface_alias)

현재의 테이블의 별칭을 지정합니다.

### `Columns`: [IQsiColumnsDeclarationNode](./interface_columns_declaration)

현재 인라인 테이블의 컬럼들을 나타냅니다.

### `Rows`: [IQsiRowValueExpressionNode](./expression_row_value_expression)[]

현재 인라인 테이블의 로우들을 나타냅니다.
