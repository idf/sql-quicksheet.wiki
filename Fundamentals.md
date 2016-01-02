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

Query logs
```
SHOW ENGINE INNODB STATUS;
```

## Config File Format
`~/.<name>.cnf`
```
[client]
user=<..>
password=<..>
host=localhost
```