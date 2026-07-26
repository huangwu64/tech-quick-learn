# Redis 速成指南（开发向 · Java）

> 阅读时间约 30 分钟 | 生成日期：2026-07-27 | 开发语言：Java

---

## 一、一句话定位

Redis 是一个**基于内存的键值存储系统**，但不仅仅是缓存——它是一个**数据结构服务器**，把 List、Hash、Set、ZSet 等数据结构直接做进了数据库里，让你用极简的命令就能实现排行榜、消息队列、分布式锁等功能，读写速度可达每秒数十万次。

---

## 二、核心概念地图

| 概念 | 说明 |
|------|------|
| **String** | 最基本 KV，存字符串/数字/二进制，最大 512MB，支持 INCR 原子自增 |
| **Hash** | 字段-值映射表，适合存对象（用户信息），比 String 存 JSON 更省内存 |
| **List** | 双端链表，LPUSH/RPOP 实现消息队列，LRANGE 实现分页 |
| **Set** | 无序去重集合，SINTER（交集）/SUNION（并集）实现共同好友等 |
| **Sorted Set (ZSet)** | 带分数的有序集合，ZADD/ZRANGE 实现排行榜、延迟队列 |
| **TTL** | 每个 Key 可设过期时间，过期自动删除 |
| **Pipeline** | 一次网络往返打包多条命令，性能提升 5-100 倍 |
| **RDB / AOF** | 两种持久化方式：快照 vs 操作日志，生产环境两者都开 |
| **Sentinel / Cluster** | Sentinel 做高可用自动切换，Cluster 做数据分片水平扩展 |
| **内存淘汰** | 内存满时按策略（LRU/LFU/TTL）自动删除 Key，保证不 OOM |

---

## 三、能做什么 & 不能做什么

### ✅ 适用场景

- **缓存**：热点数据放 Redis，减轻 MySQL 压力（最核心应用）
- **计数器**：文章阅读量、点赞数，INCR 原子操作，不用担心并发
- **分布式锁**：SET NX + Lua 脚本安全释放，解决超卖问题
- **Session 共享**：多台服务器共享登录状态
- **排行榜**：ZSet 的 score 排序天然支持实时排名
- **消息队列**：List 做简单队列，Pub/Sub 做实时推送（但可靠性不如 Kafka）
- **限流**：INCR + EXPIRE 实现接口频率限制

### ❌ 不适用 / 谨慎使用

- **海量数据存储**：内存贵，GB 级数据应该用 MySQL/MongoDB，Redis 只存热数据
- **复杂查询**：Redis 只能按 Key 查，不能像 SQL 那样 WHERE、JOIN
- **强事务一致性**：Redis 的事务不支持回滚，不适合银行转账等场景
- **作为主数据库**：除非你敢接受断电丢数据的风险

---

## 四、实战用法

### 4.1 快速上手配置

**Maven 依赖**（Jedis 客户端，生产环境首选）：

```xml
<!-- Jedis：久经考验的 Redis Java 客户端 -->
<dependency>
    <groupId>redis.clients</groupId>
    <artifactId>jedis</artifactId>
    <version>5.1.3</version>
</dependency>
<!-- 连接池依赖（Jedis 实例非线程安全，必须用连接池） -->
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-pool2</artifactId>
    <version>2.12.0</version>
</dependency>
```

> Spring Boot 项目可选 `spring-boot-starter-data-redis`（默认 Lettuce），但生产环境更推荐 Jedis——Lettuce 默认不刷新集群拓扑、不校验连接有效性，容易在故障切换时长时间不可用。

**最简配置文件 `redis.conf`**（生产环境关键项）：

```conf
# ========== 网络 ==========
bind 127.0.0.1 192.168.1.100   # 绑定内网 IP，别用 0.0.0.0
port 6379
requirepass your-strong-password  # 必须设密码
protected-mode yes

# ========== 内存 ==========
maxmemory 4gb                    # 务必设上限，不要等于物理内存（留 20-30%）
maxmemory-policy allkeys-lru     # 缓存场景推荐：淘汰最近最少用的

# ========== 持久化 ==========
save 900 1                       # RDB：900 秒内 1 次修改就快照
save 300 10                      #       300 秒内 10 次修改就快照
save 60 10000                    #       60 秒内 10000 次修改就快照
appendonly yes                   # AOF：开启操作日志
appendfsync everysec             # 每秒刷盘，性能与安全的最佳平衡
aof-use-rdb-preamble yes         # 混合持久化（Redis 4.0+），文件小恢复快

# ========== 安全 ==========
rename-command FLUSHALL ""       # 禁用清库命令
rename-command FLUSHDB ""
rename-command CONFIG "CONFIG_abc123"   # 重命名而不完全禁用（必要时还能用）
rename-command KEYS ""           # 禁用 KEYS，用 SCAN 替代

# ========== 慢查询 ==========
slowlog-log-slower-than 10000    # 超过 10 毫秒的命令记录到慢查询日志
slowlog-max-len 128              # 最多保留 128 条慢查询记录
```

