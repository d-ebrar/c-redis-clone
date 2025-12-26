# LiteKV: A Mini-Redis Implementation in C

This project is a high-performance, in-memory key-value store built from scratch in C. The goal is to deeply understand the internal mechanisms of database systems like Redis.

**🚧 Status:** Under Development

## 🎯 Technical Goals
* **Core Data Structure:** Custom implementation of a Hash Map with collision handling (Chaining/Open Addressing).
* **Networking:** TCP Socket server supporting multiple concurrent clients.
* **Protocol:** Custom serialization protocol for client-server communication.
* **Memory Management:** Strict memory safety with zero leaks (verified via Valgrind).
* **Persistence:** Snapshotting in-memory data to disk (serialization).

## 🛠 Tech Stack
* **Language:** C (C99 or C11 Standard)
* **Build System:** Make
* **Tools:** GDB, Valgrind, Docker (optional later)

## 🚀 Roadmap
- [ ] **Phase 1:** Core Hash Map implementation & Unit Tests
- [ ] **Phase 2:** Command Parser & Serialization Protocol
- [ ] **Phase 3:** TCP Server Setup (Socket Programming)
- [ ] **Phase 4:** Networking & Concurrency Handling
- [ ] **Phase 5:** Persistence (Save/Load from disk)
- [ ] **Phase 6:** Stress Testing & Optimization

## 📦 How to Build
```bash
make all
./lite-kv-server
