---
layout: post
title: "Elasticsearch 6.7 日志检索实战：通配符索引、时间排序、Scroll 深分页与上下文排查"
date: 2025-11-22
tags: [Elasticsearch]
---

- https://chatgpt.com/share/6b050292-037c-83e9-a6d7-aaf91406961c
- https://chatgpt.com/share/6b0502bc-984c-83e9-a7cf-a2f71a478f49


# Elasticsearch 6.7 日志检索实战：通配符索引、时间排序、Scroll 深分页与上下文排查

## 1. 背景与需求

在日常运维和日志排查过程中，经常需要通过 Elasticsearch REST API 查询 Nginx 日志。

本次实际业务场景如下：

- Elasticsearch 版本：6.7
- 索引命名规则：`nginx-proxy-YYYY.MM.dd`
- 索引数量：约 31 个，按天创建
- 集群架构：分片集群
- 查询入口：Kibana Dev Tools / Elasticsearch REST API

例如，当前存在以下索引：

```
nginx-proxy-2026.10.20
nginx-proxy-2026.10.21
nginx-proxy-2026.10.22
...
nginx-proxy-2026.11.19
```

需要实现以下查询需求：

1. 查询所有符合命名规则的索引。
2. 根据 `domain`、`uripath`、`request_body` 筛选日志。
3. 只返回指定的三个业务字段。
4. 返回记录所属的 Elasticsearch 索引名称 `_index`。
5. 根据日志时间倒序排列。
6. 支持分页查询，直到获取所有符合条件的记录。
7. 解决 Scroll Context 数量过多产生的弃用警告。

---

## 2. 如何确定 Elasticsearch 的具体索引

首先需要理解 Kibana 和 Elasticsearch 中索引名称的区别。

### 2.1 Index Pattern / Data View 与 Elasticsearch Index

Kibana 中配置的 Index Pattern（新版称为 Data View）可能是一个通配符表达式，例如：

```
nginx-proxy-*
```

它可能匹配多个 Elasticsearch 物理索引：

```
nginx-proxy-2026.11.01
nginx-proxy-2026.11.02
nginx-proxy-2026.11.03
```

因此，Kibana 中看到的索引模式不一定对应一个具体索引。

### 2.2 查询所有索引

使用 `_cat/indices`：

```
GET /_cat/indices?v
```

只查询指定前缀：

```
GET /_cat/indices/nginx-proxy-*?v
```

返回结果中的 `index` 列就是具体索引名称。

### 2.3 使用 \_resolve/index 查询索引

Elasticsearch 提供了专门的索引解析 API：

```
GET /_resolve/index/nginx-proxy-*
```

可以查看匹配的：

- indices：具体物理索引
- aliases：索引别名
- data_streams：数据流

注意：`_resolve/index` 是 Elasticsearch 7.9 引入的接口，**ES 6.7 不支持该 API**。

因此，在 ES 6.7 中，建议使用：

```
GET /_cat/indices/nginx-proxy-*?v
```

### 2.4 直接使用通配符查询

实际上，不需要先获取所有物理索引名称。

Elasticsearch 支持直接通过通配符访问多个索引：

```
POST /nginx-proxy-*/_search
```

ES 会自动对所有匹配的索引执行查询。

这是按日期创建索引的日志系统中非常常见的使用方式。

---

## 3. 按时间顺序查询索引

索引名称本身包含日期：

```
nginx-proxy-2026.11.05
nginx-proxy-2026.11.06
nginx-proxy-2026.11.07
```

可以直接按照索引名称排序。

### 3.1 按索引名称升序

```
GET /_cat/indices/nginx-proxy-*?v&s=index:asc
```

结果：

```
nginx-proxy-2026.11.05
nginx-proxy-2026.11.06
nginx-proxy-2026.11.07
```

### 3.2 按索引名称降序

```
GET /_cat/indices/nginx-proxy-*?v&s=index:desc
```

结果：

```
nginx-proxy-2026.11.07
nginx-proxy-2026.11.06
nginx-proxy-2026.11.05
```

由于日期使用固定长度的 `YYYY.MM.dd` 格式，因此字符串字典序与日期顺序一致。

### 3.3 按 ES 实际创建时间排序

如果希望按照索引在 Elasticsearch 中的实际创建时间排序，可以使用 `creation.date`：

```
GET /_cat/indices/nginx-proxy-*?v&s=creation.date:desc
```

也可以指定返回字段：