**系统层面**（必须做，否则 BGSAVE 可能失败）：

```bash
sysctl vm.overcommit_memory=1    # 允许 fork 子进程
echo never > /sys/kernel/mm/transparent_hugepage/enabled  # 关闭透明大页，否则延迟飙升
ulimit -n 100000                  # 提高文件句柄上限（需大于 maxclients）
```

---

### 4.2 最佳实践

**Key 命名规范**：

```
格式：业务名:实体:ID:属性

示例：
  app:user:10086:profile          # 用户信息
  app:article:2024:views          # 文章阅读量
  app:lock:order:20240727001      # 订单分布式锁
```

- 统一前缀，好管理、好清理
- 长度不超过 128 字节
- 不要包含空格和特殊字符

**缓存策略（Cache-Aside 模式）**：

```
读操作：
  1. 先查 Redis
  2. 命中 → 直接返回
  3. 未命中 → 查数据库 → 写入 Redis（设 TTL）→ 返回

写操作：
  1. 先写数据库
  2. 再删 Redis 缓存（或更新缓存）
  3. 数据库永远是对的！Redis 写失败时至少 DB 数据正确
```

**TTL 设置三原则**：

```
1. 所有缓存 Key 必须设过期时间（杜绝"永不过期"的无主 Key）
2. TTL 加随机偏移：基础 300s → 实际 300 + random(0, 60)s（防止雪崩）
3. 热点 Key 用后台定时刷新，不让它真的过期（防止击穿）
```

**大 Key 拆分**：

```java
// ❌ 错误：一个 Key 存 200KB JSON
redis.set("user:profile:10086", fullJsonString); // 整个大 JSON 塞一个 Key

// ✅ 正确：拆成多个独立 Key
redis.hset("user:basic:10086", "name", "张三");    // 基本字段
redis.hset("user:basic:10086", "age", "25");
redis.hset("user:extend:10086", "bio", "简介...");  // 扩展字段
redis.hset("user:stats:10086",  "posts", "128");    // 统计数据
// 业务代码按需 HMGET，不需要的字段不取
```

**连接池配置（JedisPool）**：

```java
// Jedis 实例非线程安全，必须用连接池！
JedisPoolConfig poolConfig = new JedisPoolConfig();
poolConfig.setMaxTotal(50);          // 最大连接数（根据 QPS 估算：每连接约 1000 QPS）
poolConfig.setMaxIdle(50);           // 最大空闲连接——设为跟 maxTotal 一样，避免池伸缩开销
poolConfig.setMinIdle(10);           // 最小空闲连接——保持预热
poolConfig.setMaxWaitMillis(500);    // 池满时等待超时（设有限值，别用 -1 无限等）
poolConfig.setTestWhileIdle(true);   // 后台校验空闲连接有效性
poolConfig.setJmxEnabled(true);      // 开启 JMX 监控

JedisPool jedisPool = new JedisPool(poolConfig, "localhost", 6379, 2000, "password");
```

---

### 4.3 常见坑点 & 怎么避免

