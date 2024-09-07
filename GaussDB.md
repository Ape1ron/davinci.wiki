# GaussDB



## 功能总览



- 交互式命令行
- 非交互式命令
- 自动化信息收集



## 交互式命令行



```bash
┌──(root㉿kali)-[~/tools]
└─# ./davinci gaussdb shell  -H 192.168.83.129 -P 5433 -p 123456
> select version()
2024/09/07 10:12:36 [info] execute sql: select version()
+--------------------------------+
|            VERSION             |
+--------------------------------+
| (openGauss 5.0.3 build         |
| 89d144c2) compiled at          |
| 2024-07-31 21:24:08            |
| commit 0 last mr   on          |
| x86_64-unknown-linux-gnu,      |
| compiled by g++ (GCC) 7.3.0,   |
| 64-bit                         |
+--------------------------------+
```





## 非交互式命令



```
┌──(root㉿kali)-[~/tools]
└─# ./davinci gaussdb exec  -H 192.168.83.129 -P 5433 -p 123456 -c "select version()"
2024/09/07 10:15:12 [info] execute sql: select version()
+--------------------------------+
|            VERSION             |
+--------------------------------+
| (openGauss 5.0.3 build         |
| 89d144c2) compiled at          |
| 2024-07-31 21:24:08            |
| commit 0 last mr   on          |
| x86_64-unknown-linux-gnu,      |
| compiled by g++ (GCC) 7.3.0,   |
| 64-bit                         |
+--------------------------------+
```





## 自动化信息收集



收集逻辑如下：

- 获取版本信息
- 获取数据库用户列表
- 获取database列表
- 遍历database获取所有schema（自动排除自带的database）
- 遍历所有schema获取所有table（自动排除自带的schemas）
- 获取每个table的结构，数据量以及前5行数据



