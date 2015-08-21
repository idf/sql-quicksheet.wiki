# CRUD
## Create
```sql
INSERT INTO table_name (column1, column2)
VALUES (value1, value2);
```
## Read
```sql
SELECT column_name, column_name
FROM table_name;
WHERE condition;
```
## Update
```sql
UPDATE table_name
SET column1=value1, column2=value2
WHERE some_column=some_value;
```
## DELETE
```sql
DELETE FROM table_name
WHERE condition
```
## Join
Find null
```sql
SELECT t1.id FROM <table_name> t1 LEFT OUTER JOIN <table_name> t2 ON t1.id = t2.<fk>_id WHERE t2.<fk>_id IS NULL;
```
# Schema