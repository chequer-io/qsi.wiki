# Feature: No Table

테이블이 없는 쿼리에 대한 기능입니다.

## Supported Language

&#x2714; = 지원하는 기능  
&#x274C; = 지원하지 않는 기능  
&#x26A0; = 지원 예정

| MySql  | PostgreSql | JSql   | Oracle | SqlServer |
|--------|------------|--------|--------|-----------|
|&#x2714;|&#x2714;    |&#x2714;|&#x274C;|&#x2714;   |

### Example Query

``` sql
SELECT 1 AS a, 2, 'test' AS T
```

### QSI Tree Result
- **[IQsiDerivedTableNode](table_derived_table)**
  - `Columns`
    - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
      - `Columns`
        - **[IQsiDerivedColumnNode](column_derived_column)**
          - `Expression`
            - **[IQsiLiteralExpressionNode](expression_literal_expression)**
              - `Value` = `1`
              - `Type` = `Decimal`
          - `Alias`
            - **[IQsiAliasNode](interface_alias)**
              - `Name` = `a`
        - **[IQsiDerivedColumnNode](column_derived_column)**
          - `Expression`
            - **[IQsiLiteralExpressionNode](expression_literal_expression)**
              - `Value` = `2`
              - `Type` = `Decimal`
        - **[IQsiDerivedColumnNode](column_derived_column)**
          - `Expression`
            - **[IQsiLiteralExpressionNode](expression_literal_expression)**
              - `Value` = `'test'`
              - `Type` = `String`
          - `Alias`
            - **[IQsiAliasNode](interface_alias)**
              - `Name` = `T`

### Expected QSI Tree

- **a {expression}** (derived)
  - Reference : No Reference  
    첫번째 Column인 `1 AS a`는 DB의 테이블에 정의되어 있는 컬럼이 아니므로 추적할 컬럼이 없습니다. 따라서 No Reference 입니다. 

  - Alias : `a`  
    리터럴 표현식인 1은 `as a`절을 통해서 `a`라는 별칭으로 정의되었으므로 첫번째 Column의 Alias는 `a`가 됩니다.

- **{Anonymous expression}** (derived)
  - Reference : No Reference  
    두번째 Column인 `2`는 위와 마찬가지로 테이블에 정의된 컬럼이 아니므로 No Reference입니다.

  - Alias : `null`  
    리터럴 표현식인 2는 별칭 정의 부분이 없으므로 두번째 Column은 Alias가 없습니다.

- **T {expression}** (derived)
  - Reference : No Reference  
    세번째 Column인 `T`는 위와 마찬가지로 테이블에 정의된 컬럼이 아니므로 No Reference입니다.

  - Alias : `T`  
    리터럴 표현식인 3은 `as T`절을 통해서 `T`라는 별칭으로 정의되었으므로 세번째 Column의 Alias는 `T`가 됩니다.
