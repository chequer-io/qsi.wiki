# IQsiColumnsDeclarationNode Interface

컬럼들이 정의되어 있는 노드입니다.

## Namespace
Qsi.Tree

## Inheritance

[IQsiTreeNode](./interface_tree)

## Members

### `Count`: int

해당 노드가 가지고 있는 컬럼들의 갯수입니다.

### `Columns`: [IQsiColumnNode](./column_column)[]

해당 노드가 가지고 있는 하위 노드들입니다.

### `IsEmpty`: bool

현재 노드가 비어있는지에 대한 여부입니다. `Columns`가 비어있을 경우 `true`, 컬림이 한개라도 있을경우 `false`가 됩니다.