# ElasticSearch



## 功能总览



- 自动化信息收集

  



## 自动化信息收集



收集逻辑如下：

- 获取所有节点：_cat/nodes?v
- 获取文档数量：_count
- 获取用户列表：_xpack/security/user
- 获取所有索引：_cat/indices?v
- 遍历索引，获取index下的文档数量、mapping、以及前5个文档

关于ElasticSearch的相关概念。可以类比MySQL进行了解：

| **MySQL** | **Elasticsearch** | **说明**                                                     |
| --------- | ----------------- | ------------------------------------------------------------ |
| Table     | Index             | 索引(index)，就是文档的集合，类似数据库的表(table)           |
| Row       | Document          | 文档（Document），就是一条条的数据，类似数据库中的行（Row），文档都是JSON格式 |
| Column    | Field             | 字段（Field），就是JSON文档中的字段，类似数据库中的列（Column） |
| Schema    | Mapping           | Mapping（映射）是索引中文档的约束，例如字段类型约束。类似数据库的表结构（Schema） |

参考：[elasticsearch与mysql概念对比](https://blog.csdn.net/qq_41264674/article/details/120887911)



使用方式：

```bash
┌──(root㉿kali)-[~/tools]
└─# ./davinci es  auto_gather -U http://192.168.83.129:9200 -u elastic -p 123456
2024/09/07 09:38:09 [info] GET /
2024/09/07 09:38:10 [info] cluster info
2024/09/07 09:38:10 [info] GET /_cat/nodes?v
+------------+--------------+-------------+-----+---------+---------+----------+-----------+--------+--------------+
|     IP     | HEAP PERCENT | RAM PERCENT | CPU | LOAD 1M | LOAD 5M | LOAD 15M | NODE ROLE | MASTER |     NAME     |
+------------+--------------+-------------+-----+---------+---------+----------+-----------+--------+--------------+
| 172.17.0.3 |           63 |          85 |  36 |    0.24 |    0.90 |     0.58 | dilm      | *      | 1b7b337a7c4c |
+------------+--------------+-------------+-----+---------+---------+----------+-----------+--------+--------------+
2024/09/07 09:38:10 [info] doc count
2024/09/07 09:38:10 [info] GET /_count
{
  "count": 6,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  }
}
2024/09/07 09:38:10 [info] try get users,api only enabled when the auth mode open
2024/09/07 09:38:10 [info] GET /_xpack/security/user
{
  "elastic": {
    "username": "elastic",
    "roles": [
      "superuser"
    ],
    "full_name": null,
    "email": null,
    "metadata": {
      "_reserved": true
    },
    "enabled": true
  }
  ...
}
2024/09/07 09:38:11 [info] get all indices
2024/09/07 09:38:11 [info] GET /_cat/indices?v
+--------+--------+-------------+------------------------+-----+-----+------------+--------------+------------+----------------+
| HEALTH | STATUS |    INDEX    |          UUID          | PRI | REP | DOCS COUNT | DOCS DELETED | STORE SIZE | PRI STORE SIZE |
+--------+--------+-------------+------------------------+-----+-----+------------+--------------+------------+----------------+
| green  | open   | .security-7 | cWcKashETQ6Uk1XskmesBg |   1 |   0 |          6 |            0 | 19.5kb     | 19.5kb         |
+--------+--------+-------------+------------------------+-----+-----+------------+--------------+------------+----------------+
2024/09/07 09:38:11 [info] doc count in: .security-7
2024/09/07 09:38:11 [info] GET /.security-7/_count
{
  "count": 6,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  }
}
2024/09/07 09:38:11 [info] get  index mapping: .security-7
2024/09/07 09:38:11 [info] GET /.security-7/_mapping
{
  ".security-7": {
    "mappings": {
      ...
    }
  }
}
2024/09/07 09:38:11 [info] get first 5 document in: .security-7
2024/09/07 09:38:11 [info] GET /.security-7/_search?size=5
{
  "took": 12,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 6,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": ".security-7",
        "_type": "_doc",
        "_id": "reserved-user-apm_system",
        "_score": 1.0,
        "_source": {
          "password": "$2a$10$K9A9h.pWYZgGNW7jsxUtNeYCoOffiE9qsodFS.o0QSVA7qFjXy2Zm",
          "enabled": true,
          "type": "reserved-user"
        }
      },
      ...
    ]
  }
}
```



elasticsearch默认是无认证的：

```bash
./davinci es  auto_gather -U http://192.168.83.129:9200
```



在调用其他接口前，工具会先判断是否通过了elasticsearch认证，判断为认证不通过则不会调用后续接口。如果你不想由工具判断是否开启认证，可以使用`--force`参数，这样无论是否通过认证都会尝试调用信息收集的所有接口。

```bash
./davinci es  auto_gather -U http://192.168.83.129:9200 --force
```


