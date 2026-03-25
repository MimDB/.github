# MimDB

**MimDB** is a backend platform designed to provide the core primitives most applications need - without requiring a managed-service dependency.

It is being developed as both a **self-hostable system** and a **managed service**, with a strong focus on correctness, isolation, and operational transparency.

> 🚧 MimDB is currently under active development.  
> Public releases, documentation, and install guides will be published as the platform stabilises.

---

## What is MimDB?

MimDB aims to provide a cohesive backend experience built around a PostgreSQL core, combining:

- A full PostgreSQL database per project
- Authentication and authorisation
- Realtime subscriptions
- Auto-generated REST APIs
- File/object storage

All components are designed to work together as a single platform, rather than a collection of loosely coupled services.

---

## Design Goals

MimDB is built with the following principles in mind:

- **Self-hostable by default**  
  Run MimDB on your own infrastructure with full control over data, networking, and upgrades.

- **Managed-ready**  
  The same architecture supports a hosted offering without forking the system or introducing special cases.

- **Strong isolation**  
  Clear boundaries between projects and tenants, enforced at the database and API layers.

- **Operational clarity**  
  Transparent configuration, predictable resource usage, and minimal hidden behaviour.

- **Infrastructure-first**  
  Designed for operators and developers who care about how their systems actually run.

---

## Status

MimDB is in the **pre-release** phase.

Current work includes:

- Core PostgreSQL integration
- Multi-tenant isolation strategies
- Authentication and JWT handling
- Connection pooling and resource management
- API surface definition
- Operational and deployment tooling

Details will evolve as the first public version approaches.

---

## Roadmap (High Level)

- [ ] Initial public release
- [ ] Self-hosting documentation
- [ ] Local development tooling
- [ ] Managed service preview
- [ ] API reference and examples

This roadmap is intentionally high-level and subject to change.

---

## Open Source & Licensing

Licensing details will be finalised prior to the first public release.  
The intent is to support open development while protecting the long-term sustainability of the project.

---

## Community & Updates

- GitHub: https://github.com/MimDB
- Issues and discussions will open closer to the first release

---

_MimDB is developed by Offworld Group._
