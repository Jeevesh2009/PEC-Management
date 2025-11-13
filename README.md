# PEC-Management

Lightweight management system for the Physical Education Centre (PEC). This repository contains the project report, database dump and a Python CLI that interacts with the PEC MySQL database.

## Contents
- [phase1/Proj_phase1.md](phase1/Proj_phase1.md) — project report (markdown)  
- [phase1/Proj_phase1.tex](phase1/Proj_phase1.tex) — project report (LaTeX)  
- [Phase2/42.md](Phase2/42.md) — ER diagram notes for Phase 2  
- [phase4/pec.py](phase4/pec.py) — CLI application (Python). Key functions:
  - [`pec.addStudent`](phase4/pec.py)
  - [`pec.addStaff`](phase4/pec.py)
  - [`pec.addFitnessChallenge`](phase4/pec.py)
  - [`pec.removeSport`](phase4/pec.py)
  - [`pec.removeEquipment`](phase4/pec.py)
  - [`pec.liststudents`](phase4/pec.py)
  - [`pec.liststaff`](phase4/pec.py)
  - [`pec.updateStudent`](phase4/pec.py)
  - [`pec.updateStaff`](phase4/pec.py)
  - [`pec.updateFitnessChallenge`](phase4/pec.py)
  - [`pec.RetrieveSportsDay`](phase4/pec.py)
  - [`pec.RetriveEquipment`](phase4/pec.py)
  - [`pec.FundReleased`](phase4/pec.py)
  - [`pec.Total_Pending_Salary`](phase4/pec.py)
  - [`pec.SearchSportbyName`](phase4/pec.py)
  - [`pec.SearchPartialChallengeName`](phase4/pec.py)
  - [`pec.AvgStudents`](phase4/pec.py)
  - [`pec.dispatch`](phase4/pec.py)
- [phase4/pec.sql](phase4/pec.sql) — MySQL dump to create the PEC schema and seed data

## Quick start

1. Create the database and import schema/data:
   ```sh
   mysql -u <user> -p -e "CREATE DATABASE IF NOT EXISTS PEC;"
   mysql -u <user> -p PEC < phase4/pec.sql
   ```

2. Install Python dependency:
   ```sh
   pip install pymysql
   ```

3. Run the CLI:
   ```sh
   python3 phase4/pec.py
   ```
   The script prompts for MySQL username/password and presents the menu. The options map to the functions listed above (see [`pec.dispatch`](phase4/pec.py)).

## Notes and caveats
- The CLI uses [pymysql](https://pypi.org/project/PyMySQL/) and expects a local MySQL server with the `PEC` database.
- The SQL dump is in [phase4/pec.sql](phase4/pec.sql).
- Review and fix any schema or query inconsistencies before running on production data.

## References
- Project report: [phase1/Proj_phase1.md](phase1/Proj_phase1.md) and [phase1/Proj_phase1.tex](phase1/Proj_phase1.tex)  
- ER changes and notes: [Phase2/42.md](Phase2/42.md)  
- CLI: [phase4/pec.py](phase4/pec.py)  
- SQL dump: [phase4/pec.sql](phase4/pec.sql)

## Contributing
Open an issue or submit a PR with focused changes (bugfix, SQL/schema update, or improvements to the CLI).