```
GET /_cat/indices/nginx-proxy-*?v&h=health,status,index,creation.date,docs.count,store.size&s=creation.date:desc
```

两种排序的区别：

| 排序字段          | 含义          | 适用场景         |
| ------------- | ----------- | ------------ |
| index         | 按索引名称排序     | 日期命名规范的索引    |
| creation.date | 按索引实际创建时间排序 | 索引可能补建、重建的场景 |

建议：对于日期命名规范的日志索引，直接使用 `index:desc` 即可。

---

## 4. 组织 Elasticsearch 查询 DSL

本次需要根据 Kibana 中的查询条件检索 Nginx 日志。

查询条件：

```
domain: "messenger.qeeq.com"
uripath: "/sendCloud/webhook"
request_body: "event=open"
```

### 4.1 完整查询 DSL

```
POST /nginx-proxy-*/_search
{
  "_source": [
    "domain",
    "uripath",
    "request_body"
  ],
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "domain.keyword": "messenger.qeeq.com"
          }
        },
        {
          "term": {
            "uripath.keyword": "/sendCloud/webhook"
          }
        },
        {
          "match_phrase": {
            "request_body": "event=open"
          }
        }
      ]
    }
  },
  "sort": [
    {
      "@timestamp": {
        "order": "desc"
      }
    }
  ],
  "size": 100
}
```

### 4.2 各个参数的含义

| 参数                  | 作用                |
| ------------------- | ----------------- |
| `_source`           | 控制返回的业务字段         |
| `query.bool.filter` | 多个条件同时满足，不计算相关性得分 |
| `term`              | 精确匹配              |
| `match_phrase`      | 短语匹配              |
| `sort`              | 指定排序规则            |
| `size`              | 指定每次返回的记录数量       |

这里使用 `bool.filter` 而不是 `bool.must`，主要是因为日志查询通常不需要相关性评分。

### 4.3 request_body 的匹配方式

需要特别注意 `request_body` 的字段类型。

如果 `request_body` 是 `text` 类型：

```
{
  "match_phrase": {
    "request_body": "event=open"
  }
}
```

如果 `request_body` 是 `keyword` 类型，并且需要匹配原始字符串中包含 `event=open` 的记录：

```
{
  "wildcard": {
    "request_body": {
      "value": "*event=open*"
    }
  }
}
```

两者区别：

| 查询方式         | 匹配方式      |
| ------------ | --------- |
| match_phrase | 按分词后的短语匹配 |
| wildcard     | 按字符串模式匹配  |

注意：`wildcard` 使用前后通配符可能带来较大的查询开销，尤其是长文本字段。

如果 `request_body` 是结构化 JSON，最好优先考虑将需要检索的 JSON 属性单独映射为字段，而不是对整个请求体进行模糊匹配。

### 4.4 查看字段 Mapping

执行：

```
GET /nginx-proxy-*/_mapping
```

重点检查：

```
domain
uripath
request_body
@timestamp
```

需要确认：

- `domain` 是否为 `keyword`，或者是否存在 `domain.keyword`。
- `uripath` 是否为 `keyword`，或者是否存在 `uripath.keyword`。
- `request_body` 是 `text` 还是 `keyword`。
- 实际时间字段是否为 `@timestamp`。

注意：上述 DSL 中的字段类型和名称需要根据实际 Mapping 调整。

---

## 5. 如何返回 Elasticsearch 索引名称 \_index

Elasticsearch 搜索结果默认会返回以下信息：

```
{
  "_index": "nginx-proxy-2026.11.05",
  "_type": "_doc",
  "_id": "123456",
  "_score": null,
  "_source": {
    "domain": "messenger.qeeq.com",
    "uripath": "/sendCloud/webhook",
    "request_body": "event=open"
  }
}
```

其中：

| 字段        | 含义                |
| --------- | ----------------- |
| `_index`  | 当前记录所属的 ES 索引     |
| `_type`   | 文档类型，ES 6.x 中仍然存在 |
| `_id`     | 文档 ID             |
| `_score`  | 查询相关性得分           |
| `_source` | 文档业务数据            |

如果只需要返回：

```
"_source": [
  "domain",
  "uripath",
  "request_body"
]
```

也不会影响 `_index` 的返回。

因为 `_index` 是 Elasticsearch 搜索结果中的元数据，不属于 `_source`。

因此，不需要额外配置就能获得每条记录所属的实际索引名称。

---

## 6. 时间范围查询

