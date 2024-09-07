# MongoDB



## 功能总览



- 交互式命令行
- 非交互式命令
- 自动化信息收集



工具只内置了MongoDB几种常用的命令，用于收集信息等目的：

```
> help
customize mongodb shell,support special mongo command use for info gather
show {something}                 'show databases'/'show dbs': Print a list of all available databases.
                                 'show collections'/'show tables': Print a list of all collections for current database.
                                 'show users': Print a list of all users for current database.
use {db_name}                    set current database
db                               get current database
db.{col_name}.find()             mongsh find command,support sort,limit and size options
                                 e.g. db.mycol.find()
                                 e.g. db.mycol.find().size()
                                 e.g. db.mycol.find({"field_name":{"$regex": "my_regex"}})
                                 e.g. db.mycol.find().limit(5)
                                 e.g. db.mycol.find().sort({"_id":-1}).limit(5)
db.{col_name}.findOne()          mongsh findOne command,support sort options
                                 e.g. db.mycol.findOne()
                                 e.g. db.mycol.findOne({"field_name":{"$regex": "my_regex"}})
                                 e.g. db.mycol.findOne().sort({"_id":-1})
version                          mongodb version
help                             help info
exit                             exit shell
```



如要使用完整的功能，建议使用官方客户端：[MongoDB Shell Download | MongoDB](https://www.mongodb.com/try/download/shell)





## 交互式命令行



```bash
┌──(root㉿kali)-[~/tools]
└─# ./davinci mongo shell -H 192.168.83.129 -u admin -p 123456
2024/09/07 11:25:21 [info] connecting target...
> show dbs;
2024/09/07 11:25:40 [info] get databases:
+--------+----------+
|  NAME  |   SIZE   |
+--------+----------+
| admin  | 100.00kb |
| config | 108.00kb |
| local  | 72.00kb  |
| test   | 72.00kb  |
+--------+----------+
> use test;
current database : test
> show tables;
2024/09/07 11:25:53 [info] get collections: [test]
+------+
| NAME |
+------+
| c1   |
+------+
> db.c1.find().size()
+------+
| SIZE |
+------+
|   13 |
+------+
> db.c1.findOne()
+---------------------------------------------+
|                   RESULT                    |
+---------------------------------------------+
| {"_id":                                     |
| {"$oid":"66da6c019bb03fa83f5e739c"},"name": |
| "Alice","age": {"$numberInt":"25"},"city":  |
| "Paris"}                                    |
+---------------------------------------------+
> db.c1.find().limit(3)
+---------------------------------------------------------------------------+
|                                  RESULT                                   |
+---------------------------------------------------------------------------+
| {"_id":"66da6c019bb03fa83f5e739c","age":25,"city":"Paris","name":"Alice"} |
| {"_id":"66da6c019bb03fa83f5e739d","age":22,"city":"Berlin","name":"Bob"}  |
| {"_id":"66da6c809bb03fa83f5e739e","address":"Address                      |
| jthvoo","age":90,"name":"q9c7w"}                                          |
+---------------------------------------------------------------------------+
> db.c1.find({"name":{"$regex":"B.*"}})
+--------------------------------------------------------------------------+
|                                  RESULT                                  |
+--------------------------------------------------------------------------+
| {"_id":"66da6c019bb03fa83f5e739d","age":22,"city":"Berlin","name":"Bob"} |
| {"_id":"66da700c9bb03fa83f5e73a8","age":22,"city":"Berlin","name":"Bbq"} |
+--------------------------------------------------------------------------+
> db.c1.find({"name":{"$regex":"Bob"}})
+--------------------------------------------------------------------------+
|                                  RESULT                                  |
+--------------------------------------------------------------------------+
| {"_id":"66da6c019bb03fa83f5e739d","age":22,"city":"Berlin","name":"Bob"} |
+--------------------------------------------------------------------------+
> db.c1.find({"name":{"$regex": "B.*"}}).sort({"_id":-1})
+--------------------------------------------------------------------------+
|                                  RESULT                                  |
+--------------------------------------------------------------------------+
| {"_id":"66da700c9bb03fa83f5e73a8","age":22,"city":"Berlin","name":"Bbq"} |
| {"_id":"66da6c019bb03fa83f5e739d","age":22,"city":"Berlin","name":"Bob"} |
+--------------------------------------------------------------------------+
> db.c1.find({"name":{"$regex": "B.*"}}).sort({"_id":-1}).limit(1)
+--------------------------------------------------------------------------+
|                                  RESULT                                  |
+--------------------------------------------------------------------------+
| {"_id":"66da700c9bb03fa83f5e73a8","age":22,"city":"Berlin","name":"Bbq"} |
+--------------------------------------------------------------------------+
> exit
```





## 非交互式命令



```bash
┌──(root㉿kali)-[~/tools]
└─# ./davinci mongo exec -H 192.168.83.129 -u admin -p 123456 -c "show dbs;"
2024/09/07 11:26:59 [info] connecting target...
2024/09/07 11:26:59 [info] get databases:
+--------+----------+
|  NAME  |   SIZE   |
+--------+----------+
| admin  | 100.00kb |
| config | 108.00kb |
| local  | 72.00kb  |
| test   | 72.00kb  |
+--------+----------+

┌──(root㉿kali)-[~/tools]
└─# ./davinci mongo exec -H 192.168.83.129 -u admin -p 123456 -c "show tables" -d "test"
2024/09/07 11:27:11 [info] connecting target...
2024/09/07 11:27:11 [info] get collections: [test]
+------+
| NAME |
+------+
| c1   |
+------+

┌──(root㉿kali)-[~/tools]
└─# ./davinci mongo exec -H 192.168.83.129 -u admin -p 123456  -d "test" -c "db.c1.find().size()"
2024/09/07 11:27:35 [info] connecting target...
+------+
| SIZE |
+------+
|   13 |
+------+
```





## 自动化信息收集

收集逻辑如下：

- 获取版本信息
- 获取数据库用户列表
- 获取数据库列表
- 遍历数据库获取所有表（自动排除自带的库）
- 获取表的数据总量以及前5行数据



```bash
┌──(root㉿kali)-[~/tools]
└─# ./davinci mongo auto_gather -H 192.168.83.129 -u admin -p 123456
2024/09/07 11:31:15 [info] connecting target...
2024/09/07 11:31:16 [info] get version
+---------+
| VERSION |
+---------+
| 7.0.14  |
+---------+
2024/09/07 11:31:16 [info] get users
+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
|                                                                                                                                                                                                                                                                       USER                                                                                                                                                                                                                                                                        |
+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| {"_id":"admin.admin","credentials":{"SCRAM-SHA-1":{"iterationCount":10000,"salt":"BBMPXsT64rVxvHJTpP3ufA==","serverKey":"rd6OTxurBds0gWTqa7ayJdZs2YU=","storedKey":"cg7LjK534/Nx6hL/oyAae1xztUo="},"SCRAM-SHA-256":{"iterationCount":15000,"salt":"OCfeDfGpTXHUz63XTrbswcD6hJqEeBGfqod1AA==","serverKey":"KVXUzbBbd90/Nn2P+58knDUExJX6zN6573+idVxZUJs=","storedKey":"vf4hs9I+qgdOjSjeYpQcQx4byCwMqE8d9mcdeY0Azu8="}},"db":"admin","roles":[{"db":"admin","role":"root"}],"user":"admin","userId":{"Subtype":4,"Data":"p+a9/I8dQ/ORHYWKMh+H9g=="}} |
+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
2024/09/07 11:31:16 [info] get databases:
+--------+----------+
|  NAME  |   SIZE   |
+--------+----------+
| admin  | 100.00kb |
| config | 108.00kb |
| local  | 72.00kb  |
| test   | 72.00kb  |
+--------+----------+
2024/09/07 11:31:16 [info] exclude databbase(built-in): admin,local,config
2024/09/07 11:31:16 [info] get collections: [test]
+------+
| NAME |
+------+
| c1   |
+------+
2024/09/07 11:31:16 [info] get documents size  [c1]
+------+
| SIZE |
+------+
|   13 |
+------+
2024/09/07 11:31:16 [info] get first 5 documents [c1]
+---------------------------------------------------------------------------+
|                                  RESULT                                   |
+---------------------------------------------------------------------------+
| {"_id":"66da6c019bb03fa83f5e739c","age":25,"city":"Paris","name":"Alice"} |
| {"_id":"66da6c019bb03fa83f5e739d","age":22,"city":"Berlin","name":"Bob"}  |
| {"_id":"66da6c809bb03fa83f5e739e","address":"Address                      |
| jthvoo","age":90,"name":"q9c7w"}                                          |
| {"_id":"66da6c809bb03fa83f5e739f","address":"Address                      |
| z97pfi","age":79,"name":"44s7ug"}                                         |
| {"_id":"66da6c809bb03fa83f5e73a0","address":"Address                      |
| gh8chn","age":85,"name":"no6odo"}                                         |
+---------------------------------------------------------------------------+
```

