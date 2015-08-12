# Bulk Insert
```sql
INSERT INTO t_name (col1, col2)
SELECT t1.col1, t1.col2
FROM t1
INNER JOIN t2
ON t1.id=t2.id;
```
Pay attention to lock table memory issue: `ERROR 1206 (HY000): The total number of locks exceeds the lock table size`. To solve this issue:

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
