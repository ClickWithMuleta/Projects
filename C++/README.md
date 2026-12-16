# Student Management Record System

A menu-driven C++ console application for managing student records for the Haramaya University Model School. The program supports student enrollment for grades 9–12 and basic record search, editing, deletion, listing, and sorting.

## Features

- Enroll students with an ID, name, age, sex, grade, and calculated average.
- Apply grade-specific enrollment prompts, including prior-grade average checks and Natural/Social department selection for upper grades.
- Prevent duplicate student IDs during enrollment.
- Search records by student name, ID, or grade.
- Display, update, and delete student records.
- Sort the student list by ID, average, grade, or name in ascending or descending order.

## Requirements

- Windows
- A C++ compiler with GNU-style headers and `conio.h`, such as MinGW-w64

The program uses `bits/stdc++.h`, `conio.h`, and the Windows `cls` command, so the source is not directly portable to all C++ compilers or operating systems.

## Build and run

Open a terminal in the project directory and compile the source with MinGW-w64:

```shell
g++ -std=c++11 "DSA_PROJECT.cpp" -o student_management.exe
```

Run the program from PowerShell:

```powershell
.\student_management.exe
```

Or from Command Prompt:

```bat
student_management.exe
```

## Login

The program prompts for a username and password. The username is currently not checked; the password is hard-coded in the source:

| Field    | Value   |
| -------- | ------- |
| Password | `if123` |

This is suitable only for a local demonstration. Do not rely on it for access control in a real deployment.

## Menu

After login, use the numbered menu to:

1. Create a student record.
2. Delete a record by student ID.
3. Search by name, ID, or grade.
4. View all records.
5. Update a record.
6. Sort records.
7. Exit.

## Project structure

```text
C++/
├── DSA_PROJECT.cpp  # Program source
└── README.md            # Project documentation
```
