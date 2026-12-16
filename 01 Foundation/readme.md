# Foundation - Redis Theory & Concepts

## 📖 What is Redis?

**Redis** stands for **RE**mote **DI**ctionary **S**erver. It is an open-source, in-memory data structure store that can be used as a:
- Cache
- Database
- Message Broker
- Session Store

### Key Characteristics
- **In-Memory:** All data is stored in RAM for ultra-fast access
- **Key-Value Store:** Data stored as key-value pairs
- **Data Structures:** Supports Strings, Lists, Sets, Sorted Sets, Hashes, and more
- **Persistence:** Optional - can save to disk (RDB snapshots, AOF logs)
- **Atomic Operations:** All Redis operations are atomic
- **Single-Threaded:** Simple, predictable behavior

---

## ❓ Why Do You Need Redis?

### Problem It Solves
- **Slow Database Queries:** Cache frequently accessed data to reduce database hits
- **Session Management:** Store user sessions across multiple servers
- **Rate Limiting:** Track request counts per user/IP
- **Real-Time Data:** Leaderboards, live counters, notifications
- **Queue Management:** Handle background jobs and message queues

### Real-World Scenarios
1. **E-commerce:** Cache product catalog, shopping carts
2. **Social Media:** User sessions, live feeds, notifications
3. **Gaming:** Leaderboards, player sessions
4. **Analytics:** Real-time metrics and counters
5. **Authentication:** Store OTP, tokens, temporary codes

---

## ⚖️ Redis vs Traditional Databases

### Redis is NOT a replacement for PostgreSQL, MongoDB, MySQL

| Feature | Redis | Traditional DB |
|---------|-------|-----------------|
| **Speed** | Ultra-fast (in-memory) | Slower (disk-based) |
| **Persistence** | Optional/Limited | Persistent by default |
| **Data Size** | Limited by RAM | Large datasets |
| **Query Complexity** | Simple operations | Complex queries, JOINs |
| **Use Case** | Caching, Sessions | Core application data |
| **Cost** | Needs RAM | Cheaper storage |

### The Right Approach: **Layered Architecture**

```
┌─────────────────────────────┐
│    Application Layer        │
├─────────────────────────────┤
│ Redis (Cache/Sessions)      │  ← Fast lookup
├─────────────────────────────┤
│ PostgreSQL/MongoDB (DB)     │  ← Source of truth
└─────────────────────────────┘
```

---

## 🏗️ Architecture: How Redis Works

### Single Redis Instance (Development)

```
┌──────────────────────┐
│   Client Apps        │
│  (Node.js, Python)   │
└──────────┬───────────┘
           │ TCP Connection
┌──────────▼───────────┐
│  Redis Server        │
│  Port: 6379          │
│  (In-Memory Store)   │
└──────────────────────┘
```

### Distributed Redis (Production)

```
┌─────────────────────────────────────────────────┐
│              Load Balancer                       │
├──────────────────────────────────────────────────┤
│  Client 1     Client 2     Client 3   Client 4  │
├──────────────────────────────────────────────────┤
│  Redis Cluster (3+ nodes)                       │
│  - Master 1      - Master 2      - Master 3     │
│  - Slave 1       - Slave 2       - Slave 3      │
└──────────────────────────────────────────────────┘
```

---

## 🎯 Use Cases of Redis

### 1. **Caching**
```
User Request → Check Redis Cache → Found? Return cached data
                                → Not found? Query DB, store in Redis, return
```
- Reduces database load by 80-90%
- Improves response time (milliseconds vs seconds)

### 2. **Session Storage**
- Store user login sessions
- Track user state across servers
- Automatic expiration after inactivity

### 3. **Rate Limiting**
```
User Request → Check Redis counter
             → Limit exceeded? Return 429 (Too Many Requests)
             → Within limit? Increment counter, process request
```

### 4. **Leaderboards & Sorted Sets**
- Real-time player rankings
- Top 10 users by score
- Fast queries on sorted data

