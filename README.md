# 🌌 DelSafe Ecosystem & Package Hub

Central package hub, registry index, and community libraries repository for the **[DelSafe](https://github.com/affonsoelias/delsafe)** programming language (`affonsoelias/delsafe-ecosystem`).

Unlike the core compiler repository ([`affonsoelias/delsafe`](https://github.com/affonsoelias/delsafe)), this repository is dedicated to external libraries, adapters, and package registry metadata that extend DelSafe without bloating the base compiler toolchain.

---

## 📦 Official Reference Packages (`v0.1.0`)

| Package | Version | License | Source | Summary |
| :--- | :--- | :--- | :--- | :--- |
| **`delsafe-sqlite`** | `0.1.0` | MIT | [`packages/delsafe-sqlite`](packages/delsafe-sqlite) | Safe SQLite3 database driver and prepared-statement bindings (`system_libs: ["sqlite3"]`) |
| **`delsafe-jwt`** | `0.1.0` | MIT | [`packages/delsafe-jwt`](packages/delsafe-jwt) | RFC 7519 JSON Web Token (HS256) claims builder, signer, and verifier |
| **`delsafe-dotenv`** | `0.1.0` | MIT | [`packages/delsafe-dotenv`](packages/delsafe-dotenv) | Lightweight `.env` configuration file parser and environment loader |

### Quick Install & Test

```bash
# Search the registry
delsafec pkg search ""

# Add packages to any DelSafe project
delsafec pkg add delsafe-sqlite
delsafec pkg add delsafe-jwt
delsafec pkg add delsafe-dotenv

# Verify package tests across both Free Pascal and C99 backends
delsafec test --target=all
```

---

## 🏛️ Repository Structure

- **`packages/`**: Official, co-official, and community package directories / repositories.
- **`registry/`**: Public package registry catalog:
  - [`registry/index.json`](registry/index.json) — SemVer-indexed metadata mapping short package names (`delsafec pkg search`, `delsafec pkg add`, `delsafec pkg publish`) to verified checksums and package sources.

### Future Planned Official & Co-Official Packages
- **`delsafe-sql`**: Unified database drivers (PostgreSQL, MySQL/MariaDB, Firebird alongside SQLite) for DelSafe applications and backends.
- **`delsafe-log`**: Extended structured log sinks and rotation utilities for DelSafe services.

---

## 🔒 Security & Integrity Model

All packages distributed through the DelSafe ecosystem follow three core safety guarantees:

1. **Cryptographic Lockfile (`delsafe.lock`)**: Installed dependencies record exact source hashes and verification digests for strictly reproducible builds.
2. **Supply-Chain Auditing (`delsafec pkg audit`)**: Validates installed dependency integrity against canonical SHA-256 digests and flags tampered packages or unencrypted sources.
3. **Static Ownership & Type Safety**: External libraries are checked under DelSafe's static type system and Borrow Checker guarantees (`borrow`, `mut borrow`, `take`), and verified by automated CI across Linux and Windows (`delsafec --check-only` + `delsafec test --target=all`).

---

## 📜 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
