Oracle Pluggable Database Assignment II


Elsie Tona
29743
Database Development with PL/SQL Assignement II

Assignment Overview

This assignment demonstrates practical implementation of Oracle Multitenant Architecture using Pluggable Databases (PDBs).

The tasks performed include:
Creating a new Pluggable Database (PDB)
Opening and verifying the PDB
Creating a user inside the PDB
Creating and deleting a temporary PDB
Accessing Oracle Enterprise Manager (OEM)


Oracle Environment Used
Oracle Database 19c
SQL*Plus
Windows 11
GitHub for documentation

Explanation of each task

Task 1: Create a New Pluggable Database

Created PDB:
YOURNAME_pdb_STUDENTID

Steps performed:
1. Connected as SYSDBA
2. Verified existing PDBs
3. Created a new PDB
4. Opened the PDB
5. Switched session to the PDB
6. Created a new user inside the PDB
7. Granted required privileges

Verification:
- SHOW PDBS confirmed PDB status as OPEN
- User verified in DBA_USERS

Screenshots:
- PDB creation
- PDB opened
- User created successfully

---

## ✅ Task 2: Create and Delete Temporary PDB

Temporary PDB created:
YOURNAME_to_delete_pdb_STUDENTID

Steps performed:
1. Created temporary PDB
2. Opened and verified it
3. Closed the PDB
4. Dropped the PDB including datafiles

Verification:
- SHOW PDBS confirms deletion

Screenshots:
- Temporary PDB creation
- Confirmation of deletion

---

Task 3: Oracle Enterprise Manager (OEM)
Oracle Enterprise Manager was accessed successfully.

Verified:
- Database instance
- Created PDB
- System dashboard

Screenshot included showing OEM dashboard.

---

Challenges Faced

While attempting to delete a Pluggable Database, the error ORA-65040: operation not allowed from within a pluggable database occurred.
This happened because the command was executed while connected inside a PDB.

The issue was resolved by switching back to the root container using:
ALTER SESSION SET CONTAINER = CDB$ROOT;
After returning to CDB$ROOT, the DROP PLUGGABLE DATABASE command executed successfully.


 Conclusion

The assignment successfully demonstrated understanding of:
- Oracle Multitenant Architecture
- PDB lifecycle management
- User creation and privilege assignment
- Database administration fundamentals



I confirm that this assignment was completed individually and all commands were executed by me in my Oracle environment.
