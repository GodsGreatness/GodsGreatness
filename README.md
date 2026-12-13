# Prince Nobel Manye (`GodsGreatness`)

**Computer Engineering Student · Systems, Backend & Protocol Engineering**

> *"Build and scale on the fly. Straining limits — coming close to the sun as humanly possible; sail not on wings of wax."*

I design and build **verified software systems across the stack** — from low-level OS schedulers and memory-safe C++17 data structures to concurrent Java/Spring Boot job engines, Jetpack Compose Android apps, and security-tested Solidity smart contracts.

---

### Core Engineering Focus

- **Systems & Algorithms:** C++17, CMake/Ninja, ASan/UBSan sanitizers, OS CPU scheduling, AVL invariants, empirical scaling benchmarks
- **Backend & Distributed Processing:** Java 21, Spring Boot 3, JWT/RBAC, Priority Worker Pools, Exponential Backoff + DLQ, PostgreSQL, Redis, Docker
- **Frontend & Mobile:** Kotlin, Jetpack Compose, Material 3, Room SQLite, WorkManager, React 18, TypeScript, Vite
- **Web3 & Protocol Security:** Solidity `0.8.28`, OpenZeppelin v5, Hardhat, flash-loan snapshot resistance, reentrancy defense, gas profiling
- **Engineering Discipline:** Automated unit & integration tests, cross-platform GitHub Actions CI, reproducible builds, clean documentation

---

### Featured Showcase Repositories

| Domain | Repository | Stack | Verification & CI |
| :--- | :--- | :--- | :--- |
| **Systems Programming** | [**cpu-process-scheduler**](https://github.com/GodsGreatness/cpu-process-scheduler) | C++17, CMake, Ninja | [![CI](https://github.com/GodsGreatness/cpu-process-scheduler/actions/workflows/ci.yml/badge.svg)](https://github.com/GodsGreatness/cpu-process-scheduler/actions) |
| **Algorithms & Memory Safety** | [**dsa-core-cpp**](https://github.com/GodsGreatness/dsa-core-cpp) | C++17, RAII, ASan/UBSan | [![CI](https://github.com/GodsGreatness/dsa-core-cpp/actions/workflows/ci.yml/badge.svg)](https://github.com/GodsGreatness/dsa-core-cpp/actions) |
| **Full-Stack & Async Workers** | [**Job-Management-System**](https://github.com/GodsGreatness/Job-Management-System) | Java 21, Spring Boot, React/TS, Docker | [![CI](https://github.com/GodsGreatness/Job-Management-System/actions/workflows/ci.yml/badge.svg)](https://github.com/GodsGreatness/Job-Management-System/actions) |
| **Mobile Engineering** | [**stoic-pulse-android**](https://github.com/GodsGreatness/stoic-pulse-android) | Kotlin, Compose, Room, WorkManager | [![CI](https://github.com/GodsGreatness/stoic-pulse-android/actions/workflows/ci.yml/badge.svg)](https://github.com/GodsGreatness/stoic-pulse-android/actions) · [v1.0.0 APK](https://github.com/GodsGreatness/stoic-pulse-android/releases/tag/v1.0.0) |
| **Web3 & Smart Contracts** | [**dao-governance-contracts**](https://github.com/GodsGreatness/dao-governance-contracts) | Solidity 0.8.28, OpenZeppelin v5, Hardhat | [![CI](https://github.com/GodsGreatness/dao-governance-contracts/actions/workflows/ci.yml/badge.svg)](https://github.com/GodsGreatness/dao-governance-contracts/actions) |

---

### Architecture Highlights Across Projects

- **Memory-Safe Low-Level C++ (`dsa-core-cpp`, `cpu-process-scheduler`):** Custom raw-buffer Rule-of-5 `Vector<T>`, recursive AVL rotation invariant verification across randomized insertions/deletions, OS process preemption + dynamic priority aging, all verified under **GCC, Clang, MSVC, AddressSanitizer, and UndefinedBehaviorSanitizer**.
- **Fault-Tolerant Java Worker Engine (`Job-Management-System`):** Multi-threaded bounded `WorkerPoolEngine` executing priority-ordered ATS jobs with `@Version` optimistic locking, idempotency keys, exponential backoff retries, and 1-click **Dead-Letter Queue (DLQ)** replay.
- **Cryptographic Mobile Vault (`stoic-pulse-android`):** Unified Jetpack Compose application featuring salted **PBKDF2WithHmacSHA256** (120k iterations) local authentication, cascading Room SQLite relations, and reboot-safe **WorkManager** reminders.
- **Exploit-Tested On-Chain Governance (`dao-governance-contracts`):** Complete DAO lifecycle (`GovToken` → `DaoGovernor` → `GovernanceTimelock` → `TreasuryVault` & soulbound `CouncilBadgeNFT`) tested against live `ReentrantAttacker` callbacks and post-snapshot flash-loan attacks (**86.76% statement coverage**).
