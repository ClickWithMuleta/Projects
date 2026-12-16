# Harar Hospital Management System

[![PHP](https://img.shields.io/badge/PHP-8.6-777bb4?style=flat-square&logo=php)](https://www.php.net/)
[![MySQL / MariaDB](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-SQL-00758f?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![XAMPP](https://img.shields.io/badge/XAMPP-8.5.13-fb7a24?style=flat-square&logo=xampp&logoColor=white)](https://www.apachefriends.org/)
[![mysqli](https://img.shields.io/badge/PHP-mysqli-777bb4?style=flat-square&logo=php)](https://www.php.net/manual/en/book.mysqli.php)

A web-based hospital management application built with PHP and MySQL. It organizes patient intake and care workflows across reception, doctors, laboratory, pharmacy, administration, and finance.

## Features

- **Administration:** Manage system users and hospital rooms.
- **Reception:** Register, search, update, and remove patient records.
- **Doctor workflow:** Review patient cases, record symptoms, request laboratory work, recommend medication, and view reports.
- **Laboratory:** Process test requests and record results.
- **Pharmacy:** Manage medicine records and process medication requests.
- **Bursar:** View financial summaries and reports by date.
- **Public pages:** Home, about, and contact pages.
- **Role-based dashboards:** Separate work areas for Admin, Reception, Doctor, Laboratory, Pharmacy, and Bursar users.

## Technology

- PHP
- MySQL or MariaDB
- Apache (for example, through XAMPP)
- PHP `mysqli` extension

## Requirements

- A PHP-enabled web server
- MySQL or MariaDB
- PHP with `mysqli` enabled

## Installation

1. Install a local PHP/MySQL stack such as XAMPP.
2. Place the `hararHMS` directory in the web server document root (for example, `htdocs`).
3. Start Apache and MySQL.
4. Create a database named `hospita` in MySQL or phpMyAdmin.
5. Select `hospita` and import [`database file/hospital.sql`](database%20file/hospital.sql).
6. Confirm the connection settings in [`includes/connect.php`](includes/connect.php) match your local MySQL host, username, password, and database.
7. Open the application in your browser:

   ```text
   http://localhost/hararHMS/
   ```

### Database name note

The SQL dump labels its database as `hospital`, while the application connects to `hospita`. The dump does not create or select a database, so import it into `hospita` to match the current connection settings. Alternatively, change the database name in `includes/connect.php` to the database you use.

The SQL dump includes sample user accounts. Replace or remove those accounts and change their passwords before using the application beyond a local demonstration.

## Project structure

```text
hararHMS/
├── admin/                 # User and room administration
├── bursar/                # Financial summaries and reports
├── doctor/                # Patient care workflow and reports
├── laboratory/            # Laboratory queue and results
├── pharmacy/              # Medication workflow and medicine management
├── reception/             # Patient registration and records
├── Home/                  # Public home, about, and contact pages
├── includes/              # Shared database and role helpers
├── assets/                # Stylesheet and interface images
├── database file/         # MySQL schema and sample data
├── index.php              # Login page
└── logout.php             # Session logout
```
