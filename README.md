# Secure Vault API 🔐

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688.svg)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57.svg)
![Hardware](https://img.shields.io/badge/Hardware-Raspberry_Pi-C51A4A.svg)

A self-hosted, fully sovereign cloud storage backend designed to run efficiently on a Raspberry Pi. 

## 📌 Purpose of Development
This project was built to provide absolute data privacy and hardware ownership. It serves as a personal cloud alternative, eliminating reliance on third-party providers while maintaining high-speed access to personal and shared files. The database and architecture are pre-configured for End-to-End Encryption (E2EE).

## 🛠️ Tech Stack
* **Backend Framework:** FastAPI (Python)
* **Server/Concurrency:** Uvicorn (ASGI)
* **Database:** SQLite3 (with enforced foreign keys and atomic rollbacks)
* **Target Hardware:** Raspberry Pi + External SSD
* **Expected Client:** Flutter (Mobile/Cross-platform)

## 🚀 Core Functionality
* **Zero-RAM File Streaming:** Handles massive file uploads/downloads via chunked byte-streaming directly to the SSD, preventing memory overflow on low-spec hardware.
* **Robust Session Management:** Multi-device login support with strict expiry tracking, token invalidation, and device auditing.
* **Secure File Sharing:** Infrastructure built for Envelope Encryption, allowing users to share files via unique Data Encryption Keys (DEKs) without exposing their master vault.
* **Storage Partitioning:** Logically allocates physical SSD space into manageable 64GB "Containers" with strict user quotas.
* **Master/Admin Controls:** Superuser oversight for storage telemetry, physical infrastructure wiping, and failsafe key recovery.

## 📈 Scalability & Architecture
* **Asynchronous I/O:** Built on FastAPI's async event loop, allowing the Pi to handle concurrent chunked file streams and API requests without blocking.
* **Stateless Validation:** All incoming data is strictly typed and validated at the API edge using Pydantic models.
* **Upgrade-Ready Cryptography:** The database schema is fully normalized and pre-configured with E2EE placeholders (`encrypted_dek`, `iv`, `key_derivation_func`). Transitioning from plaintext to zero-knowledge encryption requires zero schema migrations.

## 🔮 Future Prospects
- [ ] **Activate E2EE:** Wire the frontend client to generate DEKs and populate the encryption database placeholders.
- [ ] **Automated Garbage Collection:** Implement async cron jobs to sweep the SSD for orphaned `.blob` files lacking database references.
- [ ] **Mobile Client Deployment:** Connect the FastAPI endpoints to the Flutter mobile application for a seamless end-user experience.

## 💻 Getting Started

### Prerequisites
* Python 3.10+
* A mounted external drive (SSD recommended) for blob storage.

### Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/yourusername/secure-vault-api.git](https://github.com/yourusername/secure-vault-api.git)
   cd secure-vault-api