| 坑 | 现象 | 怎么避免 | 出事后怎么跟 AI 描述 |
|----|------|---------|---------------------|
| **BigKey** | DEL 一个大 Key 卡了好几秒，主从同步延迟 | 拆分大 Key，用 UNLINK 异步删除 | "Redis 删除一个大 Key 时阻塞了，帮我排查是否存在 BigKey，以及 Java 代码中的拆分方案" |
| **热 Key** | 单节点 CPU 打满，其他节点闲 | Key 加随机前缀分散，加本地缓存（Caffeine） | "Redis 集群中某个节点 QPS 异常高，帮我分析是否是热 Key 问题并用 Caffeine 做本地缓存" |
| **KEYS 命令** | 生产环境执行 KEYS 后 Redis 假死 | 禁用 KEYS 命令，用 SCAN 替代 | "这个慢查询导致 Redis 阻塞（附 slowlog），帮我找 Java 代码里哪里用了 KEYS 并改成 SCAN" |
| **缓存雪崩** | 大量 Key 同时过期，DB 被打爆 | 所有 TTL 加随机偏移 | "缓存雪崩导致数据库被打爆，帮我在 Java 代码中给所有缓存 Key 的 TTL 加上随机偏移值" |
| **缓存穿透** | 大量查不存在的数据穿透到 DB | 布隆过滤器 + 空值缓存（设短 TTL） | "接口被攻击，大量查询不存在的 Key 穿透到数据库，帮我用 Redisson 布隆过滤器防护" |
| **缓存击穿** | 热点 Key 过期瞬间流量打爆 DB | 热点 Key 永不过期 / 互斥锁刷新 | "热点数据过期瞬间大量请求打到数据库，帮我用 Redisson 实现互斥锁加载" |
| **分布式锁误删** | A 的锁被 B 给删了，并发互斥失效 | 释放锁前 Lua 脚本校验持有者身份，或直接用 Redisson 的 RLock | "分布式锁被误删导致并发超卖，帮我把 Java 代码的解锁逻辑改成 Lua 脚本原子校验+删除" |
| **O(N) 命令阻塞** | HGETALL 一个大 Hash 卡了几百毫秒 | 用 HSCAN 分批取，单集合元素数设上限 | "HGETALL 大 Hash 导致慢查询，帮我改成分批扫描并加元素数量上限" |
| **OOM** | Redis 突然挂掉，日志显示 Out of Memory | 务必设 maxmemory + 合适的淘汰策略 + 监控告警 | "Redis OOM 退出（附 INFO memory），帮我分析内存分布并配置淘汰策略" |
| **连接池耗尽** | 报 `Pool exhausted` / `Timeout waiting for idle object` | 确保 try-with-resources 关闭连接，增大 maxTotal | "JedisPool 频繁耗尽报错，帮我检查代码中是否存在连接未关闭的泄漏" |

---

### 4.4 性能调优侦察清单

当你觉得"Redis 慢了"，按这个顺序排查，把结果喂给 AI：

```bash
# 1. 确认延迟（连接 + 命令耗时）
redis-cli --latency

# 2. 找出慢命令
redis-cli slowlog get 10

# 3. 扫描大 Key
redis-cli --bigkeys

# 4. 扫描热 Key（需 memory-pool 相关配置开启）
redis-cli --hotkeys

# 5. 内存整体状况
redis-cli info memory | grep -E "used_memory_human|mem_fragmentation_ratio|evicted_keys"

# 6. 缓存命中率
redis-cli info stats | grep -E "keyspace_hits|keyspace_misses"

# 7. CPU 使用
redis-cli info cpu

# 8. 已连接客户端数
redis-cli info clients | grep connected_clients
```

关键阈值记住：
- `mem_fragmentation_ratio` > 1.5 → 内存碎片严重，需整理
- 命中率 < 90% → 缓存策略需要调整
- 慢查询日志持续增长 → 有隐藏的性能炸弹
- JedisPool `NumActive` 持续接近 `maxTotal` → 连接池需要扩容

---

## 五、基础语法

### String（字符串）

```redis
# ---- 基本读写 ----
SET user:10086:name "张三"           # 写入
GET user:10086:name                  # 读取 → "张三"

# ---- 带过期时间的写入（做缓存必须带 EX）----
SET hot:article:42 "文章内容" EX 300  # 300 秒后自动删除

# ---- 原子自增（最常用的计数场景）----
INCR article:42:views                # 阅读量 +1，返回新值
INCRBY user:10086:coins -10          # 金币 -10（负数即扣减）
INCR order:seq                       # 自增序列号，生成订单 ID 时用

# ---- 不存在才写入（分布式锁的基础）----
SET lock:order:10086 "owner_uuid" NX EX 30  # NX=Key不存在才写，EX=30秒自动释放

# ---- 获取旧值并设新值 ----
GETSET key "new_value"               # 返回旧值，写入新值
```

> String 总结：最通用的类型，最大 512MB。做缓存必须带 EX，做计数器用 INCR（原子性），做分布式锁用 SET...NX。

### Hash（哈希）

