# Architecture Overview

- **frontend/** — Vue 3 SPA (see frontend/README once initialized)
- **backend/**  — Spring Boot modular monolith, one package per domain (auth, property, listing, agent, agency, appointment, etc.)
- **db/migration/** — Flyway/Liquibase migration scripts
- Full requirements: see docs/REQUIREMENTS.md
