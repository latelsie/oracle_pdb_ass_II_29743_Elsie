Oracle Pluggable Database Assignment II


Elsie Tona
29743
Database Development with PL/SQL Group B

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
el_pdb_29743

Steps performed:
1. Connected as SYSDBA:
Logged into the Container Database with administrative privileges required to create and manage Pluggable Databases.

2. Verified existing PDBs
Checked the current pluggable databases using SHOW PDBS to confirm the active container and ensure no naming conflicts.

3. Created a new PDB
Executed the CREATE PLUGGABLE DATABASE command to generate a new isolated database within the container environment.

4. Opened the PDB
Used ALTER PLUGGABLE DATABASE OPEN to activate the PDB and make it accessible for operations.
Switched session to the PDB

5. Changed the current session to the newly created PDB using ALTER SESSION SET CONTAINER in order to perform local operations inside it.

6. Created a new user inside the PDB
Defined a local application user within the PDB to allow database access and object creation.

7. Granted required privileges
Assigned appropriate roles (such as CONNECT and RESOURCE) to enable the user to log in and perform basic database operations.

Verification:
SHOW PDBS confirmed PDB status as OPEN
User verified in DBA_USERS

Screenshots:
PDB creation
PDB opened
User created successfully

Task 2: Create and Delete Temporary PDB

Temporary PDB created:
el_to_delete_pdb_29743

1. Created a temporary PDB – Initialized a new pluggable database (PDB) for testing purposes.

2. Opened and verified the PDB – Opened the PDB and ensured it was accessible and functioning correctly.

4. Closed the PDB – Safely closed the PDB after verification.

5. Dropped the PDB including datafiles – Removed the PDB along with all associated datafiles to clean up resources.

Verification:
SHOW PDBS confirms deletion

Screenshots:
Temporary PDB creation
Confirmation of deletion

Task 3: Oracle Enterprise Manager (OEM)

Oracle Enterprise Manager (OEM) was accessed successfully, confirming that the web-based interface for managing and monitoring Oracle databases is operational and responsive. This allows for administration tasks, performance monitoring, and database management to be performed efficiently. by logging with in this site used: https://localhost:5500/em/

Verified:
Database instance
Created PDB
System dashboard

Screenshot included showing OEM dashboard:
screenshot of the OEM dashboard.png

Challenges Faced

While attempting to delete a Pluggable Database, the error ORA-65040: operation not allowed from within a pluggable database occurred.
This happened because the command was executed while connected inside a PDB.

The issue was resolved by switching back to the root container using:
ALTER SESSION SET CONTAINER = CDB$ROOT;
After returning to CDB$ROOT, the DROP PLUGGABLE DATABASE command executed successfully.


Conclusion

A temporary Pluggable Database (PDB) was created, opened, verified, and a temporary PDB was created and closed, as well as  dropped along with its datafiles. Additionally, Oracle Enterprise Manager was accessed successfully to ensure the database management interface was operational.

I confirm that this assignment was completed individually and all commands were executed by me in my Oracle environment.
