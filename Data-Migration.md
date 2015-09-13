# Dump
## Dump
```bash
# table
mysqldump --defaults-file=~/.<name>.cnf <db_name> <table1> <table2> ... > ~/sql-backup.sql
# entire 
mysqldump --defaults-file=~/.<name>.cnf --single-transaction <db_name> | gzip > "$file"
```
## Load Dump
```bash
mysql -u <user> -p<pswd> <db_name> < path/to/sql-backup.sql
```

## Dump to Files
```sql
SELECT <col>
FROM <table>
WHERE id=<id>
INTO OUTFILE '<file_path>'
LINES TERMINATED BY '\n';
```

# Bulk Insert
```sql
INSERT INTO t_name (col1, col2)
SELECT t1.col1, t1.col2
FROM t1
INNER JOIN t2
ON t1.id=t2.id;
```
Pay attention to lock table memory issue: `Error code 1206: The number of locks exceeds the lock table size`. To solve this issue:

1. Insert/adjust `innodb_buffer_pool_size=256MB` in `etc/mysql/my.cnf`, and restart servers
1. Lock table during the query
1. Break down the insertion into multiple commits by chunk, specially helpful when the server's memory is limited to MBs. 

# Lock Table
Lock the entire table rather than the default row-level lock. 
```sql
SET @@AUTOCOMMIT=0;
LOCK TABLES t1 WRITE, t2 READ, t3 READ;
...
UNLOCK TABLES;
```


# Drop Table By Prefix
[stackoverflow](http://stackoverflow.com/questions/5268936/mysqldump-only-tables-with-certain-prefix-mysqldump-wildcards)

```bash
mysql -h localhost -u <user> -p<pswd> -N information_schema -e "select table_name from tables where table_schema = '<db_name>' and table_name like '<table_prefix>_%';" > tables.txt 
```

```bash 
cat tables.txt | xargs -I"{}" mysql <db_name> -e "DROP TABLE {}
```

## Uncheck foreign key constraints  
```sql
SET FOREIGN_KEY_CHECKS=0;
...
SET FOREIGN_KEY_CHECKS=1;
```