### 5. **Job Queues**
```
Producer (Job Creator) → Redis Queue → Consumer (Worker)
```
- Async task processing
- Email sending, image processing, reports

### 6. **Pub/Sub Messaging**
```
Publisher → Redis Channel → Multiple Subscribers
```
- Real-time notifications
- Chat systems
- Event-driven architecture

### 7. **Atomic Counters**
- Visit counters
- Like/vote counters
- Real-time metrics

### 8. **Temporary Data Storage**
- OTP codes (with expiration)
- Password reset tokens
- Email verification codes

---

## 📊 Redis Data Structures

### 1. **Strings**
```
SET username "john"
GET username → "john"
```

### 2. **Lists** (Ordered collection)
```
LPUSH queue "task1" "task2"
RPOP queue → "task1"
```

### 3. **Sets** (Unique items)
```
SADD tags "redis" "cache" "db"
MEMBERS tags → redis, cache, db
```

### 4. **Sorted Sets** (Scored items)
```
ZADD leaderboard 100 "player1" 200 "player2"
ZRANGE leaderboard 0 -1 → player1, player2
```

### 5. **Hashes** (Field-value pairs)
```
HSET user:1 name "john" age 25
HGETALL user:1 → name: john, age: 25
```

### 6. **Streams** (Log-like structure)
```
XADD events * field1 value1
```

---

## 🔑 Key Redis Concepts

### TTL (Time To Live)
- Set expiration time on keys
- Automatic deletion after expiration
- Useful for temporary data (OTP, sessions, cache)

```
SET otp "123456" EX 300  # Expires in 300 seconds
```

### Atomic Operations
- All Redis commands are atomic
- No race conditions or data corruption
- Safe for concurrent access

### Persistence
- **RDB:** Snapshot-based (faster recovery)
- **AOF:** Append-only file (safer, more data loss prevention)

### Replication
- Master-Slave architecture
- High availability
- Load balancing for read operations

---

## 💻 Common Redis Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `SET` | Store value | `SET key value` |
| `GET` | Retrieve value | `GET key` |
| `DEL` | Delete key | `DEL key` |
| `EXISTS` | Check existence | `EXISTS key` |
| `INCR` | Increment number | `INCR counter` |
| `LPUSH` | Add to list | `LPUSH list value` |
| `SADD` | Add to set | `SADD set member` |
| `ZADD` | Add to sorted set | `ZADD zset 10 member` |
| `EXPIRE` | Set TTL | `EXPIRE key 300` |
| `TTL` | Check TTL | `TTL key` |

---

## 🚀 When to Use Redis

✅ **Use Redis when:**
- You need fast, frequently accessed data
- Building real-time features
- Need caching layer
- Implementing sessions or tokens
- Temporary data storage

❌ **Don't use Redis when:**
- Your data needs complex queries
- Requires complex relationships (SQL JOINs)
- Data is too large for RAM
- Durability is critical (critical financial data)
- Data rarely accessed

---

## 📈 Performance Benefits

- **Cache Hit:** ~1ms response time
- **Database Query:** ~100-500ms response time
- **Improvement:** 100-500x faster!

**Result:** Better user experience + reduced server load

---

## 🔍 Redis Monitoring

Key metrics to monitor:
- **Memory usage:** Ensure it doesn't exceed RAM
- **Hit/Miss ratio:** Cache effectiveness
- **Operations per second:** Throughput
- **Latency:** Response times
- **Connected clients:** Active connections

---

## 🎓 Learning Path

1. Understand basic concepts (this document)
2. Set up Redis locally with Docker
3. Learn basic commands (SET, GET, DEL)
4. Practice with data structures
5. Implement caching strategy
6. Add expiration (TTL)
7. Build real applications with Redis

---

**Next Step:** Go to [02-setup-local-redis](../02-setup-local-redis/package.json) to start practical implementation!
