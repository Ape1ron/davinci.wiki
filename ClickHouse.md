# ClickHouse





## 功能总览



- 交互式命令行
- 非交互式命令
- 自动化信息收集



## 交互式命令行



```bash
┌──(root㉿kali)-[~/tools]
└─# ./davinci clickhouse shell -H 192.168.83.129 -P 9000 -u default -p '' --silent
> select version()
+-----------+
| VERSION() |
+-----------+
| 22.1.3.7  |
+-----------+
> exit
```





## 非交互式命令



```bash
┌──(root㉿kali)-[~/tools]
└─# ./davinci clickhouse exec -H 192.168.83.129 -P 9000 -u default -p '' -c 'select version()'
2024/09/07 10:00:54 [info] execute sql: select version()
+-----------+
| VERSION() |
+-----------+
| 22.1.3.7  |
+-----------+
```





## 自动化信息收集

收集逻辑如下：

- 获取版本信息
- 获取数据库用户列表
- 获取数据库列表
- 遍历数据库获取所有表（自动排除自带的库）
- 获取每张表的结构，数据量以及前5行数据



```bash
┌──(root㉿kali)-[~/tools]
└─# ./davinci clickhouse auto_gather  -H 192.168.83.129 -P 9000 -u default -p ''
2024/09/07 10:01:42 [info] get version
2024/09/07 10:01:42 [info] execute sql: select version();
+-----------+
| VERSION() |
+-----------+
| 22.1.3.7  |
+-----------+
2024/09/07 10:01:42 [info] get users
2024/09/07 10:01:42 [info] execute sql: select * from system.users;
+---------+--------------------------------------+-----------------+--------------------+-------------+---------+------------+-------------------+-----------------+-------------------+--------------------+----------------------+--------------+---------------+-----------------+------------------+
|  NAME   |                  ID                  |     STORAGE     |     AUTH TYPE      | AUTH PARAMS | HOST IP | HOST NAMES | HOST NAMES REGEXP | HOST NAMES LIKE | DEFAULT ROLES ALL | DEFAULT ROLES LIST | DEFAULT ROLES EXCEPT | GRANTEES ANY | GRANTEES LIST | GRANTEES EXCEPT | DEFAULT DATABASE |
+---------+--------------------------------------+-----------------+--------------------+-------------+---------+------------+-------------------+-----------------+-------------------+--------------------+----------------------+--------------+---------------+-----------------+------------------+
| default | 94309d50-4f52-5250-31bd-74fecac179db | users.xml       | plaintext_password | {}          |         |            |                   |                 |                   |                    |                      |              |               |                 |                  |
| test    | b6450640-afce-5fb8-f6bc-82c23a984190 | local directory | sha256_password    | {}          |         |            |                   |                 |                   |                    |                      |              |               |                 |                  |
+---------+--------------------------------------+-----------------+--------------------+-------------+---------+------------+-------------------+-----------------+-------------------+--------------------+----------------------+--------------+---------------+-----------------+------------------+
2024/09/07 10:01:42 [info] get databases
2024/09/07 10:01:42 [info] execute sql: show databases;
+--------------------+
|        NAME        |
+--------------------+
| INFORMATION_SCHEMA |
| default            |
| information_schema |
| system             |
+--------------------+
2024/09/07 10:01:42 [info] exclude databbase(built-in): information_schema,default,system
```

