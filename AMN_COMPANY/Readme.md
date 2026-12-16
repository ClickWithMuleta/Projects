# Accessory Management System

A web-based inventory and accessory tracking system built for Addis Media Network (AMN). It helps administrators manage inventory, staff accounts, and product allocations, while staff can browse available products and manage their profiles.

## Features

- **Inventory management:** Add, view, edit, search, and remove products.
- **Product allocation:** Assign products to staff and review or search allocation records.
- **Role-based areas:** Separate administrator and staff dashboards.
- **User management:** Administrators can manage staff and administrator accounts.
- **Account settings:** Users can update their profile settings.
- **Dashboard summaries:** Administrators can see user and product totals.

## Technology

- PHP
- MySQL or MariaDB
- HTML and CSS
- Apache (for example, through XAMPP)

## Requirements

- PHP with the `mysqli` extension
- MySQL or MariaDB
- A web server configured to run PHP

## Installation

1. **Get the project** and place the `AMN_COMPANY` folder in your web server's document root (for example, `htdocs` in XAMPP).
2. **Create the database** in MySQL or phpMyAdmin:

   ```sql
   CREATE DATABASE amn_db;
   ```

3. **Import the schema** from [`database file/amn.sql`](database%20file/amn.sql) into the `amn_db` database using phpMyAdmin or your preferred MySQL client.
4. **Configure the database connection** in [`includes/connect.php`](includes/connect.php) to match your local MySQL host, username, password, and database name. The default database name in the project is `amn_db`.
5. **Start Apache and MySQL**, then open the project in your browser, for example:

   ```text
   http://localhost/AMN_COMPANY/
   ```

The database dump inserts a sample administrator account. Check the `users` table after import and set a new password before using the application beyond a local demo.

## Using the application

- Sign in from the home page.
- Administrators can manage users, products, and product allocations from the admin area.
- Staff can view products and update their profile from the staff area.
- Use the **Logout** link to end a session.

## Project structure

```text
AMN_COMPANY/
├── admin/                 # Administrator dashboard and management pages
├── assets/                # Stylesheets and product/image assets
├── database file/         # MySQL schema and sample data
├── includes/              # Shared database connection and account helpers
├── staff/                 # Staff dashboard and product pages
├── about.php              # Public about page
├── contact.php            # Public contact page
├── index.php              # Login page
└── logout.php             # Session logout
```

## Security note

This project is intended as an educational or local demonstration. The current authentication implementation stores passwords as plain text and builds SQL queries using submitted values. Do not deploy it to a public or production environment without first replacing these patterns with secure password hashing, parameterized queries, and appropriate session and input protections.

## License

No license is currently specified. Add a `LICENSE` file before redistributing this project if you want to grant others explicit reuse rights.
