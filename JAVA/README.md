# General Harar Hospital Management System

[![Java Swing](https://img.shields.io/badge/Java%20Swing-Desktop%20UI-ed8b00?style=flat-square&logo=openjdk&logoColor=white)](https://docs.oracle.com/javase/tutorial/uiswing/)
[![JDBC](https://img.shields.io/badge/JDBC-Database%20API-007396?style=flat-square&logo=openjdk&logoColor=white)](https://docs.oracle.com/javase/8/docs/technotes/guides/jdbc/)
[![MySQL](https://img.shields.io/badge/MySQL-8.4-4479a1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![MySQL Connector/J](https://img.shields.io/badge/MySQL%20Connector%2FJ-JDBC%20Driver-4479a1?style=flat-square&logo=mysql&logoColor=white)](https://dev.mysql.com/downloads/connector/j/)
[![NetBeans GUI Builder](https://img.shields.io/badge/NetBeans%20IDE-.form%20GUI%20Builder-1b6ac6?style=flat-square&logo=apache-netbeans-ide&logoColor=white)](https://netbeans.apache.org/)

A Java Swing desktop application for managing common hospital workflows. The application connects to a MySQL database and provides role-based screens for administrators, doctors, receptionists, and pharmacists.

## Features

- User login with a selected role.
- Role-specific access to application screens.
- Patient registration and record management.
- Doctor registration and directory.
- User account creation and user directory.
- Prescription creation and browsing.
- Medication details and inventory associated with prescriptions.

## Technology

- Java Swing
- JDBC
- MySQL
- MySQL Connector/J
- NetBeans GUI Builder form files (`.form`)

## Requirements

- JDK 8 or newer
- MySQL Server
- MySQL Connector/J 8.x
- NetBeans or another Java IDE that supports Swing

## Database setup

The application expects a MySQL database named `general_harar_hospital` on `localhost:3306`. Database connection settings are currently embedded in the Java source files; update the JDBC URL and credentials in the `Connect()` methods to match your local setup.

Create the database and provision a schema compatible with the application before running it. The repository does not include a database schema or seed data. The code expects tables for `user_creation`, `patient`, `doctor`, `prescription`, and medication records. It uses `Medication` when inserting records and `medication` when listing them, so ensure the table naming works with your MySQL server's case-sensitivity rules.

Create an initial account in `user_creation` with one of the supported user types: `Admin`, `Doctor`, `Pharmacist`, or `Receptionist`. The login screen checks the username, password, and selected user type against that table.

## Build and run

There is no Maven or Gradle build file in this repository. In NetBeans, open the source files as a Java project, add the MySQL Connector/J JAR to the project libraries, and set `Login` as the main class.

Alternatively, on Windows PowerShell:

1. Place the MySQL Connector/J JAR at `lib\mysql-connector-j.jar`.
2. Compile the Java source files:

   ```powershell
   $files = Get-ChildItem .\src -Filter *.java | ForEach-Object { $_.FullName }
   New-Item -ItemType Directory -Force .\build
   javac -cp ".\lib\mysql-connector-j.jar" -d .\build $files
   ```

3. Start the login window:

   ```powershell
   java -cp ".\build;.\lib\mysql-connector-j.jar" Login
   ```

Make sure MySQL is running and the expected database and tables are available before launching the application.

## Project structure

```text
JAVA/
└── src/
    ├── Login.java                 # Login window and application entry point
    ├── Main.java                  # Role-aware navigation screen
    ├── Patient.java               # Patient registration and management
    ├── Doctor.java                # Doctor registration and management
    ├── Prescription.java          # Prescription creation
    ├── Inventory.java             # Medication entry
    ├── Usercreation.java          # Account creation
    ├── view_*.java                # Patient, doctor, user, prescription, and medication lists
    └── *.form                     # NetBeans GUI Builder layouts
```