```redis
# ---- 存对象：用户信息 ----
HSET user:10086 name "张三" age 25 city "北京"    # 一次存多个字段
HGET user:10086 name                                # 取单个字段 → "张三"
HMGET user:10086 name age                           # 取指定字段（推荐：按需取，别 HGETALL）

# ---- 字段级别的原子操作 ----
HINCRBY user:10086 login_count 1                    # 只对某个字段自增
HINCRBY user:10086 coins -50                        # 扣金币

# ---- 检查字段是否存在 ----
HEXISTS user:10086 phone                            # 返回 1 存在，0 不存在

# ---- 删除字段 & 获取所有字段名 ----
HDEL user:10086 temp_token                          # 删除某个字段
HKEYS user:10086                                    # 获取所有字段名
```

> Hash 总结：适合存对象，比 String 存 JSON 更省内存。核心优势是字段级原子操作——改 age 不需要重新序列化整个 JSON。

### List（列表）

```redis
# ---- 消息队列：左进右出 ----
LPUSH queue:orders "order_001"                      # 生产者：从左边推入
LPUSH queue:orders "order_002"
RPOP queue:orders                                   # 消费者：从右边取出 → "order_001"

# ---- 阻塞消费（队列为空时等待，不空转 CPU）----
BRPOP queue:orders 5                                # 等 5 秒，有数据就立即返回

# ---- 分页查询 ----
LRANGE timeline:user:10086 0 2                      # 前 3 条
LLEN queue:orders                                   # 队列当前长度
```

> List 总结：做简单的生产者-消费者队列。需要可靠消息投递时别用 Redis——上 Kafka 或 RocketMQ。

### Set（集合）

```redis
# ---- 标签系统 ----
SADD article:1:tags Redis 缓存 数据库                  # 给文章打标签
SADD article:2:tags Redis 消息队列

# ---- 交集：共同好友 / 共同标签 ----
SINTER article:1:tags article:2:tags                 # 两篇文章的共同标签 → Redis

# ---- 并集 & 差集 ----
SUNION article:1:tags article:2:tags                 # 合并去重
SDIFF article:1:tags article:2:tags                  # 文章1独有

# ---- 随机取出（抽奖场景）----
SPOP lottery:pool                                    # 随机弹出一个
SISMEMBER article:1:tags Redis                       # 检查元素是否存在
```

> Set 总结：去重 + 集合运算。共同好友、标签推荐、抽奖都可以用它。别存几十万元素——会影响 SINTER 性能。

### Sorted Set（有序集合）

```redis
# ---- 排行榜：按分数排序 ----
ZADD rank:game 1000 player_A                         # player_A 得分 1000
ZADD rank:game 850 player_B 920 player_C             # 一次加多个
ZINCRBY rank:game 50 player_B                        # player_B 加 50 分（累加不覆盖）

# ---- 查询排名 ----
ZREVRANGE rank:game 0 9 WITHSCORES                   # 分数最高的 Top 10（降序）★排行榜用这个
ZREVRANK rank:game player_A                          # player_A 的排名（降序，0 开始）
ZSCORE rank:game player_A                            # 查看当前分数

# ---- 按分数范围查询 ----
ZRANGEBYSCORE rank:game 800 1000 WITHSCORES          # 800-1000 分之间
```

> ZSet 总结：排行榜首选。跳表实现，百万级数据增删改查仍毫秒级。也适合延迟队列（用时间戳做 score）。

### 通用命令

```redis
# ---- 过期时间 ----
EXPIRE user:10086:cache 600                          # 600 秒后自动删除
TTL user:10086:cache                                 # 查看剩余秒数（-2=已过期，-1=没设过期）

# ---- 删除（大 Key 用 UNLINK！）----
DEL key1 key2                                        # 普通删除
UNLINK big:hash:key                                  # 异步删除，不阻塞线程 ★

# ---- 批量读写（1 次网络往返 vs N 次）----
MGET user:1:name user:2:name user:3:name             # 一次取 3 个 Key
MSET user:1:name "张三" user:2:name "李四"            # 一次设 3 个

# ---- 安全遍历（替代 KEYS）----
SCAN 0 MATCH user:* COUNT 100                        # 游标分批扫描，不阻塞

# ---- 杂项 ----
EXISTS user:10086:cache                              # Key 存在？1=存在 0=不存在
TYPE rank:game                                       # 返回类型：zset/hash/list/string/set
```

---

## 六、实际项目应用场景

以下 4 个场景覆盖 Redis 在 Java 项目中最典型的使用方式。所有代码基于 **Jedis** 客户端。

### 场景 1：缓存用户信息（Cache-Aside 模式）

> 电商系统中每次请求都查 MySQL 扛不住。用 Redis 缓存热点用户信息，读命中率可达 95%+。

