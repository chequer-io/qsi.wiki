# Feature: Hidden Column Compilation

숨겨진 컬럼을 추적하는 기능을 제공합니다.

TODO: IncludeInvisibleColumns이 true가 되는 조건 확인

## Supported Language

&#x2714; = 지원하는 기능  
&#x274C; = 지원하지 않는 기능  
&#x26A0; = 지원 예정

| MySql  | PostgreSql | JSql   | Oracle | SqlServer |
|--------|------------|--------|--------|-----------|
|&#x274C;|&#x2714;    |&#x274C;|&#x274C;|&#x274C;   |

## Case 01. PostgreSql

### Example Query

``` sql
-- Postgres
SELECT * FROM sample_table
```

### Database

----

Database.Table = `sample_db`.`sample_table`

Columns

`sample_column1`

`sample_column2`

----

### QSI Tree Result

- **[IQsiDerivedTableNode](table_derived_table)**
  - `Columns`
    - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
      - `Columns`
        - **[IQsiDeclaredColumnNode](column_declared_column)**
          - `Name` = `cmin`
        - **[IQsiDeclaredColumnNode](column_declared_column)**
          - `Name` = `cmax`
        - **[IQsiDeclaredColumnNode](column_declared_column)**
          - `Name` = `oid`
        - **[IQsiAllColumnNode](column_all_column)**
          - `IncludeInvisibleColumns` = `False`
  - `Source`
    - **[IQsiTableAccessNode](table_table_access)**
      - `Identifier` = `sample_table`

### Expected QSI Tree

- **cmin** (derived)
  - **cmin**
    - Refernce : sample_db.sample_table

- **cmax** (derived)
  - **cmax**
    - Refernce : sample_db.sample_table

- **oid** (derived)
  - **oid**
    - Refernce : sample_db.sample_table
    
- **sample_column1** (derived)
  - **sample_column1**
    - Refernce : sample_db.sample_table

- **sample_column1** (derived)
  - **sample_column1**
    - Refernce : sample_db.sample_table
    
실제 `sample_table`에는 `sample_column1`과 `sample_column2` 밖에 없지만 Postgres 기준 숨겨진 Column이 존재하므로 `cmin`, `cmax`, `oid` 컬럼이 추적이 가능합니다.