如果需要查询最近 30 天的数据，可以增加 `range` 条件。

```
{
  "range": {
    "@timestamp": {
      "gte": "now-30d",
      "lte": "now"
    }
  }
}
```

完整查询：

```
POST /nginx-proxy-*/_search
{
  "_source": [
    "domain",
    "uripath",
    "request_body"
  ],
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "domain.keyword": "messenger.qeeq.com"
          }
        },
        {
          "term": {
            "uripath.keyword": "/sendCloud/webhook"
          }
        },
        {
          "match_phrase": {
            "request_body": "event=open"
          }
        },
        {
          "range": {
            "@timestamp": {
              "gte": "now-30d",
              "lte": "now"
            }
          }
        }
      ]
    }
  },
  "sort": [
    {
      "@timestamp": {
        "order": "desc"
      }
    }
  ],
  "size": 100
}
```

注意：

1. `now-30d` 表示相对于查询执行时间的最近 30 天。
2. 如果要进行多次分页，建议固定开始时间和结束时间，避免不同分页请求使用不同的时间范围。
3. 时间字段应当使用 Mapping 中真实存在的日期字段。

---

## 7. Elasticsearch 6.7 深分页解决方案

如果符合条件的日志超过 10000 条，单纯使用 `from + size` 会遇到默认深分页限制。

例如：

```
{
  "from": 10000,
  "size": 1000
}
```

默认情况下，Elasticsearch 的 `index.max_result_window` 通常为 10000。

对于需要完整获取大量日志的场景，不建议单纯增加这个限制。

Elasticsearch 6.7 可以使用 Scroll API。

### 7.1 为什么选择 Scroll？

Scroll 适合批量读取大量搜索结果。

它具有以下特点：

- 支持深分页。
- 支持跨多个索引查询。
- 可以按照指定排序获取结果。
- 能够返回 `_index`。
- Scroll Context 可以在分页期间保持初始搜索视图。
- 查询结束后可以主动释放上下文。

需要注意：Scroll 会在相关分片上维护搜索上下文，因此不宜无限制地并发创建 Scroll。

### 7.2 第一次查询

```
POST /nginx-proxy-*/_search?scroll=2m
{
  "size": 1000,
  "_source": [
    "domain",
    "uripath",
    "request_body"
  ],
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "domain.keyword": "messenger.qeeq.com"
          }
        },
        {
          "term": {
            "uripath.keyword": "/sendCloud/webhook"
          }
        },
        {
          "match_phrase": {
            "request_body": "event=open"
          }
        },
        {
          "range": {
            "@timestamp": {
              "gte": "2026-10-20T00:00:00",
              "lt": "2026-11-20T00:00:00"
            }
          }
        }
      ]
    }
  },
  "sort": [
    {
      "@timestamp": {
        "order": "desc"
      }
    }
  ]
}
```

参数说明：

| 参数        | 作用                         |
| --------- | -------------------------- |
| scroll=2m | Scroll Context 空闲有效期为 2 分钟 |
| size=1000 | 每次返回 1000 条                |
| \_source  | 只返回指定的三个业务字段               |
| range     | 固定查询时间范围                   |
| sort      | 按时间倒序                      |

第一次查询成功后，会返回：

```
{
  "_scroll_id": "DnF1ZXJ5VGhlbkZldGNo...",
  "hits": {
    "total": 171,
    "hits": [
      {
        "_index": "nginx-proxy-2026.11.05",
        "_id": "123456",
        "_source": {
          "domain": "messenger.qeeq.com",
          "uripath": "/sendCloud/webhook",
          "request_body": "event=open"
        },
        "sort": [
          1793836800000
        ]
      }
    ]
  }
}
```

这里需要保存：

- `_scroll_id`
- 当前批次的 `hits.hits`

### 7.3 获取下一页

执行：

```
POST /_search/scroll
{
  "scroll": "2m",
  "scroll_id": "上一次响应返回的_scroll_id"
}
```

每次请求都必须使用上一次响应返回的最新 `_scroll_id`。

不要一直使用第一次查询返回的 ID。

重复请求，直到：

```
{
  "hits": {
    "hits": []
  }
}
```

表示已经没有下一批数据。

注意：判断是否结束时，应检查 `hits.hits` 是否为空，而不是仅根据第一次查询返回的 `hits.total` 判断。

### 7.4 主动释放 Scroll Context

查询完成后，主动清理：

