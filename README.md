# PEC-Management

Lightweight management system for the Physical Education Centre (PEC). This repository contains the project report, database dump and a Python CLI that interacts with the PEC MySQL database.

## Contents
- [Project/phase1/Proj_phase1.md](Project/phase1/Proj_phase1.md) — project report (markdown)  
- [Project/phase1/Proj_phase1.tex](Project/phase1/Proj_phase1.tex) — project report (LaTeX)  
- [Project/Phase2/42.md](Project/Phase2/42.md) — ER diagram notes for Phase 2  
- [Project/phase4/pec.py](Project/phase4/pec.py) — CLI application (Python). Key functions:
  - [`pec.addStudent`](Project/phase4/pec.py)
  - [`pec.addStaff`](Project/phase4/pec.py)
  - [`pec.addFitnessChallenge`](Project/phase4/pec.py)
  - [`pec.removeSport`](Project/phase4/pec.py)
  - [`pec.removeEquipment`](Project/phase4/pec.py)
  - [`pec.liststudents`](Project/phase4/pec.py)
  - [`pec.liststaff`](Project/phase4/pec.py)
  - [`pec.updateStudent`](Project/phase4/pec.py)
  - [`pec.updateStaff`](Project/phase4/pec.py)
  - [`pec.updateFitnessChallenge`](Project/phase4/pec.py)
  - [`pec.RetrieveSportsDay`](Project/phase4/pec.py)
  - [`pec.RetriveEquipment`](Project/phase4/pec.py)
  - [`pec.FundReleased`](Project/phase4/pec.py)
  - [`pec.Total_Pending_Salary`](Project/phase4/pec.py)
  - [`pec.SearchSportbyName`](Project/phase4/pec.py)
  - [`pec.SearchPartialChallengeName`](Project/phase4/pec.py)
  - [`pec.AvgStudents`](Project/phase4/pec.py)
  - [`pec.dispatch`](Project/phase4/pec.py)
- [Project/phase4/pec.sql](Project/phase4/pec.sql) — MySQL dump to create the PEC schema and seed data

## Quick start

1. Create the database and import schema/data:
   ```sh
   mysql -u <user> -p -e "CREATE DATABASE IF NOT EXISTS PEC;"
   mysql -u <user> -p PEC < Project/phase4/pec.sql
   ```

2. Install Python dependency:
   ```sh
   pip install pymysql
   ```

3. Run the CLI:
   ```sh
   python3 Project/phase4/pec.py
   ```
   The script prompts for MySQL username/password and presents the menu. The options map to the functions listed above (see [`pec.dispatch`](Project/phase4/pec.py)).

## Notes and caveats
- The CLI uses [pymysql](https://pypi.org/project/PyMySQL/) and expects a local MySQL server with the `PEC` database.
- The SQL dump is in [Project/phase4/pec.sql](Project/phase4/pec.sql).
- Review and fix any schema or query inconsistencies before running on production data.

## References
- Project report: [Project/phase1/Proj_phase1.md](Project/phase1/Proj_phase1.md) and [Project/phase1/Proj_phase1.tex](Project/phase1/Proj_phase1.tex)  
- ER changes and notes: [Project/Phase2/42.md](Project/Phase2/42.md)  
- CLI: [Project/phase4/pec.py](Project/phase4/pec.py)  
- SQL dump: [Project/phase4/pec.sql](Project/phase4/pec.sql)

## Contributing
Open an issue or submit a PR with focused changes (bugfix, SQL/schema update, or improvements to the CLI).