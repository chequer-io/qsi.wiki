# Feature: Inline derived table

쿼리에서 가상 테이블을 만들어 반환하는 인라인 테이블 기능을 제공합니다.

## Supported Language

&#x2714; = 지원하는 기능  
&#x274C; = 지원하지 않는 기능  
&#x26A0; = 지원 예정

| MySql  | PostgreSql | JSql   | Oracle | SqlServer |
|--------|------------|--------|--------|-----------|
|&#x274C;|&#x2714;    |&#x2714;|&#x2714;|&#x2714;   |

### Example Query

``` sql
SELECT * FROM (VALUES (1, 2), (3, 4)) AS inline_table(a, b)
```

### QSI Tree Result

- **[IQsiDerivedTableNode](table_derived_table)**
  - `Columns`
    - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
      - `Columns`
        - **[IQsiAllColumnNode](column_all_column)**
  - `Source`
    - **[IQsiInlineDerivedTableNode](table_inline_derived_table)**
      - `Alias`
        - **[IQsiAliasNode](interface_alias)**
          - `Name` = `inline_table`
      - `Columns`
        - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
          - `Columns`
            - **[IQsiSequentialColumnNode](column_sequential_column)**
              - `Ordinal` = `0`
              - `Alias`
                - **[IQsiAliasNode](interface_alias)**
                  - `Name` = `a`
            - **[IQsiSequentialColumnNode](column_sequential_column)**
              - `Ordinal` = `1`
              - `Alias`
                - **[IQsiAliasNode](interface_alias)**
                  - `Name` = `b`
      - `Rows`
        - **[IQsiRowValueExpressionNode](expression_row_value_expression)**
          - `ColumnValues`
            - **[IQsiLiteralExpressionNode](expression_literal_expression)**
              - `Value` = `1`
              - `Type` = `Numeric`
            - **[IQsiLiteralExpressionNode](expression_literal_expression)**
              - `Value` = `2`
              - `Type` = `Numeric`
        - **[IQsiRowValueExpressionNode](expression_row_value_expression)**
          - `ColumnValues`
            - **[IQsiLiteralExpressionNode](expression_literal_expression)**
              - `Value` = `3`
              - `Type` = `Numeric`
            - **[IQsiLiteralExpressionNode](expression_literal_expression)**
              - `Value` = `4`
              - `Type` = `Numeric`

### Expected QSI Tree

- **a** (derived)
  - **a**
    - Reference : \[**Inline**\]: inline_table

- **b** (derived)
  - **b**
    - Reference : \[**Inline**\]: inline_table

인라인 테이블은 실제 테이블이 아닌 값을 가진 가상의 테이블입니다. 
Rows에는 (1,2)와 (3,4)의 총 2개의 Row가 있고

이 테이블은 `inline_table`이라는 별칭으로 지정되어 있습니다.

테이블 안의 데이터는 Alias를 지정한 `a`, `b` 컬럼으로 표시됩니다.
