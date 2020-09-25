# Feature: CASE .. WHEN .. THEN

Case문 내에서 사용된 컬럼 레퍼런스를 추적하는 기능을 제공합니다.

## Supported Language

&#x2714; = 지원하는 기능  
&#x274C; = 지원하지 않는 기능  
&#x26A0; = 지원 예정

| MySql  | PostgreSql | JSql   | Oracle | SqlServer |
|--------|------------|--------|--------|-----------|
|&#x2714;|&#x2714;    |&#x2714;|&#x2714;|&#x2714;   |

## Case 01. CASE {expr} .. WHEN {expr} THEN {expr} .. ELSE {expr}

### Example Query

``` sql
SELECT CASE sample_column1
    WHEN 1 THEN 'Value is 1'
    WHEN 2 THEN 'Value is 2'
    ELSE 'unknown value'
  END
FROM sample_table
```

### Database

----

Database.Table = `sample_db`.`sample_table`

Columns

`sample_column1`

----

### QSI Tree Result

- **[IQsiDerivedTableNode](table_derived_table)**
  - `Columns`
    - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
      - `Columns`
        - **[IQsiDerivedColumnNode](column_derived_column)**
          - `Expression`
            - **[IQsiSwitchExpressionNode](expression_switch_expression)**
              - `Value`
                - **[IQsiColumnExpressionNode](expression_column_expression)**
                  - `Column`
                    - **[IQsiDeclaredColumnNode](column_declared_column)**
                      - `Name` = `sample_column1`
              - `Cases`
                - **[IQsiSwitchCaseExpressionNode](expression_switch_case_expression)**
                  - `Condition`
                    - **[IQsiLiteralExpressionNode](expression_literal_expression)**
                      - `Value` = `1`
                      - `Type` = `Decimal`
                  - `Consequent`
                    - **[IQsiLiteralExpressionNode](expression_literal_expression)**
                      - `Value` = `'Value is 1'`
                      - `Type` = `String`
                - **[IQsiSwitchCaseExpressionNode](expression_switch_case_expression)**
                  - `Condition`
                    - **[IQsiLiteralExpressionNode](expression_literal_expression)**
                      - `Value` = `2`
                      - `Type` = `Decimal`
                  - `Consequent`
                    - **[IQsiLiteralExpressionNode](expression_literal_expression)**
                      - `Value` = `'Value is 2'`
                      - `Type` = `String`
                - **[IQsiSwitchCaseExpressionNode](expression_switch_case_expression)**
                  - `Consequent`
                    - **[IQsiLiteralExpressionNode](expression_literal_expression)**
                      - `Value` = `'Value is unknown'`
                      - `Type` = `String`
  - `Source`
    - **[IQsiTableAccessNode](table_table_access)**
      - `Identifier` = `sample_table`

### Expected QSI Tree

- **{Anonymous expression}** (derived)
  - Reference : `sample_table`.`sample_column1`  
    CASE문에서 사용된 컬럼들을 추적했을때에 CASE문의 비교대상으로 `sample_column1`이 사용되었으므로 `sample_column1`이 추적됩니다.

`IQsiSwitchCaseExpressionNode`에서 ELSE의 경우 `Condition`이 없고 `Consequent`만 존재합니다.

## Case 02. CASE .. WHEN {condition} THEN {expr} .. ELSE {expr}

### Example Query

``` sql
SELECT CASE
    WHEN sample_column1 = '1' THEN 'sample_column1 is 1'
    WHEN sample_column2 = '2' THEN 'sample_column2 is 2'
    ELSE 'unknown value'
  END
FROM sample_table
```

### Database

----

Database.Table = `sample_schema`.`sample_db`.`sample_table`

Columns

`sample_column1`

`sample_column2`

----

### QSI Tree Result

- **[IQsiDerivedTableNode](table_derived_table)**
  - `Columns`
    - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
      - `Columns`
        - **[IQsiDerivedColumnNode](column_derived_column)**
          - `Expression`
            - **[IQsiSwitchExpressionNode](expression_switch_expression)**
              - `Cases`
                - **[IQsiSwitchCaseExpressionNode](expression_switch_case_expression)**
                  - `Condition`
                    - **[IQsiLogicalExpressionNode](expression_logical_expression)**
                      - `Left`
                        - **[IQsiColumnExpressionNode](expression_column_expression)**
                          - `Column`
                            - **[IQsiDeclaredColumnNode](column_declared_column)**
                              - `Name` = `sample_column1`
                      - `Operator` = `=`
                      - `Right`
                        - **[IQsiLiteralExpressionNode](expression_literal_expression)**
                          - `Value` = `'1'`
                          - `Type` = `String`
                  - `Consequent`
                    - **[IQsiLiteralExpressionNode](expression_literal_expression)**
                      - `Value` = `'sample_column1 is 1'`
                      - `Type` = `String`
                - **[IQsiSwitchCaseExpressionNode](expression_switch_case_expression)**
                  - `Condition`
                    - **[IQsiLogicalExpressionNode](expression_logical_expression)**
                      - `Left`
                        - **[IQsiColumnExpressionNode](expression_column_expression)**
                          - `Column`
                            - **[IQsiDeclaredColumnNode](column_declared_column)**
                              - `Name` = `sample_column2`
                      - `Operator` = `=`
                      - `Right`
                        - **[IQsiLiteralExpressionNode](expression_literal_expression)**
                          - `Value` = `'2'`
                          - `Type` = `String`
                  - `Consequent`
                    - **[IQsiLiteralExpressionNode](expression_literal_expression)**
                      - `Value` = `'sample_column2 is 2'`
                      - `Type` = `String`
                - **[IQsiSwitchCaseExpressionNode](expression_switch_case_expression)**
                  - `Consequent`
                    - **[IQsiLiteralExpressionNode](expression_literal_expression)**
                      - `Value` = `'unknown value'`
                      - `Type` = `String`
  - `Source`
    - **[IQsiTableAccessNode](table_table_access)**
      - `Identifier` = `sample_table`


### Expected QSI Tree

- **{Anonymous expression}** (derived)
  - Reference : `sample_table`.`sample_column1`  
    CASE문에서 사용된 컬럼들을 추적했을때에 첫번째 WHEN절의 비교대상으로 `sample_column1`이 사용되었으므로 `sample_column1`이 추적됩니다.
  - Reference : `sample_table`.`sample_column2`  
    CASE문에서 사용된 컬럼들을 추적했을때에 두번째 WHEN절의 비교대상으로 `sample_column2`이 사용되었으므로 `sample_column2`이 추적됩니다.