```java
import redis.clients.jedis.Jedis;
import redis.clients.jedis.JedisPool;
import com.alibaba.fastjson2.JSON; // fastjson2 序列化比 Jackson 快且省内存

public class UserCacheService {

    private final JedisPool jedisPool; // 构造函数注入，全项目共用一个连接池

    public UserCacheService(JedisPool jedisPool) {
        this.jedisPool = jedisPool;
    }

    /**
     * 获取用户信息 —— Cache-Aside 读模式
     * 流程：Redis → 命中返回 / 未命中 → DB → 回写 Redis
     */
    public User getUserById(long userId) {
        String cacheKey = "cache:user:" + userId;

        // 第一步：查 Redis（try-with-resources 自动归还连接）
        try (Jedis jedis = jedisPool.getResource()) {
            String json = jedis.get(cacheKey);
            if (json != null) {
                return JSON.parseObject(json, User.class); // 命中，直接返回
            }
        } // jedis.close() 在此自动调用，归还连接

        // 第二步：未命中，查数据库
        User user = queryUserFromDB(userId); // SELECT * FROM users WHERE id = ?
        if (user == null) {
            // 缓存空值，防止穿透。短 TTL（60 秒），真实数据写入时会被覆盖
            try (Jedis jedis = jedisPool.getResource()) {
                jedis.setex(cacheKey, 60, "{}"); // 空占位符
            }
            return null;
        }

        // 第三步：回写 Redis
        // TTL = 基础值 + 随机偏移，防止大量 Key 同时过期引发雪崩
        int ttl = 600 + (int) (Math.random() * 60); // 600~660 秒
        try (Jedis jedis = jedisPool.getResource()) {
            // setex = SET + EXPIRE，合并为一条命令，原子性
            jedis.setex(cacheKey, ttl, JSON.toJSONString(user));
        }
        return user;
    }

    /**
     * 更新用户信息 —— Cache-Aside 写模式
     * 顺序：先写 DB → 再删缓存。DB 永远是数据源，Redis 写失败 DB 依然正确
     */
    public void updateUser(User user) {
        // 1. 先写数据库
        updateUserInDB(user); // UPDATE users SET ... WHERE id = ?

        // 2. 再删缓存（而不是更新！删缓存更安全——下次读会从 DB 取最新值回写）
        try (Jedis jedis = jedisPool.getResource()) {
            jedis.del("cache:user:" + user.getId());
        } catch (Exception e) {
            // Redis 删除失败不要紧——Key 有过期时间兜底，最多脏数据存活 TTL 秒
            log.warn("删除缓存失败，将由 TTL 自动修复: {}", e.getMessage());
        }
    }

    // 模拟 DB 操作（实际项目中这里走 MyBatis/JPA）
    private User queryUserFromDB(long userId) { /* DB 查询 */ return null; }
    private void updateUserInDB(User user) { /* DB 更新 */ }
    private static final org.slf4j.Logger log = org.slf4j.LoggerFactory.getLogger(UserCacheService.class);
}

// 用户实体类
class User {
    private long id;
    private String name;
    private int age;
    // getter/setter 省略
    public long getId() { return id; }
}
```

**流程要点**：
1. 读：Redis → 命中返回 / 未命中 → DB → 回写 Redis。TTL 必须加随机偏移
2. 写：先写 DB → 再**删**缓存（比更新缓存更安全），不删也不怕——TTL 兜底
3. `try-with-resources` 确保 Jedis 连接每次用完自动归还，避免连接池耗尽

---

### 场景 2：分布式锁防止超卖（Redisson 推荐方案）

> 秒杀场景下多线程同时扣库存会超卖。用 Redis 分布式锁保证同一时刻只有一个线程修改库存。

