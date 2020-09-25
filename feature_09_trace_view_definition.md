# Feature: Trace View Definition

만약 추적할 대상이 View일 경우 View의 정의를 통해서 실제 레퍼런스를 가져오는 기능을 제공합니다.

## Supported Language

&#x2714; = 지원하는 기능  
&#x274C; = 지원하지 않는 기능  
&#x26A0; = 지원 예정

| MySql  | PostgreSql | JSql   | Oracle | SqlServer |
|--------|------------|--------|--------|-----------|
|&#x2714;|&#x2714;    |&#x2714;|&#x2714;|&#x2714;   |

### Example Query

``` sql
SELECT * FROM sample_view
```

### Database

----

Database.Table = `sample_db`.`sample_table`

Columns

`sample_column1`

`sample_column2`

----

Database.View = `sample_db`.`sample_view` => `sample_db`.`sample_table`

Columns

`sample_table`.`sample_column1` - Alias: `view_column1`

`sample_table`.`sample_column2` - Alias: `view_column2`

----

### QSI Tree Result

- **[IQsiDerivedTableNode](table_derived_table)**
  - `Columns`
    - **[IQsiColumnsDeclarationNode](interface_columns_declaration)**
      - `Columns`
        - **[IQsiAllColumnNode](column_all_column)**
  - `Source`
    - **[IQsiTableAccessNode](table_table_access)**
      - `Identifier` = `sample_view`

### Expected QSI Tree

- **view_column1** (derived)
  - **view_column1**
    - Refernce : sample_db.sample_view
    - **view_column1** (derived)
      - **sample_column1**
        - Reference : sample_db.sample_table

- **view_column2** (derived)
  - **view_column2**
    - Refernce : sample_db.sample_view
    - **view_column2** (derived)
      - **sample_column2**
        - Reference : sample_db.sample_table

`sample_view`를 추적하기 위해서는 실제 `sample_table`의 정의를 가져오게 됩니다.

`sample_table`에는 `sample_column1`과 `sample_column2`가 있지만 각각 해당 컬럼은 `view_column1`과 `view_column2`로 별칭이 지정되어 있으므로 `view_column1`, `view_column2`안에 실제 `sample_table`의 레퍼런스가 잡히게 됩니다.
