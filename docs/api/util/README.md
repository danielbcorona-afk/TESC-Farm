# Util Module

Stores shared Go utility functions used by the Harvest, Labor, and Sales modules so common logic stays in one place instead of being repeated across the codebase.

## Core Responsibilities

- **Database Connections:** Connects to and manages the application's SQLite database files (stored in `assets/`).
- **Authentication:** Handles authentication processes and access checks for API requests.
- **Shared Helpers:** Common functions reused across modules, such as formatting HTTP/JSON responses or loading settings from `configs/`.

## Documentation in This Module

- [Authentication](auth.md) — Handles authentication processes and access checks for API requests.
- [Database](db.md) — Connects to and manages the application's SQLite database files (stored in `assets/`).

## Formatting

- Run `gofmt` after editing any Go file to keep code formatting consistent.

## Related Documentation

- [farmapi Overview](../README.md)
- [Harvest Module](../harvest/README.md)
- [Labor Module](../labor/README.md)
- [Sales Module](../sales/README.md)
