# Feature: Union Tables

테이블을 서로 결합하는 쿼리를 추적하는 기능을 제공합니다.

## Supported Language

&#x2714; = 지원하는 기능  
&#x274C; = 지원하지 않는 기능  
&#x26A0; = 지원 예정

| MySql  | PostgreSql | JSql   | Oracle | SqlServer |
|--------|------------|--------|--------|-----------|
|&#x2714;|&#x2714;    |&#x2714;|&#x2714;|&#x2714;   |

### Example Query

``` sql
SELECT a, c FROM first_table
UNION ALL
SELECT b, d FROM second_table
```

### Database

----

Database.Table = `sample_db`.`first_table`

Columns = a, c

----

Database.Table = `sample_db`.`second_table`

Columns = b, d

----

### QSI Tree Result
- **[IQsiCompositeTableNode](table_composite_table)**
  - `Sources`
    - **[IQsiDerivedTableNode](table_derived_table)**
      - `Columns`
        - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
          - `Columns`
            - **[IQsiDeclaredColumnNode](column_declared_column)**
              - `Name` = `a`
            - **[IQsiDeclaredColumnNode](column_declared_column)**
              - `Name` = `b`
      - `Source`
        - **[IQsiTableAccessNode](table_table_access)**
          - `Identifier` = `actor`
    - **[IQsiDerivedTableNode](table_derived_table)**
      - `Columns`
        - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
          - `Columns`
            - **[IQsiDeclaredColumnNode](column_declared_column)**
              - `Name` = `c`
            - **[IQsiDeclaredColumnNode](column_declared_column)**
              - `Name` = `d`
      - `Source`
        - **[IQsiTableAccessNode](table_table_access)**
          - `Identifier` = `actor`

### Expected QSI Tree

- **a** (union)
  - **a** (derived)
    - **a**
      - Reference : sample_db.first_table
  - **b** (derived)
    - **b**
      - Reference : sample_db.second_table

- **c** (union)
  - **c** (derived)
    - **c**
      - Reference : sample_db.first_table
  - **d** (derived)
    - **d**
      - Reference : sample_db.second_table

`first_table`과 `second_table`를 합쳤을때

첫번째 컬럼인 a는 `first_table`의 `a` 컬럼과 `second_table`의 `b` 컬럼을 레퍼런스로 가지고 있습니다.

두번째 컬럼인 c는 `first_table`의 `c` 컬럼과 `second_table`의 `d` 컬럼을 레퍼런스로 가지고 있습니다.
