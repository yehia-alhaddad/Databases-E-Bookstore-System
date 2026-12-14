# E-Bookstore Relational Database System

A relational database design and SQL Server (T-SQL) implementation for an E-Bookstore system alongside normalized multi-table sample databases (store, invoicing, inventory, HR).

## Contents
- **SQL Scripts (`sql/`):**
  - `create-databases.sql` — Master database initialization
  - `create-db-store.sql`, `create-db-invoicing.sql`, `create-db-inventory.sql`, `create-db-hr.sql` — Normalized table definitions, keys, and sample records
  - `SQLQuery1.sql` — Exploratory queries and DML operations
- **Documentation (`docs/`):**
  - E-Bookstore table specifications (`all E-Bookstore database tables.txt`, `database tables.txt`) and entity-relationship cardinality reference (`3 types of relationship between entities.docx`).

## Repository Structure
``text
├── sql/
├── docs/
└── README.md
``

## Tech Stack
- SQL, Microsoft SQL Server (T-SQL)