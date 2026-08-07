# LockElite — Payment Microservice (MongoDB)

## Architecture
- **lockelite-backend** (port 8080) — monolith: MySQL (lockelite1_db)
- **payment-service**   (port 8081) — microservice: MongoDB (payment_db)
- **lockelite-frontend** (port 5173) — React/Vite

## Prerequisites
- MySQL running (for monolith)
- MongoDB running locally on port 27017 (no setup needed — payment_db is auto-created)

## Start order

### 1. Start MongoDB (if not already running)
```bash
# macOS
brew services start mongodb-community

# Ubuntu/Linux
sudo systemctl start mongod

# Windows
net start MongoDB
```

### 2. Start lockelite-backend (monolith, MySQL)
```bash
cd lockelite-backend
./mvnw spring-boot:run
# Runs on port 8080
```

### 3. Start payment-service (MongoDB)
```bash
cd payment-service
./mvnw spring-boot:run
# Runs on port 8081
# MongoDB collection "payments" in database "payment_db" is auto-created
```

### 4. Start frontend
```bash
cd lockelite-frontend
npm install
npm run dev
# Vite proxies:
#   /api/payments  → http://localhost:8081
#   /api/*         → http://localhost:8080
```

## MongoDB details
- Connection: mongodb://localhost:27017/payment_db
- Collection: payments
- Document ID: MongoDB ObjectId (String)
- No schema.sql needed — Spring Data MongoDB auto-creates the collection

## Swagger UIs
- Monolith:       http://localhost:8080/swagger-ui.html
- Payment svc:    http://localhost:8081/swagger-ui.html
