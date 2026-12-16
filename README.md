# Chai Aur Redis 🚀

A comprehensive learning project demonstrating Redis concepts and real-world implementations using Node.js, Express, and MongoDB.

## 📋 Project Overview

This project covers Redis fundamentals and practical use cases through progressive modules. Each folder represents a different learning stage, from theoretical concepts to practical implementations.

**Tech Stack:**
- Node.js with ES Modules
- Express.js for HTTP servers
- Redis (ioredis client)
- MongoDB with Mongoose
- Docker & Docker Compose for containerization

---

## 🏗️ Project Structure

### 1. **01 Foundation** - Redis Theory & Concepts
**Purpose:** Understand Redis fundamentals

**Topics Covered:**
- What is Redis?
- Why Redis is needed
- Redis vs traditional databases
- Real-world architecture and use cases
- When and where to use Redis

**Key Points:**
- Redis is NOT a replacement for PostgreSQL, MongoDB, or MySQL
- Redis is an in-memory data structure store for caching, sessions, and real-time data
- Designed for high-speed data access

---

### 2. **02-setup-local-redis** - Redis & MongoDB Setup
**Purpose:** Set up local Redis and MongoDB connections

**What It Does:**
- Connects to Redis server
- Connects to MongoDB with Mongoose
- Provides health check endpoints

**Endpoints:**
- `GET /redis` - Check Redis connection status
- `GET /mongo` - Check MongoDB connection status

**Dependencies:**
- `express` - HTTP server framework
- `ioredis` - Redis client
- `mongoose` - MongoDB ODM

**Steps to Run:**
```bash
cd 02-setup-local-redis
pnpm install
pnpm dev
```

---

### 3. **03-site-banner** - Redis CRUD Operations
**Purpose:** Learn basic Redis operations (SET, GET, DELETE, EXISTS)

**Use Case:** Store and retrieve dynamic site banners with caching

**What It Does:**
- Store banner messages in Redis
- Retrieve cached banner messages
- Update and delete banners
- Check if banner exists

**Endpoints:**
- `POST /banner` - Create/Update banner message
  ```json
  { "message": "Your banner text" }
  ```
- `GET /banner` - Retrieve current banner
- `DELETE /banner` - Remove banner
- `GET /banner/exists` - Check if banner exists

**Redis Operations Used:**
- `SET` - Store data with key
- `GET` - Retrieve data
- `DEL` - Delete key
- `EXISTS` - Check if key exists

**Steps to Run:**
```bash
cd 03-site-banner
pnpm install
pnpm dev
```

---

### 4. **04-login-otp-with-ttl** - Redis with Expiration (TTL)
**Purpose:** Learn Redis TTL (Time To Live) and practical authentication

**Use Case:** Generate and validate OTP (One-Time Password) with automatic expiration

**What It Does:**
- Generate random 6-digit OTP
- Store OTP with 30-second expiration
- Automatically expire OTP after TTL
- Simulate SMS-based OTP authentication

**Endpoints:**
- `POST /otp` - Generate and store OTP
  ```json
  { "phone": "+919876543210" }
  ```

**Redis Operations Used:**
- `SET` with `EX` flag - Store with expiration in seconds
- Automatic key cleanup after TTL

**Steps to Run:**
```bash
cd 04-login-otp-with-ttl
pnpm install
pnpm dev
```

**Note:** In production, OTP should be sent via SMS (Twilio, MSG91, etc.) and NOT returned in response.

---

## ⚙️ Setup Instructions

### Prerequisites
- Docker & Docker Compose installed
- Node.js 18+ and pnpm installed
- Git (optional)

### Step 1: Start Redis & MongoDB Services

```bash
# In the project root directory
docker-compose up -d
```

This will start:
- **Redis** on `localhost:6379`
- **MongoDB** on `localhost:27017`

Verify services are running:
```bash
docker-compose ps
```

### Step 2: Navigate to a Module

```bash
cd 02-setup-local-redis  # or any other module folder
```

### Step 3: Install Dependencies

```bash
pnpm install
```

### Step 4: Run the Server

```bash
pnpm dev
```

Server will run on `http://localhost:3000`

---

## 🧪 Testing the Modules

### Module 02 - Connection Check
```bash
curl http://localhost:3000/redis
curl http://localhost:3000/mongo
```

### Module 03 - Banner Management
```bash
# Create/Update banner
curl -X POST http://localhost:3000/banner \
  -H "Content-Type: application/json" \
  -d '{"message":"Welcome to Redis!"}'

# Get banner
curl http://localhost:3000/banner

# Check if exists
curl http://localhost:3000/banner/exists

# Delete banner
curl -X DELETE http://localhost:3000/banner
```

### Module 04 - OTP Generation
```bash
# Generate OTP (valid for 30 seconds)
curl -X POST http://localhost:3000/otp \
  -H "Content-Type: application/json" \
  -d '{"phone":"+919876543210"}'
```

---

## 📚 Learning Path

**Follow this sequence for better understanding:**

1. **Start with Foundation** → Understand Redis concepts
2. **Run Module 02** → Set up connections
3. **Run Module 03** → Practice basic CRUD operations
4. **Run Module 04** → Learn about expiration and TTL

---

## 🔧 Environment Variables

Create a `.env` file in each module folder (optional):

```env
REDIS_URL=redis://localhost:6379
MONGO_URL=mongodb://localhost:27017/chai-aur-redis
```

If not specified, defaults to local connections.

---

## 📦 Package Manager

This project uses **pnpm** for package management.

To install globally:
```bash
npm install -g pnpm
```

---

## 🛑 Stopping Services

To stop Docker services:
```bash
docker-compose down
```

To remove volumes (⚠️ WARNING: Deletes data):
```bash
docker-compose down -v
```

---

## 💡 Key Redis Concepts Covered

| Concept | Module | Example |
|---------|--------|---------|
| Connection | 02 | Connecting to Redis server |
| SET/GET/DEL | 03 | Banner storage |
| EXISTS | 03 | Check if data exists |
| TTL/EX | 04 | OTP expiration |

---

## 📖 Additional Resources

- [Redis Official Documentation](https://redis.io/docs/)
- [ioredis GitHub](https://github.com/luin/ioredis)
- [Redis Commands](https://redis.io/commands/)
- [MongoDB Mongoose](https://mongoosejs.com/)

---

## 🚀 Next Steps

- Add more Redis data structures (Lists, Sets, Hashes, Sorted Sets)
- Implement rate limiting with Redis
- Add session management
- Implement pub/sub messaging
- Add Redis transactions
- Performance optimization and clustering

---

**Happy Learning! 🎉**
