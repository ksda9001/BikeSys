# BikeSys · Bike Sharing Management System

[简体中文](README.md)

A desktop bike sharing management application built using Python Tkinter and SQLite3. Records are kept in a local database, without a separate database server.

## Features

- Local demo sign-in and a working-directory SQLite database.
- Bike revenue, operating status and location records.
- Regional revenue and customer data management.
- Tkinter forms and SQLite schema examples.

## Getting started

Install Python 3 with Tkinter support; storage uses the standard-library SQLite3 module. Historical bytecode indicates that Python 3.8 was used; other versions have not been retested.

From the repository directory:

```bash
python loginpage.py
```

The repository includes `bikesys.db`. Back it up and work on an isolated copy. The existing database does not need to be recreated for compatibility testing. Review schema creation or data insertion scripts before executing them against a copy, and do not use demo accounts or sample data to manage real customers.

## Layout

| File | Purpose |
| --- | --- |
| [loginpage.py](loginpage.py) | Application entry point and sign-in window |
| [main_page.py](main_page.py) | Main data management interface |
| [instructions.py](instructions.py) | Usage information window |
| [sqlite_check.py](sqlite_check.py) | SQLite checks |
| [sqlite_table_create.py](sqlite_table_create.py) | Schema creation |
| [sqlite_table_input.py](sqlite_table_input.py) | Example data insertion |

## Walkthrough (work on a copy)

From the working directory, confirm that GUI and SQLite modules are available:

```bash
python -c "import tkinter, sqlite3; print(sqlite3.sqlite_version)"
python loginpage.py
```

The sign-in window displays the local demonstration account hint; use the on-screen hint only in this demo. It is not an account-management authentication system. After signing in, select a module such as bike status, then use Query or Refresh to check the copied database. Practice Insert, Update or Delete only in a disposable copy and reopen the table to inspect the result.

SQLite is accessed relative to the working directory. If a table is missing or empty, first verify the project directory and copied `bikesys.db` file. Do not immediately recreate or reset the database.

## Status and license

This is a legacy local desktop project. The GUI was not rerun and the database was not modified in this documentation review. Actual customer information requires controlled storage and production-grade authentication rather than the demo configuration.

[GPL-3.0 or later](LICENSE); see [COPYING](COPYING).

