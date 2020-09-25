# IQsiAllColumnNode Interface

테이블의 전체 컬럼 선택을 표현하는 노드입니다.

일반적으로 SELECT * FROM table에서 '*' 부분을 나타냅니다.

## Namespace
Qsi.Tree

## Inheritance

[IQsiColumnNode](./column_column)

## Members

### `Path`: QsiQualifiedIdentifier

식별자 경로입니다.

\* 일 경우 Path는 항상 null입니다.

a.* 일 경우 Path는 a 입니다.

### `IncludeInvisibleColumns`: bool

숨겨진 Column을 보여지게 할지에 대한 여부를 나타냅니다.

숨겨진 Column에 대한 자세한 정보는 [해당 문서](./feature_10_trace_hidden_column)를 참조하세요.