```bash
┌──(root㉿kali)-[~/tools]
└─# ./davinci gaussdb auto_gather  -H 192.168.83.129 -P 5433 -p 123456
2024/09/07 10:17:10 [info] get version
2024/09/07 10:17:10 [info] execute sql: select version();
+--------------------------------+
|            VERSION             |
+--------------------------------+
| (openGauss 5.0.3 build         |
| 89d144c2) compiled at          |
| 2024-07-31 21:24:08            |
| commit 0 last mr   on          |
| x86_64-unknown-linux-gnu,      |
| compiled by g++ (GCC) 7.3.0,   |
| 64-bit                         |
+--------------------------------+
2024/09/07 10:17:10 [info] get users
2024/09/07 10:17:10 [info] execute sql: SELECT usename,passwd FROM pg_shadow;
+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| USENAME |                                                                                                                        PASSWD                                                                                                                        |
+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| omm     | sha256d8ad8a26e6df168b79dccdee3619d36f13b0211c570a3da9a9daa06ae95bcfbaa3358b0204a6f9cd43a154d67df529c2b1b47078721a6fc88db20e5b800781e65ebfc06eebd8f932b9ea96aa2606f29ccc7a2dd7d3968dca2718ef03f021d2a4ecdfecefade                                    |
| gaussdb | sha2564f448d578f327f2c68e1de95eade0a9b92ef46c23988dc0acb11623ae801e971c183eb7480276eb0cac28dbd681daa0e36f12f44e85e2d077fdeeeec7d525a3e658b2204fed4229fab129fe2171d999200f79fef330d51641d0914d87381ea6emd5782465d69679f6e3bbeb8b35af4fd570ecdfecefade |
+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
2024/09/07 10:17:10 [info] get databases
2024/09/07 10:17:10 [info] execute sql: SELECT datname FROM pg_catalog.pg_database;
+-----------+
|  DATNAME  |
+-----------+
| template1 |
| omm       |
| template0 |
| postgres  |
+-----------+
2024/09/07 10:17:10 [info] exclude database(built-in): template1,template0
2024/09/07 10:17:10 [info] get current database
2024/09/07 10:17:10 [info] execute sql: select current_database();
+------------------+
| CURRENT DATABASE |
+------------------+
| omm              |
+------------------+
2024/09/07 10:17:10 [info] get database size: omm
2024/09/07 10:17:10 [info] execute sql: SELECT pg_size_pretty( pg_database_size('omm') );
+----------------+
| PG SIZE PRETTY |
+----------------+
| 12 MB          |
+----------------+
2024/09/07 10:17:10 [info] get schemas
2024/09/07 10:17:10 [info] execute sql: SELECT schema_name,catalog_name,sql_path FROM information_schema.schemata;
+--------------------+--------------+----------+
|    SCHEMA NAME     | CATALOG NAME | SQL PATH |
+--------------------+--------------+----------+
| pg_toast           | omm          |          |
| cstore             | omm          |          |
| pkg_service        | omm          |          |
| dbe_perf           | omm          |          |
| snapshot           | omm          |          |
| blockchain         | omm          |          |
| pg_catalog         | omm          |          |
| public             | omm          |          |
| sqladvisor         | omm          |          |
| dbe_pldebugger     | omm          |          |
| dbe_pldeveloper    | omm          |          |
| dbe_sql_util       | omm          |          |
| information_schema | omm          |          |
| db4ai              | omm          |          |
+--------------------+--------------+----------+
2024/09/07 10:17:10 [info] exclude schemas(built-in): pg_toast,cstore,pkg_service,dbe_perf,snapshot,blockchain,pg_catalog,sqladvisor,dbe_pldebugger,dbe_pldeveloper,dbe_sql_util,information_schema,db4ai
2024/09/07 10:17:10 [info] [info] get tables in public
2024/09/07 10:17:10 [info] execute sql: SELECT table_name from information_schema.tables where table_schema='public'
+------------+
| TABLE NAME |
+------------+
+------------+
2024/09/07 10:17:10 [info] get current database
2024/09/07 10:17:10 [info] execute sql: select current_database();
+------------------+
| CURRENT DATABASE |
+------------------+
| postgres         |
+------------------+
2024/09/07 10:17:10 [info] get database size: postgres
2024/09/07 10:17:10 [info] execute sql: SELECT pg_size_pretty( pg_database_size('postgres') );
+----------------+
| PG SIZE PRETTY |
+----------------+
| 12 MB          |
+----------------+
2024/09/07 10:17:10 [info] get schemas
2024/09/07 10:17:10 [info] execute sql: SELECT schema_name,catalog_name,sql_path FROM information_schema.schemata;
+--------------------+--------------+----------+
|    SCHEMA NAME     | CATALOG NAME | SQL PATH |
+--------------------+--------------+----------+
| pg_toast           | postgres     |          |
| cstore             | postgres     |          |
| pkg_service        | postgres     |          |
| dbe_perf           | postgres     |          |
| snapshot           | postgres     |          |
| blockchain         | postgres     |          |
| pg_catalog         | postgres     |          |
| public             | postgres     |          |
| sqladvisor         | postgres     |          |
| dbe_pldebugger     | postgres     |          |
| dbe_pldeveloper    | postgres     |          |
| dbe_sql_util       | postgres     |          |
| information_schema | postgres     |          |
| db4ai              | postgres     |          |
| gaussdb            | postgres     |          |
+--------------------+--------------+----------+
2024/09/07 10:17:10 [info] exclude schemas(built-in): pg_toast,cstore,pkg_service,dbe_perf,snapshot,blockchain,pg_catalog,sqladvisor,dbe_pldebugger,dbe_pldeveloper,dbe_sql_util,information_schema,db4ai
2024/09/07 10:17:10 [info] [info] get tables in public
2024/09/07 10:17:10 [info] execute sql: SELECT table_name from information_schema.tables where table_schema='public'
+------------+
| TABLE NAME |
+------------+
+------------+
2024/09/07 10:17:10 [info] [info] get tables in gaussdb
2024/09/07 10:17:10 [info] execute sql: SELECT table_name from information_schema.tables where table_schema='gaussdb'
+------------+
| TABLE NAME |
+------------+
+------------+
```


## todo



GaussDB/openGauss都是基于PostgreSQL演进而来的，理论上部分PostgreSQL的利用方式在GaussDB也能适用。

但笔者暂时未在GaussDB做过细致的复现，先把利用方式验证和迁移记录到todo事项。