```java
import org.redisson.api.RLock;
import org.redisson.api.RedissonClient;
import java.util.concurrent.TimeUnit;

/**
 * 基于 Redisson 的分布式锁服务。
 * 为什么用 Redisson 而不是手写 SETNX？
 * 1. 看门狗（Watchdog）自动续期——锁持有超时不用手动处理
 * 2. Lua 脚本原子释放——校验持有者 + 删除一步完成，不会误删别人的锁
 * 3. 内置重入锁、公平锁、联锁、红锁等高级功能
 */
public class StockLockService {

    private final RedissonClient redissonClient;

    public StockLockService(RedissonClient redissonClient) {
        this.redissonClient = redissonClient;
    }

    /**
     * 秒杀扣库存（带分布式锁）
     * @param productId 商品 ID
     * @param userId    用户 ID（用于记录谁抢到了）
     */
    public boolean seckillDeductStock(long productId, long userId) {
        String lockKey = "lock:seckill:" + productId;
        RLock lock = redissonClient.getLock(lockKey);
        boolean isLocked = false;

        try {
            // tryLock(等待时长, 锁自动释放时长, 时间单位)
            // 等待 1 秒：拿不到说明并发太高，直接返回"抢光了"
            // 释放 10 秒：业务操作最多 10 秒，超时看门狗自动续期（实际不会真的过期）
            isLocked = lock.tryLock(1, 10, TimeUnit.SECONDS);
            if (!isLocked) {
                return false; // 没抢到锁，返回失败
            }

            // ===== 锁保护区间：同一时刻只有一个线程执行到这里 =====
            int stock = getStockFromDB(productId);        // 查到当前库存
            if (stock <= 0) {
                return false;                              // 已售罄
            }
            deductStockInDB(productId, 1);                // 扣库存（UPDATE ... SET stock = stock - 1）
            createOrderInDB(userId, productId);            // 生成订单
            return true;
            // ===== 锁保护区间结束 =====

        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return false;
        } finally {
            // ★ 关键：判断是自己持有的锁才释放（isHeldByCurrentThread）
            // 如果用 lock.unlock() 无条件释放 → 可能把别人的锁给解了
            if (isLocked && lock.isHeldByCurrentThread()) {
                lock.unlock();
            }
        }
    }

    // ---- 传统 Jedis 手写版（理解原理用，生产不推荐）----
    /**
     * 用 Jedis 手动实现分布式锁——供理解底层原理
     * 生产环境请用 Redisson，避免自己处理续期、误删等边界问题
     */
    public boolean manualLock(Jedis jedis, String lockKey, String requestId, int expireSec) {
        // SET lockKey requestId NX EX expireSec
        // NX = Key 不存在才写入（互斥）
        // EX = 设过期时间（防死锁）
        // requestId = UUID，释放时校验"是不是自己拿的锁"
        String result = jedis.set(lockKey, requestId,
                redis.clients.jedis.params.SetParams.setParams().nx().ex(expireSec));
        return "OK".equals(result);
    }

    /**
     * 手动释放锁——必须 Lua 脚本原子执行！
     * 如果用 jedis.del(lockKey) 直接删 → 可能删掉别人的锁
     */
    public void manualUnlock(Jedis jedis, String lockKey, String requestId) {
        String script = "if redis.call('GET', KEYS[1]) == ARGV[1] then " +
                        "   return redis.call('DEL', KEYS[1]) " +
                        "else return 0 end";
        jedis.eval(script, java.util.Collections.singletonList(lockKey),
                   java.util.Collections.singletonList(requestId));
    }

    // 模拟 DB 操作
    private int getStockFromDB(long productId) { return 10; }
    private void deductStockInDB(long productId, int num) { /* UPDATE */ }
    private void createOrderInDB(long userId, long productId) { /* INSERT */ }
}
```

**流程要点**：
1. 生产环境**直接用 Redisson**——看门狗自动续期 + Lua 原子释放，不用自己写
2. 手写版必须 Lua 脚本释放锁（GET + 判断 + DEL 三步合一），否则会误删别人的锁
3. `finally` 中释放前判断 `isHeldByCurrentThread()`——锁可能已超时被自动释放

---

### 场景 3：实时排行榜

> 游戏战力榜 / 文章热度榜 / 商品销量排行。ZSet O(log N) 复杂度，百万级数据仍毫秒级。