```
DELETE /_search/scroll
{
  "scroll_id": [
    "最后一次返回的_scroll_id"
  ]
}
```

建议在 Java 或 PHP 程序中使用 `try-finally`，保证正常结束或发生异常时都尽可能释放 Scroll Context。

---

## 8. Scroll Context 是什么？

Scroll Context 是 Elasticsearch 为 Scroll 分页查询维护的临时搜索上下文。

它并不是索引数据，也不是业务日志。

可以简单理解为：

```
Elasticsearch 原始索引数据
    |
    | 发起 Scroll 查询
    v
创建 Scroll Context
    |
    | 获取第一页
    v
保留查询状态
    |
    | 获取第二页、第三页……
    v
继续保留查询状态
    |
    | 查询完成 / 超时 / 主动清理
    v
释放 Scroll Context
```

### 8.1 Scroll 超时时间

例如：

```
POST /nginx-proxy-*/_search?scroll=2m
```

这里的 `2m` 并不是整个查询任务的总执行时间，而是两次 Scroll 请求之间允许的空闲时间。

| 场景              | 结果         |
| --------------- | ---------- |
| 创建 Scroll 后不再请求 | 空闲 2 分钟后过期 |
| 每隔 1 分钟获取下一页    | 有效期持续刷新    |
| 主动 DELETE       | 立即释放对应上下文  |
| 程序异常退出          | 等待超时自动释放   |

Scroll 超时只会释放临时搜索上下文，不会删除索引，也不会删除日志数据。

---

## 9. Scroll Context 数量超过 500 的弃用警告

在手动执行 Scroll 查询时，曾遇到以下警告：

```
#! Deprecation: Trying to create more than 500 scroll contexts will not be allowed in the next major version by default. You can change the [search.max_open_scroll_context] setting to use a greater default value or lower the number of scrolls that you need to run in parallel.
```

### 9.1 警告含义

这不是查询失败，而是 Elasticsearch 的弃用警告。

它表示集群尝试创建的 Scroll Context 数量超过了 500。

未来主要版本默认不再允许超过 500 个。

需要注意：

**500 指的是 Scroll Context 数量，不是 Scroll 查询请求次数，也不是索引数量。**

### 9.2 为什么只执行一次 Scroll 也可能出现警告？

Elasticsearch 是分片集群。

一次跨多个索引的 Scroll 查询，可能需要在大量分片上维护搜索上下文。

例如：

假设：

- 31 个索引。
- 每个索引 3 个主分片。
- 每个索引 1 个副本分片。

那么：

```
31 × 3 × (1 + 1) = 186 个分片副本
```

如果查询涉及所有这些分片，搜索上下文可能分布在多个节点上。

因此，即使只手动执行了一次 Scroll，也可能涉及大量 Scroll Context。

需要注意：这里的 186 是分片副本总数，不代表必然创建 186 个 Scroll Context。实际数量还取决于查询涉及的分片、分片副本选择以及集群状态。

### 9.3 查看当前搜索上下文数量

执行：

```
GET /_nodes/stats/indices/search
```

可以重点关注：

```
{
  "nodes": {
    "node1": {
      "indices": {
        "search": {
          "open_contexts": 520
        }
      }
    }
  }
}
```

其中：

`open_contexts` 表示当前节点打开的搜索上下文总数。

注意：这个指标不仅包含 Scroll Context，还包含其他搜索上下文，不能直接将它等同于 Scroll Context 数量。

建议使用过滤后的结果：

```
GET /_nodes/stats/indices/search?filter_path=nodes.*.name,nodes.*.indices.search.open_contexts
```

查看各节点的搜索上下文数量。

### 9.4 查看 Scroll 相关配置

```
GET /_cluster/settings?include_defaults=true&flat_settings=true
```

重点关注：

```
search.max_open_scroll_context
```

如果需要修改配置，可以使用：

```
PUT /_cluster/settings
{
  "persistent": {
    "search.max_open_scroll_context": 1000
  }
}
```

但不建议仅仅为了消除警告就盲目提高限制。

应该优先检查是否存在未释放的 Scroll Context，以及是否有过多并发查询。

---

## 10. DELETE Scroll 报错排查

在尝试主动释放 Scroll Context 时，遇到以下报错：

```
{
  "error": {
    "root_cause": [
      {
        "type": "action_request_validation_exception",
        "reason": "Validation Failed: 1: no scroll ids specified;"
      }
    ],
    "type": "action_request_validation_exception",
    "reason": "Validation Failed: 1: no scroll ids specified;"
  },
  "status": 400
}
```

