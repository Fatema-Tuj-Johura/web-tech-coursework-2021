# Web Technologies Coursework (2021)

University coursework for the Web Technologies course: midterm lab work and final term projects built with HTML, CSS, JavaScript, PHP, and MySQL.

## What's inside

| Folder | Description |
|---|---|
| `midterm` | Lab tasks 1 to 5 and Home Assignment 01: HTML pages and forms, PHP practice problems, PHP form handling, and an HTML table |
| `finalterm/Final Project` | Shopping website built with PHP and MySQL. The admin side manages brands, categories, and products. The customer side includes signup, login, profile, cart, order, payment, and shipping address pages. |
| `finalterm/MVC` | Smaller example using the MVC pattern (separate controllers, models, and pages) for managing categories and products |
| `finalterm/Student` | Student management example with add, edit, delete, list, and login features, organized into controllers and models |

## Technologies
- HTML, CSS, JavaScript
- PHP
- MySQL

## How to run
1. Install XAMPP (or a similar local server) and start Apache and MySQL.
2. Copy a project folder into the `htdocs` directory.
3. Create a MySQL database named `wt_b`. The connection settings are in `models/db_config.php` inside each project.
4. Open the project in your browser through `localhost`.

The database tables are not included in this repository, so the PHP projects that use a database will not fully work until the tables are recreated.

## Note
This is university coursework from 2021, kept here as a record of my learning. It is not production code.
