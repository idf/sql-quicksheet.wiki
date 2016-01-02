## DB setups
**Encoding**. Pay attention to database encoding. Ensure the encoding is `utf-8`; otherwise the length of `varchar` and others will be different. 

## Using Config File 
```
mysql --defaults-file=~/.mycnf.cnf
```

## See log files
```
ls -l `pgrep mysqld | sed 's@.*@/proc/&/fd/@'` | grep log
```

## Query logs
If the db error information is not enough in application, you should go to db itself:
```
SHOW ENGINE INNODB STATUS;
```

For example, you can get FK error information:
```
------------------------
LATEST FOREIGN KEY ERROR
------------------------
2016-01-01 00:00:00 7f65d2fb3700 Error in foreign key constraint of table test_xxx/#sql-4b7_cdf:
 FOREIGN KEY (`session_id`) REFERENCES `session` (`session_key`):
Cannot resolve table name close to:
 (`session_key`)
```


## Config File Format
`~/.<name>.cnf`
```
[client]
user=<..>
password=<..>
host=localhost
```