## DB setups
**Encoding**. Pay attention to database encoding. Ensure the encoding is `utf-8`; otherwise the length of `varchar` and others will be different. 

## Using Config File 
```
mysql --defaults-file=~/.mycnf.cnf
```

## Config File Format
`~/.<name>.cnf`
```
[client]
user=<..>
password=<..>
host=localhost
```