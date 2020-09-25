# IQsiTableDirectivesNode Interface

테이블에서 참조할 수 있는 Common Table들을 나타내는 노드입니다.

## Namespace
Qsi.Tree

## Inheritance

[IQsiTreeNode](./interface_tree)

## Members

### `Tables`: [IQsiDerivedTableNode](./table_derived_table)[]

테이블에서 참조할 수 있는 Common Table 목록입니다.

### `IsRecursive`: bool

현재 CTE가 Recursive한지에 대한 여부입니다.

Recursive에 대한 자세한 내용은 [해당 문서](feature_06_common_table_expression)를 참조하세요.