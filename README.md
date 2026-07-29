# 🛡️ CipherPay — Decentralized Offline Payment Protocol

[![Java 17](https://img.shields.io/badge/Java-17%2B-blue.svg)](https://adoptium.net/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.5-green.svg)](https://spring.io/projects/spring-boot)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)]()
[![License](https://img.shields.io/badge/License-MIT-purple.svg)]()

**CipherPay** is a high-throughput backend service and mesh network protocol simulator designed to solve payment processing in connectivity-deprived environments (e.g. subterranean transit, disaster zones, basements). It allows offline users to broadcast encrypted payment instructions peer-to-peer over a device-to-device mesh until an internet-connected bridge device delivers the transaction to the backend for atomic settlement.

---

## 📐 System Architecture

```mermaid
sequenceDiagram
    autonumber
    actor Alice as Offline Sender (Basement)
    participant Mesh as Peer-to-Peer Mesh (Gossip)
    actor Bridge as Bridge Node (Walks Outside / 4G)
    participant Backend as CipherPay Ingestion API
    participant Cache as Idempotency Engine
    participant DB as Ledger Database

    Alice->>Alice: 1. Generate AES-256-GCM key & Encrypt Payment (PIN, Nonce, Time)
    Alice->>Alice: 2. Encrypt AES key with Server RSA-2048 Public Key
    Alice->>Mesh: 3. Broadcast MeshPacket (TTL=5)
    Mesh->>Bridge: 4. Hop-by-Hop Gossip Routing
    Bridge->>Backend: 5. POST /api/bridge/ingest (HTTPS Upload)
    Backend->>Cache: 6. Atomic SHA-256 Hash Claim (putIfAbsent)
    alt Duplicate Packet (Already Claimed)
        Cache-->>Backend: Existing Hash Found
        Backend-->>Bridge: 409 / DUPLICATE_DROPPED (Short-Circuit)
    else First Delivery
        Cache-->>Backend: Hash Claimed Successfully
        Backend->>Backend: 7. RSA Decrypt AES Key & AES-GCM Decrypt Payload
        Backend->>Backend: 8. Freshness Verification (signedAt within 24h)
        Backend->>DB: 9. Transactional Settlement (@Version Optimistic Lock)
        DB-->>Backend: Settlement Confirmed
        Backend-->>Bridge: 200 OK / SETTLED
    end
```

---

## 💡 Core Engineering Challenges & Solutions

### 1. Untrusted Intermediaries & Privacy (Hybrid Cryptography)
* **Challenge:** Intermediate phones routing packets can eavesdrop on transaction metadata or tamper with payment amounts.
* **Solution:** **RSA-OAEP + AES-256-GCM Hybrid Encryption**. 
  * The client encrypts payment details (`PaymentInstruction`) using a randomly generated **AES-256** key in **GCM mode** (Galois/Counter Mode).
  * The AES key is wrapped with the backend's **RSA-2048** public key.
  * **Integrity Guarantee:** AES-GCM produces an authentication tag. Any single-bit bitflip by an intermediary causes decryption failure (`INVALID`), protecting against tampering.

### 2. The Duplicate-Delivery Storm (Distributed Idempotency)
* **Challenge:** Multiple bridge nodes holding the same packet might regain internet connectivity simultaneously, sending duplicate settlement POST requests in parallel.
* **Solution:** **Atomic Ciphertext Hash Locking**.
  * Upon receiving a payload, the backend computes `SHA-256(ciphertext)`.
  * It attempts an atomic claim in the `IdempotencyService` (`ConcurrentHashMap.putIfAbsent`, simulating Redis `SETNX`).
  * If claimed, processing continues. Duplicate attempts are dropped immediately with zero CPU spent on RSA decryption or database lock acquisition.
  * **Defense-in-Depth:** A database-level `UNIQUE` constraint on `transactions.packet_hash` acts as an absolute safety barrier against double-spending.

### 3. Replay Attacks & Re-Ordering
* **Challenge:** An attacker recording encrypted traffic could re-broadcast old packets days later.
* **Solution:**
  * **Payload Timestamps:** Encrypted payloads include `signedAt` epoch milliseconds; packets older than 24 hours are rejected.
  * **Crypto Nonce:** Unique UUID nonces ensure that two legitimate identical payments produce distinct ciphertexts and distinct hashes.

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| **Language & Runtime** | Java 17 (JDK 17 LTS) |
| **Framework** | Spring Boot 3.3.5, Spring Data JPA, Spring Validation |
| **Database** | H2 In-Memory Database (Development/Testing), JPA/Hibernate |
| **Cryptography** | Java Security Standard Library (`Cipher`, `KeyGenerator`, `MessageDigest`), RSA-2048, AES-256-GCM |
| **Frontend / Dashboard** | Thymeleaf, Modern CSS (Glassmorphism Dark Theme) |
| **Build & Test** | Maven 3, JUnit 5, Spring Boot Test, Concurrent Thread Pool Testing |

---

## 📁 Repository Structure

```
cipher-pay/
├── pom.xml                                  # Build configuration & dependencies
├── mvnw, mvnw.cmd                           # Executable Maven Wrapper
├── README.md                                # Project documentation
└── src/
    ├── main/
    │   ├── resources/
    │   │   ├── application.properties           # App & DB configurations
    │   │   └── templates/dashboard.html         # Interactive web visualizer
    │   └── java/com/cipherpay/
    │       ├── CipherPayApplication.java        # Main Spring Boot bootstrap
    │       ├── config/                      
    │       │   └── AppConfig.java               # App Beans & Scheduled Cache Eviction
    │       ├── controller/                  
    │       │   ├── ApiController.java           # REST Ingestion & Mesh Endpoints
    │       │   └── DashboardController.java     # Web Dashboard Controller
    │       ├── crypto/                      
    │       │   ├── HybridCryptoService.java     # RSA-OAEP + AES-256-GCM Core Crypto
    │       │   └── ServerKeyHolder.java         # Server RSA-2048 Key Pair Manager
    │       ├── model/                       
    │       │   ├── Account.java                 # Ledger Account (@Version Optimistic Lock)
    │       │   ├── Transaction.java             # Transaction History Ledger
    │       │   ├── MeshPacket.java              # Envelope payload for gossip routing
    │       │   └── PaymentInstruction.java      # Cleartext payment structure
    │       └── service/                     
    │           ├── BridgeIngestionService.java  # Main Ingestion Pipeline
    │           ├── IdempotencyService.java      # Atomic Compare-and-Set Hash Lock
    │           ├── SettlementService.java       # Transactional DB Settlement
    │           ├── MeshSimulatorService.java    # Peer-to-Peer Gossip Engine
    │           └── VirtualDevice.java           # Virtual Mesh Node
    └── test/
        └── java/com/cipherpay/
            └── IdempotencyConcurrencyTest.java  # 3-Thread Concurrent Ingestion Test Suite
```

---

## ⚡ Quickstart & Running Locally

### Prerequisites
* **JDK 17 or higher** installed (`java -version`)

### 1. Build and Run Application

On Linux/macOS:
```bash
./mvnw spring-boot:run
```

On Windows (PowerShell / CMD):
```cmd
.\mvnw.cmd spring-boot:run
```

### 2. Access Visual Dashboard
Once the console prints `Started CipherPayApplication`, navigate to:
👉 **`http://localhost:8080`**

The dashboard allows you to:
1. **Inject** a new encrypted payment packet into an offline phone (`phone-alice`).
2. **Gossip** packets peer-to-peer across 5 virtual mesh nodes.
3. **Bridge Flush** simulate a phone walking outside and uploading packets over 4G to `/api/bridge/ingest`.

### 3. H2 Database Console
Access in-memory database at `http://localhost:8080/h2-console`  
* **JDBC URL:** `jdbc:h2:mem:cipherpay`  
* **Username:** `sa` | **Password:** *(leave blank)*

---

## 🧪 Testing & Verification

Run the full automated test suite:
```bash
./mvnw test
```

### Key Integration Tests (`IdempotencyConcurrencyTest.java`):
* **`singlePacketDeliveredByThreeBridgesSettlesExactlyOnce`**: Fires 3 concurrent threads delivering the same packet simultaneously to `/api/bridge/ingest`. Verifies that exactly one thread settles, two are dropped as duplicates, and account balances are mutated exactly once.
* **`tamperedCiphertextIsRejected`**: Mutates a byte in the encrypted payload and asserts that decryption fails safely without corrupting database state.
* **`encryptDecryptRoundTrip`**: Validates hybrid key serialization and GCM tag verification.

---

## 📡 REST API Reference

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/bridge/ingest` | **Primary Production Ingestion API** for bridge devices |
| `GET` | `/api/server-key` | Fetch server's base64-encoded RSA public key |
| `GET` | `/api/accounts` | Fetch all user accounts and current balances |
| `GET` | `/api/transactions` | Fetch audit ledger history |
| `POST` | `/api/demo/send` | Simulate offline client encryption and injection |
| `POST` | `/api/mesh/gossip` | Trigger one round of peer-to-peer gossip |
| `POST` | `/api/mesh/flush` | Trigger bridge upload to backend |
| `POST` | `/api/mesh/reset` | Clear simulation mesh and idempotency cache |

---

## 🎯 Production Considerations & Roadmap

| Feature | Current Demo Implementation | Production Implementation |
|---|---|---|
| **Idempotency** | Thread-safe `ConcurrentHashMap` | Distributed Redis (`SET NX EX`) cluster |
| **Key Storage** | Memory-generated RSA-2048 keypair | AWS KMS / HashiCorp Vault / HSM |
| **Mesh Transport** | In-memory simulator (`MeshSimulatorService`) | Native BLE (Bluetooth Low Energy) / Wi-Fi Direct |
| **Database** | In-memory H2 | PostgreSQL / CockroachDB with read-replicas |
| **Ingestion** | Synchronous REST API | Asynchronous Event Stream (Apache Kafka / RabbitMQ) |

---

## 📄 License

This project is open-source under the MIT License.
