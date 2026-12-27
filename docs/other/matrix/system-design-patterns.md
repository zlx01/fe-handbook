# 10 System Design Patterns（10 种系统设计模式）

10 patterns · 36 techniques（10 种模式 · 36 项技术）

## 1. Scaling reads（读扩展）

* Cache-aside（旁路缓存）
* Read replicas（只读副本）
* CDN（内容分发网络）
* Precompute（预计算）

## 2. Scaling writes（写扩展）

* Shard key（分片键）
* Consistent hashing（一致性哈希）
* Scatter-gather（分发与汇总）

## 3. Async work（异步任务）

* Queue + workers（队列 + 工作进程）
* Retries + DLQ（重试 + 死信队列）
* Job status（任务状态）

## 4. Fan-out（扇出）

* On write（写时扇出）
* On read（读时扇出）
* Hybrid（混合扇出）

## 5. Hot keys（热点键）

* Copy reads（多副本分担读请求）
* Split writes（拆分写请求）
* Local cache（本地缓存）

## 6. Counting at scale（大规模计数）

* Batching（批处理）
* Time windows（时间窗口）
* Approximate（近似计数）

## 7. Large files（大文件）

* Blob + metadata（二进制大对象 + 元数据）
* Presigned URL（预签名 URL）
* Chunked upload（分块上传）
* Signed links（签名链接）

## 8. Real-time push（实时推送）

* Long polling（长轮询）
* SSE（服务器发送事件）
* WebSocket（双向通信协议）
* Pub/sub（发布与订阅）

## 9. Special indexes（特殊索引）

* Inverted index（倒排索引）
* Geohash（地理哈希）
* Trie（字典树）

## 10. Handling failure（故障处理）

* Timeout + breaker（超时 + 熔断）
* Rate limiting（限流）
* Idempotency key（幂等键）
* Optimistic lock（乐观锁）
* Outbox（事务发件箱）
* Saga（长事务模式）
