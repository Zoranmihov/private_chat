# 🛡️ Pchat

A **mobile-first, end-to-end encrypted messaging app** with a **stateless, scalable WebSocket backend** written in Go, using Redis for presence + message relay, PostgreSQL for persistence, and Docker for deployment.  

The project is self-hostable: you run your own backend server and distribute the Android APK to clients.

---

## 📱 Components

- **Android App** (Flutter, distributed as `apk/p_chat.apk`)
- **Backend Server** (Go, compiled into `server/pchat-server`)
- **Static Web UI**
  - `/setup` – web-based installer for first-time server configuration
  - `/admin-view` – simple admin panel for updating config & managing users

---

## ✨ Features

### 🧰 Setup Wizard
- Detects if configuration is complete (`config.json` check).
- Runs an interactive web UI at `/setup` if not yet configured.
- Collects and stores:
  - Admin account (username + password, hashed)
  - PostgreSQL connection info
  - Redis connection info
  - SMTP email settings
  - Signup toggle (`signup_enabled`)
- Generates self-signed TLS certificates for development.

### 👤 User Management
- Users can register with optional email/phone.
- OTP verification via email before activation.
- Accounts that remain unactivated are cleaned up automatically (weekly).
- Admin panel to manage configuration and users (excluding password resets).

### 🔑 Encryption
- End-to-end encryption:
  - Clients generate their own public/private keypairs.
  - Public key is stored server-side, private key never leaves the device.
  - Messages are encrypted client-side and can only be decrypted by recipients.
- TLS encryption (HTTPS/WSS):
  - Self-signed certs for dev, CA-signed for production.
  - Certificate pinning in the Flutter app prevents MITM attacks.

### 🔁 Messaging Flow
1. User A encrypts a message for User B.
2. Server authenticates via JWT and checks presence:
   - If recipient is online → forwards instantly over WebSocket.
   - If offline → queues in Redis with TTL.
3. When User B comes online → queued messages are delivered.
4. Messages are only decrypted client-side.

### 🧠 Presence Tracking
- Local in-memory map of active WebSocket connections.
- Online state synced across instances via Redis:
  - `SetUserOnline(userID)` → stored with `EX 60`.
  - TTL expiry automatically marks users offline.
- Pub/Sub ensures messages route correctly in multi-node setups.

### ✅ WebSocket Lifecycle
- `/ws` endpoint with JWT authentication.
- Extracts `user_id` from token claims.
- Subscribes to Redis channels for cross-node message delivery.
- Fetches and delivers offline messages on connect.
- Cleans up connections on disconnect.

---

## 🐳 Deployment

### Structure