### 10.1 正常的请求方式

```
DELETE /_search/scroll
{
  "scroll_id": [
    "真实的_scroll_id"
  ]
}
```

ES 6.7 的 Clear Scroll API 支持通过请求体传递 Scroll ID 数组。

如果报错，优先检查：

1. 是否复制了完整的 `_scroll_id`。
2. 是否使用了正确的 JSON 请求体。
3. 是否存在空字符串或额外换行。
4. 是否使用了正确的 Scroll ID。
5. 是否请求已经过期。

### 10.2 使用 URL 参数传递 Scroll ID

也可以尝试：

```
DELETE /_search/scroll?scroll_id=真实的_scroll_id
```

如果 Scroll ID 包含特殊字符，应进行 URL 编码。

这种方式可以帮助排查 Kibana Dev Tools 请求体是否正确发送的问题。

### 10.3 清理全部 Scroll Context

如果已经丢失 Scroll ID，并且确认没有其他业务正在执行 Scroll，可以执行：

```
DELETE /_search/scroll/_all
```

这个请求会清理整个集群中的所有 Scroll Context。

**生产环境需要特别谨慎：**

它会影响其他业务正在使用的 Scroll 查询，不应随意执行。

### 10.4 清理后验证

```
GET /_nodes/stats/indices/search?filter_path=nodes.*.name,nodes.*.indices.search.open_contexts
```

观察各节点的 `open_contexts` 是否下降。

---

## 11. 31 个索引和分片集群的排查方法

当索引数量较多时，建议先确认实际索引和分片分布。

### 11.1 查看索引及分片数量

```
GET /_cat/indices/nginx-proxy-*?v&h=index,pri,rep,docs.count
```

重点关注：

- index：索引名称
- pri：主分片数量
- rep：副本数量
- docs.count：文档数量

### 11.2 查看所有分片分布

```
GET /_cat/shards/nginx-proxy-*?v
```

可以检查：

- 分片分配在哪个节点。
- 主分片和副本分片数量。
- 是否存在未分配分片。
- 是否存在分片分布不均衡。

### 11.3 查看集群节点

```
GET /_cat/nodes?v&h=name,ip,node.role
```

了解集群节点数量及角色。

### 11.4 查看各节点搜索上下文

```
GET /_nodes/stats/indices/search?filter_path=nodes.*.name,nodes.*.indices.search.open_contexts
```

结合索引分片数量和节点分布，可以进一步判断是否存在搜索资源压力。

---

## 12. 如何减少 Scroll Context 数量？

针对每天创建一个索引、目前约有 31 个索引的日志场景，可以从以下几个方面优化。

### 12.1 缩小索引查询范围

如果只需要查询最近 7 天，不建议始终查询：

```
POST /nginx-proxy-*/_search?scroll=2m
```

可以直接指定索引：

```
POST /nginx-proxy-2026.11.1*/_search?scroll=2m
```

或者根据日期明确列出需要查询的索引：

```
POST /nginx-proxy-2026.11.13,nginx-proxy-2026.11.14,nginx-proxy-2026.11.15/_search?scroll=2m
```

减少参与查询的索引，可以减少涉及的分片数量。

注意：索引名称过滤与 `range` 时间过滤是两个不同层面的条件。为了保证完整性，两者应根据业务需求配合使用。

### 12.2 控制 Scroll 并发数

不要让大量任务同时创建 Scroll。

对于普通日志查询，可以先从较低的并发量开始，例如 1～5 个，再结合集群实际负载调整。

### 12.3 合理设置 Scroll 有效期

例如：

```
POST /nginx-proxy-*/_search?scroll=1m
```

如果分页请求执行较快，可以适当缩短空闲时间。

但是要保证两次请求之间不会因为网络延迟或处理耗时超过 Scroll 有效期。

### 12.4 主动释放 Scroll

正常完成、程序异常、任务取消时，都应尽可能释放 Scroll Context。

Java / PHP 程序可以通过 `try-finally` 保证清理逻辑执行。

---

## 13. 最终推荐的查询方案

结合本次实际环境：