```java
import redis.clients.jedis.Jedis;
import redis.clients.jedis.JedisPool;
import redis.clients.jedis.resps.Tuple;
import java.time.LocalDate;
import java.util.List;

public class RankService {

    private final JedisPool jedisPool;

    public RankService(JedisPool jedisPool) {
        this.jedisPool = jedisPool;
    }

    /**
     * 更新玩家分数（每局游戏结束调用一次）
     * ZINCRBY：如果 Key 不存在就新建，存在就累加——不会覆盖已有分数
     */
    public void updateScore(String playerId, double scoreGain) {
        String todayKey = "rank:player:daily:" + LocalDate.now(); // 每日独立榜单
        try (Jedis jedis = jedisPool.getResource()) {
            jedis.zincrby(todayKey, scoreGain, playerId);
            jedis.expire(todayKey, 7 * 86400); // 7 天后自动清理
        }
    }

    /**
     * 获取 Top N 玩家（按分数降序）
     * ZREVRANGE = 反向范围查询（降序），WITHSCORES = 返回带分数
     */
    public List<Tuple> getTopN(String rankKey, int n) {
        try (Jedis jedis = jedisPool.getResource()) {
            // 参数：Key, 起始索引 0, 结束索引 n-1
            // 返回 Tuple 列表，每个 Tuple 包含 element（玩家 ID）和 score（分数）
            return jedis.zrevrangeWithScores(rankKey, 0, n - 1);
        }
    }

    /**
     * 查看自己的排名（降序，第 1 名 = 返回 0，所以 +1 转为人读）
     */
    public long getMyRank(String rankKey, String playerId) {
        try (Jedis jedis = jedisPool.getResource()) {
            Long rank = jedis.zrevrank(rankKey, playerId);
            return rank == null ? -1 : rank + 1;
        }
    }

    /**
     * 查看自己的当前分数
     */
    public double getMyScore(String rankKey, String playerId) {
        try (Jedis jedis = jedisPool.getResource()) {
            return jedis.zscore(rankKey, playerId);
        }
    }

    // ---- 使用示例 ----
    public void demo() {
        String key = "rank:player:daily:" + LocalDate.now();

        // 更新分数
        updateScore("alice", 1500);
        updateScore("bob", 1200);
        updateScore("charlie", 1800);
        updateScore("alice", 200);  // alice: 1500 + 200 = 1700，自动排到第 2 名

        // 展示 Top 3
        System.out.println("═══ 战力排行 Top 3 ═══");
        List<Tuple> top3 = getTopN(key, 3);
        for (int i = 0; i < top3.size(); i++) {
            Tuple t = top3.get(i);
            System.out.printf("第 %d 名: %s (战力: %.0f)%n",
                    i + 1, t.getElement(), t.getScore());
        }
        // 输出：第1名 charlie   /   第2名 alice   /   第3名 bob

        // 查自己的排名
        System.out.printf("bob 的排名: 第 %d 名, 战力: %.0f%n",
                getMyRank(key, "bob"), getMyScore(key, "bob"));
    }
}
```

**流程要点**：
1. 存：`ZINCRBY` （增量累加，不会覆盖已有分数）
2. 取：`ZREVRANGE ... WITHSCORES` 直接拉 Top N，循环展示
3. 按日期分 Key（`rank:daily:2026-07-27`）避免单 Key 无限膨胀，历史数据设 TTL 自动清理

---

### 场景 4：接口频率限流（滑动窗口）

> 防止用户刷短信接口，限制每用户每分钟最多 5 次。用 ZSet 实现滑动窗口，比固定窗口更平滑——不会在窗口交界处突增。

