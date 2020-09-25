# Feature: Common Table Expression

SELECT 등에서 사용할 수 있는 임시 명명된 쿼리를 추적하는 기능을 제공합니다.

## Supported Language

&#x2714; = 지원하는 기능  
&#x274C; = 지원하지 않는 기능  
&#x26A0; = 지원 예정

| MySql  | PostgreSql | JSql   | Oracle | SqlServer |
|--------|------------|--------|--------|-----------|
|&#x2714;|&#x2714;    |&#x2714;|&#x2714;|&#x2714;   |

## Case 01. Common Table Expression

### Example Query

``` sql
WITH cte AS (SELECT * from sample_table AS s)
SELECT * FROM cte
```

### Database

----

Database.Table = `sample_db`.`sample_table`

Columns = sample_column1, sample_column2

----

### QSI Tree Result
- **[IQsiDerivedTableNode](table_derived_table)**
  - `Directives`
    - **[IQsiTableDirectivesNode](interface_table_directives)**
      - `Tables`
        - **[IQsiDerivedTableNode](table_derived_table)**
          - `Columns`
            - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
              - `Columns`
                - **[IQsiAllColumnNode](column_all_column)**
                  - `IncludeInvisibleColumns` = `False`
          - `Source`
            - **[IQsiDerivedTableNode](table_derived_table)**
              - `Columns`
                - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
                  - `Columns`
                    - **[IQsiAllColumnNode](column_all_column)**
              - `Source`
                - **[IQsiDerivedTableNode](table_derived_table)**
                  - `Columns`
                    - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
                      - `Columns`
                        - **[IQsiAllColumnNode](column_all_column)**
                  - `Source`
                    - **[IQsiTableAccessNode](table_table_access)**
                      - `Identifier` = `sample_table`
                  - `Alias`
                    - **[IQsiAliasNode](interface_alias)**
                      - `Name` = `s`
          - `Alias`
            - **[IQsiAliasNode](interface_alias)**
              - `Name` = `cte`
  - `Columns`
    - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
      - `Columns`
        - **[IQsiAllColumnNode](column_all_column)**
  - `Source`
    - **[IQsiTableAccessNode](table_table_access)**
      - `Identifier` = `cte`

### Expected QSI Tree

- **sample_column1** (derived)
  - **sample_column1** (derived:cte)
    - **sample_column1** (derived)
      - **sample_column1** (derived: n)
        - Reference : sample_db.sample_table

- **sample_column2** (derived)
  - **sample_column2** (derived:cte)
    - **sample_column2** (derived)
      - **sample_column2** (derived: n)
        - Reference : sample_db.sample_table

`SELECT * FROM cte` 에서는 `cte` 테이블을 추적하기 위해서 추적 가능한 테이블들을 확인합니다. 이 떄 WITH절에서 cte가 정의되어 있으므로 cte의 정의를 추적합니다.

cte는 실제로 `SELECT * from sample_table AS s`의 Alias 이므로 `s` 별칭으로 정의되어 있는 `sample_table`의 전체 컬럼을 추적합니다.

## Case 02. Common Table Expression (Aliases)

### Example Query

``` sql
WITH cte (c1, c2) AS (SELECT * from sample_table)
SELECT * FROM cte
```

### QSI Tree Result

