# 🏭 Flat to Warehouse Build: Star Schema Transformation

An ETL pipeline that transforms flat job posting data (single CSV with embedded skill lists) into a normalized star schema using DuckDB—demonstrating **data transformation, dimensional modeling, and production-ready ETL practices**.


---

## 🧩 Problem & Context

Job posting data often arrives as a **flat CSV** with skills stored as a Python-style list string (e.g., `['SQL', 'Python', 'AWS']`)—not suitable for analytical queries or dimensional modeling.

**Challenge:** Analysts need to join on skills, aggregate by skill demand, and analyze salary by skill. A flat table with embedded lists prevents efficient querying and violates normalization principles.

**Solution:** ETL pipeline that loads the flat CSV, parses skill lists into normalized rows, and builds a star schema with `job_postings_fact`, `company_dim`, `skills_dim`, and `skills_job_dim` (bridge table). The result mirrors the warehouse structure used in Projects 1 and 2.

---

## 🧰 Tech Stack

- 🐤 **Database:** DuckDB (file-based OLAP with GCS integration via `httpfs`)
- 🧮 **Language:** SQL (DDL for schema, DML for transformation and loading)
- 📊 **Data Model:** Star schema (fact + dimensions + bridge table)
- 🛠️ **Development:** VS Code for SQL editing + Terminal for DuckDB CLI
- 🔧 **Automation:** Master script `build_warehouse.sql` for full pipeline execution
- 📦 **Version Control:** Git/GitHub for versioned scripts
- ☁️ **Storage:** Google Cloud Storage (`job_postings_flat.csv`)

---
### Quick Start

**Option 1: Master script**
```bash
duckdb -c ".read build_warehouse.sql"
```

**Option 2: Shell script**
```bash
chmod +x build_warehouse.sh
./build_warehouse.sh
```