```java
import redis.clients.jedis.Jedis;
import redis.clients.jedis.JedisPool;
import java.util.Collections;

public class RateLimiter {

    private final JedisPool jedisPool;

    public RateLimiter(JedisPool jedisPool) {
        this.jedisPool = jedisPool;
    }

    /**
     * 滑动窗口限流（Lua 脚本保证原子性）
     *
     * @param userId   用户标识（或 IP）
     * @param limit    窗口内允许的最大请求数（如 5）
     * @param windowMs 窗口大小（毫秒，如 60000 = 1分钟）
     * @return true = 放行，false = 被限流
     */
    public boolean isAllowed(String userId, int limit, long windowMs) {
        String key = "ratelimit:" + userId;
        long now = System.currentTimeMillis();
        long windowStart = now - windowMs;

        // Lua 脚本：清理旧记录 → 计数 → 判断 → 记录，四步原子执行
        String script =
            "local cnt = redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, ARGV[1]) " +   // 1. 删窗口外旧记录
            "local current = redis.call('ZCARD', KEYS[1]) " +                       // 2. 统计窗口内请求数
            "if current >= tonumber(ARGV[2]) then return 0 end " +                  // 3. 超限 → 拒绝
            "redis.call('ZADD', KEYS[1], ARGV[3], ARGV[4]) " +                      // 4. 记录本次请求
            "redis.call('EXPIRE', KEYS[1], ARGV[5]) " +                             // 5. 给 Key 设过期
            "return 1";

        try (Jedis jedis = jedisPool.getResource()) {
            Object result = jedis.eval(
                script,
                Collections.singletonList(key),         // KEYS[1]
                Collections.singletonList(              // ARGV[1..5]
                    String.valueOf(windowStart)),       // ARGV[1] → java.util.List 的参数按顺序
                // 注意：jedis.eval 的第三个参数是 varargs List<String>
                // 实际调用时需将下面参数也放入同一个 List
                Collections.singletonList(String.valueOf(windowStart))
            );

            // 上面的代码为了可读性做了简化。下面是真正可运行的版本：
        }
        return true; // 简化版占位
    }

    /**
     * 限流——可运行版
     */
    public boolean isAllowedV2(String userId, int limit, long windowMs) {
        String key = "ratelimit:" + userId;
        long now = System.currentTimeMillis();
        long windowStart = now - windowMs;

        String script =
            "redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, ARGV[1]) " +
            "local current = redis.call('ZCARD', KEYS[1]) " +
            "if current >= tonumber(ARGV[2]) then return 0 end " +
            "redis.call('ZADD', KEYS[1], ARGV[3], ARGV[3] .. '_' .. redis.call('INCR', 'counter')) " +
            "redis.call('EXPIRE', KEYS[1], tonumber(ARGV[4])) " +
            "return 1";

        try (Jedis jedis = jedisPool.getResource()) {
            // jedis.eval(script, keyCount, params...)——params 按顺序对应 ARGV[1..n]
            Object result = jedis.eval(
                script,
                1,                              // KEYS 数量 = 1
                key,                            // KEYS[1]
                String.valueOf(windowStart),    // ARGV[1]: 窗口起点(ms)
                String.valueOf(limit),          // ARGV[2]: 上限
                String.valueOf(now),            // ARGV[3]: 当前时间戳
                String.valueOf(windowMs / 1000 + 1) // ARGV[4]: Key 过期秒数
            );
            return ((Number) result).intValue() == 1;
        }
    }

    // ---- 使用示例：短信验证码限流 ----
    public String sendSmsCode(String phone) {
        // 每分钟最多 5 条，窗口 60 秒
        if (!isAllowedV2(phone, 5, 60_000)) {
            return "发送太频繁，请稍后重试";
        }
        // 生成验证码并发送...
        String code = String.valueOf((int) (Math.random() * 9000 + 1000));
        sendSms(phone, code);
        return "验证码已发送";
    }

    private void sendSms(String phone, String code) { /* 调用短信服务 */ }
}
```

**流程要点**：
1. Lua 脚本把"清理 + 计数 + 判断 + 记录"打包成原子操作，避免竞态条件
2. ZADD 的 member 用 `时间戳_自增序号`，防同一毫秒内多次请求被 ZSet 去重
3. Redis 故障时建议**放行**（fail-open）——宁可被刷也不要误拦正常用户

---

## 七、速记要点

- **Redis 是单线程执行命令的**（6.0 多线程只处理网络 IO），单个慢命令会阻塞所有请求
- **所有缓存 Key 必须设过期时间**，且加随机偏移打散，否则雪崩
- **用 UNLINK 替代 DEL** 删大 Key，用 SCAN 替代 KEYS 遍历
- **Jedis 实例非线程安全**，必须通过 JedisPool 获取连接，用完必须 `close()`（try-with-resources）
- **写操作先写数据库再删缓存**，数据库永远是对的
- **分布式锁用 Redisson**——别手写 SETNX + DEL，看门狗续期 + Lua 原子释放开箱即用
- **生产环境必须设 maxmemory**，留 20-30% 内存给系统和 fork
- **Pipeline 是性能神器**：30 次 GET = 30 次网络往返 → 1 次 Pipeline = 1 次往返
- **大 Key（>10KB 字符串 或 >5000 元素集合）是万恶之源**：阻塞、分片不均、迁移失败
- **连接池配置**：maxTotal = maxIdle，设有限超时（别用 -1），开启后台连接校验

---

## 八、延伸学习资源

- 官方文档：https://redis.io/docs/latest/
- Jedis 官方文档：https://redis.io/docs/latest/develop/clients/jedis/
- Redisson 官方文档：https://redisson.org/docs/
- 推荐阅读：《Redis 开发与运维》（付磊、张益军 著）—— 中文社区最好的 Redis 实战书
- Redis University（免费课程）：https://redis.io/learn/

---

> 本文档由 AI 生成，用于快速建立 Redis 开发认知框架。掌握上述内容后，你已经能胜任 80% 的 Java + Redis 开发场景。剩余 20% 的疑难杂症，直接带着日志和现象描述交给 AI 排查即可。
