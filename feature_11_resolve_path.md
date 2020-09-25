# Feature: Resolve Path

테이블 이름에서 전체 경로를 유추하는 기능을 제공합니다.

## Supported Language

&#x2714; = 지원하는 기능  
&#x274C; = 지원하지 않는 기능  
&#x26A0; = 지원 예정

| MySql  | PostgreSql | JSql   | Oracle | SqlServer |
|--------|------------|--------|--------|-----------|
|&#x2714;|&#x2714;    |&#x2714;|&#x2714;|&#x2714;   |

## Case 01. Database.Table

### Example Query

``` sql
SELECT * FROM sample_table
SELECT * FROM sample_db.sample_table
```

### Database

----

Database.Table = `sample_db`.`sample_table`

Columns

`sample_column1`

`sample_column2`

----

해당 쿼리를 실행하면 현재의 데이터베이스를 추적합니다.

따라서, 현재 데이터베이스가 `sample_db` 라는 가정하에

`sample_db`.`sample_table`을 추적할 수 있게 됩니다.

## Case 02. Schema.Database.Table

### Example Query

``` sql
SELECT * FROM sample_table
SELECT * FROM sample_db.sample_table
SELECT * FROM sample_schema.sample_db.sample_table
```

### Database

----

Database.Table = `sample_schema`.`sample_db`.`sample_table`

Columns

`sample_column1`

`sample_column2`

----

해당 쿼리를 실행할 경우 현재 `sample_schema`의 `sample_db`가 현재 스키마, 데이터베이스 일경우 에는 3개의 쿼리 모두 같은 테이블을 추적합니다.