| 项目               | 推荐方案                          |
| ---------------- | ----------------------------- |
| Elasticsearch 版本 | 6.7                           |
| 索引模式             | `nginx-proxy-*`               |
| 索引数量             | 约 31 个                        |
| 查询方式             | REST API                      |
| 业务过滤             | `bool.filter`                 |
| 精确匹配             | `term`                        |
| 请求体短语匹配          | `match_phrase`                |
| 时间过滤             | `range`                       |
| 返回字段             | `_source`                     |
| 索引名称             | 自动返回 `_index`                 |
| 时间排序             | `@timestamp desc`             |
| 深分页              | Scroll API                    |
| 每页数量             | 1000 条起步                      |
| Scroll 有效期       | 1～2 分钟                        |
| 清理方式             | `DELETE /_search/scroll`      |
| 上下文监控            | `_nodes/stats/indices/search` |

### 完整首次查询模板

```
POST /nginx-proxy-*/_search?scroll=2m
{
  "size": 1000,
  "_source": [
    "domain",
    "uripath",
    "request_body"
  ],
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "domain.keyword": "messenger.qeeq.com"
          }
        },
        {
          "term": {
            "uripath.keyword": "/sendCloud/webhook"
          }
        },
        {
          "match_phrase": {
            "request_body": "event=open"
          }
        },
        {
          "range": {
            "@timestamp": {
              "gte": "2026-10-20T00:00:00",
              "lt": "2026-11-20T00:00:00"
            }
          }
        }
      ]
    }
  },
  "sort": [
    {
      "@timestamp": {
        "order": "desc"
      }
    }
  ]
}
```

### 完整分页流程

```
1. POST /nginx-proxy-*/_search?scroll=2m
   |
   | 获取第一页
   | 保存 _scroll_id
   | 保存 hits.hits
   |
2. POST /_search/scroll
   |
   | 使用最新 _scroll_id
   | 获取下一页
   |
3. 判断 hits.hits 是否为空
   |
   |-- 否：继续请求下一页
   |
   |-- 是：结束分页
   |
4. DELETE /_search/scroll
   |
   | 主动释放 Scroll Context
   |
5. 完成
```

---

## 14. 总结

本次排查涉及 Elasticsearch 6.7 中几个容易混淆的概念：

1. **索引通配符**：`nginx-proxy-*` 可以直接匹配所有日期索引，不需要逐个指定物理索引。
2. **索引排序**：`_cat/indices` 可以通过 `s=index:desc` 按索引名称倒序排列。
3. **字段过滤**：通过 `_source` 控制返回字段，`_index` 等元数据仍然会自动返回。
4. **时间范围**：通过 `range` 限制日志时间范围。
5. **深分页**：ES 6.7 不支持 PIT，批量获取所有记录可以使用 Scroll API。
6. **Scroll Context**：它是临时搜索上下文，不是索引数据；空闲超时后会自动释放。
7. **500 个弃用警告**：需要关注 Scroll Context 数量、并发查询和分片规模，而不是简单认为执行了 500 次查询。
8. **资源清理**：正常情况下主动 DELETE，异常情况下依靠超时释放；清理全部 Scroll 需要谨慎。

对于 ES 6.7 的日志检索场景，推荐采用：

**通配符索引 + bool.filter + range + \_source + 时间倒序 + Scroll 分页 + 主动释放上下文。**

这套方案不需要升级 Elasticsearch，也不需要修改现有索引结构，就能够完成跨日期索引的日志检索和批量数据获取。

---

## 附录：常用 REST API 速查

| 目的           | REST API                                                          |
| ------------ | ----------------------------------------------------------------- |
| 查询所有索引       | `GET /_cat/indices?v`                                             |
| 查询指定索引       | `GET /_cat/indices/nginx-proxy-*?v`                               |
| 索引名称倒序       | `GET /_cat/indices/nginx-proxy-*?v&s=index:desc`                  |
| 查询字段 Mapping | `GET /nginx-proxy-*/_mapping`                                     |
| 查询分片信息       | `GET /_cat/shards/nginx-proxy-*?v`                                |
| 查询节点信息       | `GET /_cat/nodes?v`                                               |
| 查看搜索上下文      | `GET /_nodes/stats/indices/search`                                |
| 查看集群配置       | `GET /_cluster/settings?include_defaults=true&flat_settings=true` |
| 首次 Scroll 查询 | `POST /nginx-proxy-*/_search?scroll=2m`                           |
| Scroll 下一页   | `POST /_search/scroll`                                            |
| 清理指定 Scroll  | `DELETE /_search/scroll`                                          |
| 清理全部 Scroll  | `DELETE /_search/scroll/_all`                                     |