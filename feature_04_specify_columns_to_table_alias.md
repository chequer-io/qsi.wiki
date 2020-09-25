# Feature: Specify columns to table alias

Table Alias에 Column 이름을 지정하는 기능입니다.

## Supported Language

&#x2714; = 지원하는 기능  
&#x274C; = 지원하지 않는 기능  
&#x26A0; = 지원 예정

| MySql  | PostgreSql | JSql   | Oracle | SqlServer |
|--------|------------|--------|--------|-----------|
|&#x274C;|&#x2714;    |&#x2714;|&#x274C;|&#x274C;   |

### Example Query

``` sql
SELECT * FROM (SELECT * FROM sample_table) AS alias(a, b)
```

### Database

----

Database.Table = `sample_db`.`sample_table`

Columns = sample_column1, sample_column2

----

### QSI Tree Result

### Expected QSI Tree