- **[IQsiDerivedTableNode](table_derived_table)**
  - `Directives`
    - **[IQsiTableDirectivesNode](interface_table_directives)**
      - `Tables`
        - **[IQsiDerivedTableNode](table_derived_table)**
          - `Columns`
            - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
              - `Columns`
                - **[IQsiSequentialColumnNode](column_sequential_column)**
                  - `Ordinal` = `0`
                  - `Alias`
                    - **[IQsiAliasNode](interface_alias)**
                      - `Name` = `c1`
                - **[IQsiSequentialColumnNode](column_sequential_column)**
                  - `Ordinal` = `1`
                  - `Alias`
                    - **[IQsiAliasNode](interface_alias)**
                      - `Name` = `c2`
          - `Source`
            - **[IQsiDerivedTableNode](table_derived_table)**
              - `Columns`
                - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
                  - `Columns`
                    - **[IQsiAllColumnNode](column_all_column)**
              - `Source`
                - **[IQsiTableAccessNode](table_table_access)**
                  - `Identifier` = `sample_table`
          - `Alias`
            - **[IQsiAliasNode](interface_alias)**
              - `Name` = `cte`
  - `Columns`
    - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
      - `Columns`
        - **[IQsiAllColumnNode](column_all_column)**
          - `IncludeInvisibleColumns` = `False`
  - `Source`
    - **[IQsiTableAccessNode](table_table_access)**
      - `Identifier` = `cte`

### Expected QSI Tree


- **c1** (derived)
  - **c1** (derived:cte)
    - **sample_column1** (derived)
      - **sample_column1**
        - Reference : sample_db.sample_table

- **c2** (derived)
  - **c2** (derived:cte)
    - **sample_column2** (derived)
      - **sample_column2**
        - Reference : sample_db.sample_table

`SELECT * FROM cte` 에서는 `cte` 테이블을 추적하기 위해서 추적 가능한 테이블들을 확인합니다. 이 떄 WITH절에서 cte가 정의되어 있으므로 cte의 정의를 추적합니다.

cte는 실제로 `SELECT * from sample_table AS s`의 Alias 이므로 `s` 별칭으로 정의되어 있는 `sample_table`의 전체 컬럼을 추적합니다.

이때 `cte`는 `c1`과 `c2`로 컬럼명을 지정했으므로 sample_table의 두 컬럼은 각각 `c1`과 `c2`로 별칭이 지정됩니다.


## Case 03. Common Table Expression (Recursive)

### Example Query

``` sql
-- MySql
WITH RECURSIVE cte AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM cte WHERE n < 10
)
SELECT * FROM cte
```

### QSI Tree Result

- **[IQsiDerivedTableNode](table_derived_table)**
  - `Directives`
    - **[IQsiTableDirectivesNode](interface_table_directives)**
      - `Tables`
        - **[IQsiDerivedTableNode](table_derived_table)**
          - `Columns`
            - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
              - `Columns`
                - **[IQsiAllColumnNode](column_all_column)**
          - `Source`
            - **[IQsiCompositeTableNode](table_composite_table)**
              - `Sources`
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
                              - `Name` = `n`
                - **[IQsiDerivedTableNode](table_derived_table)**
                  - `Columns`
                    - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
                      - `Columns`
                        - **[IQsiDerivedColumnNode](column_derived_column)**
                          - `Expression`
                            - **[IQsiLogicalExpressionNode](expression_logical_expression)**
                              - `Left`
                                - **[IQsiColumnExpressionNode](expression_column_expression)**
                                  - `Column`
                                    - **[IQsiDeclaredColumnNode](column_declared_column)**
                                      - `Name` = `n`
                              - `Operator` = `+`
                              - `Right`
                                - **[IQsiLiteralExpressionNode](expression_literal_expression)**
                                  - `Value` = `1`
                                  - `Type` = `Decimal`
                  - `Source`
                    - **[IQsiTableAccessNode](table_table_access)**
                      - `Identifier` = `cte`
          - `Alias`
            - **[IQsiAliasNode](interface_alias)**
              - `Name` = `cte`
      - `IsRecursive` = `True`
  - `Columns`
    - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
      - `Count` = `1`
      - `Columns`
        - **[IQsiAllColumnNode](column_all_column)**
  - `Source`
    - **[IQsiTableAccessNode](table_table_access)**
      - `Identifier` = `cte`


### Expected QSI Tree

- **n {expression}** (derived)
  - **n {expression}** (derived: cte)
    - **n {expression}** (derived)
      - **{Anonymous expression}** (derived)
        - **n {expression}** (derived: cte) - *Recursive*

TODO: Recursive 설명
